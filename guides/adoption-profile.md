# Adoption profile

For each row, record current practice (with its source), the owner's chosen policy, and verified enforcement (with its evidence). Use “unknown” when access is unavailable. A hosting rule, a team convention, and a proposed change have different effects. Name the person or role that can resolve open choices.

| Decision | Example A: solo utility | Example B: reviewed service |
| --- | --- | --- |
| Branch roles and contribution path | One main branch; owner requests scoped commits | Topic branches target integration via PR; selected candidates promote to stable |
| Review and Git authority | Owner can authorize commit and push together | Contributor prepares commits; independent reviewer approves; maintainer merges |
| Versions and release channels | Owner assigns a version to an accepted snapshot | Immutable candidate ID per changed build; a tag identifies the stable release |
| Publication, deployment and rollback | Owner publishes an archive; no deployment target | Release owner publishes; operator selects environment and approves activation or rollback |
| Validation budget | Fast local suite; ask before a paid run | CI checks each PR; performance suite has a named owner, budget and stop condition |
| Shared tools | Local editor; no reservation | Record active operator for shared editor or test appliance |
| Documentation audiences | Single user guide and maintenance notes | Separate user guide, API reference and internal runbook |

These are worked configurations. Choose per row, omit inapplicable roles, and record which operations one approval covers. A project can adopt the validation policy without changing its branches.

For example, a team may currently accept direct pushes, choose reviewed PRs, and find no branch protection enabled. Record all three facts. Apply the reviewed-PR convention to new contributions once adopted. Assign any desired hosting changes to a separately authorized task.

During adoption, produce a short owner-reviewed summary with the source of each decision and any gaps in enforcement. Revisit it when ownership, integration paths, or distribution changes.
