# Container configuration

Before using the Container, you need to configure and build it. During configuration you register all classes, factories and instances that should be available in the Container.

Configuration is performed via `FObjectContainerBuilder`. It has several methods following [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface) pattern.

Each method allows you to register single class entry (or "type") and set some additional parameters.

In its simplest form, configuration looks like this:

```cpp
// create builder object
FObjectContainerBuilder Builder;

// resiter type USomeService that will be accesible by ISomeService interface
// and only single instance will be created
Builder.RegisterType<USomeService>().As<ISomeService>().SingleInstance();

// ... add more registrations

// build the Container
UObjectContainer* Container = Builder.Build();
```

## Registration methods

### RegisterType

If class is registered with `RegisterType` then the Container is reponsible for creating objects of this class.

### RegisterInstance
### RegisterFactory
### RegisterDefault
## SetOuterForNewObjects
## Auto registration
## Nested containers