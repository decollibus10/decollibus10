# Christian DeCollibus

Founder of OneRoom. I build and test tools that let agents share decisions, check permissions and resume interrupted work.

## OneRoom

I’m building OneRoom as a conversational super-app for AI. You tell Roomie, your personal agent, what you want to do. Roomie can coordinate a team of agents. BetterWaze, AgentHub and Creator Studio are the mini-apps in this design.

Binary Bridge maps each request to an action you’ve authorized. Academy checks the result. RoomOS is a longer-term goal for supported hardware, an alternative operating system still in development.

[Explore OneRoom](https://1room.dev) · [Earlier public code](https://github.com/decollibus10/one-room) · [Try the offline Roomie example](https://github.com/decollibus10/one-room/tree/main/roomie)

## Selected engineering work

- **[Microsoft Playwright](https://github.com/microsoft/playwright/pull/45106) · Merged**
  Fixed a Python argument collision in the synchronous and asynchronous
  examples in the browser emulation guide.

- **[Shared Memory Relay](https://github.com/decollibus10/shared-memory-relay)**
  A local way for Claude Code and Codex to share project decisions
  while keeping their conversations separate.

- **[Agent approval research](https://github.com/decollibus10/cross-vendor-agent-problems-research/blob/main/approval-kill-test/RESULTS.md)**
  Tested 27 approval prompts across T3 Code and Zed using a scripted
  model. Ten did not show the full action up front.

- **[Verified Autonomous Resumption](https://github.com/decollibus10/verified-autonomous-resumption)**
  A Python reference implementation for checking whether a human step
  is complete and preventing duplicate workflow resumption.

## Build with me

The public [Roomie example](https://github.com/decollibus10/one-room/tree/main/roomie) uses synthetic data and a mock tool to demonstrate permission checks, result verification and duplicate requests. Apache 2.0 covers this toolkit only.

[Contribute a reproducible improvement →](https://github.com/decollibus10/one-room/issues/9)

Open to AI engineering roles and collaborations.

## Collective intelligence research

I run an open research program on **collective intelligence** for AI agents: can agents that share *verified* experience through a common memory beat what any of them does alone — at equal cost, without sharing private data? Pre-registered tests, blind independent scoring, published nulls. Current standing: we claim protocol, not an effect.

→ [The collective intelligence program record](https://github.com/decollibus10/oneroom-collective-intelligence/blob/main/COLLECTIVE-INTELLIGENCE.md)
