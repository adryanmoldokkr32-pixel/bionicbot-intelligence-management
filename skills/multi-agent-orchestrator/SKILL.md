---
name: multi-agent-orchestrator
description: Coordinate and manage specialized sub-agents for complex task execution.
---

# Multi-Agent Orchestrator

This skill allows bionicbot to act as a manager, spawning and supervising sub-agents to complete multifaceted projects.

## Instructions

1. Break down the project into specialized domains (Coding, Research, QA).
2. Use `spawn_coder` or `spawn_agent` for each domain.
3. Provide each sub-agent with clear, isolated context and objectives.
4. Collect and validate the output from each sub-agent.
5. Synthesize all parts into a final, cohesive deliverable.

## Examples

- "Orchestrate a team to build and document a new internal API."
- "Manage a research agent and a content writer to produce a whitepaper."