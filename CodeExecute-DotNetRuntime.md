# 49: .NET Runtime - Direct Assembly Execution

RevitDevTool executes .NET assemblies directly in the Revit process using in-memory hot reload for fast iteration cycles.

![Code Execute Hot Reload](images/RevitDevTool_CodeExecuteHotReload.gif)

---

## The Problem: Add-in Development Cycle

### Traditional Approach (Pre-Revit 2025)

```
Developer modifies C# code
    ↓
Compile DLL
    ↓
Copy DLL → Add-in folder
    ↓
Revit loads assembly
    ↓
Old DLL locked in memory (can't update again)
    ↓
❌ Must restart Revit to reload
```

**Issues:**
- ❌ File locking (DLL locked after load)
- ❌ Must restart Revit to update
- ❌ Long iteration cycle (compile + restart = 30+ seconds)

### Modern Approach (Revit 2025+)

Recent Revit versions introduced `AssemblyLoadContext` (ALC), which allows loading multiple versions of the same assembly in-memory. However:
- ✅ Solves file locking problem
- ⚠️ Doesn't solve build time (still need to recompile DLL)
- ⚠️ Still doesn't auto-resolve dependencies
- ⚠️ Still manual assembly management

---

## RevitDevTool's Different Philosophy

RevitDevTool isn't a traditional add-in loader. It's a **code execution engine** that:

