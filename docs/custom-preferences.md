# Custom preferences (jaredrooprai/gridcraft)

_Last updated: 2026-12-26._

This fork of GridCraft (`main` on `jaredrooprai/gridcraft`; upstream is `storytold/gridcraft`)
carries behaviour changes that its owner wants kept. Some deliberately differ from Excel. This
file is the spec for re-applying them to a newer GridCraft, by merging upstream or starting from a
fresh checkout.

## For the agent doing the port

- **Port the behaviour, not the code.** Each section says what the user should see. The code
  pointers and commits below are where it lived at the time of writing and may have moved.
- **Check upstream first.** Upstream may already do some of these. Where a section differs from
  Excel on purpose, keep this fork's behaviour.
- **Every change lands with tests.** The tests named here are the acceptance checks. Rewrite them
  to fit the new code if needed, but keep what they assert.
- **Follow the repo's rules** (`CLAUDE.md`): no panics, everything is a command, the UI is thin,
  `cargo xtask ci` passes.
- **Commits are credited to the user alone:** no `Co-Authored-By` or other AI attribution.
- **Commit to `main`; ask before pushing** to the `fork` remote.
- **macOS is the primary platform.**

## 1. Num Lock keypad mode (removed)

Removed on 2026-10-23 at the user's request; don't port it. The fork once read the keypad from
winit before eframe (`apps/gridcraft/src/keypad.rs`, commits `118b050`, `5894e53`, `be39910`) so
Num Lock turned keypad 4 8 6 2 into arrows and 7 into F2. The desktop app is back to upstream's
`eframe::run_native` startup. The user now gets keypad arrows system-wide from Karabiner-Elements
instead (Control + keypad 8/4/6/2 → arrow keys, `~/.config/karabiner/`), outside this repo.

## 2. Cmd + / Cmd − insert and delete whole rows and columns

- **Whole rows selected:** Cmd+− deletes them, and Cmd++ inserts as many rows above them. No
  dialog opens.
- **Whole columns selected:** the same, with columns.
- **A plain range or the whole sheet:** the Delete Cells / Insert Cells dialog opens to ask how
  to shift.
- **Cmd++ can be pressed three ways:** Cmd+Shift+=, Cmd+= when whole rows or columns are
  selected, and Cmd + keypad +, which arrives without Shift.
- Since section 1's keypad wrapper was removed, Cmd + keypad +/− reaches the app as egui reports
  it. A PC-style keypad that sends a fake Command release before its keys may not trigger it.

Where it lived: `crates/ui-egui/src/ribbon/shortcuts.rs`, in `shortcut()` and `insert_lines()`.

Upstream 0.8.0 added Excel's version of this (Ctrl+Shift+= and Ctrl+− on whole rows or columns,
with `whole_lines()` covering several areas and `single_area()` sending a multi-area insert to the
dialog). Upstream now also takes the keypad + (a `Key::Plus` without Shift) itself. The fork keeps
upstream's checks and adds only one thing on top: Cmd+= inserts when whole rows or columns are
selected (`|| whole_lines(app).is_some()` in the `Key::Plus | Key::Equals` guard).

Test: `cmd_plus_and_minus_insert_and_delete_whole_rows_and_columns`.

Commits: `5894e53`, `be39910`.

## 3. A leading + or − starts a formula

This matches Excel.

- **`+20+20` becomes the formula `=+20+20`**, showing 40. `-5-3` becomes a formula showing −8.
- **A plain signed number stays a constant:** `+20` and `-5`.
- **Input that doesn't parse as a formula stays text:** `+1 555 1234`.
- **Pointing works after a leading sign.** With `+`, `-`, `+20+` or `-5-` typed, an arrow or
  click inserts a reference.

Where it lived: `input_to_cell` in `crates/engine/src/cmd/edit/cell.rs`; `EditState::is_formula`
and `can_point` in `crates/ui-egui/src/editor.rs`.

