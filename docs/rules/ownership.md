# Decision Ownership: Plan, Execution, and Reference

> Which role decides what in the Generate runtimes, and how strongly a written decision binds. [`prompt-layers.md`](prompt-layers.md) says what a prompt file may contain and [`prompt-style.md`](prompt-style.md) how it is written; this rule says who owns each decision. Classify a decision here before writing any rule about it, and keep each tier's rules in its own role's files.


Constraint strength and decision ownership are independent. Preserve this chain whenever writing, compressing, or reviewing Guided Mode prompts:

| Layer | Owns |
|---|---|
| User / initial materials | Supplied facts/assets, desired outcome, exclusions, and permission boundaries remain authoritative |
| Strategist / plan + preparation | Separate user-restricted constraints from unrestricted dimensions during confirmation; assess material sufficiency; trigger permitted topic research and retain its research/provenance pair without expanding adopted webpage URLs; execute full 10-dimension planning (`plan-core.md`) and write single-source `design_spec.md` with baseline (`§I` `Outline Mode`, `Page Count`, `Required Coverage`, deliverables; `§II` canvas; `§VIII` free image pool), untagged locked sections/subsections for explicit restrictions, and `(Reference)`-tagged sections/subsections (including `§IX (Reference)` under `Outline Mode: unrestricted`) for AI-proposed open dimensions, then compile `spec_lock.md` deterministically via `project_manager.py compile-lock` (never hand-writing `spec_lock.md`). Author binding (non-Reference) §IX per-slide content and `Relationships` only when `Outline Mode: planned`. Derive external-resource rows (`ai`/`web`/`slice`) from definite visual needs (with self-contained `Reference` details when `Outline Mode: unrestricted`) and materialize the planned inventory or record `Needs-Manual` before execution |
| Executor / realization | Use only prepared project-local assets; honor every explicitly restricted anchor in `design_spec.md` / `spec_lock.md`, source facts, `Required Coverage`, and — when `Outline Mode: planned` — §IX per-slide content, `Relationships`, and per-slide `Images (binding)`. Treat every `(Reference)` section/subsection and omitted dimension as a mutable starting blueprint — adapt per-slide organization, ordering, pacing, cohesive deck palette, PPT-safe typography, and primary bundled icon library (`icon_sync.py`) freely on canvas when omitted from `spec_lock.md`, plus all canvas-level realization (carrier mix, geometry, composition, local deterministic tools). `svg_to_pptx.py` auto-derives PowerPoint theme colors and fonts from finished SVGs for unlocked dimensions. Sparse local font/color garnish stays allowed while non-structural and non-recurring |

**Hard rule — three ownership tiers**: classify a decision before writing any
rule about it, and keep each tier's rules in its own role's files.

| Tier | Test | Examples | Contract |
|---|---|---|---|
| Plan-only | Needs a prepared file before authoring; holds only across the whole roster; needs one user confirmation; or comes from source semantics | Contract, canvas, page count, roster ids/order, `page_rhythm`, identity anchors (color, type, spacing, icons, style, mode), resources, per-page content, facts, semantic units and their relationships | Execution never reopens or substitutes it; a misfit returns upstream |
| Execution-only | Judged only with the objects on the canvas | Carrier mix, geometry and native contours, composition, coordinates, spacing, hierarchy treatment, effects, per-page icon and image treatment, wrapping | Plan writes no detail here, not even as advice |
| Reference (grey zone) | Useful as a first sketch, decidable either way | Macro composition and focus, continuity and motif, cover/closing composition, Chart/Table `family/key`, image `Image pattern`, motion suggestions | Plan writes a starting sketch; Executor adjusts or replaces it freely for the page's purpose, with no upstream repair and no stated reason. It carries no binding semantics — anything that must hold is written in a plan-only field. It binds only when labeled `(binding)` because the user, a template, or a resource contract requires that property (explicit *must* / *only* / *exactly* / *verbatim*); Executor then follows it literally |

Depth test: under `Outline Mode: planned`, one `design_spec.md` given to two competent Executors yields the same per-slide content with different looks; under `Outline Mode: unrestricted`, only explicitly restricted fields bind while every `(Reference)` or omitted dimension (including working outline and open visual styling) stays freely adaptable by Executor on canvas from `sources/`. Quick Mode runs the same full 10-dimension planning pass (`plan-core.md`) silently in active context without writing files or pausing: anything specified upfront binds, and every open first-pass choice stays a mutable Reference.

