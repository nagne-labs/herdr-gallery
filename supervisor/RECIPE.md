# Supervisor

Keep a lead agent and its workers in view together. Pick a project on the left, work in the middle and follow a child terminal on the right. A status strip shows provider usage and agents that can resume after a restart.

![Supervisor](preview.png)

## What you see

A 268 px sidebar stacks the window controls, Spaces, Projects, Agents and a footer. Use the theme chrome color and divide the three lists in a 1 to 1.4 to 1 ratio with a 90 px minimum each. The top and bottom blocks are 46 and 69 px.

The work area starts with a 42 px tab bar. The active tab fills the middle with an 8 px gap, 10 px pane corners and a 30 px header. A 620 px worker column and a 368 px Files and Changes panel start hidden on the right. A 28 px bottom row shows usage bars, refresh, settings, and a 104 px worker toggle. Match the terminal font for quota digits. The preview uses demo projects.

## How it behaves

- Click a project to select a local space already working there or open a shell in a new space. List newest folders first. Hidden projects can be revealed again.
- Show agents needing input first with a blocked label, unseen completions as Done, active work as Working and idle rows dimmed. Count the first three in the heading. Show children below the agent. Click to focus, use the context menu for actions, and drag agents into colored folders.
- Optional shortcuts move down or up in the same pinned and grouped order. Skip only unavailable remote machines. Keep the current position when its machine goes offline and include it again on reconnection. With no eligible target, leave focus alone.
- When a child terminal starts in the active space, open the worker column. Select a chip to pin its terminal. The small terminal button peeks and × stops the worker. The column closes when the last worker exits. Restore a space’s previous selection if still live. Click Workers to toggle it manually.
- Show provider-colored usage bars, yellow at 80% and red at 90%. Hover for pace and reset details. Refresh reloads usage. The gear opens Providers. Resume offers sessions found by the optional session hook. Skills opens a pane that can send a skill to an idle agent. Full History is available from the agent context menu.

## Built from

Copy [layouts/supervisor.json](layouts/supervisor.json) and all eight folders in [mods](mods/). Switch with `herdr-app do layout.switch '{"name":"supervisor"}'` after checking each mod. The layout is a row containing `sidebar` and `work` columns.

- The shipped `workspace-chrome` draws the header and footer with `footer: true` on the latter. Use the shipped `spaces`, `tabs`, `pane`, `files` and `changes` mods. Keep the panels in a stack.
- `projects` uses `props.root`, initially `~/Projects`. List directories with PowerShell on Windows or `ls` elsewhere. Use spaces and pane working directories to match projects and shared state for hidden folders.
- `agent-folders` reads agents, terminals and optional local hook notes. It publishes navigation order with `setAgentOrder`, focuses panes, peeks at terminals and runs `hc label`. Keep its licenses and notices.
- Optionally merge the `layout:supervisor` entries from [keys.json](keys.json) into your own bindings. Alt+Down and Alt+Up invoke `agent-folders.next` and `agent-folders.prev`. On macOS you can name the keys `cmd-]` and `cmd-[`. While the list is visible it listens with `nextCommand()`, reads `machines()` and uses `agent.focus` to select a target. Walk the published order from the current row before skipping unavailable machines. This preserves the original numbering for explicit selection.
- Use [Worker Watch](../worker-watch/RECIPE.md) in the 36 px strip of `watch` and again with `toggle: true` in the status row. Its persistent instance maintains the terminal pin using `layout.set`.
- `status-plus` fills the remaining status width. `providers` handles local CLI sign-in and settings. `resume` reads local session records and uses `hc` to inspect and resume shells. `skills` lists local Claude skills via shell commands, Git and file reads and sends a selection with `hc send --if idle`. `scrollback` reads terminal history and can save the local core history budget as described in [Full History](../full-history/RECIPE.md). Icons are supplied by Herdr or bundled Lucide files.

## Watch out

With no local provider configuration, Claude and Codex usage are enabled by default. The status bar can read their CLI credentials or the macOS keychain and query Anthropic and ChatGPT usage endpoints. OpenRouter can query its key endpoint. Grok uses its local CLI. Review these settings before use. To start without usage queries on a fresh setup, put `{}` in a new `~/.config/herdr-nagne/providers.json`. Preserve any existing file.

The gallery contains the window and mods only. Session recovery and extra Claude subagent notes require the optional [kit hooks](https://github.com/nagne-labs/herdr-nagne-custom#install). Each external worker needs its own child terminal. In-process subagents have no separate screen. The optional past-session History browser is separate from Full History. No global key bindings are installed with this layout. The [kit shortcuts](https://github.com/nagne-labs/herdr-nagne-custom/blob/v0.8.0/keys.snippet.json) can be merged selectively. Skip Ctrl+Shift+H unless you also have the separate history browser.

## Done when

- Switch to Supervisor and back without replacing your original layout. Check that Projects selects a matching local space.
- Launch two disposable child terminals. Select the second, switch spaces and return. Check that the pin survives and the column closes when both exit.
- With the optional bindings, compare forward and backward movement with the list. Check that a disconnected machine is skipped and its reconnected agents can be selected again.
- Open Full History on a test terminal. Check search and copy. Open the provider gear and verify the local choices without signing in.
