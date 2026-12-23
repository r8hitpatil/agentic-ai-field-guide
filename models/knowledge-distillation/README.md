# What is Knowledge Distillation?

> Training a **small model to copy a bigger one**.

## In simple words

- It is like a senior teacher making short notes that a junior can learn quickly.
- The big model is the teacher. The small one is the student.
- The student is cheaper and faster to run.

## Everyday situations

**A phone keyboard**
- A large model is too heavy for a phone.
- A small student model learns to suggest words almost as well.

**Sorting support tickets**
- A big model labels 20,000 old tickets.
- A small model learns from them and handles the daily work.

## How it works

1. The teacher answers many examples.
2. The student trains on those answers, and sometimes on how sure the teacher was.
3. The student is tested against the teacher.

## Where it goes wrong

- The student can copy the teacher’s mistakes and bias.
- It may be weak on anything the examples did not cover.

## Remember

- It works best for a clear, narrow job.
- Check the rules first. Some AI companies restrict using their model’s answers to train another.
