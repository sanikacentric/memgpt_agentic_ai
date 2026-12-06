# Engineering Memory for AI Agents: MemGPT × MemoryOS

A production-oriented Python reference implementation of persistent, hierarchical memory for stateful AI agents, inspired by MemGPT and MemoryOS and the Stanford CS329Z: Engineering AI Agents course.

## Overview

LLMs have finite context windows. Sending an entire conversation history on every request increases token consumption and can introduce irrelevant information. This project demonstrates how an agent can retrieve relevant historical context, manage recent messages and retain approved durable facts without retraining the underlying model.

**RAG supplies knowledge. Memory supplies continuity. Tools supply actions. Governance constrains all three.**

## Research foundations

### MemGPT

[MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) introduces operating-system-inspired virtual context management. The context window resembles RAM, while external memory resembles persistent storage.

| Component | Purpose |
|---|---|
| System instructions | Read-only agent rules |
| Working context | Editable active information |
| FIFO queue | Recent messages; oldest entries leave first |
| Recall storage | Historical conversations searchable by text and date |
| Archival storage | Persistent information for semantic retrieval |
| Function executor | Executes memory tool requests |
| Queue manager | Manages recent messages and context space |

MemGPT enables the LLM to request memory operations through tools. It is an agent architecture, not a new foundation model.

### MemoryOS

