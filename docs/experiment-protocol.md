# Experimental Methodology

## 1. Overview

This study investigates the memory and inference-performance trade-offs associated with different Key-Value (KV) cache configurations in autoregressive language models.

The evaluation focuses on Multi-Head Attention (MHA), Multi-Query Attention (MQA), and Grouped-Query Attention (GQA), examining how variations in the number of key-value heads influence memory requirements and inference behaviour.

## 2. Experimental Configurations

The study considers three attention configurations:

- **MHA:** Each query head maintains its own key and value heads.
- **MQA:** All query heads share a single key-value head.
- **GQA:** Groups of query heads share key-value heads.

The configurations will be evaluated under comparable model and workload settings wherever technically feasible.

## 3. Evaluation Metrics

The evaluation considers:

- KV-cache memory consumption.
- Prefill latency.
- Decode latency.
- Generation throughput.
- Output quality, where applicable.

## 4. Experimental Constraints

The available computational resources impose practical constraints on model size, workload selection, and the range of experiments that can be conducted.

Local development and testing are performed on a system with 16 GB of RAM and no dedicated NVIDIA GPU. Cloud GPU resources may be used for experiments where available.

These constraints will be considered when selecting experimental configurations.