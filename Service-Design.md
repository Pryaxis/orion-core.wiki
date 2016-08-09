**Services** in Orion are self-contained code modules which provide specific functionality to Orion plugins, and other services.  Services are type-specific. That is, they deal with a particular type of feature in Terraria, and provide consumers with a complete view of functionality relating to that feature without the consumer needing to know the implementation details behind the service.

See [Software Architecture - Service Types] for a reference guide on all built-in service implementation types in Orion.

### Service Architecture Overview

Services in Orion are split into interface and implementation pairs, de-coupling the functionality they provide to Orion.  **Service Interfaces** are the definitions that define the behaviour which every service of that type must implement to be compatible with that type of service.  Each service definition may have multiple implementations, allowing any part of the Orion API implementation to be replaced with custom functionality when Orion starts.

Service interfaces are bound to a concrete implementation of the service via Orion's IoC container, and may be registered into any other service or plugin using the [dependency injection pattern](https://en.wikipedia.org/wiki/Dependency_injection).  Core Orion services may be overridden by changing the [Orion service configuration].

### Service Scopes

There are two distinct types of services in Orion that describe a few behavioural traits, and properties about the service implementation:

* **Shared services** are services that are instantiated **only once** before the server starts, and the same singleton instance is passed around to all services and plugins that depend on it and must be stateless.
* **Scoped services** are services that are instantiated **every time a plugin or service requests it**, and a new copy of the service is provided to every plugin or service that dependends on it, and may contain specific state.  Scoped services are **disposable**, and are automatically disposed by Orion when the plugin that depends on it gets unloaded.

### Service definition API

Every Orion service definition interface **must** implement either `IService` for a scoped service, or `ISharedService` for a shared service.  These interfaces ensure that each service contain common fields such `Name`, `Author` and `Version`, and ensures that each service is boxable to the same root interface.

```csharp
public interface IExampleScopedService : IService
{
    ...
}
```
**_fig.1 - Example Orion scoped service interface definition_**

This interface API describes a _scoped_ service, which is instantiated once for every time a plugin or service depends on it.

```csharp
public interface IExampleSharedService : ISharedService
{
    ...
}
```
**_fig.2 - Example Orion shared service interface definition_**

The shared interface API describes a _shared_ service, which are instantiated only once before the Terraria server starts, and is shared between all services and plugins that depend on it.

### Service Implementation

For a service implementation to be recognized by the injection container it **must** inherit from either `Service` or `SharedService`, and implement the service interface definition for which it implements, which must either implement `ISharedService` for shared services, or `IService` for a scoped service.

`Service`, and `SharedService` are abstract base classes that enforce a few polymorphic properties of all Orion services, so that it may be constructed by the injection container in a consistent manner.

A service implementation will not be recognized by Orion if it does not inherit from `Service`, or `SharedService`.

```csharp
/*
 * Service definition for the example shared service
 */
public interface IExampleSharedService : ISharedService {
	void InterfaceMethod();
}

/*
 * Implementation of the Example shared service
 */
public class ExampleSharedService : SharedService, IExampleSharedService
{
    // The below constructor is enforced with Service
    public ExampleSharedService(Orion orion) : base(orion)
    {
    }

	 // This method is defined in the service definition
    public void InterfaceMethod()
    {
    	throw new NotImplementedException();
    }
}
```
**_fig.3 - Example Orion service implementation_**

Every service must at least implement all of the abstract members in `Service` or `SharedService`, and all the members in the service interface that it implements to be valid.

### Service Loading

Valid services are automatically yielded and bound from .NET assemblies located in the `plugins` folder in Orion's working directory.  Plugin implementations and service implementations **may** exist in the same assembly.