# Awesome ROCm [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome open source projects, tools, and resources for AMD GPUs via ROCm — covering AI/ML, inference, creative workloads, HPC, and developer tooling.

Maintained by [@mikeroysoft](https://github.com/mikeroysoft) · PRs welcome · See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Contents

- [🏁 Getting Started](#-getting-started)
- [🤖 AI & ML Frameworks](#-ai--ml-frameworks)
- [🚀 Inference & Serving](#-inference--serving)
- [🎨 Creative & Image Generation](#-creative--image-generation)
- [⚡ Performance & Math Libraries](#-performance--math-libraries)
- [🔧 Developer Tools & Profiling](#-developer-tools--profiling)
- [📦 Containers & Orchestration](#-containers--orchestration)
- [🏛️ HPC & Scientific Computing](#-hpc--scientific-computing)
- [🔄 CUDA Migration](#-cuda-migration)
- [🌐 Community & Learning](#-community--learning)

---

## 🏁 Getting Started

New to AMD GPUs and ROCm? Start here.

- [ROCm Documentation](https://rocm.docs.amd.com/en/latest/) — Official docs. Start with "What is ROCm?" and the install guide.
- [ROCm Installation Guide (Linux)](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/) — Supported distros, package manager install, and post-install verification.
- [ROCm GPU & OS Compatibility Matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html) — Check if your GPU and OS are supported before you do anything else.
- [ROCm Docker Hub](https://hub.docker.com/u/rocm) — Official Docker images. The fastest way to get a working PyTorch + ROCm environment without touching your system Python.
- [GPUOpen](https://gpuopen.com) — AMD's developer portal: ISA docs, SDKs, libraries, and tools from AMD and partners.

**Quick smoke test after install:**
```bash
rocminfo                  # list detected GPUs
rocm-smi                  # GPU stats (like nvidia-smi)
python3 -c "import torch; print(torch.cuda.is_available())"  # should be True
```

---

## 🤖 AI & ML Frameworks

Core frameworks with first-class or near-first-class ROCm support.

- [PyTorch (ROCm)](https://pytorch.org/get-started/locally/) ⭐ 90k+ — Select "ROCm" on the install matrix. The de facto standard. AMD actively contributes upstream.
- [TensorFlow-ROCm](https://github.com/ROCm/tensorflow-upstream) ⭐ — AMD's maintained TensorFlow fork with ROCm support.
- [JAX on ROCm](https://github.com/ROCm/jax) — Google JAX ported to ROCm. Good for research workloads and differentiable programming.
- [DeepSpeed](https://github.com/microsoft/DeepSpeed) ⭐ 36k+ — Microsoft's distributed training library. ROCm support is built-in and actively tested.
- [PEFT (Hugging Face)](https://github.com/huggingface/peft) ⭐ 17k+ — Parameter-Efficient Fine-Tuning (LoRA, QLoRA, etc.). Works on ROCm via PyTorch.
- [Transformers (Hugging Face)](https://github.com/huggingface/transformers) ⭐ 140k+ — The model hub CLI and training library. ROCm works via PyTorch backend.
- [Unsloth](https://github.com/unslothai/unsloth) ⭐ 25k+ — Fast fine-tuning (2–5x speedup, 70% less VRAM). ROCm support added in 2024.

---

## 🚀 Inference & Serving

The hottest space in the ROCm ecosystem right now.

- [vLLM](https://github.com/vllm-project/vllm) ⭐ 50k+ — High-throughput LLM inference server. ROCm is a first-class target; AMD contributes upstream. See the [AMD install guide](https://docs.vllm.ai/en/latest/getting_started/amd-installation.html).
- [Ollama](https://github.com/ollama/ollama) ⭐ 130k+ — Run LLMs locally. ROCm support is built in — just install and run on a supported AMD GPU.
- [llama.cpp](https://github.com/ggerganov/llama.cpp) ⭐ 80k+ — Lightweight inference with a HIP/ROCm backend (`-DGGML_HIPBLAS=ON`). Broad model support.
- [SGLang](https://github.com/sgl-project/sglang) ⭐ 15k+ — Structured generation and high-performance serving runtime. ROCm support active and growing.
- [LMDeploy](https://github.com/InternLM/lmdeploy) ⭐ 5k+ — Efficient inference and serving toolkit from Shanghai AI Lab. ROCm-compatible via PyTorch.
- [MLC-LLM](https://github.com/mlc-ai/mlc-llm) ⭐ 20k+ — Compile and deploy LLMs natively. Supports ROCm via Apache TVM backend.
- [TGI (Text Generation Inference)](https://github.com/huggingface/text-generation-inference) ⭐ 9k+ — Hugging Face's production inference server. AMD/ROCm Docker image available.

---

## 🎨 Creative & Image Generation

Consumer Radeon and Instinct GPUs both shine here. Often overlooked in other ROCm lists.

- [AUTOMATIC1111 Stable Diffusion WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui) ⭐ 145k+ — The classic. ROCm works on Linux; use `--precision full --no-half` if you hit precision issues on RDNA2.
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) ⭐ 70k+ — Node-based SD UI. Generally better ROCm compatibility than A1111. Actively tested on RX 7000 series.
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) ⭐ 23k+ — Professional-grade image generation. ROCm-compatible via PyTorch.
- [Fooocus](https://github.com/lllyasviel/Fooocus) ⭐ 42k+ — Simplified Flux/SDXL UI. Works on ROCm with PyTorch.
- [Flux (Black Forest Labs)](https://github.com/black-forest-labs/flux) ⭐ 20k+ — State-of-the-art image generation model. Runs on ROCm via standard PyTorch.

---

## ⚡ Performance & Math Libraries

The building blocks — what makes everything above fast.

- [rocBLAS](https://github.com/ROCm/rocBLAS) — BLAS on AMD GPUs. The foundation for most linear algebra in ML workloads.
- [hipBLASLt](https://github.com/ROCm/hipBLASLt) — Lightweight, flexible GEMM library. Used heavily in transformer attention layers.
- [MIOpen](https://github.com/ROCm/MIOpen) — AMD's deep learning primitives library (convolutions, batch norm, RNN). The cuDNN equivalent.
- [rocFFT](https://github.com/ROCm/rocFFT) — Fast Fourier Transform on ROCm. Used in scientific computing and signal processing.
- [Flash Attention (ROCm)](https://github.com/ROCm/flash-attention) — AMD's port of Tri Dao's Flash Attention. Critical for long-context LLM training and inference.
- [Triton (ROCm backend)](https://github.com/triton-lang/triton) ⭐ 14k+ — OpenAI's GPU programming language. ROCm backend is upstream and increasingly production-quality.
- [hipSPARSELt](https://github.com/ROCm/hipSPARSELt) — Sparse GEMM library optimized for MI300X structured sparsity.
- [rocWMMA](https://github.com/ROCm/rocWMMA) — Wave Matrix Multiply Accumulate — low-level access to AMD matrix cores.
- [composable_kernel](https://github.com/ROCm/composable_kernel) — High-performance fused kernels for ML ops. MIOpen is built on top of this.
- [RCCL](https://github.com/ROCm/rccl) — ROCm Communication Collectives Library (all-reduce, broadcast, etc.). The NCCL equivalent for multi-GPU/multi-node training.
- [zipsr-adamw](https://github.com/a2o-labs/zipsr-adamw) — Masterless BF16 + 4-bit stochastic-rounded AdamW optimizer with native ROCm Triton v3 kernels (Apache-2.0).

---

## 🔧 Developer Tools & Profiling

- [ROCProfiler](https://github.com/ROCm/rocprofiler) — GPU performance profiling and hardware counter access. The foundation for most profiling tools in the ecosystem.
- [Omniperf](https://github.com/ROCm/omniperf) — System-level GPU performance profiling. Designed for MI-series Instinct GPUs; great roofline analysis.
- [Omnitrace](https://github.com/ROCm/omnitrace) — Full-system tracing (CPU + GPU + MPI). Replaces rocTracer for most workflows.
- [HIPIFY](https://github.com/ROCm/HIPIFY) — Translates CUDA source to HIP. Best first step when porting a CUDA project to ROCm.
- [HIP](https://github.com/ROCm/HIP) — The C++ GPU programming API that runs on both AMD (via ROCm) and NVIDIA (via CUDA). Write once, run on both.
- [hipcc](https://github.com/ROCm/llvm-project) — ROCm's compiler driver. Based on LLVM/Clang with AMD GPU codegen.
- [rocm-cmake](https://github.com/ROCm/rocm-cmake) — CMake modules and utilities for ROCm projects. Use this to properly set up HIP builds.
- [rocDecode](https://github.com/ROCm/rocDecode) — Hardware video decode library for AMD GPUs. Useful for CV and video ML pipelines.

---

## 📦 Containers & Orchestration

- [ROCm Docker Images](https://hub.docker.com/u/rocm) — Official images: bare ROCm, PyTorch, TensorFlow, JAX. Start here for reproducible environments.
- [AMD GPU Operator (Kubernetes)](https://github.com/ROCm/gpu-operator) — Deploy and manage AMD GPUs in k8s clusters. Based on the NVIDIA GPU Operator pattern.
- [AMD Device Plugin for Kubernetes](https://github.com/ROCm/k8s-device-plugin) — Exposes AMD GPUs as schedulable resources in k8s.
- [ROCm on WSL2](https://rocm.docs.amd.com/en/latest/how-to/rocm-for-ai/install-pytorch.html) — Windows Subsystem for Linux 2 support. RDNA2/3 only; check compatibility matrix first.

---

## 🏛️ HPC & Scientific Computing

- [OpenMPI + ROCm](https://www.open-mpi.org/) — UCX and OpenMPI both support ROCm-aware MPI (GPU-to-GPU transfers without CPU round-trips).
- [GROMACS (AMD build)](https://manual.gromacs.org/documentation/current/install-guide/index.html) — Molecular dynamics. ROCm-accelerated kernels for MI-series GPUs.
- [LAMMPS](https://github.com/lammps/lammps) ⭐ 2.5k+ — Molecular dynamics simulator with HIP/ROCm support via the KOKKOS package.
- [CP2K](https://github.com/cp2k/cp2k) ⭐ 2.5k+ — Quantum chemistry and MD. ROCm GPU offload available.
- [OpenCL on ROCm](https://github.com/ROCm/clr) — ROCm includes a full OpenCL 2.0 implementation. Legacy HPC codes can often run without porting.
- [rocRAND](https://github.com/ROCm/rocRAND) — GPU random number generation. Used in Monte Carlo and stochastic simulation workloads.

---

## 🔄 CUDA Migration

Porting from CUDA? These tools and guides are your starting point.

- [HIPIFY](https://github.com/ROCm/HIPIFY) — Automated CUDA → HIP source translation. Handles most common patterns; check the unsupported features list.
- [HIP Programming Guide](https://rocm.docs.amd.com/projects/HIP/en/latest/) — The definitive guide to writing HIP code and understanding CUDA equivalencies.
- [CUDA to ROCm Porting Guide](https://rocm.docs.amd.com/en/latest/how-to/hip-porting-guide.html) — AMD's official porting walkthrough with common patterns and gotchas.
- [PyTorch CUDA to ROCm Migration](https://pytorch.org/docs/stable/notes/hip.html) — Notes on CUDA/HIP compatibility in PyTorch — most CUDA PyTorch code runs on ROCm unchanged.

---

## 🌐 Community & Learning

- [ROCm GitHub Organization](https://github.com/ROCm) — The canonical source for all ROCm components.
- [AMD ROCm Blogs](https://rocm.blogs.amd.com/) — Technical deep-dives from the AMD engineering team.
- [AMD Instinct YouTube Channel](https://www.youtube.com/@AMDInstinct) — Webinars, tutorials, and product talks.
- [r/ROCm](https://www.reddit.com/r/ROCm/) — Community troubleshooting and news. Good signal-to-noise ratio.
- [AMD Developer Forums](https://community.amd.com/t5/instinct-accelerators/ct-p/amd-instinct-accelerators) — Official support forums for Instinct and ROCm.
- [ROCm Discord](https://discord.gg/rocm) — Real-time community help and dev discussion.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: open source, demonstrably ROCm-compatible, and worth including based on quality or popularity. File an issue or open a PR.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, Michael Roy has waived all copyright and related or neighboring rights to this work.
