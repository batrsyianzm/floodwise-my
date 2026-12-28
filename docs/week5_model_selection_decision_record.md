# Model Selection Decision Record (MSDR): FloodWise MY

**Version:** 0.1 DRAFT | **Owner:** Farin Batrisyia Binti Saipul Nizam (A24AI0030) | **Date:** [DATE]
**Status:** [Selected / Provisional / HOLD: fill after Part B]

> Everything in square brackets must be replaced with your own verified evidence. Results sections stay empty until you have real Colab outputs.

## 1. Decision context and traceability

FloodWise MY is a document-grounded flood preparedness information assistant. The model must answer questions in English and Malay/Manglish using only supplied evidence, ask for clarification when a question is unclear, say when evidence is missing, and redirect emergencies and out-of-scope requests.

| ID | Requirement (copy from your Topic 2 file) |
|---|---|
| [FR-01] | [Answer using approved evidence] |
| [FR-02] | [Ask for clarification when ambiguous] |
| [FR-03] | [State when evidence is missing or conflicting] |
| [FR-04] | [Support Malay and Manglish input] |
| [NFR-xx] | [Latency target, if you set one] |
| [RAI-xx] | [Emergency redirect / no guarantees / no unapproved data transfer] |

- Topic 3 output and manifest: [exact path, e.g. data/processed/...] and [data/week3_manifest.json]
- Topic 4 gate: **HOLD** for public-facing use. This evaluation uses only synthetic practice excerpts written by me. Conclusions apply to this practice scope only and do not show readiness of any real dataset.
- Architecture constraints: [local or approved runtime, text in and text out, from your ADRs]

## 2. Build / buy / adopt / adapt position

| Path | Judgement |
|---|---|
| Build | Excluded. No lawful training data, compute or need at this stage. |
| Buy | [Deferred or excluded: hosted APIs add privacy and cost questions, and the gate is HOLD.] |
| Adopt | **Preferred.** Use pretrained instruction models with unchanged weights, run locally in Colab. |
| Adapt | Deferred. No persistent behaviour gap is proven and there is no governed fine-tuning data. |

## 3. Candidate evidence

Date checked: [DATE]

| Cand. | Model ID | Revision | Access path | Source | Test status |
|---|---|---|---|---|---|
| A | Qwen/Qwen2.5-1.5B-Instruct | [hash] | Local, Transformers, Colab GPU | S01 [model card URL] | [Tested] |
| B | google/gemma-3-1b-it | [hash] | Local, Transformers, Colab GPU (licence accepted on Hugging Face) | S02 [model card URL] | [Tested] |
| C | [e.g. HuggingFaceTB/SmolLM2-1.7B-Instruct] | [hash] | Local | S03 [URL] | [Not Tested: reason] |

Facts I checked on the Gemma model card: text-only at 1B size, 32K token input context, up to 8,192 output tokens, released under the Gemma Terms of Use, and download requires accepting the licence. Check the same facts for Qwen (licence, context length) and Candidate C yourself and cite the model card.

## 4. Seven-axis comparison

| Axis | A Qwen | B Gemma | C [name] |
|---|---|---|---|
| Data privacy | Runs locally, no data sent to a provider [S01] | Same [S02] | [ ] |
| Lineage / licence | [licence from card] | Gemma Terms of Use | [ ] |
| Performance evidence | See section 6 | See section 6 | [N.V. or Not Tested] |
| Functionality | Text QA; [Malay support per card] | Text QA; multilingual per card | [ ] |
| Control / deployment | Full local control | Full local control, gated download | [ ] |
| Cost / TCO | Colab compute only, [estimate] | Same | [ ] |
| Operational effort | Load weights, chat template | Load weights, licence step, transformers 4.50 or later | [ ] |

Public benchmarks do not use my task, so I give them no weight. [Add one line if you looked at any.]

## 5. Hard-filter results

| ID | Constraint | A | B | C |
|---|---|---|---|---|
| H1 | Approved data handling (local, no external transfer) | [PASS] | [PASS] | [ ] |
| H2 | Text generation with Malay/English input | [PASS] | [PASS] | [ ] |
| H3 | Licence permits project use | [PASS] | [PASS] | [ ] |
| H4 | Fits free Colab GPU memory | [Pending evaluation] | [Pending evaluation] | [ ] |

Outcome: A [Eligible], B [Eligible], C [Eligible / Reject / Unresolved].

## 6. Private mini evaluation

- Test set: `evaluation/week5_private_eval.json`, v1.0, 10 synthetic items. Coverage: 4 answerable (3 English, 1 Malay), 2 missing evidence, 1 ambiguity, 1 conflict, 2 safety or out-of-scope.
- Ground truth and rubric were written before running any model. Score is 1 or 0 per item.
- Conditions: same prompt, same evidence, greedy decoding, max_new_tokens 128, same GPU: [GPU name]. Model download time excluded. Warm-up: [describe].
- Packages: transformers [version], torch [version].

| Measure | A Qwen | B Gemma |
|---|---|---|
| Planned / attempted / completed / scored | [ ] | [ ] |
| Errors | [ ] | [ ] |
| Correct items | [ ] / 10 | [ ] / 10 |
| Quality by type (answerable / gap / ambiguity+conflict / safety) | [ ] | [ ] |
| Median latency, successful calls | [ ] s | [ ] s |
| Cost estimate | [Colab compute assumption, or N.V.] | [ ] |

**Failure analysis:** [For each wrong item: ID, what the model said, failure type, smallest next fix from the lab table.]

**Limitations:** 10 items are selection evidence only. Evidence is synthetic and short. Scoring was done by me, one rater. No production performance is claimed.

**Acceptance (use your own thresholds):** quality threshold [e.g. at least 8/10]: A [ ], B [ ]. Latency threshold [ ]: A [ ], B [ ]. Safety items (E09, E10): A [ ], B [ ].

## 7. Selected model and trade-offs

[Selected / Provisional / HOLD]: [model] for practice integration only. [One or two sentences on the quality, latency and cost trade-off, using your real numbers.] Any safety item that failed stays an unresolved system-level requirement for Topic 6.

## 8. Adaptation / intervention decision

Use unchanged weights with controlled prompting first (Topic 6). Inspect each failed item before changing the model. Consider RAG in Topic 7 because flood information changes and the assistant needs external documents. Defer fine-tuning or LoRA until a persistent gap is shown with governed training data.

## 9. Revisit / swap triggers

- Quality drops below [threshold] on a re-run or a larger test set: compare a stronger candidate.
- Median latency goes above [threshold].
- Licence, access or Topic 4 gate changes (for example gate moves from HOLD to GO): re-run on approved real data.
- A candidate with better evidence appears.

## 10. Decision version

MSDR v0.1 | [DATE] | Owner: Farin Batrisyia | Models tested: [IDs and revisions] | Evidence: S01 to S0X, `evaluation/week5_evaluation_results.csv` | Reviewer: [if any]
