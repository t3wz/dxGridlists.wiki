# AddItem

Similar to guiGridListAddRow + guiGridListSetItemText this function allows you to add items/rows to a column.

### Syntax:

```lua
int Gridlist:AddItem ( int columnIndex, string title[, mixed data, int red, int green, int blue ] )
```

### Required Arguments

* **columnIndex:** the column which you want to add item to
* **title:** the text of the item

### Optional Arguments

* **data:** The data you wish to set to the item.
* **red:** The amount of red in the color (0-255).
* **green:** The amount of green in the color (0-255).
* **blue:** The amount of blue in the color (0-255).

### Returns

The item id if it was successfully added false otherwise.