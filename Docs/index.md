# UnrealDI

UnrealDI is a Dependency Injection (DI) container for Unreal Engine.

Dependency Injection is a design pattern in which an object receives the services it depends on from the outside instead of creating them itself. This decouples classes from their concrete dependencies, making code easier to test, extend, and reuse. In UnrealDI, a Container is responsible for creating objects and supplying their dependencies through `InitDependencies`. For a general introduction to the pattern, see [Martin Fowler's article on Dependency Injection](https://martinfowler.com/articles/injection.html).

## Features

* `UObjectContainer` class that takes care of objects creation and their lifetimes
* Dependencies are injected via specialized method — [`InitDependencies`](RequestingDependencies.md#initdependencies)
* Allows dependency injection into externally created objects (see [Injection on construction](ExtensionServices.md#finjectonconstruction))
* Almost non intrusive. You don't need to alter you code to use the container
* Supports creation of objects based on `UObject`, `AActor` and `UUserWidget`. And you can easily [add your own](ExtensionServices.md#iinstancefactory)
* Supports injection of [object factories](RequestingDependencies.md#tfactory) and [object collections](RequestingDependencies.md#tobjectscollection). You can even [add your own](RequestingDependencies.md#custom-dependencyresolver) dependency types
* Can be used in [Blueprints](BlueprintSupport.md)
* Stable code base covered by lots of unit tests and ready for production use
* Used in several projects by big gamedev companies

## Documentation

* [Getting started](GettingStarted.md) — installation and first steps
* [Container configuration](ContainerConfiguration.md) — registration methods, lifetimes, auto registration and nested containers
* [Requesting dependencies](RequestingDependencies.md) — `InitDependencies`, supported dependency types and the `Resolve` API
* [Built-in services](BuiltinServices.md) — `IResolver`, `IInjector` and `IInjectorProvider`
* [Blueprint support](BlueprintSupport.md) — the `InitDependencies` Blueprint node and `TryInitDependencies`
* [Extension services](ExtensionServices.md) — custom `IInstanceFactory`, `IInjectorProvider`, `FInjectOnConstruction` and creation delegates

## Supported versions

You may expect that UnrealDI works with latest version of Unreal and two previous versions.
