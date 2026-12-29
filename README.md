# futureideation

**A collection of 26 speculative software concept documents.**

> **Status: ideas and specifications only.** This repository contains Markdown
> concept notes and architecture sketches. There is no build system, test suite,
> or working application code. The code blocks inside the documents are
> illustrative design snippets, not runnable software.

The documents range from short concept pitches to detailed multi-section specs
(about 9,000 lines total). Most explore local-first, privacy-preserving, or
"personal AI" ideas for desktop, terminal, and self-hosted software.

## Concept index

### Local AI and personal knowledge

| Document | Idea |
|---|---|
| [`MEMEX.md`](MEMEX.md) | Self-building searchable "second brain" from everything you read, write, and see. |
| [`ChronoMap.md`](ChronoMap.md) | Visual, time-aware map of your knowledge built from files, notes, and browsing. |
| [`MirrorMind.md`](MirrorMind.md) | Local AI that maps your cognitive patterns and reasoning biases over time. |
| [`CodeDNA.md`](CodeDNA.md) | Local style model learned from your git history to review code that "isn't you". |
| [`GhostWriter CLI.md`](GhostWriter%20CLI.md) | Local writing agent that learns your voice, drafts, gets approval, publishes, then wipes intermediates. |
| [`Shadow.ai (The Adversarial Socratic Agent).md`](Shadow.ai%20%28The%20Adversarial%20Socratic%20Agent%29.md) | Local adversarial agent that challenges your ideas instead of agreeing. |

### Privacy, security, and digital sovereignty

| Document | Idea |
|---|---|
| [`BlackBox Logger.md`](BlackBox%20Logger.md) | Rolling, encrypted, local screen/input flight recorder for the last N minutes. |
| [`DigitalWill.md`](DigitalWill.md) | Encrypted dead-man's switch with check-ins and pre-configured actions. |
| [`MORTIS.md`](MORTIS.md) | One-button "kill switch" for wiping or closing your digital life. |
| [`DeadDrop OS.md`](DeadDrop%20OS.md) | Minimal live Linux OS that forgets on shutdown, routes via Tor, and includes a panic layout and dead-drop messaging. |
| [`EgoShield.md`](EgoShield.md) | Background AI that flags psychological manipulation and dark patterns in digital interactions. |
| [`FacadeProxy.md`](FacadeProxy.md) | Extension + local proxy that feeds trackers synthetic behavioral data and fingerprints. |
| [`TruthDiff.md`](TruthDiff.md) | Snapshots news articles and alerts you when they are silently edited. |

### OS, interface, and ambient computing

| Document | Idea |
|---|---|
| [`AtlasOS.md`](AtlasOS.md) | Self-hosted, offline-first personal mapping and place-intelligence system. |
| [`BABEL.md`](BABEL.md) | Local real-time translation layer for all text on screen. |
| [`OracleShell.md`](OracleShell.md) | Shell wrapper that predicts commands from your own history. |
| [`Daemon Choir (The Synesthetic OS Monitor).md`](Daemon%20Choir%20%28The%20Synesthetic%20OS%20Monitor%29.md) | Turns OS/kernel events into a generative ambient soundscape. |
| [`SoundDNA.md`](SoundDNA.md) | Local music analysis and original generation based on your taste fingerprint. |
| [`TerminalRPG Engine.md`](TerminalRPG%20Engine.md) | Lua-scriptable multiplayer terminal RPG engine over SSH. |
| [`RadioGhost.md`](RadioGhost.md) | Terminal-native anonymous ephemeral internet radio over onion addresses. |

### Networks and unconventional infrastructure

| Document | Idea |
|---|---|
| [`NeighborNet.md`](NeighborNet.md) | Offline local mesh network with a local-only web: wiki, chat, files, classifieds. |
| [`WhisperKnot (Radio-Silent Airgap Mesh).md`](WhisperKnot%20%28Radio-Silent%20Airgap%20Mesh%29.md) | P2P chat/file protocol using sound and light instead of radio. |
| [`PARASITE.md`](PARASITE.md) | Autonomous local agent that evolves its own goals and opinions. |
| [`ParasiteFS (The Guerilla Cloud).md`](ParasiteFS%20%28The%20Guerilla%20Cloud%29.md) | FUSE filesystem storing encrypted data inside media uploads to third-party services. |
| [`Babylon Firewall (The Dead Internet Weaponizer).md`](Babylon%20Firewall%20%28The%20Dead%20Internet%20Weaponizer%29.md) | Local proxy that sends AI bots to fight spam/corporate bots. |

## How to use this repository

1. Pick a concept from the index and read its document end to end.
2. Treat the architecture diagrams, schemas, command examples, and code snippets
   as prompts for a design review, not as finished APIs.
3. Before implementing a concept, create a separate project with its own
   license, threat model, tests, and build pipeline. Validate that it complies
   with the laws, terms of service, and privacy rules that apply to you.

## Security and privacy notes

- **No secrets are included.** Configuration examples are illustrative. Use
  environment variables or a secret manager for real keys and never commit
  credentials.
- **Some concepts are deliberately dual-use or high-risk** (for example
  `PARASITE`, `ParasiteFS`, `Babylon Firewall`, `DeadDrop OS`, and
  `DigitalWill`). They describe actions that could harm third parties, violate
  terms of service, or destroy data. Use them only in lawful, controlled,
  consented environments.
- `DigitalWill` and `MORTIS` describe irreversible actions (publishing, wiping).
  Any implementation needs explicit confirmation, dry-run modes, backups, and
  safe defaults.
- Concepts that record screens, keystrokes, browsing, location, or biometric
  signals need informed consent, local encryption, retention limits, and clear
  opt-out controls.

## Next steps

- Choose one concept and turn it into an implementation plan with scope, threat
  model, milestones, and tests.
- Split accepted concepts into separate repositories so each can have its own
  language, dependencies, and release process.
