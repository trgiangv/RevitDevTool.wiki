# Visualization Module

**3D geometry display system using DirectContext3D transient rendering.**

Display Revit geometry (curves, faces, solids, meshes, points, bounding boxes) directly in the active 3D view without creating model elements or affecting the Revit database.

---

## 📚 Documentation

### User Guides
- [Geometry Types](Visualization-GeometryTypes.md) - Supported geometry types

### Integration
- [Trace Geometry](Visualization-TraceGeometry.md) - Integration with logging system

---

## ⚡ Quick Start

### Python: Visualize Geometry

See [visualization_curve_script.py](../../source/RevitDevTool.Dashboard/commands/visualization_curve_script.py):

```python
from Autodesk.Revit.DB import Line, XYZ

# Create geometry
start = XYZ(0, 0, 0)
end = XYZ(10, 10, 0)
line = Line.CreateBound(start, end)

# Print geometry object - displays in 3D view
print(line)
# Line appears immediately in active 3D view
```

**More examples:**
- [visualization_xyz_script.py](../../source/RevitDevTool.Dashboard/commands/visualization_xyz_script.py) - Point visualization
- [visualization_curve_script.py](../../source/RevitDevTool.Dashboard/commands/visualization_curve_script.py) - Curve and edge visualization
- [visualization_solid_script.py](../../source/RevitDevTool.Dashboard/commands/visualization_solid_script.py) - Solid and face visualization

### C#: Visualize with TraceGeometry

See [RevitDevTool.Test/CurveVisualization.cs](../../source/RevitDevTool.Test/CurveVisualization.cs):

```csharp
using Autodesk.Revit.DB;
using RevitDevTool.Visualization;

// Create geometry
XYZ start = XYZ.Zero;
XYZ end = new XYZ(10, 10, 0);
Line line = Line.CreateBound(start, end);

// Display
TraceGeometry.Show(line);
```

**More examples:**
- [XYZVisualization.cs](../../source/RevitDevTool.Test/XYZVisualization.cs) - Point visualization
- [CurveVisualization.cs](../../source/RevitDevTool.Test/CurveVisualization.cs) - Curve visualization
- [SolidVisualization.cs](../../source/RevitDevTool.Test/SolidVisualization.cs) - Solid visualization
- [FaceVisualization.cs](../../source/RevitDevTool.Test/FaceVisualization.cs) - Face visualization
- [MeshVisualization.cs](../../source/RevitDevTool.Test/MeshVisualization.cs) - Mesh visualization

---

## 🎨 Supported Geometry Types

### 1. Curves
- **Line** - Straight line segments
- **Arc** - Circular arcs
- **Ellipse** - Elliptical arcs
- **NurbSpline** - Spline curves
- **HermiteSpline** - Hermite splines
- **CurveLoop** - Closed curve loops
- **PolyLine** - Multi-segment polylines

### 2. Faces
- **PlanarFace** - Flat faces
- **CylindricalFace** - Cylindrical surfaces
- **ConicalFace** - Conical surfaces
- **RevolvedFace** - Revolved surfaces
- **RuledFace** - Ruled surfaces

### 3. Solids
- **Solid** - 3D solid geometry
- Displays edges, faces, and vertices

### 4. Meshes
- **Mesh** - Triangulated mesh geometry
- Supports vertex colors
- Custom shading

### 5. Points & Boxes
- **XYZ** - Individual points
- **BoundingBoxXYZ** - Bounding boxes

See: [Complete Geometry Types Reference](Visualization-GeometryTypes.md)

---

## 🔧 Features

### 1. Transient Rendering
- No model elements created
- No Revit database modifications
- Appears only in active session
- Automatic cleanup

### 2. DirectContext3D
- Hardware-accelerated rendering
- High performance
- Real-time updates
- Smooth interaction

### 3. Color & Style
- Custom colors per geometry
- Transparency support
- Line width control
- Material properties

### 4. Integration
- Works with Python scripts
- C# extension methods
- Automatic via `print(geometry)` in Python
- Manual via `TraceGeometry.Show()` in C#

### 5. Multiple Geometries
- Display multiple objects simultaneously
- Clear all with single command
- Selective removal
- Grouped display

---

## 🎯 Common Use Cases

### Visualize Analysis Results

```python
from Autodesk.Revit.DB import FilteredElementCollector, Wall

doc = __revit__.ActiveUIDocument.Document
walls = FilteredElementCollector(doc).OfClass(Wall)

# Visualize wall centerlines - print geometry objects
for wall in walls:
    curve = wall.Location.Curve
    print(curve)
```

### Debug Geometry Creation

```python
from Autodesk.Revit.DB import Line, XYZ

# Test line creation
points = [XYZ(0, 0, 0), XYZ(10, 0, 0), XYZ(10, 10, 0), XYZ(0, 10, 0)]

for i in range(len(points) - 1):
    line = Line.CreateBound(points[i], points[i + 1])
    print(line)
    # Verify each line visually
```

### Highlight Elements

```python
from Autodesk.Revit.DB import FilteredElementCollector, Wall

# Find walls by criteria
walls = FilteredElementCollector(doc).OfClass(Wall).ToElements()
target_walls = [w for w in walls if w.WallType.Name == "Interior - Partition"]

# Highlight by printing geometry
for wall in target_walls:
    print(wall.Location.Curve)
```

### Display Bounding Boxes

```python
from Autodesk.Revit.DB import FilteredElementCollector, Room

rooms = FilteredElementCollector(doc).OfClass(Room).ToElements()

for room in rooms:
    bbox = room.get_BoundingBox(None)
    if bbox:
        print(bbox)
```

---

## ⚡ Performance Tips

### 1. Batch Display
Display multiple geometries in single operation:
```python
geometries = [line1, line2, line3, line4]
for geom in geometries:
    print(geom)
```

### 2. Clear When Done
Remove visualization after analysis:
```python
# Clear all displayed geometry
TraceGeometry.Clear()
```

### 3. Limit Complexity
- Avoid displaying thousands of objects
- Use representative samples
- Simplify complex meshes

### 4. Use Appropriate Types
- Use Lines instead of complex curves when possible
- Use BoundingBoxXYZ for quick previews
- Simplify Solids to Faces when detail not needed

---

## 🖥️ UI Features

### Geometry Count Badge
The **Clear Geometry** button displays a live count badge showing the number of geometry objects currently visualized:
- Badge updates in real-time as geometries are added
- Shown as a colored indicator on the button
- Click "Clear Geometry" to remove all visualized objects
- Located in the main toolbar of TraceLogPage

---

## 🛠️ Technical Details

For developers extending the visualization system:


---

## 📖 Related Modules

- [Logging Module](Logging-Overview.md) - Trace capture and output
- [CodeExecute Module](CodeExecute-Overview.md) - Code execution framework
- [Home](Home.md) - Main documentation hub

---

**Rendering:** DirectContext3D (hardware-accelerated)  
**Performance:** Real-time (60 FPS)  
**Revit Support:** 2022-2026
