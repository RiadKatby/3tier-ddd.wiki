# Exception Design
Standards set of exceptions play main role in Development Framework because they transform the uncountable types of exception, which could be thrown in application into standard countable types of exception, which facilitate the prediction of execution paths in your application.

As you know effective bugs doesn’t came from happy path of execution however they came from the forks points in application, so making the forks point complies good design number of exception help the developer dominating the control over the application and its behavior.

## Standard Exception Types
We defined these types of exceptions in order to reflect all cases of exceptional execution paths that may be passed by throughout the execution of any Business Operation inside the Domain Layer of Development Framework. You can see that the order of these exceptions are chosen carefully because this is the order of checking and raising (if required) inside the Domain Layer.

### 1. ArgumentException
Domain Layer in Development Framework must be designed in a way that protect itself from any incorrect parameters, for that reason any Business Operation inside domain layer must first check if passed values of parameters are passed in a way that allow it to execute without any unexpected impediments that incorrect parameters may cause. All kind of ArgumentException (ArgumentNullException, ArgumentOutRangeException, etc.) allowed to be thrown.

### 2. PermissionException
Domain Layer in Development Framework must not starting the execution if the CurrentThread of execution doesn’t has the appropriate permission to execute that Business Operation method, so when the CurrentThread refers to either the current user is not logged in or he/she doesn’t has the appropriate permission to execute PermissionException must be thrown in the case.

### 3. ValidationException
Data that passes to Domain Layer Business Operations may be categorized into two general type (SearchCriteria, BusinessEntity) and in both cases; Business Operation must validate all data that may be passed inside those two types to make sure it is valid and safe to manipulate it before starting the main business logic.

### 4. BusinessRuleException
Business Operation inside Domain layer checking the business rules of all types (Constraints, Derivations, and Operation Rules) and when any violation of these business rules BusinessRuleException must be thrown.

### 5. EntityNotFoundException
Calling Business Operation from Domain Layer to retrieve business entity must throw EntityNotFoundException if that business entity is not found inside the persistence layer, and null must not be returned because the checking of that returned null will be spread throughout all code like a cancer 

### 6. RepositoryException
Data Access Layer of Development Framework may throw RepositoryException when anything out of excepted reasons happened and wrap the main exception within it. 
