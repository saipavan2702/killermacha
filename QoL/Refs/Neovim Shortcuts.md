Tags: #neovim #shortcuts #qol

Your current Neovim shortcuts. **Leader is Space.** Press keys in sequence: `Space pf` means Space, then p, then f. Uppercase letters require Shift. Unless marked otherwise, use Normal mode (`Esc`). Press Space and pause to see the available groups; `Space pk` searches all mappings.

## Start here

| Shortcut | Action |
| --- | --- |
| `Space pf` | Find a file in the current working directory |
| `Space ps` | Search project text |
| `Space pb` | Switch open buffers |
| `Space cf` | Format the file or selected range |
| `Space pi` | Paste an image |
| `Space pk` | Find a shortcut |
| `-` | Browse the current file's parent directory in Oil |
| `Ctrl-h/j/k/l` | Move between Neovim splits |

## Inside a picker

Type to filter. Wide windows show a side preview; narrow windows stack the preview below the results. Hidden files are included, Git-ignored files are excluded by default.

| Shortcut | Action |
| --- | --- |
| `Enter` | Open the selected result |
| `Esc` | Close the picker immediately |
| `Ctrl-n/p` or arrows | Move through results |
| `Tab` / `Shift-Tab` | Select an item and move next / previous |
| `Ctrl-v` / `Ctrl-s` | Open in a vertical / horizontal split |
| `Ctrl-t` | Open in a new tab |
| `Alt-p` | Toggle preview |
| `Alt-h` / `Alt-i` | Toggle hidden / ignored files |
| `Ctrl-b/f` | Scroll preview up / down |

## Shortcut groups

In the tables below, “Visual too” means the same shortcut works on a selected range. Language-server actions require an attached server; Git hunk actions require a tracked file with Gitsigns attached.

### Pickers and search

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space pC` | Commands | Normal |
| `Space pF` | Find files beside current file | Normal |
| `Space pR` | Resume picker | Normal |
| `Space pT` | Find main todo comments | Normal |
| `Space pU` | View plugin URLs from lazy.nvim | Normal |
| `Space pW` | Search WORD | Normal |
| `Space pb` | Open buffers | Normal |
| `Space pc` | Find config files | Normal |
| `Space pd` | Workspace diagnostics | Normal |
| `Space pf` | Find files | Normal |
| `Space pg` | Git files | Normal |
| `Space ph` | Help pages | Normal |
| `Space pi` | Paste image from system clipboard | Normal |
| `Space pk` | Search shortcuts | Normal |
| `Space pl` | Search current buffer | Normal |
| `Space pr` | Recent files | Normal |
| `Space ps` | Search text | Normal |
| `Space pt` | Find todo comments | Normal |
| `Space pu` | View URLs in current buffer | Normal |
| `Space pw` | Search word or selection | Visual too |

### Code and competitive programming

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space cE` | Wrap with Emmet abbreviation | Visual too |
| `Space cR` | Replace word cursor is on globally | Normal |
| `Space cd` | Delete without replacing yank | Visual too |
| `Space ce` | Enter Codeforces contest | Normal |
| `Space cf` | Format whole file or range | Visual too |
| `Space ci` | Create Codeforces test | Normal |
| `Space cl` | Run last Codeforces test | Normal |
| `Space cn` | Next Codeforces problem | Normal |
| `Space cp` | Copy file path to clipboard | Normal |
| `Space cr` | Run Codeforces problem | Normal |
| `Space ct` | Test Codeforces problem | Normal |
| `Space cw` | Trim trailing whitespace | Normal |
| `Space cx` | Make current file executable | Normal |

