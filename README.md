<p align="center">
  <img src="docs/assets/memuvi-logo.png" alt="Memuvi" width="900">
</p>

<h1 align="center">Memuvi</h1>

<p align="center"><strong>Memory that stays. Answers you can trace.</strong></p>

<p align="center">
  Local memory for AI assistants, with provenance, correction history, and the ability to abstain.
</p>

<p align="center">
  <a href="https://github.com/badalraj9/Memuvi/releases/tag/v0.1.0">Download v0.1.0</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">Architecture</a> ·
  <a href="docs/CONTRIBUTING.md">Contribute</a>
</p>

---

Your assistant should remember a project decision after the conversation ends. It should also be able to tell you where that memory came from, handle a correction, and return `ABSTAIN` when nothing clears the recall threshold.

**Memuvi stores structured facts locally and makes them available through MCP.** Its memory engine uses no LLM calls and requires no vector database. The connected assistant supplies the structured facts; Memuvi stores, ranks, and retrieves them.

> **Naming transition:** Memuvi is the new product name for this repository, previously called Engram. The released v0.1.0 package is still **`@engram-memory/cli`**, the command is still **`engram`**, and existing configuration and data paths still use Engram names. Use the commands below; no data migration is required for this documentation change. This project is independent of other products named Engram.

## Quick start

### Install with npm

Requires **Node.js 20 or newer**, with optional dependencies enabled. The preview is published under the `next` tag:

```sh
npm install -g @engram-memory/cli@next
```

On an interactive Windows desktop, installation attempts to open a setup terminal. If no window opens, or you skipped setup, run this from the project you want to connect:

```sh
engram setup
```

Setup lets you choose project or shared memory, select a data directory, and review assistant configuration changes before applying them. Existing host configuration is backed up before an edit. Skip assistants you do not use.

Check the installed build:

```sh
engram version --json
```

### Prefer a standalone binary?

Download your platform's ZIP from the [v0.1.0 release](https://github.com/badalraj9/Memuvi/releases/tag/v0.1.0), check it against `checksums.txt`, and extract it into a stable directory. Archives contain both `engram` and `engramd`, plus LICENSE, NOTICE, and README. **No Go or Node installation is required for the archive route.**

From your project directory, invoke the extracted CLI by its actual path. For example, in PowerShell:

```powershell
& 'D:\Tools\engram\engram.exe' setup
```

The example path is yours to replace. Keep the executable in place: assistant registrations pin its absolute path.

## Try memory across conversations

After setup, reconnect your assistant and enable its MCP connection. These are example prompts to the assistant, not shell commands:

| First conversation | A fresh conversation in the same project |
|---|---|
| “Remember that the launch-test project's colour is amber.” | “What colour did we choose for the launch-test project?” |

Then try a correction and ask again in another conversation. The assistant must actually call the memory tools; a conversational acknowledgment alone does not prove a fact was saved. Setup registers the connection, but does not insert a sample fact or verify the host on your behalf.

## What makes it useful

| Capability | What it gives you |
|---|---|
| **Persistent local memory** | Structured facts survive conversation and process restarts. |
| **Traceable answers** | Records carry source, session, and time information; inspect history and recall explanations. |
| **Explicit uncertainty** | Recall returns `ABSTAIN` when no candidate clears its calibrated threshold. |
| **Corrections with history** | Revisions append events rather than overwriting records; historical queries retain the earlier account. |
| **Conflict handling** | Unresolved contradictions have an explicit BOTH state and a resolution operation. |
| **Permissions before ranking** | ACL filtering happens before candidates are ranked or combined. |
| **Maintenance you control** | Consolidation, pruning, and recalibration run when the host calls `consolidate(tick)`. |

Recall currently uses **lexical matching and ranking**. This release does not promise semantic understanding of arbitrary paraphrases.

## How it works

```mermaid
flowchart LR
    A[AI assistant] -->|MCP over stdio| B[Local holder]
    B --> C[Write gate]
    C --> D[(Append-only truth log)]
    B --> E[ACL filter and recall ranking]
    D --> F[Rebuildable index]
    F --> E
    E -->|Records or ABSTAIN| B
```

The Go service uses **BadgerDB** for durable storage and **gRPC over local sockets** internally. MCP is the assistant-facing interface. The npm package launches a prebuilt native executable; you do not compile Go to use it.

The core exposes seven operations:

| Operation | Purpose |
|---|---|
| `emit` | Submit a structured fact; exposed as `remember` through MCP. |
| `recall` | Retrieve ranked facts or abstain. |
| `correct` | Supply replacement content for a prior claim. |
| `attest` | Confirm or disconfirm an identified record. |
| `resolve` | Resolve a contradiction. |
| `as_of` | Query valid-time or transaction-time history. |
| `consolidate` | Run an explicit maintenance tick. |

### Starts with your assistant. Stops after disconnect.

`engram mcp` starts or joins the holder. After the last memory connection ends, the holder waits **30 seconds** and stops. Saved memory stays on disk.

