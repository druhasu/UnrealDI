# Requesting Dependencies

There are three ways to obtain dependencies:

* Implement an `InitDependencies` method in your class — the Container will call it with resolved dependencies whenever the object is created/injected.
* Call `Resolve` / `ResolveAll` / `ResolveFactory` on a Container or any `IResolver`.
* Use `InvokeWithDependencies` to resolve dependencies into a lambda.

## InitDependencies

`InitDependencies` is a regular method named exactly `InitDependencies` with `void` return type and `public` visibility. It must not be `static` or `virtual`. Its parameters describe which dependencies should be injected:

```cpp
UCLASS()
class USomeService : public UObject
{
    GENERATED_BODY()

public:
    void InitDependencies(
        UMockReader* InReader,
        TScriptInterface<IReader> InReaderInterface,
        TFactory<IReader> InReaderFactory)
    {
        ReaderPtr = Reader;
        Interface = InReaderInterface;
        Factory = InReaderFactory;
    }

private:
    UPROPERTY()
    TObjectPtr<UMockReader> ReaderPtr;

    UPROPERTY()
    TScriptInterface<IReader> Interface;

    UPROPERTY()
    TFactory<IReader> Factory;
};
```

Key details:

* `InitDependencies` may have any number of supported parameters, including none (`void InitDependencies()`).
* Parameter types can be passed as `T`, `const T&`, or `T&&`. The dependency is always resolved by its decayed type `T`.
* Each parameter is resolved independently, so the same type may be requested multiple times (according to its registration lifetime).
* `InitDependencies` is called by the Container after the object is constructed and before `FinalizeCreation` (see [creation flow](ExtensionServices.md#creation-flow)). Native `InitDependencies` is called before Blueprint `InitDependencies` (see [Blueprint support](BlueprintSupport.md#how-injection-calls-the-node)).
* The method must be declared in a header processed by Unreal Header Tool. The UnrealDI build tool plugin automatically generates exposure code for classes with `InitDependencies`. Use `UCLASS(meta=(NoInitDependencies))` to exclude a class from this generation.
* Unsupported parameter types produce a compile-time error (see [Custom DependencyResolver](#custom-dependencyresolver) to add your own supported types).

Supported dependency types are listed below.

### TObjectPtr<>

Requests a concrete `UObject`-derived class. `TObjectPtr<T>` (and raw `T*`) resolves an instance of `T`:

```cpp
void InitDependencies(TObjectPtr<UMockReader> Reader, UMockReader* OtherReader);
```

* Resolution uses `Resolve<T>()`, so multiple registrations return the most recently registered one.
* If `T` is not registered, it is auto-created (as a new object per resolve) if it is `UObject`-derived.
* Use `TObjectPtr<T>` for stored `UPROPERTY` fields so the object is referenced by garbage collection. Raw `T*` is convenient for local or non-owning use.

### TScriptInterface<>

Requests an implementation of an interface:

```cpp
void InitDependencies(TScriptInterface<IReader>&& Reader);
```

* Resolution uses `Resolve<IReader>()` and returns a `TScriptInterface<IReader>` wrapper around the implementing object and its interface pointer.
* Registration must explicitly map an implementation to the interface (for example, `.As<IReader>()`, `.AsSelf()` aside). Interfaces cannot be auto-created, so an unregistered interface triggers a `check()` failure when injected.
* Store the result in a `UPROPERTY` to keep the implementing object alive.

### TFactory<>

Requests a lazy factory for a class or interface:

```cpp
void InitDependencies(TFactory<UMockReader>&& ReaderFactory, TFactory<IReader>&& InterfaceFactory);
```

* For a concrete class, `TFactory<T>` returns `T*` when called; for an interface it returns `TScriptInterface<T>`.
* Calling `Factory()` resolves a new instance of the type from the Container using the registration's [lifetime rules](ContainerConfiguration.md#lifetimes). For example, a `SingleInstance` registration returns the same object, while a `Transient` registration creates a new one.
* `IsValid()` / `operator bool` reports whether the factory is valid (the Container is alive and the type was registered).
* The factory holds a weak reference to the Container. Calling `Factory()` after the Container was destroyed triggers a `check()` failure.
* An invalid factory (from `TryResolveFactory`, e.g. optional request) is falsy and must not be called.

### TObjectsCollection<>

Requests all registered instances of a class or interface:

```cpp
void InitDependencies(TObjectsCollection<UMockReader>&& Readers, TObjectsCollection<IReader>&& ReaderInterfaces);
```

`TObjectsCollection<T>` supports:

* Range-based `for` loops, producing `T*` for concrete classes or `TScriptInterface<T>` for interfaces.
* `Num()` — number of items.
* `IsValid()` — true if the collection has storage (a resolved collection; an unregistered `TryResolveAll` request gives an invalid, empty collection).
* `ToArray()` — returns `TArray<T*>` or `TArray<TScriptInterface<T>>`.
* `ToArray(OutArray)` — appends items to an existing array.
* Move semantics — the collection is movable but not copyable, and owns its internal buffer (freed on destruction).

Resolution uses `ResolveAll<T>()`:

* Requires at least one registration if resolved as a required dependency; otherwise it triggers a `check()` failure. Use `TOptional<TObjectsCollection<T>>` if the collection is optional.
* Returns all registrations of the type. In [nested Containers](ContainerConfiguration.md#nested-containers), objects from parent Containers come before objects from nested Containers.
* `TObjectsCollection` stores raw pointers; it does not keep objects alive by itself. Store needed objects in `UPROPERTY` fields if they must survive garbage collection.

### TOptional<>

Optional dependencies allow requesting an interface that may not be registered, without triggering an assertion. Only interface-based forms are supported:

```cpp
void InitDependencies(
    TOptional<TScriptInterface<IReader>>&& OptionalReader,
    TOptional<TFactory<IReader>>&& OptionalFactory,
    TOptional<TObjectsCollection<IReader>>&& OptionalReaders);
```

* `TOptional<TScriptInterface<I>>` uses `TryResolve<I>()` and is unset if the interface is not registered.
* `TOptional<TFactory<I>>` uses `TryResolveFactory<I>()` and is unset if the interface is not registered.
* `TOptional<TObjectsCollection<I>>` uses `TryResolveAll<I>()` and is unset if there are no registrations.
* Check with `IsSet()` before accessing the value with `GetValue()`.
* `TOptional` is supported for interface types only, not for concrete `UObject` types.

### Custom DependencyResolver

You can add support for your own parameter type by specializing `TDependencyResolver`:

```cpp
template <typename T>
struct TMyDependency
{
    T* Object;
};

template <typename T>
struct TDependencyResolver<TMyDependency<T>>
{
    static TMyDependency<T> Resolve(const IResolver& Resolver)
    {
        return { Cast<T>(Resolver.Resolve(T::StaticClass())) };
    }
};
```

The specialization must define a `static` method named `Resolve` accepting `const IResolver&` and returning your dependency type. The type is then usable in `InitDependencies` and `InvokeWithDependencies` parameters:

```cpp
void InitDependencies(TMyDependency<UMockReader> Reader);
```

Place the specialization in a header that is visible where the dependency is used (for example, in a public header included by your class header). Include `DI/DependencyResolver.h` for the primary template declaration.

## Resolve

You can request dependencies directly from a Container (or any `IResolver`):

```cpp
UObjectContainer* Container = Builder.Build();

UMockReader* Reader = Container->Resolve<UMockReader>();
TScriptInterface<IReader> ReaderInterface = Container->Resolve<IReader>();

TObjectsCollection<IReader> AllReaders = Container->ResolveAll<IReader>();
TFactory<IReader> ReaderFactory = Container->ResolveFactory<IReader>();
```

Details:

* Registrations that `Resolve` uses are configured as described in [Container configuration](ContainerConfiguration.md).
* `Resolve<T>()` returns `T*` for `UObject`-derived classes and `TScriptInterface<T>` for interfaces.
* For a type with multiple registrations, `Resolve` returns the most recently registered registration. `ResolveAll` returns all of them.
* In a nested Container, lookup checks the nested Container first, then parent Containers. `ResolveAll` combines registrations from the whole chain (parent first).
* `Resolve` on an unregistered `UObject` class [auto-creates](ContainerConfiguration.md#auto-registration) a new object; `Resolve` on an unregistered interface asserts.
* `TryResolve`, `TryResolveAll`, and `TryResolveFactory` are non-asserting variants that return `nullptr` / an invalid value when the dependency is not available.
* You can also request interfaces through `UClass*` overloads, e.g. `Resolve(UReader::StaticClass())`.

For the complete list of resolver methods, see [Built-in services](BuiltinServices.md#iresolver).

## InvokeWithDependencies

`InvokeWithDependencies` resolves dependency arguments and immediately invokes the provided lambda/functor:

```cpp
Container->InvokeWithDependencies([](
    UMockReader* Reader,
    TScriptInterface<IReader>&& ReaderInterface,
    TFactory<UMockReader>&& ReaderFactory,
    TObjectsCollection<IReader>&& Readers)
{
    // use resolved dependencies
});
```

* Supported argument types are the same as for `InitDependencies` (including custom `TDependencyResolver` specializations).
* Arguments can be declared by value, `const&`, or `&&`.
* Resolution uses the same Container/Resolver on which `InvokeWithDependencies` was called.
* The callable must be a lambda or functor with a `const` call operator; any return value is discarded.
* Useful for short-lived operations, callbacks, and Blueprint function-like invocation where creating a separate `UObject` with `InitDependencies` would be unnecessary.
* Also available through [`IResolver`](BuiltinServices.md#iresolver).
