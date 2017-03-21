# Caching Mechanism in Development Framework

Caching is very important crosscutting requirement in any business application, however within enterprise applications that our Development Framework is built to serve the importance of caching is increased considerably.

## Caching Considerations in Development Framework
While building the caching mechanism multiple considerations are taken into account to adapt caching element with our Design, and Development methodology

### 1.	Keep Business Logic Code as Transparent as possible
Separating the code of cache logic out of business logic code, to keep the focus of developer on Business Logic

### 2.	Domain Driven Design Adaptability
Building caching mechanism according the principles, artifact and best practices that Domain Driven Design dictate

### 3.	3 Tire Topology Compatibility
Taking into account that our systems will be deployed to 3 physically separated servers, with load balancing and high available environment, so all these deployment difficulties must be supported implicitly

### 4.	Keep Developer away of Cache Management
Writing and Reading from Cache Provider, Deleting old data from Cache Provider, all of that Cache Management operations are managed generically and automatically by Development Framework without any intervention from the developer

### 5.	Deployment Patterns of Caching Servers
When Load balancing and high availability came into the deployment environment, new difficulties of using the cached data on one server from the other server is came to the scene, and here Redis Server used to support multiple server Caching and Single Server Caching.

* ## Start from `IQueryConstraints<T>`
Main enhancements to support caching came into `IQueryConstraints<T>` interface to support the Generational Caching approach, which used to cache `IQueryResult<out T>` from `IGenericQueryRepository`; the following are newly added members:

`/// <summary>`    
`/// Force the result of this <see cref="IQueryConstraints{T}"/> to be cached.`    
`/// </summary>`    
`IQueryConstraints<T> WithCache();`

`/// <summary>`    
`/// Force the result of this <see cref="IQueryConstraints{T}"/> to be cached.`    
`/// </summary>`    
`/// <param name="priority">the priority of cached value.</param>`    
`/// <param name="timeoutInSeconds">life length of cache item, null if it is forever.</param>`    
`IQueryConstraints<T> WithCache(CacheItemPriority priority, int? timeoutInSeconds);`    

Just use one version of `WithCache()` method to force `IGenericQueryRepository` to cache the result and to not execute the query against the database in further calls.

You do not have to worry about when the Cached data will be invalid, because any call to methods of `IGenericRepository` will create new generation of caching for that Business Entity and hence all old data will be ignored and the Queries will be executed against the Database again then cached in the new generation.

* ## Passing by `GenericRepository`
New modifications are made to `GenericRepository` class to support generation creating whenever any (`Create`, `Update`, or `Delete`) method called that force old cached data to be abandon.

* ## Then `GenericWriteThroughCacheRepository`
This new custom implementation of `IGenericRepository` written especially to cache the Created, Updated, or even Deleted Business Entity, after `GenericRepository` creates new generation.

In this case, no need to retrieve the currently created business entity from the database as long as it has just been created, because this implementation will cache it directly in `ICacheProvider` after write it to database.
