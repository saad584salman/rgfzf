# rgfzf — Ripgrep + FZF + Neovim (Quickfix-first)

`rgfzf` is a focused Bash utility that combines **ripgrep**, **fzf**, and **Neovim**
into a fast, ergonomic search workflow centered around **Neovim’s quickfix list**.

It is designed for **code navigation, review, and refactoring**, especially across
large codebases.

---

## Key Ideas (Read This First)

- Every match is a quickfix entry
- Multiple matches in the same file are preserved
- Neovim navigation uses `:cnext` / `:cprev`
- No fragile buffer indexing
- Preview shows a centered snippet around the match
- Tmux integration reuses a single Neovim instance

---

## Features

- Fast search using `ripgrep`
- Interactive fuzzy filtering via `fzf`
- Reliable preview using `batcat`
- Exact positioning (line + column)
- Quickfix-based navigation
- Tmux integration with quickfix replacement
- Multi-selection support
- Arbitrary ripgrep flags supported

---

## Installation

### Dependencies

```bash
sudo apt install ripgrep fzf neovim bat tmux
```

(If `bat` installs as `batcat`, that’s fine — the script uses `batcat`.)

---

### Install Script

```bash
mkdir -p ~/scripts
mv rgfzf ~/scripts/
chmod +x ~/scripts/rgfzf
```

Add to your shell config:

```bash
export PATH="$HOME/scripts:$PATH"
```

Verify:

```bash
rgfzf --help
```

---

## Usage

```bash
rgfzf "pattern"
rgfzf "pattern" src/
rgfzf "pattern" . -- -i -w
```

Anything after `--` is passed directly to `rg`.

---

## Examples

```bash
rgfzf "todo" -- -i
rgfzf "vector" -- -w
rgfzf "std::cout" /usr/include/c++ -- --type=cpp
rgfzf "error" -- -A3 -B3
rgfzf "Error" -- --smart-case
```

---

## Key Bindings (fzf)

| Key    | Action                                     |
| ------ | ------------------------------------------ |
| Enter  | Open selection(s) in Neovim using quickfix |
| Ctrl-T | Open selection(s) in tmux Neovim window    |
| Tab    | Mark / unmark multiple matches             |
| Esc    | Exit                                       |

---

## How Opening Works

### Default Mode — Enter

- Builds a quickfix list from the selection
- Opens Neovim
- Cursor jumps to the first match

Nvim Navigation:

```vim
:cnext
:cprev
:copen
```

---

### Tmux Mode — Ctrl-T

- Requires tmux
- Opens or reuses a window named `rgfzf-nvim`
- Replaces the quickfix list on every invocation
- Buffers remain open between runs

---

## Preview Window

- Syntax-highlighted using `batcat`
- ~20 lines of context before and after match
- Match is centered
- No absolute-line scrolling bugs

---

## Mental Model

- Buffers = opened files (persistent)
- Quickfix = task list (replaced every run)

This is intentional.

---

## Advanced Ripgrep Usage

```bash
rgfzf "secret" -- --hidden
rgfzf "test" -- -v
rgfzf "import" -- --type=py --type=js
rgfzf "pattern" -- --files
```

---

## Refactoring Workflow

```bash
rgfzf "oldName"
```

```vim
:copen
:cfdo %s/oldName/newName/gc
:wa
```

---

## License

Free to use and modify.
