# Resistor Color Code Converter

## How This Code Was Written - Technical Documentation

### Project Overview

This application was built to help electronics enthusiasts and students quickly convert between resistor color codes and resistance values. The code uses Python's tkinter library for the GUI and custom canvas drawing for the resistor visualization.

### Architecture Decision

The application follows an object-oriented approach with a single main class `ResistorColorCode` that handles:
- GUI layout and styling
- Color code conversions
- Visual resistor rendering
- Event handling

### Key Design Choices

#### 1. Custom Rounded Corners
Instead of using standard tkinter rectangles with sharp corners, I implemented a custom `RoundedCanvas` class that draws polygons with rounded corners. This creates a modern, professional look.

```python
def create_rounded_rect(canvas, x1, y1, x2, y2, radius=20, **kwargs):
    # Calculates points for a rounded rectangle polygon
    # Uses trigonometry to create smooth corners
