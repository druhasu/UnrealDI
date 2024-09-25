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

	PrivateDependencyModuleNames.Add("UnrealDI");
}
```
4. Generate Project files and build solution

## Creating Container

First, you need to setup your container and register some types into it:

```cpp
// create builder object
FContainerBuilder Builder;

// register type UMyService as implementation of IMyService interface
Builder.RegisterType<UMyService>().As<IMyService>();

// create container itself
UObjectContainer* Container = Builder.Build();
```

After that you can ask it to resolve some instances:

```cpp
TScriptInterface<IMyService> MyService = Container->Resolve<IMyService>();
```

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


## Real world examples

Check [DILE repository](https://github.com/druhasu/DILE) to see how UnrealDI and [UnrealMvvm](https://druhasu.github.io/UnrealMvvm/) may be used in a real game project