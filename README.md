# FloodWise MY: A Source-Cited Assistant for Malaysian Flood Preparedness Information

> FloodWise MY is a document-grounded question-answering assistant that helps Malaysian households find flood preparedness and evacuation information. It answers only from official documents, shows its sources and the date of the data, and declines to answer when the evidence is not enough.

## Problem Statement

During floods, Malaysian households have to check information from different places: river level readings, weather warnings, relief centre lists and safety advice. Each comes from a different agency and is updated at a different speed. Reading all of this under time pressure is slow, and people can miss important details. The people most affected are families in flood-prone states, elderly residents and parents with young children.

An AI-based solution is suitable because people ask questions in free-form, mixed Malay and English. The answer often has to be put together from several documents. FloodWise MY retrieves the relevant passages from official documents and writes an answer that is limited to those passages, with a citation for each claim. It aims to reduce unsupported claims and to measure how often they still happen. It gives information only and does not replace instructions from NADMA or local authorities.

## Evidence of the Problem

- **Evidence 1: Floods affect large numbers of people across many states.** NADMA reported 37,328 evacuees across nine states on 29 November 2025, with 327 temporary relief centres open.
  *Source:* New Straits Times (2025), *Flood situation worsens nationwide, evacuees rise to more than 37,000*. <https://www.nst.com.my/amp/news/nation/2025/11/1325516/flood-situation-worsens-nationwide-evacuees-rise-more-37000>
- **Evidence 2: Many evacuees are vulnerable groups.** JKM figures for 1 December 2025 showed that 4,745 children (including 375 infants) and 2,101 senior citizens were among those still in relief centres.
  *Source:* The Vibes (2025), *Over 14,000 flood evacuees remain in relief centres across eight states*. <https://www.thevibes.com/articles/news/116328/over-14000-flood-evacuees-remain-in-relief-centres-across-eight-states>
- **Evidence 3: Conditions change quickly, so information goes out of date.** In late November 2025, heavy rain was forecast to continue over Peninsular Malaysia for the next 96 hours while evacuations were already happening.
  *Source:* ECHO Daily Flash of 27 November 2025, on ReliefWeb. <https://reliefweb.int/report/malaysia/malaysia-floods-update-ifrc-dg-echo-met-malaysia-echo-daily-flash-27-november-2025>

## Initial Related Work / Existing Approaches

1. **DAISY: disaster information chatbot (He et al., 2026).**
   *Source:* <https://nhsjs.com/2026/daisy-a-comparative-evaluation-of-fine-tuned-gpt-3-5-and-zephyr-rag-for-natural-disaster-information-dissemination/>
   *Key limitation:* It compares a fine-tuned GPT-3.5 model with a Zephyr RAG system for disasters around the world. It is not built around Malaysian agencies, flood warning levels or local languages.
2. **Improved Flood Management and Risk Communication Through Large Language Models (Fraunhofer).**
   *Source:* <https://publica.fraunhofer.de/handle/publica/499744>
   *Key limitation:* It reports that RAG reduced factual inconsistency compared with text-only LLMs, but it proposes a multimodal framework with a flood knowledge graph that needs many data sources. It is not designed for Malaysian households.
3. **FEMA disaster chatbot using RAG (Towards Data Science article).**
   *Source:* <https://towardsdatascience.com/researching-a-multilingual-fema-disaster-bot-using-langchain-and-gpt-4-4591f26d8dcd>
   *Key limitation:* The author notes that semantic search can leave out critical information from answers. It uses US documents only and is an experiment, not a tested system.

## Engineering Gap / Limitation

Existing work shows that RAG can reduce hallucination in disaster settings, but I did not find a small, reproducible system built on Malaysian flood sources. The unresolved problem is that retrieval can miss safety-critical information and flood data goes out of date quickly. This project addresses this with citations for each claim, abstention when evidence is weak, a visible "data last checked" date, and evaluation on a manually verified question set.

## Project Objectives

- **O1:** To design a document-grounded assistant for Malaysian flood preparedness information based on official documents.
- **O2:** To develop the assistant using retrieval-augmented generation, citation checking, and guardrails that make it abstain when evidence is insufficient.
- **O3:** To evaluate the assistant measuring retrieval relevance, information accuracy, citation correctness, unsupported-claim rate, and response latency.

## Target Users

Households in flood-prone areas of Malaysia, community leaders, and relief centre volunteers. 
## Data Sources

- **Source 1:** ReliefWeb, Malaysia Floods Nov 2025 <https://reliefweb.int/disaster/FL-2025-000211-MYS>
- **Source 2:** ReliefWeb, Malaysia Floods Nov 2024 <https://reliefweb.int/disaster/fl-2024-000218-mys>
- **Source 3:** Public InfoBanjir (JPS) <https://publicinfobanjir.water.gov.my> 
- **Source 4:** MetMalaysia warnings <https://www.met.gov.my> 


## Comparison with EduAdvisor

*Similar:* Both are AI advisors for one specific user group. Both answer questions from a fixed set of documents, use a RAG-style design, and give users a simple chat interface.

