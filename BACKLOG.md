# QuadTV Backlog

## Status

- Version 1.0.0, tagged `v1.0.0` on 2026-09-22.
- Parked as of 2026-12-08. No active development.
- Not listed on Firefox Add-ons (AMO). The submission was fully prepared
  (listing copy in `AMO-LISTING.md`, `REVIEWER-NOTES.md`, `PRIVACY.md`,
  manifest data-collection declaration, built zip) but never submitted.
  The remaining steps are in `docs/AMO-SUBMISSION-CHECKLIST.md` under
  "1.0.0 Submission Steps": create the developer account, take fresh
  screenshots, upload and submit.

## Shipped in 1.0.0

Ids are from the original backlog where an item maps to one.

- QTV-001 Activation from the toolbar popup on tv.youtube.com; the popup
  button is disabled on other sites. The stream being watched at activation
  carries over into stream 1 (QTV-037).
- QTV-002 / QTV-009 Iframe grid with three layouts: 2x2 (4 streams),
  1+2 (3 streams), 2-vertical (2 streams).
- QTV-004 Audio focus: one stream audible, the rest muted. Stream 1 starts
  with audio. Move it by clicking a stream's number badge, pressing 1-4, or
  using the arrow keys; Alt+M mutes or unmutes everything. Implemented by a
  per-tile frame agent (`src/content/frameAgent.js`, ADR-005,
  `docs/frame-agent.md`), not by tab muting.
- QTV-005 Audio indicator: red border and glow on the focused stream, plus a
  "Stream N" audio label in the on-grid bar. The hover speaker icon from the
  original story was not built.
- QTV-010 Popup layout selector with previews and the current layout
  highlighted; switching applies immediately while active.
- QTV-011 Layout persistence: last layout is saved to extension storage,
  including changes made in-page.
- QTV-013 Each tile is a full YouTube TV page; channels are changed with
  YouTube TV's own navigation inside the tile.
- QTV-017 (partly) In-page shortcuts: Esc exit, L or Ctrl/Cmd+Space cycle
  layouts, 1-4 and arrows for audio focus, Alt+M mute all, ? help. The same
  keys work with Alt/Option held when focus is inside a tile.
- QTV-025 to QTV-028 Resizable dividers in all layouts, ratios saved per
  layout, double-click a divider to reset it, "Reset Grid Sizing" in the popup.
- QTV-021 (partly) Streams hidden by a layout stay loaded and muted for
  90 seconds, then unload, and reload on the channel they were on. Streams
  hidden at activation are not loaded at all.
- On-grid layout bar at the top edge: switch layouts, see audio focus, open
  help, exit.
- First-run onboarding/help overlay.
- Build stamp (version, branch, commit, build time) in the popup, help
  overlay and console.
- Manifest declares no data collection (AMO requirement).
- Build and packaging: `./build.sh` or `npm run build` produces
  `dist/quadtv-1.0.0.zip`.
- 146 Jest tests in 12 suites (unit and integration), all passing.

## Open (not built)

- QTV-006 Per-stream hover controls. Only unused CSS classes remain.
- QTV-007 / QTV-008 Focus mode (maximize one stream). Only an unused
  `.focus-mode` CSS rule exists; nothing applies it.
- QTV-012 Channel selector or search inside QuadTV.
- QTV-014 to QTV-016 Presets. `StorageManager` has `savePreset`, `getPresets`
  and `deletePreset`, but nothing calls them and there is no UI.
- QTV-018 Settings page (indicator color, shortcut toggles).
- QTV-019 Systematic error handling and user-facing error states.
- QTV-020 Layout transition animations.
- QTV-022 Chrome/Edge port. The code is Manifest V2 using the `browser.*`
  API only.
- QTV-023 Coverage target, end-to-end tests, performance benchmarks.
- Stream swapping (drag to reorder streams). See "Unmerged work".
- Remembering which channel was in each stream across sessions.
- Manifest V3 migration.

## Dropped or superseded

- Multi-tab architecture (original QTV-002 / QTV-003, browser tab muting):
  abandoned for the iframe grid because window positioning was fragile and
  the UX was poor. ADR-004.
- Hybrid iframe/postMessage audio coordination (IframeBridge,
  MessageProtocol, old "Epic 2.6"): proposed in ADR-003, removed in v0.2.1 as
  unreliable. ADR-004.
- Manual per-stream audio as the permanent answer (v0.2.1 to v0.3.9):
  superseded in 1.0.0. The tiles are same-origin, so a content script inside
  each tile can own its video element. ADR-005, which partially supersedes
  ADR-004.
- 1+3 layout: replaced by 1+2 in v0.2.1 for better variety across stream
  counts. No ADR.
- Ctrl+Shift+Q toggle shortcut (QTV-017 as written, removed in QTV-036):
  collides with Firefox's Quit. No ADR.
- Dev-mode version badge: removed in v0.3.9 as non-functional; the 1.0.0
  build stamp covers the need. No ADR.

## Unmerged work

`origin/claude/evaluate-missing-features-013bmBhFqPeHsZ5LxEgrpcXn` has three
commits from November 2025 (a "v0.4.0") that are not on master: drag-and-drop
stream swapping and per-layout grid memory. The branch predates the 1.0.0
rewrite of `uiManager.js` (frame agent, hidden-stream unloading, layout bar),
so it would need a re-port rather than a merge. The per-layout grid memory
bug it fixed was fixed independently in 1.0.0 (divider positions are applied
when switching into a layout); stream swapping is the part still missing.
