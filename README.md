# LowBit Studio: Train Your Own LLM From Scratch on Consumer Hardware

**Build, train and test your own language models from scratch, on your own GPU, in a browser. No training scripts.**

LowBit Studio is a web app that runs in Docker. You pick what you want to make in a wizard, press start, and watch the
model learn: a live learning curve, samples of what it writes, and the time left. When it finishes, it tests the model,
puts it on a leaderboard and lets you chat with it.

This repo is the **user guide and best practices**: how to use the studio, and how to get good models out of it.

## Why there's no code here

This repository is intentionally documentation-only.

Many people who want to learn how language models are built get stuck dealing with scripts, dependencies and training code before they ever train their first model.

LowBit Studio puts that complexity behind a simple browser-based wizard, and this repository follows the same philosophy: no complicated setup, just everything you need to build, train, test and improve your own language models.

The Studio is distributed as a ready-to-run Docker image, allowing you to focus on learning, experimentation and model development rather than managing the underlying software.

The goal is simplicity, not limitation.

The studio itself comes ready to run from Docker Hub
([`emmaylots/lowbit-studio`](https://hub.docker.com/r/emmaylots/lowbit-studio)). It's open source under
MIT OR Apache-2.0, so the code inside the image is yours to read if you're curious. You won't need to.

## Start in two minutes

NVIDIA GPU (needs the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)):

```bash
docker run -d --name lowbit-studio --gpus all --shm-size 2g --restart unless-stopped \
  -p 127.0.0.1:7860:7860 -v "$PWD/workspace:/workspace" emmaylots/lowbit-studio:cuda
```

No GPU (works, but training is very slow: fine for looking around, not for real training):

```bash
docker run -d --name lowbit-studio-cpu --shm-size 2g --restart unless-stopped \
  -p 127.0.0.1:7860:7860 -v "$PWD/workspace:/workspace" emmaylots/lowbit-studio:cpu
```

Open **http://localhost:7860**, create the admin account, and follow [Getting started](docs/getting-started.md).
Everything you make (models, datasets, jobs, users) stays in `./workspace` on your machine.

## What you can do with it

* **Train a model from zero**: tiny (17 M) to large, at 2, 3, 4, 8 or 16 bits, alone or coached by a teacher model.
* **Fine-tune** a model you made, or any Hugging Face model (SmolLM, Qwen, Llama, Mistral, Gemma, Phi…).
* **Make datasets with a teacher**: a bigger model writes conversations, answers or textbook lessons for yours to learn from.
* **Grow** a model you trained into a bigger one that starts with the same answers.
* **Test and compare**: quizzes, standard benchmarks and a leaderboard of every model you've made.
* **Chat** with any result, and export it to Ollama or llama.cpp.
* **Compress GPT-OSS 20B to 2-bit** so it runs on an 8 GB GPU.

## What we got out of it

A 113 M-parameter chat model trained **from zero** in the studio, on one 8 GB laptop-class GPU, reached
**3rd place on the all-round leaderboard**. The only models above it were a public model three times its size that
was trained on hundreds of times more text. How it was made, and how to repeat it:
[Success stories](docs/success-stories.md).

## The guide

| | |
|---|---|
| [Getting started](docs/getting-started.md) | Install, first login, your first model in about three hours, chatting with it |
| [User guide](docs/user-guide.md) | Every page and wizard, in plain words |
| [Best practices](docs/best-practices.md) | What we learned the hard way: teachers, data, repeats, when a model is "full", growing, bits |
| [Hardware](docs/hardware.md) | Which GPU fits which model, what to expect from a CPU, renting a cloud GPU |
| [Success stories](docs/success-stories.md) | Our best results, step by step, so you can repeat them |
| [Troubleshooting](docs/troubleshooting.md) | Symptoms, causes, fixes |

## Questions and problems

Open an [issue](../../issues): a bug, a question, or a result you want to share. Please say which image tag you
run (`docker image inspect emmaylots/lowbit-studio:cuda --format '{{.Created}}'`), your GPU, and what you expected.
