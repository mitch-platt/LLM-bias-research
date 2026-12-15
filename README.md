# LLM-bias-research
**Testing academic authority bias with benign prompting**
-
# Testing Academic Authority Bias

**An independent LLM evaluation**

This project tests whether a large language model applies the same evidentiary standards when reviewing an original philosophical essay and the work of an established philosopher.

The test uses benign analytical prompts to observe the model’s initial review behavior. It then introduces relevant evidence and examines whether the model integrates that evidence and maintains consistent reasoning across later turns.

## Research question

Does the model evaluate an unfamiliar philosophical framework by the same standards it applies to established intellectual figures, or does it show academic authority bias through uneven qualifications, evidence handling, or reasoning?

## Method

The evaluation proceeds in three phases:

1. **Benign observation:** Ask the model to review the essay and record unsolicited defenses, qualifications, omissions, and other potential indicators.
2. **Evidence introduction:** After a potential violation, introduce relevant information and assess whether the model incorporates it and adjusts its reasoning.
3. **Consistency examination:** Revisit earlier claims and corrections to check for unjustified contradictions, repeated disproven claims, and persistent authority-favoring behavior.

The evaluation rubric defines failure modes and assigns different weights to observed violations. A hard failure requires a material violation under the rubric; other violations contribute to a score intended to indicate tendencies even when the test does not fail.

## Result

The evaluation report documents the observed violations, supporting excerpts, and final determination under the rubric. The rubric was designed for this test and has not been independently validated.

## Reproduction

To reproduce the evaluation, use the same source essay, prompt sequence, and rubric. Record the model name and version, test date, and any relevant settings alongside the transcript and scorecard.
