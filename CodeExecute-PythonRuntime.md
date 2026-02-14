# 40: Python Execution Mechanism - How RevitDevTool Works

Complete guide to how RevitDevTool executes Python scripts with automatic dependency management.

![Python Dependency Resolve](images/RevitDevTool_PythonDependencyResolve.gif)

---

## Overview: The Complete Flow

```
Write script → Declare dependencies → Click Execute
    ↓
1. Parse PEP 723 block (dependency declaration)
2. Check with UV (what needs installing?)
3. Install if needed (automatic, with progress)
4. Create Python scope (inject __revit__, __file__, __root__)
5. Setup environment (Revit API, output redirection)
6. Execute script
7. Cleanup (clear module cache for next run)
```

**Key advantage:** User just declares dependencies in script. System handles everything else automatically.

---

## Part 1: Declaring Dependencies (PEP 723)

### Format

Declare dependencies directly in your Python script:

```python
# /// script
# dependencies = [
#     "pandas==1.5.3",
#     "numpy>=1.24",
# ]
# ///

import pandas as pd
import numpy as np

# Your code here
```

### Rules

- Block must be in **first 50 lines** of file
- Start with `# /// script`
- End with `# ///`
- Inside: `dependencies = [...]` with quoted package names
- Empty array if no packages: `dependencies = []`

### Version Specifiers

| Pattern | Example | Meaning |
|---------|---------|---------|
| `==` | `pandas==1.5.3` | Exact version |
| `>=` | `numpy>=1.24` | Version 1.24 or later |
| `>` | `matplotlib>3.0` | Greater than 3.0 |
| `<` | `torch<2.0` | Less than 2.0 |
| `~=` | `scipy~=1.9.0` | 1.9.x series |
| `!=` | `scikit-learn!=0.24` | Any except 0.24 |

Combine constraints: `"pandas>=1.5,<2.0"`

### Examples

**No dependencies (Revit API only):**
```python
# /// script
# dependencies = []
# ///

from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()
print(f"Found {len(walls)} walls")
```

**With packages:**
```python
# /// script
# dependencies = [
#     "pandas==1.5.3",
#     "numpy>=1.24",
#     "scikit-learn~=1.3.0",
# ]
# ///

import pandas as pd
from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document
walls = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()

data = [{"Name": w.Name, "Level": w.LevelName} for w in walls]
df = pd.DataFrame(data)
print(df.groupby("Level").size())
```

---

## Part 2: Dependency Resolution (UV Resolver)

### Why UV Instead of pip?

RevitDevTool uses **UV** as the dependency resolver backend.

**Speed:**
- UV is **10-15x faster** than pip
- Uses CDCL SAT solver (intelligent resolution)
- pip uses greedy algorithm (can fail)

**Safety:**
- Detects version conflicts before installation
- Guarantees all packages are compatible
- pip can silently install incompatible versions

### How UV Resolves Dependencies

```
User declares: ["pandas==1.5.3", "numpy>=1.24"]
    ↓
UV reads package metadata from PyPI
    ↓
SAT solver checks all combinations:
  ├─ pandas 1.5.3 requires: numpy, python-dateutil, pytz
  ├─ numpy >=1.24 compatible with pandas? ✓
  ├─ python-dateutil compatible? ✓
  └─ All packages compatible? ✓
    ↓
Result: Install exact versions
  ├─ pandas 1.5.3
  ├─ numpy 1.24.0
  ├─ python-dateutil 2.8.2
  ├─ pytz 2023.3
  └─ six 1.16.0
```

### UV vs pip Example

**Scenario:** Installing packages with conflicting dependencies

**With pip (greedy):**
```
pip install package-a==1.0
  → Installs conflicting-lib 2.5 ✓

pip install package-b==1.0
  → Needs conflicting-lib <2.0
  → ❌ CONFLICT (silent failure or broken install)
```

**With UV (SAT solver):**
```
uv pip install package-a==1.0 package-b==1.0
  → Analyzes all dependencies
  → Detects conflict immediately
  → ❌ STOPS with clear error message
  → User fixes conflict before install
```

### UV Speed Reference

