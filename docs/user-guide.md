# User guide

Every page and wizard, in plain words. New to the studio? Start with [Getting started](getting-started.md).

The top bar has **Studio** (the wizards), **Jobs**, **Leaderboard**, **Assets**, **Chat**, **Account**, and for
admins **Users** and **Backups**.

## A few words first

* **Token**: a word piece, about three quarters of a word. Models read and write tokens.
* **Parameters (weights)**: the numbers inside a model, its "brain". A 113 M model has 113 million of them.
* **Perplexity**: how many words the model hesitates between when it guesses the next one. Lower is better.
* **Teacher**: a bigger, already trained model. Your model learns not just "the next word was X" but how likely the
  teacher thought every word was. That carries much more per example.
* **Bits**: how precisely each weight is stored. 16-bit is full precision. 4-bit stores each weight as one of 16
  levels: a quarter of the size, nearly the same quality when trained that way. 2-bit (4 levels) only works well for
  big models.
* **GGUF**: the model file format of llama.cpp and Ollama. Every finished job writes one.

## Studio: the wizards

The Studio page starts every kind of job. Every wizard ends on a **Review** page that shows the plan in plain words,
the time estimate for your GPU, and **Create and start**.

### Quick start (recipes)

Ready-made runs that we tested. Pick a pack, then a tier:

| tier | steps | time on an 8 GB RTX 5050 | for |
|---|---|---|---|
| Quick try | 1,800 | about 2.5 h | seeing what this kind of model can do |
| Recommended | 20,000 | about 22 h | the best model this setup makes in a day |
| Long (Chatbot pack) | 100,000 | about 5 days | the best model this setup makes |

Packs: **Chatbot** (chats, follows instructions, knows facts, some maths), **Instruction follower**, **Coding**.
A recipe opens the wizard's Review page filled in. **Back** lets you change anything.

### Train or fine-tune a model

