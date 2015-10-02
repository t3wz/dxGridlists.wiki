# Create

This function creates a new dx-gridlist.

> **You must pass dxGridlist as self**

### Syntax:

```lua
table dxGrid:Create ( int x, int y, int width, int height[, bool postGUI ] )
```

### Required Arguments

* **x:** absolute X coordinate of the gridlist
* **y:** absolute Y coordinate of the gridlist
* **width:** the width of the gridlist
* **height:** the height of the gridlist

### Optional Arguments

* **postGUI:** A bool representing whether the text should be drawn on top of or behind any ingame GUI

### Returns

A table (which you've to use in the other methods) or nil if invalid parameters were specified