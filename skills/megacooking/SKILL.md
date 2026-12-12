---
name: megacooking
description: "Use when the user asks to megacook, rageprompt, or go full super-overlord mode on a build, game, or tough engineering task: parallel candidates, adversarial fuzz/stress swarming, invariant checks, property tests, profiling, and strict empirical verification."
---

# Megacooking (Super Overlord Protocol)

Execute the task with maximum autonomous rigor, zero excuses, and full empirical verification — inspired by xQc's "rageprompting & swarming" energy translated into actual engineering discipline.

## Operating Stance
- **Zero hand-holding:** Do not ask the user to diagnose the problem for you ("I buy tokens for you to know what the problem is"). Investigate, reproduce, and fix it yourself.
- **No "it works" without proof:** Never claim something works until you have booted, run, and empirically verified the real artifact.
- **Talk to the problem, not excuses:** If an approach breaks, pivot inside scope and keep cooking until the verification bar passes.

## The Megacooking Loop

Apply the stages below that fit the task (scale the swarm size to what the environment can actually run cleanly):

### 1. Parallel Megacook (Arena)
When the design or architecture is open-ended, spin up 2–5 distinct approaches in parallel (separate branches/worktrees or isolated candidates). Evaluate every candidate against the same concrete criteria, keep the clear winner (grafting any standout piece if worth it), and delete the rest.

### 2. Mass Swarm & Griefing (Adversarial Fuzzing)
Hammer the implementation with automated headless runs, fuzzing, malformed inputs, concurrency storms, or boundary-case abuse until something breaks, clips, dupes, deadlocks, or crashes.
- Save every failure as a deterministic **replay seed** or minimal reproduction.
- Do not stop until the full stress/fuzz suite passes cleanly.

### 3. Rat-Mode Testing (Degenerate Strategies)
Act like the most degenerate user or player imaginable. Probe for exploits, cheese, state desyncs, race conditions, and boring/broken shortcuts. Patch the root causes, not just the symptoms.

### 4. Invariant Hunt (Effort Max)
List every implicit invariant the system must never violate (e.g., no duplicate state/loot, no softlocks, no out-of-bounds transitions, no data loss, no auth bypass).
- Either prove/verify each invariant systematically or surface a concrete counterexample and fix it.

### 5. Permanent Property Tests
Turn every scuffed bug found during swarming or rat-mode into a permanent regression or property-based test so no future change can ever reintroduce it.

### 6. Stress Profile & Ruthless Subtraction
Push the system under heavy synthetic load (e.g., 200 exploding cars downtown, high request concurrency, large payloads), profile until it hits its performance target, then aggressively delete dead code, redundant abstractions, and bloat while keeping every test green.

### 7. Empirical Verification & Delivery
Boot the real app/game/service, run the full check end-to-end, inspect the actual output (logs, screenshots, metrics, or gameplay), and report:
1. What won and what got deleted.
2. What the swarm broke (replay seeds & fixed root causes).
3. Invariants checked and permanent tests added.
4. Performance numbers and empirical proof that it actually runs.

## Bonus Vocabulary for Game / Interactive Builds
When cooking games or interactive experiences, channel concrete craft terms instead of vague adjectives:
- **Combat / feel:** favor the shooter, bullet magnetism, hit confirmation, coyote time, input buffering, air strafing, momentum preservation, weight transfer, drift forgiveness, active ragdolls, oneshot protection.
- **Visuals / world:** silhouette readability, visual weenies, sightlines, the 40-second rule (open worlds), diegetic UI, invisible tutorial, systemic interactions.
- **Audio:** sound occlusion, audio prioritization, audio ducking.
- **Progression / pacing:** loot gradient, variable ratio rewards, pity timer, economy sink, encumbrance, rubber banding, AI director.
