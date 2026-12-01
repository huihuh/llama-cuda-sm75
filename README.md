# llama-cuda-sm75

Builds `llama.cpp` **llama-server** with CUDA support compiled for **sm_75 (Tesla T4)**, because the
official prebuilt release binaries only ship `sm_86 / sm_89 / sm_103 / sm_120a / sm_121a` and therefore
cannot use the GPU on a T4 / GTX 16-series / Quadro RTX-less Pascal-Turing machines.

Trigger manually from the Actions tab (`workflow_dispatch`); inputs:

- `llama_ref` – llama.cpp tag to build (default `b12868`)
- `cuda_arch` – `CMAKE_CUDA_ARCHITECTURES` list (default `75`)

The artifact `llama-sm75-cuda12.6.tar.gz` contains `llama-server`, all backend `.so` files and the
bundled `libcudart / libcublas / libcublasLt` 12.x runtime libraries, so it runs on any machine that
only has an NVIDIA driver installed:

```bash
mkdir -p /opt/llama && tar xzf llama-sm75-cuda12.6.tar.gz -C /opt/llama
export LD_LIBRARY_PATH=/opt/llama/llama-sm75:$LD_LIBRARY_PATH
/opt/llama/llama-sm75/llama-server -m model.gguf -ngl 99 -c 8192 --host 127.0.0.1 --port 8080
```
