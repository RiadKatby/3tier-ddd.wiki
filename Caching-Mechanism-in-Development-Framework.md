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

## Cache Providers
Following is the `ICacheProvider `interface which has 3 different implementations that support almost all caching topologies

`/// <summary>`    
`/// Represent main functionality of any Caching Provider.`    
`/// </summary>`    
`public interface ICachingProvider : IDisposable`    
`{`    
    `/// <summary>`    
    `/// Set specified value in cache.`    
    `/// </summary>`    
    `/// <typeparam name="T">Type of value that will be cached.</typeparam>`    
    `/// <param name="key">key of cached item.</param>`    
    `/// <param name="value">value that will be cached.</param>`    
    `/// <param name="priority">the proiorty of cached value.</param>`    
    `/// <param name="timeoutInSeconds">life length of cache item, null if it is forever.</param>`    
    `void Set<T>(string key, T value, CacheItemPriority priority = CacheItemPriority.Default, int? timeoutInSeconds = null);`    

    `/// <summary>`    
    `/// Remove specific cache item.`    
    `/// </summary>`    
    `/// <param name="key">key of cache item that will be removed.</param>`    
    `void Clear(string key);`    

    `/// <summary>`    
    `/// Determmines if specific key already cached or not.`    
    `/// </summary>`    
    `/// <param name="key">key of cached item.</param>`    
    `/// <returns>True, if item already cached. False otherwise.</returns>`    
    `bool Exists(string key);`    

    `/// <summary>`    
    `/// Trying to get cached item from cache.`    
    `/// </summary>`    
    `/// <typeparam name="T">Type of item to get.</typeparam>`    
    `/// <param name="key">key of cached item.</param>`    
    `/// <param name="value">the value if it is already cached. Default value if it is not cached.</param>`    
    `/// <returns>True, if item exist in cache. False otherwise.</returns>`    
    `bool TryGet<T>(string key, out T value);`    

    `int Increment(string key, int defaultValue, int incrementValue, CacheItemPriority priority = CacheItemPriority.Default);`    

`}`    

### ICachingProvider implementations came as the following
#### 1.	NoCacheProvider
Which used in Debug mode, to not cache any result data came from any repository

#### 2.	CacheProvider.InMemory
This provider is suitable when Business Logic Layer deployed on one server and no load balancing is implemented in that topology, because this provider is depending on runtime caching on the same server’s memory.

#### 3.	CacheProvider.Redis
This provider benefits from the Redis NoSql, key-value pair database that is the most important caching server in the market, this is used to support caching in 3 tire topology when load balancing and high availability is must.


