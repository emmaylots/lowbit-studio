# Hardware

What fits where, and what to expect. Measured on an 8 GB RTX 5050 unless it says otherwise.

## The short answer

* **GPU memory decides the model size.** Training needs about 16 bytes of GPU memory per parameter: the weights,
  their updates and the optimizer's notes.
* **GPU speed decides the time.** A faster card trains the same model in fewer hours.
* **One job uses one GPU.**

## What fits

| your GPU memory | train from zero | full fine-tune | LoRA / block-wise |
|---|---|---|---|
| 8 GB | up to *medium* (231 M); *large* with memory saving, about 4 days | up to about 0.5 B | models whose weights fit in RAM ÷ 3 |
| 16 to 24 GB | *large*; *xl* (1.2 B) in about 4 to 5 days | about 1 to 2 B | about 3 to 8 B |
| 32 GB (RTX 5090) | up to about 1.5 B | about 2 B | larger |
| 80 GB and up | about 4 to 5 B | about 4 to 5 B | LoRA about 30 B |

The wizard checks your actual GPU. Sizes that don't fit, or would take more than 10 days, are greyed out, and every
job shows a time estimate before it starts. After its first run on a new card, the estimates use that card's measured
speed.

If a step doesn't fit, the studio splits it into smaller pieces by itself (slower, same result). If that's not
enough, it switches on memory saving (about a third more compute).

## GPU notes

* **NVIDIA RTX 20-series to 50-series** work with the `:cuda` image. RTX 50-series needs driver 570 or newer.
* **Bigger is better than faster** if you have to choose: memory sets how big a model you can train at all.
* **FP8 and FP4** on new cards speed training up only about 1.1 to 1.4× for models this size, and don't let you train
  bigger models. Not worth choosing a card for.
* **Two GPUs** let you run two jobs at once, one on each card. The studio doesn't split one model across two cards.
* **AMD**: there is a `:rocm` image, but it hasn't been tested on AMD hardware.
* **Apple Silicon**: not supported by the images.

## CPU only

The `:cpu` image runs everything, but training is 10 to 50 times slower than on a GPU, and an older laptop CPU is
much slower still. One test on an old dual-core laptop estimated about 72,000 minutes (50 days) for one preparation
step of a Quick try. Use the CPU image to look around, chat with small models, or run a *smoke* test. Train on a GPU.

## Other parts of the machine

* **RAM**: 16 GB or more. GPT-OSS compression needs 16 GB (20B) or about 80 GB (120B). Block-wise and LoRA
  fine-tunes need about 3× the model's weight size in RAM.
* **Disk**: start with 60 GB free. Long runs and the teacher cache need more: about 5 bytes per training token for
  prepared data, and about 64 bytes per token for a teacher cache (19 GB for a 300 M-token mix). Jobs refuse to
  start if they would leave less than 20 GB free.
* **Power and cooling**: a training job runs the GPU flat out for hours or days. Make sure the power supply and case
  are rated for your card under constant load.

## Renting a GPU in the cloud (Azure)

The studio runs unchanged on a cloud GPU virtual machine with Docker and the NVIDIA driver and container toolkit
installed. These single-GPU Azure sizes work:

* **Standard_NV36ads_A10_v5**: A10, 24 GB. Needs Azure's GRID driver, not the standard one.
* **Standard_NC24ads_A100_v4**: A100, 80 GB.
* **Standard_NC40ads_H100_v5**: H100 NVL, 94 GB.
* **Standard_NC128ds_xl_RTXPRO6000BSE_v6**: RTX PRO 6000, 96 GB.

Tips:
* **One GPU is enough.** The studio uses one GPU per job.
* **Avoid** T4 sizes (no bfloat16), V100 sizes (too old for the image) and fractional GPU sizes (a slice of a GPU).
* **Ask for quota first.** New subscriptions often have zero GPU quota.
* **Put `./workspace` on a data disk**, so your models survive if you delete the machine.
* **Don't open port 7860 to the internet.** Use an SSH tunnel: `ssh -L 7860:localhost:7860 you@your-vm`, then open
  http://localhost:7860 on your own machine.
* **Deallocate the machine when a job finishes.** A stopped but allocated machine still costs money.
