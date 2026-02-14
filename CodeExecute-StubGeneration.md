# 46: Python.NET Type Stubs - High-Reliability Stub Generation

RevitDevTool includes **PythonNetStubGenerator** - generates Python type hints directly from .NET assemblies instead of relying on outdated community stubs.

![Python Stubs](images/RevitDevTool_PythonStubs.png)

---

## The Problem

**Without stubs:**
```python
from Autodesk.Revit import DB

# IDE doesn't know what DB.Wall is
# No autocomplete
# No type hints
# No error detection
wall = DB.Wall  # What methods does Wall have?
```

**Old approach:** Use community stubs
- Often outdated
- Incomplete coverage
- Mismatches with current Revit versions
- Manual updates needed

---

## The Solution: Generate Stubs from Actual DLLs

RevitDevTool's generator reads .NET assemblies directly and creates accurate Python type stubs:

```
RevitAPI.dll + RevitAPIUI.dll
    ↓
PythonNetStubGenerator
    ├─ Reflection (read all types, methods, properties)
    ├─ XML docs (method descriptions)
    └─ Symbol resolution
    ↓
py.typed stub files (.pyi)
    ↓
IDE (PyCharm, VSCode)
    ├─ Autocomplete ✅
    ├─ Type hints ✅
    ├─ Error detection ✅
```

---

## Generated Stubs Enable

### 1. Autocomplete in IDE

```python
from Autodesk.Revit import DB

collector = DB.FilteredElementCollector(doc)
# IDE shows: OfClass, OfCategory, WherePasses, ToElements, etc.
walls = collector.OfClass(DB.Wall).ToElements()
#       ✅ Autocomplete works
```

### 2. Type Hints (IntelliSense)

```python
def process_walls(walls: list[DB.Wall]) -> int:
    #                             ↑ IDE knows this is Wall class
    count = 0
    for wall in walls:
        # IDE knows wall has: GetName(), GetType(), LevelId, etc.
        name = wall.Name
    return count
```

### 3. Error Detection

```python
wall = collector.OfClass(DB.Wall).First()
# IDE knows First() doesn't exist on this type
# Error: "⚠️ Method not found" highlighted immediately
```

---

## How It Works

### Source: .NET Reflection

Generator reads assembly metadata:
- All public types (classes, interfaces, enums)
- All methods and properties
- Parameter types and return types
- XML documentation from DLL

```csharp
// From StubBuilder.cs
foreach (var exportedType in assembly.GetExportedTypes())
{
    if (!exportedType.IsVisible) continue;
    PythonTypes.AddDependency(exportedType);
}
```

### Output: Python Stubs

Generates `.pyi` files (stub files):

```python
# Generated: Autodesk/Revit/DB/__init__.pyi

class Wall:
    """Represents a wall element in Revit."""
    def get_name(self) -> str: ...
    def get_type(self) -> str: ...
    @property
    def Name(self) -> str: ...
    @property
    def LevelId(self) -> ElementId: ...
    def get_dependent_elements(self, relationship_type: RelationshipType) -> list[ElementId]: ...

class FilteredElementCollector:
    def __init__(self, document: Document) -> None: ...
    def of_class(self, class_type: Type) -> FilteredElementCollector: ...
    def where_passes(self, filter: ElementFilter) -> FilteredElementCollector: ...
    def to_elements(self) -> list[Element]: ...
    def first(self) -> Element: ...
```

---

## Why High Reliability?

### 1. Direct from Source
- Not third-party maintained stubs
- Not outdated documentation
- Real assembly metadata

### 2. Always Current
- Regenerate anytime Revit updates
- No waiting for community updates
- Match your Revit version exactly

### 3. Complete Coverage
- Every public type included
- Every method documented
- Every property typed

### 4. XML Documentation Integrated
- Method descriptions from DLL XML docs
- Docstrings in generated stubs
- IDE shows full documentation

