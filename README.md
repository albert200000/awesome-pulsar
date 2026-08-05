<div align=center><a href="https://github.com/pulsar-edit/pulsar"><img alt="Pulsar Logo" width="128" height="128" src="https://dl.flathub.org/media/dev/pulsar_edit/Pulsar/f3d3dc0a85cff26c6560433b85265308/icons/128x128/dev.pulsar_edit.Pulsar.png"></a>

# Awesome Pulsar

[![](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![](https://upload.wikimedia.org/wikipedia/commons/e/ee/Unlicense_Blue_Badge.svg)](https://unlicense.org)

</div>

A curated list of delightful Pulsar editor packages and resources. For more awesomeness, check out [awesome](https://github.com/sindresorhus/awesome).

## Table of Content

  - [Interface Enhancement](#interface-enhancement)
    - [Navigation](#navigation)
    - [Key-bindings](#key-bindings)
  - [Editing Enhancement](#editing-enhancement)
    - [Indentation/Formatting](#indentationformatting)
    - [Quotes & Parenthesis & Delimiters Handling](#quotes--parenthesis--delimiters-handling)
  - [Programming](#programming)
    - [Completion](#completion)
  - [Programming Language](#programming-language)
    - [Assembly](#assembly)
    - [C/C++](#cc)
    - [C#](#c)
    - [Clojure](#clojure)
    - [CoffeeScript](#coffeescript)
    - [Common Lisp](#common-lisp)
    - [D](#d)
    - [Elixir](#elixir)
    - [Erlang](#erlang)
    - [Go](#go)
    - [Groovy](#groovy)
    - [Haskell](#haskell)
    - [Java](#java)
    - [JavaScript/TypeScript](#javascripttypescript)
    - [Julia](#julia)
    - [Kotlin](#kotlin)
    - [Lua](#lua)
    - [Nim](#nim)
    - [Nix](#nix)
    - [Objective-C](#objective-c)
    - [OCaml](#ocaml)
    - [Perl](#perl)
    - [PHP](#php)
    - [Python](#python)
    - [R](#r)
    - [Ruby](#ruby)
    - [Rust](#rust)
    - [Scala](#scala)
    - [Shell](#shell)
    - [SQL](#sql)
    - [Zig](#zig)
  - [Web Development](#web-development)
    - [HTML](#html)
    - [CSS/SCSS/LESS](#cssscssless)
    - [Template languages](#template-languages)
  - [Config languages](#config-languages)
    - [Ansible](#ansible)
    - [CMake](#cmake)
    - [Docker](#docker)
    - [Dotenv](#dotenv)
    - [Git config](#git-config)
    - [Gitignore](#gitignore)
    - [Ini](#ini)
    - [Make](#make)
    - [Nginx](#nginx)
    - [SSH config](#ssh-config)
    - [TOML](#toml)
    - [YAML](#yaml)
  - [Markup languages](#markup-languages)
    - [Markdown](#markdown)
    - [LaTeX](#latex)
  - [Data Languages](#data-languages)
    - [CSV](#csv)
    - [JSON](#json)
    - [XML](#xml)
  - [Other languages](#other-languages)
  - [AI](#ai)
  - [Version control](#version-control)
  - [Console](#console)
  - [Search](#search)
  - [PDF](#pdf)
  - [FTP](#ftp)
  - [Spell check](#spell-check)
  - [Miscellaneous](#miscellaneous)
  - [Library](#library)
  - [Theme](#theme)
    - [UI](#ui)
      - [Dark](#dark)
      - [Light](#light)
    - [Syntax](#syntax)
      - [Dark](#dark-1)
      - [Light](#light-1)
  - [Fun](#fun)
  - [Links and resources](#links-and-resources)
- [Contributing](#contributing)
- [Other Awesome Lists](#other-awesome-lists)
- [License](#license)

## Interface Enhancement

- [file-icons](https://packages.pulsar-edit.dev/packages/file-icons) - Assign file extension icons and colours for improved visual grepping.
- [minimap](https://packages.pulsar-edit.dev/packages/minimap) - A preview of the full source code.
  - [minimap-cursorline](https://packages.pulsar-edit.dev/packages/minimap-cursorline) - Displays cursorline in the minimap.
  - [minimap-find-and-replace](https://packages.pulsar-edit.dev/packages/minimap-find-and-replace) - Minimap bindings for the find and replace package.
- [svg-preview](https://packages.pulsar-edit.dev/packages/svg-preview) - `[archived]` Live SVG preview.

### Navigation

- [bookmarks](https://packages.pulsar-edit.dev/packages/bookmarks) - `[built-in]` Can mark lines, then jump back to them.
- [symbols-view](https://packages.pulsar-edit.dev/packages/symbols-view) - `[built-in]` Jump to a function/method in the current editor or in the project.
- [advanced-open-file](https://packages.pulsar-edit.dev/packages/advanced-open-file) - Open and create files and directories easily. Type in a path (with autocomplete) and view directory contents.
- [center-line](https://packages.pulsar-edit.dev/packages/center-line) - Cycles cursor between center, top, and bottom of screen.
- [cursor-history](https://packages.pulsar-edit.dev/packages/cursor-history) - Navigate cursor position history.
- [jumpy](https://packages.pulsar-edit.dev/packages/jumpy) - Package that creates dynamic hotkeys to jump around text across visible panes.
- [recent-files-fuzzy-finder](https://packages.pulsar-edit.dev/packages/recent-files-fuzzy-finder) - `[archived]` Find recently opened files easier.

### Key-bindings

- [keybinding-resolver](https://packages.pulsar-edit.dev/packages/keybinding-resolver) - `[built-in]` Show what commands a keybinding resolves to.
- [vim-mode-plus](https://packages.pulsar-edit.dev/packages/vim-mode-plus) - vim-mode improved.
- [atomic-emacs](https://packages.pulsar-edit.dev/packages/atomic-emacs) - An atomic implementation of emacs keybindings.

## Editing Enhancement

- [snippets](https://packages.pulsar-edit.dev/packages/snippets) - `[built-in]` Expand snippets matching the current prefix with `tab`.
- [whitespace](https://packages.pulsar-edit.dev/packages/whitespace) - `[built-in]` Strips trailing whitespace and adds a trailing newline when an editor is saved.
- [sort-lines](https://packages.pulsar-edit.dev/packages/sort-lines) - Sorts your lines. Never gets tired.
- [clipboard-plus](https://packages.pulsar-edit.dev/packages/clipboard-plus) - `[archived]` Keeps your clipboard history.

### Indentation/Formatting

- [indent-detective](https://packages.pulsar-edit.dev/packages/indent-detective) - Detect indentation settings in the active editor.
- [atom-beautify](https://packages.pulsar-edit.dev/packages/atom-beautify) - Beautify HTML, CSS, JavaScript, PHP, Python, Ruby, Java, C, C++, C#, Objective-C, CoffeeScript, TypeScript, Coldfusion, SQL, and more.

### Quotes & Parenthesis & Delimiters Handling

- [bracket-matcher](https://packages.pulsar-edit.dev/packages/bracket-matcher) - `[built-in]` Highlight the matching bracket for the `(){}[]` character under the cursor. Move the cursor to the matching bracket with `ctrl-m`.
- [toggle-quotes](https://packages.pulsar-edit.dev/packages/toggle-quotes) - Quickly toggle between single and double quotes.
- [expand-region](https://packages.pulsar-edit.dev/packages/expand-region) - `[archived]` Increase selection by semantic units.

## Programming

- [script](https://packages.pulsar-edit.dev/packages/script) - Run code in Pulsar!

### Completion

- [autocomplete-plus](https://packages.pulsar-edit.dev/packages/autocomplete-plus) - `[built-in]` Display possible completions in the editor while typing.
- [autocomplete-snippets](https://packages.pulsar-edit.dev/packages/autocomplete-snippets) - `[built-in]` Adds snippets to autocomplete+ suggestions.

## Programming Language

### Assembly

- [pulsar-language-asm](https://packages.pulsar-edit.dev/packages/pulsar-language-asm) - Modern-Tree-Sitter generic assembly support.
- [language-x86-64-assembly](https://packages.pulsar-edit.dev/packages/language-x86-64-assembly) - Bleeding edge x86 and x86_64 assembly syntax.
- [pulsar-ide-asm](https://packages.pulsar-edit.dev/packages/pulsar-ide-asm) - Assembly language support via asm-lsp.

### C/C++

- [language-c](https://packages.pulsar-edit.dev/packages/language-c) - `[built-in]` Syntax highlight and snippets for C/C++.
- [pulsar-ide-clangd](https://packages.pulsar-edit.dev/packages/pulsar-ide-clangd) - C/C++ language support for Pulsar (forked from the original).

### C#

- [language-csharp](https://packages.pulsar-edit.dev/packages/language-csharp) - `[built-in]` C# syntax highlighting and snippets.
- [ide-csharp](https://packages.pulsar-edit.dev/packages/ide-csharp) - `[archived]` C# language support.

### Clojure

- [language-closure](https://packages.pulsar-edit.dev/packages/language-clojure) - `[built-in]` Clojure syntax highlighting and snippets.

### CoffeeScript

- [language-coffee-script](https://packages.pulsar-edit.dev/packages/language-coffee-script) - `[built-in]` CoffeeScript syntax highlighting and snippets.
- [linter-coffeelint](https://packages.pulsar-edit.dev/packages/linter-coffeelint) - `[archived]` Lint CoffeeScript on the fly, using coffeelint.

### Common Lisp

- [language-lisp](https://github.com/enriquefernandez/language-lisp) - Lisp syntax highlighting and snippets.
- [pulsar-ide-common-lisp](https://github.com/albert200000/pulsar-ide-common-lisp) - Common Lisp language support for Atom-IDE, powered by the sextant language server.
- [lisp-paredit](https://github.com/neil-lindquist/lisp-paredit) - Lisp Paredit provides paredit style functionality for the Pulsar text editor. It also features basic syntax checking, syntax error highlighting and a strict mode.
- [slima](https://github.com/neil-lindquist/slima) - Superior Lisp Interactive Mode for Pulsar.

### D

- [ide-d](https://packages.pulsar-edit.dev/packages/ide-d) - D language and IDE support.
- [ide-dlang](https://packages.pulsar-edit.dev/packages/ide-dlang) - `[archived]` D language support (UNMAINTAINED).

### Elixir

- [ide-elixir](https://packages.pulsar-edit.dev/packages/ide-elixir) - Plugin for Elixir, powered by ElixirLS.

### Erlang

- [language-erlang](https://packages.pulsar-edit.dev/packages/language-erlang) - Syntax highlighting and snippets.
- [ide-erlang](https://packages.pulsar-edit.dev/packages/ide-erlang) - Erlang LSP client.

### Go

- [language-go](https://packages.pulsar-edit.dev/packages/language-go) - `[built-in]` Go syntax highlighting and snippets.
- [pulsar-ide-golang](https://packages.pulsar-edit.dev/packages/pulsar-ide-golang) - Go language support via the gopls language server.

### Groovy

- [language-groovy](https://packages.pulsar-edit.dev/packages/language-groovy) - Syntax highlighting and snippets.

### Haskell

- [language-haskell](https://packages.pulsar-edit.dev/packages/language-haskell) - `[archived]` Syntax highlighting and snippets.
- [ide-haskell](https://packages.pulsar-edit.dev/packages/ide-haskell) - `[archived]` Haskell IDE.

### Java

- [language-java](https://packages.pulsar-edit.dev/packages/language-java) - `[built-in]` Java syntax highlighting and snippets.
- [ide-java](https://packages.pulsar-edit.dev/packages/ide-java) - `[archived]` Java language support.

### JavaScript/TypeScript

- [language-javascript](https://packages.pulsar-edit.dev/packages/language-javascript) - `[built-in]` JavaScript syntax highlighting and snippets.
- [language-typescript](https://packages.pulsar-edit.dev/packages/language-typescript) - `[built-in]` TypeScript syntax highlighting and snippets.
- [pulsar-ide-typescript](https://packages.pulsar-edit.dev/packages/pulsar-ide-typescript) - A Pulsar-native IDE provider package for TypeScript and JavaScript.
- [pulsar-typescript](https://packages.pulsar-edit.dev/packages/pulsar-typescript) - Alternative TypeScript/JavaScript IDE package (fork of atom-typescript).
- [linter-eslint-node](https://packages.pulsar-edit.dev/packages/linter-eslint-node) - `[archived]` Lint JavaScript on the fly, using ESLint (v7 or greater).

### Julia

- [language-julia](https://packages.pulsar-edit.dev/packages/language-julia) - Syntax highlighting and snippets.
- [julia-client](https://packages.pulsar-edit.dev/packages/julia-client) - The core package of Juno, the Julia IDE.

### Kotlin

- [language-kotlin](https://packages.pulsar-edit.dev/packages/language-kotlin) - Syntax highlighting.
- [ide-kotlin](https://packages.pulsar-edit.dev/packages/ide-kotlin) - `[archived]` Smart code completion, linting and more.

### Lua

- [language-lua-plus](https://packages.pulsar-edit.dev/packages/language-lua-plus) - Syntax highlighting and snippets.

### Nim

- [nim](https://packages.pulsar-edit.dev/packages/nim) - Syntax highlighting, snippets, autocomplete, error checking, and jump-to-definition.

### Nix

- [nix](https://packages.pulsar-edit.dev/packages/nix) - Nix syntax highlighter.
- [pulsar-ide-nix](https://packages.pulsar-edit.dev/packages/pulsar-ide-nix) - Nix language support via nixd.

### Objective-C

- [language-objective-c](https://packages.pulsar-edit.dev/packages/language-objective-c) - `[built-in]` Objective-C syntax highlighting and snippets.

### OCaml

- [language-ocaml-fix](https://packages.pulsar-edit.dev/packages/language-ocaml-fix) - Syntax highlighting and snippets.
- [language-reason](https://packages.pulsar-edit.dev/packages/language-reason) - Syntax highlighting and snippets.
- [ide-reason](https://packages.pulsar-edit.dev/packages/ide-reason) - ReasonML/OCaml language support.

### Perl

- [language-perl](https://packages.pulsar-edit.dev/packages/language-perl) - `[built-in]` Perl syntax highlighting and snippets.
- [ide-perl6](https://packages.pulsar-edit.dev/packages/ide-perl6) - Perl 6 language support.

### PHP

- [language-php](https://packages.pulsar-edit.dev/packages/language-php) - `[built-in]` PHP syntax highlighting and snippets.
- [ide-phpactor](https://packages.pulsar-edit.dev/packages/ide-phpactor) - PHP language support powered by phpactor.
- [php-ide-serenata](https://packages.pulsar-edit.dev/packages/php-ide-serenata) - PHP language support for Pulsar-IDE via the Serenata server.
- [ide-intelephense-updated](https://packages.pulsar-edit.dev/packages/ide-intelephense-updated) - PHP language support powered by Intelephense.

### Python

- [language-python](https://packages.pulsar-edit.dev/packages/language-python) - `[built-in]` Python syntax highlighting and snippets.
- [pulsar-ide-python](https://packages.pulsar-edit.dev/packages/pulsar-ide-python) - Python language support.

### R

- [r-syntax](https://packages.pulsar-edit.dev/packages/r-syntax) - Syntax highlighting and snippets.

### Ruby

- [language-ruby](https://packages.pulsar-edit.dev/packages/language-ruby) - `[built-in]` Ruby syntax highlighting and snippets.
- [language-ruby-on-rails](https://packages.pulsar-edit.dev/packages/language-ruby-on-rails) - `[built-in]` Ruby on Rails language support.
- [pulsar-ide-ruby-solargraph](https://packages.pulsar-edit.dev/packages/pulsar-ide-ruby-solargraph) - Ruby language support for Pulsar via solargraph.

### Rust

- [language-rust-bundled](https://packages.pulsar-edit.dev/packages/language-rust-bundled) - `[built-in]` Rust syntax highlighting.
- [ide-rust](https://packages.pulsar-edit.dev/packages/ide-rust) - `[archived]` Rust language support.

### Scala

- [language-scala](https://packages.pulsar-edit.dev/packages/language-scala) - Syntax highlighting and snippets.
- [ide-scala](https://packages.pulsar-edit.dev/packages/ide-scala) - `[archived]` Scala & Dotty language support.

### Shell

- [language-shellscript](https://packages.pulsar-edit.dev/packages/language-shellscript) - `[built-in]` Syntax highlighting and snippets for sh, bash, ksh, zsh, zsh-theme, zshenv, zlogin, zlogout, zprofile, zshrc, bashrc, bash_aliases, bash_profile, bash_login, profile, bash_logout, .textmate_init, npmrc, PKGBUILD, install, cygport, bats, ebuild.
- [pulsar-ide-bash](https://packages.pulsar-edit.dev/packages/pulsar-ide-bash) - Rich language support for `bash` shell scripts in Pulsar using `bash-language-server`.
- [linter-shellcheck-pulsar](https://packages.pulsar-edit.dev/packages/linter-shellcheck-pulsar) - Lint Bash on the fly, using shellcheck.

### SQL

- [language-sql](https://packages.pulsar-edit.dev/packages/language-sql) - `[built-in]` SQL syntax highlighting.

### Zig

- [language-zig](https://packages.pulsar-edit.dev/packages/language-zig) - Syntax highlighting and snippets.
- [pulsar-ide-zig](https://github.com/Purple-Fox-Coder/pulsar-ide-zig) - Zig language support via zls.

## Web Development

- [rester](https://packages.pulsar-edit.dev/packages/rester) - Text-based HTTP client.

### HTML

- [language-html](https://packages.pulsar-edit.dev/packages/language-html) - `[built-in]` HTML syntax highlighting and snippets.
- [autocomplete-html](https://packages.pulsar-edit.dev/packages/autocomplete-html) - `[built-in]` HTML element and attribute autocompletions.
- [pulsar-ide-html](https://packages.pulsar-edit.dev/packages/pulsar-ide-html) - A Pulsar-native IDE provider package for HTML.

### CSS/SCSS/LESS

- [language-css](https://packages.pulsar-edit.dev/packages/language-css) - `[built-in]` CSS syntax highlighting and snippets.
- [autocomplete-css](https://packages.pulsar-edit.dev/packages/autocomplete-css) - `[built-in]` CSS property name and value autocompletions.
- [language-less](https://packages.pulsar-edit.dev/packages/language-less) - `[built-in]` LESS syntax highlighting and snippets.
- [language-sass](https://packages.pulsar-edit.dev/packages/language-sass) - `[built-in]` Sass/SCSS syntax highlighting and snippets.
- [pulsar-ide-css](https://packages.pulsar-edit.dev/packages/pulsar-ide-css) - A Pulsar-native IDE provider package for CSS, SCSS, and LESS (based on VSCode’s CSS language server).

### Template languages

- [language-mustache](https://packages.pulsar-edit.dev/packages/language-mustache) - `[built-in]` Mustache and Handlebars syntax highlighting.
- [atom-twig](https://packages.pulsar-edit.dev/packages/atom-twig) - Twig syntax.
- [language-pug-jade](https://packages.pulsar-edit.dev/packages/language-pug-jade) - Pug and Jade syntax highlighting.
- [linter-pug](https://packages.pulsar-edit.dev/packages/linter-pug) - `[archived]` Linter plugin for Pug, using `pug-lint`.

## Config languages

### Ansible

- [language-ansible](https://packages.pulsar-edit.dev/packages/language-ansible) - Ansible syntax package.
- [autocomplete-ansible](https://packages.pulsar-edit.dev/packages/autocomplete-ansible) - An autocomplete+ provider for Ansible Playbook.

### CMake

- [language-cmake](https://packages.pulsar-edit.dev/packages/language-cmake) - `[archived]` Syntax highlighting and snippets.

### Docker

- [language-docker](https://packages.pulsar-edit.dev/packages/language-docker) - Dockerfile syntax highlighting.
- [ide-docker](https://packages.pulsar-edit.dev/packages/ide-docker) - `[archived]` Dockerfile language support.

### Dotenv

- [language-dotenv](https://packages.pulsar-edit.dev/packages/language-dotenv) - .env file support.

### Git config

- [language-git](https://packages.pulsar-edit.dev/packages/language-git) - `[built-in]` Git editing support.

### Gitignore

- [language-gitignore](https://packages.pulsar-edit.dev/packages/language-gitignore) - `[archived]` Syntax highlighting for .gitignore files.

### Ini

- [language-ini](https://packages.pulsar-edit.dev/packages/language-ini) - Syntax support for ini files.

### Make

- [language-make](https://packages.pulsar-edit.dev/packages/language-make) - `[built-in]` Syntax highlight for Makefile, makefile, BSDmakefile, GNUmakefile, OCamlMakefile, Kbuild, am, mak, make, mf, mk, mkfile, Makefile.in, imk, Makefile.cmake, Makefile2.

### Nginx

- [language-nginx](https://packages.pulsar-edit.dev/packages/language-nginx) - `[archived]` Syntax and snippet support for Nginx configuration files.

### SSH config

- [ssh-config](https://packages.pulsar-edit.dev/packages/ssh-config) - SSH config syntax.

### TOML

- [language-toml](https://packages.pulsar-edit.dev/packages/language-toml) - `[built-in]` Syntax highlighting for Tom's Obvious, Minimal Language (TOML).

### YAML

- [language-yaml](https://packages.pulsar-edit.dev/packages/language-yaml) - `[built-in]` YAML language support.
- [pulsar-ide-yaml](https://packages.pulsar-edit.dev/packages/pulsar-ide-yaml) - Rich language support for YAML files in Pulsar via yaml-language-server.
- [linter-js-yaml](https://packages.pulsar-edit.dev/packages/linter-js-yaml) - `[archived]` Linter plugin for YAML, using js-yaml.

## Markup languages

### Markdown

- [language-gfm](https://packages.pulsar-edit.dev/packages/language-gfm) - `[built-in]` Syntax highlighting and snippets for GitHub Flavored Markdown (GFM).
- [markdown-preview](https://packages.pulsar-edit.dev/packages/markdown-preview) - `[built-in]` Open a rendered version of the Markdown in the current editor with `ctrl-shift-m`.
- [pulsar-ide-markdown](https://packages.pulsar-edit.dev/packages/pulsar-ide-markdown) - An IDE package for Markdown using md-lsp or Marksman.
- [markdown-writer](https://packages.pulsar-edit.dev/packages/markdown-writer) - `[archived]` Make Pulsar a better Markdown editor and an easier static blogging tool.

### LaTeX

- [atom-latex](https://packages.pulsar-edit.dev/packages/atom-latex) - `[archived]` The only LaTeX package you need for typesetting.
- [language-latex-plus](https://packages.pulsar-edit.dev/packages/language-latex-plus) - LaTeX language support with tree-sitter grammar.

## Data Languages

### CSV

- [language-csv](https://packages.pulsar-edit.dev/packages/language-csv) - Syntax highlighting for CSV files.

### JSON

- [language-json](https://packages.pulsar-edit.dev/packages/language-json) - `[built-in]` JSON syntax highlighting.
- [pulsar-ide-json](https://packages.pulsar-edit.dev/packages/pulsar-ide-json) - Rich language support for JSON files.
- [linter-jsonlint](https://packages.pulsar-edit.dev/packages/linter-jsonlint) - `[archived]` A plugin for Atom Linter providing an interface to jsonlint.

### XML

- [language-xml](https://packages.pulsar-edit.dev/packages/language-xml) - `[built-in]` XML language support.

## Other languages

- [language-todo](https://packages.pulsar-edit.dev/packages/language-todo) - `[built-in]` TODO/FIXME highlighting support.

## AI

- [claude-chat](https://packages.pulsar-edit.dev/packages/claude-chat) - Claude code.

## Version control

- [github](https://packages.pulsar-edit.dev/packages/github) - `[built-in]` Git and GitHub integration.
- [git-diff](https://web.pulsar-edit.dev/packages/git-diff) - `[built-in]` Marks lines in the editor gutter that have been added, edited, or deleted since the last commit.
- [pulsar-git-plus](https://packages.pulsar-edit.dev/packages/pulsar-git-plus) - Do git things without the terminal (fork of atom-git-plus).

## Console

- [x-terminal-reloaded](https://packages.pulsar-edit.dev/packages/x-terminal-reloaded) - An xterm based plugin for providing terminals inside your workspace. Originally for Atom, updated for Pulsar. A fork of atom-xterm and x-terminal

## Search

- [find-and-replace](https://packages.pulsar-edit.dev/packages/find-and-replace) - `[built-in]` Find and replace within buffers and across the project.
- [fuzzy-finder](https://packages.pulsar-edit.dev/packages/fuzzy-finder) - `[built-in]` Open an editor to a file in the project with `cmd-t`.

## PDF

- [pdf-viewer](https://packages.pulsar-edit.dev/packages/pdf-viewer) - View PDF files directly in Pulsar.

## FTP

- [ftp-remote-edit](https://packages.pulsar-edit.dev/packages/ftp-remote-edit) - Edit remotely files on your ftp/sftp(ssh) server without a project. All your connection information will be encrypted.

## Spell check

- [spell-check](https://packages.pulsar-edit.dev/packages/spell-check) - `[built-in]` Highlights misspelled words and shows possible corrections.

## Miscellaneous

- [sync-settings](https://packages.pulsar-edit.dev/packages/sync-settings) - Synchronize package settings, keymap and installed packages.
- [timecop](https://packages.pulsar-edit.dev/packages/timecop) - `[built-in]` Displays information about where time is spent while Pulsar loads.

## Library

- [notifications](https://packages.pulsar-edit.dev/packages/notifications) - `[built-in]` A tidy way to display Pulsar notifications.
- [package-generator](https://packages.pulsar-edit.dev/packages/package-generator) - `[built-in]` Generates and opens a new sample package, language, or syntax theme.
- [atom-ide-base](https://packages.pulsar-edit.dev/packages/atom-ide-base) - IDE packages.
- [pulsar-find-references](https://packages.pulsar-edit.dev/packages/pulsar-find-references) - An IDE UI package for highlighting references to the token under the cursor.
- [linter](https://packages.pulsar-edit.dev/packages/linter) - A Base Linter with Cow Powers
- [busy-signal](https://packages.pulsar-edit.dev/packages/busy-signal) - A package that provides an easy to use API to show your package is performing a task.
- [intentions](https://packages.pulsar-edit.dev/packages/intentions) - Base package for showing intentions.

## Theme

### UI

#### Dark

- [one-dark-ui](https://packages.pulsar-edit.dev/packages/one-dark-ui) - `[built-in]` Pulsar One dark UI theme.
- [atom-dark-ui](https://packages.pulsar-edit.dev/packages/atom-dark-ui) - `[built-in]` A dark UI theme for Pulsar.

#### Light

- [one-light-ui](https://packages.pulsar-edit.dev/packages/one-light-ui) - `[built-in]` Pulsar One light UI theme.
- [atom-light-ui](https://packages.pulsar-edit.dev/packages/atom-light-ui) - `[built-in]` A light UI theme for Pulsar.

### Syntax

#### Dark

- [one-dark-syntax](https://packages.pulsar-edit.dev/packages/one-dark-syntax) - `[built-in]` A dark syntax theme.
- [atom-dark-syntax](https://packages.pulsar-edit.dev/packages/atom-dark-syntax) - `[built-in]` A dark theme for syntax.
- [solarized-dark-syntax](https://packages.pulsar-edit.dev/packages/solarized-dark-syntax) - `[built-in]` A dark syntax theme using the solarized colors.
- [base16-tomorrow-dark-theme](https://packages.pulsar-edit.dev/packages/base16-tomorrow-dark-theme) - `[built-in]` Base16 dark theme developed for Atom, repurposed for Pulsar.
- [dracula-syntax](https://packages.pulsar-edit.dev/packages/dracula-syntax) - A dark syntax theme for Atom.
- [nord-atom-syntax](https://packages.pulsar-edit.dev/packages/nord-atom-syntax) - An arctic, north-bluish clean and elegant Atom syntax theme.
- [firefox-dark-syntax](https://packages.pulsar-edit.dev/packages/firefox-dark-syntax) - A dark syntax theme for Atom based on the old Firefox developer tools dark theme.

#### Light

- [one-light-syntax](https://packages.pulsar-edit.dev/packages/one-light-syntax) - `[built-in]` A light syntax theme.
- [atom-light-syntax](https://packages.pulsar-edit.dev/packages/atom-light-syntax) - `[built-in]` A light theme for syntax.
- [solarized-light-syntax](https://packages.pulsar-edit.dev/packages/solarized-light-syntax) - `[built-in]` A light syntax theme using the solarized colors.
- [base16-tomorrow-light-theme](https://packages.pulsar-edit.dev/packages/base16-tomorrow-light-theme) - `[built-in]` Base16 light theme developed for Atom, repurposed for Pulsar.
- [atom-eclipse-syntax](https://packages.pulsar-edit.dev/packages/atom-eclipse-syntax) - like IDE Eclipse.

## Fun

- [cams-nyan-cat](https://packages.pulsar-edit.dev/packages/cams-nyan-cat) - Adds a Nyan Cat editor progress indicator to the Atom status bar.

## Links and resources

- [Tutorial](https://docs.pulsar-edit.dev/using-pulsar/)
- [Pulsar Documentation](https://docs.pulsar-edit.dev/)
- [Packages](https://packages.pulsar-edit.dev/packages)
- [Pulsar subreddit](https://www.reddit.com/r/pulsaredit/) - The reddit Pulsar channel.

# Contributing

**Your contributions are always welcome!** Please submit a pull request
or create an issue to add a new package to the
list.

# Other Awesome Lists

A curated list of awesome lists can be found at
[awesome.re](https://awesome.re).

# License

[![](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
