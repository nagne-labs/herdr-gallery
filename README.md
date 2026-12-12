# Herdr gallery

Choose one window or add just the part you need. The previews show demo projects. Each folder has a recipe, a screenshot and the files for Herdr.

| Entry | What it does | Start here |
| --- | --- | --- |
| [Supervisor](supervisor/RECIPE.md) | Work beside the live output of a child terminal. See agents by project and spot blocked work. | Add the layout and its eight mods. Optionally bind keys to skip unavailable machines. |
| [Full History](full-history/RECIPE.md) | Search and copy earlier terminal output kept by Herdr Core. | Add one mod and merge the shortcut. |
| [Worker Watch](worker-watch/RECIPE.md) | Pin a worker next to your own panes and remember the choice in each space. | Add one mod and the two blocks in its recipe. |

[Supervisor](supervisor/) already includes both standalone mods. Use one copy of each. The files come from [herdr-nagne-custom](https://github.com/nagne-labs/herdr-nagne-custom/tree/v0.8.0). The optional worker launcher, provider templates, session hooks and installer live in that repository.

## Install alongside your own setup

Read the selected recipe and source before installing. Supervisor can read local CLI credentials and query the corresponding providers for usage. The two standalone mods make no direct network requests. Each recipe describes its commands and file access.

1. Open your Herdr app home, normally `~/.config/herdr-app`. Copy the chosen entry’s mod folders into `mods/` and any layout into `layouts/`. Keep your existing files. If a name is taken, check for a matching copy or rename the new references together.
2. Merge any keys you want from the snippet into your own `keys.json`. Keep your existing shortcuts. For Worker Watch, add the blocks to a personal layout before binding the key.
3. Run `herdr-app check` with the path to each newly installed mod. Switch layouts with Ctrl+Shift+L or Cmd+Shift+L on macOS.
4. To remove an entry, switch back, undo its bindings and added blocks, and remove only the files you copied.

Report issues and propose changes in the [kit tracker](https://github.com/nagne-labs/herdr-nagne-custom/issues). Please remove real account data, paths and terminal output from examples.

Apache-2.0. See [NOTICE](NOTICE), the [Lucide license](LICENSE-Lucide.txt) and the notices in [agent-folders](supervisor/mods/agent-folders/).
