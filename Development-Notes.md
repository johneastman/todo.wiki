* Import and Export pages functionality removed in [this commit](https://github.com/johneastman/todo/commit/edea7662fae08ff5196b44332016cce26789216f). Those features were removed after an API was created to store data in the cloud.
* [This commit](https://github.com/johneastman/todo/commit/9a2057b1917fdb755e847a0035733668f589ff11#diff-160b2590964a24e07144d14fabcc65c2d080c70128eca667934f1061644b2690) removed the `react-native-reanimated` mock to resolve this error:
    ```
    TypeError: Cannot set property setGestureState of [object Object] which has only a getter.
    ```
    Additional resource can be found [here](https://github.com/computerjazz/react-native-draggable-flatlist/blob/main/tests/index.test.js).
* I considered adding left-handed mode for accessibility, but I decided not to implemented it since I don't need it. However I'm keeping a reference to that task [here](https://github.com/johneastman/todo/issues/7) in case I decide to revive the effort.

## Feature ideas

### Projects
Allow the user to create projects with items associated with those projects. The user will be able to add the items in a project to a list.

#### Model
* name: string
* notes: string
* items: Item[]

#### Development Considerations
* If two projects contain the same items, and both projects' items are added to the same list, the same items should be combined via adding both items' quantities. Items are considered the same if their names match.