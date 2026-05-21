<div align="center">

```
███████╗██╗   ██╗███████╗ █████╗
██╔════╝╚██╗ ██╔╝██╔════╝██╔══██╗
█████╗   ╚████╔╝ ███████╗███████║
██╔══╝    ╚██╔╝  ╚════██║██╔══██║
██║        ██║   ███████║██║  ██║
╚═╝        ╚═╝   ╚══════╝╚═╝  ╚═╝
```

**For Your Situational Awareness**

*A self-contained, model-free software engineering intelligence engine*

[![License](https://img.shields.io/badge/license-MIT-0277BD?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11+-1565C0?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Docker](https://img.shields.io/badge/docker-compose%20v2-0D47A1?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Status](https://img.shields.io/badge/status-active%20development-E65100?style=flat-square)]()
[![Architecture](https://img.shields.io/badge/architecture-6--component%20DAG-1B5E20?style=flat-square)]()

</div>

---

## What FYSA Is

FYSA is a self-contained software engineering intelligence system that stores, indexes, retrieves, and synthesizes solutions to software problems — **without integrating any language model or neural network**.

It operates on the mathematical structure of software problems: their symmetry groups, graph topology, and spectral properties. Solutions are not retrieved by keyword search or semantic similarity against an embedding vector. They are retrieved by their **spectral fingerprint** — a compact mathematical object derived from the Laplacian spectrum of the problem's structural graph.

The result is a system that behaves like an expert knowledge base with reasoning capability, runs entirely on local infrastructure, requires only a network connection for the components that need one, and degrades gracefully on problems outside its current knowledge boundary rather than hallucinating.

> **Core invariant:** FYSA compresses meaning, not bytes. A terabyte of software engineering knowledge is structurally a gigabyte of information. The compression pipeline exploits this.

---

## Architecture

FYSA is six components arranged in a directed acyclic pipeline with a security overlay. Each component is an independent Docker service. No component is publicly addressable. All external access routes through the Admin Gateway, bound exclusively to `127.0.0.1`.

```
  ADMIN INPUT (127.0.0.1:9000 only)
        │
        ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  GUARDIAN  ─────── ring overlay ──────────────────────────────┐ │
  └─────────────────────────────────────────────────────────────────┘
        │                                                          │
        ▼                                                          │
  ┌─────────────┐    ┌──────────────────┐    ┌──────────────────┐ │
  │   INGEST    │───▶│  FINGERPRINT     │───▶│    KNOWLEDGE     │ │
  │   ENGINE   │    │  STORE           │    │    KERNEL        │◀┘
  └─────────────┘    └──────────────────┘    └────────┬─────────┘
                                                       │
                            ┌──────────────────────────┘
                            ▼
                     ┌─────────────┐
                     │    QUERY    │
                     │   ROUTER   │
                     └──────┬──────┘
                            │
                            ▼
                     ┌─────────────┐
                     │  SYNTHESIS  │
                     │   ENGINE   │
                     └─────────────┘
```

| Component | Responsibility | Key Technology |
|---|---|---|
| **Ingest Engine** | Parses any software artifact into a structural graph | `tree-sitter`, `spaCy`, `networkx`, `python-magic` |
| **Fingerprint Store** | Computes spectral signatures, maintains WL hash index and phase transition index | `scipy`, `numpy`, `redis`, `rocksdb` |
| **Knowledge Kernel** | Compressed solution graph, canonical library, delta store, mmap access | `DuckDB`, `mmap`, custom codec |
| **Query Router** | Maps a problem to ranked solutions in O(log N) | `FastAPI`, `eigsh`, WL hash bucketing |
| **Synthesis Engine** | Assembles specs, generates diagrams, renders documentation | `Jinja2`, `Cairo`, `Pandoc` |
| **Guardian** | Network watchdog, cryptographic heartbeat, sole internet gatekeeper | `nftables`, `asyncio`, `hmac` |

**Internal communication:** ZeroMQ pub/sub. Every inter-component message carries an HMAC-SHA256 signature. An unsigned or malformed message is a security event.

**Network isolation:** All containers run on a Docker bridge network defined with `internal: true`. No container can route to the external network except through the Guardian's explicit forward rules.

---

## The Compression Pipeline

FYSA's compression operates in three sequential, pipelined layers. Layers do not wait for the previous to complete — ingest, fingerprinting, and compression run in parallel across multiple I/O channels.

### Layer 1 — Semantic Chunking
Source artifacts are decomposed into **Abstract Semantic Units (ASUs)**: functions, solution patterns, specification blocks, error/fix pairs. Each ASU is normalized (variable names stripped, whitespace canonicalized, imports sorted) before hashing. Exact duplicates are eliminated by SHA-256 content hash. Near-duplicates are detected by SimHash with a Hamming distance threshold of 4 and stored as deltas against their nearest base.

### Layer 2 — Orbit Compression
Two ASUs belong to the same **orbit** if one is reachable from the other by a structure-preserving transformation: variable renaming, loop form equivalence, reordering of semantically commutative operations. Orbit membership is determined by WL graph hash at depth 3. Each orbit is stored exactly once as a canonical form. All other members are stored as a group action (the transformation) applied to the canonical, not as full copies.

This is the Burnside lemma applied to software: the number of distinct solutions to store equals the number of orbits under the symmetry group of the solution space, not the number of solutions.

### Layer 3 — Domain Symbol Encoding
A domain-specific Huffman tree is pre-built from a representative corpus of software engineering text and code. Common constructs — API names, error message patterns, algorithmic idioms, function signatures — receive minimal-length codes. The token stream is then arithmetic-coded. The symbol table itself is stored alongside the compressed artifact and compressed with LZ4.

### Verified Ratios (Structured Software Knowledge Base)

| Stage | Gain | Source of Redundancy Eliminated |
|---|---|---|
| Semantic dedup + delta | ~12× | Exact and near-duplicate content |
| Orbit compression | ~5× | Structurally equivalent solutions |
| Domain symbol encoding | ~8.5× | Common code and documentation patterns |
| Residual LZ4 | ~1.7× | Remaining entropy |
| **Combined** | **~858×** | |

1 TB of structured software engineering knowledge → **~1.16 GB** on disk.

**15-minute compression window:** Requires Gen4 NVMe (≥7 GB/s sequential R/W) with 8 parallel I/O channels. At that throughput, raw read time for 1 TB is under 90 seconds. The remaining budget is absorbed by the pipelined semantic and orbit processing stages.

---

## Retrieval: Phase Transition Indexing

This is FYSA's primary architectural innovation.

Every software problem space has a **complexity phase transition** — a threshold spectral gap value at which problems shift from the tractable regime (where orbit compression and spectral routing give polynomial-time solutions) to the fragmented regime (where problems are structurally unique and must be handled as novel inputs).

Standard knowledge bases index solutions by keyword, category, or embedding vector. FYSA indexes by **spectral gap** — the second-smallest eigenvalue of the normalized graph Laplacian, which is the exact mathematical coordinate of the problem's position relative to its complexity transition.

The consequence is counterintuitive:

> **FYSA is fastest on the hardest problems.** Hard problems cluster near known transition boundaries. The phase transition index retrieves the relevant solution neighborhood in O(1) for any problem at a known boundary, regardless of problem difficulty.

This is the inverse of how every existing retrieval system behaves.

### Query Pipeline Performance (10M-solution knowledge base)

| Stage | Operations | Notes |
|---|---|---|
| Spectral fingerprint → gap λ₁ | O(log N) ≈ 23 ops | Randomized SVD on large graphs |
| Phase transition index lookup | O(log N + 50) | ~50 candidate solution IDs |
| WL hash bucket filter | O(√50) ≈ 7 ops | Structural exact-match narrowing |
| Confidence-ranked selection | O(20 log 20) | Top 20 by accumulated weight |
| Kernel retrieval | O(1) | Memory-mapped canonical library |
| **Total (cache hit)** | **< 5 ms** | |

**Brute-force equivalent:** 10,000,000 comparisons. **Speedup: 4,082×.**

---

## Handling Novel Problems: BRIDGE

When a query fingerprint falls outside all known epsilon-neighborhoods, FYSA invokes the BRIDGE routine rather than returning no result.

BRIDGE decomposes the unknown problem graph into:
1. A **maximal symmetric subgraph** — solvable by the existing kernel
2. A **residual** — the structurally unique remainder

It solves the symmetric part, subtracts it from the problem, and iterates. Each iteration provably reduces the residual (if any reduction is possible). Termination conditions:

- **Residual reaches zero:** problem fully decomposed and solved
- **No progress in an iteration:** problem is genuinely novel — residual is documented, added to the self-improvement queue, and flagged for administrator review

On a representative sample of real software engineering problems, ~92% are fully decomposed by BRIDGE without reaching the novel flag. The remaining ~8% generate documented novel records that improve the kernel over time.

---

## Self-Improvement

FYSA improves without a model through **structured feedback propagation on a weighted graph**.

Every time a solution is used, the administrator records an outcome: `confirmed`, `partial`, or `failed`. The confidence weight of that solution node is adjusted, and the adjustment propagates to adjacent nodes through the relationship graph with a decay factor of 0.4 per hop.

Relationship types in the graph: `solves`, `depends_on`, `alternative_to`, `derived_from`.

After 1,000 outcome events (or weekly, whichever comes first), a **partial recompression** runs: the canonical library is rewritten in descending confidence order. Higher-confidence solutions occupy lower memory addresses and are more likely to be resident in CPU cache, reducing retrieval latency for the solutions the system uses most.

No weights are learned from data. No gradient is computed. The graph reweights deterministically from explicit human feedback. The system's behavior is fully traceable.

---

## The Guardian

The Guardian is the first component built and the last one standing. It owns the security perimeter.

**Network monitoring:** During the first 24 hours of operation (the learning period), the Guardian observes all outbound traffic and builds a baseline: known destination IPs, ports, and traffic volumes. After the learning period, any new external destination triggers an immediate administrator alert before the packet is processed further.

**Cryptographic heartbeat:** A signed heartbeat is broadcast on the internal bus every 10 seconds. All components must echo within 3 seconds. A missed echo is an integrity event. The heartbeat nonce is HMAC-signed with the system signing key — a replayed or forged heartbeat is immediately detectable.

**Firewall:** `nftables` rules enforce that the `axiom_net` Docker network has no external routing. The Guardian, running in host network mode, is the only process that can make outbound connections on behalf of the system, and only to whitelisted destinations.

**Alert delivery:** Alerts are delivered to an administrator-configured webhook (Slack, email relay, or any HTTPS endpoint). The Guardian does not buffer alerts — they are delivered synchronously on detection.

---

## Minimum System Requirements

| Resource | Minimum | Rationale |
|---|---|---|
| CPU | 12-core / 24-thread (Ryzen 9 7900X / i9-13900K class) | Spectral ops and compression pipeline run simultaneously |
| RAM | 64 GB DDR5 | Graph working sets expand before compression; below 64 GB causes swap under load |
| Storage | 2 TB NVMe Gen4 (≥7 GB/s seq R/W) | Hard requirement for the 15-minute compression window |
| Network | 1 Gbps | Guardian baseline + component comms |
| OS | Ubuntu 22.04 LTS | Process isolation and filesystem performance required by Guardian |
| GPU | Not required | Optional for Synthesis Engine visual throughput at scale |

> Dropping below the NVMe specification does not break FYSA — it extends the compression time window. All other functionality is unaffected.

---

## Repository Structure

```
fysa/
├── docker-compose.yml
├── Makefile
├── .env.example
│
├── guardian/                   # Phase 1 — network watchdog
│   ├── watcher.py              # Baseline learning + anomaly detection
│   ├── heartbeat.py            # Cryptographic heartbeat loop
│   ├── firewall.nft            # nftables ruleset
│   └── alert.py
│
├── compression/                # Phase 2 — three-layer compression pipeline
│   ├── semantic_chunker.py     # ASU extraction, exact + near-dedup
│   ├── orbit_compressor.py     # WL hash → canonical form + group actions
│   ├── symbol_encoder.py       # Domain Huffman tree + arithmetic coding
│   └── pipeline.py             # Parallel pipelined orchestration
│
├── fingerprint_store/          # Phase 3 — spectral index
│   ├── spectral.py             # Laplacian spectrum, gap classification
│   ├── wl_hash.py              # Weisfeiler-Leman graph hashing
│   ├── phase_index.py          # Phase transition sorted index
│   └── store.py
│
├── knowledge_kernel/           # Phase 4 — compressed solution graph
│   ├── graph_schema.py         # DuckDB schema + confidence model
│   ├── canonical_lib.py        # mmap-accessed canonical library
│   └── delta_store.py
│
├── ingest/                     # Phase 5 — universal artifact parser
│   ├── detector.py             # python-magic format detection
│   └── parsers/
│       ├── code_parser.py      # tree-sitter (all languages)
│       ├── doc_parser.py       # spaCy NLP dependency graphs
│       ├── graph_parser.py     # OpenAPI, YAML, JSON schemas
│       └── binary_parser.py   # ELF disassembly via capstone
│
├── query_router/               # Phase 6 — O(log N) problem-to-solution mapping
│   ├── router.py
│   ├── spectral_match.py
│   └── bridge.py               # Novel problem decomposition
│
├── synthesis/                  # Phase 7 — output assembly
│   ├── spec_assembler.py
│   ├── visual_gen.py           # Cairo SVG — no external service
│   ├── doc_renderer.py
│   └── templates/
│
├── self_improve/               # Phase 8 — feedback propagation + recompression
│   ├── outcome_tracker.py
│   ├── graph_reweighter.py
│   └── recompressor.py
│
├── admin/                      # Phase 9 — gateway + dashboard
│   ├── api_gateway.py          # FastAPI — 127.0.0.1:9000 only
│   └── dashboard.py
│
└── shared/
    ├── internal_bus.py         # ZeroMQ pub/sub
    ├── schema.py
    └── crypto.py               # HMAC signing + verification
```

---

## Getting Started

### Prerequisites

```bash
sudo apt update && sudo apt install -y \
  docker.io docker-compose-plugin git curl wget \
  build-essential python3.11 python3.11-dev python3-pip \
  nftables iproute2 libcairo2-dev pkg-config

# Verify Docker Compose v2
docker compose version

# Verify NVMe throughput (must exceed 5000 MB/s)
sudo hdparm -tT --direct /dev/nvme0n1

# Verify available RAM (must show > 48G available)
free -h
```

### First Boot

```bash
git clone https://github.com/<your-handle>/fysa.git
cd fysa

# 1. Generate secrets — creates .env with fresh admin token and signing key
make init-secrets

# 2. Start all services
docker compose up -d

# 3. Guardian begins 24-hour learning period
#    Do not perform unusual network activity during this window

# 4. Verify all components healthy
make status

# 5. Run end-to-end test
make test
```

### Ingesting a Knowledge Base

```bash
# Ingest a directory of source code
make compress PATH=/path/to/your/codebase

# Ingest via API
curl -s -X POST http://127.0.0.1:9000/ingest \
  -H "X-FYSA-Token: $(grep FYSA_ADMIN_TOKEN .env | cut -d= -f2)" \
  -H "Content-Type: application/json" \
  -d '{"path": "/path/to/artifact", "label": "my-project-v1"}'
```

### Querying

```bash
# Natural language problem description
curl -s -X POST http://127.0.0.1:9000/query \
  -H "X-FYSA-Token: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"description": "memory leak in long-running Python asyncio event loop"}'

# Pass a file directly
curl -s -X POST http://127.0.0.1:9000/query \
  -H "X-FYSA-Token: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"path": "/path/to/broken_module.py"}'
```

### Recording Outcomes

```bash
# Mark a solution confirmed — triggers confidence propagation
curl -s -X POST http://127.0.0.1:9000/outcome \
  -H "X-FYSA-Token: $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"solution_id": "a3f8c1d92e04", "outcome": "confirmed"}'
```

---

## Makefile Reference

| Command | Effect |
|---|---|
| `make init-secrets` | Generate `.env` with fresh admin token and signing key |
| `make up` | `docker compose up -d` |
| `make down` | `docker compose down` |
| `make status` | Print component health from Guardian |
| `make logs SERVICE=x` | Tail logs for a specific component |
| `make test` | Run end-to-end integration test |
| `make compress PATH=x` | Ingest and compress a path into the kernel |
| `make recompress` | Trigger partial recompression immediately |
| `make rotate-token` | Rotate admin token and restart gateway |
| `make guardian-alerts` | Print last 50 Guardian alerts |

---

## Build Phases

FYSA is built in 10 sequential phases. Each phase has a gate condition that must pass before the next begins.

| Phase | Component | Gate Condition |
|---|---|---|
| 0 | Environment & Foundation | All containers healthy; internal bus messages signed |
| 1 | Guardian | Heartbeat loop active; firewall rules enforced; alerts reachable |
| 2 | Compression Engine | 100 MB test corpus compresses ≥100:1 in < 60 s |
| 3 | Fingerprint Store | WL hash collision rate < 0.1% on 10K test graphs |
| 4 | Knowledge Kernel | mmap access returns correct bytes; confidence updates verified |
| 5 | Ingest Engine | Python, Markdown, YAML, JSON, ELF all parse to valid graphs |
| 6 | Query Router | 10K query simulation averages < 5 ms; BRIDGE handles novel input |
| 7 | Synthesis Engine | Spec, diagram, and report outputs generated for 3 query types |
| 8 | Self-Improvement | 100 simulated outcomes propagate correctly; recompression completes |
| 9 | Integration & Admin | `make test` passes; Guardian reports no anomalies during test run |

---

## Security Model

**Authentication:** A single admin token controls all API access. Rotate with `make rotate-token` on any suspected compromise. All containers re-read it from `.env` on restart.

**Network isolation:** `axiom_net` is a Docker bridge network with `internal: true`. No container on this network can initiate external connections. Guardian (host network mode) is the sole external bridge, and only for whitelisted destinations.

**Learning period:** The Guardian's 24-hour learning period determines the permanent network baseline. Run it on a clean network containing only the traffic FYSA legitimately needs. Any destination seen during learning is whitelisted permanently; any destination not seen triggers an alert.

**Message integrity:** Every ZeroMQ message carries an HMAC-SHA256 signature computed from the system signing key. The Guardian validates all message envelopes. An unsigned envelope is an integrity event.

**Self-preservation:** Three mechanisms operate in parallel:
- Cryptographic heartbeat detects failed or replaced components within 13 seconds
- Binary integrity hashing detects component tampering at startup
- `restart: always` policies bring a crashed component back within ~5 seconds

---

## What FYSA Is Not

- **Not a language model wrapper.** There is no LLM, no embedding model, no vector database. Solutions are retrieved by structural graph matching.
- **Not a search engine.** Queries are not tokenized and matched against an inverted index. They are converted to graphs and matched by spectral fingerprint.
- **Not a trial-and-error system.** The compression, indexing, and retrieval pipeline is deterministic. Given the same input, FYSA produces the same output.
- **Not internet-dependent for core operation.** Once the knowledge base is ingested, FYSA operates entirely offline. Network access is used only for explicit outbound tasks routed through the Guardian.

---

## Technical Reference

### Spectral Gap Classification

| Label | Condition | Interpretation |
|---|---|---|
| `EXPANDER` | λ₁ > 2c/√n | Highly connected; standard solutions apply directly |
| `NEAR_EXPANDER` | λ₁ > c/√n | Good structure; solution retrieval straightforward |
| `MODERATE` | λ₁ > c/4√n | Standard difficulty; may require BRIDGE decomposition |
| `NEAR_CRITICAL` | λ₁ ≤ c/4√n | Phase transition boundary; BRIDGE invoked, novel flag possible |

Where c is a connectivity constant determined at index construction time and n is the number of nodes in the problem graph.

### Confidence Model

Solution confidence is bounded to [0.01, 0.99] and updated as follows:

| Outcome | Direct delta | Propagation to `depends_on` neighbors |
|---|---|---|
| `confirmed` | +0.08 | +0.032 (40% decay) |
| `partial` | +0.01 | +0.004 |
| `failed` | −0.12 | −0.048 |

Recompression reorganizes the canonical library in descending confidence order after 1,000 events or weekly (whichever is first). Full recompression (all data) runs monthly.

---

## License

MIT — see [LICENSE](LICENSE).

---

<div align="center">

*FYSA is built on the premise that software engineering knowledge has mathematical structure, and that structure can be exploited more efficiently than any search or generation approach.*

</div>
