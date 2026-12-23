# What is an AI Gateway?

> **One entry point** between your apps and all the AI models they use.

## In simple words

- It is like the main gate of a housing society: everyone passes through, and the guard checks and notes it.
- Apps connect to the gateway instead of to each AI company.
- Keys, limits and records are managed in one place.

## Everyday situations

**A company with many teams**
- Each team gets a monthly limit, such as ₹20,000.
- The gateway stops extra spending and shows who used what.

**An AI service goes down**
- The main model stops responding.
- The gateway sends requests to a backup model.

## How it works

1. An app sends its request to the gateway.
2. The gateway checks access, limits and safety rules.
3. It passes the request to a model, returns the reply and records the use.

## Where it goes wrong

- If the gateway fails, every app behind it can stop.
- It sees all requests, so a leak there is serious.

## Remember

- Routing chooses the model. The gateway controls all the traffic.
- A single small app may not need one.
