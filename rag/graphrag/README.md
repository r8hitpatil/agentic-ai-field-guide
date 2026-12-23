# What is GraphRAG?

> RAG that first builds **a map of people, places and things and how they are linked**.

## In simple words

- It is like a family tree made from a box of old letters.
- This map is called a knowledge graph.
- It helps when the answer is spread across many documents.

## Everyday situations

**Studying customer complaints**
- You ask: “What are the main themes in 5,000 complaints?”
- It answers from summaries of linked groups, not from a few matching pages.

**Tracing a supplier problem**
- One file links a part to a supplier. Another links the supplier to a delay.
- The map joins the two facts.

## How it works

1. An AI reads the documents and picks out things and their links.
2. Closely linked things are grouped, and each group may get a summary.
3. Your question is answered using the links, the summaries or both.

## Where it goes wrong

- Building the map can cost much more than normal RAG.
- A wrong link in the map can lead to a wrong answer.

## Remember

- Use it for “big picture” or connected questions.
- For finding one fact, normal RAG is usually enough.
