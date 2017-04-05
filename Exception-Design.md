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

## Exception Management Design
Management of exceptions in the Development Framework divided into two main sections
### 1. Throwing Exception
Development Framework built according to Domain Driven Design and 3 Layers Architecture.
Therefore, Business Logic Layer and Data Access Layer are two main sources of previous six types of exceptions, and those two layers are not allowed to handle or catch any exception except in case of wrapping that exception and re-throw it in the form of the six types of exceptions.
### 2. Handling Exception
Best Practices of exception management is to leave all lower layers of architecture to throw exceptions and only one central place handle these exception and take actions according to their types. In Development Framework the Layer that handling exceptions is the Presentation layer of all kinds (Web Application, Web Service, Job as Windows Service, etc)
#### a. Web Application Exception Handling
Web Application Presentation Layer in Development Framework must handle all types of exceptions that may be thrown from the lower layers and take standard for most of them

#### i. ArgumentException:
these types of exception must not be caught in Development and Testing time because they revile the incorrect problems in code which must came from bad practices of calling methods, so these types of exception must be solved directly in code whenever it happened and it should not be delayed.

#### ii. PermissionException
these types of exception must be caught in a central place that redirect the application to a unified page of you don’t have a permission and 401 error code must be returned to the browser to allow the firewall detect that some resource requested without enough permission. On the other hand, verbose log must be logged here to track what happened in production environment.

#### iii. ValidationException
Must be caught on the level of Action Method in Controller. Because descriptive information must be returned to user to correct her/his, form and submit to server again. In addition to logging that incorrect data was submitted to server and passed from Form Validation that must be done on the level of View Model and reach the Business Layer and in its turn throw Exception that incorrect data reached and it need to be fixed first.

#### iv. BusinessRuleException
Must be caught on the level of Action Method in Controller. Because very clear message must appear to the user says your current action violate specific business rules and you need to correct your submission. In addition to logging that violation to facilitate tracking in production environment.

#### v. EntityNotFoundException
Is used to drive the execution path without fear of object reference not set to an instance of an object exception, because these types of exception must be caught in a central place and redirect the application to unified page and return 404 error code to browser to facilitate the firewall work to prevent these types of calling in future, logging these exception is very important in operation while you are in production environment. 

#### vi. RepositoryException
This exception must be handled in central place logged verbosely and redirect the application to unified page with 500-error code returned to browser. Because this type of exception will not be thrown if there is no something disaster happened inside the application (Database Down, Credential to Web Service or Database is not correct, could not write to file etc.)
