# Semantic Link - Semantic Model Chaos Lab

![Semantic Model Chaos Lab thumbnail](assets/thumbnail.png)

Semantic Model Chaos Lab brings chaos engineering to Microsoft Fabric semantic models.

Instead of only checking whether a model is healthy today, it asks a release-engineering question:

> If this semantic model changes tomorrow, what breaks, what drifts, who is affected, and should the team deploy?

## Challenge Context

This project was built for the Fabric Semantic Link Developer Experience Challenge.

Official notebook naming format:

`2026_SemanticLink_flthibau_SemanticModelChaosLab.ipynb`

## What It Does

The notebook creates a lightweight digital twin of a Fabric semantic model, then simulates realistic change scenarios against that twin and scores the blast radius.

It can detect and report:

- Measures broken by column removal or rename
- Measures likely to drift after relationship changes
- Downstream DAX dependency impact
- Persona and RLS validation risk
- Copilot readiness degradation caused by metadata loss
- Deployment gate recommendation: `PASS`, `REVIEW REQUIRED`, or `DO NOT DEPLOY`

## Why It Is Different

Many Semantic Link solutions inspect the current model state. Semantic Model Chaos Lab uses Semantic Link for predictive developer experience: it helps teams prevent semantic incidents before deployment.

The concept borrows from software chaos engineering and applies it to BI model lifecycle management:

- Model contract capture
- Lightweight semantic model twin
- Controlled change simulation
- Regression scoring
- Blast radius analysis
- Release gate output
- Reusable PR comment and JSON contract exports

## Files

- `2026_SemanticLink_flthibau_SemanticModelChaosLab.ipynb` - main Fabric notebook submission
- `SemanticLinkChallenge_IdeaBrief.md` - original idea and challenge analysis
- `README.md` - this file
- `abstract.md` - short Gallery abstract

## How To Run

1. Import `2026_SemanticLink_flthibau_SemanticModelChaosLab.ipynb` into a Microsoft Fabric workspace.
2. Attach the notebook to a Fabric runtime with Semantic Link support.
3. Run Cell 1 to validate dependencies.
4. In Cell 2, set:
   - `WORKSPACE_NAME`
   - `SEMANTIC_MODEL_NAME`
5. Run all cells.
6. Use the interactive console to rerun the Chaos Lab against another model or in demo mode.
7. Review the generated release gate report.

## Demo Mode

If no semantic model is available, leave the configuration blank or enable `DEMO_MODE = True`.

Demo mode uses an embedded retail model contract so reviewers can see the full end-to-end experience without external setup.

## Real Mode

In real mode, the notebook uses Semantic Link to read model metadata and run DAX checks against the selected semantic model.

The implementation is intentionally defensive because Semantic Link API availability can vary by runtime version. Missing calls degrade gracefully so the release report can still be produced.

## Outputs

The notebook writes an export pack to the attached lakehouse Files area when available, or to a local notebook folder otherwise:

- `semantic_model_chaos_contract_[RUN_ID].json`
- `semantic_model_chaos_report_[RUN_ID].html`
- `semantic_model_chaos_pr_comment_[RUN_ID].md`

## Suggested Gallery Title

`Semantic Link - Semantic Model Chaos Lab`

## Short Abstract

Semantic Model Chaos Lab brings chaos engineering to Fabric semantic models. It uses Semantic Link to create a lightweight digital twin of a selected semantic model: metadata, measures, relationships, roles, Copilot readiness signals, and baseline DAX checks. The notebook then simulates realistic schema, relationship, DAX, metadata, and security changes against that model twin to measure blast radius before deployment. The generated release gate report shows broken measures, value drift, impacted model objects, security role risk, Copilot readiness degradation, and suggested remediation. The result is a reusable developer tool that helps BI teams prevent semantic model incidents before they reach production.

## External Libraries

- `semantic-link-sempy`
- `ipywidgets`
- `networkx`
- `pandas`

## Notes

The official challenge submission deadline was April 20, 2026. This project can still be used as a late community showcase, a Gallery post, or a follow-up article for the Semantic Link team.
