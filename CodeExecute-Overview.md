# CodeExecute Module

**Code execution framework with multi-language support for Revit development.**

This module provides a plugin-based architecture for discovering and executing .NET assemblies and Python scripts directly within Revit, with automatic dependency management and hot-reload capabilities.

![Python Demo](images/RevitDevTool_PythonDemo.gif)

---

## What It Does

**Multi-language execution:**
- 🐍 **Python scripts** - CPython 3.x via Python.NET
- 🔧 **C# assemblies** - IExternalCommand discovery and invocation
- 🔌 **Extensible** - Plugin pattern for adding new languages (Lua, Node.js, etc.)

**Key features:**
- Automatic folder scanning and hierarchical organization
- PEP 723 inline dependency declaration
- Hot-reload on file changes
- Unified tree model (consistent UI for all types)

---

## Core Components

### Interfaces

| Interface | Purpose |
|-----------|---------|
| `IExecutionOrchestrator` | Central coordinator for execution |
| `IExecutionProvider` | Contract for language providers |
| `IExecutionStrategy` | Execution behavior and error handling |

### Models

| Model | Purpose |
|-------|---------|
| `BaseNode` | Composite tree node abstraction |
| `RootNode` | Assembly or folder root |
| `IntermediateNode` | Namespace or folder grouping |
| `ExecuteNode` | Executable leaf nodes |

### Providers

| Provider | Purpose |
|----------|---------|
| `DotNetExecutionProvider` | IExternalCommand assembly discovery |
| `PythonExecutionProvider` | .script.py discovery and metadata parsing |

### Services

| Service | Purpose |
|---------|---------|
| `ExecutionOrchestrator` | Main orchestrator |
| `FileWatcherService` | Auto-reload detection |
| `TreeStateManager` | UI state persistence |
| `TreeNodeOperations` | Tree manipulation utilities |

---

## Execution Flow

### Python Execution

```
Load folder with *script.py files
    ↓
Parse PEP 723 metadata (# /// script ... # ///)
    ↓
Check dependencies (dry-run with UV)
    ↓
[IF needed] Install packages
    ↓
Create Python scope with injected globals:
  - __revit__ (UIApplication)
  - __file__ (script path)
  - __root__ (root folder)
    ↓
Execute script code
    ↓
Output captured to Trace panel
```

### .NET Execution

```
Load assembly
    ↓
Discover IExternalCommand implementations
    ↓
Reflect class hierarchy → tree nodes
    ↓
User clicks node → Create instance
    ↓
Invoke Execute(commandData, message, elements)
```

---

## Dependency Management: PEP 723

Python scripts declare dependencies inline (no separate `requirements.txt`):

```python
# /// script
# dependencies = [
#     "pandas==1.5.3",
#     "numpy>=1.20",
#     "scipy~=1.9.0",
# ]
# ///
```

**Specification:**
- Block must appear in first 50 lines
- Start: `# /// script`, End: `# ///`
- Supports PEP 440 version specifiers
- Empty array: `dependencies = []`

**Installation:**
- First execution → automatic installation (with progress dialog)
- Subsequent runs → skipped if unchanged
- Version change → re-install with confirmation

---

## Extension Points

### Custom Providers

Implement `IExecutionProvider` to add language support:

1. `CanHandle(filePath)` - File matching logic
2. `Discover(rootPath)` - File scanning
3. `CreateStrategy(node)` - Strategy factory

See [architecture/11-provider-pattern.md](architecture/11-provider-pattern.md) for details.

### Custom Strategies

Implement `IExecutionStrategy` for custom execution:

1. `Execute(node, context)` - Execution logic
2. `ValidateNode(node)` - Pre-flight checks
3. `GetIcon(node)` - Custom UI representation

See [architecture/12-strategy-pattern.md](architecture/12-strategy-pattern.md) for details.

---

## Architecture Documentation

See [architecture/](architecture/) for system design:

- **[10-system-design.md](architecture/10-system-design.md)** - High-level architecture and design patterns
- **[11-provider-pattern.md](architecture/11-provider-pattern.md)** - Building custom execution providers
- **[12-strategy-pattern.md](architecture/12-strategy-pattern.md)** - Execution strategies and validation
- **[13-tree-model.md](architecture/13-tree-model.md)** - BaseNode composite pattern and graph persistence
- **[04-Python-Implementation-Details.md](architecture/04-Python-Implementation-Details.md)** - Python.NET limitations and workarounds

**Navigation hub:** [architecture/README.md](architecture/README.md)

---

## Technical Details

### Python Execution Mechanism

Complete guide to how Python scripts execute with automatic dependency management:
- PEP 723 inline dependency declaration
- UV dependency resolver (10-15x faster than pip)
- Complete 7-phase workflow (parse → resolve → install → execute)
- Automatic environment setup and module isolation

See [python-runtime.md](python-runtime.md) for the complete mechanism.

### Type Stubs for IDE Support

High-reliability Python type stubs generated directly from .NET assemblies (not outdated community stubs):
- 100% coverage of Revit API
- Always current (regenerate anytime)
- Full IDE autocomplete and type checking
- Extracted XML documentation

See [stub-generation.md](stub-generation.md) for details.

**Autocomplete in VS Code:**

See [stub-generation.md](stub-generation.md) for details.

### .NET Runtime for C# Extensions

Direct execution of C# assemblies in Revit with in-memory hot reload:
- No temp folder copying
- No file locking
- Changes apply immediately
- Focused execution (no UI overhead)

