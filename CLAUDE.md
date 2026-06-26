**On session start:** If `HANDOFF.md` exists in this directory, read it before anything else for the latest state of the work.

# ServiceOps — Navigation Prototypes

## What this is
A set of clickable HTML prototypes exploring how the left navigation should behave in **ServiceOps** (Motadata's ITSM product), specifically the tension between the **platform module rail** (collapses to icons) and the **deep Settings side-nav** (20–30 items that can't collapse to icons). Each version takes a different stance on how the settings list yields screen space and comes back. Built as a design artifact to align the team and brief engineering — the author is a VP of Design.

## Tech stack
Plain static HTML, one file per version. **Tailwind via CDN** (`<script src="https://cdn.tailwindcss.com">`). Vanilla JS, no build step, no dependencies. Opens directly in a browser.

## Structure
- `index.html` — **versions hub**. States the shared problem and links each version with its traits. Edit the `VERSIONS` array (in the inline `<script>`) to add/relabel cards.
- `v1.html` — **Collapsible panel + peek handle.** Settings is a pinned 2nd column; collapses to a thin edge handle (hover-peek / click-pin); state remembered per screen.
- `v2.html` — **Swap nav + hide / edge-reveal.** Entering Settings *replaces* the module rail with the settings nav (Back to app). One consistent panel-left sidebar icon (top bar) toggles both. Hidden nav reveals on far-left-edge hover as an overlay.
- `v3.html` — **ClickUp-style reopen.** Two columns (module rail + settings sidebar). Collapsing the sidebar (`‹`) animates a `»` into the top of the icon rail (icons slide down). Hover `»` to peek, click to pin back.

All versions share the same app shell: constant global top bar, module icon rail with hover **submodule flyouts**, gear → Settings, Users listing → detail drill-down (replace + back), and an SLA page flagged `fullwidth`.

## How to run
No install/build. Open `index.html` in a browser (`open index.html` on macOS) and click through to each version. Each version page has a `← Versions` link back to the hub.

## Key context
- **Audience:** designers/stakeholders, not just engineers — keep code and docs readable.
- **Core design principle established:** consistency lives in *behavior + control placement*, not visual symmetry. The module rail and settings nav can look different because they serve different jobs (few top-level destinations vs a deep categorized list).
- **Decided product-faithful details:** no breadcrumb dropdown switcher; Settings has no breadcrumb sub-header (title lives in the body); the back button on detail pages lives in the content header (labeled with the parent, e.g. `← Users`), never at the screen edge.
- **Toggle icon:** the hamburger was replaced with a **panel-left / sidebar icon** for consistency across navs (per the real product).
- V2/V3 **auto-hide the sidebar (animated) on full-width pages (SLA)** and bring it back on any other settings page.
- The **gear hover popover** (settings categories) was intentionally **removed** from V2 and V3 — the gear clicks straight into Settings.

## Deployment
Repo: https://github.com/niravbhatt1317/nav-prototype
Live URL: https://niravbhatt1317.github.io/nav-prototype/

## Handoff
Latest session state is in [HANDOFF.md](HANDOFF.md) — read it first.
