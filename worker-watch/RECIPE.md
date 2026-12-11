# Worker Watch

Watch a child terminal beside your own work. Click a worker to pin its live output, move between spaces and come back to the same worker. The right column folds away when the last worker exits.

![Worker Watch](preview.png)

## What you see

The right column starts at 620 px and resizes between 320 and 1200 px. A 36 px strip at the top holds a count and a horizontally scrolling row of worker chips. Each chip has a 7 px status dot, a name or terminal address, a dim program name and two small icons. Use 12 px text, a theme chrome background, a thin accent outline on the selected chip and the theme hover fill on pointer entry. The live terminal fills the rest. A second 104 px block at the right of the status bar shows the count even with the column closed.

## How it behaves

Show blocked and error workers first using the blocked color, then done, working and idle using their respective theme colors. Clicking a chip switches the pin. Its terminal icon opens a peek and its × stops the worker immediately. Neither icon changes the selection first.

A click on Workers or Ctrl+Shift+A toggles the column. The status chip offers a show or hide hint on hover. Open when the first worker arrives and close when the last one exits. Respect a manual hide during the same group of workers. Remember one selection per space while the layout is open. When the selected worker disappears, use the first remaining one. A space without workers clears the old pin.

## Built from

Copy the entire `mods/workers/` folder. Add this child beside the main terminal in a horizontal row of your own layout.

```json
{
  "id": "watch", "type": "column", "hidden": true,
  "size": { "px": 620 }, "min": 320, "max": 1200,
  "background": "background", "radius": 10,
  "border": { "width": 1, "color": "border" },
  "divider": { "width": 1, "color": "border" },
  "children": [
    { "id": "watch-bar", "type": "block", "size": { "px": 36 }, "content": { "mod": "workers" } }
  ]
}
```

Add this second child to an always-visible status row. Merge [keys.json](keys.json) into your keys, preferably under the section for this layout.

```json
{
  "id": "workers-toggle", "type": "block", "size": { "px": 104 },
  "content": { "mod": "workers", "props": { "toggle": true } }
}
```

The toggle instance polls every 500 ms. Join `spaces()`, `terminals()` and `panes()` using each live child’s nearest parent with a pane. Include all tabs in the current space. Use `layout()` and `layout.set` to create, replace or remove a terminal block called `watch-agent` and update visibility in the same edit. Use `layout.toggle`, `terminal.peek` and `terminal.kill` for explicit actions. Use the two included Lucide SVGs. The mod runs no external programs, reads no user files and makes no network requests.

## Watch out

Keep the identifiers `watch` and `watch-agent` free in the rest of the layout. A hidden block may never initialize, so the second instance must stay visible. Workers with no traceable parent pane remain accessible in all spaces. In-process subagents have no separate terminal to display. Killing a terminal ends the process.

## Done when

- In a disposable space, run `hc run --bg --name watch-demo -- sleep 60` from a Herdr shell on Linux or macOS. Check that the column opens and pins its terminal.
- Start a second worker, select it, switch to an empty space and switch back. Check the same selection and test a manual hide and reopen.
- End both disposable workers. Check that the column closes and reopening it shows no stale terminal.
