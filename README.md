# llama-cuda-sm75

> **Update (2026-12-02): this build is probably unnecessary.**
>
> `ggml/src/ggml-cuda/CMakeLists.txt` defaults, for CUDA < 13, to
> `50-virtual 61-virtual 70-virtual 75-virtual 80-virtual 86-real 89-real 90-virtual`.
> The `*-virtual` entries are **PTX**, which the driver JIT-compiles for the
> actual card at load time — so the official release binaries already run on
> sm_75 (T4) and sm_61 (GTX 1080), only ~50 s slower on the first load.
>
> `cuobjdump --list-elf` lists only real cubins, which is why the check below
> shows `sm_75` alone and why the official packages looked Pascal/Turing-less.
> Verified on a GTX 1080 with the official `llama-b12887-bin-win-cuda-12.4-x64.zip`:
> `CUDA0: NVIDIA GeForce GTX 1080 (8191 MiB, 6874 MiB free)`, 47 tok/s on a 4B Q4.
>
> Keep this workflow only if you want a real (non-PTX) sm_75 cubin to skip the
> JIT cost.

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
