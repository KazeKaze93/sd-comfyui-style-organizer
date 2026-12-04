# Changelog

## 0.0.19 - 2026-12-04

### Added

- **Prompt on hover** ([#109](https://github.com/KazeKaze93/sd-webui-style-organizer/issues/109)): a **Show prompt on hover** switch in the panel header, off by default (below 800 px it is a checkbox item in the **⋯ More** menu). When on, resting on a tile (or reaching it with the keyboard) shows a card with the style's name, pack, the start of its prompt and of its negative prompt; in the gallery it opens under the tile. Escape hides the card before it closes the panel. The choice is remembered in this browser.

### Fixed

- **Keys in the style editor** ([sd-webui-style-organizer#114](https://github.com/KazeKaze93/sd-webui-style-organizer/issues/114)): pressing Space while editing a style toggled a style's selection in the grid, and the arrow, Home and End keys did not move the text cursor in the editor fields. Keys typed in the editor no longer reach the grid's keyboard navigation.

Compatibility: node inputs and outputs are unchanged and existing workflows load as before.

## 0.0.18 - 2026-11-29

### Added

- **Typed styles become chips:** type or paste a style's whole text, positive and negative, into the node and it shows as applied, on the node and in the panel, like a style applied from the panel. Before, only nodes from workflows of older versions picked styles up from their text. One style per identical text, the active source preferred; a match that is part of a larger one is left out.

### Changed

- **Wildcard chips for one style** in the panel tray show its name: `accessory: Bangles Stacked` instead of `accessory (1)`.

### Fixed

- **Panel tray after hand edits:** typing in the node's text fields updated the chips on the node but not the tray of the open panel.

Compatibility: node inputs and outputs are unchanged and existing workflows load as before. Styles picked up from typed text are recorded on the node (`sg_applied`) and saved with the workflow, single-tag styles included (Girl, whose prompt is `1girl`, shows whenever `1girl` is in the text).

## 0.0.17 - 2026-11-23

### Added

- **Chips on the node:** between the seed and **Browse Styles** the Style Grid node shows a chip for each style applied to it and each wildcard token in its text. ✕ on a chip removes that style or token from the node (one undo step); clicking a chip or **+N** opens the panel for that node. The row grows and shrinks with the node and is not saved in the workflow. Workflows from older versions show chips too.
- **The new panel** (the same one as in the WebUI extension): a one-row header with Grid / Gallery and ⋯ More, a **Gallery** view with each style's preview, presets as cards (**Apply**, **Applied · Remove**, a ⋯ menu, a tile that saves the current selection), a conflicts popover with **Remove** / **Keep both** per pair, and empty views that say why nothing is shown.
- **Edit with a new name:** the style is renamed in its own pack; its preview, favorite and preset entries follow, and if it is applied on the node the node text is updated to the saved version.
- **Favorites on the server** (`user/style_grid/favorites.json`). Favorites kept in the browser by older versions are moved there once, on the first open.
- **Backup & restore** (⋯ More): zip snapshots of your packs, presets, favorites and category order under `user/style_grid/backups/`, optionally with thumbnails. **Restore** writes a safety snapshot first; the newest 20 snapshots are kept.
- **Long names on grid tiles:** tiles stay one line high. Hovering a tile whose name is cut off, or reaching it with Tab or the arrow keys, shows the whole name on top of its neighbours without moving the grid. The gallery and the slice mode do not expand tiles.

### Changed

- **Clear prompts and selection** empties both text fields of the node completely, your own text included, and clears the selection, the active wildcards and the applied-styles record.
- **Import** skips a style only when it is a true duplicate: the same name and an identical prompt and negative prompt as a style already in a pack (or earlier in the same file). A style that only shares a name is imported. Re-importing your own export adds nothing.
- **Reordering styles in the tray** reorders the node text and the chips on the node.
- **Style library:** the panel and the node chips share one copy. Each time the panel opens it asks the server whether the library changed, with a small conditional request: a CSV file edited on disk shows on the next open, and an unchanged library is not downloaded again.
- **Opening the panel** no longer puts keyboard focus on the first card, which showed a focus ring on the first open. Arrow keys work after one Tab or a click into the grid.

### Removed

- The preview popup on hover over a tile. Previews show in the **Gallery** view.

Compatibility: node inputs and outputs are unchanged and existing workflows load as before; `widgets_values` of saved workflows do not change. **Clear prompts and selection** now also removes text you typed yourself.

## 0.0.16 - 2026-10-28

### Fixed

- **Selection after reload:** the styles you apply are saved in the workflow with the node, so reopening the panel after a page reload, after switching between Style Grid nodes, or after undo shows exactly those styles. Before, the panel guessed from the tags in the text and could highlight a short style such as a single `1boy` tag whenever a larger style containing that tag was applied.
- **Workflows saved with earlier versions:** the selection is still detected from the text, now without styles that are fully contained in another selected style. Your first apply, remove or clear stores it in the workflow.
- **Shared workflows:** a style from a pack that is not installed on this machine stays selected while its text is in the prompt, and removing it takes out the text it added.
- **Thumbnails of same-named packs:** `data/pack.csv` and `samples/pack.csv` no longer share one thumbnail. Existing thumbnails are linked to the new file names once and the old files are kept. On NTFS and most Linux file systems a link takes no extra disk space; elsewhere the file is copied. Styles whose content differs between such packs generate their thumbnail again once.
- **Sticky category header:** the header now sits on the top edge of the grid; cards no longer show above or under it while scrolling.

### Changed

- **Clear all** removes the text of the styles applied through Style Grid and the wildcard tokens; tags you typed yourself stay in the prompt.

### Security

- **Panel messages:** the Style Grid panel and the ComfyUI page now accept messages only from each other (same origin, expected window, checked contents) and no longer send them to any origin.

Compatibility: node inputs and outputs are unchanged and existing workflows load as before. The node's entry in a saved workflow gains a `sg_applied` field, which the backend ignores. Folder size tools may count linked thumbnail files twice.

## 0.0.15 - 2026-10-27

### Fixed
- **Same-named styles from different packs:** applying, removing, starring, Recent and presets now track the pack each style came from. Removing a style no longer strips tags that belong to a same-named style from another pack, and an ambiguous remove leaves the prompt untouched with a notice instead of guessing.
- **Favorites after upgrade:** favorites from earlier versions are linked automatically. A style whose name exists in several packs with identical content is starred in each of them; names whose content differs between packs are listed once in a notice so you can star the right pack again. Nothing is deleted.
- **Moving your ComfyUI folder:** favorites, presets and thumbnails stay linked after the install is moved or renamed. Packs are now identified by a short id such as `data/pack.csv`, `imports/pack.csv` or `samples/pack.csv`; `presets.json` is updated to these ids once at startup (the previous file is kept as a backup).
- **Conflict badge:** weighted tags such as `(pale skin:1.2)` are now recognized as the same tag as `pale skin`, matching what the node drops from the negative at generation.
- **Deleting a missing style** returns "not found" instead of a server error.

### Changed
- **Empty slices:** a slice wildcard such as `{sg:body:Name}` whose names match no style now resolves to nothing instead of picking from the whole category.
- **Wildcard warnings on screen:** empty slices and unknown or empty categories are reported in a Style Grid notice after the run. On frontends without the notice API they are written to the browser console.
- **Request size limits** on the Style Grid API (2 MB for most requests, 16 MB for thumbnail uploads, 50 MB for imports).
- **Path privacy:** the API no longer returns full file system paths of your packs or data files.
- Removed the unused `/style_grid/conflicts` endpoint.

Compatibility: node inputs and outputs are unchanged and existing workflows load as before. Workflows that relied on an empty slice falling back to the whole category now get no pick from that token.

## 0.0.14 — 2026-10-25

### Fixed
- **Console flood on open:** opening Style Grid no longer emits one WARNING per cross-pack duplicate style name (tens of thousands of lines with large multi-pack libraries). Cross-pack same names remain legal; identity is `(source_file, name)`. At most one DEBUG count line is logged per catalog load.
- **Triple CSV reload on open:** `normalize_presets` reads styles through the in-memory cache instead of calling `load_all_styles()` again, so a modal open parses the catalog once when files are unchanged.
- **Shared cache mutation:** categorization enriches shallow copies (`enrich_style`) instead of writing `category` / `display_name` / `has_placeholder` into cached style dicts. The node builds its wildcard pool from those copies in cache order so seeded `{sg:}` / `{sgd:}` picks stay stable.

### Added
- **Legacy `data/` CSVs:** startup warns when the extension folder still holds style CSVs that are not loaded after migration to the ComfyUI user data directory.

## 0.0.13 — 2026-10-25

### Fixed
- **Duplicate selection chips on reopen:** selecting one style (for example a row that also exists with the same prompt in other CSV packs) no longer restores six identical chips after Queue. Rehydrate collapses content-identical matches and prefers the active source file when it can.
- **Selected chip React keys:** chips in the selection bar are keyed by `(source_file, name)` so same-named styles from different packs do not collide.

### Changed
- Removed the unused `SG_PROMPT_CHANGED` host→iframe message type (it was never sent or handled).

## 0.0.12 — 2026-10-24

### Added
- **Paired negatives:** a `{sg:…}` / `{sgd:…}` wildcard in the positive text always adds the picked style’s negative prompt to the negative output (after your text, in token order). The same wildcard in the negative text reuses the positive pick, and a negative tag that is also in the expanded positive is dropped. If your packs have noisy negative prompts, your images will change.
- **Seed for random wildcards:** `{sg:…}` picks come from the new node input **seed** (the standard seed widget with control after generate). The same seed and text give the same picks, so a `fixed` seed repeats a result and the node is no longer re-run on every queue; `randomize` re-rolls every run. Shuffle wildcards `{sgd:…}` do not use it.

Compatibility: **seed** is a new optional input; workflows saved before load with **seed** 0 set to randomize, so random wildcards keep re-rolling every run.

### Fixed
- **Style Grid blank panel:** fixed the Style Grid panel intermittently going blank after scrolling a large catalog and then narrowing the list (filter, search, collapsing categories), and added a crash recovery screen with a Reload button and a collapsible Details section.

## 0.0.11 — 2026-10-15

### Added
- **Shuffle wildcards:** `{sgd:category}` and `{sgd:category:spec}` draw styles without repeats, one step per queue run. Insert them from the category right-click menu (shuffle group) or type them by hand; they get their own chip icon and are saved in presets.
- **Deck strip in the panel:** shows the shuffle seed and the next draw number while a shuffle chip is active, with **Restart** and **New deck** buttons. The two inputs behind it are hidden on the node and saved with the workflow.

### Changed
- **tests/docs:** wildcard golden parity with WebUI; unknown tokens remain stripped with warning.
- **Random wildcards re-roll reliably:** a wildcard typed in upper case (`{SG:…}`) is now re-rolled on every queue run like `{sg:…}`.
- **Cleaner node:** `active_source` (the pack filter) and the deck inputs are no longer shown on the node; source filtering and shuffle controls live in the panel.
- **Pick styles layout:** slice selection shows the card grid again instead of a single-column list.

Compatibility: node inputs are added as optional and stay hidden; existing workflows load as before.

## 0.0.10 — 2026-10-14

### Changed
- **Full keyboard navigation** (Tab into the grid, arrow keys, Home/End, Page Up/Down, Enter or Space to select, works across thousands of styles);
- **Context menus from the keyboard** (menu key or Shift+F10, arrow keys inside);
- **Escape does the right thing** (closes only the topmost layer, then clears the search, and only then closes the panel; no longer closes the panel on top of an open editor);
- **Dialogs keep focus** (Tab stays inside, focus returns when they close);
- **Visible focus ring** for keyboard users; mouse use looks as before.

Compatibility: Works with the current ComfyUI frontend. Node inputs and outputs are unchanged, existing workflows load as before.

## 0.0.9 — 2026-10-13

### Changed
- **Much faster with big libraries:** 5,000 styles open in about 0.4 s instead of 24.7 s, select/search respond in about 90 ms, only visible rows are rendered.
- **Smooth scrolling** with sticky category headers.
- **Intended font restored** (sans instead of serif fallback).
- **Selection dot is back** (instead of the check badge).
- **Cleaner cards:** the small usage counter under style names is gone; card rows keep an even gap.
- **Context menus stay on screen:** card menus and the source picker no longer get cut off at the panel edge.

Compatibility: current ComfyUI frontend; node inputs/outputs unchanged, existing workflows load as before.

## 0.0.8 — 2026-10-11

### Changed
- **Follows the ComfyUI color palette live:** the panel tracks the host light/dark theme instead of a fixed skin.
- **Higher contrast** and **clearer selection** so cards and active states read more cleanly.
- **Conflicts on click:** conflict cues surface when you select a style, not only after the fact.
- **In-panel delete confirmation** instead of a browser confirm dialog.
- **Import/Export menu stays in viewport** when opened near the panel edge.
- **Honest toolbar:** controls reflect what they actually do in the current state.
- **Visible feedback:** copy confirmation and longer error toasts so actions and failures are obvious.
- **Helpful empty results** when search or filters match nothing.
- **Reduced motion** respects the system preference where animations would otherwise run.

Compatibility: current ComfyUI frontend; node inputs/outputs unchanged, existing workflows load as before.

## 0.0.7 — 2026-10-08

### Security
- **Persistence hardening:** wrong-shape presets/usage maps raise `CorruptDataError`; `load_presets` never rewrites disk; per-file locks around presets/usage/CSV RMW; `increment_usage` uses the usage file lock.

### Fixed
- **CSV cells no longer get a leading `'` on save:** names/prompts like `-_-` and `+_+` round-trip unchanged. Older files that still have `'=` / `'+` / `'-` / `'@` prefixes are stripped in memory on load only (no rewrite on read).
- **Corrupt `presets.json` no longer wiped on save:** unreadable presets return HTTP **409** `corrupt_data` (with `path` / `bak_path`) instead of treating the file as empty and overwriting it. The panel shows a blocking banner and disables preset mutations until the file is restored from `.bak`. Atomic writes keep the last 3 backups (`.bak`, `.bak.2`, `.bak.3`).
- **Import no longer freezes the event loop on large packs:** styles are collected and written with a single `write_atomic`, offloaded via `asyncio.to_thread`.
- **Thumbnail identity:** previews and `has_thumbnail` / `SG_THUMB_DONE` matching use **`(source file, name)`**. Legacy name-only files migrate when unique across packs; ambiguous duplicates need regeneration. Thumbnail GET/upload/delete require `source`.
- **Weight-aware tag dedup:** prompt apply/unapply treats `(tag:1.2)` and bare `tag` as the same tag for dedup, matching the WebUI Style Grid fix.
- **Combos chips:** parenthetical comments and `+` separators parse into separate chips instead of one glued label.
- **Category context menu:** no longer clipped at the viewport bottom (ported/clamped like the WebUI menu).

### Added
- **`stylegrid/safe_persistence.py`:** shared atomic writer and corrupt-data guards (byte-identical with the Forge extension and csv-script copies).

## 0.0.6 — 2026-09-17

### Fixed
- Search: the autocomplete dropdown and the main grid now use the same matching logic — previously the dropdown matched style names only while the grid also matched descriptions, so a query could return cards in the grid but "no styles found" in the dropdown right above it
- StyleCard re-render cost: every mounted card was subscribed to the whole selection state, so clicking one card re-rendered every card on screen; each card now tracks only its own selection, favorite, and usage-count state
- Presets: a set applied via a preset never showed up in the sidebar's Recent list, unlike manually clicking a style
- Presets: the Save set dialog could suggest the name of a preset that was no longer actually active, since the field tracking it was never reset by ordinary manual clicks; it now checks the current selection directly against every saved preset
- Presets: a preset created straight from a manual selection didn't respond to Unapply — saving now formally claims ownership of those styles instead of leaving them tagged only as manually selected
- Presets: saving could silently overwrite an existing preset under the same name with no warning; saving now requires explicit confirmation when the name already exists
- A duplicate hex value in the category color palette meant two categories could render in the same color
- The chip row at the bottom of the panel sat flush against the edge with no padding when no wildcards were active

### Added
- Presets: a full rewrite of save and load. Save set opens a dialog with the name pre-filled from the current selection, an optional note, and an inline warning (not a browser confirm) if the name already exists. The library renders as a list of rows showing full composition, missing members, and their source pack without loading the preset first
- Presets: Apply and Unapply. Clicking Apply merges a preset into the current selection; clicking it again removes exactly that preset's own contribution, leaving alone anything a still-active preset or a manual click also wants there. Multiple presets can be active at once, each shown independently
- Presets: the saved format now includes wildcards, an optional note, and creation/last-used timestamps, not just a bare list of style names
- Toolbar: icons replaced the emoji set, grouped by action with dividers and color coding, and given accessible labels
- Sidebar: Favorites and Recent now always show, muted when empty, instead of disappearing until first used
- Fullscreen: window size and position are remembered across toggling fullscreen and across page reloads, instead of resetting to a fixed size every time

### Removed
- Random Style — the wildcard system already covers randomization at generation time, and the button picked from the entire library regardless of the active filter, which was more confusing than useful
- The old preset toolbar button, its confirm-dialog save flow, and the alternate preset-mode rendering on style cards — replaced by the rewrite above

### Changed
- StyleInfoBar and SelectedBar merged into one panel with a single height animation, instead of two independent ones that could jostle the grid above out of sync with each other

## 0.0.5 — 2026-09-13

### Fixed
- Clear all: the toolbar button now actually clears. It previously fanned out per-style unapply messages and left wildcard tokens and stale per-node bookkeeping behind; it now uses the host's complete clear path and resets the panel selection in one step
- Slice selection mode listed no styles when it was opened for a category other than the one selected in the sidebar
- Prompt text is now split on top-level commas only, treating braces as well as parentheses as grouping. Slice tokens contain commas inside their spec, so the previous splitting shredded them; this also stops weighted groups such as `(smiling, happy:1.2)` from being broken apart during apply, unapply and reorder
- Package size: stale hashed bundles are no longer accumulated in the published package — roughly 28 MB of dead build output removed, and builds now replace the output directory instead of piling onto it

### Added
- Wildcard slices: a `{sg:<category>:<spec>}` token form that randomizes over a chosen subset of a category instead of the whole thing. Spec entries are style-name suffixes with the category prefix omitted; `-` excludes, a trailing `*` is a prefix glob, and the two combine. Includes are unioned first, then excludes subtract. A spec whose names have all been removed from the CSV falls back to the full category rather than vanishing from the prompt
- Slice selection UI: the category context menu gains an entry that puts the grid into a checkbox selection mode with Select all / Clear all / Add as wildcard / Cancel. Search and the source filter stay active inside the mode, and Select all covers only what the current filter shows. The inserted token is compacted to the shortest correct form, so selecting almost an entire category writes a short exclude token rather than a long list
- Wildcard chips can be dragged to reorder, and a slice chip shows how many styles it can resolve to, with their names in the tooltip
- Test suite and CI: pytest coverage for the resolver, vitest coverage for the slice compactor, a shared fixture pinning the Python and TypeScript implementations of the slice grammar to each other, and a GitHub Actions workflow running both suites plus typechecks and lint on every push and pull request

## 0.0.4 — 2026-09-12

### Fixed
- Wrap-style templates: prompts wrapping `{prompt}` more than once now have every occurrence replaced, not just the first
- Thumbnails: styles with the same name across different packs no longer overwrite each other's cached preview version
- Style delete: the thumbnail file is now removed along with the style row instead of being left orphaned on disk
- Bundled demo pack: sample style names are now namespaced (`Demo` marker after the category prefix) so they no longer collide with real distributed packs sharing the same category taxonomy

### Added
- Click-outside-to-close: clicking outside the Style Grid panel closes it again, via a dedicated backdrop (replaces the old approach that stopped working reliably)

## 0.0.3 — 2026-08-11

### Fixed
- Wildcard source scoping: `{sg:category}` now correctly respects the selected CSV pack instead of silently falling back to the entire library
- Wildcard resolution: empty-prompt styles no longer leave literal `{sg:...}` tokens in the generated text; nested wildcards now resolve instead of surviving as raw tokens
- Style apply/unapply: fixed several cases where Clear All, rehydrate, or nested `{prompt}`-wrap styles could leave stale or incorrect tags in the node text
- Conflict detection: replaced substring matching with exact tag comparison to eliminate false-positive conflict warnings
- Usage counters: corrupted `usage.json` no longer wipes all history on the next click; writes are now atomic
- Category order: persisting a custom sidebar order now actually reaches the server (was silently failing before)
- Source filter: the selected CSV pack now consistently drives search, wildcards, and card display
- Style CRUD: editing, duplicating, or deleting styles now correctly targets the right pack when duplicate names exist across CSVs; `data/imports/` styles are now properly editable
- Thumbnails: unified the upload/list/cleanup hash scheme so previews no longer silently disappear or get wiped by cleanup
- Backup: snapshots are now a single zip (no more orphaned folders), packs with the same filename no longer overwrite each other, and Backup zips can now be restored via Import
- Import: malformed or empty import payloads now fail with a clear message instead of silently reporting success

### Added
- Delete preview option in the style card menu
- Clear Favorites / Clear Recent actions in the sidebar
- Backup zip restore support through the Import flow

### Changed
- Random style, Select All, and Presets now respect the active search/source filters instead of pulling from the full unfiltered library
- README clarified: Backup and Import/Export are documented as separate features with accurate scope

## 0.0.2 — 2026-07-21

Initial documented release on the Registry. See Registry version history for details.

## 0.0.1 — 2026-07-20

First publish.
