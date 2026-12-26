# amep-crosswalk

Crosswalk between [AMEP](https://github.com/stafordtituss/amep) verdict-record outcomes (preserved / violated / unresolved, 826 records across three suites) and the [agent-evidence-vectors](https://github.com/probityai/agent-evidence-vectors) corpus (288 vectors, 107 judgment domains, dispositions in `DISPOSITIONS.md`).

- `CROSSWALK.md` — the schema agreement: outcome-vocabulary mapping, invariant-family mapping (v0.1, domain level), the third divergence case class, and an explicit uncertainty statement (§7).
- Offered to the OSSF ai-ml-security WG for the January meeting; ref [ossf/ai-ml-security#61](https://github.com/ossf/ai-ml-security/issues/61).
- Next deliverable (January): per-vector mapping table with both sides' SHAs, and divergence vectors cut to AMEP invariant families.

**Attribution**: AMEP by stafordtituss; agent-evidence-vectors by probitai/probityai ecosystem. This crosswalk claims no adoption by either side — it is an independent mapping, correctable by either maintainer.

License: MIT (code), CC0 (mapping data).
