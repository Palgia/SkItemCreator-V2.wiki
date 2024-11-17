# Get started

SkItemCreatorV2 features a complete API to use in your Skripts!

All functions can be found in **functions.sk** inside SkItemCreatorV2's folder.


# Get ID of an item
```
SKICInternalNameOfItem(i: item)
```
Returns the SkItemCreator ID of an item.

# Get the item category
```
SKICItemCategoryFromID(id: string)
```
Returns the item-category of the provided item's ID.

# Get an item from an ID
```
SKICGetItemFromID(id: string)
```
Returns the item from the given ID.

# Import an item
```
SKICImportItem(i: item, id: string)
```
Register an item inside the admin GUI. Set ID to the ID you want to set for your item.

# Get all items in a category
```
SKICAllItemsOfCategory(category: string)
```
Returns all items inside the given category.

# Remove an imported item
```
SKICRemoveImportedItem(id: string)
```
Removes an imported item.

# Get rarity
```
SKICGetRarity(i: item)
```
Returns the rarity of the given item.

# Random generate an item
```
SKICRandomGenerate(itemid: string)
```
Returns an item with random generated stats (Needs SkRPG)