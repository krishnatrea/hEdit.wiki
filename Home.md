Welcome to the hEdit wiki!

> 🎯 Goal: Build a high-performance text editor in Rust with support for files up to 32TB, featuring a Vim-like terminal UI and fast search.

---

## ✅ Phase 1: Core File Viewer (MVP)

- [ ] Initialize Rust project (`cargo init`)
- [ ] Add dependencies:
  - [ ] `memmap2` (memory-mapped file access)
  - [ ] `ratatui` (terminal UI)
  - [ ] `crossterm` (keyboard input)
- [ ] Load a file using `memmap2` without reading entire contents
- [ ] Implement chunked file reader (e.g., 1MB read window)
- [ ] Render visible text in terminal viewport
- [ ] Handle keyboard input for:
  - [ ] Scroll up/down
  - [ ] Page up/down
- [ ] Show basic status bar (filename, offset, % progress)
- [ ] Handle edge cases: empty file, non-UTF8 text, binary data

---

## ✏️ Phase 2: Virtual Buffer & Editing Support

- [ ] Integrate a virtual text buffer:
  - [ ] Implement Piece Table (or use `ropey`)
- [ ] Track and render changes to file without modifying the original mmap
- [ ] Maintain cursor position (line and column)
- [ ] Add basic insert/delete editing support
- [ ] Implement horizontal scrolling for long lines
- [ ] Update status bar with cursor info (e.g., `line:col`)

---

## 💾 Phase 3: Save & Undo

- [ ] Implement save to new file (`:w`)
- [ ] Implement quit (`:q`, `:q!`)
- [ ] Implement undo/redo functionality (operation-based)
- [ ] Support basic error messages in command area

---

## 🔍 Phase 4: Fast Search (Parallel)

- [ ] Add forward search with `/search_term`
- [ ] Implement multi-chunk search using `rayon`
- [ ] Show search matches in buffer
- [ ] Jump to next/previous match with `n` / `N`
- [ ] Highlight search results in viewport

---

## 🎛️ Phase 5: Vim-like UI & Modes

- [ ] Implement modes:
  - [ ] Normal mode
  - [ ] Insert mode
  - [ ] Command mode
- [ ] Handle Vim-style movement keys (`h`, `j`, `k`, `l`)
- [ ] Implement `gg`, `G`, `0`, `^`, `$`
- [ ] Implement command bar for `:` commands
- [ ] Show current mode in status bar
- [ ] Maintain command history

---

## ⚙️ Phase 6: Performance & Large File Optimizations

- [ ] Implement window-based memory handling (sliding mmap view)
- [ ] Evict and recycle unused buffer regions
- [ ] Optimize for minimal memory footprint
- [ ] Benchmark with 1TB+ dummy file
- [ ] Add feedback (spinner or progress) during slow operations

---

## 🌟 Optional Features & Enhancements

- [ ] Syntax highlighting (optional)
- [ ] Config file support for keybindings and settings
- [ ] Mouse support for positioning (via `crossterm`/`tui`)
- [ ] Tabs/multi-file editing support
- [ ] Plugin system (scripts or shared libraries)
- [ ] File comparison / diff view
