# CoAnalyst

**CoAnalyst is a research analyst for OT/IT security alerts.** It is built with
LangGraph: it retrieves Elastic Security records, analyzes the selected evidence
and, in standby mode, holds each verdict for human review before it is kept.
The runtime lives in the `KisteGraph/KisteAgent` directory.

## Try the evidence workbench

The workbench shows which alerts reach the analyst when its context window
holds only three records. You advance a fictional shift and watch an older
critical record drop out of the three most recent ones. Then you switch on the
severity reserve, which keeps that record and gives up a newer low-severity
one instead. Finally, you keep or discard a prewritten sample verdict.

With **Python 3.10+**, from a clone or a downloaded source archive:

```bash
python3 -m workbench
```

Then open **http://127.0.0.1:8765** and stop the server with `Ctrl-C`.
The demo needs no dependencies, credentials, model or Elasticsearch, and it
serves only its own assets and fictional records on loopback.

The retention step calls the **same function that CoAnalyst uses**,
[`severity_aware_retain`](KisteGraph/KisteAgent/alert_retention.py). However,
the input queries are local stand-ins and the verdict is prewritten. The review
controls therefore stay in the page: they illustrate a decision without running
the operational graph or sending anything to a model provider.

At the end of the fixture, the three context slots hold:

| Mode | Slot 1 | Slot 2 | Slot 3 |
|---|---|---|---|
| Recency only | A-022, low | A-021, low | A-020, low |
| Severity reserve | A-022, low | A-021, low | **A-017, critical** (older, retained) |

If the default port is taken, use `python3 -m workbench --port 8766`. In
addition, for machine-readable evidence, `python3 -m workbench --export` prints the selection
at every replay step as JSON.

## Choose a path

| | Evidence workbench | Research runtime |
|---|---|---|
| Purpose | Inspect retention and a sample review decision | Analyze alerts from a configured Elastic cluster |
| Data | Six fixed fictional records | A deployment-specific alert index |
| Services | None | Elasticsearch and an LLM backend |
| Entry point | `python3 -m workbench` | [`langgraph.json`](KisteGraph/KisteAgent/langgraph.json), which points to `agent.py:graph` |
| Tested in this repository | Helper function, HTTP boundary, browser interactions | Graph compilation; live integrations need the operator's own services |

The runtime runs **from source**. The current `kiste-agent` package metadata
still packages a LangGraph starter module, so a built wheel does not contain a
runnable CoAnalyst. Instead, use the configured graph and the
[runtime guide](KisteGraph/KisteAgent/README.md).

## How the analyst is organized

An assistant node reads the operator's request and routes it to one of four
modes. Each mode then returns its result to the operator.

1. **Chat** explains evidence that is already in the conversation.
2. **Custom query** builds an Elastic query, retrieves the records and analyzes them.
3. **Standby** waits for new alerts, retrieves and analyzes them, and then stops
   at a human review gate.
4. **Counter-reconnaissance** runs a gated investigation of a target.

The standby review node is `review_gate_S` in
[`agent.py`](KisteGraph/KisteAgent/agent.py). When the reviewer rejects a
verdict, it is removed from the conversation state. The workbench, by
contrast, uses its own in-page illustration of that decision.

The source contains three defensive boundaries:

- **Target validation (M1)** binds an investigation target to the indicators of
  the alert it came from and checks its resolved addresses against protected
  ranges.
- **Severity-aware retention (M2)** includes the reserve records first, then fills
  the remaining slots with the most recent records, and sorts the result newest
  first. It merges the inputs it is given; it does not infer severity itself.
- **Instruction and data separation (M3)** keeps the trusted analysis
  instructions in the system role and places alert content in a separate,
  delimited user message. In addition, the standby path requires an explicit
  human review.

For details, see [the runtime security posture](KisteGraph/KisteAgent/README.md#security-posture);
in addition, to report a vulnerability, see [SECURITY.md](SECURITY.md). These mechanisms and
the fictional replay show how the defenses work; they do not measure a
detection or mitigation effect.

## Source map

| Start here | Responsibility |
|---|---|
| [`workbench/`](workbench) | Local synthetic demo, its HTTP routes and browser assets |
| [`alert_retention.py`](KisteGraph/KisteAgent/alert_retention.py) | Dependency-free retention merge shared by the demo and the runtime |
| [`agent.py`](KisteGraph/KisteAgent/agent.py) | Runtime state, router, retrieval, analysis and review nodes |
| [`mitigations.py`](KisteGraph/KisteAgent/mitigations.py) | Defensive boundaries and compatibility exports |
| [`tests/`](tests) | Workbench behavior and browser flows |
| [`unit_tests/`](KisteGraph/KisteAgent/tests/unit_tests) | Loads the graph declared in `langgraph.json` |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Checks, fixture contract and change boundaries |

## Verify it

The dependency-free tests:

```bash
python3 -m unittest discover -s tests -v
```

For the browser tests, install **Node.js 24+** first:

```bash
npm ci
npx playwright install chromium
npm run test:browser
```

In Chromium, these tests run the full replay, review and reset flow, the
keyboard controls, a failed load and its retry, and the layout at 1440, 390 and
320 CSS pixels. In addition, the [Verify workflow](.github/workflows/verify.yml)
compiles the configured graph with the locked runtime dependencies. Live
Elasticsearch, model responses and operational outcomes are not covered by
these checks and need their own.

## Publications

- **WFCS 2026 (Work-in-Progress):** *CoAnalyst: An Agentic, LLM-Based
  Cybersecurity Analyst for Industrial Control Systems*, Çil, Rahmani,
  Sikora.
- **SHIELD-AI 2026 (ECML PKDD Workshop):** *When the Analyst Scans for the
  Attacker: Subverting Agentic LLM Security Operations in OT Networks*,
  Rahmani, Çil, Sikora.

This repository was called AutoMCP until December 2026. The earlier MCP servers
and the first command-line prototype are preserved at the tag
[`legacy-pre-cleanup-2026-07-09`](https://github.com/bIackr0se/CoAnalyst/tree/legacy-pre-cleanup-2026-07-09).

CoAnalyst is MIT licensed; see [LICENSE](LICENSE). The runtime also keeps the
[LangChain starter license](KisteGraph/KisteAgent/LICENSE).
