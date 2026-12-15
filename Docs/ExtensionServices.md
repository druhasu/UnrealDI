# Extension services

UnrealDI can be extended with custom implementations of several interfaces.

## IInstanceFactory

`IInstanceFactory` allows creating objects of classes that the built-in factory does not handle, or customizing how objects of specific classes are created. Most games use it to support custom object types (for example, objects that require special initialization or are created from data assets).

### Interface

```cpp
class IInstanceFactory
{
public:
    /* Whether given class is supported by this factory */
    virtual bool IsClassSupported(UClass* EffectiveClass) const = 0;

    /* Creates new Object of specified class and does minimal required initialization */
    virtual UObject* Create(UObject* Outer, UClass* EffectiveClass) const = 0;

    /* Performs final initialization of created object. Called after InitDependencies */
    virtual void FinalizeCreation(UObject* Object) const = 0;
};
```

Implement the interface on a `UObject` and register it in the Container as `IInstanceFactory`:

```cpp
UCLASS()
class UMyInstanceFactory : public UObject, public IInstanceFactory
{
    GENERATED_BODY()

public:
    bool IsClassSupported(UClass* EffectiveClass) const override
    {
        return EffectiveClass->IsChildOf<UMySpecialObject>();
    }

    UObject* Create(UObject* Outer, UClass* EffectiveClass) const override
    {
        return NewObject<UMySpecialObject>(Outer, EffectiveClass);
    }

    void FinalizeCreation(UObject* Object) const override
    {
        UMySpecialObject* Special = CastChecked<UMySpecialObject>(Object); // you may assume this always succeeds
        Special->Initialize();
    }
};

// Registering an instance:
UMyInstanceFactory* Factory = NewObject<UMyInstanceFactory>();
Builder.RegisterInstance(Factory).As<IInstanceFactory>();

// Or registering a type (Container will create it):
Builder.RegisterType<UMyInstanceFactory>().As<IInstanceFactory>();
```

### Creation flow

When the Container creates an object, it performs the following steps:

