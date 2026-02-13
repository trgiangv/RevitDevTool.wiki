# 51: Python Ecosystems - IronPython vs CPython for Revit

**Complete comparison:** All Python runtimes available for Revit development

---

## All Python Options for Revit

| Option                              | Source                              | Python Version | Runtime              | Status                                                    |
| ----------------------------------- | ----------------------------------- | -------------- | -------------------- | --------------------------------------------------------- |
| **IronPython 2.7**            | pyRevit (default), Dynamo (package) | 2.7            | IronPython           | Legacy (no longer maintained)                             |
| **IronPython 3.x**            | pyRevit (option), Dynamo (package)  | 3.4+           | IronPython           | Active but weak                                           |
| **CPython 3.12**              | pyRevit (experimental)              | 3.12           | CPython              | Experimental (reload issues)                              |
| **CPython 3.9**               | Dynamo (default, 2022+)             | 3.9            | CPython              | Active (ships pandas, numpy, matplotlib, scipy, openpyxl) |
| **CPython 3.11 + PythonNet3** | Dynamo (package, 2025+)             | 3.11           | PythonNet3           | Active (solves .NET interface issues)                     |
| **CPython 3.13 + PythonNet3** | **RevitDevTool**              | **3.13** | **PythonNet3** | **Active (auto-dependency resolver)**               |

---

## The Problem: Why Multiple Versions?

Revit Python development is fragmented because:

1. **IronPython 2.7** (Legacy)

   - No longer actively maintained
   - Python 2 syntax (end-of-life 2020)
   - Still default in pyRevit, available in Dynamo via package
   - Direct .NET access but obsolete language
2. **IronPython 3.x** (Active but weak)

   - Actively maintained but not strong development
   - Available in pyRevit and Dynamo via package
   - Still incompatible with CPython ecosystem
3. **CPython with .NET Integration Issues**

   - Dynamo CPython 3.9: Faces .NET Interface and Extension method limitations
   - pyRevit CPython: Experimental, reload engine broken
   - RevitDevTool: Uses PythonNet3 (same interface limitations as Dynamo 3.9)
4. **PythonNet3 Solutions**

   - Dynamo 2025+ via package: Solves interface/extension method issues
   - RevitDevTool: Uses PythonNet3 but has interface limitations, focuses on auto-dependency resolution

Each has different tradeoffs. No perfect solution exists yet.

---

## IronPython 2.7 (Legacy)

### pyRevit Default Engine

**Architecture:**

```
pyRevit + IronPython 2.7 engine (default)
  ├─ Python 2.7 runtime (legacy, unmaintained)
  ├─ Direct CLR/.NET binding
  ├─ No longer actively maintained
  └─ Still default for backward compatibility
```

**Status:** Legacy, no longer maintained

**Pros:**

- ✅ Direct .NET interface implementation (no PythonNet)
- ✅ Built-in to pyRevit (no setup)
- ✅ Stable (no breaking changes)

**Cons:**

- ❌ Python 2.7 is obsolete (end-of-life 2020)
- ❌ No longer maintained
- ❌ No modern syntax (no async/await, type hints, f-strings)
- ❌ Can't use modern packages (pandas, numpy, etc.)
- ❌ No dependency management

**Example:**

```python
# pyRevit IronPython 2.7
from Autodesk.Revit import DB

doc = __revit__.ActiveDocument
walls = [el for el in DB.FilteredElementCollector(doc)
         .OfClass(DB.Wall).ToElements()]

for wall in walls:
    wall.Pinned = True
```

**Who should use it:**

- Legacy pyRevit projects
- When modernizing would break compatibility
- For basic Revit API access (no external packages)

---

## IronPython 3.x (Active but Weak)

### pyRevit Optional Engine

**Architecture:**

```
pyRevit + IronPython 3.x engine (optional)
  ├─ Python 3.4+ runtime
  ├─ Direct CLR/.NET binding
  ├─ Actively maintained but slow development
  └─ Available via pyRevit engine selector
```

**Status:** Active maintenance but not strong

**Pros:**

- ✅ Modern Python 3 syntax
- ✅ Type hints available
- ✅ F-strings available
- ✅ Direct .NET interface implementation

**Cons:**

- ❌ Still NOT CPython (incompatible with ecosystem)
- ❌ Can't use CPython packages (pandas, numpy, etc.)
- ❌ Slow development (not many updates)
- ❌ Limited community support
- ❌ Not recommended for new projects

**Also available in Dynamo via package**

---

## Dynamo CPython 3.9 (Revit 2022+)

