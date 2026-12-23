# What is Continual Learning?

> AI that **keeps learning new things over time** without losing what it already knew.

## In simple words

- People learn to drive without forgetting how to cycle. AI models find this hard.
- Most models stop learning when training ends.
- Losing old skills while learning new ones is called catastrophic forgetting.

## Everyday situations

**New tax rules**
- A model is trained on this year’s rules.
- It should learn them and still answer questions about last year.

**A factory camera**
- It learns to spot faults in a new product.
- It must still catch faults in the old ones.

## How it works

1. New information or tasks arrive.
2. The model trains on them, often mixed with some old examples.
3. Both old and new skills are tested before it is used.

## Where it goes wrong

- Old skills can fade without anyone noticing.
- Learning from unchecked data can teach errors or harmful behaviour.

## Remember

- It is still an open research problem.
- Saving notes in memory or using RAG adds information, but does not change the model itself.
