# What is LLM Observability?

> Being able to **see what an AI app did, step by step**, while real people use it.

## In simple words

- It is like CCTV and a logbook for your AI app.
- It records inputs, replies, tools used, time taken and cost.
- The full record of one request is called a trace.

## Everyday situations

**A wrong answer**
- A customer is told the wrong delivery date.
- The trace shows that the AI read last year’s policy.

**A sudden high bill**
- The monthly cost doubles.
- The records show one agent repeating the same search.

## How it works

1. The app records each step of a request.
2. The steps are joined into one trace you can open and read.
3. Charts and alerts show slow, costly or failed requests.

## Where it goes wrong

- Records may hold private messages, so they need protection.
- An app can be fast and error-free and still give wrong answers.

## Remember

- Evals mostly test before release. Observability watches real use.
- Turn real failures into new tests.
