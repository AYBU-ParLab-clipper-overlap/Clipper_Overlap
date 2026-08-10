# DistClipper+: Distributed Maximum Clique Computation with Overlapping Graph Partitioning

DistClipper+ is a distributed-memory framework for scalable maximum clique computation. It extends Clipper+ by combining graph partitioning, controlled vertex replication, and MPI-based parallel execution.

The input graph is divided into one partition per MPI process. Each process independently applies CLIPPER+ to its local induced subgraph. The best clique found across all processes is then selected through MPI communication.

Disjoint graph partitioning may split a maximum clique across multiple partitions. DistClipper+ addresses this problem through controlled overlap. Selected boundary vertices are replicated across partitions, increasing the probability that a maximum clique is fully contained in at least one local subgraph. The overlap ratio provides a direct trade-off between solution quality, memory use, and runtime.

## Main Features

- Distributed-memory maximum clique computation using MPI
- METIS-based graph partitioning
- Natural round-robin partitioning for baseline experiments
- Recursive and direct k-way METIS partitioning
- Degree-aware vertex weighting
- General and neighborhood-based overlap strategies
- Configurable overlap ratio, METIS imbalance factor, and random seed
- CLIPPER+ as the local maximum clique solver
- Optional Python and MATLAB bindings

## Requirements

The main C++ implementation requires:

- CMake 3.10 or later
- A C++17-compatible compiler
- MPI
- OpenMP
- Eigen3
- METIS
- GKlib

For example, an MPI implementation such as OpenMPI can be used to compile and execute DistClipper+.

## Configuration

Before compilation, check the following variables in `CMakeLists.txt` and set them according to the locations of METIS and GKlib on your system:

```cmake
set(METIS_DIR "/path/to/metis-install")
set(GKLIB_DIR "/path/to/gklib-install")
```

The specified directories must contain the corresponding `include` and `lib` directories.

## Compilation

Clone the repository and build the project as follows:

```bash
git clone https://github.com/.....
cd clipperp_overlap

mkdir build
cd build

cmake ..
make -j
```

After successful compilation, the main executable is:

```text
build/demo_clipper
```

To disable debugging and detailed timing output, configure the project as follows:

```bash
cmake \
  -DDEBUG_FLAG=OFF \
  -DDEBUG_TIMING_FLAG=OFF \
  -DDEBUG_OPTIM_FLAG=OFF \
  ..
make -j
```

## Input Format

The current command-line application expects a dense adjacency matrix stored as a text file.

Each row represents one row of the adjacency matrix, and entries must be separated by spaces. For an undirected graph, the matrix should be symmetric.

Example input for a four-vertex graph:

```text
0 1 1 0
1 0 1 0
1 1 0 1
0 0 1 0
```

Self-loops should normally be represented by zeros on the main diagonal.

## Usage

The general command is:

```bash
mpirun -np <number_of_processes> ./build/demo_clipper <adjacency_matrix_file> [options]
```

The number of MPI processes determines the number of graph partitions. Each MPI process processes one partition.

### Sequential CLIPPER+ Execution

When the program is launched with one MPI process, it executes the original CLIPPER+ solver on the complete graph:

```bash
mpirun -np 1 ./build/demo_clipper graph.txt
```

The executable may also be run directly:

```bash
./build/demo_clipper graph.txt
```

### DistClipper+ Execution

When two or more MPI processes are used, the program executes DistClipper+:

```bash
mpirun -np 4 ./build/demo_clipper graph.txt -pMetis
```

In this example, the graph is divided into four partitions, and each MPI process applies CLIPPER+ to one local subgraph.

## Command-Line Options

| Option | Description |
|---|---|
| `-pMetis` | Uses METIS graph partitioning. This is the default partitioning mode. |
| `-pManual` | Uses natural vertex partitioning. |
| `-recursive` | Uses recursive METIS partitioning instead of direct k-way partitioning. |
| `-uFactor=<value>` | Sets the METIS imbalance factor. The default value is `500`. |
| `-seed=<value>` | Sets the METIS random seed. The default value is `2`. |
| `-oGeneral` | Enables general overlap based on globally selected high-degree vertices. |
| `-oNeighbor` | Enables neighborhood-based overlap. This is the primary DistClipper+ overlap strategy. |
| `-oRatio=<value>` | Sets the overlap ratio. For example, `-oRatio=0.05` specifies an overlap ratio of 5%. |

The overlap mechanism is activated only when an overlap mode is selected and the overlap ratio is greater than zero.

## Usage Examples

### METIS Partitioning without Overlap

```bash
mpirun -np 4 ./build/demo_clipper graph.txt \
  -pMetis
```

This configuration partitions the graph using METIS but does not replicate vertices.

### DistClipper+ with Neighborhood-Based Overlap

```bash
mpirun -np 4 ./build/demo_clipper graph.txt \
  -pMetis \
  -oNeighbor \
  -oRatio=0.05
```

