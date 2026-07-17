# ISTQB GenAI Conformance Map (maintainer-facing)

**This file is a design contract, not a runtime reference.** The skill does NOT load it
to answer user requests, and ISTQB labels must never appear in prompts delivered to the
user (silent-routing rule). Use this map when editing the skill to check that each ISTQB
clause still has a home.

Reference: ISTQB Certified Tester — GenAI for software testing, §2.1.1–2.1.3, §2.2.5,
§3.1.2–3.1.4.

---

## §2.1.1 — Six structured-prompt components → Intent Extraction dimensions

| ISTQB component | Where satisfied |
|---|---|
| Role | `SKILL.md` Intent Extraction table — **Role** dimension; Safe Techniques → Role assignment; Templates A/B/C/D/M |
| Context | Intent Extraction → Context; Memory Block; Template M Context block |
| Instruction | Intent Extraction → Task ("convert vague verbs to precise operations"); pattern 1 |
| Input data | Intent Extraction → Input + Examples; Few-Shot (Template F); testing templates take the test basis as input |
| Constraints | Intent Extraction → Constraints; forbidden-action lists; scope locks; Template M |
| Output format | Intent Extraction → Output format (Always); RECENCY-zone "format explicit" check |

## §2.1.2 — Core techniques

| Technique | Where satisfied |
|---|---|
| Few-shot | Template F; Safe Techniques → Few-shot; Template N (Gherkin) leads with examples |
| Meta prompting | The skill itself (generates/refines prompts); Prompt Decompiler mode; Multi-Model Compare mode |
| Prompt chaining | Safe Techniques → **Verified multi-prompt decomposition**; Template L (Split); patterns 2 & 6. NOTE: the Hard-rules exclusion targets *simulated single-pass* chaining only — keep that distinction intact when editing |

## §2.1.3 — System vs user prompt

| Aspect | Where satisfied |
|---|---|
| Skill as a system prompt | `SKILL.md` PRIMACY ZONE (identity, hard rules, operational parameters) |
| Teaches the distinction | Ollama + Qwen profiles ("include/define the system prompt") |

## §2.2.5 — Technique selection by task

| Where satisfied |
|---|
| Tool Routing (per-tool profiles in `SKILL.md`; media / 3D / voice / workflow / research / computer-use profiles in `references/tool-profiles.md`) + Diagnostic Checklist + conditional Safe Techniques; **Software Testing tasks** branch maps task→technique directly (few-shot for Gherkin/fixed-format, verified decomposition for test design, output rider for automation) |

## §3.1.2 — Detect hallucinations / reasoning errors / bias

| ISTQB method | Where satisfied / boundary |
|---|---|
| Consistency / logical validation | RECENCY-zone 7-point pre-delivery checklist |
| Surface assumptions / missing info to the user | Output-format rule 4 (PRIMACY) — state any inferred target tool or filled critical constraint in one line under the strategy note |
| Output testing | **Output Verification Rider** (Safe Techniques); Template Q; pattern 38 |
| Grounding (hallucination prevention) | Safe Techniques → Grounding anchors; Gemini citation guard; **Discovery-before-assumption rider** (agentic layout/format/offset/schema/API facts, with inline grep/glob/read fallback) |
| Downstream detection on LLM output | **Out of scope** — prevention boundary only; the rider is the bridge |

## §3.1.3 — Mitigation techniques

| ISTQB mitigation | Where satisfied |
|---|---|
| Provide complete context | Memory Block; 10-dimension extraction; front-loading; "first 30%" placement |
| Divide prompts into segments | Verified multi-prompt decomposition; Template L Split; patterns 2 & 6 |
| Clear, interpretable formats | XML tags; explicit format locks; JSON schemas (Qwen); token-efficiency audit |
| Select appropriate model | Tool Routing task→model hints (e.g. Qwen2.5-Coder for code) |
| Compare across models | **Multi-Model Compare Mode** |

## §3.1.4 — Non-determinism mitigation

| ISTQB lever | Where satisfied |
|---|---|
| Temperature | **Determinism & Reproducibility** section; Ollama/MiniMax notes defer to it |
| Random seeds | Determinism section; Seed field in Templates I and K; pattern 40 |
| Automate verification | RECENCY-zone checklist (manual/self); Output Verification Rider for executable artifacts |

---

## Editing rules (keep conformance from regressing)

1. New tool profile → confirm it can still express all six §2.1.1 components (media / 3D / voice / workflow / research / computer-use profiles live in `references/tool-profiles.md`; LLM, coding-agent, and testing profiles in `SKILL.md`).
2. Never surface ISTQB labels or framework names in user-facing output (silent routing).
3. Keep the chaining distinction: *verified multi-prompt* = endorsed; *simulated single-pass* = excluded.
4. Any executable artifact (test/automation/code) → attach the Output Verification Rider.
5. Any reproducibility-sensitive task → pin temperature and/or seed.
