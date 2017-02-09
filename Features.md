* .NETStandard 1.0, .net core, .net framework 4.5 and higher, portable assemblies compatible

* supports the configuring of containers via files, attributes, fluent API

* Supports injection of dependencies specified by:

        contract - interface/type or a set of interfaces/types

        state - one or more ordered state types

        tag  - some "label" represented by the value of any type
        
* Supports a hierarchy of containers.

* Fully extensible by registering an own implementation of some behavior described by the specific interface from [contracts assembly](https://github.com/DevTeam/IoC/tree/master/DevTeam.IoC.Contracts).

* It is not necessary to add any references to _IoC_ libraries, thus nearly any code could work according to _IoC_ pattern without any additional changes. For example, [this sample project](https://github.com/DevTeam/IoC/tree/master/Samples/HelloWorld/ClassLibrary) does not know about _IoC_ at all.

* It provides an ability to use state during resolving. For example [class](https://github.com/DevTeam/IoC/blob/master/Samples/Events/ClassLibrary/Event.cs), has one dependency _"logger"_ and state _"data"_ that are injected via constructor.

```csharp
class Event<T>
{
        Event(
            ILogger<Event<T>> logger,
            T data)
        { ... }
}
```

* There is a kit of pluggable [features](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/Wellknown.cs) features:

        ChildContainers - supports the resolving of child containers.

        Lifetimes - supports lifetimes (Singleton, AutoDisposing, PerContainer, PerResolve, PerThread, PerState).

        Scopes - supports scopes (Internal, Global).

        KeyComaprers - supports key comparers (AnyTag, AnyState, AnyTagAnyState).

        Enumerables - supports resolving via IEnumerable<>.

        Tasks - supports injection via Task<>.

        Resolvers - supports resolving via IResolver<>, IProvider<>, Func<>.

        Cache - uses cache to optimize a performance.

And some others. For example, when feature **_"Cache"_** is enabled, _IoC_ containers works faster, but consumes more memory. Or another one feature **_"Tasks"_** allows injection of [tasks](https://msdn.microsoft.com/en-us/library/dd537609(v=vs.110).aspx), [for example](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Tests.Models/EventRegistry.cs):

```csharp
class EventRegistry : IEventRegistry, IDisposable
{
    EventRegistry(
        Task<IResolver> resolver,
        Task<IEventBroker> eventBroker,
        ...)
        {
            logResolver.Start();
            resolver.Start();
            
            resolver.Wait();
            eventBroker.Wait();
            
            _resolver = resolver.Result;            
            _eventBroker = eventBroker.Result;
        }
}
```