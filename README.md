# Colony Planning Engine

The Colony Planning Engine (CPE) turns published colonisation knowledge and player intent into traceable decision support. It is separate from the Colonisation Research Engine (CRE) and from the `ed-finder` presentation layer.

## CPE pillars

### System Assessment Engine

The future **CPE / System Assessment Engine** evaluates a candidate system against an explicit colony programme, pinned CRE inputs, stated constraints, and declared Carrier scenario. It produces traceable assessment states, capacity-sufficiency findings, Plan Fit outcomes, caveats, validation gates, and comparison-ready outputs.

It does not own research truth, raw evidence, source provenance, mechanics, contradiction resolution, or a universal best-system score.

### Colony Plan Construction

The future **CPE / Colony Plan Construction** turns a selected system and the player's objectives into candidate colony layouts, sequencing, alternatives, trade-offs, protected-asset handling, and live-verification steps.

It consumes System Assessment results; it does not silently recreate research or assessment logic.

## Ownership boundary

- **CRE** owns research evidence, provenance, observations, claims, mechanics, contradictions, confidence, planner-safe knowledge releases, and observed-state publications.
- **CPE / System Assessment Engine** owns programme-specific assessment and comparison of candidate systems.
- **CPE / Colony Plan Construction** owns player-specific constraints, candidate plans, sequencing, alternatives, and plan outputs.
- **ed-finder** owns presentation, exploration, and comparison display. Its R1 Assessment Laboratory remains a DEV-only prototype and control-suite lineage; it is not production truth.

CPE consumes pinned CRE publications as external inputs. It must not edit, replace, or reinterpret CRE research material as fact.

## Current status

CPE is currently documentation-only. No runtime, database, API, shared package, storage model, or implementation structure is selected by this README.

The cross-repository governance record currently lives in `ed-finder/docs/ai/` until a separately authorised decision changes that arrangement.
