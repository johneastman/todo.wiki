* Import and Export pages functionality removed in [this commit](https://github.com/johneastman/todo/commit/edea7662fae08ff5196b44332016cce26789216f). Those features were removed after an API was created to store data in the cloud.
* [This commit](https://github.com/johneastman/todo/commit/9a2057b1917fdb755e847a0035733668f589ff11#diff-160b2590964a24e07144d14fabcc65c2d080c70128eca667934f1061644b2690) removed the `react-native-reanimated` mock to resolve this error:
    ```
    TypeError: Cannot set property setGestureState of [object Object] which has only a getter.
    ```
    Additional resource can be found [here](https://github.com/computerjazz/react-native-draggable-flatlist/blob/main/tests/index.test.js).