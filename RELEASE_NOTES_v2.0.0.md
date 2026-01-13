# rgfzf v2.0.0 Release Notes

## What's New

Version 2.0.0 brings significant usability improvements to rgfzf, making it easier to navigate search results and providing better feedback.

### Relative Path Display
Search results now display **relative paths** instead of absolute paths, making the interface cleaner and more intuitive. Paths are shown relative to your search directory, making it easier to understand file locations at a glance.

**Before:** `/home/user/projects/myapp/src/components/Button.tsx:45:12:const handleClick = () => {`

**After:** `src/components/Button.tsx:45:12`

### Cleaner Result Display
The FZF results list now shows only **path:line:col** without the matched line context. This creates a much cleaner, more focused display while the preview window still shows full context around each match.

### Bulk Selection Controls
New keyboard shortcuts for managing multiple file selections:
- **Ctrl-A** - Select all search results
- **Ctrl-D** - Deselect all results

These shortcuts make it much faster to work with large result sets, whether you want to open everything or quickly clear your selection to start fresh.

### Better Empty Results Handling
When a search pattern doesn't match anything, rgfzf now displays a clear message:
```
No matches found for pattern: your_search
```

Previously, an empty fzf window would open, which could be confusing. Now you get immediate, clear feedback.

---

## Full Key Bindings Reference

- **Enter** - Open selected file(s) in nvim
- **Ctrl-T** - Open in tmux window, keep fzf open
- **Tab** - Mark multiple files for opening
- **Ctrl-A** - Select all results
- **Ctrl-D** - Deselect all results
- **↑/↓** - Navigate results

## Dependencies

- ripgrep (rg)
- fzf
- nvim
- batcat
- tmux (optional, for Ctrl-T)

## Installation

```bash
chmod +x rgfzf
sudo mv rgfzf /usr/local/bin/
```

## Usage

```bash
rgfzf "search_pattern" [path] [-- rg_flags]
```

**Examples:**
```bash
rgfzf "function" src/
rgfzf "TODO" . -- -i -w
rgfzf "class" -- --type=py -A3
```

---

Thank you for using rgfzf! If you encounter any issues or have suggestions, please open an issue on GitHub.
