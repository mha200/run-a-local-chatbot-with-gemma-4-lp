# Lifecycle Transcript: Stopping and Restarting Docker Model Runner

**Date:** 8 December 2026
**Platform:** Windows 11 on Arm (Snapdragon), Docker Desktop, Docker Model Runner v1.2.9

**Status and outcome:** The round trip succeeded: `docker desktop disable model-runner` stopped the runner, and after `docker desktop enable model-runner` it came back running with the same llama.cpp b9879-opencl backend as before.

## Transcript

```text
PS C:\Windows\system32> docker desktop disable model-runner
PS C:\Windows\system32> docker model status
Docker Model Runner is not running

What's next:
    Enable Docker Model Runner via the CLI → docker desktop enable model-runner
    Enable Docker Model Runner via the GUI → Go to Settings->AI->Enable Docker Model Runner
PS C:\Windows\system32> docker desktop enable model-runner
PS C:\Windows\system32> docker model status
Docker Model Runner is running

BACKEND    STATUS         DETAILS
llama.cpp  Running        llama.cpp b9879-opencl (sha256:dc9e56f8cb908e4e723aabc684235067dc48013f5582dae0e16515744e21ec02) 72874f5
diffusers  Not Installed
vllm       Not Installed  only supported on Linux
```
