# Plan: Claude-aesthetic reskin of the PDF reader

Design: `docs/superpowers/specs/2026-08-11-claude-aesthetic-reader-design.md`

All paths are relative to `frontend/editor/src/core/`.

## Task 1 — Add palette primitives

File: `theme/primitives.css`

Append three ramps in a commented block. Literal colours are permitted **only** in
this file.

- `--p-sand-50` … `--p-sand-900` — warm light neutrals
- `--p-umber-100` … `--p-umber-950` — warm dark neutrals
- `--p-clay-300` … `--p-clay-800` — clay accent

Do not remove or edit existing primitives; other surfaces still reference
`--p-gray-*`, `--p-zinc-*` and `--p-paper`.

Verify: `task frontend:lint:colors` passes (it also rejects duplicate primitive
values, so reuse an existing token rather than re-declaring a hex already present).

## Task 2 — Remap semantic tokens

File: `theme/colors.css`

Five blocks, all of which must be updated:

1. `:root, [data-theme="light"], html[data-app-theme="light"]` — light values
2. `[data-theme="dark"], html[data-app-theme="midnight"]` — dark values
3. `html[data-app-theme="custom"]` — `--c-primary` → clay; light tinted surfaces
4. `html[data-app-theme="custom"][data-mantine-color-scheme="dark"]` — dark side
5. the two `[data-accent="default"]` blocks — **these paint the real surfaces**,
   since `ThemeProvider` always sets `data-accent="default"`

Use the value table in the design doc. Also add a `--c-reader-shadow` token (soft,
two-stop, structural black at low alpha) for Task 3.

Verify: `task frontend:lint:colors`, then `task frontend:contrast` and confirm no
text-on-surface pair regressed below 4.5:1.

## Task 3 — Flatten reader chrome

Files: `components/viewer/PdfViewerToolbar.css`, `components/viewer/SidebarBase.css`

- Toolbar: `box-shadow: var(--shadow-md)` → `var(--c-reader-shadow)`.
- Sidebar container: replace the `linear-gradient(135deg, …)` background with flat
  `var(--c-bg-raised)`; remove `backdrop-filter: blur(12px)`; remove the
  `-2px 0 16px` shadow; keep a hairline `border-left`.
- Sidebar header: flat, hairline bottom border only.

Do not change any layout, spacing or size values — this is colour and elevation
only.

## Task 4 — Fix accent leaks inside the reader

These hardcode Mantine blue and would survive the remap:

- `components/viewer/SidebarBase.css:43` — `--mantine-color-blue-6`
- `components/viewer/AttachmentSidebar.css:58` — `--mantine-color-blue-6`
- `components/viewer/BookmarkSidebar.tsx:967` — `--mantine-color-blue-5`
- `components/viewer/CommentsSidebar.tsx` — lines ~292, ~904, ~1102, ~1142
  (`c="blue"`), ~1256

Replace with `var(--c-accent-fg, var(--c-primary))`. For the Mantine `c="blue"`
prop, switch to an inline `style={{ color: "var(--c-accent-fg, var(--c-primary))" }}`
to match how the neighbouring code already does it.

Verify: `grep -rn "mantine-color-blue\|c=\"blue\"" components/viewer/` returns
nothing.

## Task 5 — Serif titles

Files: `theme/dimensions.css`, `components/viewer/SidebarBase.css`

Add `--font-serif` (system stack, no webfont) next to `--font-sans`. Apply to
`.sidebar-base__header-title`.

## Task 6 — Verify

- `task frontend:lint:colors`
- `task frontend:lint:css`
- `task frontend:typecheck:core`
- `task frontend:contrast` (report; confirm no regression)

Build a static token-accurate before/after preview of the reader and publish it as
an artifact for visual sign-off. The Java backend cannot run here (no JDK), so the
full app cannot be launched — do not claim it was.
