# What is Code Execution with MCP?

> An agent **writing and running code to use tools**, instead of calling them one by one.

## In simple words

- MCP is a common standard for connecting AI to tools and data.
- It is like handing over a full to-do list instead of one instruction at a time.
- Big results can be filtered before the AI reads them.

## Everyday situations

**Large sales sheet**
- The sheet has 10,000 rows.
- Code picks only unpaid bills and shows the AI those.

**Copying meeting notes**
- Code takes notes from a drive.
- It adds them to a sales record without the AI rereading everything.

## How it works

1. MCP tools are presented to the agent like code functions.
2. The agent loads what it needs and writes a small program.
3. The program runs in a sandbox, a fenced-off safe space, and returns the result.

## Where it goes wrong

- Running AI-written code is risky without a good sandbox.
- It needs more setup than simple tool calls.

## Remember

- It can save tokens, the units AI reads.
- Limit what the code can reach.
