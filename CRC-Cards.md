Our CRC cards are shown below:

# Inventory
##  InventoryActivity:
> ### Responsibilities:
> > * Display the list of items in the user interface.
> > * Handle user interactions within the inventory view, such as item selection and deletion.
> > * Communicate with the InventoryController to update the item list.

> ### Collaborations
> > * InventoryController
> > * Item Class


## InventoryController:
> ### Responsibilities:
> > * Tell the database to add and delete items.
> > * Manage inventory-related operations.
> > * Interface with the database for adding and deleting operations.


##  InventoryDB:
> ### Responsibilities:
> > * Add items to the database.
> > * Delete items from the database

> ### Collaborations
> > * InventoryController






# Item
>### Responsibilities:
>>* Store the name of the item.
>>* Store the description of the item.
>>* Store the manufacturer of the item.
>>* Store the model of the item.
>>* Store a collection of keywords or labels associated with the item for categorization or searching.
>>* Store the serial number of the item if available.

> ### Collaborations
> > * Item Class


# Sorting/Filtering

# Users
