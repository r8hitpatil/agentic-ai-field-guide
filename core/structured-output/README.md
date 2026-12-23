# What is Structured Output?

> Getting the AI’s answer in a **fixed, tidy format** that software can use.

## In simple words

- It is like filling in a form instead of writing a story.
- You decide the fields, such as name, date and amount.
- A common format is **JSON**: labels with their values.

## Everyday situations

**A shopping receipt**
- From: “Paid ₹250 at Ravi Stores on 5 March.”
- You get: shop: Ravi Stores, amount: 250, date: 5 March.

**Job applications**
- You have 100 resumes.
- You get: name, skills and experience in the same columns.

## How it works

1. You describe the format you need.
2. The AI fills it in from the text.
3. Your app checks it and saves it.

## Where it goes wrong

- A neat format can still hold wrong values.
- Missing information may be guessed, so allow blank fields.

## Remember

- Tidy is not the same as true. Check the values.
