* Supports .NETStandard 1.0 and higher, .net core 1.0/framework 4.5/portable and higher.

* Simple. Supports fluent API.

* Fast.

* Supports constructor/property/method injection.

* Easiest way for TDD.

* Supports configuring of IoC containers via:

    Fluent API

    Aspect-oriented (attributes)

    [Compiled-on-demand CSharp](https://github.com/DevTeam/IoC/tree/master/Samples/CSharpConfig)

    [Json](https://github.com/DevTeam/IoC/tree/master/Samples/HelloWorld). For this case it is **not necessary to have any additional references to _IoC_ libraries**, thus nearly any code could work according to _IoC_ pattern without any additional changes. For example, [this sample project](https://github.com/DevTeam/IoC/tree/master/Samples/HelloWorld/ClassLibrary) does not know about _IoC_ at all. It is easy to create your own formats.

* Supports DI specified by:

    [contract](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/IContractKey.cs) - on or more types

    [state](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/IStateKey.cs) - ordered type(s) of state

    [tag](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/ITagKey.cs)  - represented by the value(s)
        
* Supports **hierarchy of containers**.

* Each registration could be removed, so each container could be reused.

* **Fully extensible** by overriding implementations of behaviors described via the interfaces in the [contracts assembly](https://github.com/DevTeam/IoC/tree/master/DevTeam.IoC.Contracts), also supports custom IoC containers, implementing from the [interface IContainer](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/IContainer.cs).

* It provides an **ability to use states** during resolving. For [example](https://github.com/DevTeam/IoC/tree/master/Samples/Contacts).

* There is a set of **pluggable** [**features**](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/Wellknown.cs):

    **Child containers** - supports the resolving of child containers. It is possible to use your own implementation of [IContainer](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/IContainer.cs).

    **Lifetimes** - supports lifetimes (Singleton, AutoDisposing, PerContainer, PerResolve, PerThread, PerState). It is easy to extend by implementing [ILifetime](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/ILifetime.cs).

    **Scopes** - supports scopes (Internal, Global). It is easy to extend by implementing [IScope](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/IScope.cs).

    **Key comparers** - supports key comparers (AnyTag, AnyState, AnyTagAnyState). It is easy to extend by implementing [IKeyComparer](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Contracts/IKeyComparer.cs).

    **Enumerables** - supports resolving via IEnumerable<>. Resolve all elements of specified contract.

    **Observables** - supports resolving via IObservable<>. Resolve all elements of specified contract.

    **Tasks** - supports injection via Task<>.

    **Resolvers** - supports resolving via IResolver<>, IProvider<>, Func<>.

    And others. For [example](https://github.com/DevTeam/IoC/blob/master/DevTeam.IoC.Tests.Models/EventRegistry.cs) the feature **_"Tasks"_** allows injection of [tasks](https://msdn.microsoft.com/en-us/library/dd537609(v=vs.110).aspx).
```csharp
        public EventRegistry(
             Task<IResolver> resolver,
             Task<IEventBroker> eventBroker,
             [State(0, typeof(string))] Task<IResolver<string, ILog>> logResolver)
        {
            logResolver.Start();
            resolver.Start();
            eventBroker.Start();
            Task.WaitAll(resolver, eventBroker, logResolver);
            ...
        }
```