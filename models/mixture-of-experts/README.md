# What is Mixture of Experts?

> A model made of many parts, where **only a few parts work on each piece of text**. It is often called MoE.

## In simple words

- It is like a hospital with many doctors, where each patient sees only one or two.
- The parts are called experts.
- The model can be very large without using all of itself every time.

## Everyday situations

**A busy chat service**
- Thousands of people ask questions together.
- Using a few experts per token keeps the computing work down.

**Choosing a model to run**
- A model is listed as “100 billion total, 10 billion active”.
- It computes like a smaller model but still needs space for all of it.

## How it works

1. Text enters the model in small pieces called tokens.
2. A router inside the model picks a few experts for each token.
3. Their results are combined, and this repeats through the layers.

## Where it goes wrong

- All the experts usually need to be loaded, so it needs a lot of memory.
- If the router keeps picking the same experts, the rest are wasted.

## Remember

- Experts are not neat subjects like “maths” or “history”. The model learns its own split.
- This happens inside one model. Model routing chooses between separate models.
