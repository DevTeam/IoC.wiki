* .NETStandard 1.0, .net core, .net framework 4.5 and higher, .net portable

* Simple. Supports fluent API.

* Fast.

* Easy to test.

* Supports **configuring** of IoC containers via [Json](https://github.com/DevTeam/IoC/tree/master/Samples/HelloWorld), [CSharp](https://github.com/DevTeam/IoC/tree/master/Samples/CSharpConfig) configuration files, attributes, fluent API. Also it is easy to ceate your own formats.

* Supports **injection** of dependencies specified by:

        **contract** - on or more types

        **state** - ordered type(s) of state

        **tag**  - represented by the value(s)
        
* Supports a **hierarchy of containers**.

* **Fully extensible** by overriding implementations of behaviors described via the interfaces in the [contracts assembly](https://github.com/DevTeam/IoC/tree/master/DevTeam.IoC.Contracts).

* It is **not necessary to have any additional references to _IoC_ libraries**, thus nearly any code could work according to _IoC_ pattern without any additional changes. For example, [this sample project](https://github.com/DevTeam/IoC/tree/master/Samples/HelloWorld/ClassLibrary) does not know about _IoC_ at all.

* It provides an **ability to use states** during resolving. For [example](https://github.com/DevTeam/IoC/tree/master/Samples/Contacts).

* There is a set of **pluggable** [**features**](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/Wellknown.cs):

        ChildContainers - supports the resolving of child containers.

        Lifetimes - supports lifetimes (Singleton, AutoDisposing, PerContainer, PerResolve, PerThread, PerState).

        Scopes - supports scopes (Internal, Global).

        KeyComaprers - supports key comparers (AnyTag, AnyState, AnyTagAnyState).

        Enumerables - supports resolving via IEnumerable<>. Resolve all elements of specified contract.

        Observables - supports resolving via IObservable<>. Resolve all elements of specified contract.

        Tasks - supports injection via Task<>.

        Resolvers - supports resolving via IResolver<>, IProvider<>, Func<>.

        Cache - uses cache to optimize a performance.

And others. For example, when feature **_"Cache"_** is enabled, _IoC_ containers works faster (but consumes more memory). Or another one feature **_"Tasks"_** allows injection of [tasks](https://msdn.microsoft.com/en-us/library/dd537609(v=vs.110).aspx), [for example](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Tests.Models/EventRegistry.cs):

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