1. **Focuses on Python scripts** (not C# add-ins)
2. **Auto-resolves dependencies** (RevitAddinManager doesn't)
3. **Fast development cycle** (hot reload for C# backends)
4. **No infrastructure overhead** (no ribbon, menus, event handlers)

### RevitDevTool C# Backend: Hot Reload

For the C# backend code that RevitDevTool itself uses:

```
Developer modifies C# code (RevitDevTool backend)
    ↓
Compile DLL (in-memory)
    ↓
.NET hot reload updates assembly in current process
    ↓
New code immediately available
    ↓
✅ No restart needed
```

**Advantages:**
- ✅ No DLL file locking
- ✅ Immediate reload
- ✅ No Revit restart
- ✅ Clean iteration cycle

---

## Note: What This Document Covers

This document focuses on **RevitDevTool's C# backend** infrastructure for fast iteration during development. It's not relevant for:
- Traditional add-in development (RevitAddinManager, RevitMacros)
- Python script execution (that uses automatic dependency resolution)
- User scripts

RevitDevTool's main value for **end users** is automatic Python dependency resolution (see [47-uv-resolver.md](47-uv-resolver.md)) and clean Python execution isolation, not C# hot reload.

---

## How Hot Reload Works

### Traditional Approach (File-based)

```
DLL on disk: MyAssembly.dll (v1.0)
    ↓
Revit loads: Assembly.LoadFrom("MyAssembly.dll")
    ↓
Memory: Assembly (v1.0) loaded ← File locked
    ↓
Update DLL on disk: MyAssembly.dll (v2.0)
    ↓
Try to reload: Assembly.LoadFrom("MyAssembly.dll")
    ↓
❌ ERROR: File locked by previous version
    ↓
Must restart Revit to release lock
```

### Hot Reload Approach (In-Memory)

```
Memory: Assembly (v1.0) loaded
    ↓
.NET hot reload applies delta:
  ├─ New methods compiled
  ├─ Modified methods updated
  └─ Type definitions refreshed
    ↓
Memory: Assembly (v1.0 → v1.1) instantly updated
    ↓
No file I/O, no locking, no restart
```

---

## What Hot Reload Supports

### ✅ Supported Changes (instant reload)

```csharp
// Change 1: Modify method body
public class MyCommand : IExternalCommand
{
    public Result Execute(ExternalCommandData commandData, ref string message, ElementSet elements)
    {
        var doc = commandData.Application.ActiveUIDocument.Document;
        
        // BEFORE:
        // return Result.Succeeded;
        
        // AFTER: (hot reload applies instantly)
        TaskDialog.Show("Info", "Updated code!");
        return Result.Succeeded;
    }
}
```

### ✅ Add new methods
```csharp
public class MyHelper
{
    public static int Calculate(int x) => x * 2;  // ← NEW METHOD
    
    public static void Process()
    {
        var result = Calculate(5);  // ← Now available
    }
}
```

### ✅ Modify properties
```csharp
public class Config
{
    public string Mode { get; set; } = "Debug";  // ← Changed from "Release"
}
```

### ⚠️ Limited Support (may require restart)

```csharp
// Adding fields (sometimes works, sometimes doesn't)
public class MyClass
{
    private string _name;  // ← New field
}

// Changing type definitions (usually requires restart)
public class MyClass
{
    public string Name { get; set; }  // ← Changed from int to string
}

// Changing base classes (requires restart)
public class MyClass : NewBase  // ← Changed base class
{
}
```

---

## How Hot Reload Improves Development

### Traditional File-Based Reload

When using traditional DLL copying:
- Compile code
- Copy DLL to destination
- File gets locked in memory
- Unable to reload without restart
- Developer must restart Revit

### In-Memory Hot Reload

With .NET hot reload:
- Compile code (in-memory)
- Apply delta immediately
- No file locking
- Ready to test immediately
- No restart required

**Result:** Developer keeps Revit running, changes take effect immediately.

---

## RevitDevTool Integration

### Fast Iteration Cycle

RevitDevTool C# extensions:

```csharp
// MyExtension.cs - Edit and reload instantly
public class MyExtension : IExternalCommand
{
    public Result Execute(ExternalCommandData commandData, ref string message, ElementSet elements)
    {
        var doc = commandData.Application.ActiveUIDocument.Document;
        
        // Edit this code
        var collector = new FilteredElementCollector(doc);
        var walls = collector.OfClass(typeof(Wall)).ToElements();
        
        // Click refresh
        // ✓ New code loaded instantly
        // No restart
        
        return Result.Succeeded;
    }
}
```

### Direct Execution

RevitDevTool loads assemblies directly:

```csharp
// In RevitDevTool's ExecutionOrchestrator
var assembly = Assembly.LoadFrom(assemblyPath);
var commandType = assembly.GetTypes()
    .FirstOrDefault(t => typeof(IExternalCommand).IsAssignableFrom(t));

// Execute directly
var cmd = (IExternalCommand)Activator.CreateInstance(commandType);
var result = cmd.Execute(commandData, ref message, elements);

// On next execution (after code change):
// Hot reload applies → new code is used
```

---

## Developer Workflow with Hot Reload

### With RevitDevTool Hot Reload

```
1. Edit C# code in MyCommand.cs
2. Build assembly
3. Hot reload applies changes in-memory
4. See result in Revit immediately
5. Bug fixed? Yes → Done
6. Bug not fixed? → Repeat from step 1
```

No restart required. Changes are immediate.

### Without Hot Reload (Traditional Approach)

```
1. Edit C# code
2. Build assembly
3. Copy DLL to destination
4. Restart Revit
5. Load add-in
6. Execute and see result
```

Requires Revit restart for each iteration.

**Advantage:** No restart overhead, immediate feedback.

---

## Why This Matters

### Developer Experience

With hot reload:
- Edit code
- Compile
- Changes appear immediately in Revit
- No restart, no file copying
- Get immediate feedback

Without hot reload:
- Edit code
- Compile
- Copy files/manage paths
- Restart application
- Wait for startup
- Long cycle between iterations

Hot reload eliminates the restart step entirely.

### Iteration Benefits

Developers can:
- Make small changes and test immediately
- Explore ideas quickly
- Fix bugs without leaving the application
- See results without waiting for restart
- Stay focused on the task

---

## Limitations & When to Use

### Hot Reload Works Great For:
- ✅ Method implementations
- ✅ Business logic changes
- ✅ Bug fixes
- ✅ Adding new methods
- ✅ Modifying properties

### May Require Restart For:
- ⚠️ Type definition changes
- ⚠️ Base class changes
- ⚠️ Interface changes
- ⚠️ Major refactoring

**Typical workflow:** 95% of changes support hot reload, restart rarely needed.

---

## No UI Overhead = Pure Execution Focus

Unlike other tools:
- ❌ **RevitAddinManager:** Ribbon UI, menu system, file management
- ❌ **pyRevit:** Ribbon UI, script browser, external event system
- ✅ **RevitDevTool:** Just code execution

RevitDevTool focuses on:
- Load assembly/script
- Execute
- Show output
- Reload code

**No distraction, no overhead, just execution.**

---

## Under the Hood

### .NET Hot Reload API

RevitDevTool uses .NET's MetadataUpdateHandler:

```csharp
[MetadataUpdate(typeof(MyClass))]
public static void UpdateMetadata(Type[]? types)
{
    // Called when hot reload happens
    // Clear caches, reinitialize if needed
    ClearMyCache();
}
```

### Safe Reloading

Hot reload handles:
- ✓ Type metadata updates
- ✓ Method table updates
- ✓ New method pointers
- ✓ Property changes
- ✓ Field additions (with caveats)

RevitDevTool ensures:
- No dangling references
- Safe state transitions
- Clean execution context

---

## Summary

**Hot Reload Benefits:**
- ✅ Faster iteration cycle
- ✅ No file locking issues
- ✅ Instant feedback for developers
- ✅ Focused on code execution only
- ✅ Built-in .NET feature (reliable)

**Why RevitDevTool Excels:**
- No UI overhead (ribbon, menus, events)
- Pure code execution focus
- Fast reload (hot reload)
- Clean integration

---

**See Also:**
- [Python Runtime](CodeExecute-PythonRuntime.md) - Python execution
- [architecture/10-system-design.md](architecture/10-system-design.md) - System architecture
