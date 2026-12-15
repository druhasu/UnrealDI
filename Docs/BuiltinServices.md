# Built-in services

Every `UObjectContainer` registers itself as three built-in services:

* `IResolver`
* `IInjector`
* `IInjectorProvider`

These services are always available for resolution from the Container, and they can also be injected into any object as dependencies. The Container implements all three interfaces, so resolving them returns the Container itself (the exact same object is returned for all three services).

For registration and scope rules see [Container configuration](ContainerConfiguration.md). For customizing the Container's behavior with your own implementations, see [Extension services](ExtensionServices.md).

## IResolver

`IResolver` provides methods for resolving objects and collections of objects by type. `UObjectContainer` implements this interface, and it is the primary way to obtain dependencies from the Container.

### Resolve

`Resolve<T>()` / `Resolve(UClass*)` returns an instance of the requested type:

```cpp
UMockReader* Reader = Container->Resolve<UMockReader>();
TScriptInterface<IReader> ReaderInterface = Container->Resolve<IReader>();
```

* For a concrete `UObject` type, the result is a raw pointer to the object.
* For an interface type, the result is a `TScriptInterface<T>`.
* If a type is registered more than once, the most recently registered one is returned (see [visibility operations](ContainerConfiguration.md#combining-operations)).
* Resolving an unregistered `UObject`-derived type auto-creates it (see [Auto registration](ContainerConfiguration.md#auto-registration)). Resolving an unregistered interface triggers a `check()` failure.

### ResolveAll

`ResolveAll<T>()` / `ResolveAll(UClass*)` returns all registered instances of the requested type as a `TObjectsCollection<T>`:

```cpp
TObjectsCollection<IReader> Readers = Container->ResolveAll<IReader>();
```

The collection contains objects from each registration. For [nested Containers](ContainerConfiguration.md#nested-containers), objects from the parent Container are returned first, then objects from the nested Container. `ResolveAll` requires at least one registration of the type and triggers a `check()` failure if none exists. See [`TObjectsCollection<>`](RequestingDependencies.md#tobjectscollection) for collection API details.

### ResolveFactory

`ResolveFactory<T>()` / `ResolveFactory(UClass*)` returns a `TFactory<T>` for the type. Calling the factory resolves a new object of the same type; the factory is bound to the Container and becomes invalid if the Container is destroyed. See [`TFactory<>`](RequestingDependencies.md#tfactory) for details.

```cpp
TFactory<IReader> Factory = Container->ResolveFactory<IReader>();
TScriptInterface<IReader> Reader = Factory();
```

### TryResolve, TryResolveAll, TryResolveFactory

The `Try...` variants are non-asserting counterparts of the methods above:

* `TryResolve<T>()` returns `nullptr` (or an empty `TScriptInterface`) when the requested interface is not registered.
* `TryResolveAll<T>()` returns an empty `TObjectsCollection<T>` when there are no registrations.
* `TryResolveFactory<T>()` returns an invalid `TFactory<T>` when the type is not registered.

`TryResolve<T>()` on an unregistered `UObject`-derived class still auto-creates the object, just like `Resolve`. `TryResolveAll` only returns explicitly registered objects.

### IsRegistered

`IsRegistered<T>()` / `IsRegistered(UClass*)` returns `true` if the type is registered in the Container or in any of its parent Containers. It does not report types that would only be auto-created on resolution.

### InvokeWithDependencies

`InvokeWithDependencies` invokes a callable, resolving its arguments from the Container using the same dependency rules as `InitDependencies`:

```cpp
Container->InvokeWithDependencies([](UMockReader* Reader, TScriptInterface<IReader>&& ReaderInterface)
{
    // use resolved dependencies
});
```

Arguments are resolved and passed to the callable in the same way as dependencies of an `InitDependencies` method (see [Requesting dependencies](RequestingDependencies.md#initdependencies) and [InvokeWithDependencies](RequestingDependencies.md#invokewithdependencies)).

## IInjector

`IInjector` provides methods for injecting dependencies into already-created objects. Use it when you have an object that was not created by the Container and want to inject its dependencies.

```cpp
TScriptInterface<IInjector> Injector = Container->Resolve<IInjector>();
bool bInjected = Injector->Inject(MyObject);
```

### Inject

`Inject(UObject* Object)` injects dependencies into the given object:

* Calls native [`InitDependencies`](RequestingDependencies.md#initdependencies) if the object's class (or a base class) defines one.
* Calls Blueprint `InitDependencies` (the generated `InitDependencies_<ClassName>` function) if the object's class (or a base class) has an **Init Dependencies** node (see [Blueprint support](BlueprintSupport.md#how-injection-calls-the-node)).
* Returns `true` if either native or Blueprint `InitDependencies` was found and called, `false` otherwise.

Native `InitDependencies` is called before Blueprint `InitDependencies`. All dependencies are resolved from the Container on which `Inject` was called.

### CanInject

`CanInject(UClass* Class)` returns `true` if the class can be injected, i.e. if it has a native or Blueprint `InitDependencies` anywhere in its class hierarchy. It does not check whether the required dependencies are registered — resolving missing interfaces during `Inject` will still fail.

`CanInject` and `Inject` work with the exact class, derived C++ classes, classes whose dependencies are exposed by generated code, and Blueprint-derived classes.

## IInjectorProvider

`IInjectorProvider` decides which `IInjector` should be used to inject a given object.

```cpp
class UMyInjectorProvider : public UObject, public IInjectorProvider
{
    GENERATED_BODY()

public:
    TScriptInterface<IInjector> GetInjector(UObject* InjectTarget) const override
    {
        return SomeContainer;
    }
};
```

The Container implements `IInjectorProvider` and by default returns itself from `GetInjector`, so the object is injected from the same Container.

You can register your own `IInjectorProvider` implementation in the Container:

```cpp
Builder.RegisterInstance(MyInjectorProvider).As<IInjectorProvider>();
```

This customization is used by [`FInjectOnConstruction`](ExtensionServices.md#finjectonconstruction) and Blueprint's [**Try Init Dependencies**](BlueprintSupport.md#try-init-dependencies) node. When a Container is built, it registers itself as `IInjectorProvider` only if neither the Container nor its parent has a custom `IInjectorProvider` registration. This allows a parent Container's custom provider to be inherited by [nested Containers](ContainerConfiguration.md#nested-containers), while still allowing a nested Container to override it.

See [Blueprint support](BlueprintSupport.md#try-init-dependencies) and [Extension services](ExtensionServices.md#iinjectorprovider) for more details on usage.
