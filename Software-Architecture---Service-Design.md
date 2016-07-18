**Services** in Orion are stateless self-contained code modules which provide specific functionality to Orion plugins, and other services.  Services are type-specific. That is, they deal with a particular type of feature in Terraria, and provide consumers with a complete view of functionality relating to that feature without the consumer needing to know the implementation details behind the service.

See [Software Architecture - Service Types] for a reference guide on all built-in service implementation types in Orion.

### Service Architecture Overview

Services in Orion are split into interface and implementation pairs, de-coupling the functionality they provide to Orion.  **Service Interfaces** are the definitions that define the behavior which every service of that type must implement to be compatible with that type of service.  Each service type may have multiple implementations, allowing any part of the Orion API implementation to be replaced with custom functionality, which may even be loaded from external plugin assemblies at runtime.

Service interfaces are bound to a concrete implementation of the service via Orion's IoC container, and may be registered into any other service or plugin using the [dependency injection pattern].  Core Orion services may be overridden by changing the [Orion service configuration].

### Service definition API

Every Orion service definition interface **must** implement `IService`.  `IService` ensures that each service contain a `Name`, `Author` and `Version` fields, and adheres to the disposable object pattern.

```csharp
public interface IExampleService : IService
{
    event EventHandler<EventArgs> ExampleEvent;
    void ExampleMethod();
}
```
**_fig.1 - Example Orion service interface definition_**

### Service Implementation

For a service implementation to be recognized by the injection container it **must** inherit from `ServiceBase` and implement the service interface definition for which it implements.  

`ServiceBase` is an abstract class that enforces a few polymorphic properties of all Orion services, so that it may be constructed by the injection container in a consistent manner, with a reference to the `Orion` instance from whence it came.  A service implementation will not be recognized by Orion if it does not inherit from `ServiceBase`.

In Orion, service implementations live in _singleton scope_. That is, only **one** instance of it is created and is shared with all services and modules that choose to depend on it.  Therefore, service implementations **must not contain any shared state**.

Services initialize **before** Orion starts an instance of Terraria server, and are disposed **after** the Terraria server exits.  Services must initialize everything required for Terraria to operate successfully using the serivce implementation, before a new instance of the Terraria server is started.

```csharp
public class ExampleService : ServiceBase, IExampleService
{
    // The below constructor is enforced with ServiceBase
    public ExampleService(Orion orion) : base(orion)
    {
    }

    // This event is enforced in IExampleService
    public event EventHandler<EventArgs> ExampleEvent;

    // This method is enforced in IExampleService
    public void ExampleMethod()
    {
    }
}

```
**_fig.2 - Example Orion service implementation_**

Every service must at least implement all of the abstract members in `ServiceBase`, and all the members in the service interface that it implements to be valid.

### Service Loading

Valid services are automatically yielded and bound from .NET assemblies located in the `plugins` folder in Orion's working directory.  Plugin implementations and service implementations **may** exist in the same assembly.