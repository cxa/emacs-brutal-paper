# Changelog

## [0.1.3] - 2026-12-13

- Rename `brutal-paper-rounded-frame-chrome` to
  `brutal-paper-undecorated-round-if-supported` and keep the old name as an
  obsolete alias. The option defaults to off, checks build support, and
  applies the style at frame creation to avoid crashes during Desktop restore.
- Add configurable tab bar backgrounds via
  `brutal-paper-tab-bar-background-style`, `brutal-paper-tab-bar-background`,
  `brutal-paper-set-tab-bar-background-style`,
  `brutal-paper-tab-bar-background-style-for-frame`, the built-in
  `retro-japanese-sky` illustration, local SVG files, and per-tab
  `:background-style` entries in custom tab models.
- Take the space of a full tab row from the widest tabs first. A short tab such
  as `main` keeps its full name and no longer shows only an ellipsis.
- Cut a long sub-tab description with an ellipsis to fill the free space of its
  tab. Before, the tab dropped the whole description and left the space empty.
- Keep a full sub-tab row on one line. A 1-pixel fill after the tabs made the
  row wider than the frame and added an empty tab-bar line below it.
- Give single-line echo text and native input identical vertical padding and
  height. Reserve this minimum during native resizing so clearing a message or
  entering and leaving a single-line prompt does not move workspace windows.
- Draw sub-tab order numbers in the parent-tab font, also when the sub-tab
  text has a font of its own. Set `brutal-paper-sub-tab-order-font` to
  `:sub-tab`, a family or a face to change it.
- Close a window from its title: the order badge shows a cross while the mouse
  points at it, and a click deletes the window. Set
  `brutal-paper-window-title-close` to nil to turn this off.
- Add `brutal-paper-style-minibuffer` to restyle an open native minibuffer
  after returning a prompt from another window or child frame.
- Align native `header-line-format` rows with the paper margins while keeping
  clickable properties and avoiding right-edge bleed, and preserve the real
  cursor across native minibuffer footer installation and reload.
- Leave a frame alone when focus only moves to one of its child frames, such as
  a popup input, and back: the refresh redrew the whole frame and flashed it.
- Add `brutal-paper-window-style`, a public plist of a window's paper, Canvas,
  ink, title colours and title geometry, for packages drawing matching chrome.
- Add `brutal-paper-window-footer-image`, the built-in footer for a window.
- Document buffer-local `brutal-paper-mode-line-format` values as supported.
- Truncate long window titles with an ellipsis so they end before the right-side
  metadata and compact menu in narrow windows.
- Add `brutal-paper-window-title-badge-function`, letting a buffer draw a picture
  in its title's order badge in place of the window number.
- Add `brutal-paper-window-title-show-order`, to show every window number again
  while selecting windows by number.
- Add `brutal-paper-show-window-title-position` and
  `brutal-paper-show-window-title-status` to hide the title's line position or
  buffer state, with their separators.
- Add `brutal-paper-show-window-title-mode`, to hide the title's mode name.
- Add `brutal-paper-window-title-position-function`, replacing a buffer's line
  position with its own metadata, such as a preview's dimensions; it keeps its
  room before a long buffer name in narrow windows.
- Add `brutal-paper-window-title-icon-function`, an icon square beside the
  window number that stays visible during numbered window selection.
- Add `brutal-paper-window-number-string`, a window's number badge alone, for a
  buffer-local `brutal-paper-tab-line-format` of its own.
- Add `brutal-paper-current-sub-tab-font` and
  `brutal-paper-inactive-sub-tab-font` to give sub-tabs a separate font source.
- Add `brutal-paper-show-window-title-metadata` to hide all right-side window
  title metadata per buffer.
- Render `global-mode-string` status at the right edge of the parent tab row.
- Repaint frame margins and dividers when a tab's resolved Canvas colour
  changes.
- Map Emacs font weights (such as `semi-bold`) to numeric CSS values in SVG
  rendering, center SVG tab and window titles on their ink boxes, preserve
  custom tab title casing, and skip deferred echo-area styling during active
  `isearch`.

## [0.1.2] - 2026-08-27

- Add user-defined parent- and sub-tab status badges with theme-aware faces
  and built-in dots, check, cross, and dot icons.
- Animate running-state dots in a fixed-width marker without full-frame
  redraws.
- Center workspace order labels inside their badges.
- Cover status badges in the E2E fixture and slow presentation changes to ten
  seconds.

## [0.1.1] - 2026-08-26

- Preserve graphical Emacs 31.1 support with SVG structural images.
- On Emacs 32+, reuse Canvas image objects for structural fills, spacing, and
  footer shadows; repaint their ARGB32 buffers with `canvas-refresh`.
- Keep Emacs 32's native inter-row baseline from closing the selected parent
  tab's opening.

## [0.1.0] - 2026-08-26

- Initial public release for graphical Emacs 31.1 and later.
- Adaptive paper-and-canvas chrome layered over the user's colour theme.
- Reversible global `brutal-paper-mode` lifecycle.
- Workspace tabs and consumer-defined sub-tabs.
- Per-window titles, gutters, hard shadows, and styled echo/minibuffer areas.
- Configurable colours, typography, spacing, logo visibility, and mode-line
  content.
- Automated ERT and graphical E2E coverage.
