# MiloApprend-Content

School content consumed by Milo apprend at startup. Production uses `main/program.json`.

## Updating content

Create a branch and pull request. Direct pushes to main are prohibited, including for administrators. The required `school-program-validation` status must pass on the latest revision, with the branch up to date, before merging. Errors block publication; review warnings in the job log.

The workflow runs the **application's actual validator**, pinned to an immutable commit. It runs from the trusted base branch and never executes scripts from a content PR. No separate validation implementation is maintained here. Update the application commit pin in a reviewed workflow change when validation rules change.

Authoring specification to provide to ChatGPT: [school-program-authoring.md](https://github.com/j-gagne/MiloApprend/blob/7fbaf5214439966298b65f10ad9f916421860f07/docs/school-program-authoring.md).

Local validation with a sibling application checkout (Node 22+):

```sh
node --experimental-strip-types ../MiloApprend/scripts/validate-school-program.mjs program.json
```

Keep `schemaVersion: 1` for schema compatibility. Optional `contentRevision` identifies a content release; it does not replace validation. Preserve existing unit IDs so Parent overrides continue to apply. School updates do not contain or reset child progress or Parent data.
