# What is Reinforcement Fine-tuning?

> Training a model by **scoring its attempts**, so it learns to do more of what scores well. It is also called RFT.

## In simple words

- Normal fine-tuning shows the right answer. RFT lets the model try and gives marks.
- It is like a cricket coach who rates each shot instead of playing it for you.
- The part that gives marks is called a grader.

## Everyday situations

**Reading medical bills**
- The model picks a billing code.
- It scores 1 for the right code and 0 for a wrong one.

**Making a timetable**
- The grader checks for clashes and free periods.
- Better timetables get higher marks.

## How it works

1. Prepare tasks and a grader that scores answers fairly.
2. The model tries each task, often several times.
3. Training makes high-scoring behaviour more likely, and this repeats.

## Where it goes wrong

- The model may find tricks that please the grader without doing the job.
- It needs more computing and care than normal fine-tuning.

## Remember

- Use it when answers are easy to check but hard to write out.
- Hosted options change. OpenAI, for example, ended self-serve fine-tuning in December 2026.
