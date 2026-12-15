# Getting started with UnrealDI

## Installation

1. Download [latest release](https://github.com/druhasu/UnrealDI/releases)
2. Extract archive contents into UnrealDI folder in Plugins directory of your project.  
You should end up with a file `/Plugins/UnrealDI/UnrealDI.uproject`
3. Add "UnrealDI" entry into your module `.Build.cs` file, like this:
```cpp title="MyGame.Build.cs"
public MyGame(ReadOnlyTargetRules Target) : base(Target)
{
	// .. rest of configuration

	UnrealDI.Setup(this);
}
```
4. Generate Project files and build solution

## Creating Container

First, you need to setup your container and register some types into it:

```cpp
// create builder object
FObjectContainerBuilder Builder;

// register type UMyService as implementation of IMyService interface
Builder.RegisterType<UMyService>().As<IMyService>();

// create container itself
UObjectContainer* Container = Builder.Build();
```

See [Container configuration](ContainerConfiguration.md) for all registration methods (`RegisterType`, `RegisterInstance`, `RegisterFactory`, `RegisterDefault`), lifetimes, visibility options, `FromBlueprint`, `SetOuterForNewObjects`, auto registration, and nested containers.

After that you can ask it to resolve some instances:

```cpp
TScriptInterface<IMyService> MyService = Container->Resolve<IMyService>();
```

See [Requesting dependencies](RequestingDependencies.md#resolve) for direct resolution and [Built-in services](BuiltinServices.md#iresolver) for the full `IResolver` API (`Resolve`, `ResolveAll`, `ResolveFactory`, `Try...` variants, and `InvokeWithDependencies`).

Or, if you need `IMyService` in other class, just use `InitDependencies`:

```cpp
UCLASS()
class USomeOtherService : public UObject
{
	GENERATED_BODY()

public:
	void InitDependencies(TScriptInterface<IMyService> InMyService)
	{
		MyService = InMyService;
	}

private:
	UPROPERTY()
	TScriptInterface<IMyService> MyService;
};
```

See [Requesting dependencies](RequestingDependencies.md#initdependencies) for all supported dependency types (`TObjectPtr`, `TScriptInterface`, `TFactory`, `TObjectsCollection`, `TOptional`) and custom `TDependencyResolver` specializations.

## Next steps

* [Container configuration](ContainerConfiguration.md) — configure registrations, lifetimes, auto registration, and nested containers
* [Requesting dependencies](RequestingDependencies.md) — learn every way to request dependencies
* [Built-in services](BuiltinServices.md) — use `IResolver`, `IInjector`, and `IInjectorProvider` directly
* [Blueprint support](BlueprintSupport.md) — inject dependencies in Blueprint classes
* [Extension services](ExtensionServices.md) — create custom objects, control injection on construction, and hook into object creation

## Real world examples

Check [DILE repository](https://github.com/druhasu/DILE) to see how UnrealDI and [UnrealMvvm](https://druhasu.github.io/UnrealMvvm/) may be used in a real game project