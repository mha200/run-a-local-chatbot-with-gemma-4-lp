# Pull and Run: Gemma 4 E4B

**Date:** 8 December 2026
**Platform:** Windows 11 on Arm (Snapdragon), Docker Desktop, Docker Model Runner v1.2.9, llama.cpp b9879-opencl (Adreno GPU)

## Pull

```text
PS C:\Users\Admin\mha200> docker model pull ai/gemma4:e4b
85a896a04755: Pull complete [==================================================>]  4.977GB/4.977GB
ddf46c21d707: Pull complete [==================================================>]  990.4MB/990.4MB
Model pulled successfully
```

The model package has two parts: the language model (4.977 GB) and a vision encoder (990.4 MB).

## `docker model list`

```text
PS C:\Users\Admin\mha200> docker model list
MODEL NAME  PARAMETERS  QUANTIZATION  ARCHITECTURE  MODEL ID      CREATED       CONTEXT  SIZE
gemma4:e4b                                          31a227fab017  56 years ago
```

`gemma4:e4b` appears in the MODEL NAME column, and its digest is **`31a227fab017`** in the MODEL ID column. On this setup the details columns are blank and the creation date shows as "56 years ago," which is how an empty date displays. This also happened with a clean download, and the same model ID came back each time, so it is a display quirk of this model package rather than a damaged file. The model runs correctly (see below).

## `docker model df`

```text
PS C:\Users\Admin\mha200> docker model df
TYPE              SIZE
Models            5.97GB
Inference engine  44.00MB
```

## Comparison with the Milestone 1 survey

| | Size |
|---|---|
| Milestone 1 estimate (8B × 0.6 GB) | ~4.8 GB |
| Hugging Face `gemma-4-E4B-it-Q4_0.gguf` (language model only) | 4.59 GB |
| Docker package: language model layer | 4.98 GB |
| Docker package: total on disk (`docker model df`) | **5.97 GB** |

The language model alone (4.98 GB) is within about 4% of the survey estimate. The total on disk is about 1.2 GB larger because the Docker package also includes the ~1 GB vision encoder, which the rule of thumb does not count. Even so, the total is close to the ~6 GB that the survey's memory estimate (with headroom) predicted, so a 16 GB laptop still has plenty of room.

## One-shot policy summary

The course's example uses Mac/Linux shell syntax (`$(cat policy.txt)`). The PowerShell equivalent reads the file into a variable first:

```text
PS C:\Users\Admin\mha200> $policy = Get-Content policy.txt -Raw
PS C:\Users\Admin\mha200> docker model run ai/gemma4:e4b "Summarize the following IT policy in one sentence: $policy"
Thinking:
... (the model's reasoning, elided) ...
--

To ensure data security and compliance, the policy mandates the use of encrypted company devices, centralized file storage, strict prohibition of confidential data in external services, and controlled software installation via an approved catalog.
```

**Check against the source:** the answer covers all four rules in `policy.txt` (full-disk encryption, company file share only, no confidential data in external websites or AI services, and software only from the approved catalog). It leaves out IT's five-day review of new software requests. An earlier run of the same prompt gave a different sentence that mentioned the software rule only vaguely, which shows the model's answers vary from run to run.