See [dotnet-runtime.md](dotnet-runtime.md) for architecture.

### Feature Comparison

Comparison with pyRevit:

| Aspect | RevitDevTool | pyRevit |
|--------|--------------|---------|
| **Python version** | CPython 3.x | IronPython 2.7 |
| **Packages** | Modern ecosystem (pandas, numpy, etc.) | Limited (2.7 incompatible) |
| **Dependencies** | PEP 723 inline + UV | requirements.txt + custom pip |
| **Isolation** | Per-script | Global environment |
| **Performance** | 100x faster than IronPython | Baseline |
| **Stability** | Stable reload | State pollution on reload |

See [vs-pyrevit.md](vs-pyrevit.md) for detailed comparison.

---

## Simplifying the Development Loop

RevitDevTool eliminates complexity across the entire Revit ecosystem by replacing three separate tools:

### 1. Logging Module (Partially replaces pyRevit output window)

**Traditional:** pyRevit scripts print output to pyRevit console
```
pyRevit script → pyRevit output panel
```

**RevitDevTool:** Trace module captures all output
```
Python/C# script → Revit Trace panel (unified)
                → Log to file (optional)
```

**Advantage:** Single unified logging for all code execution (no pyRevit dependency)

### 2. Visualization Module (Partially replaces Dynamo)

**Traditional:** Dynamo creates visual graphs + UI
```
Dynamo graph → Render nodes → UI display
```

**RevitDevTool:** Direct visualization output
```
Python script → Compute + render → WebView2 UI
```

**Advantage:** Code-centric (no graph overhead), modern web UI

### 3. CodeExecute Module (Partially replaces RevitAddinManager)

**Traditional:** Build C# add-in, copy DLL, restart Revit
```
Visual Studio → Build → Copy → Restart Revit → Execute
```

**RevitDevTool:** Write script, click execute
```
Editor → Save → Auto-discover → Click Execute → Immediate
                                ↓
                         Hot reload (no restart)
```

**Advantage:** Instant feedback, no build/restart cycle

### The Unified Dev Loop

```
┌──────────────────────────────────────────────────────────────┐
│                  Revit Development                            │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  Logging Module          Visualization Module CodeExecute    │
│  ───────────────         ─────────────────────  ─────────── │
│  • Trace output          • Web UI (WebView2)   • Python 3.13 │
│  • Log files             • Charts/graphs      • C# assemblies│
│  • Error capture         • Interactive        • Auto deps    │
│  (replaces pyRevit       (replaces Dynamo     (replaces RAM)│
│   console)               graph UI)              restart)     │
│                                                               │
│  All three focus: Code execution only, no UI overhead        │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### Why This Matters

**Before RevitDevTool:**
```
Need quick Python script?
  → Use pyRevit (legacy Python 2.7, no packages)
  
Need data visualization?
  → Use Dynamo (graph overhead, clunky)
  
Need C# add-in?
  → Use RevitAddinManager (long build/restart cycle)
  
Need modern Python + packages?
  → Mix of tools, manual setup, incompatible
```

**With RevitDevTool:**
```
Need Python script?
  → RevitDevTool (Python 3.13, auto-dependencies)
  
Need visualization?
  → Visualization module (WebView2, same codebase)
  
Need C# backend?
  → CodeExecute C# support (hot reload, no restart)
  
Need logging?
  → Trace panel (unified for all code)

Everything in one system → Simplified dev loop
```

### Comparison with Alternatives

| Task | pyRevit | Dynamo | RevitAddinManager | RevitDevTool |
|------|---------|--------|-------------------|--------------|
| **Quick Python script** | ✅ Python 2.7 | ❌ Graph overhead | ❌ Too heavy | ✅ Modern + auto-deps |
| **Use modern packages** | ❌ Python 2.7 only | ⚠️ Limited | ❌ C# only | ✅ Full ecosystem |
| **Visualization** | ❌ Text output | ✅ Graphs | ❌ No UI | ✅ WebView2 UI |
| **C# execution** | ❌ Python only | ❌ Python only | ✅ Heavy | ✅ Fast (hot reload) |
| **Development speed** | ✅ Fast | ❌ Slow | ❌ Very slow | ✅ Fastest |
| **Setup overhead** | None | Dynamo install | VS project | None |
| **Restart required** | No | No | Yes (each change) | No (hot reload) |

**Result:** One system replaces three, with better developer experience.

---

## File Organization

```
docs/CodeExecute/
├─ index.md                           (What it is, how it works)
├─ python-runtime.md                  (Complete Python mechanism: PEP 723, UV, workflow)
├─ vs-pyrevit.md                      (Python versions comparison)
├─ stub-generation.md                 (IDE type stubs)
├─ dotnet-runtime.md                  (.NET assembly execution)
├─ vs-revitaddinmanager.md            (Traditional add-in comparison)
├─ python-ecosystems.md               (All Python options for Revit)
├─ architecture/                      (System design & extension)
│  ├─ 10-system-design.md
│  ├─ 11-provider-pattern.md
│  ├─ 12-strategy-pattern.md
│  ├─ 13-tree-model.md
│  ├─ 04-Python-Implementation-Details.md
│  └─ README.md                       (Navigation hub)
├─ examples/                          (Reference code)
│  ├─ minimal_script_template.py
│  ├─ advanced_revit_patterns.py
│  └─ pep440_versions.md
└─ api/                               (Future: API reference)
```

---

**Last Updated:** February 13, 2026  
**Python Version:** CPython 3.x (via Python.NET)  
**Revit Versions:** 2022-2026
