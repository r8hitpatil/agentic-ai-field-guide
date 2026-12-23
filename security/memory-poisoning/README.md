# What is Memory Poisoning?

> Planting **false or harmful information in an AI agent’s memory** so it acts wrongly later.

## In simple words

- It is like someone secretly editing a shopkeeper’s notebook.
- Prompt injection may affect one chat. Poisoned memory can affect many later ones.
- The saved note can look completely normal.

## Everyday situations

**An accounts assistant**
- A fake email says a supplier’s bank account has changed.
- The agent saves it, and next month’s payment goes to a thief.

**A shared team helper**
- One user tells it, “Refunds never need approval.”
- It later repeats this to everyone.

## How it works

1. The attacker gets false information in front of the agent.
2. The agent saves it as a fact or a past success.
3. Later, a related task brings it back and the agent trusts it.

## Where it goes wrong

- The damage may appear weeks later, so the cause is hard to find.
- Filters may miss it because the text does not look like an attack.

## Remember

- Record where each memory came from and when.
- Keep users’ memories separate, and make them easy to review and delete.
