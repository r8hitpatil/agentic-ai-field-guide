# What is Agentic RAG?

> RAG where an AI agent **decides what to search, where, and whether to search again**.

## In simple words

- Basic RAG usually searches once and answers.
- Agentic RAG is like a good librarian: check one shelf, notice what is missing, then try another.
- It can break a big question into smaller ones.

## Everyday situations

**Comparing two insurance plans**
- It looks up each plan’s hospital cover separately.
- It notices the waiting period is missing and searches for that too.

**A late salary question**
- It checks the payroll policy first.
- Then it checks this month’s bank holiday list.

## How it works

1. The agent reads the question and plans what it needs.
2. It searches, reads the results and judges if they are enough.
3. It searches again in a different way, or writes the answer.

## Where it goes wrong

- Extra searches make it slower and more costly.
- It may stop too early, or keep searching without finding anything new.

## Remember

- Use basic RAG for simple lookups.
- Set a limit on the number of searches.
