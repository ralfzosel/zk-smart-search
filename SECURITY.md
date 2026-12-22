# Security

## CVE-2026-9856 (Transformers `save_pretrained` path traversal)

**Advisory:** [GHSA-xrqw-3rrv-vx5w](https://github.com/advisories/GHSA-xrqw-3rrv-vx5w)  
**Severity:** High  
**Affected package:** `transformers` through 5.8.x (fixed in 5.10.0; that release was yanked, later 5.x builds include the fix)

### Impact on zk-smart-search

`transformers` is a **transitive dependency** of `sentence-transformers`, used only to load the local `all-MiniLM-L6-v2` embedding model. This project does **not** call `save_pretrained()`, and indexer startup sets `HF_HUB_OFFLINE=1` so Hub downloads are not re-checked on every run.

The advisory requires loading a tokenizer or processor from an untrusted Hub repository and then saving it. That path is not used here.

**Practical risk for this deployment: low.**

### Mitigation

- Raised the `transformers` constraint floor to `>=5.10.0` (raised to `>=5.25.0` on 2026-12-22, resolved to 5.27.1; this also covers CVE-2026-145808 in the `transformers serve` command, which is not used here).

## CVE-2026-52870 (MCP Python SDK / experimental tasks)

**Advisory:** [GHSA-hvrp-rf83-w775](https://github.com/advisories/GHSA-hvrp-rf83-w775)  
**Severity:** High  
**Affected package:** `mcp` 1.23.0–1.27.1

### Impact on zk-smart-search

This project runs the MCP server over **stdio** and does **not** enable the experimental tasks feature. The advisory concerns cross-client access to task handlers on multi-session servers.

**Practical risk for this deployment: low.**

### Mitigation

- Upgraded to `mcp>=1.27.2` (resolved to 1.28.1).

## ChromaDB Python FastAPI server (CVE-2026-45829, CVE-2026-45830, CVE-2026-45831, CVE-2026-45833)

These advisories all apply to ChromaDB's **networked Python FastAPI server** (auth, multi-tenant RBAC, and HTTP collection-update APIs). There is still **no patched `chromadb` release** (latest: 1.5.9).

| CVE | Advisory | Severity | Issue |
|---|---|---|---|
| CVE-2026-45829 | [GHSA-f4j7-r4q5-qw2c](https://github.com/advisories/GHSA-f4j7-r4q5-qw2c) | Critical | ChromaToast on the FastAPI server |
| CVE-2026-45830 | [GHSA-2wm9-hf6c-p5cr](https://github.com/advisories/GHSA-2wm9-hf6c-p5cr) | High | Authenticated users can read/write any tenant's collection |
| CVE-2026-45831 | [GHSA-xph7-9rjv-w5fr](https://github.com/advisories/GHSA-xph7-9rjv-w5fr) | High | `SimpleRBACAuthorizationProvider` ignores tenant/database/collection scope |
| CVE-2026-45833 | [GHSA-36p7-vc44-83pf](https://github.com/advisories/GHSA-36p7-vc44-83pf) | Critical | Code injection via collection update + `trust_remote_code` on `/api/v2/.../collections/{id}` |

**Affected package:** `chromadb` 0.4.17–1.5.9 (RBAC issue from 0.5.0)

### Impact on zk-smart-search

This project uses ChromaDB only as an **embedded local store** via `PersistentClient` (index at `~/.zkss_index`). It does **not** start or expose ChromaDB's HTTP API, enable SimpleRBAC, or accept remote collection-update payloads.

The MCP server uses stdio transport and is unrelated to ChromaDB's network API.

Re-checked on 2026-12-22: indexing and searching two test notes loaded no `chromadb.server` module and opened no listening port.

**Practical risk for this deployment: low.**

### Mitigation

- No patched `chromadb` release is available yet (latest: 1.5.9).
- Do not expose ChromaDB's FastAPI server if deploying ChromaDB separately in the future; prefer the Rust-based `chroma run` frontend.
- Upgrade `chromadb` as soon as a fixed version is published.

## orjson (CVE-2026-111182, CVE-2026-120506, CVE-2026-111189)

There is **no patched `orjson` release** (affected through 3.13.0, checked 2026-12-22).

| CVE | Advisory | Severity | Issue |
|---|---|---|---|
| CVE-2026-120506 | [GHSA-x24x-6cph-g679](https://github.com/advisories/GHSA-x24x-6cph-g679) | Critical | `dumps()` can write past its buffer when closing nested arrays |
| CVE-2026-111182 | [GHSA-8w9h-qcf8-jg86](https://github.com/advisories/GHSA-8w9h-qcf8-jg86) | High | `loads()` can reuse the wrong object key after a hash collision |
| CVE-2026-111189 | [GHSA-xx49-6mph-j9xm](https://github.com/advisories/GHSA-xx49-6mph-j9xm) | Medium | `loads()` reads freed memory when given a released memoryview |

### Impact on zk-smart-search

`orjson` is a **transitive dependency** of `chromadb`, which calls it only in its HTTP client and its FastAPI server. This project uses neither. In a real run (index two test notes, search them, search through the MCP tool) `orjson.loads()` and `orjson.dumps()` were called 0 times.

**Practical risk for this deployment: low.**

### Mitigation

- Upgrade `orjson` as soon as a fixed version is published.

## CVE-2025-3000 (PyTorch / `torch.jit.script`)

**Advisory:** [GHSA-rrmf-rvhw-rf47](https://github.com/advisories/GHSA-rrmf-rvhw-rf47)  
**Severity:** Low (GitHub-reviewed)  
**Affected package:** `torch` through 2.12.1 (fixed in 2.13.0)

### Impact on zk-smart-search

`torch` is a **transitive dependency** of `sentence-transformers`, used only for local embedding inference. This project does **not** call `torch.jit.script` or otherwise use TorchScript.

**Practical risk for this deployment: low.**

### Mitigation

- Resolved: the constraint is `torch>=2.13.0,<2.14` and 2.13.0 is installed (checked 2026-12-22).

### Reporting vulnerabilities in zk-smart-search

Open an issue or contact the repository owner directly.
