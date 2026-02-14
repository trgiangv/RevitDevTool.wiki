# 44: RevitDevTool vs pyRevit

## Scope: RevitDevTool vs pyRevit

This document compares **code execution engines**, not traditional add-in loaders (RevitAddinManager, RevitMacros).

- **RevitDevTool:** Python code execution with automatic dependency resolution
- **pyRevit:** Python code execution with multiple Python version options
- **Not covered:** RevitAddinManager, RevitMacros (different category - traditional add-in development)

---

## Python Versions Supported

### pyRevit Options (3 choices)

| Version | Pros | Cons |
|---------|------|------|
| **IronPython 2.7** | Direct .NET interfaces, auto-transaction | Python 2.7 (obsolete 2010), no modern packages |
| **IronPython 3.4** | Newer syntax | Still incompatible with CPython ecosystem, no dependency resolver |
| **CPython 3.12** | Full modern Python | No automatic dependency resolver, reload engine bugs, state pollution |

### RevitDevTool

| Version | Pros | Cons |
|---------|------|------|
| **CPython 3.13** | Modern Python, full ecosystem | Needs Python.NET bridge (managed) |

**Reality:** pyRevit forces choosing between:
1. Legacy Python 2.7 with no packages
2. Modern Python with broken reload
3. IronPython with incompatible ecosystem

RevitDevTool: Just CPython 3.x. It works.

---

## Dependency Management Comparison

### pyRevit IronPython (2.7 / 3.4)

**Pros:**
- No dependencies needed (Revit APIs built-in)

**Cons:**
- Can't use pandas, numpy, sklearn
- Limited to 2010-era packages only
- No dependency resolver at all

### pyRevit CPython (3.12)

**Pros:**
- Modern Python (3.12)
- Can theoretically use any package

**Cons:**
- **No automatic dependency resolver**
  - Users must manually `pip install` before running
  - No version conflict resolution
  - Packages must be pre-installed globally
- **Reload engine breaks**
  - Module cache not cleared between runs
  - Previous state contaminates next execution
  - Circular import issues on reload
  - Requires manual sys.modules cleanup or script isolation
- **Requires infrastructure**
  - Virtual environment setup
  - Manual pip install
  - User dependency management

### RevitDevTool CPython (3.13)

**Pros:**
- **PEP 723 inline declarations**
  - Per-script, no external files
  - Auto-installs on first run
- **UV dependency resolver**
  - Handles version conflicts automatically
  - Fast SAT solver
  - Reproducible versions
- **Clean isolation**
  - Module cache cleared automatically
  - No state pollution between runs
  - Module reload works correctly
- **Zero friction**
  - User declares dependencies in script
  - System handles installation
  - No environment setup

**Example:**

```python
# /// script
# dependencies = ["pandas==1.5.3", "numpy>=1.24"]
# ///

import pandas as pd  # Auto-installed, no user action needed
```

---

## Why pyRevit CPython is Problematic

### Reload Engine Bug

```python
# Script A:
import shared_lib
shared_lib.MODE = "A"

# Script B (pyRevit CPython):
import shared_lib
print(shared_lib.MODE)  # Still "A" from Script A!
                        # Module cache not cleared
```

Workarounds:
- Manual `sys.modules` cleanup
- Module isolation patterns
- Script composition

RevitDevTool: Automatic (Reset.py clears cache before each run)

### No Dependency Resolver

pyRevit: `pip install pandas scikit-learn` works, but:
- User must know what to install beforehand
- Version conflicts? Manual resolution
- Missing dependency? Script fails

RevitDevTool: UV solver handles it automatically

```
pyRevit: "pip install package-a package-b"
         ❌ Conflicts? Version mismatch? User's problem

RevitDevTool: # dependencies = ["package-a", "package-b"]
              ✅ Automatically resolved, conflicts handled
```

---

## Architecture Comparison

### pyRevit

```
Revit
  ├─ pyRevit Ribbon (menu system)
  ├─ Script browser (folder tree)
  ├─ IronPython 2.7 engine
  ├─ OR: CPython 3.12 (experimental, buggy)
  └─ Virtual environment (user managed)
```

**Overhead:**
- Ribbon UI (WPF rendering)
- Menu system
- Script discovery UI
- Multiple Python runtime support

