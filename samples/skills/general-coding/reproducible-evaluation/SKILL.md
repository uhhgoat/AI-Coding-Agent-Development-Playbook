---
name: reproducible-evaluation
description: Compare two implementations on frozen inputs and resume bounded evaluation runs while preserving failed results.
---

# Reproducible evaluation

Write the question, acceptance observation, budget and stop condition first. Preserve a runnable baseline and its dependencies. Freeze the ordered case IDs, input bytes or hashes, expected results, settings, environment, seed when applicable, and scorer revision. Change one component per comparison. If several must move together, identify the bundle as the condition under test.

## Worked comparison

Compare parsers that return a color or decline an unsupported value. Use the [synthetic cases](cases.json). Compare the result with the expected value per case. Null means the parser explicitly declined. An exception, missing response, or timeout is a recorded failure.

A baseline returning red, red, null in fixture order passes one of two recognized colors and one of one negative controls. A candidate returning red, blue, blue improves the recognized category to two of two and regresses the negative control to zero of one. Both score two of three overall. Retain the paired outcomes and raw failures so the reviewer sees the tradeoff.

## Resuming longer runs

Partition the frozen case IDs into bounded shards. Checkpoint the campaign identity, budget used, shard states, current attempt IDs and result references before and after each submission. Use one active controller lease and a stable idempotency key per shard submission. On recovery, reconcile existing workers and completed outputs before enqueueing more. If submission status is unknown and deduplication is unavailable, resolve the attempt before retrying.

Keep skipped, invalid, interrupted and completed cases distinguishable. Freeze the baseline before tuning, version any changed corpus or scorer, and retain the original trace when retrying. Record human-only judgments as pending until reviewed.
