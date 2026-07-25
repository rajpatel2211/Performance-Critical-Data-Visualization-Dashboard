# Performance-Critical Data Visualization Dashboard

A real-time performance monitoring dashboard with live data visualization, built for the Frontend R&D Assignment.

## 🚀 Live Demo

**[View Live Dashboard](https://github.com/rajpatel2211/Performance-Critical-Data-Visualization-Dashboard/)**

> **Note:** If GitHub Pages shows a 404 error, please wait 2-3 minutes for deployment. Alternatively, you can view the `index.html` file directly from the repository.

---

## 📊 Features

### Real-time Monitoring
- **Live KPI Cards**: Throughput, P95 Latency, Data Points/sec, CPU Usage
- **Streaming Charts**: Line chart (throughput trends), Bar chart (memory usage)
- **Error Distribution**: Doughnut chart showing error types (4xx, 5xx, Timeout, Success)
- **Service Health Table**: Real-time status for 5 services with color indicators

### Performance Optimizations
- **60 FPS Rendering**: Smooth animations with `<16ms` frame time
- **Animation-free Updates**: Uses `update('none')` for chart refreshes
- **Batch DOM Updates**: Minimizes reflow and repaint operations
- **Efficient Data Structure**: Shift/push array operations for O(1) performance

### Technical Stack
- **HTML5** - Semantic structure
- **CSS3** - Flexbox/Grid, responsive design
- **JavaScript (ES6)** - Clean, modern code
- **Chart.js v4.4.0** - Lightweight charting library
- **FontAwesome v6** - Professional icons
- **Google Fonts (Inter)** - Modern typography

---

## 🛠️ How to Run Locally

### Option 1: Direct Browser
1. Download the `index.html` file
2. Double-click to open in your browser

### Option 2: VS Code with Live Server
1. Install the "Live Server" extension
2. Open the project folder in VS Code
3. Right-click `index.html` → "Open with Live Server"

### Option 3: Python HTTP Server
```bash
# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
