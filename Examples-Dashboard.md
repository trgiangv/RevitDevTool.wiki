# Example: Dashboard with WebView2

**Demo:** Full-featured dashboard with web UI  
**Script:** [`dashboard_script.py`](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/dashboard_script.py)  
**Time:** 3-5 minutes

![Python Dashboard](images/RevitDevTool_PythonDashboard.png)

---

## What It Demonstrates

- WebView2 UI with HTML/CSS/JS
- Revit data collection & analytics
- Backend ↔ Frontend communication
- Excel export with OpenPyXL

---

## Architecture Overview

```
dashboard_script.py         ← Entry point (PEP 723)
    ↓
revit_dashboard/runner.py   ← Main orchestrator
    ↓
├─ collect_model_elements() ← Revit API data collection
├─ build_analytics()        ← Polars/NumPy analysis
├─ show_dashboard()         ← Launch WebView2 window
└─ message_handlers         ← Backend logic for UI events
```

---

## Key Pattern: Entry Point

```python
# /// script
# dependencies = [
#     "polars==1.38.1",
#     "numpy==2.4.2",
#     "openpyxl==3.1.5",
# ]
# ///

from revit_dashboard.runner import main

if __name__ == "__main__":
    main()
```

**What happens:**
1. Dependencies auto-installed (first run)
2. Imports `runner.py` from package
3. Calls `main()` to launch dashboard

---

## Key Pattern: Data Collection

```python
def collect_model_elements():
    """Extract all elements from Revit model"""
    doc = __revit__.ActiveUIDocument.Document
    collector = FilteredElementCollector(doc)
    elements = list(collector.ToElements())
    
    # Transform to data models
    return [
        ElementModel(
            id=el.Id.IntegerValue,
            name=el.Name,
            category=el.Category.Name if el.Category else "Unknown",
        )
        for el in elements
    ]
```

**Processing:**
- Scans entire model (~2-3 seconds for large projects)
- Converts to Python data structures
- Ready for analytics

---

## Key Pattern: WebView2 UI

```python
def show_dashboard(payload, handlers):
    """Launch dashboard window with WebView2"""
    
    # HTML content with embedded data
    html = f"""
    <!DOCTYPE html>
    <html>
    <head>
        <script>
            const data = {json.dumps(payload)};
        </script>
    </head>
    <body>
        <h1>Project: {payload['project_name']}</h1>
        <div id="charts"></div>
    </body>
    </html>
    """
    
    # Show window
    window = WebViewWindow(html, handlers)
    window.Show()
```

**Result:**
- Modern web UI inside Revit
- Charts, tables, interactive controls
- Real-time updates via message passing

---

## Key Pattern: Backend Communication

```python
# Frontend sends message
window.postMessage({
    type: "export_data",
    format: "excel"
});

# Backend receives message
def handle_export(message):
    format = message["format"]
    if format == "excel":
        export_to_excel(data)
        return {"success": True, "path": "output.xlsx"}
```

**Flow:**
```
UI Button Click → JavaScript → postMessage()
    ↓
Backend Handler → Process Request
    ↓
Return Result → JavaScript → Update UI
```

---

## Features Demonstrated

### 1. Analytics Dashboard
- Element count by category
- Family distribution
- Model warnings
- Memory usage analysis

### 2. Interactive Charts
- Bar charts (element counts)
- Pie charts (family distribution)
- Performance metrics
- Responsive design

### 3. Export Functionality
- Excel export with OpenPyXL
- Formatted worksheets
- Multiple sheets (elements, analytics, warnings)

### 4. Real-time Updates
- Click elements in Revit → Update dashboard
- Click chart → Highlight in 3D view
- Bidirectional synchronization

---

## Try It Yourself

1. **Load** folder: `source/RevitDevTool.PythonDemo/commands/`
2. **Execute** `dashboard_script.py`
3. **Wait** for data collection (~2-3 seconds)
4. **Explore** dashboard UI
5. **Click** export button to generate Excel

**Full source:** [`dashboard_script.py`](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/dashboard_script.py)

---

## Project Structure

```
RevitDevTool.PythonDemo/
├── commands/
│   └── dashboard_script.py       ← Entry point
├── revit_dashboard/
│   ├── runner.py                 ← Main logic
│   ├── data_collector.py        ← Revit API wrapper
│   ├── analytics.py             ← Polars analytics
│   ├── ui/
│   │   ├── window.py            ← WebView2 wrapper
│   │   └── assets/
│   │       ├── index.html
│   │       ├── styles.css
│   │       └── app.js
│   └── handlers/
│       ├── export_handler.py    ← Excel export
│       └── selection_handler.py ← Revit selection sync
```

---

## Related Examples

- **Data analysis** → [`data_analysis_script.py`](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/data_analysis_script.py)
- **Logging** → [`logging_format_script.py`](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/logging_format_script.py)
- **Visualization** → [`visualization_curve_script.py`](https://github.com/trgiangv/RevitDevTool/blob/master/source/RevitDevTool.PythonDemo/commands/visualization_curve_script.py)
