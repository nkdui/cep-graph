# Design: Dependency Graph View Plugin

## The Problem

Users need to visualize the dependency relationships of a Conan package, but there is no built-in way to do it within conan-explorer. The most straightforward approach is a simple widget where the user enters a package reference and gets an interactive graph.

## The Data

Conan CLI already generates interactive dependency graphs via `conan info -g graph.html <ref>`. This command writes a self-contained HTML file (using vis.js for the interactive graph) to disk. The plugin has no data extraction work — it simply runs Conan's built-in generator and displays the result.

## The Approach

The plugin is a standalone widget with three controls:
1. A **text field** — user types a Conan package reference (e.g. `mypkg/1.0`)
2. A **button** — "Render Graph"
3. A **graph view** — `QWebEngineView` that renders the generated HTML

This keeps the plugin minimal and independent of conan-explorer's selection mechanisms.

## Component Design

### Overall Architecture

```
Package reference (user input) + "Render Graph" button
        │
        ▼
 DepGraphViewer.render_graph()
        │ runs generate_graph(conan_ref)
        │
        ▼
 Conan CLI (subprocess)
        │ conan info -g graph.html <ref>
        │ writes HTML to temp dir
        │
        ▼
 QWebEngineView.load(QUrl.fromLocalFile(html_path))
        │ renders interactive vis.js graph
        │
└──────────────────────────────────────────────────────────────┘
```

### Core Function

The plugin needs exactly one function:

```python
def generate_graph(conan_ref: str) -> str:
    """
    Run Conan's built-in graph generator and return path to HTML file.
    """
    output_path = tempfile.mktemp(suffix=".html")
    result = subprocess.run(
        ["conan", "info", "-g", output_path, conan_ref],
        capture_output=True,
        text=True,
    )
    if result.returncode != 0:
        raise ConanError(f"Conan CLI failed: {result.stderr}")
    return output_path
```

### Widget Class

```python
class DepGraphViewer(QWidget):
    def __init__(self):
        super().__init__()
        self.web_view = QWebEngineView()
        self.input_field = QLineEdit()
        self.input_field.setPlaceholderText("e.g. pkg/1.0@user/channel")
        self.render_btn = QPushButton("Render Graph")
        self.render_btn.clicked.connect(self.render_graph)
        
        layout = QVBoxLayout()
        top = QHBoxLayout()
        top.addWidget(self.input_field)
        top.addWidget(self.render_btn)
        layout.addLayout(top)
        layout.addWidget(self.web_view)
        self.setLayout(layout)
    
    def render_graph(self):
        conan_ref = self.input_field.text().strip()
        if not conan_ref:
            return
        html_path = generate_graph(conan_ref)
        self.web_view.load(QUrl.fromLocalFile(html_path))
```

## Technical Decisions

1. **Subprocess to Conan CLI** — delegates graph generation entirely to Conan (the source of truth)
2. **QWebEngineView for rendering** — embedded in conan-explorer window, supports vis.js interactivity (click nodes, zoom, pan)
3. **Temp file approach** — write HTML to temp file, load with `QUrl.fromLocalFile()`. No custom template rendering.

## Error Handling

```python
def generate_graph(conan_ref):
    # 1. Check Conan is available
    if not shutil.which("conan"):
        return "Error: Conan CLI not found in PATH"

    # 2. Run command, check return code
    try:
        result = subprocess.run(...)
        if result.returncode != 0:
            return f"Error: {result.stderr}"
        return output_path
    except FileNotFoundError:
        return "Error: Conan not installed"
```

Fallback: If QWebEngineView is unavailable or generation fails, show error message in widget.

## File Structure

```
openspec/changes/deps-graph-view/
├── proposal.md       # What this change is
├── design.md         # This file — how we'll build it
├── tasks.md          # Task list for implementation
└── src/              # Implementation code
    └── conan_explorer_dep_graph/
        ├── __init__.py
        └── plugin.py
```
