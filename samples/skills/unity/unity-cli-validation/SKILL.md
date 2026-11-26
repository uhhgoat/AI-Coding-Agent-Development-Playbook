---
name: unity-cli-validation
description: Validate Unity CLI results at the transport, assertion and Play mode layers using a bounded synthetic fixture.
---

# Validate a Unity Editor fixture

Follow the [Editor targeting procedure](../unity-cli-editor/SKILL.md). Choose an existing fixture command or adapt this example to your bridge's schema. The JSON below illustrates a response contract.

```json
{"success":true,"data":{"success":true,"result":{"passed":false,"expected":2,"observed":1}}}
```

The command arrived and the handler completed. The fixture failed because it observed one event where it expected two. Record the failure even when the process exits zero. Missing required fields, timeout and an explicit failed assertion are distinct outcomes. Preserve the original result for diagnosis.

For an isolated fixture, generate a temporary scene with an event counter, send two synthetic events and assert the final count. Restore the scene setup and random state after the attempt. To verify Play mode delivery, exercise the normal runtime input path with two scheduled events in a bounded interval. Observe the counter in Play mode, exit the trial and check Editor state. A successful detached assertion leaves this runtime observation open until exercised.

Report the fixture identity, versions, seed if used, expected and observed count, timeout, and evidence for each layer. Record a human visual or interaction judgment separately when required.