### Language tools

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space lD` | Show buffer diagnostics | Normal |
| `Space la` | Code actions | Visual too |
| `Space lc` | Search classes | Normal |
| `Space ld` | Show line diagnostics | Normal |
| `Space lf` | Search functions | Normal |
| `Space lh` | Toggle inlay hints | Normal |
| `Space ll` | Trigger linting for current file | Normal |
| `Space ln` | Smart rename | Normal |
| `Space lr` | Restart LSP | Normal |
| `Space ls` | Search workspace symbols | Normal |
| `Space lv` | Search variables | Normal |
| `Space lx` | Toggle diagnostics | Normal |

### Git

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space gB` | Toggle line blame | Normal |
| `Space gD` | Diff against the previous revision | Normal |
| `Space gH` | Current File History | Normal |
| `Space gL` | Lazygit | Normal |
| `Space gR` | Reset all working-tree changes in the current buffer | Normal |
| `Space gS` | Stage buffer | Normal |
| `Space gbl` | Blame line | Normal |
| `Space gbr` | Switch Git branch | Normal |
| `Space gd` | Diff this | Normal |
| `Space gg` | Fugitive fullscreen tab | Normal |
| `Space gh` | Git History | Normal |
| `Space gl` | Lazygit log | Normal |
| `Space gp` | Preview hunk | Normal |
| `Space gq` | Close Diffview | Normal |
| `Space gr` | Reset hunk | Visual too |
| `Space gs` | Stage/unstage hunk | Visual too |
| `Space gv` | Open Diffview | Normal |

### Bookmarks

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space ha` | Bookmark file | Normal |
| `Space hh` | Bookmark menu | Normal |
| `Space hn` | Next bookmark | Normal |
| `Space hp` | Previous bookmark | Normal |

### Splits

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space se` | Equal split sizes | Normal |
| `Space sh` | Horizontal split | Normal |
| `Space sv` | Vertical split | Normal |
| `Space sx` | Close split | Normal |

### Tabs and toggles

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space tf` | Current buffer in new tab | Normal |
| `Space th` | Choose theme | Normal |
| `Space tn` | Next tab | Normal |
| `Space to` | New tab | Normal |
| `Space tp` | Previous tab | Normal |
| `Space ts` | Toggle spelling | Normal |
| `Space tw` | Toggle word wrap | Normal |
| `Space tx` | Close tab | Normal |

### Saved sessions

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space wl` | Find saved sessions | Normal |
| `Space wr` | Restore session for cwd | Normal |
| `Space ws` | Save session for cwd | Normal |

### Files and buffers

| Shortcut | Action | Mode |
| --- | --- | --- |
| `Space bd` | Close buffer | Normal |
| `Space fr` | Rename file | Normal |

### Other leader shortcuts

| Shortcut | Action |
| --- | --- |
| `Space -` | Open parent directory in float |
| `Space 1` | Bookmark 1 |
| `Space 2` | Bookmark 2 |
| `Space 3` | Bookmark 3 |
| `Space 4` | Bookmark 4 |
| `Space ;` | Pick breadcrumb |
| `Space Y` | Copy line to system clipboard |
| `Space u` | Toggle undo tree |

## Navigation and editing

| Shortcut | Action |
| --- | --- |
| `Ctrl-d/u` | Scroll half a page and center the cursor |
| `Ctrl-f/b` | Native page down / up |
| `Ctrl-o/i` | Native jump-history backward / forward |
| `j/k` | Move by displayed lines; a count uses actual lines |
| `n/N` | Next / previous search match, centered |
| `Ctrl-c` | Clear search highlighting in Normal mode; Escape in Insert mode |
| `J/K` in Visual mode | Move selected lines down / up |
| `</>` in Visual mode | Indent while keeping the selection |
| `p` in Visual mode | Replace selection without overwriting the yank register |
| `x` | Delete a character without overwriting the yank register |
| `sa`, `ds`, `sr` | Add, delete, replace a surrounding pair through mini.surround |
| `sf/sF`, `sh`, `sn` | Find right/left, highlight, or change surround search distance |
| `sj/sk` | Join / split arguments |
| `af/if`, `ac/ic`, `aa/ia` | Outer/inner function, class, argument text objects in Visual/operator mode |
| `]f/[f`, `]F/[F` | Next/previous function start or end |
| `]h/[h` | Next / previous Git change |
| `ih` | Select a Git hunk in Visual/operator mode |
| `]t/[t` | Next / previous TODO comment |
| `]d/[d` | Next / previous diagnostic |
| `gd`, `gD` | Definition picker, declaration |
| `grr`, `gri`, `grt` | References, implementations, type definitions |
| `K` | Language-server documentation |
| `Ctrl-s` in Insert mode | Language-server signature help |