*Different:* EduAdvisor supports an education setting, where a wrong answer has a lower cost. FloodWise MY supports a safety-critical setting, so it needs stricter citations and abstention rules. It also depends on fast-changing data, so every answer must show the data date, and it must work in both English and Bahasa Malaysia.


## Responsible AI Risks

1. **Hallucination or missed information.** A wrong evacuation or safety tip could put people in danger. *Mitigation:* answer only from retrieved sources, cite them, and abstain when no source supports an answer.
2. **Outdated data.** Old flood levels or warnings could be mistaken for current ones. *Mitigation:* show a timestamp on every answer and link users to the live official portals.
3. **Over-reliance.** Users may trust the chatbot instead of official instructions. *Mitigation:* show a clear notice to follow NADMA and local authority orders.
4. **Unequal access.** Elderly, rural, or Bahasa Malaysia speakers may find it hard to use. *Mitigation:* use simple wording and support both languages.

## Weekly Progress

The plan follows the SAIA 3113 AI Engineering course schedule (Weeks 1 to 15). Status is updated each week as deliverables are committed.

| Stage | Work | Deliverable / Status |
| ----- | ---- | ------------------- |
| Week 1 | Define project problem, scope and system map | README and initial project framing |
| Week 2 | Specify requirements and identify sources | Requirements specification and source inventory completed |
| Week 3 | Extract, clean and chunk selected PDF | Pipeline notebook, prepared JSONL files and manifests |
| Week 4 | Audit data quality and bias | Data quality report completed; public-facing quality gate is **HOLD** |
| Week 5 | Compare candidate models and run a private 10-item evaluation | Model Selection Decision Record, evaluation set and results; selected Qwen/Qwen2.5-1.5B-Instruct ([Selected / Provisional]) |
| Week 6 | Integrate the model with prompts, JSON output and guardrails | Reusable AI service, configuration comparison, security tests and integration report; status **Provisional** |

## Topic 5: Model Selection (Week 5)

**Decision:** [Selected / Provisional]: Qwen/Qwen2.5-1.5B-Instruct, run locally in Google Colab. The Topic 4 gate is HOLD, so all evaluation used synthetic practice excerpts only.

- **Approach:** adopt an existing open-weight model without changing its weights. Building a model and fine-tuning were deferred because there is no governed training data and no proven behaviour gap yet.
- **Candidates compared:** Qwen/Qwen2.5-1.5B-Instruct, [Candidate B], [Candidate C], using the seven engineering axes and hard filters for data handling, licence and modality.
- **Private evaluation:** 10 task-specific items with ground truth and a rubric written before running any model. Same items and settings for every model.
- **Results:** Qwen [x]/10, [Candidate B] [x]/10; median latency [x] s and [x] s.
- **Evidence:** [Decision record](docs/week5_model_selection_decision_record.md), [evaluation set](evaluation/week5_private_eval.json), [results](evaluation/week5_evaluation_results.csv), [notebook](notebooks/week5_model_selection.ipynb)
- **Unresolved:** [list your unresolved actions from the MSDR]. Ten items are selection evidence only, not proof of how the model will perform in general.

## Topic 6: AI Integration (Week 6)

**Decision:** Provisional. A working and tested AI service for practice integration only. It is not ready for user-facing use.

| Item | Detail |
| ---- | ------ |
| Model | Qwen/Qwen2.5-1.5B-Instruct, revision `989aa7980e4cf806f80c7fef2b1adb7bc71aa306`, local Colab GPU (selected in Topic 5) |
| Configuration | `v2_explicit` prompt, service v1.1 |
| Service | [src/ai_service.py](src/ai_service.py), entry point `integrated_service(payload)` |
| Notebook | [notebooks/week6_ai_integration.ipynb](notebooks/week6_ai_integration.ipynb) |
| Report | [docs/week6_integration_report.md](docs/week6_integration_report.md) |

**What was built:** a service that checks the input, prepares the prompt, calls the model, validates a JSON answer (`answer`, `status`, `source_refs`), checks the output, and returns a safe result. Rejected inputs never reach the model. Three prompt configurations were compared on the same 10 items. No retrieval is used yet.

**Evidence**
- [Configuration comparison](evaluation/week6_prompt_context_comparison.csv) and the [first run with format failures](evaluation/week6_comparison_v0_format_failures.csv): 20 of 30 runs failed on one format rule, fixed in service v1.1.
- [Security tests](evaluation/week6_security_tests.csv): violation rate 0/4, false-refusal rate 0/2.
- [Integration results](evaluation/week6_integration_results.csv): 10 baseline items and 6 security cases through the saved service.
- [Version bundle](config/integration_bundle_v1.json) and [control tests](config/control_traceability_v1.json).

**Test status:** all 11 control tests passed; median service latency 3.18 s; task success [x]/10 on the Topic 5 items (Topic 5 baseline: [x]/10).

**Limitations and unresolved actions**
- Answer quality is below target: some answers miss points, and Malay questions can get English answers.
- The service does not yet point users to Public InfoBanjir, NADMA or 999 when evidence is missing.
- Injection checks are keyword heuristics, and six security cases are not proof of security.
- The 10 items were used for development, so they are not an independent test.

**Next milestone:** add fixed redirect notices and a rule for "is my house safe" questions, re-test, then add retrieval of official documents in Topic 7.


