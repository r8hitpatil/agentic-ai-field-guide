# What is Speculative Decoding?

> A small model **guesses the next words** and a big model checks them, so replies come faster.

## In simple words

- It is like a junior drafting a letter while the senior approves several words at a glance.
- Normally, a big model writes one small piece at a time.
- Checking a few guesses together is faster than writing each one.

## Everyday situations

**A chat reply**
- The small model guesses “Thank you for your order”.
- The big model accepts it all in one go.

**Code suggestions**
- Code has many predictable parts.
- Good guesses make suggestions appear sooner.

## How it works

1. The small model drafts a few tokens, which are small pieces of text.
2. The big model checks them all together.
3. It keeps the good ones, replaces the first wrong one, and the cycle repeats.

## Where it goes wrong

- If most guesses are wrong, there is little or no speed gain.
- Running a second model needs extra memory.

## Remember

- With strict checking, quality stays the same as the big model alone.
- It improves speed. It does not make the AI smarter.
