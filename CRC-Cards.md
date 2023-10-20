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

> ### Collaborations
> > * Inventory
> > * InventoryDB
> > * InventoryActivity
> > * EditActivity




##  InventoryDB:
> ### Responsibilities:
> > * Add items to the database.
> > * Delete items from the database

> ### Collaborations
> > * InventoryController





# Item

## Item Class
>### Responsibilities:
>>* Store the name of the item.
>>* Store the description of the item.
>>* Store the manufacturer of the item.
>>* Store the model of the item.
>>* Store a collection of keywords or labels associated with the item for categorization or searching.
>>* Store the serial number of the item if available.

> ### Collaborations
> > * InventoryActivity
> > * ViewActivity
> > * InventoryController

## ScanActivity
> ### Responsibilities:
> > * Handle scanning functionality to capture item information.
> > * Collaborate with the "Item" class to provide scanned item details

> ### Collaborations
> > * Collaborates with the "Item" class to capture item details during scanning.
> > * May interact with other parts of the application, such as displaying scanned item information in the user interface






## ViewActivity:
> ### Responsibilities:
> > * Display item photo
> > * Display the item values from InventoryController
> > * Displays a button that allows the user to return to the InventoryActivity
> > * Display a button that lets the user edit this item in EditActivity
> ### Collaborations
> > * Item
> > * InventoryController
> > * EditActivity
> > * InventoryActivity

## EditActivity
> ### Responsibilities:
> > * Displays button that lets user cancel the edit and return to ViewActivity
> > * Allow users to edit the photo of an item
> > * Allows users to edit the values of the item
> > * Displays a confirm button which lets the user confirm changes and return to InventoryActivity
> > * Displays a delete button that lets the user delete the item and returns to InventoryActivity
> ### Collaborations
> > * Item
> > * InventoryController
> > * ViewActivity
> > * InventoryActivity


# Sorting/Filtering
## SortFilterFragment:
### Responsibilities:
> > * Display user interface elements for sorting and filtering items.
> > * Capture user preferences for sorting and filtering.
> > * Communicate with the SortingAndFiltering class to apply sorting and filtering to the item list.
### Collaborators:
> > * SortFilterClass
> > * InventoryActivity
> > * InventoryController
## SortFilterClass:
### Responsibilities:
> > * Implement the core logic for sorting and filtering the list of items.
> > * Apply user-defined sorting criteria to the item list, such as sorting by date, description, make, or estimated value.
> > * Apply user-defined filtering criteria, such as filtering by date range, description keywords, or make.
> > * Ensure that the item list remains up to date based on user interactions and changes in the sorting and filtering criteria.
### Collaborators:
> > * SortFilterClass
> > * InventoryController

## Tag Class:
### Responsibilities:
> > * Represent a tag with its name and unique identifier.
> > * Allow the creation and management of tags.
> > * Support associating and removing tags with items.
> > * Provide methods for retrieving items associated with a specific tag.
> > * Enable the listing of all available tags.
### Collaborators
> > * InventoryController
> > * InventoryActivity
> > * Item

# Users
##  ProfileActivity:
> ### Responsibilities:
> > * Display user profiles.
> > * Allow users to view and edit profile information.
> > * Name (Store and manage user names).
> > * Image (manage user profile photos).


> ### Collaborations
> > * None


#  Login/Signup:
##  Login/SignupActivity:
> ### Responsibilities:
> > * Manage user authentication (login and signup).
> > * Navigate between login and signup screens.


> ### Collaborations
> > * ProfileActivity


