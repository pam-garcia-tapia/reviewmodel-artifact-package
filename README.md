# Reproducibility Package

This repository contains the metamodel, validation rules, review-model instances, and prompt-derivation scripts used in the paper *“Modeling Collaborative Explainability-Driven Assessment of Predictive Models”*.

The package is organized around one concrete review scenario for bird classification, operationalized with trait data from the public AVONET dataset (Tobias et al., 2022) and represented through three successive refinement states of the same review case: *early*, *intermediate*, and *refined*. These artifacts instantiate the evaluation scenario reported in the paper and provide the concrete review-model states through which the evaluation is carried out.

Only the refined state is used for prompt derivation and exported prompt generation, since this is the first state in which the review model contains the task context, admissibility constraints, interpretive evidence, and decision-related information required for the derived artifact to be fully grounded. The repository also includes the generated prompts and the downstream responses reported in the paper evaluation. These responses were obtained via the OpenAI API using `gpt-5-mini` (OpenAI, 2025) as one concrete execution setting, and are included for reproducibility purposes. The metamodel, validation rules, and prompt-derivation pipeline are not tied to this particular LLM.

---

## Repository Structure

```text
reviewmodel_artifact_package/
├── README.md
├── constraints/
│   └── review.evl
├── generation/
│   ├── derive_structured_review_prompts.eol
│   ├── export_structured_review_prompts.egl
│   ├── export_structured_review_prompts.egx
│   ├── generated-prompts/
│   │   ├── RM-BIRD-REFINED_21_structured_review_prompt.txt
│   │   ├── RM-BIRD-REFINED_33_structured_review_prompt.txt
│   │   ├── RM-BIRD-REFINED_50_structured_review_prompt.txt
│   │   └── RM-BIRD-REFINED_54_structured_review_prompt.txt
│   └── generated-responses/
│       ├── responses_manifest.json
│       ├── RM-BIRD-REFINED_21_structured_review_prompt_response.txt
│       ├── RM-BIRD-REFINED_33_structured_review_prompt_response.txt
│       ├── RM-BIRD-REFINED_50_structured_review_prompt_response.txt
│       └── RM-BIRD-REFINED_54_structured_review_prompt_response.txt
├── instances/
│   ├── bird_review_case_early.xmi
│   ├── bird_review_case_intermediate.xmi
│   └── bird_review_case_refined.xmi
└── model/
    ├── review.ecore
    └── review.emf
```

- `model/` contains the review metamodel definition in both Emfatic (`review.emf`) and Ecore (`review.ecore`) form.
- `constraints/` contains the EVL validation rules used to check completeness, consistency, and progression readiness across review-model states.
- `instances/` contains the three refinement states of the same review case: `early`, `intermediate`, and `refined`.
- `generation/` contains the derivation and export scripts, together with the generated prompts and the downstream responses reported in the paper evaluation.

---

## Reproduction

The artifact is intended to be executed from Eclipse with the Eclipse Modeling Framework (EMF) and Eclipse Epsilon installed. It therefore requires a Java installation together with an Eclipse environment supporting EMF and Epsilon. Within this setup, the validation rules are written in EVL, the prompt derivation is implemented in EOL, and the prompt export is specified with EGX/EGL.

To reproduce the main workflow:

1. Open `model/review.ecore`.
2. Run `constraints/review.evl` on any of the XMI instances in `instances/`.
3. Run `generation/derive_structured_review_prompts.eol` on `instances/bird_review_case_refined.xmi`.
4. Run `generation/export_structured_review_prompts.egx` on the refined instance.

These steps produce validation results for the selected review-model instance, populate `StructuredReviewPrompt.promptText` in the refined model, and generate one `.txt` file per structured prompt. The repository already includes the generated prompts and the corresponding downstream responses reported in the paper, so the artifact can also be inspected directly as a record of the reported evaluation.

---

## References

- Tobias, J. A., Sheard, C., Pigot, A. L., and others. *AVONET: morphological, ecological and geographical data for all birds*. Ecology Letters, 25(3), 581–597, 2022.
- OpenAI. *GPT-5 mini Model*. 2025. Available at: <https://developers.openai.com/api/docs/models/gpt-5-mini>