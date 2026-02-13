# 50: RevitDevTool vs RevitAddinManager

**Scope:** Compares RevitDevTool's rapid execution model with traditional Revit add-in management.

**Key advantages of RevitDevTool:**
1. **Auto dependency loading** - Dependencies (Python packages, .NET assemblies) loaded automatically
2. **File watcher + hot reload** - Changes detected and applied immediately without restart
3. **Focused dev loop** - Removes unnecessary features to prioritize speed

---

## Core Differences

| Aspect | RevitAddinManager | RevitDevTool |
|--------|-------------------|--------------|
| **Purpose** | Load standard Revit add-ins | Execute code dynamically |
| **Language** | C# only | C# + Python |
| **Dependencies** | Manual (NuGet restore required) | ✅ Automatic (UV for Python, auto-load for .NET) |
| **Reload** | Manual restart required | ✅ File watcher + hot reload |
| **Development Speed** | Slow (build → restart cycle) | ✅ Fast (save → instant reload) |
| **Target Use Case** | Production add-ins | Development + rapid iteration |

---

## Why RevitDevTool is Faster

### 1. Auto Dependency Loading

**RevitAddinManager (Manual):**
```
1. Modify csproj
2. Run NuGet restore
3. Build project
4. Copy DLL + dependencies manually
5. Restart Revit
```

**RevitDevTool (Automatic):**
```python
# /// script
# dependencies = ["pandas==1.5.3"]
# ///

import pandas  # ← Auto-installed by UV resolver
# Just write code, dependencies resolved automatically
```

### 2. File Watcher + Hot Reload

**RevitAddinManager (Restart Required):**
```
1. Edit code
2. Build DLL
3. Copy to add-ins folder
4. Restart Revit (30+ seconds)
5. Test changes
```

**RevitDevTool (Instant):**
```
1. Edit code
2. Save file
3. File watcher detects change
4. Hot reload applies (< 1 second)
5. Test changes
```

**Iteration speed:** RevitDevTool dev loop is **10-20x faster** due to no restart overhead.

---

## What RevitDevTool Removes

To achieve fast iteration, RevitDevTool eliminates features not needed in dev loop:

| Feature | RevitAddinManager | RevitDevTool | Why Removed? |
|---------|-------------------|--------------|--------------|
| **Ribbon UI** | ✅ Yes | ❌ No | Slows startup, not needed for scripts |
| **Custom menus** | ✅ Yes | ❌ No | Overhead, use simple file execution |
| **Event handlers** | ✅ Yes | ❌ No | Complexity, focus on direct execution |
| **Manifest files** | Required | ❌ No | File-based discovery simpler |
| **Installation** | Required | ❌ No | Share via Git, instant access |

**Result:** Faster startup, simpler workflow, focused on code execution only.

---

## When to Use What

### Use RevitAddinManager For:
- ✅ **Production add-ins** (shipping to users)
- ✅ **Long-term tools** (maintained over years)
- ✅ **Complex features** (multiple commands, ribbon UI)
- ✅ **Plugin distribution** (package + sell)

### Use RevitDevTool For:
- ✅ **Development iteration** (rapid testing)
- ✅ **Data analysis** (Python + pandas + automatic deps)
- ✅ **Quick fixes** (ad-hoc scripts)
- ✅ **Fast prototyping** (file watcher + hot reload)

---

## Dev Loop Comparison

### RevitAddinManager Cycle
```
Edit code → Build → Copy DLL → Restart Revit → Test
(~30-60 seconds per iteration)
```

### RevitDevTool Cycle
```
Edit code → Save → Hot reload → Test
(~1-2 seconds per iteration)
```

**Speed advantage:** RevitDevTool removes build/restart overhead → **20-30x faster iteration**.

---

## Summary

**RevitDevTool Key Advantages:**
1. ✅ **Auto dependency loading** - No manual NuGet/pip management
2. ✅ **File watcher + hot reload** - Instant changes without restart
3. ✅ **Removes unnecessary features** - No ribbons, menus, events → faster dev loop

**Best Practice:**
- Use RevitDevTool for development (fast iteration)
- Migrate to RevitAddinManager for production (if shipping to users)

---

## See Also

- [.NET Runtime](CodeExecute-DotNetRuntime.md) - How hot reload works
- [Python Runtime](CodeExecute-PythonRuntime.md) - Auto dependency resolution
- [vs pyRevit](CodeExecute-VsPyRevit.md) - Python execution comparison
