There are the **only two (2)** requirements to bootstrap your app and integrate with the framework.
1. All entities are required to implement `IObjectState`, we've done this through implementing a base entity class ([Entity.cs](https://github.com/lelong37/URF/blob/master/main/Source/Repository.Pattern.Ef6/Entity.cs)) which are entities inherit (e.g. [Customer.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Entities/Models/Customer.cs)).
_Note: we use the [EF Power Tools from EF Team](https://visualstudiogallery.msdn.microsoft.com/72a60b14-1581-4b9b-89f2-846072eff19d), and modified the T4 templates to generate our entities to inherit Entity.cs._ 
2. Your `DbContext `is required to inherit from [DataContext](https://github.com/lelong37/URF/blob/master/main/Source/Repository.Pattern.Ef6/DataContext.cs).
_Note: we use the EF Power Tools and modified the T4 templates so when the DbContext is generated it already inherits `DataContext`._  
3. You can download URF source code and projects and include them directly into your solution so you can make changes as they are needed for your use cases, after all the framework is **extremely lightweight, designed to have a very small footprint and has less than 10 classes** or simply add the URF Nuget packages to your solution/projects. For a good guide and sample/seed application on what to reference where, simply download our sample (https://github.com/lelong37/URF/tree/master/main/Sample) solution from this repo.

## Optional (recommended) Readings

* Download the source code, **(IMPORTANT:) compile and run all the unit and integration tests, almost all implementation questions can be answered by reviewing them e.g.** [CustomerRepositoryTests.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Test/IntegrationTests/CustomerRepositoryTests.cs). 
* Review integration test e.g. [CustomerRepositoryTests.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Test/IntegrationTests/CustomerRepositoryTests.cs), this is the most comprehensive tests and will run against a database, which illustrates most of the core features of the framework. If time permits review the other integration tests as well, this shouldn't take more than 15 minutes. 
* Review [CustomerController.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Web/Controllers/CustomerController.cs), this illustrates how to leverage the framework in ASP.NET MVC for all typical CRUD like activity. 
* Review [UnityConfig.cs](https://github.com/lelong37/URF/blob/master/main/Sample/Northwind.Web/App_Start/UnityConfig.cs), this illustrates DI/IoC configuration of the framework, most importantly Singleton like behavior that the `IDataContext` that is bound to the lifecycle of an `HttpRequest`, this is needed regardless of which brand or type of DI/IoC framework you are using. 
* Leverage the lightweight documentation (below), the documentation is indeed very lightweight and that is deliberate, as is the framework as well. **The (non-intimidating) framework has an extremely small footprint - 10 total classes, which includes the Entity Framework provider,** with this being said a the framework should also only have lightweight set of documentation that is easy, fast to read and understand. 

## Documentation

### v3.3 (docs updated - 12/2/2014)
  [Adding Custom Repositories](Adding-Custom-Repositories)  
  [Repeatable Integration Tests with Northwind Test Db & Seed Data](Repeatable-Integration-Tests)  
  [Using Framework in ASP.NET MVC 5 with EF, AngularJS & Kendo UI](https://blog.longle.io/2014/05/01/angularjs-kendo-ui-using-angular-kendo-with-asp-net-mvc-5-web-api-odata/)  
  [Find Object by Primary Key(s)](Find-Object-by-Primary-Key(s))  
  [Inserting & Update (Upsert) / CRUD with a Complex Object Graph with Different States](Inserting-a-Complex-Object-Graph)  
  [Deep Loading a Complex Object Graph](Deep-Loading-a-Complex-Object-Graph)  
  [Performing Async Selects with Includes and Sorting](Performing-Async-Selects-with-Includes-and-Sorting)  
  [Object Graph State(s) while Disconnected or Between different DataContext(s)](Object-Graph-State(s)-while-Disconnected-or-Between-different-DataContext(s))  
  [Query Against Entity Framework or IQueryable Directly](Query-Against-Entity-Framework-or-IQueryable-Directly)  
  [ASP Identity Integration](https://github.com/Neilski/URF-Identity) (thanks to [Neilski](https://github.com/Neilski))  

### v3.2 (docs updated - 9/23/2014)
  Quick CRUD Samples in LINQPad  
  [Transactions, Scope, Commits and Rollbacks](Transactions)  
  [Quick Setup in ASP.NET MVC 5 (Video) Walkthrough](https://www.youtube.com/watch?v=QwwfTWMrM9k) (Note: there have been braking changes since the release of this video, updating video in progress)  
  [ASP.NET MVC Controller & DI/IoC (DbContext Singleton Behavior Registration)](ASP.NET-MVC-5-Controller-Example-with-Async)  
  [Services Pattern Example (Business Layer Facade)](Services-Pattern-Example)  
  [Adding Custom Queries to (Extending the) Repository](Adding-Custom-Queries-to-Repository)  
  [Encapsulating Query Logic with the Query Object Pattern (Reusable Queries)](Encapsulating-Query-Logic-with-the-Query-Object-Pattern-(Reusable-Queries))  
  [Invoking Stored Procedures with Service Pattern Examples](Stored-Procedure-with-Service-Pattern-Examples)  

### v2.x (docs updated - 3/12/2014)
  [Generic Unit of Work & Extensible Repository in ASP.NET MVC & Entity Framework](https://blog.longle.io/2013/10/09/upgrading-to-async-with-entity-framework-mvc-odata-asyncentitysetcontroller-kendo-ui-glimpse-generic-unit-of-work-repository-framework-v2-0/)  

### v1.x (docs updated - 1/7/2014)
  [Generic Unit of Work and Repository Introduction & Overview](https://blog.longle.io/2013/05/11/genericizing-the-unit-of-work-pattern-repository-pattern-with-entity-framework-in-mvc/)  