Since the 2026-11-30 merge upstream does the engine half itself (#2029): `is_formula_input` calls
`gridcraft_core::parse::starts_formula`, which takes any `+`/`-` entry that isn't a number or a
signed time (`+1:30` stays text), and `input_to_cell` falls back to text when `=<entry>` doesn't
parse. The fork's own `is_signed_arithmetic` was dropped as redundant. `EditState::is_formula` keeps
the fork's rule (any leading `=`, `+` or `-`) with upstream's Python-mode guard in front.

Tests: `a_leading_sign_starts_a_formula` and `a_leading_sign_points_like_equals`.

Commit: `5f326cd`.

## 4. Cmd/Ctrl + arrow in point mode jumps to the edge of the data

While pointing in a formula, Cmd+arrow (Ctrl+arrow on Windows and Linux) moves the reference to
the edge of the data, like Cmd+arrow in the grid. From a cell below `A1:A5`, it goes to `A5`,
then `A1`. A new reference, after another operator, jumps from the edited cell.

Upstream now has the jump itself (`editor_arrow_keys` in `crates/ui-egui/src/formula_bar.rs` and
`point_move` in `crates/ui-egui/src/grid/interact.rs`, with its own test
`ctrl_arrows_in_point_mode_jump_to_the_edge_of_the_data`). What the fork keeps on top is where a
new reference starts: `EditState::point_origin` (editor.rs) picks the last pointed cell only while
the caret is at the end of that reference (upstream's `point_at_caret`), else the edited cell, and
`point_move` calls it. Upstream's Shift+arrow `point_anchor` is ignored for a new reference for the
same reason (`continues` in `point_move`). Upstream's `pointing_along_a_frozen_row_keeps_the_edited_cell_in_view`
sets `point_cell` without a pointed reference; the fork's copy also sets `point`.

Test: `cmd_arrows_in_point_mode_jump_to_the_data_edge`.

Commit: `e2dbbaf`.

## 5. The in-cell editor keeps the cell's size

This deliberately differs from Excel. While editing in a cell, the editor doesn't grow to fit
long or multi-line text; the text scrolls inside the cell's own rectangle.

Where it lived: `in_cell_editor` in `crates/ui-egui/src/grid/editor.rs`. The editor field is single-line
(`editor_widget(.., false, ..)`) even in a Wrap Text cell, so it scrolls sideways to keep the caret
inside the cell.

Upstream later made the editor widen to one long line and, with Wrap Text, wrap and grow down. Its
tests for that are rewritten in the fork: `one_long_line_keeps_the_editor_at_the_cells_size`
(`tests/it/in_cell_editor_size.rs`) and `a_long_edit_stays_in_the_cells_own_rectangle`
(`tests/it/in_cell_editor_wrap.rs`, where `the_editor_measures_the_text_at_the_fields_wrap_width`
was dropped).

Commit: `353cd91`.

## 6. New workbooks default to `#,##0`

This deliberately differs from Excel. Numbers in new workbooks show without decimals and with
thousands separators. The `defaultNumberFormat` preference controls it, and `"General"` restores
Excel's default. Automatic date, percent and currency formats still apply when typed.

Where it lived: `unformatted()` in `crates/engine/src/cmd/edit/cell.rs` (also used by `clipboard.rs`) and `crates/engine/src/lib.rs`, with the
preference also threaded through `fill.rs` and `cmd/print.rs`.

Commit: `055fd75`.

**Upstream tests:** upstream's engine tests assume Excel's General default. A test file that types
numbers and checks their format sets `s.prefs.default_number_format = "General"` in its session
helper (as `crates/engine/src/tests.rs` and `crates/engine/tests/range_fill_formats.rs` do). Do the
same for any new upstream test that fails on `#,##0` versus `General`.

## 7. Control+R and Control+D fill right and down on macOS

As in Excel for Mac, Control+R runs `edit.fillRight` and Control+D runs `edit.fillDown`,
alongside Command+R and Command+D.

Where it lived: `crates/ui-egui/src/keymap.rs`.

Commit: `2db6e0b`.

## 8. Clicking the zoom percentage opens Zoom ready to type

Clicking the zoom percentage in the status bar does three things:

- the cursor becomes a pointing hand over it
- the Zoom dialog opens with the caret in the Custom (%) box
- the current value is selected, so typing a number and pressing Enter sets the zoom

Mechanism: upstream 0.11 redrew Zoom as its own `zoom()` body, in `crates/ui-egui/src/dialogs/zoom.rs` since 0.12
and added `take_first_focus`, which asks for focus every frame until the field has it and then
selects its value. The fork calls it on the Custom box's `DragValue`, with
`update_while_editing(true)` so Enter in the same frame confirms the typed number. (Before 0.11 the
fork had its own `Dialog::with_focus` doing the same.) The test opens Zoom three times.

Test: `clicking_the_zoom_percentage_puts_the_cursor_in_the_custom_box`.

Commit: `7c832fa`.

## 9. Wider gap between the macOS traffic lights and AutoSave

Title-bar content starts 16 pt after the last traffic light (`MAC_LIGHTS_GAP`).

Commit: `9172f94`.

## 10. Typed function names stay in AutoComplete

Typing a whole function name, such as `=npv`, keeps it in the AutoComplete list, so Tab completes
it to `=NPV(` instead of moving to the next cell.

Commit: `bfd327d`.

## 11. Delete only empties the cell

This deliberately differs from Excel for Mac, where Delete (Backspace) clears the cell and starts
editing it. Here Delete clears the selection's contents and the cell is not opened for editing.
Fn+Delete (forward delete) also only clears.

Where it lived: the `Key::Backspace` arm of the grid's keyboard handler in
`crates/ui-egui/src/grid/keyboard.rs`.

Test: `delete_clears_the_cell_without_editing_it`.

## 12. Control+Shift+C is Format Painter, and the painter applies on click or arrow move

This deliberately differs from Excel. (From 2026-10-14 to 2026-10-19, Cmd+S was the painter and Save
had no shortcut; the user moved it back. Cmd+S is Save, as in Excel.)

- **Control+Shift+C picks up the active cell's format**, like clicking the Format Painter brush.
  Pressing it again before using it cancels. It's Control, not Command. On Windows and Linux
  egui turns Ctrl+Shift+C into Copy, so in practice it's macOS only.
- **The next cell clicked, dragged across or moved to with an arrow key takes the format.** The
  painter then ends. Shift+arrow (extending the selection) doesn't paint. Double-clicking the brush
  still keeps it on for several targets.
- **Applying on click is upstream's now** (`format_painter_apply` in `crates/ui-egui/src/grid/interact.rs`,
  since 0.11, on mouse release over cells or headers). The fork only adds the arrow-key part: the
  grid's `mv` closure calls `format_painter_apply` after a move without Shift.

Where it lived:
- `Shortcut::FormatPainter` in `crates/ui-egui/src/keymap.rs` (the key and the toggle)
- `format_painter_apply` (called from the arrow-key `mv` closure) in `crates/ui-egui/src/grid/keyboard.rs`
- the `edit.formatPainter` shortcut metadata (`Ctrl+Shift+C`) in `crates/engine/src/cmd/edit.rs`
- the brush tooltip in `crates/ui-egui/src/ribbon/home.rs`

Test: `control_shift_c_picks_up_the_format_for_the_next_cell_clicked_or_moved_to` (which also
checks that Cmd+S doesn't pick up the painter).

## 13. Frozen panes keep their gridlines when scrolled (fixed upstream, nothing to port)

This was a bug fix rather than a preference. With columns frozen, scrolling right left the frozen
columns without row gridlines (they looked white). Frozen rows lost their column gridlines when
scrolling down. The cause: each pane drew its lines out to the start of the next column or row,
which past a freeze is in the scrolled pane.

Upstream fixed it (#2544) with `Geo::x_end` and `Geo::y_end`, which `paint_gridlines` in
`grid/quadrant.rs` uses for the pane's far edges. On 2026-11-08 the fork dropped its own
`gridlines()` helper and its test `frozen_panes_keep_their_gridlines_when_scrolled`; upstream's
`tests/it/text_overflow_scroll.rs` covers the lines.

## 14. Cmd+2 opens Zoom

This isn't an Excel shortcut. On macOS, Cmd+2 opens the Zoom dialog the same way clicking the zoom
percentage does (section 8): the caret is in the Custom (%) box with its value selected, so typing
a number and pressing Enter sets the zoom. It's macOS only, because on Windows Ctrl+2 is Bold.
(For a few minutes on 2026-10-23 it was Option+2; the user moved it to Cmd+2.)

Where it lived: `Num2 if cmd && !s && mac` in `lookup()` in `crates/ui-egui/src/keymap.rs`
(matched by the physical key, so other layouts work too).

Test: `command_2_opens_zoom_ready_to_type`.

## 15. Format Cells works from the keyboard, with quick 0, #,##0 and 0%

This deliberately differs from Excel.

- **Quick formats.** The Number tab starts with three buttons, `0`, `#,##0` and `0%`. Pressing one
  (click, Space or Enter) applies that format to the selection and closes the dialog. They were
  dropped from the list of format-code buttons below them, so each appears once.
- **The keyboard starts on the first quick format** when the dialog opens on the Number tab
  (otherwise on the current tab). Cmd+1, Right, Enter applies `#,##0`.
- **Tab and Shift+Tab** move through every control and wrap around inside the dialog; focus
  never escapes to the ribbon or grid.
- **The tab strip is one Tab stop** (the current tab). Left/Right switch tabs, wrapping.
- **The Number categories are one Tab stop** (the selected category, or General when none
  matches). Up/Down pick a category, wrapping, and the Sample follows.
- **Elsewhere the arrow keys move focus** to the nearest control (egui's own behaviour). Sliders
  take Left/Right to change their value, text fields take them to move the caret; Tab leaves both.
- **Space or Enter presses the focused control.** Enter is also OK, except on a focused Cancel,
  where it cancels, or while a drop-down is open. The Cancel rule is in `ok_cancel_buttons`, which
  every dialog's OK/Cancel row uses.
- **A green ring** (`Tokens::accent`) marks the focused control.

Where it lived: `format_cells`, `list_item`, `arrow_step` and `QUICK_FORMATS` in
`crates/ui-egui/src/dialogs/format_cells.rs`, and `ok_cancel_buttons` in `dialogs/show.rs`. Unselected list entries use
`Sense::CLICK` without `FOCUSABLE`, so Tab passes over them. The Tab wrap is decided at the start
of the frame from last frame's first and last stops (egui temp data `formatCells.tabEnds`), because
egui moves focus as each widget is drawn.

Tests: `crates/ui-egui/tests/it/format_cells_keyboard.rs`.

## 16. Option+Left and Option+Right change the decimal places

This deliberately differs from Excel for Mac, where Option+Right and Option+Left go to the next and
previous sheet. On macOS, with the grid focused, Option+Left runs `home.increaseDecimal` and
Option+Right runs `home.decreaseDecimal` (`#,##0` → `#,##0.0` → `#,##0.00`). Cmd+Page Down / Page Up
(Cmd+Fn+Down / Up on a Mac keyboard) still change sheets. In a cell being edited, Option+arrow
still moves the caret by word. Windows' Alt+Shift+Right / Left (group / ungroup) are unchanged.

Where it lived: the `ArrowLeft` / `ArrowRight` `alt && !s && mac` arms of `lookup()` in
`crates/ui-egui/src/keymap.rs`.

Tests: `option_left_and_right_add_and_remove_a_decimal` (`tests/it/interaction.rs`) and the
`lookup` assertions in `windows_and_mac_variants` (`tests/it/keyboard_shortcuts.rs`).

## 17. Control+7 edits the active cell

This isn't an Excel shortcut. On macOS, with the grid focused, Control+7 opens the active cell
for editing with its contents kept and the caret at the end, like F2 or Excel for Mac's
Control+U. Both the number row's 7 and the keypad's 7 work (the keymap matches the physical key,
and egui reports keypad 7 as `Num7`). Control+Shift+7 is still the outline border.

Where it lived: `Num7 if ctrl && mac && !s && !m.command` in `lookup()` in
`crates/ui-egui/src/keymap.rs`.

Tests: `control_7_edits_the_cell_keeping_its_contents` (`tests/it/interaction.rs`) and the
`lookup` assertions in `windows_and_mac_variants` (`tests/it/keyboard_shortcuts.rs`).

## 18. Dark mode darkens the sheet itself

Upstream's dark theme only darkens the chrome: the cells stay white paper, like Excel's default.
In this fork, dark mode darkens the cells too:
- The cell area is `0x1F1F1F` and the gridlines are `0x3A3A3A`. Merged areas and the in-cell
  editor use the same background.
- Selection has a brighter green.
- Text and border colours are adjusted by `sheet_ink()`:
  - Automatic ink and other near-black greys on an unfilled cell use the light cell text colour
    `0xE6E6E6`.
  - Other colours too dark to read are lightened, keeping their hue.
  - A cell with its own fill keeps its colours.
- The in-cell editor picks black or white ink for its text, the same way it already did for the
  caret.
- What upstream draws straight on the cells (the macro Check and debugging outlines, trace arrows,
  the PY tag) is lighter on the dark sheet, so it keeps the 3:1 contrast upstream's WCAG test asks
  for. The PY tag takes the formula bar badge's light green with dark text.
- Form controls on the sheet (filter buttons, sliders, buttons) keep their own light look in both
  themes, as upstream has it. The active row's tint (`active_row`) already has a dark value
  upstream.
- Charts, Print Preview and printing stay white.

Where it lived:
- The dark values of `grid_bg`, `gridline`, `page_break` (dashed page breaks, `0xA0A0A0`), `cell_text`, `sel_fill`, `sel_border` and
  `sheet_ref_colors` in `Tokens::palette()` in `crates/ui-egui/src/theme.rs`. Since 0.12 the
  reference colours typed in the in-cell editor are the dark theme's light ones
  (`DARK_REF_COLORS`), which upstream's WCAG contrast test asks for on a dark sheet.
- The `DARK_SHEET_*` constants beside them (macro overlays, trace arrows, PY tag), picked in
  `palette()` for `sheet_macro_*`, `sheet_trace_*`, `sheet_py_tag` and `on_sheet_py_tag`. Any new
  token upstream draws on the cells needs a dark value too: `token_pairs_meet_wcag_contrast_in_both_themes`
  fails when one doesn't have 3:1 on `0x1F1F1F`.
- `sheet_ink()` in `crates/ui-egui/src/grid/cell_paint.rs`, its uses in `paint_quadrant`
  (`grid/quadrant.rs`), and the in-cell editor's fill and `override_text_color` in
  `grid/editor.rs`.
- The `cell_text_color` line in `editor_widget` in `crates/ui-egui/src/formula_bar.rs`.

Tests: `grid::tests::dark_sheet_lightens_ink_that_would_vanish`, and upstream's
`sheet_tokens_follow_the_sheet_not_the_theme` (theme.rs), changed to the fork's dark sheet.
Upstream's `grid::show::trace_arrow_tests` name the light theme's arrow colours, so the fork's copy
of `lines_in` draws in a light context (`ctx.set_theme(egui::Theme::Light)`).

## 19. `+` and a selection of cells enters their sum

This deliberately differs from Excel, where `+A1:A5` is a formula that returns the range (and
`+A1,B1` is an error). Here, confirming `+` followed only by references enters `=SUM(…)` of them:

- **`+` then a dragged or Shift+arrow range:** `+A1:A5` becomes `=SUM(A1:A5)`.
- **Cmd-clicked areas:** `+A1:A3,C1:C3` becomes `=SUM(A1:A3,C1:C3)`, and `+A1,B1` becomes
  `=SUM(A1,B1)`.
- **Areas joined with `+`:** `+A1:A3+C1` becomes `=SUM(A1:A3,C1)`.
- **Left as typed:** a lone cell (`+A1`), cells joined only with `+` (`+A1+B1`, already a sum),
  and anything with other operators, numbers or functions (`+A1:A3*2`).
- Sheet-qualified and absolute references work (`+'Other Sheet'!A1:A2`, `+$B$1:$B$3`).
- In the English formula language only: other languages' list separators go through the UI's
  formula translation first, which refuses a top-level list.

Where it lived: `plus_selection_sum` in `crates/engine/src/cmd/edit/cell.rs`, called first in
`input_to_cell`. It parses `SUM(<rest>)`, so commas are arguments, and accepts only references
joined by `+`. It only runs when `is_formula_input` agrees, so a signed time (`+1:30`) stays text
rather than summing rows 1 to 30. `input_to_cell` builds the sum directly instead of retrying the
entry with `=` in front (which would lose the leading `+` the sum is detected by).

Tests: `plus_and_selected_cells_sum_them` (`crates/engine/src/cmd/edit/tests.rs`) and
`plus_then_selecting_cells_enters_their_sum` (`crates/ui-egui/tests/it/interaction.rs`).

## 20. Cmd+Right and Cmd+Down reach the sheet's last column and row (bug fix)

A bug fix, not a preference; upstream has no issue for it. Cmd+Right on an empty row selected
XFD1, but the view stopped about 80% of the way across (around column SJC), and each further move
scrolled only part of the way, so the cell bounced and was never shown. Three causes, all in
`crates/ui-egui/src/grid/show.rs`:

- **The scroll toward a cell on the right** (`ActiveCellVisibility::update`) was capped by the
  cell's distance in screen pixels rather than sheet units. At 100% the grid's scale is 0.8
  (`DISPLAY_SCALE`), so a far jump went 80% of the way.
- **The scroll limit** was "column XFD−20 (row 1,048,537) at the pane's start". Zoomed in, fewer
  lines fit, so the last ones couldn't come into view. The limit is now at least the scroll that
  shows the last column and row.
- **The row header widens** for 7-digit row numbers (Cmd+Down to row 1,048,576), pushing the cells
  right after the visibility check had placed XFD. The check runs a second pass when the cells
  moved.

Known limit: the scroll is an `f32`, which steps by 2 sheet units at the last row, so that row can
sit up to a few pixels past the bottom edge at high zoom.

Test: `cmd_right_and_down_reach_the_last_column_and_row_and_stay_there`
(`crates/ui-egui/tests/it/interaction.rs`, at 100%, 200% and 400%).

## 21. Inserting columns or rows past formatting-only cells (bug fix)

A bug fix, not a preference; upstream has no issue for it. Insert Columns (and Insert Rows)
refused with "cannot shift nonblank cells off of the worksheet" whenever the sheet's used range
reached the last column, even when the cells there held only formatting. A row once filled out to
XFD and then cleared at its end (a number format left on XDI:XFD) blocked every column insert. Now
only cells with content (a value, formula or Python code) in the lines that would be pushed off
block the insert, as Excel does and as Insert Cells already did; formatting there is dropped.
Moving columns by dragging (`sheet.moveColumns`) had the same check, and now uses the same one as
Insert Columns.

Where it lived: `check_push_off_sheet` in `crates/engine/src/cmd/sheet.rs`, called by
`insert_lines` and `move_columns`.

Tests: `inserting_lines_past_cells_that_only_have_formatting_is_allowed` and
`moving_columns_past_cells_that_only_have_formatting_is_allowed` (`crates/engine/src/tests.rs`).

## Merging upstream

Last merged: upstream main at `d9eafe11` on 2026-12-26. Before that, `894b418b` on 2026-12-20. Before that, `607466fa` on 2026-12-13 (one conflict: section 18's dark sheet
against upstream's new `page_break` token in `theme.rs`; the fork gives it a lighter grey on the
dark sheet). Before that, `9a1e05f4` (v0.20.0 plus nightlies, shapes, Quick Analysis, the
craft-libs xlsx/ods/mcp cutovers), on 2026-11-30. Before that, `00e8f4fa` on 2026-11-18, and
`37941f06` (v0.19.1 plus the craft-libs switch for XLS, CSV, OPC and encrypted workbooks) on
2026-11-12. Things to watch when merging:

- **Big files get split into folders.** Git shows each as one huge conflict. Take upstream's file
  and re-apply the fork's diff (`git diff <merge-base> HEAD -- <file>`) hunk by hunk where the code
  now lives. The "Where it lived" lines above give the homes as of this merge. 0.12 split
  `grid.rs`, `ribbon.rs`, `dialogs.rs`, the `theme.rs` tests, and the engine's `cmd/edit.rs` and
  `cmd/print.rs`. Up to 0.17 upstream also:
  - split `keymap.rs`'s `lookup` into a chain of `lookup_*` functions. The fork's arms are in
    `lookup_number_formats` (Control+Shift+C), `lookup_platform_letters` (Control+7, Control+D/R)
    and `lookup_alt_shortcuts` (Option+Left/Right, Cmd+2).
  - moved the editor's key handling in `formula_bar.rs` into `editor_shortcuts`,
    `editor_confirm_keys` and `editor_arrow_keys`.
  - split `paint_quadrant` in `grid/quadrant.rs` into `paint_gridlines`, `paint_backgrounds`,
    `paint_cells` and `paint_borders`.
  - moved `SheetApp` methods into `app/*.rs`.
  - dropped `use super::*` from the dialog files, so the fork's `format_cells.rs` and `zoom.rs`
    list the names they use (`Key`, `vec2`, `take_first_focus`, `ok_cancel_buttons`).
- **egui 0.37:** `Id::new` is deprecated (use `Id::unique`), and `Workbook::active_sheet` is a
  method now.
- **Upstream tests that assume Excel's behaviour** were changed to the fork's:
  - `sheet_tokens_follow_the_sheet_not_the_theme` (section 18) and `lines_in` in
    `grid::show::trace_arrow_tests` (section 18).
  - `in_cell_editor_keeps_the_cells_height` (upstream's `in_cell_editor_grows_with_every_line`,
    section 5). The editor-width helpers `editor_width` and `editor_slack`, and their tests, were
    dropped (section 5).
  - `unshifted_equals_inserts_whole_lines_but_nothing_else` (upstream's
    `unshifted_equals_inserts_nothing`, section 2).
  - `set_values_reports_the_strings_typed_input_read` sets `default_number_format = "General"`
    (section 6).
  - `tests/arabic_editing.rs` (0.19) widens column A in its `editing` helper (section 5: the
    fork's editor scrolls text that overflows the cell, so the click on the text's right edge
    missed). Its `caret_after_typing_arabic_is_drawn_at_its_left_end` also fails on pristine
    upstream on macOS (caret at x=10 of 0–26.9), so that one failure isn't the fork's.
- **Conflicts so far:** the keyboard shortcuts in `ribbon.rs`/`ribbon/shortcuts.rs` (section 2),
  tests appended to the end of `crates/ui-egui/tests/it/interaction.rs` (keep both sides; it was
  `tests/interaction.rs` before 0.11) and the module list in `tests/it/main.rs` (keep both),
  and the in-cell editor's size (section 5), `point_move` and `point_origin` (section 4), the
  Zoom dialog (section 8), the Format Painter on release (section 12) and its tooltip in
  `ribbon.rs`. Also `input_to_cell` (section 3), `new_workbook` (section 6), `EditState::is_formula`
  (section 3), the Delete key (section 11), `paint_quadrant` (section 18) and the Format Cells and
  Zoom imports. On 2026-11-18 upstream gave Cmd+Shift+; nothing to do on a Mac (`Key::Semicolon if
  !shift`) next to the fork's Cmd+= arm in `ribbon/shortcuts.rs`: keep both. In 0.19 upstream's right-to-left text work rewrote `paint_cell` in
  `grid/quadrant.rs`: keep `let color = sheet_ink(..)` and add upstream's `direction` line after it
  (its new `layout` closure reuses `color`, so #### and repeat fills keep the dark-sheet ink).
- **2026-11-30 (v0.20.0) conflicts:** `dialogs/show.rs` (upstream's `ok_cancel_enabled` and its
  Enter consumption, #2189, merged into the fork's `ok_cancel_buttons`, which still skips Enter on a
  focused Cancel or an open drop-down), `grid/keyboard.rs` (upstream moved arrow moves into
  `move_selection`; the fork's Format Painter apply on a non-Shift move went there, section 12),
  `ribbon/shortcuts.rs` (keep the fork's `insert_lines` and upstream's `quick_analysis`), import
  lists in `grid/editor.rs` and `grid/quadrant.rs` (keep `sheet_ink`), and two in-cell-editor tests
  (upstream's `the_editor_measures_the_text_at_the_fields_wrap_width` dropped, section 5;
  `arabic_editing.rs` keeps the fork's wider column and takes upstream's harness builder).
  Upstream test `increase_decimal_widens_a_column_nobody_sized` sets `General` (section 6).
- **2026-12-20 conflicts:** `Prefs` (upstream's `region` sits beside `default_number_format`;
  `new_workbook` sets the Normal style's format, then the region), `input_to_cell` keeps
  `unformatted()` for automatic formats (section 6), `edit.formatPainter` keeps its Ctrl+Shift+C
  shortcut with upstream's `exact` doc, `format_painter_apply` takes upstream's `exact` flag (an arrow
  move passes `false`, as a click does; section 12), `EditState::is_formula` keeps any leading sign
  (section 3; upstream's `lone_plus_or_minus_starts_point_mode` expects `-5` to edit as a formula
  here), upstream's `ok_cancel_with_button_priority` (Find and Replace) is the fork's row, which
  already gives a focused Cancel the Enter key, and the Format Cells Number tab keeps the quick
  formats and keyboard list (section 15) with upstream's preferred Accounting code and
  `number_format_edited` (the format changes only when the user edited it). In `grid/quadrant.rs`
  merged areas blank to `grid_bg` and borders use `sheet_ink` with upstream's
  `paint_worksheet_edge` (section 18).
- **2026-12-26 conflicts:** `Prefs` again: upstream renamed the saved `region` key to
  `numberRegion` with an `auto` default; the fork keeps `default_number_format` beside it. The
  new solver and Goal Seek "precision as displayed" tests round to the displayed format, so their
  `s()` helpers (`cmd/solver/tests.rs`, `cmd/whatif/tests.rs`) set General before `new_workbook`.
- **Tooltips:** since 0.11 ribbon tooltips get their shortcut from `TOOLTIP_SHORTCUTS` in
  `widgets.rs`, so "Save (⌘S)"-style keys are gone from the i18n catalogs. `ja.rs` counts
  `pt.rs`'s keys: a stray key there fails `covers_every_key_the_portuguese_catalog_translates`.
- **Clippy on macOS:** upstream's CI runs clippy on Linux. In 0.8.0 `desktop_theme.rs` bound a
  `()` value off Linux; the fork allows `clippy::let_unit_value` on that one line for non-Linux
  builds.
- **The wasm step** of `cargo xtask ci` needs `rustup target add wasm32-unknown-unknown`.
- **Test fonts.** Without `CRAFT_FONTS_DIR` the test harness installs only egui's bundled faces,
  and `column_autocomplete_folds_case_beyond_ascii` and
  `language_switch_renders_the_ribbon_and_persists` panic with "No glyph for …". That is the
  machine, not a merge problem. To run them, fetch the commit named in `craft-fonts-ref` in
  `.github/workflows/ci.yml` (`git fetch --depth 1 origin <sha>` into an empty folder outside the
  repo) and set `CRAFT_FONTS_DIR=<that folder>` for `cargo test`.

## Keeping this file current

When a new preference lands on this fork, add a section here in the same shape: the behaviour,
where it lived, its tests and its commit.