This is the recommended DistClipper+ configuration. It uses four MPI processes and replicates selected neighboring boundary vertices with an overlap ratio of 5%.

### DistClipper+ with a 2% Overlap Ratio

```bash
mpirun -np 8 ./build/demo_clipper graph.txt \
  -pMetis \
  -oNeighbor \
  -oRatio=0.02
```

### General Overlap

```bash
mpirun -np 8 ./build/demo_clipper graph.txt \
  -pMetis \
  -oGeneral \
  -oRatio=0.05
```

General overlap selects high-degree vertices globally and adds them to partitions other than their original partitions.

### Natural Partitioning Baseline

```bash
mpirun -np 4 ./build/demo_clipper graph.txt \
  -pManual
```

This configuration assigns vertices to partitions in round-robin order and does not use METIS.

### Natural Partitioning with Neighborhood Overlap

```bash
mpirun -np 4 ./build/demo_clipper graph.txt \
  -pManual \
  -oNeighbor \
  -oRatio=0.05
```

### Recursive METIS Partitioning

```bash
mpirun -np 8 ./build/demo_clipper graph.txt \
  -pMetis \
  -recursive \
  -oNeighbor \
  -oRatio=0.05
```

### Configuring the METIS Imbalance Factor and Seed

```bash
mpirun -np 16 ./build/demo_clipper graph.txt \
  -pMetis \
  -uFactor=10 \
  -seed=1 \
  -oNeighbor \
  -oRatio=0.02
```

## How DistClipper+ Works

Let an undirected graph be denoted by \(G=(V,E)\). DistClipper+ initially divides the vertex set into \(k\) disjoint parts:

\[
V = V_1 \cup V_2 \cup \cdots \cup V_k,
\qquad
V_i \cap V_j = \emptyset \text{ for } i \ne j.
\]

Each MPI process constructs the subgraph induced by its assigned vertex set and applies CLIPPER+ locally. Without overlap, the distributed result is the largest clique found among the local subgraphs:

\[
\omega_{\mathrm{dist}} =
\max_{1 \leq i \leq k}\omega(G_i).
\]

A clique may cross partition boundaries and therefore may not be fully contained in any local subgraph. DistClipper+ creates overlapping partitions by replicating selected vertices:

\[
V_i \subseteq \widetilde{V}_i \subseteq V.
\]

Each process then applies CLIPPER+ to the replicated subgraph induced by \(\widetilde{V}_i\). The neighborhood-based strategy prioritizes external neighbors of local vertices according to their degrees. This approach increases local clique coverage while limiting replication overhead.

Finally, the local clique sizes are compared using MPI, and the largest clique and its certificate are returned.

## Partitioning 

### METIS Partitioning

METIS partitions the graph while attempting to reduce the number of edges crossing partition boundaries. DistClipper+ uses vertex degrees as vertex weights to help avoid splitting dense graph regions.

### Natural Partitioning

Natural partitioning assigns vertex \(i\) to partition:

\[
i \bmod k.
\]

This mode is mainly provided as a baseline for evaluating the effect of graph-aware partitioning.



## Output

During execution, the program reports information such as:

- Graph size
- Number and type of partitions
- METIS objective value
- Overlap mode and ratio
- Partitioning and preprocessing time
- Local graph construction time
- Local clique computation time
- Clique size found by each process
- Total execution time
- Size of the largest clique found

The final clique size is reported by MPI rank 0.

## Tests and Data

Example files and test datasets are included in the repository. Compressed datasets should be extracted before use.

Tests can be enabled during configuration:

```bash
cmake -DBUILD_TESTS=ON ..
make -j
```
A representative experimental command is:

```bash
mpirun -np 16 ./build/demo_clipper graph.txt \
  -pMetis \
  -uFactor=10 \
  -seed=1 \
  -oNeighbor \
  -oRatio=0.05
```

If you use the distributed graph partitioning and overlap implementation, please also cite the DistClipper+ article. Its bibliographic information will be added after publication.

## Acknowledgments

DistClipper+ builds on the following studies and software:

1. K. Fathian and T. Summers, “CLIPPER+: A Fast Maximal Clique Algorithm for Robust Global Registration,” *IEEE Robotics and Automation Letters*, 2024.

2. R. A. Rossi, D. F. Gleich, A. H. Gebremedhin, and M. M. Patwary, “A Fast Parallel Maximum Clique Algorithm for Large Sparse Graphs and Temporal Strong Components,” 2013.

3. P. C. Lusk, K. Fathian, and J. P. How, “CLIPPER: A Graph-Theoretic Framework for Robust Data Association,” in *Proceedings of the IEEE International Conference on Robotics and Automation*, 2021.

4. G. Karypis and V. Kumar, “A Fast and High Quality Multilevel Scheme for Partitioning Irregular Graphs,” *SIAM Journal on Scientific Computing*, 1998.

## License

See the `LICENSE` and `LICENSE.md` files for licensing information.
