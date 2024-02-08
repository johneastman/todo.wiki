# Terminology
To avoid confusion between lists as an app construct and lists as a generic term for a collection of items, the latter will be referred to as "collections." For example, `ListsPage` refers to the page that displays todo lists, whereas `CollectionPageView` refers to the general concept of lists and is used in both `ListsPage` and `ItemsPage` views.

# Development Standards
* Use `interface` for object-oriented design (e.g., when a class implements an interface). Use `type` in other situations.

# Sections
I wanted to implement sections so the user could group items within a list. But this has proven to be more challenging than initially thought. I made two attempts to implement this feature, but both attempts ended in failure.

## First Attempt
Branch: [sectioned-lists](https://github.com/johneastman/todo/tree/sectioned-lists)

I created a separate data structure for sections. Instead of each list containing a list of items, each list contained a list of `Section` objects, and each `Section` object contained a list of items. The new data structure posed significant challenges for existing functionality, which either could not be implemented or was removed entirely. In hindsight, I've realized sections as a type of `Item` object provide much more flexibility in how users interact with their lists.

The work leading up to this decision has been saved for posterity in the branch named 

## Second Attempt
Branch: [update-items-sections](https://github.com/johneastman/todo/tree/update-items-sections)

Each `Item` object had an item type property to determine if it was a item or section. This worked better, but I ran into issues when trying to implement functionality for updating items within and adding items to sections. Challenges arose with trying to identify which section the user wanted to add items to and identifying where to add the new item based on the section's position and the user's desired new location (top of list, top of section, bottom of list, bottom of section).

## Proposed New Implementation
If I decide to implement sections in the future, I want to use an object-oriented approach:
1. Create an interface `ItemCell` that has a cell type property (`Item` or `Section`).
2. Create two objects, `Item` and `Section`, that inherit from that interface.
3. Create two separate components for each item cell and display one or the other based on the cell type.

# Standardizing the Export/Import Model
I originally wanted to standardize how data was imported and exported to handle data model changes, but changes to the model:
1. will not happen often
2. could involve significant changes that would be difficult to automate (for example, a previously-failed effort adding `Section` objects between `List` and `Item` objects).

Ultimately, whenever a change to the model happens, I'll need to manually handle that specific case for exporting and importing data.

# Collection View Header
The header text should be defined in the props that use `CollectionViewHeader`. This is because the header text for items relies on the type of list to calculate the total number of items, and passing a list type to `CollectionViewHeader` wouldn't make sense for lists (since a list of `List`s doesn't have a list type).