### Default Dynamo Python Engine

**Architecture:**

```
Dynamo + CPython 3.9 (default from Revit 2022)
  ├─ CPython 3.9 runtime
  ├─ Pre-shipped packages: pandas, numpy, matplotlib, scipy, openpyxl
  ├─ Manual venv setup for additional packages
  └─ .NET integration issues (Interface, Extension methods)
```

**Status:** Active, default in Dynamo

**Pre-shipped packages:**

- pandas
- numpy
- matplotlib
- scipy
- openpyxl

**Pros:**

- ✅ Modern Python 3.9
- ✅ Ships with popular data science packages
- ✅ Visual programming + Python hybrid
- ✅ Built-in Revit integration

**Cons:**

- ❌ **.NET Interface implementation not supported**
- ❌ **.NET Extension methods not accessible**
- ❌ Manual venv setup required for new packages
- ❌ Visual graph overhead for pure code tasks
- ❌ Dependency management clunky

**Limitations:**

```python
# Dynamo CPython 3.9 limitations
from Autodesk.Revit.DB import IExternalCommand

# ❌ Cannot implement .NET interfaces
class MyCommand(IExternalCommand):  # Fails!
    def Execute(self, commandData, message, elements):
        pass

# ❌ Cannot use .NET extension methods
elements = collector.ToElements()  # Extension method - fails!
```

**Who should use it:**

- Visual programming preference
- Using pre-shipped packages (pandas, numpy, etc.)
- Don't need .NET interface implementation
- Accepting limitations

---

## Dynamo CPython 3.11 + PythonNet3 (Revit 2025+)

### Via Dynamo Package

**Architecture:**

```
Dynamo + PythonNet3 + CPython 3.11 (via package, Revit 2025+)
  ├─ CPython 3.11 runtime
  ├─ PythonNet3 for .NET integration
  ├─ Solves Interface and Extension method issues
  └─ Available via Dynamo package manager
```

**Status:** Active, solves .NET integration issues

**Pros:**

- ✅ Modern Python 3.11
- ✅ **Solves .NET Interface implementation**
- ✅ **Solves .NET Extension method access**
- ✅ PythonNet3 bridge for full .NET interop
- ✅ Visual + code hybrid

**Cons:**

- ⚠️ Requires Revit 2025+
- ⚠️ Package installation required (not default)
- ❌ Still has visual graph overhead
- ❌ Manual dependency management

**Example:**

```python
# Dynamo PythonNet3 3.11
from Autodesk.Revit.DB import IExternalCommand

# ✅ Now can implement .NET interfaces
class MyCommand(IExternalCommand):
    def Execute(self, commandData, message, elements):
        return Result.Succeeded

# ✅ Extension methods work
elements = collector.ToElements()  # Works!
```

**Who should use it:**

- Revit 2025+ users
- Need .NET interface/extension method support
- Visual programming preference
- Willing to install package

---

## pyRevit CPython 3.12 (Experimental)

### Experimental Engine

**Architecture:**

```
pyRevit + CPython 3.12 (experimental)
  ├─ CPython 3.12 runtime
  ├─ Reload engine broken
  ├─ Manual dependency management
  └─ Not recommended for production
```

**Status:** Experimental, unstable

**Cons:**

- ❌ Reload engine broken (module cache issues)
- ❌ Manual dependency management (venv + pip)
- ❌ Not recommended for production
- ⚠️ Experimental status

**Who should use it:**

- Testing/experimentation only
- Not for production workflows

---

## RevitDevTool CPython 3.13 + PythonNet3

**Architecture:**

```
RevitDevTool + PythonNet3 + CPython 3.13
  ├─ Latest Python 3.13
  ├─ PythonNet3 for .NET integration
  ├─ Automatic dependency resolution (UV)
  ├─ Dependencies NOT pre-shipped (resolved on-demand)
  └─ Per-script module isolation
```

**Status:** Active, auto-dependency resolver

**Pros:**

- ✅ Latest Python (3.13)
- ✅ **Automatic dependency resolution (UV solver)**
  - PEP 723 inline declarations
  - No manual pip install
  - Conflict detection & resolution
- ✅ Clean reload (per-script isolation)
- ✅ Modern syntax (match, walrus, type hints, etc.)
- ✅ Full ecosystem access

**Cons:**

- ⚠️ **Same .NET limitations as Dynamo CPython 3.9**
  - ❌ Cannot implement .NET interfaces
  - ❌ Cannot use .NET extension methods
  - This is a PythonNet limitation, not RevitDevTool-specific
