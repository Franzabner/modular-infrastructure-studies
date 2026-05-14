# Public Artifact Decision Tree

Status: `scaffolded`

```mermaid
flowchart TD
  artifact["Candidate artifact"]
  synthetic{"Synthetic?"}
  reviewed{"Reviewed public material?"}
  publish["Eligible for public-safe scaffold"]
  hold["private/not-public"]

  artifact --> synthetic
  synthetic -- yes --> publish
  synthetic -- no --> reviewed
  reviewed -- yes --> publish
  reviewed -- no --> hold
```

If the artifact includes production rack topology, real facility layout, production CAD, private dimensions, customer infrastructure, or sealed source, hold it as `private/not-public`.
