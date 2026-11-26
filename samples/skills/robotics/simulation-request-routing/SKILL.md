---
name: simulation-request-routing
description: Route a simulated operator request to the smallest relevant set of interpretation, authority and simulation skills.
---

# Route a simulated request

Use this as a project-skill pattern. Map the roles below to local skills or documented contracts. Load another role when the request crosses its boundary.

| Question | First role | Add another role when |
| --- | --- | --- |
| Did the transcript match the fixture? | Input and perception | The transcript reaches intent interpretation |
| What did the speaker request? | Intent interpretation | A typed proposal needs an authority decision |
| Is this request allowed in this context? | Authority policy | An allowed proposal enters the simulation |
| Did the simulator display the proposed result? | Simulation and replay | A reviewer needs to interpret differences |

Replay the synthetic transcript “mark the blue station on the simulated map.” Supply a scenario ID, a simulated map and a synthetic operator role. Capture a typed proposal containing the station and requested map change. Policy checks the role and target before the simulator receives the proposal. Voice recognition alone supplies no identity or permission.

Run a positive case with an authorized role, a negative case with no role, and an ambiguous case with two blue stations. Expect one simulated annotation, a denial with no state change, and a clarification with no state change, respectively. Record the evidence at each boundary. Simulated role labels exercise the policy fixture; actual identity verification, hardware behavior and live operator approval are separate observations. This sample has no hardware execution step.
