# Getting started

From nothing to chatting with a model you trained yourself, in about three hours on an 8 GB NVIDIA GPU.

## 1. What you need

* **Docker.** With Docker Compose if you'd rather use the [compose file](../docker-compose.yml).
* **An NVIDIA GPU** with 8 GB or more, a recent driver (570 or newer for RTX 50-series), and the
  [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
  Check it works: `docker run --rm --gpus all nvidia/cuda:12.8.1-base-ubuntu24.04 nvidia-smi` should list your GPU.
* **16 GB of RAM** or more, and **60 GB of free disk** to start with. Jobs refuse to start if they would leave less
  than 20 GB free.

No GPU? The CPU image works for looking around and tiny tests, but real training on a CPU takes days to weeks.
See [Hardware](hardware.md), which also covers renting a cloud GPU.

## 2. Start the studio

```bash
mkdir lowbit && cd lowbit
docker run -d --name lowbit-studio --gpus all --shm-size 2g --restart unless-stopped \
  -p 127.0.0.1:7860:7860 -v "$PWD/workspace:/workspace" emmaylots/lowbit-studio:cuda
```

Or with the compose file in this repo: `docker compose --profile cuda up -d` (it reads optional settings from `.env`; see
[.env.example](../.env.example)).

> **Pasting this command from a blog post?** Some editors turn `--` into a long dash (`–`), which breaks it.
> Copy it from here, or retype the two hyphens.

## 3. First visit

Open **http://localhost:7860**. The first visit asks you to **create the admin account** (a username and a password
of 8 or more characters). After that, everyone signs in.

The **Home** page shows what the studio found: your GPU and its memory, RAM, free disk. If anything is red, fix it
first ([Troubleshooting](troubleshooting.md)).

## 4. Your first model: a Quick try

1. On Home, find the **Quick start** card and pick the **Chatbot** recipe, then **Quick try**.
2. The wizard opens on its Review page with everything filled in: a new *base*-size (113 M) model, 4-bit, trained
   from zero, coached by a small teacher (SmolLM2-360M-Instruct). You don't need to change anything.
3. Press **Create and start**.

The studio downloads what it needs (the teacher, the tokenizer, the datasets), prepares the data, and starts training.
On an 8 GB RTX 5050 the whole job takes about 2.5 to 3 hours. Faster GPUs take less; the wizard shows its own estimate
for your GPU before you start.

## 5. Watch it learn

Open the job. The **Progress** tab shows:

* **The stages** with coloured dots: grey waiting, amber running, green done, red failed.
* **The learning curve**: perplexity, roughly "how many words the model hesitates between". Lower is better. It
  falls fast at first, then slowly.
* **Samples**: what the model writes at each check. Gibberish first, then words, then sentences.
* **Time left** on the Train row.
* **A learning label**: *still learning*, *slowing down* or *full*. Hover over it for the numbers.
  [Best practices](best-practices.md#3-is-my-model-full) explains what it means.
* **A live log** at the bottom.

You can close the browser: the job keeps running in the container. **Stop** ends it safely, and **Run / resume**
continues where it stopped.

## 6. Results

When the job finishes, the studio tests the model by itself:

* **The quiz**: simple facts ("What is the capital of France?") and simple instructions, checked automatically. A
  Quick try gets only a few right. That's normal for 2.5 hours of training.
* **Standard tests** such as HellaSwag and ARC, and **perplexity** on held-out text.
* **The Leaderboard** updates with your model, next to every other model you've made or tested.

## 7. Chat with it

Press **Chat with this model** (or open **Chat**, pick the model, **Load**). Ask it something simple. A Quick try
writes fluent but often wrong sentences: it has learned how English sounds before it has learned many facts.

To use the model outside the studio, the results page has a `HOW-TO-USE.md` with ready-made **Ollama** commands, and
**Assets** lets you download the GGUF file for llama.cpp or any app that reads GGUF.

## 8. Next steps

* Run the **Recommended** tier of the same recipe (about a day on an 8 GB GPU): quiz scores go from a few percent to
  around 40%.
* Read [Best practices](best-practices.md) before planning longer runs. It will save you days of GPU time.
* Repeat our best result: [Success stories](success-stories.md).
* Learn every page and wizard: [User guide](user-guide.md).
