## Previous Features
* Import and Export pages functionality removed in [this commit](https://github.com/johneastman/todo/commit/edea7662fae08ff5196b44332016cce26789216f). Those features were removed after an API was created to store data in the cloud.
* [This commit](https://github.com/johneastman/todo/commit/9a2057b1917fdb755e847a0035733668f589ff11#diff-160b2590964a24e07144d14fabcc65c2d080c70128eca667934f1061644b2690) removed the `react-native-reanimated` mock to resolve this error:
    ```
    TypeError: Cannot set property setGestureState of [object Object] which has only a getter.
    ```
    Additional resource can be found [here](https://github.com/computerjazz/react-native-draggable-flatlist/blob/main/tests/index.test.js).
* I considered adding left-handed mode for accessibility, but I decided not to implemented it since I don't need it. However I'm keeping a reference to that task [here](https://github.com/johneastman/todo/issues/7) in case I decide to revive the effort.
* [Move items](https://github.com/johneastman/todo/commit/cca5b8ab5f74e945ca4f08f868b4be6fa6dde42c) functionality was reduced to only allow moving/copying items from the current list into other lists after checkboxes were removed from items.

## Testing
The UI tests have become messy and confusing. I'm not convinced some of the tests are actually testing what should be being tested. I want to improve the quality of the UI tests to ensure they are robust. However, there are limitations with the testing framework that prevent me from writing good tests.

There are also a lot of tests missing that should be created.

## Feature ideas

### Projects
Allow the user to create projects with items associated with those projects. The user will be able to add the items in a project to a list.

#### Model
* name: string
* notes: string
* items: Item[]

#### Development Considerations
* If two projects contain the same items, and both projects' items are added to the same list, the same items should be combined via adding both items' quantities. Items are considered the same if their names match.

### Advanced List Filtering
These are ideas for additional filter criteria for list actions. There is currently no need for these, but I want them documented in case that changes:
* Filter on default position for new items: "top" or "bottom"
* Is locked
* Is unlocked
* Items
    * List contains no items
    * List contains items
    * All items in list are complete
    * All items in list are incomplete
    * All items are locked
    * All items are unlocked
    * Quantity is 0
    * Quantity is greater than 0
    * All items are complete
    * All items are incomplete

To complete this, I'd want to refactor the actions interface. If I used an interface, I could provide a text box for the user to input raw SQL/database queries.

### Left-Handed Mode
Allow the user to choose left-hand or right-hand mode. This will change the location of UI elements. 

I've considered implementing my own navigation functionality instead of using react-navigation, which might make this easier. One of the big problems is moving the back arrow to the other side of the screen (not sure if this is possible with `react-navigation`).

This task would involve significant complexity.
