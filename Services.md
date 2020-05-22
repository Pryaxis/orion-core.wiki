**Services** in Orion are self-contained modules which provide a specific type of functionality to plugins and other services. That is, they deal with a particular type of feature (such as Terraria players, Terraria NPCs, etc.), and provide consumers with access to functionality in that feature without exposing implementation details.

See [[Service Reference]] for a reference on all of the built-in services in Orion.

## Overview

Services in Orion are split into an interface (the definition) and a concrete class (the implementation). The interface defines the behavior of the service, and the implementation must adhere to that interface.

These interfaces are bound to concrete implementations in the constructor of `OrionKernel` and can be re-bound if necessary in plugins, allowing for the default Orion implementation to be replaced by a custom implementation.

Consumers may request services using the [dependency injection pattern](https://en.wikipedia.org/wiki/Dependency_injection).

## Defining a Service

A service can be defined as follows:

```csharp
[Service("example", Author = "Pryaxis")]
public interface IExampleService {
    string ExampleProperty { get; }

    void ExampleMethod();
}
```

The `Service` attribute specifies the service's name and author, which are used for logging purposes. It is not strictly required, but is useful for debugging.

## Implementing and Binding a Service

The service from above can be implemented as follows:

```csharp
internal class OrionExampleService : OrionService, IExampleService {
    public string ExampleProperty => "test";

    public OrionExampleService(OrionKernel kernel, ILogger log) : base(kernel, log) { }

    public override Dispose() { }

    public void ExampleMethod() {
        Console.WriteLine("Hello world!");
    }
}
```

In order for the interface to be bound to the implementation, a plugin must do the following:
```csharp
Kernel.Container.Bind<IExampleService>().To<OrionExampleService>().In###Scope();
```

The scope type, `###`, can be one of the following:
* `Singleton`: there exists exactly one instance of the implementation. This means that the service can essentially acts as static state. For example, `IPlayerService` is bound to `OrionPlayerService` in singleton scope, as Terraria players should be static.
* `Transient`: a new instance of the implementation will be created each time when requested, and the lifetime of the service will not be managed.
* `Parent`: a new instance of the implementation will be created each time when requested, and the implementation will be disposed when the requester is destroyed.