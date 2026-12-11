# Full History

Read a long build log in its own window while the terminal stays where it is. Open at the latest output, search back through the retained lines and copy a selection without sending input to the running command.

![Full History](preview.png)

## What you see

A 980 × 680 window with rounded corners and a thin theme border. The top row has a 14 px semibold title, a muted terminal address, name, folder and line count, a 200 px Find field, reload and close buttons. A read-only editor with line numbers takes the remaining space above the footer. The footer shows megabytes kept per terminal, a Save button and a note about the current limit.

## How it behaves

Ctrl+Shift+Y takes a snapshot of the focused terminal. Working, blocked, done and idle terminals all use the same view. The cursor moves to the end after loading. Type a phrase and press Enter to find the next match, ignoring case and wrapping at the end. Unmatched text shows “no match”. Reload reads the terminal again. Hover over each icon for its action. Escape or the close icon dismisses the window.

If no terminal is focused, show instructions. If reading fails, show the first error line. Show a warning beside the count when the core reports incomplete output. Save or Enter in the size field accepts whole numbers from 1 to 500 and reports success or failure.

## Built from

Copy `mods/scrollback/` as a unit and merge the shortcut from [keys.json](keys.json). It runs `mod.open` with `name: scrollback`. No layout block is required.

The window overlay uses `props().terminal` when supplied and otherwise `focused().terminal`. Read metadata with `terminals()`, colors with `theme()` and the font with `settings()`. Load with `hc read --lines 1000000 <terminal>`. Use a read-only GPUI editor and two inputs. Load the refresh and close icons from this mod. Close with `closeOverlay`.

Read the local `~/.config/herdr-core/config.toml` or the home directory’s `AppData/Roaming/herdr-core/config.toml` on Windows. On explicit Save, update the top-level `history_mb` before the first table. Pass the previous text to `writeTextFile` so a concurrent edit can be detected. No direct network requests or provider login are needed.

## Watch out

The window shows a snapshot of what the core still has, up to a million lines. Output already discarded cannot be recovered. Raising the budget consumes memory for new terminals. Existing terminals keep their original budget and the pane has separate scrollback limits. The setting affects the local core configuration at the path above. The screenshot uses a generated log.

## Done when

- Open a terminal with a long log. Check the last line, find an earlier one, copy it and return to the terminal without changing its input.
- Append output and reload. Confirm that the new line appears.
- In a disposable config, reject 0 and 501. Save 20 and check that unrelated entries, inline comments and later tables survive.
