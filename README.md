# Dijkstra's Algorithm in Apache Spark

## Overview
This project implements a parallelized version of Dijkstra's shortest path algorithm using Apache Spark. It efficiently computes the shortest paths from a given source node to all other nodes in a weighted graph.

## Files
- `dijkstra_spark.py`: Main Spark script for computing shortest paths.
- `test_graph.txt`: A small sample input graph.
- `weighted_graph.txt`: A large input graph with 100,000 edges.
- `distances_output.txt`: Output file containing final shortest distances from the source node.

## How to Run

### Prerequisites
- Apache Spark installed on your system.
- Python 3.
- Run on an Azure VM with sufficient memory (suggested: 4g driver and executor memory).

### Command
```bash
spark-submit \
  --master local[4] \
  --conf spark.executor.memory=4g \
  --conf spark.driver.memory=4g \
  --conf spark.default.parallelism=8 \
  dijkstra_spark.py weighted_graph.txt 0
```

This runs Dijkstra's algorithm starting from node 0 on the weighted graph.

## Output
The results will be printed in the terminal and also written to `distances_output.txt`:
```
Node 0: 0
Node 1: 7
Node 2: 3
...
```

## Notes
- The code automatically stops after 20 iterations or earlier if no updates are made.
- Distance is shown as `INF` if a node is unreachable.# Dijkstra-s-with-Apache-Spark
