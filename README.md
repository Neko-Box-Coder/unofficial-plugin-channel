# 📡 Unofficial Micro Plugin Channel

> [!NOTE]
> This channel is a fork of [the discontinued channel](https://github.com/taconi/plugin-channel) by [taconi](https://github.com/taconi). Credit goes to him

## ❓️ Why an unofficial channel?

~~See [this](https://github.com/zyedidia/micro/issues/2956) and [this](https://github.com/zyedidia/micro/discussions/3285)~~

~~Basically, we are having difficulty updating the micro plugin channel and also some of the plugins themselves as we don't have access to merge new changes.~~

[Edit]: The update to the official plugin channel is very slow, if not paused.

On top of that, I personally would like to do the plugin channel differently. The ability to have a stable and dev channel and easy to understand table for all the plugins.

## 🔰 Getting Started

Edit your `settings.json` located in `~/.config/micro` (Unix) or `C:\Users\<your user name>\.config\micro` (Windows)

> [!IMPORTANT]
> You are currently in **main** channel

There are 2 channels you can choose, [stable](https://github.com/Neko-Box-Coder/unofficial-plugin-channel/tree/stable) (recommended) or
[main](https://github.com/Neko-Box-Coder/unofficial-plugin-channel/tree/main).

- **Stable**
  - All the plugins in this channel are located in this repo and **checked** to not contain malicious code.
  - This channel is relatively slow to update, but very stable. If you prefer, [go to the stable channel](https://github.com/Neko-Box-Coder/unofficial-plugin-channel/tree/stable).
- **Main**
  - All the plugins are located externally with the latest update.
  - But it is possible to contain malicious code (i.e. supply chain attack). If you prefer, [go to the main channel](https://github.com/Neko-Box-Coder/unofficial-plugin-channel/tree/main).

To add the unofficial **main** channel, add it to the `pluginchannels` array in `settings.json`.

- `https://raw.githubusercontent.com/Neko-Box-Coder/unofficial-plugin-channel/main/channel.json`

> [!IMPORTANT]
> `pluginchannels` is evaluated in order, and by default it is pointed to the official plugin channel.
>
> By assigning it to something else, the official plugin channel will not be used anymore.
>
> If you still want to have access to the official one, simple append
>
> `https://raw.githubusercontent.com/micro-editor/plugin-channel/master/channel.json`

For example,

```json
"pluginchannels": [
    //Get plugins from main channel first
    "https://raw.githubusercontent.com/Neko-Box-Coder/unofficial-plugin-channel/main/channel.json",
    //The use the official channel last
    "https://raw.githubusercontent.com/micro-editor/plugin-channel/master/channel.json"
]
```

## 🔌 Plugins

\* A plugin is considered maintained if there's no outstanding issues or last update is within a year ago

| Name (Maintained?) | Description | &#10240;&#10240;&#10240;OS&#10240;&#10240;&#10240; | Requirements |
| -- | -- | -- | -- |
| [acme] (Yes) | An acme style editing plugin for the micro editor. | ![Linux] ![macOS] | |
| [ag] (Yes) | This plugin provides the ability to search with "ag" (aka the_silver_searcher). | ![Linux] ![Windows] ![macOS] | [ag_] |
| [align] (Yes) | Simple plugin to align multiple cursors in micro. | ![Linux] ![Windows] ![macOS] | |
| [aspell] (No, has issues and last updated 4 years ago) | Spellchecking with Aspell. | ![Linux] ![Windows] ![macOS] | [aspell_] |
| [autocd] (Yes) | Automatically `>cd` to project folders as you visit files. | ![Linux] ![Windows] ![macOS] | [xdg-user-dirs_] (optional) |
| [autocomplete_tooltip] (Yes) | Display Autocomplete suggestions in a Tooltip. | ![Linux] ![Windows] ![macOS] | |
| [battery] (Yes) | Shows battery percentage on infobar. | ![Linux] | |
| [calc] (Yes) | Add calc command for calculating math. | ![Linux] | [calc_] |
| [capitalizer] (No, upstream gone) | A simple micro-editor plugin that allows to capitalize selected text. | ![Linux] ![Windows] ![macOS] | |
| [cheat] (No, has issues and last updated 1 year ago) | F1 cheatsheet for the language you're editing: Python, Go, Lua... | ![Linux] ![Windows] ![macOS] | |
| [colorschemes] (No, upstream gone) | Colorschemes aggregator. | ![Linux] ![Windows] ![macOS] | |
| [ctags] (Yes) | provides "tags" lookup for any function, class or heading with jump functionality. | ![Linux] ![Windows] ![macOS] | [ctags_], [fzf] |
| [dedent] (Yes) | A sister plugin of [indent]. Dedents a new line if a current one is matched by a regex | ![Linux] | |
| [delve] (Yes) | Integrates golang delve debugger. | ![Linux] ![Windows] ![macOS] | [delve_], `HOME`environment variable |
| [diff_preview] (Yes) | Display a preview of Git diffs in a tooltip. | ![Linux] ![Windows] ![macOS] | [git] |
| [emacs_select] (Yes) | Emacs-style selection for Micro. | ![Linux] ![Windows] ![macOS] | |
| [ember] (Yes) | Four warm truecolor colorschemes: two transparent darks (warm and cool neutrals), one opaque dark, one light. | ![Linux] ![Windows] ![macOS] | Truecolor terminal |
| [filemanager2] (Yes) | Plugin that allows for easy navigation of a file tree. | ![Linux] ![Windows] ![macOS] | |
| [findinfolder] (No, upstream gone) | Folder search support. | ![Linux] ![macOS] | [ripgrep], [fzf], [bat] |
| [formatdocument] (Yes) | Formats ("pretty-prints") documents. | ![Linux] ![Windows] ![macOS] | [prettier_] and/or [clangformat_] |
| [fzfinder] (Yes) | Integrate fzf to select and search for your project files. | ![Linux] ![Windows] ![macOS] | [fzf], (Optional) [bat] |
| [gitStatus] (Yes) | Information about git in status bar. | ![Linux] ![Windows] ![macOS] | [git] |
| [grepsearch] (Yes) | Using grep to recursively search in files. | ![Linux] ![Windows] ![macOS] | [grep on windows] |
| [gutter_message] (Yes) | Display gutter messages in a tooltip. | ![Linux] ![Windows] ![macOS] | |
| [gzplugin] (Yes) | Read and write .gzip files. | ![Linux] ![Windows] ![macOS] | |
| [iconic_tabs] (Yes) | Replace the default tab bar with iconized tabs | ![Linux] ![Windows] ![macOS] | |
| [indent] (Yes) | Autoindent a new line if a current line matches a regexp | ![Linux] | |
| [language_env] (No, upstream gone) | Syntax highlighting for files with .env extension. | ![Linux] ![Windows] ![macOS] | |
| [language_ignore] (No, upstream gone) | Adds syntax highlighting to 'ignore' files. | ![Linux] ![Windows] ![macOS] | |
| [language_kv] (No, upstream gone) | Syntax highlighting for kvlang. | ![Linux] ![Windows] ![macOS] | |
| [language_log] (No, upstream gone) | Syntax highlighting for files with .log extension. | ![Linux] ![Windows] ![macOS] | |
| [latexplugin] (Yes) | Latex plugin for Micro editor. Main aim is to provide synctex support. | ![Linux] ![macOS] | [pdflatex], [python] |
| [lintertypescript] (Yes) | Ability to lint your Typescript (.ts & .tsx) files with tsc. | ![Linux] ![Windows] ![macOS] | [typescript] |
| [llm] (Yes) | Integrates Simon Willison's LLM CLI with the Micro editor. This plugin allows you to leverage Large Language Models directly within Micro for text generation, modification, and custom-defined tasks through templates. | ![Linux] ![Windows] ![macOS] | [llm_] |
| [markdown_autocomplete] (Yes) | Basic Autocomplete for Markdown files. | ![Linux] ![Windows] ![macOS] | |
| [manager] (No, upstream gone) | Provides a way to manage linters, formatters, commands, keybindings, settings, plugins. | ![Linux] ![macOS] | [fzf], unknown... |
| [md_tasks] (Yes) | GFM task list helpers: smart list continuation/indent/outdent/join, configurable task toggling, @done timestamps, grouped undo, wiki links. | ![Linux] ![Windows] ![macOS] | |
| [mdtree] (Yes) | A plugin for the micro text editor to add sidebar for jumpring and viewing TOC of markdown files. | ![Linux] ![Windows] ![macOS] | |
| [MicroOmni] (Yes) | A swiss army knife plugin that super charges ⚡️ your micro text editor with fuzzy search, diffs, etc. | ![Linux] ![Windows] ![macOS] | [fzf], [bat], [ripgrep], [diff on windows] |
| [microwiki] (Yes) | Like vimwiki but for micro. | ![Linux] ![Windows] ![macOS] | |
| [microzim] (Yes) | Basic manipulation of ZIM-Wiki files. | ![Linux] ![Windows] ![macOS] | |
| [mxc] (Yes) | The microExecuter. Hit F5 to execute any script from the Micro buffer! | ![Linux] ![macOS] | |
| [nelua] (No, has issues and last updated 4 years ago) | Nelua support for Micro text editor. | ![Linux] ![Windows] ![macOS] | [nelua_] |
| [nix] (Yes) | nix-linter plugin and syntax. | ![Linux] ![Windows] ![macOS] | [nix_] |
| [palette] (Yes) | Searchable palette for micro's help, its options, colorschemes with live preview, open buffers and files. The first character of the query picks which. | ![Linux] ![Windows] ![macOS] | |
| [palettero] (Yes, but missing version line) | Command palette - Ctrl-P to fuzzy search & run commands, textfilters and descriptions | ![Linux] ![macOS] | [fzf], (Optional) [pythonpy] |
| [prettier] (Yes) | This plugin provides the ability to format your code with Prettier. | ![Linux] ![Windows] ![macOS] | [prettier_] |
| [preview] (Yes) | A very simple plugin to preview markdown in a second editor pane using pandoc. | ![Linux] ![Windows] ![macOS] | [pandoc] |
| [repfiles] (Yes) | A filemanager for your git-repository. | ![Linux] ![macOS] | |
| [runit] (Yes) | F5 to save and run, F12 to 'make', F9 to 'make' in background. Go, Python, Lua and executable file (#!) supported. Can 'make' whole project even from subdir. | ![Linux] ![macOS] | Different tools depending on file type, but [firefox-esr] for html |
| [scrollz] (Yes) | Scroll the cursor's line to the top or bottom of the view, and half-page jumps that bring the cursor with you, centered. | ![Linux] ![Windows] ![macOS] | |
| [selto] (Yes) | Simple plugin allowing to quickly select lines. | ![Linux] ![Windows] ![macOS] | |
| [sortlines] (Yes) | Line sorting plugin. | ![Linux] ![Windows] ![macOS] | |
| [splitterm] (Yes) | Run a file or a selection of an inerpreted language within a new terminal window. | ![Linux] ![Windows] ![macOS] | |
| [sunny-day-theme] (No, repository was archived) | Port of the Emacs theme by Martin Haesler. | ![Linux] ![Windows] ![macOS] | |
| [testaustime] (Yes, but has minor issue) | Testaustime coding activity tracker for micro. | ![Linux] ![macOS] | |
| [tojour] (Yes) | Low-overhead daily journalling, todo and habit tracking IDE in micro. | ![Linux] | [fzf], [python], [ripgrep], [fd], xclip (optional), [imagemagick] (optional), [nnn] (optional) |
| [transform] (Yes) | Plugin to do various kind of text transformations in Micro. | ![Linux] ![Windows] ![macOS] | |
| [uchardet] (Yes) | Encoding detection. | ![Linux] ![Windows] ![macOS] | [uchardet_] |
| [urlopen] (Yes) | A plugin for the micro text editor to add support for opening URLs in text files. | ![macOS] | |
| [usr1_reload] (Yes) | Plugin to reload micro externally. | ![Linux] ![macOS] | |
| [vscode-default-dark-theme] (Yes) | Port of the vscode "Default Dark" theme. | ![Linux] ![Windows] ![macOS] | |
| [wakatime] (Yes, but minor performance issue) | Metrics, insights, and time tracking automatically generated from your programming activity. | ![Linux] ![Windows] ![macOS] | |
| [xonsh] (No, upstream gone) | Syntax highlighting for xonsh files. | ![Linux] ![Windows] ![macOS] | |
| [yazi_micro] (Yes) | Yazi file explorer integration for micro. | ![Linux] ![macOS] | [yazi] |

## ➕ Adding a plugin

1. Create a PR to `main`
2. Modify `README.md` and add an entry to the plugin (The name **MUST** match the `repo.json`). Remember it is in alphabatical order.
3. Modify `channel.json` to point to `repo.json` in the plugin repo. Remember it is in alphabatical order.
4. Modify `PLUGINS_TO_STABLE.md` and add the name of the plugin

## 🔼 Updating a plugin for both main and stable

1. Create a PR to `main`
2. Modify `README.md` for the plugin if needed
3. Modify `channel.json` if `repo.json` is in a different url
4. Modify `PLUGINS_TO_STABLE.md` and add the name of the plugin
5. If there's any change needed to be made to `stable`, specify in PR.

[acme]: https://github.com/xxuejie/micro-acme
[align]: https://github.com/mosskjohnson/align-plugin
[ag]: https://github.com/sebkolind/micro-ag
[aspell]: https://github.com/priner/micro-aspell-plugin
[autocd]: https://codeberg.org/achadwick/micro-autocd
[autocomplete_tooltip]: https://github.com/usfbih8u/micro-autocomplete-tooltip
[battery]: https://github.com/dubyte/micro-battery
[calc]: https://notabug.org/dustdfg/micro-calc
[capitalizer]: https://github.com/CodeGiorgino/capitalizer
[cheat]: https://github.com/terokarvinen/micro-cheat
[colorschemes]: https://codeberg.org/micro-plugins/colorschemes
[ctags]: https://github.com/milnak/micro-ctags
[dedent]: https://github.com/Jenny-hso/micro-dedent
[delve]: https://github.com/serge-v/micro-delve
[diff_preview]: https://github.com/usfbih8u/micro-diff-preview
[emacs_select]: https://github.com/kesslern/micro-emacs-select
[ember]: https://github.com/vish9812/micro-ember
[filemanager2]: https://github.com/Neko-Box-Coder/filemanager2
[findinfolder]: https://codeberg.org/micro-plugins/findinfolder
[fzfinder]: https://github.com/MuratovAS/micro-fzfinder
[gitStatus]: https://github.com/Neko-Box-Coder/git-status
[grepsearch]: https://github.com/gaenseklein/grepsearch
[gutter_message]: https://github.com/usfbih8u/micro-gutter-message
[gzplugin]: https://github.com/dzmanto/gzplugin4micro
[iconic_tabs]: https://github.com/dalekirkwood/Micro_Editor_Iconic_Tabs
[indent]: https://github.com/Jenny-hso/micro-indent
[language_env]: https://codeberg.org/micro-plugins/language-env
[language_ignore]: https://codeberg.org/micro-plugins/language-ignore
[language_kv]: https://codeberg.org/micro-plugins/language-kv
[language_log]: https://codeberg.org/micro-plugins/language-log
[latexplugin]: https://github.com/chykcha3/micro-plugin-latex
[lintertypescript]: https://github.com/sebkolind/micro-linter-typescript
[llm]: https://github.com/shamanicvocalarts/llm-micro
[markdown_autocomplete]: https://github.com/dalekirkwood/markdown-autocomplete
[manager]: https://codeberg.org/micro-plugins/manager
[md_tasks]: https://github.com/dmytrovoytko/md_tasks
[mdtree]: https://notabug.org/dustdfg/micro-mdtree
[MicroOmni]: https://github.com/Neko-Box-Coder/MicroOmni
[microwiki]: https://github.com/obedm503/microwiki
[microzim]: https://github.com/ihavenomouth/microzim
[mxc]: https://github.com/cadnza/mxc
[nelua]: https://github.com/leap0x7b/micro-nelua-plugin
[nix]: https://github.com/vandervoortj/nix-micro-plugin
[palette]: https://github.com/vish9812/micro-palette
[palettero]: https://github.com/terokarvinen/palettero
[prettier]: https://github.com/sebkolind/micro-prettier
[preview]: https://github.com/weebi/micro-preview
[repfiles]: https://github.com/gaenseklein/repfiles
[runit]: https://github.com/terokarvinen/micro-run
[scrollz]: https://github.com/vish9812/micro-scrollz
[selto]: https://github.com/PawelMTRK/micro-selto-plugin
[sortlines]: https://github.com/milnak/micro-sortlines
[splitterm]: https://github.com/lukhof/splitterm
[sunny-day-theme]: https://github.com/dwwmmn/micro-sunny-day
[testaustime]: https://github.com/testaustime/testaustime-micro
[tojour]: https://github.com/protostork/micro-tojour
[transform]: https://github.com/SuSonicTH/micro-transform
[uchardet]: https://github.com/niten94/micro-uchardet
[urlopen]: https://github.com/pjg11/micro-urlopen
[usr1_reload]: https://github.com/usfbih8u/micro-usr1-reload
[vscode-default-dark-theme]: https://github.com/milnak/micro-vscode-default-dark-theme
[wakatime]: https://github.com/wakatime/micro-wakatime
[xonsh]: https://codeberg.org/micro-plugins/xonsh
[yazi_micro]: https://github.com/kanvolu/yazi.micro

<!-- Resources/Links -->

<!--
[Linux]: https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black
[macOS]: https://img.shields.io/badge/mac%20os-000000?style=for-the-badge&logo=macos&logoColor=F0F0F0
[Windows]: https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white
-->

[Linux]: https://img.shields.io/badge/--FCC624?logo=linux&logoColor=000000
[Windows]: https://img.shields.io/badge/--0078D4?logo=data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0idXRmLTgiPz48c3ZnIHJvbGU9ImltZyIgdmlld0JveD0iMCAwIDI0IDI0IiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPgogIDx0aXRsZT5NaWNyb3NvZnQ8L3RpdGxlPgogIDxwYXRoIGQ9Ik0wIDB2MTEuNDA4aDExLjQwOFYwem0xMi41OTQgMHYxMS40MDhIMjRWMHpNMCAxMi41OTRWMjRoMTEuNDA4VjEyLjU5NHptMTIuNTk0IDBWMjRIMjRWMTIuNTk0eiIgZmlsbD0id2hpdGUiIC8+Cjwvc3ZnPg==
[macOS]: https://img.shields.io/badge/--181717?logo=apple

[ag_]: https://github.com/ggreer/the_silver_searcher
[aspell_]: http://aspell.net/
[bat]: https://github.com/sharkdp/bat
[calc_]: https://github.com/lcn2/calc
[clangformat_]: https://clang.llvm.org/docs/ClangFormat.html
[ctags_]: https://github.com/universal-ctags/ctags
[delve_]: https://github.com/go-delve/delve/tree/master
[diff on windows]: https://gnuwin32.sourceforge.net/packages/diffutils.htm
[fd]: https://github.com/sharkdp/fd
[firefox-esr]: https://www.mozilla.org/en-US/firefox/
[fzf]: https://github.com/junegunn/fzf
[git]: https://git-scm.com/
[grep on windows]: https://github.com/mbuilov/grep-windows
[imagemagick]: https://github.com/ImageMagick/ImageMagick
[llm_]: https://github.com/simonw/llm
[nelua_]: https://nelua.io/
[nix_]: https://nixos.org/
[nnn]: https://github.com/jarun/nnn
[pandoc]: https://github.com/jgm/pandoc
[pdflatex]: https://pypi.org/project/pdflatex/
[prettier_]: https://github.com/prettier/prettier
[python]: https://www.python.org/
[pythonpy]: https://pypi.org/project/pythonpy/
[ripgrep]: https://github.com/BurntSushi/ripgrep
[typescript]: https://www.typescriptlang.org/download/
[uchardet_]: https://www.freedesktop.org/wiki/Software/uchardet/
[xdg-user-dirs_]: https://www.freedesktop.org/wiki/Software/xdg-user-dirs
[yazi]: https://yazi-rs.github.io/
