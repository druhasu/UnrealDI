# Container configuration

Before using the Container, you need to configure and build it. During configuration you register all classes, factories and instances that should be available in the Container.

Configuration is performed via `FObjectContainerBuilder`. It has several methods following [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface) pattern.

Each method allows you to register single class entry (or "type") and set some additional parameters.

In its simplest form, configuration looks like this:

```cpp
// create builder object
FObjectContainerBuilder Builder;

// register type USomeService that will be accessible by ISomeService interface
// and only a single instance will be created
Builder.RegisterType<USomeService>().As<ISomeService>().SingleInstance();

// ... add more registrations

// build the Container
UObjectContainer* Container = Builder.Build();
```

## Registration methods

### RegisterType

If a class is registered with `RegisterType` then the Container is responsible for creating objects of this class.

```cpp
Builder.RegisterType<USomeService>();
```

The class can be passed as a template parameter or as a `UClass*`:

```cpp
Builder.RegisterType(USomeService::StaticClass());
```

By default, the type is created using the [default instance factory](ExtensionServices.md#default-instance-factory) with [Transient](#lifetimes) lifetime. The type is also registered as itself unless you explicitly specify other type(s) with `As`, `AsSelf` or `ByInterfaces`.

You can override the concrete class that will be instantiated with `FromBlueprint`:

```cpp
Builder.RegisterType<UMockReader>().FromBlueprint(BlueprintClass);
Builder.RegisterType<UMockReader>().FromBlueprint(SoftClassPtr);
```

This is useful to substitute a C++ class with a Blueprint subclass (see [Blueprint support](BlueprintSupport.md#registering-blueprint-classes-in-the-container)). Both `TSubclassOf<T>` and `TSoftClassPtr<T>` overloads are supported. A soft class pointer is loaded only when an object is actually created.

### RegisterInstance

If you already have an instance of an object, you can register it with `RegisterInstance`. The Container will always return this exact object and will not create new ones.

```cpp
UMockReader* Reader = NewObject<UMockReader>();
Builder.RegisterInstance(Reader);
Builder.RegisterInstance(Reader).As<IReader>();
```

`RegisterInstance` does not support lifetime configuration (the instance already exists) and cannot be combined with `FromBlueprint`. The Container keeps a strong reference to the registered instance, so it will survive garbage collection while the Container is alive.

### RegisterFactory

If you want to create objects yourself, register a factory function with `RegisterFactory`. The function is called every time the dependency is resolved. Injection is performed on the returned object by the Container afterwards.

```cpp
Builder.RegisterFactory<UMockReader>([]()
{
    return NewObject<UMockReader>();
});
```

As with `RegisterType`, the type is registered as itself by default, and you can specify interfaces with `As`, `AsSelf`, or `ByInterfaces`. Note that the lifetime operations (`SingleInstance`, `WeakSingleInstance`) and `FromBlueprint` are not available for factory registrations. If you need a single instance produced by a custom factory, return the same object from the function or register that object with `RegisterInstance` instead.

### RegisterDefault

`RegisterDefault<T>()` registers the class default object (CDO) of `T`:

```cpp
Builder.RegisterDefault<USomeSettings>();
USomeSettings* Settings = Container->Resolve<USomeSettings>(); // returns GetMutableDefault<USomeSettings>()
```

The Container does not create anything and always returns the CDO. This is useful for accessing default configuration values without instantiating an object. Lifetime operations are not available for this registration method. As with other methods, you can specify interfaces using `As`, `AsSelf`, or `ByInterfaces`:

```cpp
Builder.RegisterDefault<USomeSettings>().As<ISomeSettings>();
```

## Visibility operations

The following fluent methods are available on `RegisterType`, `RegisterInstance`, `RegisterFactory`, and `RegisterDefault`. They control which types the registration can be resolved as.

If none of these methods is called, the registration is available only as its own implementation class (equivalent to `AsSelf()`).

### As

Registers the implementation as a specific interface or base class:

```cpp
Builder.RegisterType<USomeService>().As<ISomeService>();
Builder.RegisterType<USomeService>().As(ISomeService::StaticClass()); // runtime UClass* overload
```

For `RegisterType`, the implementation class must derive from or implement the specified type (checked at compile time for the template overload and with `check()` for the `UClass*` overload).

### AsSelf

Registers the implementation as its own class:

```cpp
Builder.RegisterType<USomeService>().As<ISomeService>().AsSelf();
```

### ByInterfaces

Registers the implementation as all interfaces it implements:

```cpp
Builder.RegisterType<USomeService>().ByInterfaces();
```

By default only the interfaces declared on the registered class itself are registered. Pass `EInterfaceSearchOptions::CurrentAndSuper` to also register interfaces implemented by base classes:

```cpp
Builder.RegisterType<USomeService>().ByInterfaces(EInterfaceSearchOptions::CurrentAndSuper);
```

### Combining operations

Visibility operations can be chained, and multiple registrations can target the same type.

```cpp
Builder.RegisterType<UMockReader>().As<IReader>().AsSelf().ByInterfaces();
```

When several registrations are available for the same type, `Resolve` returns the most recently registered one, while `ResolveAll` returns all of them in registration order. See [Requesting dependencies](RequestingDependencies.md#resolve) and [`IResolver`](BuiltinServices.md#iresolver) for resolution details.

## Lifetimes

Lifetime operations are available on `RegisterType` and (partially) on the other registration methods as noted above. In addition, the lifetime is implied by the registration method itself: `RegisterInstance` always returns the same instance, `RegisterFactory` calls your function on every resolve, and `RegisterDefault` returns the CDO.

### Transient

Transient is the default lifetime for `RegisterType`. A new object is created on every `Resolve`/`ResolveAll` call. The Container does not keep a reference to created objects, so they are subject to garbage collection when nothing else references them.

```cpp
Builder.RegisterType<USomeService>(); // Transient by default
```

### SingleInstance

`SingleInstance()` creates the object at most once and returns the same object on every resolve. The Container keeps a strong reference, so the object survives garbage collection for the lifetime of the Container.

```cpp
Builder.RegisterType<USomeService>().SingleInstance();
```

Pass `true` to create the instance immediately when the Container is built, rather than lazily on first resolve:

```cpp
Builder.RegisterType<USomeService>().SingleInstance(/* bAutoCreate = */ true);
```

Auto-creation happens during `Build`/`BuildNested`, after all registrations have been added, so injected dependencies are available.

Note that auto-created instances are only created for their own registration. Every call to a `Register...` method creates a separate registration with its own lifetime handler, and the auto-create step resolves each registration's own lifetime handler directly. It does not go through the normal type lookup that considers all registrations of an interface.

What this means in practice:

* If an interface has several registrations and only some of them use `SingleInstance(true)`, only those registrations are auto-created. Other registrations providing alternative implementations of the same interface are not created eagerly.
* A registration with `SingleInstance(true)` is auto-created even if it is "shadowed" by a later registration of the same interface. Normally `Resolve<IReader>()` would return the later registration (the most recently registered one), but the earlier registration's instance is still created after `Build`, because auto-creation is tied to that registration and not to the final resolver for the interface.
* A single registration exposed as multiple types (for example, `.As<IReader>().AsSelf()` or `.As<IReader>().As<IWriter>()`) uses one shared lifetime handler, so auto-creation creates only one object that is then returned for all of those types.
* Registering the same class multiple times as separate registrations creates separate lifetime handlers, so each `SingleInstance(true)` registration creates its own instance. Use a single registration with multiple `As`/`AsSelf` calls if you need one object shared between several types.

Auto-creation only applies to the registration marked with `SingleInstance(true)`. It does not eagerly resolve other registrations or interfaces, and it does not change lifetimes of transient or weak registrations. Dependencies injected into an auto-created object are resolved as usual (according to their own registrations or auto-registration rules).

### WeakSingleInstance

`WeakSingleInstance()` behaves like `SingleInstance()`, but the Container keeps only a weak reference. If the object is garbage collected because nothing else references it, a new instance is created on the next resolve.

```cpp
Builder.RegisterType<USomeService>().WeakSingleInstance();
```

## SetOuterForNewObjects

By default, objects created by the Container use the same Outer as the Container itself. `SetOuterForNewObjects` overrides this for all objects constructed by this Container:

```cpp
UObject* MyOuter = /* ... */;
Builder.SetOuterForNewObjects(MyOuter);
```

The outer is important for `AActor` and `UUserWidget` creation because the [default instance factory](ExtensionServices.md#default-instance-factory) needs a `UWorld` to spawn them. You can pass the Outer to `Build(Outer)` (for example, a `UGameInstance` or a `UWorld`), or override the Outer used for constructed objects independently with `SetOuterForNewObjects`. For custom creation logic see [`IInstanceFactory`](ExtensionServices.md#iinstancefactory).

For nested containers, if `SetOuterForNewObjects` is not called, the nested Container inherits the Outer of its parent Container. If it is called, the specified Outer is used for objects created by that nested Container only. Objects created by the parent Container keep using the parent's Outer, even when resolved through the nested Container.

## Auto registration

Types derived from `UObject` that are not explicitly registered can be resolved without registration. The Container creates an instance on demand, injects its dependencies, and returns it. Each resolve creates a new object (similar to Transient lifetime); nothing is cached by the Container.

```cpp
FObjectContainerBuilder Builder;
Builder.RegisterType<USomeService>(); // USomeService depends on UUnregisteredHelper
UObjectContainer* Container = Builder.Build();

USomeService* Service = Container->Resolve<USomeService>();
// UUnregisteredHelper was not registered, but it is created and injected automatically
```

Interfaces (`UInterface` subclasses) cannot be auto-created. Resolving an unregistered interface triggers a `check()` failure, so all interface registrations must be configured explicitly.

Auto-created types are constructed by the Container whose `Resolve` method was called. If you resolve from a nested (child) Container, the object is created by that nested Container, not by its parent. The object's dependencies are also resolved from that same nested Container, so it can use both the nested Container's own registrations and the registrations of its parent Containers.

Injection into a type requires its [`InitDependencies`](RequestingDependencies.md#initdependencies) method to be known to the Container. The UnrealDI build tool plugin automatically generates the required registration code for all `UObject` classes that declare `InitDependencies`, so dependencies are injected into auto-created types even when their headers are not included by the code that resolves them. Classes can opt out of this code generation with `UCLASS(meta=(NoInitDependencies))`.

Auto-registration is a resolution-time fallback, not a builder registration. `ResolveAll`/`TryResolveAll` only return explicitly registered objects, so an auto-created type is never included in collections (and `ResolveAll` will fail the "Type is not registered" check if there are no explicit registrations at all). Register the type in the builder if you need it in collections, need a specific lifetime, or need to restrict it to specific interfaces.

## Nested containers

You can create a chain of Containers using `BuildNested`:

```cpp
FObjectContainerBuilder ParentBuilder;
ParentBuilder.RegisterType<USharedService>().As<ISharedService>();
UObjectContainer* ParentContainer = ParentBuilder.Build();

FObjectContainerBuilder ChildBuilder;
ChildBuilder.RegisterType<UChildService>().As<IChildService>();
UObjectContainer* ChildContainer = ChildBuilder.BuildNested(*ParentContainer);
```

A nested Container can resolve types registered in itself and in its parent (and further ancestors):

* `Resolve`/`TryResolve`/`IsRegistered` first look in the current Container, then in parent Containers. If a type is registered in both, the registration from the nested (closest) Container wins.
* `ResolveAll`/`TryResolveAll` combine registrations from all Containers in the chain, returning objects from the most parent Container first, then from the nested Containers.
* Objects resolved from the nested Container are still created according to the registration they come from: a registration from the parent uses the parent's lifetime handler and Outer for new objects, while a registration from the nested Container uses the nested one's.
* Auto-created types are created in the Container where the resolution started, and their dependencies are resolved from that Container.
* Each Container registers itself as [`IResolver`, `IInjector`, and `IInjectorProvider`](BuiltinServices.md). A nested Container can override `IInjectorProvider` (or inherit a custom one from its parent). Custom [`IInstanceFactory`](ExtensionServices.md#iinstancefactory) registrations work the same way: a nested Container can add its own factories, and resolution prefers the closest Container that provides a factory supporting the requested class.

The Container itself also keeps `ParentContainer` as its Outer, and a nested Container's Outer for new objects defaults to the parent's Outer for new objects unless overridden with `SetOuterForNewObjects`.
