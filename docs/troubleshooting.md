# Troubleshooting

| symptom | cause | fix |
|---|---|---|
| Home shows "no GPU" on an NVIDIA machine | the container started without GPU access | install the NVIDIA Container Toolkit; start with `--gpus all`; test with `docker run --rm --gpus all nvidia/cuda:12.8.1-base-ubuntu24.04 nvidia-smi` |
| RTX 50-series: "no kernel image is available" | driver too old | NVIDIA driver 570 or newer |
| the `docker run` command fails with "invalid argument" or an odd character | the `--` was turned into a long dash when pasted from a blog | copy the command from this repo, or retype the hyphens |
| `not enough disk for ...` | a step would leave less than 20 GB free | free space, or put `./workspace` on a bigger disk |
| the machine freezes, or a stage is killed | not enough RAM | close other memory-heavy programs; see [Hardware](hardware.md) for RAM needs |
| training is very slow on a GPU | another program uses the GPU (e.g. Ollama with a model loaded) | unload it there: `ollama stop <model>` |
| training is extremely slow | you're on the CPU image | expected: see [Hardware](hardware.md#cpu-only) |
| "GPU memory full: micro-batch reduced" | normal: the step is split into smaller pieces | nothing to do; it's only slower |
| "out of GPU memory even with micro-batch 1" | the model is too big to train whole on this GPU | a smaller size, method LoRA or block-wise, a shorter sequence length, or a bigger GPU |
| the learning label says **full** | the model has run out of room | stop the run; see [Best practices](best-practices.md#3-is-my-model-full) |
| the model repeats itself ("The sky is blue, and the sky is blue.") | a small or full model, or too many passes over a small dataset | a bigger model, a teacher, new data |
| the model answers questions with its own name | the name data was repeated too often | keep it at about 0.1% of a long run |
| samples look worse halfway through a long run | normal while the learning rate is high | judge at the end |
| a fine-tune forgot what the model knew | too little of its own data in the mix | keep about 45% (**Use recommended combination**) |
| "the teacher's tokenizer doesn't match" | a teacher must share the model's tokenizer | pick one from the teacher drop-down, or let it write a dataset instead |
| dataset: "only N training tokens found" | wrong field or split, or a gated dataset | press **Check** in the wizard; set `HF_TOKEN` for gated data |
| 2-bit result much worse than the original | 2-bit is too few levels for small models | use 4 bits |
| chat: "a job is running" | chat and jobs share the GPU | wait for the job, or stop it |
| chat answers appear all at once | a reverse proxy buffers them | Caddy: `flush_interval -1`; nginx: `proxy_buffering off` |
| forgot the admin password | | `docker exec -it lowbit-studio lowbit user reset-password <name>` |
| "too many failed logins: wait N s" | 5 failed logins from your address in 5 minutes | wait; behind a proxy, set `LOWBIT_TRUSTED_PROXIES` |
| Ollama imports the model but can't load it | very old Ollama | Ollama 0.40.6 or newer |

Every stage writes a log: `workspace/jobs/<job>/logs/<stage>.log`. The job's Progress tab shows it live.

Still stuck? Open an issue with the job's log, your GPU and the image date
(`docker image inspect emmaylots/lowbit-studio:cuda --format '{{.Created}}'`).
