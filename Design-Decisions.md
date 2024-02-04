# Terminology
To avoid confusion between lists as an app construct and lists as a generic term for a collection of items, the latter will be referred to as "collections." For example, `ListsPage` refers to the page that displays todo lists, whereas `CollectionPageView` refers to the general concept of lists and is used in both `ListsPage` and `ItemsPage` views.

# Development Standards
* Use `interface` for object-oriented design (e.g., when a class implements an interface). Use `type` in other situations.

# Sections
My attempt to implementing sections as separate data structure instead of a type of item was a failure. The new data structure posed significant challenges for existing functionality, which either could not be implemented or was removed entirely. In hindsight, I've realized sections as a type of `Item` object provide much more flexibility in how users interact with their lists.

The work leading up to this decision has been saved for posterity in the branch named [sectioned-lists](https://github.com/johneastman/todo/tree/sectioned-lists).

# Standardizing the Export/Import Model
I originally wanted to standardize how data was imported and exported to handle data model changes, but changes to the model:
1. will not happen often
2. could involve significant changes that would be difficult to automate (for example, a previously-failed effort adding `Section` objects between `List` and `Item` objects).

Ultimately, whenever a change to the model happens, I'll need to manually handle that specific case for exporting and importing data.

# Collection View Header
The header text should be defined in the props that use `CollectionViewHeader`. This is because the header text for items relies on the type of list to calculate the total number of items, and passing a list type to `CollectionViewHeader` wouldn't make sense for lists (since a list of `List`s doesn't have a list type).