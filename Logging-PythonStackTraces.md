# Python Stack Traces

Enhanced Python logging with full stack trace support for debugging scripts.

## Overview

RevitDevTool provides enhanced Python logging with full stack trace support. This feature captures the Python call stack and displays it alongside your log messages.

> **Note**: This feature currently supports **pyRevit** scripts. Support for RevitPythonShell and standalone IronPython can be added by modifying the `trace.py` helper.

---

## Setup

### 1. Copy the Helper Module

Copy [`trace.py`](../../source/RevitDevTool/Logging/Python/trace.py) from the RevitDevTool repository to your pyRevit extension folder or script directory.

**Location:** `source/RevitDevTool/Logging/Python/trace.py`

### 2. Import in Your Script

```python
# If trace.py is in the same folder as your pyRevit script
from trace import trace

# If trace.py is in a module named your_module
from your_module.trace import trace
```

---

## Usage

### Basic Tracing

```python
from trace import trace

def process_elements(elements):
    trace("Starting element processing")
    
    for element in elements:
        trace("Processing element: {}".format(element.Id))
        # Your processing logic here
        
    trace("Completed processing {} elements".format(len(elements)))

def main():
    trace("Script started")
    elements = get_selected_elements()
    process_elements(elements)
    trace("Script finished")

main()
```

### Output Example

When stack trace is enabled in settings, the output includes the Python call chain:

```
Script started
Traceback (Last call first):
  File "C:\Users\...\MyScript.pushbutton\script.py", in main
  File "C:\Users\...\MyScript.pushbutton\script.py", in <module>

Starting element processing
Traceback (Last call first):
  File "C:\Users\...\MyScript.pushbutton\script.py", in process_elements
  File "C:\Users\...\MyScript.pushbutton\script.py", in main
  File "C:\Users\...\MyScript.pushbutton\script.py", in <module>
```

---

## How It Works

The `trace.py` helper:
1. Captures the Python traceback using `traceback.extract_stack()`
2. Formats the stack frames with file paths and function names
3. Sends the message and traceback to `PyTrace.Write()` if RevitDevTool is loaded
4. Falls back to standard `Trace.Write()` if RevitDevTool is not available

---

## Configuration

Stack trace behavior is controlled in RevitDevTool settings:

### Include Stack Trace
Enable/disable stack trace in output (default: enabled)

### Stack Trace Depth
Number of stack frames to display (default: 3)

---

## Advanced Usage

### Exception Handling

```python
from trace import trace

def risky_operation():
    trace("Attempting risky operation...")
    try:
        # Some operation that might fail
        result = process_complex_geometry()
        trace("Operation succeeded")
        return result
    except Exception as e:
        trace("Operation failed: {}".format(str(e)))
        # Stack trace automatically included
        raise

risky_operation()
```

### Conditional Tracing

```python
from trace import trace

DEBUG_MODE = True

def debug_trace(message):
    if DEBUG_MODE:
        trace("[DEBUG] {}".format(message))

def process_elements(elements):
    debug_trace("Processing {} elements".format(len(elements)))
    
    for i, element in enumerate(elements):
        debug_trace("Element {}: {}".format(i, element.Id))
        # Process element
        
    trace("Processing complete")
```

### Integration with pyRevit Forms

```python
from trace import trace
from pyrevit import forms

def main():
    trace("Showing selection dialog")
    
    options = ["Option 1", "Option 2", "Option 3"]
    selected = forms.SelectFromList.show(options, title="Choose Option")
    
    if selected:
        trace("User selected: {}".format(selected))
    else:
        trace("User cancelled selection")

main()
```

---

## Best Practices

1. **Use Descriptive Messages** - Include context about what's happening
2. **Trace Key Decision Points** - Log important branches in logic
3. **Don't Over-Trace** - Balance between detail and noise
4. **Format for Readability** - Use string formatting for structured messages
5. **Test Stack Depth** - Adjust depth setting based on your call hierarchy

---

## Troubleshooting

### Stack Traces Not Appearing

**Symptom:** Only message shows, no stack trace

**Solutions:**
- Verify "Include Stack Trace" is enabled in settings
- Check trace.py is imported correctly
- Ensure RevitDevTool is loaded in Revit

### Incorrect File Paths

**Symptom:** Stack trace shows wrong file locations

**Solutions:**
- Check pyRevit is using correct Python environment
- Verify trace.py is in correct location
- Restart Revit to refresh Python paths

### Performance Impact

**Symptom:** Scripts run slower with tracing

**Solutions:**
- Reduce stack trace depth in settings
- Use conditional tracing (only when debugging)
- Disable stack traces for production scripts

---

## trace.py Source Code

The helper module is located at: `source/RevitDevTool/Logging/Python/trace.py`

**Compatibility:** IronPython 2.7, IronPython 3.4, CPython 3.x

**Key Features:**
- Automatic fallback to standard Trace API
- Supports both pyRevit and standalone IronPython
- Configurable stack depth
- No external dependencies

---

## Related Topics

- **[Logging Overview](Logging-Overview.md)** - Main logging documentation
