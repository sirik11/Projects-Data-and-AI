# Projects-Data-and-AI

This repository contains three demonstration projects that together showcase AI systems engineering, cloud‑native deployment and workflow orchestration. The projects are organised into separate directories with their own README files and build instructions.
Projects
onnx_inference_engine
A C++ inference engine built on ONNX Runtime. It loads an ONNX model, runs inference, supports FP32/FP16/INT8 models (via the included quantization script), and exposes Prometheus metrics. See onnx_inference_engine/README.md for build and run instructions.
kubernetes_service
Docker and Kubernetes configuration for containerising the inference engine. It includes a multi‑stage Dockerfile, Kubernetes manifests (Deployment, Service, HorizontalPodAutoscaler) and a Grafana dashboard definition. See kubernetes_service/README.md for deployment steps and explanations of probes and scaling.
airflow_pipeline
An Apache Airflow DAG that orchestrates an end‑to‑end ML workflow (ingestion, preprocessing, inference, evaluation and reporting). It demonstrates sensors in reschedule mode, task concurrency control and integration with KubernetesExecutor. See airflow_pipeline/README.md for instructions.
Repository description
These projects were created as part of a learning exercise to simulate the work of an AI systems engineer, a Kubernetes administrator and an Airflow infrastructure engineer. They are not production‑ready but provide a structured path to:
Build a high‑performance inference engine with C++ and ONNX Runtime (including quantization and Prometheus metrics).
Package and deploy the engine on a Kubernetes cluster with auto‑scaling and observability.
Orchestrate a multi‑stage ML workflow in Airflow with proper retries, sensors and concurrency tuning.
Each directory contains self‑contained instructions, code and scripts to get started.
