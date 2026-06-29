# Handoff — 2026-06-26 18:01

## Location
Project folder: `~/Claude-Projects/Service-ops/nav-prototype/` (moved here from `Personal/` on 2026-06-26). Git remote and live URL are unchanged.

## Read first
This `CLAUDE.md` was just created — see it for full project context (especially **Structure** for what each version does, and **Key context** for the design decisions that are locked in).

## What we worked on this session
Built a three-version clickable prototype suite exploring how the ServiceOps left navigation should handle the deep Settings side-nav vs the platform module rail — to resolve the "how do users reopen a hidden settings sidebar, and how do we keep it consistent?" problem.

## Completed
- **Shared app shell** across all versions: constant global top bar (panel-left toggle, logo, action icons), module icon rail with expand/collapse, hover **submodule flyouts** (Assets/Requests/CMDB/Reports), gear → Settings, Users listing → user detail drill-down (replace + `← Users` back button), SLA page flagged `fullwidth`.
- **`index.html`** versions hub — frames the shared problem, links V1/V2/V3 with trait chips.
- **V1** — pinned settings panel collapses to a peek handle; per-screen memory; plain breadcrumb; no dropdown switcher; Settings has no sub-header.
- **V2** — swap model: Settings *replaces* the module rail (Back to app); consistent panel-left toggle; hidden nav reveals on far-left-edge hover as overlay; animated width collapse.
- **V3** — ClickUp-style: two columns; `‹` collapses sidebar and animates a `»` into the top of the icon rail (icons slide down); hover `»` = peek overlay, click = pin back.
- **Both V2 & V3**: auto-hide sidebar (animated width) on full-width SLA page; auto-show on any other settings page.
- Removed the **gear hover popover** (settings categories) from V2 and V3.

## In progress
Nothing mid-flight. All three versions are functional and were opened/verified in the browser.

## Next steps
- Get the VP's verdict on which direction to take forward (leaning V1 as default, borrowing V2's full-width behavior) — or keep comparing.
- Optional: decide whether a *manual* hide should persist across navigation, vs the current "auto-show on any non-full-width page" behavior (V2/V3). Author was asked; pending preference.
- Optional eng-handoff: short interaction spec (states + transitions per tier) once a direction is chosen.
- Possible later: replace placeholder content with real ServiceOps screens; tighten to brand visuals for a stakeholder demo.

## Decisions made
- **Consistency = behavior + control placement, not visual symmetry** — the framing that resolves the original "inconsistent navs" concern.
- **No breadcrumb dropdown switcher; no Settings sub-header** — kept product-faithful; page title lives in the body; re-navigation lives on the panel/handle.
- **Detail back button** sits in the content header, labeled with the parent (`← Users`), never at the screen edge — so it never collides with the collapsed-sidebar handle.
- **Panel-left sidebar icon** replaces the hamburger for a consistent toggle affordance across both navs.
- **Dropped earlier V2 (overlay drawer) and V3 (top tabs)** concepts — the author didn't like them; replaced with the swap and ClickUp models respectively.

## Gotchas & notes
- Pure static HTML + Tailwind CDN; no build. Just open in a browser.
- CSS gotcha encountered & fixed: an inline `display` style beats the Tailwind `hidden` class — panel visibility is now driven through a single `applyState`/`applyNav`/`applySettingsState` function per version (the single source of truth). Keep it that way when editing.
- Hide animations use a **width transition** (not `display:none`) so the collapse is smooth; collapsed state is `width:0` + `border-right-width:0`, still `display:flex`.
- Was not a git repo at session end (publish step initializes it).
