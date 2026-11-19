# TODO

- Default key mappings for `:TwintreeToggleTree` and `:TwintreeResetLayout`.
  Keys bound only while a diff tab is current exist now (`keys` option,
  `lua/twintree/keys.lua`); new keys can be added as further actions
  there.
- Scroll both panes together when the mouse wheel is used over the pane that
  is not the current window. Neovim scrolls the window under the mouse but
  applies `'scrollbind'` only from the current window, so today the other
  pane stays where it is; plain `nvim -d` behaves the same. A possible way,
  not yet tried: on `WinScrolled` for a pane that is not current, bring the
  other pane to the matching position, by the alignment of the diff and not
  by line number, without one pane moving the other back.
- Colour the two panes by side, and draw the filler lines of a diff quietly.
  Neovim gives both panes the same groups: `DiffChange` and `DiffText` for a
  changed line on either side, and `DiffAdd` for a line that only this side
  has, so a removed line in the before pane looks added. Set `winhighlight`
  in each pane to map `DiffAdd`, `DiffChange` and `DiffText` to groups of
  the plugin, red for the before pane and green for the after pane, each a
  background only so that the syntax colours stay. Checked on Neovim 0.11
  and nightly: `winhighlight` replaces the three groups for one window. With
  the same mechanism, map `DiffDelete`, which only filler lines have, to a
  dim group (a link to `Comment` by default), and set a window-local
  `fillchars` with `diff:╱` in place of the default `-`; whether the
  diagonals join depends on the font. Decide whether this is the default or
  an option, and how the groups get their default colours in any theme.

## Won't fix until a real use case appears

- Make the slow git calls async and show their progress, so that Neovim
  stays usable on a big repository. What an investigation found:
  - Measured on a repository of 120,000 files: the first open of a commit
    takes 14 s, of which `git worktree add` takes 13.3 s; `:TwintreeClean`
    takes 6.4 s, all of it `git worktree remove`. An open with a cached
    worktree takes 0.5 s and `R` 0.4 s, spent in two `git diff` calls and
    `git ls-files`. The Lua code of the plugin takes 30 ms or less in every
    action. So only the checkout and the removal need to run in the
    background; the three list calls could run in parallel, and one
    `git diff` could give both the names and the line counts.
  - Every git call blocks Neovim (`vim.system():wait()`), so nothing can be
    drawn while one runs. A progress indicator is worth something only once
    the call runs in the background.
  - Neovim 0.12 has a standard progress message: `nvim_echo()` with
    `kind = "progress"`, a title, a status and a percent, updated by its id.
    It reaches the message area, the `Progress` event (which UI plugins
    draw), `vim.ui.progress_status()` for a status line, and the progress
    bar of the terminal. Neovim draws no spinner of its own. Neovim 0.11
    has nothing but `vim.notify`.
  - A real percent is available with a checkout in two steps:
    `git worktree add --no-checkout --detach`, which returns at once, then
    `git checkout --progress -f HEAD` in the new worktree, which reports
    "Updating files: 47% (56400/120000)" on stderr. The result is the same
    worktree, detached and clean.
  - The hard part is the moment the checkout ends while the user is doing
    something else. Opening the diff tab and taking the focus can put typed
    text into the real file of the after pane. Four ways were considered:
    1. Take the focus only when the user did not move since the command
       (same tab, window and buffer, normal mode, cursor not moved);
       otherwise report that the diff is ready, and a second `:Twintree`
       opens it from the cached worktree. Smallest change that keeps Neovim
       usable; the recommended one.
    2. Open the tab in the background and never take the focus. Needs the
       open code to work in a tab that is not current.
    3. Open the tab at once with the tree and the after pane, since the
       list of changed files needs no worktree, and fill the before pane
       when the checkout ends. Best to use, largest to build: everything
       that uses the before side must handle a side that is not ready.
    4. Wait as today, with a live percent and `CTRL-C` to stop. Smallest of
       all, but Neovim is not usable during the wait.
  - Still to decide: a second `:Twintree` during a checkout (join the same
    commit, run or refuse another), whether a checkout can be cancelled
    (Neovim 0.12 has a "cancel" status), and quitting Neovim during one (the
    plugin already replaces a worktree that is not usable).

## Research, not planned

- Syntax colours that depend on the diff: inside the changed part of a line
  (`DiffText`), give each kind of syntax (`@variable`, `@function`, ...) a
  colour of its own. Highlight groups cannot do it: a group is a fixed style
  and cannot depend on another group, and `winhighlight` and highlight
  namespaces work for a whole window, not for a part of a line. A plugin
  could: a decoration provider that, for each line it draws, finds the
  columns with `DiffText` (`diff_hlID()`) and puts marks with groups of its
  own (`@variable.changed`, ...) over the tree-sitter marks there, with a
  priority above tree-sitter (100) and the language server (125). Costs: it
  runs on every redraw of a diff window, it needs one more group per syntax
  group, and `DiffText` must set no text colour, since diff mode is applied
  above all marks. A good background for `DiffText` reaches most of the
  goal without code.
