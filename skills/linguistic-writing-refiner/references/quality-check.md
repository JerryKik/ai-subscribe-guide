# Quality gate and regression checks / 质量门槛

## Gates (must pass)
- No new factual assertions, fabricated evidence, quotations, actors or experience.
- No drift in numerical values, names, attribution, negation, uncertainty, scope, chronology or causal claims.
- No new grammatical errors; protected spans remain unchanged.
- Unresolved ambiguity or unsupported claims are flagged, not silently resolved.

## Editorial rubric (heuristic, not validated detector)
Rate each dimension 0=material issue, 1=minor issue, 2=adequate for audience/genre. Record evidence spans for 0/1. Use N/A if not applicable. No universal numeric thresholds or claimed human-authorship probability.

| Dimension | Check |
|---|---|
| Grammar | Predication, valency, agreement, attachment |
| Lexical precision | Concrete actions, idiomatic collocations, necessary terminology |
| Semantic economy | Repetition, empty modifiers, meaningful qualifications |
| Logic | Evidence, valid connections, scope and uncertainty |
| Cohesion | Antecedents, topic progression, paragraph relations |
| Register | Audience, purpose, genre, author voice |
| Rhythm | Readability, sentence load and punctuation |

For corpus-scale evaluation, optional indicators include nominalizations per 100 words, light-verb constructions, repeated syntactic patterns, modifier density and sentence-length variation. For Chinese specify segmentation method; compare within language and genre. Treat these as screening signals, not pass/fail quotas. Semantic repetition and logical validity require contextual judgment. Never present estimates as measured statistics without actual measurement.

## Regression examples (constructed)
| Input | Expected behavior |
|---|---|
| 我去商店买东西。 | Preserve valid serial verbs |
| 天气很冷。 | Preserve adjectival predicate |
| 该措施可能降低成本。 | Preserve possibility; no promised savings |
| 通过优化流程，从而实现了效率的提升。 | 若原意明确，改为“优化流程后，效率有所提高”；如因果是原文主张，可保留并标注证据待核 |
| 团队表示转化率从2%升到3%。 | Preserve attribution and numbers; do not add causality |
| I have been working. | Preserve grammatical auxiliary chain |
| I eat and drink. | Preserve coordinated verbs |
| We conducted an analysis of the data. | We analyzed the data. |
| Not all users need the feature. | Preserve negation scope |
| The samples were stored at 4°C. | Preserve useful passive and unit |
| Higher productivity may reduce labor demand. | Preserve modality; no invented proof |
| Sales rose after the redesign. | Preserve temporal relation; do not claim redesign caused growth |

## Research and specification
- Agent Skills format: https://agentskills.io/specification
- Reinhart et al., Do LLMs write like humans? Variation in grammatical and rhetorical styles (2025): https://pmc.ncbi.nlm.nih.gov/articles/PMC11874169/ — English corpus/model-specific observations motivate structural diagnosis; not a universal rule or a validation of this skill.
- Chinese rules are editorial grammar heuristics, not empirically calibrated AI-detection features.
