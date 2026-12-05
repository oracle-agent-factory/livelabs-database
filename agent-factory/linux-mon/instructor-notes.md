# Linux Monitoring: Instructor Notes

## Introduction

This exercise uses the existing Linux OS Monitoring agent and its six read-only MCP tools. Learners clone the example, inspect its capabilities, ask ordinary operations questions and customize a shift-handover note.

Estimated Time: 15 minutes of learner activity; environment preparation is separate.

### Objectives

- Provide working shared monitoring tools before the session.
- Connect server measurements to application evidence.
- Help learners verify observation times and coverage.

## Preparation

Before class, verify that each learner can find **Linux OS Monitoring** in My Custom Flows, select the **Linux OS Monitoring** MCP connection and use the workshop model. Learners reuse the supplied connection in their own flows.

The tool list must contain system overview, resource usage, top processes, filesystem usage, service/network status and recent history. Keep all six explicitly selected. The agent has no shell, restart or other mutation tool.

The monitored environment contains two HTTP applications and three background jobs. Its filesystem tool covers a configured operations filesystem, not every disk. The lab uses assigned CPU and memory limits and a small temporary filesystem. A healthy server is a valid lab outcome.

Learners replace the copied Agent instructions with the supplied lab file. This keeps operator answers focused on observations and removes internal model references from the supplied example's instructions. The handover exercise uses four bullets, without a table.

## Facilitation cues

Open with: "You are nearly out the door when someone asks whether everything is running normally. Which checks stand between you and a responsible yes?"

For a longer opening: "Say you are handing over an operations shift. Your colleague asks whether the server is OK. That sounds like a yes-or-no question, until you remember the CPU chart, the memory reading, the filesystem, two applications and three background jobs. A process can exist without the application doing useful work. You could collect all of that by hand and then write a message. This agent gathers the relevant checks and drafts the handover, so your next shift starts with evidence instead of 'it looked fine when I left.'"

Ask: "If CPU is low, is the application healthy?" Have learners identify an actual application check, then distinguish it from a running process or heartbeat.

On the builder screen, ask learners to identify the MCP server as a tool provider. The Agent chooses which tools to call based on the question. Have learners compare the checks used for a general health request with those used for an application, filesystem or trend question.

For the handover, ask the class to retain the time, scope and one next check while shortening the prose. A shorter answer should not become more confident than its evidence.

## Builder checkpoints

| Component | Learning point | What learners should verify |
| --- | --- | --- |
| 1. Chat input | Accept the colleague's everyday question. | Its Message output supplies the Agent's Prompt. No tool names are needed in the operator's question. |
| 2. MCP server | Make a bounded set of checks available. | Identify the six selected tools. The connection supplies structured evidence; it does not supply a shell or restart operation. |
| 3. Agent | Decide which checks answer the question. | Check the model and instructions: system plus service checks for general health, processes for application questions, history for trends. The tools are available on demand, rather than six mandatory steps for every request. |
| 4. Chat output | Return a useful assessment or handover. | The Agent's Message becomes the response. The final exercise changes the format while preserving times, scope and gaps. |

Before the application check, take a quick vote: "CPU is almost idle. Safe to go home?" Then have learners inspect the application and job checks in their own responses. If everything is healthy, discuss which evidence supports that assessment and what remains unchecked.

## Timing and checkpoints

| Activity | Minutes |
| --- | ---: |
| Clone and inspect | 3 |
| Review the connection, tools and instructions | 3 |
| Ask two operations questions and inspect evidence | 5 |
| Customize and test the handover | 4 |

Recent history is an optional extension. Do not wait for a new five-minute history window during the core exercise; use available recorded samples and disclose their coverage.

Before class, verify successful tool execution from a learner account. If a tool fails, the correct agent behavior is to report the gap. Do not coach participants to manufacture a fault on the shared machine.

## Production discussion and next steps

Say: "In this lab, you configured an assistant to check one machine and a few applications. To extend it for production use, add authorized fleet selection, retained telemetry, service-specific definitions and organizational thresholds. Any remediation would be a separate workflow."

The lab's tools and instructions use a fixed machine, application list, ports and operations filesystem. To support multiple environments, move that inventory into an authorized configuration source, identify the requested host explicitly, define checks per service, retain time-series evidence and test stale or unavailable telemetry. Keep diagnostic access separate from any later remediation capability. No SQL is required for this agent.

The DBA Incident Detective is a separate captured database case. Do not imply the Linux lab machine hosts that database unless the environment has been explicitly configured that way.

## Acknowledgements

- **Author** - Kumar G. Varun, Oracle Database Applied AI
- **Last Updated By/Date** - Kumar G. Varun, October 2026
