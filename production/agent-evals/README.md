# What are Agent Evals?

> Tests that check whether an AI agent **actually finished the job**, and how it got there.

## In simple words

- LLM evals often mark one answer. Agent evals look at many steps.
- It is like a driving test: reaching the place matters, and so does safe driving.
- What the agent says it did is not proof.

## Everyday situations

**A booking agent**
- It says, “Your ticket is booked.”
- The test checks whether the booking exists in the system.

**A coding agent**
- It is asked to fix a login bug.
- The test logs in and checks that nothing else broke.

## How it works

1. Set up a safe practice space with a clear task.
2. Let the agent try it several times, because results can differ each time.
3. Check the final result, then read the steps it took.

## Where it goes wrong

- Marking one fixed path can fail an agent that found another good way.
- One lucky success can hide an unreliable agent.

## Remember

- Check the result, not the claim.
- Around 20 to 50 real tasks is a good start.
