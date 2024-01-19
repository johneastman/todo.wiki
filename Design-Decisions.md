# Sections
My attempt to implementing sections as separate data structure instead of a type of item was a failure. The new data structure posed significant challenges for existing functionality, which either could not be implemented or was removed entirely. In hindsight, I've realized sections as a type of `Item` object provide much more flexibility in how users interact with their lists.

The work leading up to this decision has been saved for posterity in the branch named [sectioned-lists](https://github.com/johneastman/todo/tree/sectioned-lists).