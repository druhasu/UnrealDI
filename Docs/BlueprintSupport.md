# Blueprint support

UnrealDI can inject dependencies into Blueprint classes as well as C++ classes.

Blueprint support is provided by the `UnrealDIEditor` module in the editor through the custom `UK2Node_InitDependencies` node, and by `UUnrealDIBlueprintLibrary` at runtime.

## InitDependencies node

Use the **Init Dependencies** node in a Blueprint graph to declare dependencies that should be injected into that Blueprint. It is the Blueprint equivalent of the native [`InitDependencies`](RequestingDependencies.md#initdependencies) method. The node is available in the **Dependency Injection** category of the Blueprint context menu.

The node acts as an event: it has a "then" execution output pin and one output pin for each dependency. Connect its execution pin to the logic that should run after dependencies have been injected, and use its output pins to access the injected objects.

### Adding dependencies

Select the node, then in the **Details** panel add entries to its **Dependencies** array and pick the class or interface to receive for each entry. Each entry adds an output pin to the node:

* A `UObject` class produces an object pin of that class.
* A `UInterface` produces an interface pin of that interface.

The class picker filters out Blueprint generated classes, Blueprint function libraries, and unloaded Blueprints. The picker also has two filter options that are persisted across sessions:

* **Show only project classes** (enabled by default) — hides engine and plugin classes.
* **Show only interfaces** (enabled by default) — shows only interfaces. Disable it if you want to request concrete `UObject` classes.

You can change these options directly from the class picker to access other classes.

### How injection calls the node

When Blueprint class is compiled, the node expands into a Blueprint function named `InitDependencies_<BlueprintClassName>` that receives the selected dependencies as parameters. When the Container injects an object of that Blueprint class, it:

1. Finds the generated `InitDependencies_<BlueprintClassName>` function on the object's class.
2. Resolves each dependency from the Container: object dependencies by class, interface dependencies by interface class.
3. Calls the generated function, which invokes your Blueprint logic connected to the **Init Dependencies** node.

This works both when the object is created by the Container (for example, registered with [`FromBlueprint`](ContainerConfiguration.md#registertype)) and when injection is triggered manually on an existing object via [`IInjector`](BuiltinServices.md#iinjector).

Native `InitDependencies` and Blueprint `InitDependencies` are independent: if a C++ base class defines a native `InitDependencies` method, it is called first, then the Blueprint `InitDependencies` event is called.

### One node per Blueprint

Only one **Init Dependencies** node is allowed per Blueprint. The node cannot be duplicated, it can only be pasted into Blueprints that do not already have one, and the context menu action is hidden once a node exists in the Blueprint.

### Inheritance

A Blueprint class inherits dependencies declared by its parent Blueprint classes. The **Init Dependencies** node in a derived Blueprint:

* Shows dependency pins inherited from parent Blueprint classes in addition to its own dependencies.
* In the Details panel, lists parent Blueprint dependencies in a separate category per Blueprint class. Parent dependencies are displayed as read-only ("From Container") and are configured in the parent Blueprint.
* When compiled, calls the parent Blueprint's `InitDependencies_<ParentClassName>` function first, passing the inherited dependency parameters, and then executes the derived Blueprint's own logic.

If the parent Blueprint class does not define an **Init Dependencies** node, the search continues up the Blueprint class hierarchy.

## Try Init Dependencies

The `UUnrealDIBlueprintLibrary::TryInitDependencies` Blueprint function (shown as **Try Init Dependencies** in the **Dependency Injection** category) lets you inject dependencies into an existing object from Blueprint code.

```cpp
UUnrealDIBlueprintLibrary::TryInitDependencies(Object);
```

In Blueprints, place the **Try Init Dependencies** node and pass the target object (or leave Target hidden and use default self). It performs the following:

1. Gets the `UWorld` of the target object.
2. Looks up the Container associated with that World.
3. Resolves [`IInjectorProvider`](ExtensionServices.md#iinjectorprovider) from that Container and gets an [`IInjector`](BuiltinServices.md#iinjector) for the target object.
4. Calls [`Inject`](BuiltinServices.md#inject) on the target, which invokes its native and Blueprint `InitDependencies` (see [How injection calls the node](#how-injection-calls-the-node)).

If no Container is associated with the World, nothing happens. The World/Container association is managed by [`FInjectOnConstruction`](ExtensionServices.md#finjectonconstruction). To associate a Container with a World from C++, call:

```cpp
FInjectOnConstruction::SetContainerForWorld(World, Container);
```

and remove the association with:

```cpp
FInjectOnConstruction::ClearContainerForWorld(World);
```

A custom `IInjectorProvider` can be registered in the Container to control which injector is used for construction-time and `TryInitDependencies` injection. See [Extension services](ExtensionServices.md#iinjectorprovider).

## Registering Blueprint classes in the Container

To resolve Blueprint classes through the Container, register a native base class or a native type and substitute the Blueprint class with [`FromBlueprint`](ContainerConfiguration.md#registertype):

```cpp
Builder.RegisterType<UTestBlueprintInitDependencies>()
    .FromBlueprint(BlueprintClass);
```

The Blueprint class must be derived from the registered type. The **Init Dependencies** node can be used on Blueprint classes with or without a native base class, as long as the Container resolves dependencies required by the node.

For the full registration API, see [Container configuration](ContainerConfiguration.md#registertype).
