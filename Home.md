There are the **only two (2)** requirements to bootstrap your app and integrate with the framework.
1. All entities are required to implement `IObjectState`, we've done this through implementing a base entity class ([Entity.cs](https://github.com/lelong37/URF/blob/master/main/Source/Repository.Pattern.Ef6/Entity.cs)) which are entities inherit (e.g. [Customer.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Entities/Models/Customer.cs)).
_Note: we use the [EF Power Tools from EF Team](https://visualstudiogallery.msdn.microsoft.com/72a60b14-1581-4b9b-89f2-846072eff19d), and modified the T4 templates to generate our entities to inherit Entity.cs._ 
2. Your `DbContext `is required to inherit from [DataContext](https://github.com/lelong37/URF/blob/master/main/Source/Repository.Pattern.Ef6/DataContext.cs).
_Note: we use the EF Power Tools and modified the T4 templates so when the DbContext is generated it already inherits `DataContext`._  
3. It is recommended you download source code and projects and include them directly into your solution so you can make changes as they are needed for your use cases, after all the framework is **extremely lightweight, designed to have a very small footprint and has less than 10 classes.** 

## Optional (recommended) Readings

* Download the source code, **(IMPORTANT:) compile and run all the unit and integration tests, almost all implementation questions can be answered by reviewing them e.g.** [CustomerRepositoryTests.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Test/IntegrationTests/CustomerRepositoryTests.cs). 
* Review integration test e.g. [CustomerRepositoryTests.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Test/IntegrationTests/CustomerRepositoryTests.cs), this is the most comprehensive tests and will run against a database, which illustrates most of the core features of the framework. If time permits review the other integration tests as well, this shouldn't take more than 15 minutes. 
* Review [CustomerController.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Web/Controllers/CustomerController.cs), this illustrates how to leverage the framework in ASP.NET MVC for all typical CRUD like activity. 
* Review [UnityConfig.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Web/App_Start/UnityConfig.cs), this illustrates DI/IoC configuration of the framework, most importantly Singleton like behavior that the `IDataContext` that is bound to the lifecycle of an `HttpRequest`, this is needed regardless of which brand or type of DI/IoC framework you are using. 
* Leverage the lightweight documentation (below), the documentation is indeed very lightweight and that is deliberate, as is the framework as well. **The (non-intimidating) framework has an extremely small footprint - 10 total classes, which includes the Entity Framework provider,** with this being said a the framework should also only have lightweight set of documentation that is easy, fast to read and understand. 

## Documentation
