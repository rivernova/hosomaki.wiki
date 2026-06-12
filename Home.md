# Hosomaki Roadmap

---

## Phase 1: Complete the Core

- `timers` — systemd timer inspection (design output language together with `crons` before implementing either)
- `crons` — parses system and user crontabs, explains what each job does and when it last ran or failed (design output language together with `timers` before implementing either; scope v1 to classic crontab files only)
- `mounts` — mount health, stale NFS mounts, disks approaching thresholds (read-only: `/proc/mounts` and `df` only — no active probes, they can hang on stale NFS)
- `ports` — currently listening ports with process names, flags anything unexpected (distinct from `audit`: `audit` diffs ports over time, `ports` shows current state with process attribution)
- `explain --pid <pid>` — extends the existing `explain` command with a new input source: collects open files, socket state, and process status from procfs (`/proc/<pid>/fd`, `/proc/<pid>/net/tcp`, `/proc/<pid>/status`) and explains what the process is doing. Read-only, no kernel attachment, no slowdown.

## Phase 2: Workflow Tools

- `history` — local log of past explanations so you can revisit insights without re-running the model. Stored in `~/.local/share/hosomaki/`

## Phase 3: Memory Layer

The biggest architectural milestone. Everything before this is stateless.

Storage

- SQLite + embeddings via Ollama's `/api/embeddings` as the default (no dependencies)
- pgvector as an opt-in for those who want it

What it enables

- Semantic search over past explanations (`hosomaki history "OOM nginx"` surfaces related past incidents even with different wording)
- Behavioural drift detection across snapshots over time, which is what makes `audit` genuinely useful long-term
- Better explanations for recurring issues: the model receives previous explanations and whether the issue reappeared, producing progressively sharper answers
- Foundation for honest prediction: predicting failures from a single snapshot is just pattern matching. With history it becomes real.

`predict`

Analyses patterns in your system's historical snapshots and log history to surface potential failures before they happen. The feature only becomes honest when it has enough history to detect patterns that are specific to your machine's behaviour.

```
hosomaki predict              # analyse current state against history, surface risks
hosomaki predict --since 7d   # limit pattern analysis to the last 7 days of history
```

Environment context and RAG

Currently, host environment data (distro, kernel, package manager, init system, security model) is collected at runtime and injected directly into every prompt as plain text. Once the memory layer exists, environment context becomes a better candidate for retrieval-augmented generation (RAG). Rather than appending the full environment block to every prompt, Hosomaki could store the host profile data as an embedding alongside historical snapshots, retrieve only the fields that are semantically relevant to the current query, and surface richer derived context.

## Phase 4: Daemon Mode (hosomakid)

A background service that keeps an eye on the system continuously.

- Real-time anomaly detection
- Proactive warnings before things fail
- Continuous predictions based on the machine's own history
- Instant status and doctor responses (data is always current, no fresh collection needed)
- IPC interface that the CLI talks to: the daemon becomes the brain, the CLI is just a client

> Note: Do not underestimate this phase, it might be the hardest one.

## Phase 5: Multi-provider AI Support

The goal is flexibility without compromising the local-first principle.

- Ollama (current, always supported)
- OpenAI and Anthropic as opt-in remote providers
- Any OpenAI-compatible endpoint (LM Studio, llama.cpp, vllm, etc.) via a unified interface
- Opt-in cloud analysis path: logs are scrubbed and sanitised locally before anything leaves the machine, then analysed by a stateless remote agent. The user explicitly enables this. Nothing leaves by default.

## Phase 6: Native UI Layer

The goal is to provide a graphical interface for users who prefer a visual workflow, while keeping Hosomaki CLI-first and daemon-driven.
The UI should be usable across all major desktop environments.

- GTK4 + Libadwaita for a clean, modern, Linux-native interface
- Should work on GNOME, KDE, XFCE, Cinnamon, MATE, Budgie, COSMIC, and tiling WMs
- The UI is a thin client that communicates with hosomakid
- Dashboard with system health, recent explanations, active alerts
- Unified log viewer with filters and explanations
- File changes, service changes, permission diffs
- History for semantic search over past incidents
- Predicts risks, trends, recurring patterns
- Ports, crons, mounts, timers

> Note: This feature is added after the daemon because the UI depends on continuous state, snapshots, drift detection, predictions, and history, all of which only exist once hosomakid is running. Before that, a UI would be just a visual wrapper around the CLI.