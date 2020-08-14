`PassiveSystem` that implementing the `JsonSerializer` interface reads and writes components in Json (through jsonbeans library).

On its constructor, the member variable `Map<String, Class<? extends Component>> componentClasses` is loaded with all the component **classes**, calling the system as follow `componentSystem.getBy(ComponentSystem.Visibility.SERVER)`.

The `read()` and `write()` method are implemented, as to read and write components with Json.

[<< Back to Server Systems](https://github.com/ao-libre/finisterra/wiki/Server-Systems)