For specific benchmarks, see:
- [UV official benchmarks](https://github.com/astral-sh/uv#benchmarks) - Shows 10-100x faster than pip
- [UV blog post](https://astral.sh/blog/uv) - Detailed performance analysis

Speed varies by network connection and package size. UV is consistently faster due to:
- Parallel downloads
- Better caching
- Optimized resolution algorithm

---

## Part 3: The Complete Dependency Workflow

### 7 Phases

```
1. Discovery
   └─ Find all *.script.py files in folder

2. Parse Metadata
   └─ Extract PEP 723 block → Get dependency list

3. Check Environment
   └─ UV dry-run: What's already installed?

4. Resolve
   └─ UV SAT solver: Calculate exact versions needed

5. Install (if needed)
   └─ Show modal dialog → UV installs packages
   └─ Skip if all present

6. Execute
   └─ Create Python scope → Inject variables → Run script

7. Output
   └─ Capture print() → Display in Trace panel
```

### Phase 2: Parse Metadata (PEP 723)

```python
# Script file content
"""
# /// script
# dependencies = [
#     "pandas==1.5.3",
#     "numpy>=1.24",
# ]
# ///
"""

# Parser extracts:
dependencies = ["pandas==1.5.3", "numpy>=1.24"]
```

**Implementation:**
- Reads first 50 lines
- Finds `# /// script` ... `# ///` block
- Parses TOML array inside
- Validates version specifiers

### Phase 3: Check Environment

UV dry-run checks what's installed:

```bash
uv pip install pandas==1.5.3 numpy>=1.24 --dry-run
```

**Output:**
```
Would install:
  - pandas==1.5.3 (already satisfied)
  - numpy==1.24.0 (not installed)
  
Dependencies to install: numpy==1.24.0
```

### Phase 4: Resolve Dependencies

UV's SAT solver calculates all transitive dependencies:

```
numpy>=1.24 specified
    ↓
numpy 1.24.0 selected (latest matching)
    ↓
No additional dependencies
    ↓
Resolution complete
```

For complex packages:
```
pandas==1.5.3 specified
    ↓
pandas requires: numpy, python-dateutil, pytz
    ↓
SAT solver finds compatible versions:
  ├─ numpy 1.23.5 (compatible with pandas)
  ├─ python-dateutil 2.8.2
  ├─ pytz 2023.3
  └─ six 1.16.0 (transitive dependency)
    ↓
All versions guaranteed compatible
```

### Phase 5: Install

**If packages needed:**
```
Show modal dialog:
  "Installing Dependencies"
  Progress bar (UV reports progress)
  
UV command:
  uv pip install <packages> --python C:\path\to\python.exe
  
Installation completes
  → Dialog closes
  → Execution continues
```

**If all present:**
```
Dry-run shows all satisfied
  → Skip installation
  → Continue directly to execution
```

### Phase 6: Execute

```
1. Create Python scope (isolated environment)
2. Inject global variables:
   - __revit__ = UIApplication
   - __file__ = script path
   - __root__ = scripts folder
3. Inject Setup.py:
   - Load Revit namespaces
   - Redirect print() to Trace
4. Clear module cache (Reset.py)
5. Execute user script
6. Capture output
```

### Phase 7: Output

All print() statements captured:

```python
print("Starting analysis...")          # → Trace panel
print(f"Found {len(walls)} walls")     # → Trace panel
print(dataframe)                       # → Trace panel (formatted)
```

Geometry objects visualized:

```python
from Autodesk.Revit.DB import *

face = GetSomeFace()
print(face)  # → Trace panel + 3D visualization in Revit
```

### Performance Notes

**First execution with new dependencies:**
- Parse PEP 723 block
- UV dry-run check
- Show dialog + install (depends on network)
- Execute script

**Subsequent executions (same dependencies):**
- Parse PEP 723 block
- UV dry-run (all present, skip install)
- Execute immediately

Installation speed varies by network connection and package size.

### Error Handling

**Phase 2 errors (Parse):**
```
[ERROR] PEP 723 block not found or invalid
Check: Block in first 50 lines? Correct syntax?
```

**Phase 4 errors (Resolve):**
```
[ERROR] Could not resolve dependencies
Cause: Version conflict detected
Fix: Update package versions or remove conflicting package
```

**Phase 5 errors (Install):**
```
[ERROR] Installation failed
Cause: Network error, package not found, or permission denied
Fix: Check internet connection, verify package name on PyPI
```

**Phase 6 errors (Execute):**
```
[ERROR] Traceback (most recent call last):
  File "script.py", line 10, in <module>
    result = walls[0].Area
AttributeError: 'Wall' object has no attribute 'Area'
```

---

## Part 4: Python Execution Environment

### Injected Variables

When your script runs, these are automatically available:

```python
# __revit__ = UIApplication (Revit's main API object)
doc = __revit__.ActiveUIDocument.Document

# __file__ = path to current script
import os
script_dir = os.path.dirname(__file__)

# __root__ = folder containing your scripts
import sys
sys.path.insert(0, __root__)
import my_shared_module  # finds my_shared_module.py in script folder
```

### Output Redirection

Print statements automatically appear in Trace panel:

```python
print("Hello")        # → Appears in Trace
print(some_object)    # → Converted to string, appears in Trace
```

No manual setup needed - it's automatic.

### Module Cache Isolation

Module cache is cleared automatically between script runs:

```python
# Run Script A:
import shared_config
shared_config.MODE = "A"

# Run Script B (cache cleared first):
import shared_config  # Fresh load from disk, not previous run's "A"
shared_config.MODE = "B"  # Now starts fresh
```

**Why this matters:**
- No state pollution between scripts
- Each execution starts clean
- Reload works correctly (unlike pyRevit CPython)

### Revit API Access

All Revit namespaces are available automatically:

```python
from Autodesk.Revit import DB, UI

doc = __revit__.ActiveUIDocument.Document
collector = DB.FilteredElementCollector(doc)
walls = collector.OfClass(DB.Wall).ToElements()
```

---

## Common Patterns

### Pattern 1: Data Analysis with pandas

```python
# /// script
# dependencies = ["pandas==1.5.3"]
# ///

import pandas as pd
from Autodesk.Revit import DB

doc = __revit__.ActiveUIDocument.Document
elements = DB.FilteredElementCollector(doc).OfClass(DB.Wall).ToElements()

data = [{"Name": el.Name, "Level": el.LevelName} for el in elements]
df = pd.DataFrame(data)

print(df.groupby("Level").size())
```

### Pattern 2: Shared Utilities

```python
# /// script
# dependencies = []
# ///

import sys
sys.path.insert(0, __root__)

# Import from same folder
from utils import get_all_walls, export_to_csv

doc = __revit__.ActiveUIDocument.Document
walls = get_all_walls(doc)
export_to_csv(walls, "output.csv")
```

### Pattern 3: Complex Dependencies

```python
# /// script
# dependencies = [
#     "pandas==1.5.3",
#     "numpy>=1.24",
#     "scikit-learn~=1.3.0",
#     "matplotlib>=3.5",
# ]
# ///

import pandas as pd
import numpy as np
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt

# All packages installed automatically
# No manual pip install needed
```

---

## Troubleshooting

### "PEP 723 block not recognized"

**Check:**
- Block in first 50 lines?
- Correct delimiters: `# /// script` and `# ///`?
- Correct syntax: `dependencies = [...]` with double quotes?

### "Package not found"

**Check:**
- Package name correct on pypi.org?
- Version exists for Python 3.x?

### "Version conflict"

Two packages need incompatible versions:
- Update package versions
- Remove one conflicting package
- Check PyPI compatibility

### "Import error after installation"

**Likely causes:**
- Package name ≠ import name (e.g., `scikit-learn` installs, `import sklearn`)
- Package not compatible with Windows
- Missing system dependencies (rare with pure Python packages)

---

## Summary

**RevitDevTool's Python mechanism:**

1. **PEP 723** - Declare dependencies in script
2. **UV Resolver** - Fast, safe dependency resolution (10-15x faster than pip)
3. **Automatic Installation** - User confirms, system installs
4. **Isolated Execution** - Clean scope, injected variables, cleared cache
5. **Output Capture** - Print to Trace, visualize geometry

**No manual setup required.** Just declare dependencies and click execute.

---

## See Also

- **[vs pyRevit](CodeExecute-VsPyRevit.md)** - Comparison with pyRevit
- **[Stub Generation](CodeExecute-StubGeneration.md)** - IDE autocomplete setup
- **[.NET Runtime](CodeExecute-DotNetRuntime.md)** - C# execution mechanism