### RevitDevTool

```
Revit
  ├─ CodeExecute panel (simple execution UI)
  ├─ Python discovery (lightweight)
  └─ CPython 3.13 engine (one choice, optimized)
```

**Streamlined:**
- Removed ribbon UI complexity
- Focus: code execution only
- Single, stable Python version
- Fast startup

---

## When to Use What

### Use pyRevit IronPython (2.7) if:
- ✅ Need direct interface implementation (already works)
- ✅ Existing pyRevit add-ins (don't rewrite)
- ✅ Can't use external packages (ok with Revit API only)

### Use pyRevit CPython (3.12) if:
- ⚠️ Want modern Python **and** accept reload bugs
- ⚠️ Willing to manually manage dependencies
- ⚠️ Don't mind manual sys.modules cleanup workarounds

### Use RevitDevTool if:
- ✅ Want modern Python 3.13
- ✅ Need pandas, numpy, scikit-learn
- ✅ Want automatic dependency management
- ✅ Want clean reload (no state pollution)
- ✅ Prefer zero infrastructure setup
- ✅ Building new projects

---

## Real-World Scenario

**Task:** Analyze walls using pandas, export to CSV

### pyRevit IronPython:
```python
# Can't use pandas in Python 2.7 ❌
# Must use Revit API to manipulate data
# No standard data analysis tools
```

### pyRevit CPython:
```python
# 1. User manually: pip install pandas
# 2. Create virtual environment (user's job)
# 3. Write script
# 4. Run script
# 5. Hit reload bug? Fix sys.modules manually
import pandas as pd
df = pd.DataFrame(...)
```

### RevitDevTool:
```python
# /// script
# dependencies = ["pandas==1.5.3"]
# ///

# Click execute
# System auto-installs pandas if needed
# Clean reload guaranteed
import pandas as pd
df = pd.DataFrame(...)
```

---

## Migration: pyRevit → RevitDevTool

### What Changes (Minimal)

```python
# pyRevit
from pyrevit import revit
doc = revit.active_document

# RevitDevTool
doc = __revit__.ActiveUIDocument.Document
```

### What Stays the Same

- Revit API usage (`DB.Wall`, `FilteredElementCollector`, etc.)
- Script structure and logic
- External packages (if using CPython)

### File Renaming

```
pyrevit_script.py       → script_name.script.py
pyrevit_button.py       → (CodeExecute doesn't use buttons)
requirements.txt        → # /// script ... dependencies = [...] /// block
```

---

**Summary:**
- **pyRevit:** Multiple Python versions, each with tradeoffs
- **RevitDevTool:** One modern Python version, designed for code execution
- **For new projects:** RevitDevTool (simpler, modern, zero friction)
| **Dependency resolution** | CDCL SAT solver (UV) | Simple (pip) |
| **Isolation** | Per-script | Global environment |
| **Installation UI** | Modal progress dialog | Manual `pip install` |
| **Version pinning** | Built-in | User responsibility |

**Workflow comparison:**

**RevitDevTool:**
```python
# /// script
# dependencies = ["pandas==1.5.3"]
# ///

import pandas as pd  # Auto-installed on first run
```

**pyRevit:**
```
# 1. Create requirements.txt
pandas==1.5.3

# 2. Run: pip install -r requirements.txt (manually)

# Then in script:
import pandas as pd
```

**Advantage:** RevitDevTool (zero friction, per-script declarations)

---

### 3. Revit API Access

**Both have excellent Revit integration:**

**RevitDevTool:**
```python
# Injected globally
uiapp = __revit__  # UIApplication
uidoc = uiapp.ActiveUIDocument
doc = uidoc.Document

from Autodesk.Revit import DB
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()
```

**pyRevit:**
```python
# pyRevit also supports __revit__ (both approaches work)
uiapp = __revit__  # UIApplication
doc = __revit__.ActiveUIDocument.Document

# OR use pyRevit helpers
from pyrevit import revit
doc = revit.doc  # Document
uiapp = revit.host_app  # UIApplication

from Autodesk.Revit import DB
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()
```

**Verdict:** Tie (both support `__revit__` and have helper libraries)

---

### 4. UI Frameworks

| Feature | RevitDevTool | pyRevit |
|---------|--------------|---------|
| **WindowsForms** | ✅ Supported | ✅ Supported |
| **WPF** | ⚠️ Partial (no XAML binding) | ✅ Full XAML support |
| **WebView2** | ✅ Yes (Revit 2024+) | ⚠️ User setup required |
| **Modern Web Stack** | ✅ Built-in (HTML/CSS/JS) | ⚠️ Manual setup |
| **Charts/Graphs** | Plotly, Chart.js, D3.js | WPF controls + manual web setup |

**Key difference:** RevitDevTool focuses on modern web stack (WebView2 + Python ecosystem), pyRevit focuses on WPF + .NET ecosystem.

**Example: Dashboard with charts**

**RevitDevTool (Modern: WebView2 + Python):**
```python
# /// script
# dependencies = ["plotly==5.18.0"]
# ///

import plotly.graph_objects as go
from visualization import show_chart

# Python analysis
data = analyze_walls(doc)

# Create chart with Python library
fig = go.Figure(data=[go.Bar(x=data.keys(), y=data.values())])

# Show in WebView2 (Revit 2024+)
show_chart(fig)
```

**pyRevit (Traditional: WPF + .NET):**
```python
# IronPython with WPF
from System.Windows import Window
from System.Windows.Controls import Grid
# Manual XAML setup, .NET charting libraries
# More setup code required
```

**Verdict:** RevitDevTool better for modern web-based UI (AI-ready, Python ecosystem). pyRevit better for traditional WPF desktop apps.

---
</WindowsFormsHost>
```

**Verdict:** RevitDevTool (modern web easier for complex UI)

---

### 5. Developer Experience

| Feature | RevitDevTool | pyRevit |
|---------|--------------|---------|
| **Stack** | Modern (Python 3.13, WebView2) | Legacy (IronPython 2.7, WPF) |
| **AI/LLM Support** | ✅ Excellent (modern Python, Copilot works) | ⚠️ Limited (IronPython not well-known) |
| **IDE support** | Full (Python IntelliSense, type stubs) | Limited (IronPython stubs outdated) |
| **Testing** | Modern tooling (pytest, mock data) | Custom pyRevit testing |
| **Documentation** | Growing | Extensive |
| **Community** | Growing | Large & mature |

**Key advantage - RevitDevTool:** Designed for modern AI-driven development workflow. LLMs (ChatGPT, Copilot) understand Python 3.x ecosystem well, making code generation and debugging faster.

**Debugging:**

Both use traditional `print()` debugging:

**RevitDevTool:**
```python
print("Debug:", walls)  # → Trace panel
# Standard Python traceback on errors
```

**pyRevit:**
```python
print("Debug:", walls)  # → pyRevit output window
# Has UI debugger via pdb (advantage for pyRevit)
```

**Note:** pyRevit has built-in UI debugger support via `pdb` module (advantage), but RevitDevTool focuses on modern tooling and can separate logic for testing with mock data.

**Testing approach:**

**RevitDevTool:** Separate testable logic from Revit-specific code
```python
# logic.py (testable with mock data)
def calculate_wall_areas(walls):
    return [w.Area for w in walls]

# test_logic.py
def test_calculate_areas():
    mock_walls = [MockWall(area=10), MockWall(area=20)]
    result = calculate_wall_areas(mock_walls)
    assert result == [10, 20]
```

**Verdict:** RevitDevTool for AI-driven modern stack, pyRevit for traditional desktop development.

---

### 6. Script Lifecycle

| Feature | RevitDevTool | pyRevit |
|---------|--------------|---------|
| **Discovery** | Automatic (*script.py pattern) | Custom button configuration |
| **Hot reload** | Auto on file change | Manual refresh |
| **Module caching** | Cleared per-execution | Persistent (cross-script) |
| **State isolation** | Excellent (automatic) | Poor (manual clear needed) |
| **Cache clearing** | Automatic | Manual (config: `engine: clean` in yaml, IronPython only) |

**State isolation example:**

**RevitDevTool (clean each run - automatic):**
```python
# Script A
import my_constants
my_constants.MODE = "A"

# Script B (module cache cleared automatically)
import my_constants
print(my_constants.MODE)  # Fresh import, no pollution from Script A
```

**pyRevit (persistent state):**
```python
# Script A
import my_constants
my_constants.MODE = "A"  # Modified in memory

# Script B (module still in sys.modules!)
import my_constants
print(my_constants.MODE)  # Still "A" from Script A (STALE!)

# Fix: Add to config.yaml
# engine:
#   clean: true  # Only works for IronPython
```

**Verdict:** RevitDevTool (automatic clean cache)

---
# Script B (module still in sys.modules from previous run!)
import my_constants
print(my_constants.my_constant)  # Output: "value_A" (STALE!)
```

**Verdict:** RevitDevTool (automatic cache management)

---

### 7. Performance

| Aspect | RevitDevTool | pyRevit |
|--------|--------------|---------|
| **Startup time** | Faster (minimal overhead) | Slower (full framework load) |
| **Standard libraries** | ✅ Python ecosystem (pandas, numpy) | ❌ Limited (IronPython only) |
| **Element operations** | Standard CPython performance | Standard IronPython performance |

**Verdict:** RevitDevTool significantly faster startup time for development iteration.

---

## When to Migrate?

### Migrate if:
- ✅ Need pandas/numpy/scikit-learn
- ✅ Building modern UI (charts, dashboards)
- ✅ Want better error messages and debugging
- ✅ Team knows Python 3 better than IronPython
- ✅ New project (not maintaining existing scripts)

### Keep pyRevit if:
- ❌ Heavy investment in pyRevit scripts
- ❌ Large community scripts to share
- ❌ Need IronPython-specific features
- ❌ Team prefers WPF over web UI

---

## Side-by-Side Code Examples

### Example 1: Collect & Filter Elements

**pyRevit:**
```python
from pyrevit import revit
from Autodesk.Revit import DB

doc = revit.doc

# Get all walls
collector = DB.FilteredElementCollector(doc)
walls = [e for e in collector.OfClass(DB.Wall).ToElements()]

# Filter by level
level_name = "Level 1"
level_walls = [w for w in walls if w.LevelName == level_name]

print(f"Found {len(level_walls)} walls on {level_name}")
```

**RevitDevTool:**
```python
# /// script
# dependencies = []
# ///

from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document

# Get all walls
collector = DB.FilteredElementCollector(doc)
walls = [e for e in collector.OfClass(DB.Wall).ToElements()]

# Filter by level
level_name = "Level 1"
level_walls = [w for w in walls if w.LevelName == level_name]

print(f"Found {len(level_walls)} walls on {level_name}")
```

**Difference:** Minimal! Just use `__revit__` instead of `revit.host_app`

### Example 2: Data Analysis (With pandas)

**pyRevit:**
```python
# Doesn't work well - pandas not supported in IronPython!
# Users must create workarounds
```

**RevitDevTool:**
```python
# /// script
# dependencies = ["pandas==1.5.3"]
# ///

import pandas as pd
from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()

# Use pandas - works perfectly!
data = [
    {"Name": w.Name, "Level": w.LevelName, "Type": w.WallType.Name}
    for w in walls
]

df = pd.DataFrame(data)
print(df.groupby("Level").size())
```

**Verdict:** RevitDevTool enables data science workflows

---

## Summary

**Choose RevitDevTool if:**
- Modern Python ecosystem (pandas, numpy, sklearn)
- Data analysis + visualization
- Web-based UI preferred
- New script development

**Keep pyRevit if:**
- Legacy scripts to maintain
- Established community scripts
- WPF UI preferred
- IronPython-specific features needed

**Both are good.** RevitDevTool is the better **new default** for most projects.

---

## Next Steps

- See **[Python Ecosystems](CodeExecute-PythonEcosystems.md)** for PEP 723 dependency management
- See **[Python Dashboard Example](Examples-Dashboard.md)** for modern UI patterns with WebView2
- See **[Data Analysis Example](Examples-DataAnalysis.md)** for Polars analytics

---

**Related Resources:**
- [pyRevit GitHub](https://github.com/pyrevitlabs/pyrevit)
- [Python 3 Language Reference](https://docs.python.org/3/)
- [pandas Documentation](https://pandas.pydata.org/)
