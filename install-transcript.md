# Install Transcript: Docker Model Runner

**Date:** 8 December 2026

## Platform

- **Operating system:** Windows 11 on Arm (`windows/arm64`)
- **Processor:** Qualcomm Snapdragon, with an integrated Adreno GPU
- **Docker:** Docker Desktop, with Docker Model Runner v1.2.9 (client and server)
- **Inference backend:** llama.cpp build b9879, using the **OpenCL** variant, so models run on the Adreno GPU ("Enable GPU-backed inference" is turned on in Docker Desktop → Settings → AI)

## `docker model version`

```text
PS C:\Windows\system32> docker model version
Client:
 Version:    v1.2.9
 OS/Arch:    windows/arm64

Server:
 Version:    v1.2.9
 Engine:     Docker Desktop
```

## `docker model status`

```text
PS C:\Windows\system32> docker model status
Docker Model Runner is running

BACKEND    STATUS         DETAILS
llama.cpp  Running        llama.cpp b9879-opencl (sha256:dc9e56f8cb908e4e723aabc684235067dc48013f5582dae0e16515744e21ec02) 72874f5
diffusers  Not Installed
vllm       Not Installed  only supported on Linux
```

## Notes

- The llama.cpp backend was installed automatically the first time a model was run (`docker model run ai/smollm2`). Before that, `docker model status` listed it as "Not Installed."
- The backend first installed as `b9879-cpu`. After GPU-backed inference was turned on in Docker Desktop, it changed to `b9879-opencl`, which runs on the Adreno GPU.
- `diffusers` and `vllm` are not needed for this project. The course uses GGUF models, which run on llama.cpp, and vLLM is supported only on Linux.
