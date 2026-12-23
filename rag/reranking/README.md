# What is Reranking?

> A **second, more careful check** that puts the best search results on top.

## In simple words

- It is like hiring: shortlist quickly, then interview properly.
- The first search is fast but rough.
- The reranker compares each shortlisted result with your question more closely.

## Everyday situations

**Refund question**
- The first search finds 50 pages that mention refunds.
- Reranking moves “Refund for damaged items” to the top.

**Choosing a course**
- You ask for evening Python classes for beginners.
- Morning and advanced classes move down the list.

## How it works

1. A quick search collects many possible matches.
2. A reranking model scores each one against your question.
3. Only the top few are passed to the AI.

## Where it goes wrong

- It cannot rescue a page that the first search never found.
- It adds some delay and cost.

## Remember

- Search wide first, then narrow down.
- Fewer, better results usually help the AI more than a long list.
