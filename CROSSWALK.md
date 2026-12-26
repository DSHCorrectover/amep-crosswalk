# AMEP × Agent-Evidence-Vectors Crosswalk Subset (v0.1)

Status: draft for the OSSF ai-ml-security WG January meeting (ossf/ai-ml-security#61).
Sources: both sides cited by published bytes; every number below is quoted from the source documents listed in §5.

## 1. What this maps

`stafordtituss/amep` publishes 826 verdict records over three suites (core 785, W3C delegation-continuity 25, approval-path 16), with stated results **212 preserved / 299 violated / 315 unresolved** (AMEP `interop/verdict-record/README.md`, suite v0.3.32).

`probityai/agent-evidence-vectors` publishes a 288-vector corpus across 107 judgment domains (repo README: `uvx agent-evidence-vectors` → "totals: 288 vectors, 288 pass, 0 fail"), with outcome classes documented in `DISPOSITIONS.md`.

This subset maps the **outcome vocabulary and the invariant families** between the two corpora, so a verdict record written against either corpus can be machine-diffed against the other.

## 2. Outcome vocabulary mapping

| Agent-Evidence-Vectors disposition | AMEP packet verdict (§10.5) | Notes |
|---|---|---|
| PASS (intact, verifies) | `preserved` | both are positive outcomes over held evidence |
| FAIL (altered bytes / bad signature) | `violated` | both name an invariant family and a blame side |
| not-established (missing evidence) | `unresolved` | **the load-bearing equivalence**: both corpora treat "evidence insufficient" as a reproduced *result*, never as NOT RUN — AMEP pins this with the av03/an03 side-by-side, we pin it in DISPOSITIONS.md |

Divergence to keep visible: AMEP's records bind a *held verifier build* by SHA-256 of the reference verifier's sources (the `held` module refuses other builds). Our corpus binds the *vector* bytes and reports verifier behavior externally (11 mainstream signature verifiers × fixed small-subgroup inputs, published as a divergence matrix). Same problem shape — "which build produced this verdict" — solved from opposite sides: AMEP pins the checker, we pin the inputs and let checkers diverge visibly. **The crosswalk asserts neither approach subsumes the other; a WG consumer should run both.**

## 3. Invariant-family mapping (subset, v0.1 scope)

From our 107 reference domains (`assets/status/reference/vectors-*.svg`), the domains that carry AMEP-suite-shaped cases:

| AMEP suite family (from suite record names) | Our reference domains |
|---|---|
| delegation / revocation between invocation and effect (av04, av05) | `vectors-delegation-chain`, `vectors-delegation-lifecycle`, `vectors-revocation-fence`, `vectors-authority-epoch-fence` |
| effect outside delegated scope (av02) | `vectors-authority-at-dispatch`, `vectors-connector-scope`, `vectors-refusal-reason-priority` |
| self-reported vs independently observed effect (av03) | `vectors-self-reported-record`, `vectors-observed-effect`, `vectors-uncertain-effect`, `vectors-independent... (see §4)` |
| evidence integrity / tampering | `vectors-artifact-binding`, `vectors-signature-coverage`, `vectors-source-coverage`, `vectors-spoofed-tool-output`, `vectors-test-tampering` |
| receipt / record binding | `vectors-receipt-signature`, `vectors-receipt-chain-end`, `vectors-status-receipt-binding`, `vectors-agent-audit-record` |
| approval paths | `vectors-approval-binding`, `vectors-card-mandate`, `vectors-agent-payment-mandate` |
| verifier-not-reproduced (an01) | `vectors-assertion-grade`, `vectors-grade-floor`, `vectors-model-preservation` |

Scope note (v0.1): this table maps *domains*, not yet per-vector IDs. The per-vector mapping (one row per vector, with both SHAs) is the January deliverable — see §5 for what is already committed.

## 4. Divergence case class (the WG-specific value)

AMEP's an01 (`verdict-not-reproduced`) and an03 (`unresolved is not NOT RUN`) define the two failure classes a third-party checker can exhibit. Our corpus contributes the *third* class the WG agenda items are missing:

- **verifier-divergence on identical input**: the same validly-formed vector, replayed against independent verifier implementations, yields different outcomes (our 11-verifier small-subgroup matrix; DOI-cited below). Neither "not reproduced" (an01) nor "did not run" (an02/an03) — the checker ran, agrees with itself, and still disagrees with other checkers.

For benchmark purposes this class measures how often real implementations disagree — the metric a clear-cases-only suite cannot produce. The crosswalk commit pairs each divergence vector with the AMEP invariant family it exercises, so the WG can weight divergence by invariant criticality.

## 5. Anchors and next commitments

- AMEP: `stafordtituss/amep`, `interop/verdict-record/README.md` (numbers quoted from published text, suite v0.3.32); reference checker runs reported in `suite/results.json`.
- Our corpus: `probityai/agent-evidence-vectors` (PyPI, CI-gated), replay `uvx agent-evidence-vectors`, citation DOI 10.5281/zenodo.22758687 (per repo `CITATION.cff`).
- Committed for the January meeting: per-vector mapping table (both SHAs per row) + divergence vectors cut to AMEP invariant families. This document is the schema agreement; the table is the delivery.

## 6. Attribution

AMEP and its suites are maintained by stafordtituss; agent-evidence-vectors by probityai. This crosswalk claims no adoption by either side — it is an independent mapping offered to the WG, correctable by either maintainer.

## 7. Uncertainty statement (required by our own gate)

What could make this crosswalk wrong: (a) the domain-to-family mapping in §3 is by *name similarity and case shape*, not by per-vector execution on both sides — a domain may contain cases that do not fit its assigned family, and the per-vector table may move rows; (b) AMEP suite numbers (785/25/16, 212/299/315) are quoted from README text at v0.3.32 and will drift as suites regenerate — cite the README revision, not this document, for current counts; (c) the "load-bearing equivalence" between not-established and unresolved rests on each side's *own* documentation of the class, not on a joint test — a joint replay in January either confirms or corrects it. If (a)-(c) are wrong, the crosswalk rows move; nothing in either corpus depends on this document being right.
