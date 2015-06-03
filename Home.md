![compose-logo](https://raw.githubusercontent.com/smudge202/compose/dev/Compose-Logo.png)

1. <a href="#what">What Is Compose?</a>
1. <a href="#purpose">What Is Compose For?</a>
1. <a href="#problem">What Problem Does Compose Solve?</a>

<a name="what" />
## What Is Compose?

As a result of the work being undertaken on ASP.Net 5, new and improved patterns for dependency injection are being made available. Several of those patterns are shown when working with the new Owin stack, whereby we utilise [`IApplicationBuilder`] to develop isolated and modular service libraries as middleware, which we are placed into the stack using overloads and extensions of [`IServiceCollection`]. Compose steps in to further increase the reusability of those modular extensions, by making them available to more Application hosts such as Command Line Applications and Azure Cloud Workers, not just OWIN.

Compose is an *unobtrusive* NuGet Package, primarily for use in your Application Hosts. We encourage developers to create *Service Extensions* using `Microsoft.Framework.DependencyInjection`, which Compose will then allow the use of, outside of OWIN. In addition, Compose provides some additional features to assist in managing the composition of your application, without making *any changes* to your service code.

<a name="purpose" />
## What Is Compose For?

Compose is designed to:
* Allow *Service Extensions* to be used in **all** Applications.
* Provide the ability to <a href="#transition">transition</a> your services.
* Encourage best practices and modular software design.

<a name="problem" />
## What Problem Does Compose Solve?



  [`IApplicationBuilder`]: https://github.com/aspnet/HttpAbstractions/blob/8703e2d7f21d09b50d20cc764e11d6bb0268aad2/src/Microsoft.AspNet.Http.Abstractions/IApplicationBuilder.cs
  [`IServiceCollection`]: https://github.com/aspnet/DependencyInjection/blob/dev/src/Microsoft.Framework.DependencyInjection.Abstractions/IServiceCollection.cs