[MemoryOS](https://arxiv.org/abs/2506.06326) introduces hierarchical memory inspired by human memory.

| Tier | Purpose |
|---|---|
| STM — Short-Term Memory | Recent dialogue pages |
| MTM — Medium-Term Memory | Related historical dialogue segments |
| LPM — Long-Term Persona Memory | Durable profiles, knowledge and traits |

MemoryOS uses heat to prioritize medium-term memory updates to long-term memory. This notebook implements a simplified, approval-gated promotion mechanism based on retrieval frequency and recency, not the original paper's exact algorithm.

## Hybrid architecture

```mermaid
flowchart TD
    A[Authenticated request] --> B[Current authorization]
    B --> C[Memory manager]
    C --> D[STM: session FIFO]
    C --> E[MTM: historical pages]
    C --> F[LPM: approved durable facts]
    D --> G[Bounded context assembly]
    E --> G
    F --> G
    G --> H[LLM adapter]
    H --> I[Validated memory tool requests]
    I --> B
    D -. FIFO eviction .-> E
    E -. Approved heat-based promotion .-> F
```

All three tiers use SQLite in the local implementation. The model integration is simulated; the graph illustrates the intended control flow rather than a deployed live LLM service.

## Repository structure

```text
.
├── README.md
└── Agentic_AI_Memory_MemGPT_MemoryOS.ipynb
```

## Getting started

Requirements: Python 3.10+ and a Jupyter-compatible environment. The core implementation uses only Python standard-library modules and SQLite. No API key, external database or paid LLM is required.

```bash
python -m venv .venv
```

Activate the environment on macOS/Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install Jupyter and launch the notebook:

```bash
python -m pip install jupyterlab
python -m jupyterlab Agentic_AI_Memory_MemGPT_MemoryOS.ipynb
```

Select **Run All Cells**. Alternatively, open the notebook in VS Code with the Python and Jupyter extensions or upload it to Google Colab.

## Implementation

| Component | Responsibility |
|---|---|
| `Identity` | Tenant, user and session identity |
| `Config` | Memory limits, expiration, heat threshold and retrieval budget |
| `Policy` | Local scope authorization |
| `MemoryStore` | SQLite storage, indexes and transactions |
| `MemoryManager` | Memory writes, retrieval, eviction and promotion |
| `MemoryTools` | Validated, identity-bound search and recall tools |
| `build_messages` | Authorized context assembly |
| `make_graph` | Optional LangGraph integration adapter |

### Example

Run the implementation cells before executing this example:

```python
store = MemoryStore()
policy = Policy()
manager = MemoryManager(store, policy)
user = Identity('enterprise', 'alice', 'session-1')
policy.set('enterprise', 'alice', {'consumer'})

manager.remember(
    user, 'consumer', 'preferences',
    'Prefer concise consumer insight summaries',
    approved=True,
)
records = manager.retrieve(user, 'consumer insight summaries')
print(records)
```

The approval flag represents a trusted application decision, not permission that an LLM can grant itself. By default, `MemoryStore()` uses an in-memory database; supply a local database path for persistence across process restarts. Do not use real restricted data in this demo.

### Default configuration

| Setting | Default |
|---|---:|
| STM page limit | 4 |
| Standard TTL | 3,600 seconds |
| Durable TTL | 30 days |
| Heat threshold | 2.0 |
| Top-k | 5 |
| Character budget | 12,000 |
| Scan limit | 1,000 |

### Memory lifecycle

1. Store a page with identity, scope, topic and expiration metadata.
2. Move older STM pages to MTM when the session limit is exceeded.
3. Retrieve recent context and relevant authorized historical records using lexical similarity.
4. Update retrieval counts and evaluate heat for approved facts.
5. Promote eligible approved facts to LPM.
6. Exclude expired or unauthorized records from retrieval.

### LLM and LangGraph integration

The implemented tools allow `search_memory` and `recall_memory`. Model-controlled archival writes are intentionally disabled. The optional `make_graph` adapter accepts a memory manager, verified identity and model-call function. Install LangGraph separately if experimenting with the adapter; it was not executed in the offline tests.

## Security and governance

- Tenant, user and session isolation; scope-based authorization.
- Current authorization checks during retrieval and context assembly.
- Parameterized SQL, transactional writes and local locking.
- Explicit approval for durable memory promotion.
- Expiration and ownership-aware deletion.
- Validated tool arguments and metadata-only logging.
- Retrieved memories must be treated as untrusted data, never system instructions.

A user must not receive previously stored restricted information after their access is revoked. Production deployments must enforce this across caches, checkpoints, source systems and response delivery.

## Automated tests

The notebook's recorded execution reports **8 tests passed**. Coverage includes FIFO and promotion, unapproved promotion prevention, isolation, revocation, expiry, deletion, tool validation and context limits. Run the notebook again to reproduce the test results. These tests do not establish production security certification.

## Production deployment roadmap

| Area | Local reference | Production recommendation |
|---|---|---|
| Authentication | Local identity object | Verified OIDC/JWT and authoritative RBAC |
| Short-term memory | SQLite | Redis or equivalent authorized session cache |
| Persistent memory | SQLite | Encrypted managed transactional database |
| Semantic retrieval | Lexical similarity | Approved embeddings and filtered vector index |
| Context budget | Character limit | Provider-specific tokenizer and full prompt budget |
| Reliability | Local lock and transactions | Distributed concurrency, idempotency, deadlines and retries |
| Observability | Metadata logging | Metrics, traces and access audit events |
| Revocation | Local policy checks | Policy versioning, cache invalidation and delivery-time enforcement |
| Memory quality | Simple heat and approval | Provenance, deduplication, correction and poisoning defenses |

## Limitations

This is an independent educational reference implementation, not an exact reproduction of either research project or a production-certified service. It does not implement neural embeddings, exact research heat/segmentation algorithms, agent persona profiles, row-level ACLs, real LLM execution or distributed deployment. The optional LangGraph integration is untested. Character budgeting is not exact token budgeting. Local deletion does not guarantee erasure from backups or database remnants. Distributed revocation and in-flight request handling require additional engineering and security review.

## References

- Packer et al., [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).
- Kang et al., [MemoryOS](https://arxiv.org/abs/2506.06326).
- [Letta](https://github.com/letta-ai/letta) — the project evolved from MemGPT.
- Stanford CS329Z: Engineering AI Agents — lecture slides supplied as architectural inspiration.

## License

No license has been selected for this repository. Choose an appropriate license before public distribution.
