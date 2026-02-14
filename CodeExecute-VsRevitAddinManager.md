# RevitDevTool vs RevitAddinManager

Compares RevitDevTool with RevitAddinManager - both are tools for loading and executing Revit add-ins dynamically.

---

## Key Differences

RevitDevTool provides three main advantages over RevitAddinManager:

### 1. Auto Reload on New IExternalCommand

**RevitAddinManager:**
- Loads commands at startup
- New IExternalCommand classes require manual reload

**RevitDevTool:**
- Automatically detects new IExternalCommand classes
- Loads new commands without manual reload

When you add a new IExternalCommand to your DLL and rebuild, RevitDevTool automatically discovers and loads it - no need to manually reload the add-in.

### 2. Auto Load Dependencies

**RevitAddinManager:**
- Loads only specified DLLs
- Dependencies must be explicitly configured

**RevitDevTool:**
- **Loads all DLLs into Revit by default**
- No configuration needed for dependencies

RevitDevTool automatically loads all DLLs, including dependencies like NuGet packages, without requiring manual setup.

**Example:**
```csharp
using Newtonsoft.Json;

public class MyCommand : IExternalCommand
{
    public Result Execute(...)
    {
        var json = JsonConvert.SerializeObject(data);
        // Newtonsoft.Json.dll loaded automatically
    }
}
```

### 3. No Temp Folder Copy (.NET 4.8 / Revit 2024 and Earlier)

**RevitAddinManager:**
- Copies DLLs to a temporary folder before loading
- Required for .NET Framework to handle file locking

**RevitDevTool:**
- For Revit 2024 and earlier (.NET Framework 4.8):
  - **No temp folder copy needed**
  - Loads DLLs directly
  - Faster loading, simpler debugging

This eliminates the temp folder step, making debugging easier.

---

## Development Workflow

### RevitAddinManager Workflow
```
1. Edit code in Visual Studio
2. Build project
3. Manually reload add-in to detect new commands
4. Test changes
```

### RevitDevTool Workflow
```
1. Edit code in Visual Studio
2. Build project (Ctrl+Shift+B)
3. New IExternalCommand classes automatically detected and loaded
4. Test changes
```

**Benefits:**
- New commands automatically discovered
- All DLLs loaded by default
- No temp folder for .NET 4.8

---

## Summary

**RevitDevTool advantages:**

1. **Auto reload on new IExternalCommand** - Automatically detects and loads new IExternalCommand classes
2. **Auto load dependencies** - Loads all DLLs into Revit by default
3. **No temp folder copy** - For .NET 4.8 (Revit 2024-), loads directly without temp folder

**Result:** Simpler workflow with automatic command detection.

---

## See Also

- [.NET Runtime](CodeExecute-DotNetRuntime.md) - How .NET commands are executed
- [Python Runtime](CodeExecute-PythonRuntime.md) - Python execution
- [vs pyRevit](CodeExecute-VsPyRevit.md) - Python execution comparison
