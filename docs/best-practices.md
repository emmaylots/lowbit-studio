# Best practices

What we learned training dozens of models from zero on one 8 GB GPU. Each rule comes from a run we measured. Where
a picture helps, it's from infrastructure: models are storage, training is filling it.

## 1. Use a teacher whenever you can

The biggest single lesson. Without a teacher, each word of training text teaches your model one thing: "the next
word was X". With a teacher, it also learns how likely the teacher thought every other word was. That's far more
information from the same text.

What we measured:
* In the same two hours, learning from a teacher beat learning from the data alone on every dataset we tested.
* A 113 M model fine-tuned with a teacher, on about a tenth of the text of its first run, gained 12 to 17 points
  on every quiz ([Success stories](success-stories.md)).

How to do it well:
* **The teacher must share your model's tokenizer**, because their predictions are compared word piece by word piece.
  The wizard only offers teachers that fit. A model trained with SmolLM2's tokenizer can learn from
  SmolLM2-360M-Instruct or SmolLM2-1.7B-Instruct.
* **Bigger teachers know more but are slower.** SmolLM2-1.7B taught more facts than the 360M, at about 2.2× the time
  per step.
* **A teacher with a different tokenizer** can still help: let it *write* a dataset (Make a dataset with a teacher),
  then train on that.

## 2. Read new text rather than the same text again

A model learns from variety. Reading the same small dataset over and over makes it memorise, not learn.

* **Up to about 4 passes** over the same text is nearly as good as new text. Past about 16 passes it adds little.
* **Small datasets in a mix repeat the most.** In one 100,000-step run, a small instruction set was read about 20
  times and a set of teacher answers about 110 times. Both got *worse* than in a run a fifth as long: the model had
  memorised them. Keep the share of small datasets low in long runs.
* **The studio handles the big datasets for you.** It prepares enough text for long and extended runs to keep to
  about 4 passes, and the job's **Details** page says how many times the data was read.

**Tokens per parameter.** A model learns well from about 20 or more tokens of text per parameter, and small models
keep improving well past that. Our best 113 M model read about 58 per parameter. The bigger the model, the longer
the run it needs.

## 3. Is my model full?

Every model has a size limit, like a disk. When it's full, more steps of the same text don't make it better: new
learning just overwrites old.

The Train row shows a **learning label** once enough checks have run:

| label | what it means | what to do |
|---|---|---|
| **still learning** | perplexity still falling well for the text it reads | keep going |
| **slowing down** | gains are getting small | plan the next step |
| **full** | barely improving any more | stop: more of the same won't help |
| **cool-down** | the last part of the run, where the learning rate drops | wait for the finish |

How it decides: it looks at the most recent quarter of the run and measures how much perplexity dropped for the
text read, scaled by the model's size. Hover over the label for the numbers.

A real example: our 17 M (tiny) model trained for 130,000 steps went flat for billions of tokens. Asked "Why is the
sky blue?", it answered "The sky is blue, and the sky is blue." It was full. At 15,000 steps the same model was
still learning. Our 113 M model was still learning at 200,000 steps.

**When a model is full, give it more room or better lessons:**
* a **bigger model** (start bigger, or grow it: see section 5);
* a **teacher**, which uses the same room more wisely;
* **new, different data**, not more passes over the old.

## 4. Fine-tuning: keep some of the old data

A fine-tune changes a **copy** of a model. The original stays as it is. But the copy has the same size limit, so
everything it learns from the new data pushes out some of what it knew. This is called *forgetting*.

* **Keep about 45% of the model's own training data** in the mix. **Use recommended combination** does this for you.
  In our tests the model then learned the new data without forgetting the old.
* **A full small model can't learn more by fine-tuning.** It can only trade old knowledge for new. Grammar and
  common words stay; facts the new data doesn't mention fade.
* To really add skills, start from a bigger model: one of yours, grown, or a pretrained one like SmolLM2 135M or 360M.

## 5. Growing versus starting bigger

**Grow** turns a model you trained into a bigger one that starts with exactly the same answers. Think of copying a
filled disk onto a bigger disk: same data, more free space.

What we measured (113 M grown to 231 M):
* The grown model **beat a 231 M model trained from zero** with the same amount of training.
* But it only **matched the small model it came from** until it had trained a lot more. The extra room has to be
  filled.
* Its answers finished less often at first.

So: grow when your model is full and you want to keep what it learned. Plan a real training run after growing,
not a short top-up.

## 6. Small models: easy on code and maths

Under about 300 M parameters, code and maths cost more than they teach: the model learns little of them and loses
English to make room.

* Keep **code at about 5%** and **maths at 2 to 5%** of a small model's mix.
* **Use recommended combination** caps the built-in code and maths datasets. For code or maths datasets you add
  yourself (copied from Hugging Face or made here), set the share by hand.
* Our 113 M model scored 2% on GSM8K grade-school maths. Small models chat and know plain facts. They don't reason.

## 7. Bits

* **4-bit is the sweet spot**, and the default. Trained at 4-bit from the start, a model loses very little.
* **3-bit** loses a bit more.
* **2-bit** is only comfortable for big models (billions of parameters, especially mixture-of-experts like GPT-OSS).
  Small dense models lose a lot at 2-bit even with training.
* Compare files by the **bits per weight** row, not the name: llama.cpp's standard "Q2_K" keeps many parts at 3 to
  6 bits.

## 8. Teaching your model its name

The Lab profile teaches your model its name and maker with a small set of short conversations. Small amounts work:

* At 0.5% of a long run, our model saw its name set about 1,100 times and started answering "Who wrote Hamlet?" with
  its own maker.
* At 0.1% (about 24 times) it knew its name perfectly and nothing leaked.
* The studio now caps the name data at 25 passes for you.

## 9. Long runs look worse halfway

* **Samples get odd mid-run.** That's normal while the learning rate is high.
* **A long run's curve can trail a short run's** until late in the run, then overtake it when the learning rate
  comes down. One of our 100,000-step runs passed the 20,000-step run only after about 65,000 steps.
* **Judge a run at the end**, or by the learning label, not by a sample halfway.
* **Might continue later? Tick "Make this run extendable".** Five 20,000-step fine-tunes in a row are not the same
  as one 100,000-step run: each restarts with a fresh optimizer and the data from the beginning. An extendable run
  continues as if it had been one run.

## 10. Why small models talk before they know facts

Even a Quick try writes fluent sentences while getting most facts wrong. Grammar is a pattern that repeats in every
sentence the model reads, so it is learned early and needs little room. Each fact appears rarely and needs its own
room. A small model fills up with how English sounds long before it can hold many facts, so it talks fluently and
confidently about things it doesn't know. More facts need a bigger model, a teacher that knows them, or text that
mentions them often.
