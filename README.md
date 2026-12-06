### Hi, I'm CYL · 你好

高中生。大部分时间都在折腾同一件事：让大模型跑在本不该跑得动的硬件上。
*High school student, mostly trying to make large models run on hardware that was never supposed to run them.*

**在做的事 / What I'm working on**

- **[llama.cpp-pascal-cuda-graphs](https://github.com/chen114514-h/llama.cpp-pascal-cuda-graphs)** — 一行补丁，把 CUDA Graphs 的架构门槛从 Volta (7.0) 降到 DP4A (6.1)，让 Pascal 显卡也能开图 *(one-line patch, Volta → DP4A)*
- **Qwen3.6-35B-A3B** 在 GTX 1080 + 32GB 上跑到 **28.6 tok/s** *(35B total / 3B active, `--n-cpu-moe 20`)*

**手上的硬件 / Setup**

`Ryzen 5 7500F` · `GTX 1080 8GB` · `32GB DDR5-6400` · `Windows 11` · `CUDA 12.6`

**在学 / Currently learning**

CUDA kernel、GGUF 量化，以及为什么第一次编译总是失败。
*CUDA kernels, GGUF quantization, and why the first compile always fails.*
