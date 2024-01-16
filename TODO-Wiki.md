# Design Decisions

## List Sections
There are two styles of lists:
* List that supports sections
* List that does not support sections

When creating a list, the user choose their preferred style via a checkbox on the edit/add list modal. When checked, the list created will support sections. When not checked, the list will not support sections.

### When sections are not supported
* The primary section header will not be displayed
* The user will not be able to add new sections
    * The item type (section or item) dropdown in the add/update list modal is not displayed)
    * STILL UNDER CONSIDERATION: alternatively, allow adding sections, but doing so automatically updates the list to support sections, which would make the primary 
* When updating a list to support sections:
    * Allow user to add sections when creating
    * Display primary section header

### When sections are supported
* Display all section headers including the primary section header
* Allow the user to add new sections
* When updating a list to no longer support sections:
    * Display an error message notifying the user all sections will be deleted
    * move all items into the primary section
    * Delete all sections except the primary section
