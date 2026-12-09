# LLM Agent Orchestrator

A Claude skill for designing a pipeline of LLM agents that runs in waves.

It is a set of instructions for Claude. It holds no program and loads no package. Claude writes the configuration and the code into your project.

## What it covers

- Agents, waves and the order they run in
- A dependency graph, and the checks it must pass
- One prompt template for each agent
- A runner with parallel calls, timeouts, retries and a dry-run mode
- Validation of each result before the next wave uses it
- Safety rules: results are data, keys stay out of code, spending has a limit

## How to use it

Ask Claude, for example: "design a three-wave pipeline: two research agents, then an analyst, then a writer".

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude writes code into the project you name. That code calls the model provider you choose, with your own key. Claude does not make those calls itself.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Licence

CC0-1.0. See `LICENSE`.
