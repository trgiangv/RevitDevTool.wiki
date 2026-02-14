# Python Stack Traces

**Enhanced error formatting and stack traces for Python and IronPython scripts**

When Python errors occur in your Revit scripts, RevitDevTool automatically captures and displays full, formatted stack traces directly in the trace log panel - no more digging through pyRevit console or missing error details.

---

## What It Does

### 📸 Full Stack Traces
Automatically captures complete Python exception stack traces with:
- File names and line numbers
- Function/method names
- Code context around the error
- Exception type and message

### 🔍 Pretty Formatting
Stack traces are formatted in an easy-to-read style similar to Python's native traceback:

```
Traceback (most recent call last):
  File "wall_analysis.py", line 23, in process_walls
    height = wall.get_Parameter(BuiltInParameter.WALL_USER_HEIGHT_PARAM).AsDouble()
AttributeError: 'NoneType' object has no attribute 'AsDouble'
```

### 🎨 Color-Coded Output
- Error messages appear in **red**
- Stack frames in readable formatting
- Exception types highlighted

---

## How It Works

Stack traces are **automatically enabled** for all Python scripts run through:
- pyRevit buttons
- IronPython scripts
- Python console commands
- RevitPythonShell

**No configuration needed** - just write your Python code normally!

---

## Examples

### Basic Python Script Error

```python
from Autodesk.Revit.DB import FilteredElementCollector, BuiltInCategory

# Intentional error - walls is None
walls = None
count = len(walls)  # This will throw AttributeError

Trace.WriteLine(f"Found {count} walls")
```

**Output in Trace Log:**

```
[ERROR] Traceback (most recent call last):
  File "<pyRevit command>", line 7, in <module>
    count = len(walls)
TypeError: object of type 'NoneType' has no length
```

### Exception with Stack Trace

```python
from System.Diagnostics import Trace

def get_wall_height(wall):
    param = wall.get_Parameter(BuiltInParameter.WALL_USER_HEIGHT_PARAM)
    return param.AsDouble()  # Error if param is None

def process_walls(doc):
    collector = FilteredElementCollector(doc).OfCategory(BuiltInCategory.OST_Walls)
    for wall in collector:
        height = get_wall_height(wall)  # May throw error
        Trace.WriteLine(f"Wall {wall.Id}: {height}")

# Run the script
process_walls(__revit__.ActiveUIDocument.Document)
```

**Output in Trace Log (if error occurs):**

```
[ERROR] Traceback (most recent call last):
  File "wall_script.py", line 14, in <module>
    process_walls(__revit__.ActiveUIDocument.Document)
  File "wall_script.py", line 9, in process_walls
    height = get_wall_height(wall)
  File "wall_script.py", line 4, in get_wall_height
    return param.AsDouble()
AttributeError: 'NoneType' object has no attribute 'AsDouble'
```

---

## Usage in pyRevit

### Standard pyRevit Script

```python
"""Wall Height Analyzer
Analyzes wall heights in the current view
"""
__title__ = 'Wall Heights'
__author__ = 'Your Name'

import clr
# For Revit 2025+ (.NET 8):
clr.AddReference("System.Diagnostics.TraceSource")
# For Revit 2024 and earlier (.NET Framework):
# clr.AddReference("System")

from pyrevit import revit, DB
from System.Diagnostics import Trace

def analyze_walls():
    doc = revit.doc
    walls = DB.FilteredElementCollector(doc, doc.ActiveView.Id)\
              .OfCategory(DB.BuiltInCategory.OST_Walls)\
              .WhereElementIsNotElementType()
    
    Trace.WriteLine("[INFO] Starting wall analysis")
    
    for wall in walls:
        try:
            height_param = wall.get_Parameter(DB.BuiltInParameter.WALL_USER_HEIGHT_PARAM)
            if height_param:
                height = height_param.AsDouble()
                Trace.WriteLine(f"Wall {wall.Id}: {height} ft")
            else:
                Trace.WriteLine(f"[WARN] Wall {wall.Id} has no height parameter")
        except Exception as ex:
            # This error will automatically show full stack trace
            Trace.WriteLine(f"[ERROR] Failed to process wall {wall.Id}")
            raise  # Re-raise to show stack trace

# Run analysis
analyze_walls()
```

If an error occurs, you'll see:
1. Your custom error message with wall ID
2. Complete stack trace showing:
   - Which wall caused the problem
   - Exact line number in your script
   - Full exception details