- ⚠️ Dependencies NOT pre-shipped
  - Resolved on first run (requires internet/network)
  - Different from Dynamo (ships pandas, numpy, etc.)

**Limitations:**

```python
# RevitDevTool PythonNet3 limitations (same as Dynamo CPython 3.9)
from Autodesk.Revit.DB import IExternalCommand

# ❌ Cannot implement .NET interfaces
class MyCommand(IExternalCommand):  # Fails!
    def Execute(self, commandData, message, elements):
        pass

# ❌ Cannot use .NET extension methods
elements = collector.ToElements()  # Extension method - fails!
```

**Example (auto-dependency):**

```python
# /// script
# dependencies = [
#     "pandas==2.1.0",
#     "numpy>=1.24",
# ]
# ///

import pandas as pd
import numpy as np
from Autodesk.Revit import DB

# Dependencies auto-installed by UV resolver
# No manual setup required

doc = __revit__.ActiveUIDocument.Document
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall)

data = {"Name": [], "Area": []}
for wall in walls:
    data["Name"].append(wall.Name)
    data["Area"].append(wall.get_Parameter(DB.BuiltInParameter.HOST_AREA_COMPUTED).AsDouble())

df = pd.DataFrame(data)
print(df.groupby("Level").size())
```

**Who should use it:**

- Need automatic dependency management
- Accepting .NET interface/extension method limitations
- Don't need pre-shipped packages
- Prefer on-demand package resolution
- Fast development iteration

---

## Side-by-Side Comparison

| Feature                            | IP 2.7     | IP 3.x        | pyRevit CP   | Dynamo CP (2022+)                               | Dynamo PythonNet3 (2025+) | RevitDevTool PythonNet3 |
| ---------------------------------- | ---------- | ------------- | ------------ | ----------------------------------------------- | ------------------------- | ----------------------- |
| **Python Version**           | 2.7        | 3.4+          | 3.12         | 3.9                                             | 3.11                      | 3.13                    |
| **Runtime**                  | IronPython | IronPython    | CPython      | CPython + PythonNet                             | CPython + PythonNet3      | CPython + PythonNet3    |
| **Status**                   | Legacy     | Active (weak) | Experimental | Active                                          | Active                    | Active                  |
| **Can use pandas**           | ❌         | ❌            | ✅           | ✅ (pre-shipped)                                | ✅                        | ✅ (auto-resolved)      |
| **Pre-shipped packages**     | ❌         | ❌            | ❌           | ✅ (pandas, numpy, matplotlib, scipy, openpyxl) | ❌                        | ❌                      |
| **.NET Interface implement** | ✅         | ✅            | ⚠️         | ❌                                              | ✅                        | ❌                      |
| **.NET Extension methods**   | ✅         | ✅            | ⚠️         | ❌                                              | ✅                        | ❌                      |
| **Auto-dependencies**        | ❌         | ❌            | ❌           | ⚠️ Manual                                     | ⚠️ Manual               | ✅ UV                   |
| **Module isolation**         | ✅         | ✅            | ❌           | ❌                                              | ❌                        | ✅                      |
| **Reload works**             | ✅         | ✅            | ❌           | ❌                                              | ⚠️                      | ✅                      |
| **Setup required**           | None       | None          | Venv+pip     | None (default)                                  | Package install           | None                    |
| **Modern syntax**            | ❌         | ⚠️          | ✅           | ✅                                              | ✅                        | ✅                      |

**Key differences:**

- **Dynamo 2022+**: Ships with pandas/numpy/etc but **cannot** implement .NET interfaces or use extension methods
- **Dynamo 2025+ PythonNet3**: Solves interface/extension issues but requires package install
- **RevitDevTool**: Auto-dependency but **same interface/extension limitations** as Dynamo 2022+

---

## Decision Tree

### I want to use modern Python with packages

**Option 1:** RevitDevTool (Recommended)

- Pro: Auto-dependencies, clean isolation, Python 3.13
- Con: None (designed for this)

**Option 2:** pyRevit CPython

- Pro: Same goal, established project
- Con: Manual dependencies, reload bugs, experimental

**Option 3:** Dynamo

- Pro: Visual + code hybrid
- Con: Graph overhead, clunky dependencies

### I'm maintaining a legacy pyRevit script

**Option 1:** Keep IronPython 2.7

- Pro: Works as-is, no changes needed
- Con: Python 2 limitations

**Option 2:** Migrate to RevitDevTool

- Pro: Modernize, no more Python 2
- Con: Rewrite script

