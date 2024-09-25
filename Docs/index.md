# UnrealDI

UnrealDI is a Dependency Injection (DI) container for Unreal Engine.

## Features

* `UObjectContainer` class that takes care of objects creation and their lifetimes
* Dependencies are injected via specialized method — `InitDependencies`
* Allows dependency injection into externally 
* Almost non intrusive. You don't need to alter you code to use the container
* Supports creation of objects based on `UObject`, `AActor` and `UUserWidget`. And you can easily [add your own](ExtensionServices.md#iinstancefactory)
* Supports injection of [object factories](RequestingDependencies.md#tfactory) and [object collections](RequestingDependencies.md##tobjectscollection). You can even [add your own](RequestingDependencies.md#custom-dependencyresolver) dependency types
* Can be used in [Blueprints](BlueprintSupport.md)
* Stable code base covered by lots of unit tests and ready for production use
* Used in several projects by big gamedev companies

## Supported versions
Latest release of UnrealDI requires Unreal 5.1 and was tested to work with latest Unreal version.
You may expect that UnrealDI works with latest version of Unreal and two previous version.

For Unreal version 5.0 and below, please use [Unreal DI v1.5.0](https://github.com/druhasu/UnrealDI/releases/tag/v1.5.0)
