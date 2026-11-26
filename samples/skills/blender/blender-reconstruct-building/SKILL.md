---
name: blender-reconstruct-building
description: Build and verify an editable model of an existing building from drawings, measurements, and photographs. Use when evidence conflicts or the requested state differs from a drawing.
---

# Reconstruct a building from evidence

Agree on the target state (as drawn, as built, or proposed), units, coordinate
frame, and elevation datum. Follow the [shared preservation contract](../blender-validate-asset/references/shared-contract.md).
Keep the original sources and revisions with the project. Use invented or
cleared source material for a public demonstration.

1. Give walls, openings, rooms, and floor zones stable IDs. For each constraint,
   record its source, units, measurement endpoints, and status. Distinguish a
   measured dimension, a drawing reading, a requested correction, and an
   assumption. Keep unknown values null. When two values conflict, preserve
   both and record which one governs the requested state and why.
2. Calibrate photographed drawings using legible dimension chains and an
   independent check on another axis. Keep the original image and any
   rectification transform. Folds and distortion can invalidate a single scale.
3. Lay out the floor zones before adding walls, openings, or detail. Keep
   finished floor, slab, sill, and ceiling elevations independent. Host each
   opening on an identified wall and retain its editable controls.
4. Build transitions only when their endpoint elevations are known. Check
   landing continuity, travel direction, clearances, and dimension-chain
   closure against the chosen reference faces. Record the tolerance and its
   source for each quantitative check.
5. Deliver an editable staged file, the constraint register, and fixed views:
   a scaled plan overlay, a section through each level change, and a roofless
   overview. Report dimensional residuals and unresolved inputs alongside
   visual observations. State the scope of review before making any survey,
   structural, or code-compliance claim.

## Practice fixture

Use the [synthetic constraint register](synthetic-register.json) to build two
adjoining floor zones. Check three outcomes in the model:

- The selected clear width, measured between finished faces, is 3.20 m.
  Preserve the earlier 3.00 m reading and explain the 0.20 m discrepancy.
- A section crossing both floors shows a 0.30 m rise from zone A to zone B.
- The missing ceiling elevation remains unresolved. List headroom as an open
  check until a ceiling measurement is available.
