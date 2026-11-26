---
name: unity-cli-editor
description: Select the intended Unity Editor through a supported CLI, discover available operations, and verify readiness before modifying shared state.
---

# Operate a shared Unity Editor

Identify the repository's pinned Editor, CLI, and bridge package. Discover the executable and supported commands from the installed versions and project runbook. Record the absolute project root, active instance and current operator. A CLI may launch a new process or connect to an existing Editor; select the mode the project supports.

For a bridge exposing command discovery and project targeting, a PowerShell query can look like this:

```powershell
& $unityCli command --query $fixtureCommand --project-path $projectRoot --format json
```

Resolve the variables from the project's documented installation and registered fixture. Confirm the flags with local help. If the bridge cannot identify its target, stop before sending a mutating command.

Inspect import and compilation state, Edit/Play transition, loaded scenes and unsaved edits. Coordinate one operator for stateful work. Defer when another operator owns the Editor. Snapshot the relevant starting state, run the bounded operation, inspect transport and command results, and verify the postcondition. Restore temporary state created by the operation. Report unresolved changes without saving or discarding another operator's work.

Keep bridge tokens and discovery files out of reports. Use the [validation sample](../unity-cli-validation/SKILL.md) for the distinction between command delivery, fixture success and Play mode evidence.