## Completion in Insert mode

| Shortcut | Action |
| --- | --- |
| `Ctrl-Space` | Show completions |
| `Ctrl-n/p` or `Ctrl-j/k` | Next / previous suggestion |
| `Enter` | Accept the selected suggestion |
| `Ctrl-y` | Select and accept a suggestion |
| `Ctrl-e` | Cancel completion |
| `Ctrl-b/f` | Scroll completion documentation |
| `Tab` / `Shift-Tab` | Navigate suggestions or expand/jump through snippets, depending on context |

## Oil file browser

`-` opens Oil; `Space -` opens it in a floating window. `Enter` opens an item, `Ctrl-s/v/t` opens a horizontal split / vertical split / tab, `q` closes, `gR` refreshes, and `?` shows Oil's shortcuts. `Ctrl-h/j/k/l` keeps moving between Neovim splits. Edit file names in the listing and save to apply file operations.

## Git status buffer

Inside Fugitive (`Space gg`), `Space gP` pushes, `Space gU` pulls with rebase, and `Space gT` prepares an upstream push command. These affect the remote repository when executed. `Space gr` and `Space gR` discard working-tree changes; they do not merely unstage them. `Space gs` stages a change, or unstages it when the cursor is on an already-staged change with no overlapping unstaged change.

## Obsidian notes

Open a note under `~/killermacha` to load the integration. Use `:Obsidian quick_switch`, `:Obsidian search`, `:Obsidian backlinks`, `:Obsidian follow_link`, and `:Obsidian template`. Completion uses the existing LSP completion source.

`Space pi` saves pasted images in `~/killermacha/attachments/` and inserts a relative Markdown link. Outside the vault, the image-paste plugin still uses an `assets/` folder beside the edited file. Existing images are not moved. Templates use the vault's `Templates/` directory; Obsidian Templater scripts require Obsidian itself.

## C++ and cpos

The cpos terminal app and its VS Code/Cursor extensions inherit the shared command in `~/Library/Application Support/cpos/config.toml`: `cp-g++` with GNU C++20. Use cpos's Run controls to execute samples; no compiler change is needed. Neovim's `Space ce/ct/cr` belong to the separate Codeforces plugin, not the cpos interface. On the startup dashboard, `f/F` finds files in the working/current-file directory, `g` searches text, `r` opens recent files, `c` finds config files, `n` creates a buffer, `L` opens Lazy, and `q` quits.

## Changed shortcuts

| Previous shortcut | Current shortcut |
| --- | --- |
| `Space ff`, `Space of`, `Space oo` | `Space pf` |
| `Space fF`, `Space oF` | `Space pF` |
| `Space oc` | `Space pc` |
| `Space fg`, `Space fr` for recent files | `Space ps`, `Space pr` respectively |
| `Space mp` | `Space cf` |
| `Space l` | `Space ll` |
| `Space s` for replace | `Space cR` |
| `Space x`, `Space xe` | `Space cx`, `Space cE` |
| `Space fp`, `Space rN`, `Space dB` | `Space cp`, `Space fr`, `Space bd` |
| `Space a`, `Ctrl-e` in Normal mode | `Space ha`, `Space hh` |
| `Ctrl-y/i/n` bookmarks | `Space 1/2/3` |
| `Ctrl-Shift-p/n` bookmarks | `Space hp/hn` |
| `Space gu` | `Space gs` (stage/unstage at cursor) |
| `Space lg` | `Space gL` |
| `Space rn`, `Space rs`, `Space vca`, `Space D` | `Space ln`, `Space lr`, `Space la`, `Space lD` |
| `gR`, `gi`, `gt` for LSP | `grr`, `gri`, `grt` |
| `Space pws`, `Space pWs`, `Space vh` | `Space pw`, `Space pW`, `Space ph` |
| `Space d` | `Space cd` |

`Space Space` no longer sources the current file. Plain Visual `p` replaces the old `Space p` paste mapping. Native `gi` (return to last insertion) and `gt` (next tab) are available again.