1. **Source.**
   * *From scratch*: a new model. Choose dense or mixture-of-experts, normal or looped, and a size (tiny 17 M,
     small 50 M, base 113 M, medium 231 M, large 488 M, xl 1.2 B). The size table shows how much GPU memory each
     needs and how long it would take on your GPU. Sizes that don't fit are greyed out.
   * *A Hugging Face model*: pick one already downloaded from the drop-down, or search Hugging Face. **Check** shows
     its size and whether it can be exported.
   * *A model you trained here*: any finished job. Here you can also **grow** it to a bigger size
     (see [Growing](#growing-a-model)).
2. **Method and bits.**
   * New models: **No teacher** or **Learn from a teacher** (pick the teacher from the drop-down). New models default
     to 4-bit.
   * Fine-tunes: *full* (all weights learn, best for small models), *LoRA* (small add-on weights learn, for bigger
     models), or *block-wise* (shrinks a model to fewer bits without teaching it new things).
3. **Training data.** A pack, or several datasets with a share each. **Use recommended combination** fills in the
   shares by rules from our tested runs, with the reason for each number. For a fine-tune it keeps about 45% of the
   model's own training data, so it doesn't forget what it knew.
4. **Mode.** *smoke* (minutes, checks that everything works), *quick*, *full*. **Advanced** sets steps, learning
   rate, sequence length and the like. You rarely need it.
5. **Review.** Check the plan. Tick **Make this run extendable** if you might want to continue it later as one
   longer run.

**Make it a chatbot** on a finished model's page is a ready-made fine-tune that teaches it to hold a conversation.

### Make a dataset with a teacher

A model you can run but not train (for example Qwen3-4B as a GGUF) writes training data for yours. Unlike learning
from a teacher's predictions, this works whatever the two models' tokenizers are.

* **What to write:** answers to the questions in a dataset; continuations of plain text; **conversations**; or
  **textbook lessons**, seeded from Wikipedia passages or your own topics ("How DNS works").
* **Options:** how many examples, the longest answer, extra instructions, and *keep the reasoning* for thinking models.
* The result appears under **Made here** in every wizard's data step.

The teacher matters most: a small teacher writes fluent text with wrong facts, and your model learns those too.

### Benchmark models

Compare any GGUF files side by side: speed (tokens per second, time to first token, several users at once, GPU
memory) and quality (perplexity, HellaSwag, Winogrande, ARC, MMLU, TruthfulQA, GSM8K and more). Results go to the
Leaderboard.

### Compress GPT-OSS to 2-bit

Shrinks GPT-OSS 20B from 12.1 GB to 7.3 GB so it runs entirely on an 8 GB GPU, by retraining each expert to work at
2 bits. Needs 16 GB of RAM. *smoke* checks the pipeline in minutes, *quick* takes about 2 to 3 hours, *full* about
9 to 10 hours on an RTX 5050.

## Jobs

Every job has a permanent ID like a ticket number: TRN for training, DAT for datasets, BEN for benchmarks, CMP for
compression. A name can be reused after a job is deleted. An ID never is. The ID is also written into the model file,
so a GGUF found anywhere traces back to the run that made it.

A job's page has:

* **Progress**: stages, the learning curve, samples, time left, the learning label, the live log
  ([Getting started](getting-started.md#5-watch-it-learn)).
* **Details**: every setting in plain words: the source, teacher, tokenizer, bits, data mix, steps, tokens, and how
  many times the data was read.
* **Results**: the quiz, test scores, a comparison with the model it started from, and the files.
* **Buttons**: **Clone** (the same wizard with every setting filled in), **Fine-tune this model**,
  **Make it a chatbot**, **Extend this run** (for extendable runs), **Chat with this model**.

The **Job register** lists every ID ever issued, deleted jobs included.

### Growing a model

On a model you trained, the Source step offers **Grow to** a bigger size. The bigger model starts with exactly the
same answers as the small one, then keeps learning at the new size. See
[Best practices](best-practices.md#5-growing-versus-starting-bigger) for when it's worth it.

### Extending a run

An extendable run keeps one checkpoint: the model, the optimizer's state and its place in the data.
**Extend this run** continues it as if it had been one longer run, and prepares new text for the extra steps.
Runs that aren't extendable keep nothing extra.

## Leaderboard

Every model you've trained or benchmarked, ranked. Pick a view (for example *Best all-round*) and a depth.
Scores have error bars: two models whose bars overlap are not really different. Each test has a short note on what
it measures.

## Assets

What takes disk space, in sections with pages and a filter box:

* **Datasets**: made here, imported from a `.jsonl`, `.json` or `.txt` file, or copied from Hugging Face.
* **Models and teachers**: download one ahead of time so a job doesn't wait for it.
* **Tokenizers** and the Hugging Face cache.
* **Downloads**: every job's GGUF, its trained weights and its settings.
* **Convert a model to GGUF**: for Hugging Face models, with the size of each type and which fits your GPU.

Anything a running job or the loaded chat model uses can't be deleted. Anything a finished job uses asks first.

## Chat

Pick a model, **Load**, type. Grey text is the model's reasoning, if it has any. Chats are kept, you can attach
files, export a chat, or add it to a dataset. Jobs and chat share the GPU: starting a job unloads the chat model.

## Account, users and backups

* **Account**: change your password. Admins can set the **Lab profile**: the name your models give when asked
  "Who are you?". It's taught as a small part of training, because small models don't follow system prompts reliably.
* **Users** (admins): three roles. *Viewers* see jobs and results and chat. *Operators* also create, run and stop
  jobs. *Admins* also manage users, assets and backups. Locked out?
  `docker exec -it lowbit-studio lowbit user reset-password <name>`
* **Backups** (admins): copies jobs, datasets and accounts to a second drive, by hand or on a schedule. It stays off
  until a drive is mounted into the container at `/backup`.

## Reaching it from other machines

By default the studio only listens on your own machine (`127.0.0.1`). To reach it from your network, publish it on
`0.0.0.0:7860` (`LOWBIT_PUBLISH` in `.env` with the compose file), ideally behind a reverse proxy with HTTPS. Behind
a proxy, set `LOWBIT_TRUSTED_PROXIES` to its address, and for Caddy add `flush_interval -1` so the live log and chat
stream at once.

## Command line

Everything the wizards do also works from a terminal:

```bash
docker exec -it lowbit-studio lowbit wizard          # guided questions
docker exec lowbit-studio lowbit status              # every job, with its ID
docker exec lowbit-studio lowbit env                 # what hardware the studio sees
```
