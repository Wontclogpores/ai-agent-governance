---
name: structured-telemetry-logger
description: Enforce a strict canonical JSON metrics schema and uniform notes format when logging structured session telemetry to a Remote MCP server, preventing UI fallback pills and schema drift across AI sessions.
---

# Structured Telemetry Logger — Strict JSON Schema Enforcement

> *Sanitized example extracted from production MCP skills. Demonstrates how strict key-level contracts prevent LLMs from inventing synonymous JSON keys across parallel sessions.*

## Problem Solved

Without a schema contract, LLMs logging structured events via MCP tools routinely drift between synonymous keys (`distance_km` vs `total_distance_km`, `no_handrail: true` vs `handrails: false`, or `segments` vs `phases`). That drift breaks downstream dashboard parsers and causes raw unmapped `snake_case` pills to leak into the UI.

## Execution Steps

1. **Extract & Compute Missing Fields Deterministically:**
   - Parse total duration (`duration_min`) and ordered phases (`warm_up`, `main`, `cool_down`) with `duration_min`, `speed_kmh`, and `incline_pct`.
   - Use reported `total_distance_km` if provided; otherwise compute the weighted sum:
     $$\text{distance} = \text{round}\left(\sum \frac{\text{phase.duration\_min}}{60} \times \text{phase.speed\_kmh},\ 2\right)$$
   - Promote the `main` phase's `incline_pct` and `speed_kmh` to top-level keys for summary badges.

2. **Apply Baseline Defaults (Unless Overridden):**
   - `breathing`: `"nasal"`
   - `handrails`: `false`
   - `equipment`: `"<DEFAULT_EQUIPMENT>"`

3. **Write with Strict 7-Key Whitelist:**
   - Call the MCP logging tool with `use_preset="none"` so custom phase breakdowns are never overwritten by static presets.
   - Include **only** the 7 canonical keys inside `metrics`. Route auxiliary observations (estimated calories, subjective effort, session context) into the unstructured `notes` field.

## Canonical `metrics` Contract (Exact 7 Keys)

```json
{
  "incline_pct": 15,
  "speed_kmh": 4.8,
  "total_distance_km": 3.17,
  "breathing": "nasal",
  "handrails": false,
  "shoes": "<DEFAULT_EQUIPMENT>",
  "phases": [
    { "phase": "warm_up", "duration_min": 5, "speed_kmh": 4.5, "incline_pct": 15 },
    { "phase": "main", "duration_min": 32, "speed_kmh": 4.8, "incline_pct": 15 },
    { "phase": "cool_down", "duration_min": 5, "speed_kmh": 2.8, "incline_pct": 0 }
  ]
}
```

## Anti-Drift Gotchas

- **Never rename canonical keys:** Do not substitute `distance_km` or `estimated_distance_km` for `total_distance_km`, and never invert `handrails: false` into `no_handrail: true`.
- **Never flatten nested arrays:** Replacing `phases` with `segments` or flat `warmup_*` keys hides the structured breakdown component in the web companion UI.
- **No extra top-level metric keys:** Keep auxiliary annotations inside `notes` so downstream card layouts remain clean and predictable.
