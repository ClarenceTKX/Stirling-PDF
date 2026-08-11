# Claude-aesthetic reskin of the PDF reader

Date: 2026-08-11
Status: approved

## Goal

Reskin Stirling-PDF's PDF reader in the visual language of Claude (claude.ai):
warm ivory paper surfaces, a clay accent, warm-black dark mode, hairline borders,
tone-based rather than shadow-based elevation, and a serif voice for titles.

Scope is **app-wide** at the token layer, with additional work on the reader's own
chrome. Clay **replaces** blue as the default accent in both light and dark.

## Why app-wide

The reader is not a self-contained surface: it sits inside the workbench rails and
shares every `--c-*` token with them. Scoping warm tokens to the viewer subtree
would leave a visible cool/warm seam at the rail edge. The `core/theme/` token
system exists precisely to make an app-wide palette swap a contained change.

## What the aesthetic is, concretely

| Trait | Claude | Stirling today |
|---|---|---|
| Canvas | warm ivory `#F0EEE6` | cool paper `#f5f4f1` |
| Accent | clay `#D97757` | blue `#3b82f6` |
| Dark base | warm black `#262624` / `#1F1E1D` | neutral zinc `#141416` / `#1a1a1d` |
| Elevation | tone shifts, hairline borders | drop shadows, gradients, backdrop blur |
| Radii | 8–12px | 8–12px (already aligned) |
| Titles | serif display | sans throughout |

## Architecture

Three layers, in dependency order. Layer 1 does most of the visual work; layers 2
and 3 fix the places that would otherwise stay cool-grey or over-decorated.

### Layer 1 — Tokens

`core/theme/primitives.css` gains three ramps (literals live only here, per the
theme README):

- `--p-sand-*` — warm neutral ramp for light mode (50…900)
- `--p-umber-*` — warm neutral ramp for dark mode (100…950)
- `--p-clay-*` — the accent scale (300…800)

`core/theme/colors.css` remaps the `--c-*` semantics onto those ramps.

**Which blocks actually matter.** `ThemeProvider` always sets
`data-app-theme="custom"` **and** `data-accent="default"`. So surfaces are painted
by the two `html[data-app-theme="custom"][data-accent="default"]` blocks, while
`--c-primary` comes from the `html[data-app-theme="custom"]` blocks. All four must
change, plus the `:root` light block and the `[data-theme="dark"]` midnight block
(used by Storybook and the portal). Note the theme README's reference to
`core/utils/customPrimary.ts` is stale — that file no longer exists, and there is
no runtime accent derivation to update.

Target values:

| Token | Light | Dark |
|---|---|---|
| `--c-bg` (page-canvas surround) | `#F0EEE6` | `#1F1E1D` |
| `--c-bg-raised` (toolbar, sidebars) | `#FAF9F5` | `#262624` |
| `--c-surface` (cards, menus) | `#FFFFFF` | `#262624` |
| `--c-surface-raised` | `#FFFFFF` | `#30302E` |
| `--c-surface-sunken` | `#EBE9DF` | `#191918` |
| `--c-input-bg` | `#FFFFFF` | `#30302E` |
| `--c-hover` | `#F5F4EE` | `#2B2A28` |
| `--c-active` | `#EBE9DF` | `#30302E` |
| `--c-text` | `#141413` | `#FAF9F5` |
| `--c-text-muted` | `#57554E` | `#C2C0B6` |
| `--c-text-subtle` | `#6E6C64` | `#8F8D84` |
| `--c-border` | `#E5E3DA` | `#3A3A37` |
| `--c-border-subtle` | `#EBE9DF` | `#2B2A28` |
| `--c-border-strong` | `#B8B5A6` | `#57564F` |
| `--c-primary` (fills) | `#C96442` | `#D97757` |
| `--c-accent-fg` (accent as text) | `#A84B2F` | `#E8A183` |

Elevation stays monotonic in the direction the theme README documents
(`bg` < `bg-raised` < `surface`), which for a reader also means the page-canvas
surround is the deepest tone in both modes, so pages sit forward of it.

### Layer 2 — Reader chrome

- `PdfViewerToolbar.css` — swap the `--shadow-md` drop shadow for a new soft
  warm-neutral shadow token, so the floating bar reads as a card rather than a
  slab.
- `SidebarBase.css` — drop the 135° gradient, the `backdrop-filter: blur(12px)`
  and the `-2px 0 16px` shadow in favour of a flat `--c-bg-raised` panel with a
  hairline left border. Removing the blur also removes a per-frame compositing
  cost on a surface that scrolls thumbnails.
- Accent leaks — `SidebarBase.css`, `AttachmentSidebar.css`,
  `BookmarkSidebar.tsx` and `CommentsSidebar.tsx` hardcode
  `var(--mantine-color-blue-*)` and `c="blue"`. These would stay blue after the
  remap and must move to `var(--c-accent-fg, var(--c-primary))`.

The page canvas itself needs no change: `LocalEmbedPDF` already paints the
`Viewport` with `var(--c-bg)`, so it follows the remap for free. The existing
normal/dark/sepia page render mode is left alone.

### Layer 3 — Typography

Add a `--font-serif` token to `core/theme/dimensions.css` using a system serif
stack (`ui-serif, Georgia, "Iowan Old Style", …`). No webfont is added, so
offline, air-gapped and desktop builds are unaffected. Applied to sidebar panel
titles only — body and controls stay on the existing Inter sans stack.

## Contrast

Verified against WCAG 2.1 by relative luminance:

| Pair | Ratio | Requirement |
|---|---|---|
| `--c-text` `#141413` on `--c-bg` ivory | 17.6:1 | 4.5:1 ✓ |
| `--c-text-muted` `#57554E` on ivory | 7.1:1 | 4.5:1 ✓ |
| `--c-text-subtle` `#6E6C64` on ivory | 5.0:1 | 4.5:1 ✓ |
| `--c-accent-fg` `#A84B2F` on ivory | 5.4:1 | 4.5:1 ✓ |
| `--c-accent-fg` `#E8A183` on dark | 7.7:1 | 4.5:1 ✓ |
| white on `--c-primary` `#C96442` (light) | 3.9:1 | 3:1 UI ✓ |
| white on `--c-primary` `#D97757` (dark) | 3.1:1 | 3:1 UI ✓ |

The filled-accent pairs meet the 3:1 bar for UI components but not 4.5:1 for small
text. This matches what claude.ai itself ships, and light mode is on par with the
outgoing blue `#3b82f6` (3.94:1); dark mode is marginally below it. Accent used as
*text on a surface* must therefore use `--c-accent-fg`, which clears 4.5:1 in both
modes — the split the theme README already prescribes.

## Verification

- `task frontend:lint:colors` — enforces literals-only-in-`primitives.css`.
- `task frontend:contrast` — the repo's own WCAG report, for a second opinion on
  the table above.
- `task frontend:typecheck:core` and `task frontend:lint:css`.
- A static, token-accurate before/after preview of the reader, published as an
  artifact for visual sign-off.

There is **no JDK on this machine**, so the Java backend cannot run and the full
app cannot be launched end-to-end. Visual confirmation therefore comes from the
static preview and from Storybook, not from a running instance. This limit is
recorded here rather than worked around.

## Out of scope

- The 260+ pre-existing hardcoded colours elsewhere in the app (a separate
  migration the theme README already flags). Only accent leaks *inside the reader*
  are fixed here.
- Re-theming the page content itself beyond the existing render modes.
- Adding webfonts.
- Any change to reader behaviour, layout or functionality. This is a skin.
