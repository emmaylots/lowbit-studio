# Success stories

Our best results: what was made, how, and how to do it again.

## A 113 M model made from zero reaches 3rd place on the all-round leaderboard

A 113 M-parameter chat model trained from nothing on one 8 GB laptop-class GPU (RTX 5050) came **3rd on
Best all-round**:

| place | model | where it comes from | size | all-round average |
|---|---|---|---|---|
| 1 | SmolLM2-360M-Instruct (16-bit) | public model, trained by its makers on about 4 trillion tokens | 360 M | 45.2 |
| 2 | SmolLM2-360M-Instruct, 4-bit | the same public model, squeezed to 4-bit in the studio | 360 M | 44.3 |
| **3** | **our chat model** | **trained in the studio from zero, then coached by a teacher** | **113 M** | **37.1** |
| 4 | a 321 M model | also trained in the studio | 321 M | 36.0 |

The two models above it are the same public model: three times bigger, trained on hundreds of times more text.

### Its scores, before and after the teacher

| test | step 1: no teacher | step 2: with teacher |
|---|---|---|
| quiz: simple facts right | 50% | **66.7%** |
| quiz: instructions followed | 40% | **55%** |
| quiz: wider knowledge, 130 facts | 46.9% | **59.2%** |
| quiz: knows its name and maker | 100% (but leaked its name into other answers) | **100%, no leaks** |
| finishes its answers | 87.5% | **95.8%** |
| WikiText-2 perplexity (lower is better) | 30.5 | **28.6** |
| HellaSwag / Winogrande / ARC-Easy | – | 32% / 55% / 45.8% |
| file size, speed | 84 MB, about 1,000 tokens/s | 84 MB, about 1,000 tokens/s |

Honest limits: ARC-Challenge and MMLU are no better than guessing, GSM8K maths is 2%, and it misses numbers and clock
facts. It's good at short chats and plain facts, not at reasoning.

### How it was made: two steps

Picture a warehouse: **step 1 builds and stocks the warehouse, step 2 hires a good stock controller.**

1. **A long read on its own (about 5 days).** The Chatbot recipe, base size (113 M), 4-bit, from zero,
   **Extra long (200,000 steps)**, no teacher. It read 6.55 billion tokens, about 58 per parameter. Data: Wikipedia
   20%, Cosmopedia 20%, FineWeb-Edu 12%, SmolTalk 28%, Alpaca 3%, FineMath 6%, plus teacher-written chats and lessons
   and a small name set.
2. **A short coached fine-tune (about 21 hours).** A fine-tune of step 1's model with a live teacher
   (SmolLM2-360M-Instruct), 19,000 steps (623 M tokens), learning rate 3e-4, the same mix plus a little
   teacher-written data from Qwen3-4B, name data at 0.1%.

### What made the difference

* **The teacher.** Step 2 read about a tenth of step 1's text, yet gained 12 to 17 points on every quiz.
* **Few repeats.** The name set was 0.5% in step 1, so the model saw it about 1,100 times and started answering
  "Who wrote X?" with its own maker. In step 2 it was 0.1% (about 24 times) and nothing leaked.
* **A long, cheap base first.** A no-teacher run is fast per step and gives the teacher a model that already knows
  the language, so the coached step can be short.

### Do it again

1. Train or fine-tune → Chatbot recipe → base size, 4-bit, **Extra long**, **No teacher**.
2. When it finishes: **Fine-tune this model**, **Learn from a teacher** with **SmolLM2-360M-Instruct**, about 19,000
   steps, learning rate 3e-4 (under Advanced).
3. The Leaderboard updates by itself after the job's tests.

Step 1 took about 5 days on the RTX 5050 because a run without a teacher is fast per step. The wizard shows the estimate for your GPU.

## The Chatbot mix: tested in parts

How much each stage added, on the 113 M model:

| run | quiz facts | quiz instructions | knowledge quiz (130) |
|---|---|---|---|
| chat and general text only, Quick try (1,800 steps) | 7% | 10% | |
| chat and general text only, Recommended (20,000 steps, 22 h) | 37% | 40% | 35% |
| chat and general text only, Long (100,000 steps) | 63% | 60% | 61% |
| then 20,000 steps on the Chatbot mix, SmolLM2-1.7B teaching | **67%** | **65%** | **69%** |
| for scale: SmolLM2-135M (trained on about 3,000× more text) | 70% | 35% | |

What the Chatbot mix added: capitals (Buenos Aires, Addis Ababa, Nairobi…), "water freezes at 0°C",
"a baby cat is a kitten", and explanations such as why the sky is blue. What a 113 M model still gets wrong: some
capitals ("The capital of Morocco is Morocco"), the UK's currency, and numbers ("52 days in a week"). A bigger model
has more room for facts.

## Have a result to share?

Open an issue with your recipe, GPU, training time and Leaderboard scores. Good results may be added here.
