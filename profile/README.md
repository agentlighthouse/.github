<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agentlighthouse/.github/main/profile/agentlighthouse-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/agentlighthouse/.github/main/profile/agentlighthouse-logo.svg" alt="AgentLighthouse" width="360">
  </picture>
</p>

# AgentLighthouse

**A management layer for AI-assisted software delivery.**

Your team already has AI agents. AgentLighthouse turns them into one managed, measured system that keeps getting better.

> **Status: early.** AgentLighthouse is at the product-spec stage. There is no released code yet, and everything below describes what we are building, not what ships today.

## The problem

Teams adopting AI-assisted development end up with a sprawl of agents that nobody owns, measures or improves as a system. Developers, UX and QA each run their own assistants and skill files. Nobody maps them to the lifecycle from requirement to operation, so gaps stay hidden. Teams cannot say how often an agent runs, whether its output is accepted, or what it costs. Skill files are written once and drift.

## What AgentLighthouse is

AgentLighthouse is a set of **meta-agents** that create, manage, observe and improve the agents a team already uses. It does not ship its own coding, testing or review agents.

| It is | It is not |
| --- | --- |
| A management layer over the agents a team already runs | A set of coding, testing or review agents |
| A map of the whole delivery lifecycle and what covers each step | A point tool for one stage or discipline |
| A builder that creates and tunes agents inside the team's own repos | A hosted, opinionated runtime for agents |

## How it is meant to work

1. **Connect your repos.** One project spans many repositories across GitHub and Azure DevOps. You bring your own Anthropic API key.
2. **Shape your workflow in conversation.** Describe how your team delivers. AgentLighthouse proposes a grid of lifecycle stages and free-form lanes, and refines it with you instead of forcing a rigid template.
3. **Map the agents you already have.** Existing skill files, agent definitions and AI steps in CI are discovered and placed on the grid.
4. **Find and fill gaps.** Missing agents, such as a security gate, are generated as plain files in your repo and proposed as a pull request.
5. **Observe.** Agents are instrumented with hooks or webhooks, so runs, acceptance, cost and latency are measured, not assumed.
6. **Improve continuously.** Recommendations arrive as pull requests, and each change is measured against its baseline.

Most of this happens in chat: you ask the meta-agents, or they message you when something needs attention.

## The meta-agents

| Meta-agent | Looks after |
| --- | --- |
| **Project agent** | Projects, repo connections and settings |
| **Workflow agent** | Stages, lanes and workflow nodes |
| **Agent builder** | Discovering, generating and versioning the team's agents and skills |
| **Observer** | Telemetry and health across every node |
| **Improver** | Evaluations and recommendations |

## Principles

- **Works with what you have.** Existing agents are adopted as they are.
- **You own everything.** Agents are plain files in your Git, on your CI and your Claude key.
- **Every change is a reviewable PR.** No silent edits to your repos.
- **Private by default.** Only run metadata leaves your environment unless you opt in.

## Follow along

- Website: [agentlighthouse.ai](https://agentlighthouse.ai) (coming soon)
- Repositories will appear here as development starts. Watch this organization to hear about them.
