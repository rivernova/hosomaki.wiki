# Hosomaki Roadmap

---

## Phase 1: Complete the Core

The current commands work. This phase makes them complete.

**explain**
- `--since` / `--until` for time-bounded log queries
- `--context` to pull logs from multiple related services at once (e.g. nginx + mongodb + rabbitmq)
- `--diff` to compare logs between two boots and explain what changed

**New commands**
- `audit` — surfaces system changes: files modified, services added or removed, permission changes, new processes, package updates. Requires a baseline snapshot on first run; subsequent runs diff against it.
- `watch <service>` — real-time log tailing with live explanation of new errors as they appear
- `why <exit-code> --service <name>` — given a nonzero exit code, pulls surrounding context and explains the failure chain

- `--output json` on all commands for scripting and automation
- `hosomaki ports` — listening ports with process names, flags anything unexpected
- `hosomaki crons` — parses system and user crontabs, explains what each job does and when it last ran or failed
- `hosomaki mounts` — mount health, stale NFS mounts, disks approaching thresholds
- `hosomaki timers` — systemd timer inspection

---

## Phase 2: Workflow Tools

These make Hosomaki useful in daily routines rather than just incident response.

- `summarise --since <time>` — digest of everything that went wrong in a time window, grouped by severity
- `compare --service <name> --boot -1` — compare a service's behaviour between the current and previous boot
- `history` — local log of past explanations so you can revisit insights without re-running the model. Stored in `~/.local/share/hosomaki/`
- `alias` — save long invocations under short names. Example: `hosomaki alias nginx-errors "explain --service nginx --lines 100"`
- `env-check` — scan `/proc/<pid>/environ` for common misconfigurations

---

## Phase 3: Memory Layer

The biggest architectural milestone. Everything before this is stateless.

**Storage**
- SQLite + embeddings via Ollama's `/api/embeddings` as the default (no dependencies)
- pgvector as an opt-in for those who want it

**What it enables**
- Semantic search over past explanations (`hosomaki history "OOM nginx"` surfaces related past incidents even with different wording)
- Behavioural drift detection across snapshots over time, which is what makes `audit` genuinely useful long-term
- Better explanations for recurring issues: the model receives previous explanations and whether the issue reappeared, producing progressively sharper answers
- This is also the foundation `predict` needs to be honest: predicting failures from a single snapshot is pattern matching, not prediction. With history it becomes real.

**`predict`** lands here, for that reason.

---

## Phase 4: Daemon Mode, `hosomakid`

A background service that keeps an eye on the system continuously. Unlocked properly by the memory layer.

- Real-time anomaly detection
- Proactive warnings before things fail
- Continuous predictions based on the machine's own history
- Instant `status` and `doctor` responses (data is always current)
- IPC interface that the CLI talks to: the daemon becomes the brain, the CLI is just a client

**Note:** Do not underestimate this phase, it is hard.

---

## Phase 5: Multi-provider AI Support

The goal is flexibility without compromising the local-first principle.

- Ollama (current)
- OpenAI and Anthropic as opt-in remote providers
- Any OpenAI-compatible endpoint (LM Studio, llama.cpp, vllm, etc.) via a unified interface
- Opt-in cloud analysis path: logs are scrubbed and sanitised locally before anything leaves the machine, then analysed by a stateless remote agent. The user explicitly enables this. Nothing leaves by default.

---

## Out of scope (decisions made)

- **Insight mode** (AI-free rule-based analysis): dropped. It would require maintaining two parallel implementations of every feature indefinitely. The tools that already do this (logwatch, monit, etc.) are mature. Hosomaki's value is the AI layer.
- **`hosomaki ask` / chat interface**: not a CLI feature. If a conversational interface is built eventually, it belongs in a UI on top of the daemon, not as a CLI command.