1. Finds the first `IInstanceFactory` that supports the requested class via `IsClassSupported`.
2. Calls `Create(Outer, EffectiveClass)` to construct the object. `Create` must never return `nullptr`.
3. Broadcasts `FObjectContainerDelegates::OnObjectConstructedDelegate`.
4. Injects dependencies into the object ([`InitDependencies`](RequestingDependencies.md#initdependencies)).
5. Broadcasts `FObjectContainerDelegates::OnObjectInjectedDelegate`.
6. Calls `FinalizeCreation(Object)` on the selected factory.
7. Broadcasts `FObjectContainerDelegates::OnObjectCreatedDelegate`.

This means `FinalizeCreation` runs after injection, so it can rely on injected dependencies being present.

### Priority and nested Containers

* Custom registered factories have priority over the built-in `UDefaultInstanceFactory`.
* If multiple custom factories are registered, the last registered one has the highest priority.
* `FindInstanceFactory` uses the first factory whose `IsClassSupported` returns `true`. If no factory claims the class, the default factory is used.
* In nested Containers, factories registered in the nested Container are checked before factories from parent Containers. A nested Container inherits factories from its parent if it has no matching factory of its own.
* The built-in `UDefaultInstanceFactory` is only added to root Containers; nested Containers use the default factory from their parent.

### Default instance factory

`UDefaultInstanceFactory` supports all classes and is always available as a fallback. It creates objects based on the requested class:

* **`AActor` subclasses** are spawned using `World->SpawnActorDeferred<AActor>`, and finalized with `Actor->FinishSpawning(...)` in `FinalizeCreation`.
* **`UUserWidget` subclasses** are created with `CreateWidget<UUserWidget>(World, EffectiveClass)`.
* **All other `UObject` classes** are created with `NewObject<UObject>(Outer, EffectiveClass)`, trying to use a stable name based on the class name and falling back to a unique name if that object already exists.

For `AActor` and `UUserWidget` classes, a valid `UWorld` must be retrievable from the Outer. This is why `FObjectContainerBuilder::Build(Outer)` (or [`SetOuterForNewObjects`](ContainerConfiguration.md#setouterfornewobjects)) should use a `UWorld` or `UGameInstance` as the Outer; otherwise spawning these classes fails with a `checkf`.

## IInjectorProvider

`IInjectorProvider` allows customizing how dependencies are injected into objects when using [`FInjectOnConstruction::TryInitDependencies`](#finjectonconstruction) and Blueprint's [**Try Init Dependencies**](BlueprintSupport.md#try-init-dependencies) node. It can be used to select a different [`IInjector`](BuiltinServices.md#iinjector) (usually a different Container) depending on the target object. See [Built-in services](BuiltinServices.md#iinjectorprovider) for the interface overview.

### Interface

```cpp
class IInjectorProvider
{
public:
    /* Returns Injector that should be used for given object */
    virtual TScriptInterface<IInjector> GetInjector(UObject* InjectTarget) const = 0;
};
```

Implement it on a `UObject` and register it as `IInjectorProvider`:

```cpp
UCLASS()
class UMyInjectorProvider : public UObject, public IInjectorProvider
{
    GENERATED_BODY()

public:
    TScriptInterface<IInjector> GetInjector(UObject* InjectTarget) const override
    {
        // return a Container (or another IInjector) that should inject the target
        return TargetContainer;
    }

    UPROPERTY()
    TObjectPtr<UObjectContainer> TargetContainer;
};

Builder.RegisterInstance(MyInjectorProvider).As<IInjectorProvider>();
```

By default, every Container registers itself as `IInjectorProvider` and returns itself from `GetInjector`, so targets are injected from the same Container.

When building a Container, the Container registers itself as `IInjectorProvider` only if neither the Container itself nor its parent has a custom `IInjectorProvider` registration:

* A custom provider registered in a parent Container is inherited by nested Containers.
* A custom provider registered in a nested Container overrides the parent's provider for that nested Container.
* Resolving `IInjectorProvider` from the Container returns the active provider.

If `GetInjector` returns an invalid injector, injection is skipped.

### FInjectOnConstruction

`FInjectOnConstruction` is the helper used for automatic injection when objects are constructed outside the Container (for example, actors spawned directly by the game or widgets created through `CreateWidget`).

To use it:

1. Associate a Container with a `UWorld`:

```cpp
FInjectOnConstruction::SetContainerForWorld(World, Container);
```

2. Derive your class from `FInjectOnConstruction` and call `TryInitDependencies(this)` when the object is ready to receive dependencies — do **not** call it from the constructor. Call it from `BeginPlay` in `AActor` subclasses and from `NativeConstruct` in `UUserWidget` subclasses, or from the point where your class actually needs its dependencies. `InitDependencies` is declared as described in [Requesting dependencies](RequestingDependencies.md#initdependencies):

```cpp
UCLASS()
class AMyActor : public AActor, public FInjectOnConstruction
{
    GENERATED_BODY()

public:
    void InitDependencies(TScriptInterface<IResolver>&& InResolver)
    {
        Resolver = MoveTemp(InResolver);
    }

protected:
    virtual void BeginPlay() override
    {
        Super::BeginPlay();
        TryInitDependencies(this);
    }
    
    UPROPERTY()
    TScriptInterface<IResolver> Resolver;
};
```

```cpp
UCLASS()
class UMyWidget : public UUserWidget, public FInjectOnConstruction
{
    GENERATED_BODY()

public:
    void InitDependencies(TScriptInterface<IResolver>&& InResolver)
    {
        Resolver = MoveTemp(InResolver);
    }

protected:
    virtual void NativeConstruct() override
    {
        Super::NativeConstruct();
        TryInitDependencies(this);
    }

    UPROPERTY()
    TScriptInterface<IResolver> Resolver;
};
```

Recommended injection points:

* `AActor` — call from `BeginPlay` (after the actor has a valid World and is fully spawned).
* `UUserWidget` — call from `NativeConstruct` (after the widget has a valid World and is added to the viewport).
* Other `UObject` classes — call when the class actually needs dependencies and has a valid World, rather than in the constructor.

Calling `TryInitDependencies` only when dependencies are needed avoids doing work on objects that never require them and ensures the World and Container are available. If `InitDependencies` writes to `UPROPERTY` fields, ensure the call happens before any code that reads those fields.

When `TryInitDependencies` is called, it:

1. Gets the `UWorld` of the object.
2. Finds the Container associated with that World (`GetContainerForWorld`).
3. Resolves [`IInjectorProvider`](BuiltinServices.md#iinjectorprovider) from that Container.
4. Calls `GetInjector(Self)` and, if valid, calls [`Inject(Self)`](BuiltinServices.md#inject) on it.

If no Container is associated with the World, nothing happens. Remove the association with:

```cpp
FInjectOnConstruction::ClearContainerForWorld(World);
```

`SetContainerForWorld` expects non-null World and Container; calling it again for the same World replaces the previous Container.

## Creation delegates

`FObjectContainerDelegates` exposes static multicast delegates that are called while the Container [creates objects](#creation-flow):

* `OnObjectConstructedDelegate` — right after `Create`, before dependencies are injected.
* `OnObjectInjectedDelegate` — after dependencies are injected, before `FinalizeCreation`.
* `OnObjectCreatedDelegate` — after creation, injection, and finalization are complete.

Delegate signature is `void(UObject& Object, const UObjectContainer& Container)`. Use them to run project-specific logic around object creation without replacing the whole [`IInstanceFactory`](#iinstancefactory).
