# What is LoRA?

> A cheaper way to fine-tune by **training a small add-on** instead of the whole model. LoRA means Low-Rank Adaptation.

## In simple words

- It is like adding a lens to a camera instead of building a new camera.
- The original model stays unchanged.
- The add-on is small, so it is easy to store and swap.

## Everyday situations

**One model, many styles**
- A design studio trains one add-on for each client’s art style.
- It switches add-ons and keeps the same base model.

**A small team**
- They cannot afford to train a full model.
- They train an add-on on one graphics card.

## How it works

1. The original weights are frozen, which means they do not change.
2. Small sets of new numbers are added and trained on your examples.
3. The add-on is loaded with the model, or merged into it.

## Where it goes wrong

- An add-on usually works only with the model it was made for.
- It may not be enough when the model must learn a lot of new material.

## Remember

- LoRA is a method of fine-tuning, so good examples still matter.
- QLoRA is a version that also shrinks the base model to save memory.
