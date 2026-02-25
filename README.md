This repository contains the Python implementation and experimental results for the paper:
**"Nearly Space-Optimal Graph and Hypergraph Sparsification in Insertion-Only Data Streams"** (ICLR 2026).

Our experiments evaluate our streaming algorithm for graph  spectral sparsification, comparing its performance against standard baselines in terms of approximation error and sampling complexity.

## Overview

Graph sparsification aims to approximate a dense graph $G$ with a sparse graph $\widehat{G}$ that preserves the spectral properties of the original. 
This implementation focuses on the **insertion-only streaming model**, where edges arrive sequentially and the algorithm must maintain a sparsifier using limited space.

We compare the performance between three algorithms: the online algorithm, the merge-and-reduce approach applying directly to the input stream, and our streaming algorithm.
In each comparison, we set a budget for the number of sampled edges and compare the multiplicative error of the three algorithms.
For each experiment, we iterate $5-10$ times and take the arithmetic mean.
We implement on both the synthetic graph and the Facebook ego social network from the [Stanford Large Network Dataset Collection](https://snap.stanford.edu/data/egonets-Facebook.html).

## Comparison Details
- **Our Algorithm**: The streaming sparsification approach proposed in the paper. The framework first down-samples the stream by an online subroutine and then forwards the sub-stream to a merge-and-reduce data structure.
- **Batch Online**: A baseline that processes edges in fixed-size batches using online leverage score sampling.
- **Merge-and-Reduce**: A baseline that directly applies merge-and-reduce on the input data stream.

## File Details

All codes and instructions are contained in file "graph sparsifier.ipynb" and can be directly implemented. We also include the results and plots for sampled runs.
