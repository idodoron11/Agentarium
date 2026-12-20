---
name: boundary-check
description: "Verify that planning left no boundary decision open, between planning and implementation. Reports gaps and routes each one back to grilling."
disable-model-invocation: true
---

Planning is finished. Before anything gets built, verify that every **boundary decision** the work needs is **settled**. A boundary decision leaves the function: the implementer cannot make it quietly. The implementer's calls inside one function are left out of this check.

A **gap** is a boundary decision the planning output needs and nobody settled. This skill finds gaps and routes each one back to grilling. It resolves none itself.

## Boundary decisions

A decision is a boundary decision if it touches any of these:

1. A persisted shape: table, file format, contract.
2. The shape of a run or a job.
3. A parameter, mode, rule, or trigger.
4. What another ticket relies on.
5. A start value: counter, default, seed.
6. An id format.
7. Re-run behaviour: the same input twice.
8. The answer to an unknown or already-ended input.
9. Atomicity: what is all-or-nothing, and what recovers after a failure.
10. Where data lives.

## Process

1. **Name the entry.** Ask the user which one if the invocation does not say:
   - **Map**: a wayfinder map whose frontier is empty.
   - **Map spec**: a spec that `/to-spec` collapsed from a map. The spec names its map.
   - **Thread**: a resolved grilling session, in this context.
   - **Spec**: a ready spec with no map.

2. **List the boundary decisions.** Walk every part of the planning output against all ten items: every closed ticket and Decisions-so-far line for a map, every section for a spec, every settled answer for a thread. For each boundary decision the work needs, record where it is settled (file and heading, ticket name, or a thread quote). A boundary decision with no settled answer is a gap. Done when every part has been walked against all ten items.
   - **Map, Map spec, Spec**: dispatch a fresh subagent with the ten items, the definitions above, and the paths of the map or spec only. It reads as the implementer would: the written text, with no thread context. It returns the list.
   - **Thread**: do it yourself, in this context.

3. **Report.** Gaps first, then the settled list: one line per boundary decision, saying what it is and where it is settled. An empty gap list ends the check.

4. **Route the gaps.** Group them by the thing each one changes (one table, one contract, one job), each group one question with a recommended answer.
   - **Map** and **Map spec**: create one grilling ticket per group as a child issue of the map, in the map's own format (read `wayfinder/SKILL.md`, "Tickets", and the tracker doc's "Wayfinding operations"). A ticket holds the question and the recommended answer, and nothing else. Wire blocking edges to the tickets that depend on it. The user resolves each ticket in its own fresh session with `/wayfinder`. For a Map spec, also print the line below for use once the tickets are resolved.
   - **Thread**: continue grilling in this session to settle the gaps. Call the Skill tool twice, for "grilling" and "domain-modeling".
   - **Spec**: grill in this session the same way. Then print the line below.

   The line to print, for the user to paste after `/to-spec`:

   > Update the existing spec <name> in place with the decisions settled in this session. Do not publish a second spec.

5. **Stop.** The user re-runs this skill after the gaps are settled.
