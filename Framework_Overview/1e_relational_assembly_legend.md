# 1e. Relational & Assembly Legend
*Status: Draft / Collaborative Extension*
*File: 1e-Relational_and_Assembly_Legend.md*
*Description: Alterations, clarifications, and worded intent arising from the relational object model and assembly dialogue, capturing how normalization points, 2-bit/4-slot prediction-feedback checks, resolution mismatches, and comparable notes are used without causal or boundary assumptions.*

---

## Catch-All 3D Space (`model_space.json`)

An organizational link map connecting **Point of Normalization** to **Point of Normalization** across an assembly, paired with environmental conditions used to normalize external conditions onto models inside. It is not a rigid bounding box or formal outer wall. It organizes links and provides baseline environmental normalization without overriding or speaking on behalf of any individual container within it.

---

## UI Validity & Threshold Breakthroughs

Crossing between a model's local normalization and the surrounding `model_space.json` environment is governed by explicit checks rather than hard walls. A UI validity check verifies configuration and entries up front, while computational threshold verification determines whether focus or effects leak or break through **inward** into a container or **outward** into the broader assembly.

---

## Pre-Abstract Fluid Boundary & Virtual Condition Containers

Spatial boundaries beyond solid models allow local fluid-like dynamics and boundary behavior to be questioned before reaching a broader environmental abstraction. **Virtual generalized condition containers** carry condition or gradient states across assembly links without representing solid parts, allowing **pressure delta (`ΔP`)** across assemblies or regions to be evaluated as a directed differential without inventing a global field.

---

## Pure Point-to-Point Compute & Problem-Driven Focus

Core computation operates in pure values from point to point rather than relying on multi-factor scoring trees. What is computed—and how sharp or broad the focus is—depends on **need** and the **defined problem** under examination, tuned in UI/model settings by **durational resolution** and any **sum or oscillation** across resolutions.

---

## Point-to-Point Normalization Chain

Values move through a relational chain anchored at each side's **Point of Normalization**:

`Point → Point of Normalization ↔ Point of Normalization → Point`

The middle `Point of Normalization ↔ Point of Normalization` link holds container-to-container communication, while each side translates at its own resolution and focus level.

---

## Self-Resolution & Apparent Simplicity

How an object routes and resolves values among its own internal points relative to its **Point of Normalization** is an internal capability—a **self issue**. A container or object that appears simple (fewer exposed points or coarser resolution) may not actually be simple, and pairing simple and complex objects acts as a diagnostic stress test rather than a claim of causal force.

---

## Object Model vs. Causal Interaction

This modeling layer is an **object model** establishing structural and relational correspondence across **Points of Normalization**, not a causal interaction engine. Differences, links, or mismatches across a bridge indicate structural alignment, tension, or validity conditions rather than asserting baked-in cause-and-effect laws.

---

## 2-Bit (4-Slot) Predictor & Feedback Check

Each object's own **Point of Normalization** computation uses a 2-bit / four-slot structure to evaluate predictive math against incoming feedback—tracking **two expressed values** and **two predicted values** across flow and value without relying on heavy physical metaphors like "endo/exo" or "kinetic/potential."

---

## Self-Balance vs. Shear in Intent

When expressed values and predicted values meet across the 5-step interaction and self-resolution check at a **Point of Normalization**, they resolve either into **self-balance** (alignment within the local normalization frame) or **shear in intent** (structural/relational mismatch or tension between expressed and predicted sides).

---

## Degradation & Slant Toward Generalization

**Resolution mismatch**, shear, or focus drift becomes **degradation into generalization** when the processing slant favors a generalized understanding over point-specific distinction. When a slide into generalization occurs, the resulting data is marked **non-feedback-capable** so degraded summaries are not silently treated as intact point-level feedback.

---

## Movement in Values & Comparable Notes

Predictive scientific understanding rests on **movement within values** rather than compressed multi-term shorthand alone. Because shorthand expressions (such as `F = ma` when comparing one `F` to another `F` across unstated terms) can obscure what is actually being compared, values and relations carry **comparable notes** recording normalization reference, resolution, movement, and relation bounds—while respecting conservation, energy-mass-space context, and the reality that nothing pops into existence out of nowhere.

---

## Stop-Add-Run Modeling & Speculative Discipline

Adding a part to an assembly works like a machine that pauses, inserts the part at its normalization point and links, and starts again to see how the assembly behaves. Modeling is **speculative prediction** within known scientific bounds: the word "speculative" does not excuse loose guessing, because the whole sentence carries the scientific burden to do as well as possible while exposing where current abilities or measurements fall short.


---

## Line-Ending & Byte-Table Note (LF to CRLF on Touch)

Git may warn that `LF` line endings will be replaced by `CRLF` when the file is next touched or checked out on Windows depending on local Git line-ending configuration. Because `byte_table.csv` maps raw byte positions and values, any `LF` to `CRLF` conversion on touch shifts byte offsets and counts, producing a byte-level delta even when the text wording does not change. Normalize line endings or lock `.gitattributes` rules before generating or comparing `byte_table.csv` against a commit.