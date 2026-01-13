# Changelog

All notable changes to rgfzf will be documented in this file.

## [2.0.0] - 2026-01-13

### Added
- **Relative Path Display**: Search results now show relative paths instead of absolute paths, making file navigation more intuitive and the display cleaner. Paths are relative to the search directory or current directory when no path is specified.
- **Select/Deselect All Keybindings**: Added Ctrl-A to select all search results and Ctrl-D to deselect all results, enabling faster bulk file operations.
- **Cleaner Result Display**: FZF now shows only path:line:col without the matched line context, making the results list much cleaner while keeping full context visible in the preview window.
- **Empty Results Handling**: When no matches are found, the tool now displays a clear "No matches found" message instead of opening an empty fzf window.

### Changed
- Improved user experience with more informative feedback when searches return no results.

## [1.0.1] - Previous Release

### Fixed
- Header label with tips display
- Header label formatting

## [1.0.0] - Initial Release

### Added
- Initial release of rgfzf
- Ripgrep + FZF integration
- Nvim quickfix list integration
- Tmux window support with `Ctrl-T`
- File preview with batcat
- Multi-file selection with Tab
- Color-coded search results
