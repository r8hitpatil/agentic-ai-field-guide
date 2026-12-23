# What is Prompt Caching?

> Letting the AI **reuse work on text it has already read**, so repeat requests are faster and cheaper.

## In simple words

- It is like keeping chopped onions ready instead of cutting them for every order.
- It helps when many requests start with the same long text.
- The AI still writes a new reply each time.

## Everyday situations

**Questions about one long document**
- You ask ten questions about a 100-page contract.
- After the first, the contract is read from the cache at a lower price.

**A shop assistant**
- Every chat starts with the same rules and product list.
- Only the customer’s message is new.

## How it works

1. The service processes the start of your request and saves that work for a short time.
2. The next request is compared from the very beginning.
3. The matching part is reused, and the rest is processed as usual.

## Where it goes wrong

- One small change near the start, such as today’s time, can break the match.
- The cache expires, often within minutes, and some services charge extra to save it.

## Remember

- Put fixed text first and changing text last.
- Check your usage report to confirm the cache is being used.
