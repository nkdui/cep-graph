# Tasks: Dependency Graph View Plugin

## Phase 1: Core Function

- [ ] **Implement `generate_graph(conan_ref)` function**
  - Run `subprocess.run(["conan", "info", "-g", output_path, conan_ref])`
  - Write HTML to temp file
  - Return path to generated HTML

- [ ] **Handle Conan CLI errors**
  - Check `shutil.which("conan")` before running
  - Handle `FileNotFoundError` (Conan not installed)
  - Handle non-zero exit codes (show stderr)

## Phase 2: UI Widget

- [ ] **Create `DepGraphViewer(QWidget)`**
  - `QLineEdit` for package reference input
  - `QPushButton` for "Render Graph" action
  - `QWebEngineView` for graph display
  - Layout: input + button row on top, web view below

- [ ] **Wire up render flow**
  - Button click reads text from input field
  - Calls `generate_graph(ref)`
  - Loads result into `QWebEngineView`
  - Shows error message on failure

## Phase 3: Polish

- [ ] Add loading indicator during graph generation
- [ ] Add error messages for CLI failures (empty input, Conan not found, command failure)
- [ ] Add placeholder text in input field