---

## Common Scenarios

### 1. Null Reference Errors

```python
# Error: Missing parameter
param = element.LookupParameter("CustomParam")
value = param.AsString()  # Throws if param is None
```

**Stack Trace Shows:**
- Exact line where `param.AsString()` was called
- The calling function
- Element ID if logged before error

### 2. Type Errors

```python
# Error: Wrong type
wall_height = "10.5"
calculated = wall_height + 5  # Can't add string + int
```

**Stack Trace Shows:**
- Line with the type mismatch
- Variable types involved

### 3. API Errors

```python
# Error: Invalid API call
transaction = DB.Transaction(doc, "Test")
doc.Regenerate()  # Error: Document is not modifiable outside transaction
```

**Stack Trace Shows:**
- The API call that failed
- Context showing transaction scope

---

## Integration with Console Output

### pyRevit/RevitPythonShell/Dynamo

Use Trace methods as shown above.

### RevitDevTool Python Scripts

RevitDevTool automatically captures `print()` output:

```python
def risky_operation():
    print("[INFO] Starting risky operation...")  # Automatically captured
    
    try:
        result = perform_calculation()
        print(f"[INFO] Operation succeeded: {result}")
    except Exception as ex:
        print(f"[ERROR] Operation failed: {ex}")
        # Full stack trace automatically captured

risky_operation()
```

In RevitDevTool, `print()` output and stack traces appear in the same trace log panel with proper formatting and color coding.

---

## Comparison with pyRevit Output Window

| Feature | pyRevit Output | RevitDevTool Trace Log |
|---------|----------------|------------------------|
| Stack traces | Yes | Yes (enhanced) |
| Color coding | Basic | Full (with keywords) |
| Log levels | Manual | Automatic detection |
| File export | No | Yes (.log, .json) |
| .NET Trace support | No | Yes |
| Console redirection | Partial | Full |
| Geometry visualization | No | Yes |

---

## Best Practices

### 1. Add Context Before Operations

```python
Trace.WriteLine(f"[INFO] Processing element {element.Id}")
try:
    process_element(element)
except Exception:
    # Stack trace will show which element.Id failed
    raise
```

### 2. Use Try-Except for Critical Operations

```python
for element in elements:
    try:
        process_element(element)
    except Exception as ex:
        Trace.WriteLine(f"[ERROR] Failed for element {element.Id}")
        # Don't re-raise - continue with next element
```

### 3. Log Progress for Long Operations

```python
Trace.WriteLine(f"[INFO] Processing {len(elements)} elements")

for i, element in enumerate(elements):
    if i % 100 == 0:
        Trace.WriteLine(f"[INFO] Processed {i}/{len(elements)} elements")
    
    process_element(element)

Trace.WriteLine("[INFO] Processing completed")
```

---

## Troubleshooting

### Stack Traces Not Showing

**Problem**: Python errors don't show detailed stack traces

**Solutions**:
1. Check that RevitDevTool trace panel is open
2. Ensure log level is set to "Information" or lower
3. Verify logger is enabled (not paused)

### Missing Line Numbers

**Problem**: Stack trace shows `<pyRevit command>` instead of file name

**Cause**: This is normal for pyRevit scripts run from button commands

**Solution**: Save your script as a .py file and reference it:

```python
# In pyRevit button script
import sys
sys.path.append(r'C:\MyScripts')

import my_script
my_script.run()  # Stack trace will show my_script.py with line numbers
```

### Performance with Many Errors

**Problem**: Logging many errors slows down script

**Solution**: Limit error logging in loops:

```python
error_count = 0
MAX_ERRORS = 10

for element in elements:
    try:
        process_element(element)
    except Exception as ex:
        error_count += 1
        if error_count <= MAX_ERRORS:
            Trace.WriteLine(f"[ERROR] Failed for {element.Id}: {ex}")
        elif error_count == MAX_ERRORS + 1:
            Trace.WriteLine("[WARN] Too many errors, suppressing further error logs")
```

---

## Related Topics

- [Logging Overview](Logging-Overview.md) - Main logging documentation
- [Color Keywords](Logging-ColorKeywords.md) - Automatic log level detection
- [Examples](Examples-Overview.md) - More Python script examples

---

## Example Scripts

See demo scripts in the repository:
- [logging_format_script.py](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/logging_format_script.py) - Python logging examples
- [demo_basic_pandas.py](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/demo_basic_pandas.py) - Real-world script with error handling