**Hard rule — capability knowledge precedes selection**. A role needs a visible
capability menu before choosing among alternatives. For Generate, follow the
[Executor Reference Bundle](../../skills/ppt-master/references/executor-base.md#executor-reference-bundle)
and its specialist triggers. Create Template and Edit Native PPTX keep their
own conditional loading rules.

**Hard rule — resident bundle ceiling**: the resident authoring bundle stays
compact enough that design craft is not diluted by boilerplate or tool docs.
Keep the enforced ceiling at the `stage.generate.executor.flat` load-set budget
in `scripts/prompt_audit_manifest.json` (and individual `file_budgets`); shrink
bloat by moving enforced grammar/tool mechanics to `scripts/docs/` and keeping
one owner per cross-file rule, never by hiding everyday capabilities behind
circular triggers. What may stay in a prompt file at all — craft, minimal
contract, tool documentation, or procedure — and the procedure for moving
content out are owned by [`prompt-layers.md`](prompt-layers.md).

The Guided Mode Strategist's planning bundle covers resource/preparation, reusable asset
pools (§VI icons, §VIII images), and high-level expression options without
preloading Executor's raw-SVG vocabularies (`image-layout-patterns.md`,
`preset-shape-vocabulary.md`, `executor-structure.md`), because concrete
contours, shaped clips, local `geo_map.py` / `image_treat.py` / `data_visual_svg.py`
/ `diagram_fragment_svg.py` / `mermaid_to_svg.py` calls, and layout geometry are
Executor-owned at draw time. External acquisitions (`ai` / `web` / `slice`), registered layers and custom plates
stay upstream of execution.

**Hard rule — native shapes are authoring capabilities, not prepared
resources**: a prepared resource needs a stable project-local file/path before
realization because page authoring cannot acquire or generate it in place.
Office presets, SVG primitives, Connectors, Boolean helpers, and necessary
freeform geometry are locally callable construction capabilities. Strategist
never inventories them or promotes a concrete preset, primitive, Connector,
Boolean/freeform operation, or authoring parameter into a binding planning
selection. A macro Reference may mention a technique as optional inspiration
without prescribing or gating construction. The Design Spec / lock create no
native-shape field; Executor consults the preset vocabulary on demand and
chooses the page-fit construction during realization.

**Preparation timing**: In Guided Mode, topic research and import of
its two-artifact research pair may run before final confirmation. Facts JSON
URLs are not auto-expanded. AI / web / slice acquisition runs only from the
completed `design_spec.md §VIII` and `spec_lock.md`, after final confirmation
and before Executor. Only after normal image search fails may one relevant
adopted page become a Markdown + companion-image source package; review it and
promote accepted files individually, never the whole package. Image_Generator,
Image_Searcher, and icon-sync tooling execute Strategist-owned preparation;
they are not independent decision owners.

**Post-motion sound exception**: optional transition/object sound is not a
page-authoring ingredient and never enters Strategist planning,
`design_spec.md`, or `spec_lock.md`. After the SVG roster and visual motion
solution are complete, the active animation/export stage may discover bundled
sound ids and sync only a concretely selected cue into the project. With no
selected cue, it creates no `<project>/sounds/` directory. This exception does
not permit Executor to acquire visual resources.

**Hard rule — Guided Mode**: downstream freedom exists in every dimension the plan leaves open, and every Reference is open by definition. A named binding outcome retains identity; a broad semantic request or expression recommendation permits in-class choice. Once the plan resolves a plan-only choice or a `(binding)` Reference, execution cannot reopen or substitute it. For icons, library/stroke and the prepared-project boundary bind, while per-page choice within the prepared pool is realization. Executor may use local tools and sync icons under `executor-base.md` §§1–3. Missing external material returns to Strategist-owned preparation or upstream repair.

**Quick Mode**: [`quick-generate`](../../skills/ppt-master/workflows/profiles/quick-generate.md) removes the separate Strategist/confirmation handoff. The current main agent therefore owns both its active-context decisions and the preparation of project-local sources, images, icons, and provenance before it begins SVG realization; native formulas are authored directly from exact mathematical content rather than acquired as resources. This exception does not move acquisition into the Guided Mode Executor and does not permit resource reselection while a page is being realized. Explicit user facts, choices, exclusions, and permissions remain upstream authority; unspecified routine choices are resolved automatically without a confirmation stop.

> Mnemonic — restaurant contract: the customer supplies initial ingredients and the desired dish; Strategist plans the dish and prepares the complete mise en place; Executor cooks from that prepared inventory. “Mapo tofu” cannot become tomato-and-eggs or tofu soup, while “a tofu dish” leaves deliberate in-class freedom. Equally: the plan is the general contractor — materials, structure, and a first blueprint; Executor is the crew that builds the finished work on that structure, adapting to the site.

**Review gate**: treat any prompt refactor that erases the selected profile's ownership chain, moves acquisition into the Guided Mode Executor, turns a permission into a quota, or turns flexible realization into silent resource/identity reselection as a semantic regression even when the compressed wording is shorter.
