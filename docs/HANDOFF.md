# HANDOFF — One page: what is open, and where to start

> **Status:** Proposed · **Version:** 1.0.1 · **Last updated:** 2026-11-29 · **Owner:** Roshan Sahu
> **Repository state:** Greenfield. Documentation suite frozen at 1.0.0; nothing is built.

**Purpose.** Hand the suite over: the open items that are still open, and the first three tasks to execute.
**Scope.** Handoff only. Sequencing in [PHASES.md](PHASES.md); decisions in [DECISIONS.md](DECISIONS.md); licences in [LICENSES.md](LICENSES.md).

---

## 1. State at freeze

| Item | Value |
|---|---|
| Clause gate | **151/151** clauses with a test · **151/151** with a screen · 0 uncovered · 0 unscreened · exit 0 |
| Other gates | traceability gaps **0** · links 948/0 · ids 0 · markers 16/16/0 · mermaid 37/37 · duplicate sentences 0 · literal checks 47/47 |
| Tests defined | 361 TC rows, of which 238 carry a `Covers` list |
| Code | none. Every task in [PHASES.md](PHASES.md) is `Proposed` |

## 2. Open items

### 2.1 Unvalidated numbers — `D-176`–`D-186`

Each is an **initial value, unvalidated** and must not be quoted as a measurement. Each is closed by its phase measuring it on the reference device and either confirming or amending the figure.

| Decision | Number asserted | Test | Validating phase |
|---|---|---|---|
| `D-176` | cold start to first frame **1,200 ms** | `TC-PERF-01` | PH-11 |
| `D-177` | scroll frame **≤16.6 ms**, ≤1% janky, at 10k and 50k items | `TC-PERF-02` | PH-11 |
| `D-178` | DB open **120 ms**, migration total **400 ms** | `TC-PERF-05` | PH-11 |
| `D-179` | editor open **≤400 ms** for a 100 KB note | `TC-ED-04` | PH-06 |
| `D-180` | credential-change cost (digest equality + verify window) | `TC-SEC-10` | PH-03 |
| `D-181` | undo depth **100 ops/document** | `TC-ED-06` | PH-04 |
| `D-182` | backup **200 MB in 25 s** | `TC-BK-03` | PH-09 |
| `D-183` | export **100 notes to ZIP in 3 s** | `TC-EXP-04` | PH-09 |
| `D-184` | search **≤2 concurrent queries** over 10 keystrokes, 250 ms debounce | `TC-SRCH-06` | PH-08 |
| `D-185` | archive ratio guard **200:1** | `TC-TOOL-11` | PH-07 |
| `D-186` | fetch cap **1/s/domain, 20/min, 8 s timeout, 3 redirects** | `TC-CAP-15` | PH-05/PH-06 |

### 2.2 Licence items

| Item | State | Blocking |
|---|---|---|
| `LIB-04` SQLCipher for Android | verdict *Compatible with conditions* — the exact artefact licence must be confirmed at build | nothing yet; confirm at PH-02 |
| `LIB-11` EPUB parser | **`Unverified`** — no permissive artefact chosen yet | **blocks `PH-06-09`**; decide before that task opens |

### 2.3 Undecided choices — `L-01`–`L-08`

| ID | Choice | Needed by |
|---|---|---|
| `L-01` | Project licence (Apache-2.0 / MIT / GPL-3.0) | publishing the repository |
| `L-02` | Markdown renderer selection | `PH-06-02` |
| `L-03` | EPUB parser artefact | `PH-06-09` |
| `L-04` | DOCX library size acceptance | `PH-06-11` |
| `L-05` | zip4j for AES ZIP | `TL-26` password option |
| `L-06` | BIP-39 wordlist | `D-142` Recovery Key |
| `L-07` | RAR reader | `TL-32` |
| `L-08` | SQLCipher artefact licence confirmation | `PH-02-02` |

### 2.4 Cost

The **Play Developer registration carries a one-time fee** — see `OQ-4` in [DECISIONS.md](DECISIONS.md). It is not reserved and not budgeted here; "free to build" is true of the code and CI only. Publishing is blocked until the account exists.

### 2.5 One honest limitation of the frozen gate

`D-195` declares that `CF-11.a` ("Unlimited nesting") and `CF-14.a` ("Many-to-many, unlimited") cannot be proven literally — no test can prove the absence of a limit — and must be reported **`partial`**, tested by proxy at folder depth 20 and 500 tag applications.

The frozen clause gate has **no `partial` state**: it prints only `+`/`-`. Both clauses therefore read as **covered** in the run below, because `TC-ORG-01`'s Covers cell lists `CF-11.a` and `SCR-06` names it. The gate is not lying about what it measured; it is measuring a weaker thing than `D-195` requires. Whoever builds the gate in code should add a third state and mark these two `partial`, so the pass count and the decision agree.

## 3. First three tasks to start with

All three are in **PH-00 Foundations**, which has no dependencies. Do them in this order; none may be skipped.

| # | Task | Acceptance test |
|---|---|---|
| 1 | **`PH-00-01`** Create the Gradle multi-module skeleton per [ARCHITECTURE.md](ARCHITECTURE.md) §3, with version catalogs | `./gradlew projects` lists all 15 modules and the architecture check passes |
| 2 | **`PH-00-03`** Configure detekt, ktlint, lint, coverage and StrictMode | `./gradlew check` fails on a deliberately added violation |
| 3 | **`PH-00-07`** Test fixture builders, `FixedClock`, marker string | a fixture generates 1,000 items deterministically |

**Why these three.** `PH-00-01` fixes the module boundaries every later task imports from. `PH-00-03` must precede any real code, because a lint gate added after 15 modules exist is a rewrite, not a configuration change — and it is the check that makes every later task's "done" mean something. `PH-00-07` gives the deterministic fixtures that 238 `Covers` rows depend on; without it the first tests would invent their data.

**What "done" means.** The named acceptance test is written first, fails for the right reason, then passes. A task whose test cannot fail is not done.
