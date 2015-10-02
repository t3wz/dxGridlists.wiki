# AddItem

Similar to guiGridListAddRow + guiGridListSetItemText this function allows you to add items/rows to a column.

### Syntax:

```lua
int Gridlist:AddItem ( int columnIndex, string title[, mixed data ] )
```

### Required Arguments

* **columnIndex:** the column which you want to add item to
* **title:** the text of the item

### Optional Arguments

* **data:** The data you wish to set to the item.

### Returns

The item id if it was successfully added false otherwise.