```csharp
// From XmlDocProvider.cs
docProvider.AddAssembly(assembly);  // Loads XML docs from DLL
```

---

## Generator Features

### Symbol Resolution
- Handles nested types
- Resolves generic types
- Cross-assembly references

### Method Comparison
- Removes duplicate signatures
- Handles overloads correctly
- Special methods (operators, special names)

### Doc Comments
- Extracts XML documentation
- Converts to Python docstrings
- Includes parameter descriptions

---

## Usage in RevitDevTool

Stubs are generated during build and included in the project, enabling:

**In your IDE:**
- Open script
- Type: `from Autodesk.Revit import DB`
- Press Ctrl+Space → See all DB classes
- Hover over method → See documentation
- Type: `collector.` → Autocomplete shows all methods

**Zero setup required** - just use RevitDevTool and get full IDE support.

---

## Configuration & IDE Setup

### VSCode Configuration

Configure type stub paths in `.vscode/settings.json`:

```json
{
    "python.analysis.extraPaths": [
        "${workspaceFolder}/stubs/Revit2024",
        "${workspaceFolder}/stubs/Revit2025"
    ],
    "python.analysis.stubPath": "${workspaceFolder}/stubs"
}
```

**Note:** Uses **relative paths** so project works on any machine without editing paths.

### Instant Apply Workflow

1. **Generate in Revit:** Click "Generate Stubs" button in RevitDevTool UI
2. **Instant apply:** IDE immediately picks up new stubs (no manual copy needed)
3. **Multiple versions:** Generate for Revit 2024, 2025, etc. - all versions get stubs automatically
4. **No manual copy:** Stubs go directly to project `stubs/` folder, IDE sees them immediately via `extraPaths` configuration

**Traditional approach (manual):**
```bash
# Old way: Manual copy for each Revit version
copy stubs_2024 to project
copy stubs_2025 to project
# Update IDE settings manually
```

**RevitDevTool approach (automatic):**
```bash
# Click "Generate" in UI
# Done - IDE immediately has autocomplete
```

---

## Comparison: Community Stubs vs Generated

| Aspect | Community Stubs | Generated Stubs |
|--------|-----------------|-----------------|
| **Currency** | Often outdated | Always current (regenerate anytime) |
| **Completeness** | Partial (volunteer-maintained) | 100% (from assembly) |
| **Maintenance** | Delayed (need PR approval) | Automated (run generator) |
| **Accuracy** | May contain errors | Exact (from metadata) |
| **Version matching** | Mismatches possible | Exact match with your Revit DLLs |
| **Documentation** | Manual | Extracted from DLL XML docs |

---

## Real Example

### Without Stubs (Community or None)
```python
from Autodesk.Revit import DB

# What methods does FilteredElementCollector have?
# Need to:
# 1. Check external documentation
# 2. Rely on memory
# 3. Runtime errors if wrong
collector = DB.FilteredElementCollector(doc)
result = collector.where_passes_filter(filter)  # IDE doesn't warn
                                      ↑ This method doesn't exist
# Runtime error discovered
```

### With Generated Stubs
```python
from Autodesk.Revit import DB

collector = DB.FilteredElementCollector(doc)
result = collector.where_passes_filter(filter)
         ↑ IDE immediately shows error:
           "Method 'where_passes_filter' not found.
            Did you mean: 'WherePasses'?"
```

---

## Benefits for Development

1. **Faster coding** - Autocomplete instead of memorizing
2. **Fewer bugs** - Type checking catches errors early
3. **Better IDE support** - Full IntelliSense
4. **Documentation inline** - Hover to see docs
5. **Confidence** - Know exactly what's available
6. **Team alignment** - Everyone has same signatures

---

**See Also:**
- [Python Runtime](CodeExecute-PythonRuntime.md) - Python.NET integration
- [vs pyRevit](CodeExecute-VsPyRevit.md) - Comparison with pyRevit (which has no stub generation)