**Option 3:** Upgrade to IronPython 3.4

- Pro: Python 3 syntax
- Con: IronPython is dead, still no packages

### I need a visual interface

**Option:** Dynamo

- Pro: Built-in visualization
- Con: Graph overhead, not code-focused

### I need professional, stable Python environment

**Option:** RevitDevTool

- Pro: Latest Python, automatic dependency management, clean isolation
- Con: Requires understanding of script format

---

## The Ecosystem Problem

### Current State (Fragmented)

```
IronPython 2.7 (pyRevit)
  ├─ Old Python (2010)
  ├─ Can't use modern packages
  └─ Direct .NET access ✅

IronPython 3.4 (pyRevit / RevitPythonShell)
  ├─ Legacy tool
  ├─ Still incompatible with CPython
  └─ Limited maintenance

CPython 3.12 (pyRevit experimental)
  ├─ Modern Python
  ├─ Reload engine broken ❌
  ├─ No auto-dependencies
  └─ Unstable

CPython 3.9 (Dynamo 2022+)
  ├─ Visual programming (overhead)
  ├─ Reload issues
  ├─ Dependencies clunky
  └─ Not code-centric

CPython 3.11 (Dynamo 2025+)
  ├─ PythonNet3
  ├─ Visual programming (overhead)
  ├─ Reload issues
  ├─ Dependencies clunky
  └─ Not code-centric

RevitDevTool (new approach)
  ├─ Python 3.13
  ├─ Auto-dependencies ✅
  ├─ Clean isolation ✅
  ├─ Zero setup ✅
  └─ Focused execution ✅
```

### What RevitDevTool Solves

1. **IronPython fragmentation** → Single modern Python
2. **Reload bugs** → Automatic per-script isolation
3. **Dependency chaos** → Automatic UV resolver
4. **Setup overhead** → Zero infrastructure
5. **Development friction** → Click-to-execute

---

## Migration Paths

### From IronPython 2.7 → RevitDevTool

```python
# IronPython 2.7 (pyRevit)
from Autodesk.Revit import DB

@Transaction("Modify")
def modify_walls():
    doc = __revit__.ActiveDocument
    walls = [el for el in DB.FilteredElementCollector(doc)
             .OfClass(DB.Wall).ToElements()]
    for wall in walls:
        wall.Pinned = True
modify_walls()
```

```python
# RevitDevTool (CPython 3.13)
# /// script
# dependencies = []
# ///

from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()

for wall in walls:
    wall.Pinned = True

print(f"Pinned {len(walls)} walls")
```

**Changes:**

- Remove `@Transaction` (handled by framework)
- Use `__revit__` instead of `__revit__.ActiveDocument`
- Add PEP 723 block for dependencies
- Script format instead of function

### From pyRevit CPython → RevitDevTool

```python
# pyRevit (manual dependency setup)
# Must: pip install pandas numpy

import pandas as pd
from Autodesk.Revit import DB

doc = __revit__.doc
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()

data = [{"Name": w.Name, "Level": w.LevelName} for w in walls]
df = pd.DataFrame(data)
print(df.groupby("Level").size())
```

```python
# RevitDevTool (automatic dependencies)
# /// script
# dependencies = ["pandas==1.5.3", "numpy>=1.24"]
# ///

import pandas as pd
from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()

data = [{"Name": w.Name, "Level": w.LevelName} for w in walls]
df = pd.DataFrame(data)
print(df.groupby("Level").size())
```

**Changes:**

- Add PEP 723 block (auto-installs)
- Remove manual `pip install` steps
- Reload now works without workarounds

---

## Conclusion

| Use Case                      | Best Choice           |
| ----------------------------- | --------------------- |
| **New project**         | RevitDevTool          |
| **Data analysis**       | RevitDevTool          |
| **Quick scripts**       | RevitDevTool          |
| **Python 3 + packages** | RevitDevTool          |
| **Legacy IP 2.7**       | Keep as-is or migrate |
| **Visual programming**  | Dynamo                |
| **Production add-in**   | RevitAddinManager     |

**For most modern Python workflows in Revit:**
→ **Use RevitDevTool**

---

## See Also

- [vs-pyrevit.md](vs-pyrevit.md) - pyRevit detailed comparison
- [vs-revitaddinmanager.md](vs-revitaddinmanager.md) - Add-in development comparison
- [47-uv-resolver.md](47-uv-resolver.md) - Automatic dependency resolution
- [python-runtime.md](python-runtime.md) - Python execution mechanics