Some assistants retain a background service after their UI closes, so closing a window may leave a connection active. Maintenance is separate from lifecycle: the host must call `consolidate` with a tick greater than the last accepted tick. There is no hidden maintenance scheduler.

### Inspect what is happening

With a holder running for the selected memory:

```sh
engram status
engram doctor
engram recall launch-test --caller-tier user --why
```

`--why` explains the recall funnel and shows up to 20 rejection details in text, followed by an omitted count. Add `--json` for all rejection details. `engram setup --json` previews setup and proposed host entries without writing configuration.

## Release status and evidence

**v0.1.0 is a Windows-focused preview. Linux and macOS remain experimental.** The following evidence was reported or observed during release verification; it is not a claim that every platform and host combination has been tested.

| Check | Evidence |
|---|---|
| Published distribution, 2026-12-06 | GitHub release with six platform ZIPs and checksums; CLI and six native npm packages at 0.1.0. |
| Windows registry install, 2026-12-06 | Owner installed `@engram-memory/cli@next`, ran the stamped CLI, and observed automatic setup in normal PowerShell. |
| Linux registry install, 2026-12-06 | Colab installed the native Linux x64 package and ran `version --json` and `setup --json` without a source build. This was not an MCP memory test. |
| Real assistant memory | Owner verified a stored fact in a fresh OpenCode conversation during pre-release testing. |
| CI | Owner reported race, timing, and six-target build checks green after merge. Historical gate changes are recorded in the build plan. |
| Still unverified | macOS runtime behavior and the complete Windows archive-to-MCP flow on a separate machine without Go installed. |

### A measured footprint, with its limits

An isolated Windows holder containing **one fact** was measured on 2026-12-03:

| Measurement | Observed value |
|---|---|
| Connected-idle working set | 55.29–55.58 MiB |
| Idle CPU over 30.09 seconds | 0.62% of one logical CPU |
| One launch to MCP initialization | 148.2 ms |
| Clean final disconnect to exit | 30.04 seconds |

These are small-store observations, not a memory budget at scale or a cold-start percentile. Logical store file lengths were about 161 MiB while open and about 1 MiB after clean close; file length is not allocated disk usage. Detailed evidence and earlier measurements remain in [BUILD-PLAN.md](docs/BUILD-PLAN.md).

### Recall and write latency

Historical lexical-recall benchmarks on an **Intel Core i5-12450H** are shown alongside a separate **Linux CI** write run. RAM and the local OS version were not retained in the benchmark record; the CI runner's CPU/RAM were not recorded. These are different runs, not a single-machine comparison.

| Records | Engine recall (reported ms/op, local) | Store append + sync p99 (Linux CI) |
|---|---|---|
| 10,000 | 0.43 ms | 0.632 ms |
| 100,000 | 31.6 ms | 0.831 ms |
| 1,000,000 | Not measured | 0.770 ms |

Recall calls the engine directly and excludes MCP/RPC transport; its values are not p99. The write test times record construction, append, and the covering sync, excluding the intake gate and index update. The 1M recall figure previously discussed was an extrapolation, so it is not presented as a measurement.

[Method and recorded results](https://github.com/badalraj9/Memuvi/blob/main/docs/BUILD-PLAN.md#readme-latency-evidence--2026-12-12), including the owner-supplied CI transcript. Local recall raw stdout and complete historical hardware metadata were not retained. These are small-machine and hosted-runner observations, not a scaling guarantee.

## Build and contribute

**Recorded test result (2026-12-02):** `go test -count=1 ./...` passed across **20 test packages**; the protobuf package has no tests. This is a dated result, not a rerun for this README edit.

Building from source requires the Go version declared in [go.mod](go.mod). Source builds download dependencies and use Go caches.

```sh
go build ./...
go vet ./...
go test ./...
```

Read the [contributor guide](docs/CONTRIBUTING.md) before changing code. Useful starting points:

| Document | What it covers |
|---|---|
| [Requirements](docs/SRS-engram-v2.md) | Product scope, invariants, and measurement requirements. |
| [Design](docs/DESIGN.md) | Records, truth history, write decisions, ranking, and maintenance. |
| [Technology](docs/TECH-STACK.md) | Components and dependency choices. |
| [Build plan](docs/BUILD-PLAN.md) | Phase decisions, amendments, and verification evidence. |
| [Build ranks](docs/BUILD-RANKS.md) | File importance by correctness impact. |
| [Release guide](docs/RELEASING.md) | Packaging, publication, and the naming transition. |
| [Future ideas](docs/IDEAS.md) | Exploration and deferred proposals; not shipped capabilities. |

Historical technical documents retain their Engram titles and filenames during this presentation-only transition.

Found a problem? [Open an issue](https://github.com/badalraj9/Memuvi/issues) with your operating system, architecture, assistant version, and `engram version --json` output. Remove private memory and credentials from logs.

## License

[Apache-2.0](LICENSE). Third-party attributions are in [NOTICE](NOTICE).
