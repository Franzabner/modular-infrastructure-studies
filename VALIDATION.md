# Validation

Status: `scaffolded`

## Validation Method

Validation requires:

| Gate | Requirement |
| --- | --- |
| File presence | All planned scaffold files exist. |
| Status review | Status labels use only the approved vocabulary. |
| Boundary scan | Boundary language appears in README, public boundary, claims, validation, and studies. |
| Diagram review | Diagrams are synthetic and do not expose real topology. |
| Assumption review | Every study includes assumptions, limits, what it proves, and what it does not prove. |
| Calculation review | Calculations are simplified and public-safe unless evidence supports stronger claims. |
| Human review | Required before publication, GitHub metadata, proof-stack routing, or profile routing. |

## Local Validation Command

Run:

```bash
scripts/validate-public-boundary.sh
```

This validation does not approve publication.
