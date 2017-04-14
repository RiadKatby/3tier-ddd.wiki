As defined in Standard Exception Types we have six standards types of exception that may be thrown while execution of the application, and of course, nothing except these types allowed to be thrown.

All types of exceptions must be caught and handled in a proper way. However, this catching and handling varied according to the type of exception, for that reason we divide the catching of exceptions into two types as follows

# Catch by Type
Specific set of exception types is handled in a central place, as they all need to report the users with a specific error page and http status code, to help firewall to detect that something wrong happened frequently on this URL.

## `EntityNotFoundException`
Type thrown either if the user does not has enough permission to access that business entity, or the user request a business entity that is not exists in the persistence store. Therefore, it caught in `OnException(ExceptionContext context)` method of `BaseController` and `EntityNotFound.cshtml` is rendered to response with 404 http status code. 

## `PermissionException`
Type thrown when caller invoke a method from mainly Business Logic Layer (Domain) and she/he does not has enough permission or does not logged in from the beginning. Therefore, it caught in `OnException(ExceptionContext context)` method of `BaseController` and `Unauthorized.cshtml` view rendered to response with 401 http status code.

## `RepositoryException`
Type thrown when any unexpected connection, accessibility, not found, incorrect credential error is happened while reaching external persistence store wither it is database or web service. Therefore, it caught in `OnException(ExceptionContext context)` method of `BaseController` and  `InternalServerError.cshtml` view rendered to response with 500 http status code.

## `ArgumentException`
All types that are derived from this Exception type may be thrown from the Domain to indicate that caller has invoked a method with incorrect parameter values. Therefore, they caught in `OnException(ExceptionContext context)` method of `BaseController` and  `InternalServerError.cshtml` view rendered to response with 500 http status code.

## Center Implementation

You can find how Catch by Type implemented in `BaseController.ExceptionHandling.cs` partial class as the following code snippet depict. 

----

protected override void OnException(ExceptionContext filterContext)
{
    // When exception thrown inside ActionMethod OnActionResultExecuting will not fired
    // so LayoutModel must be set here as well.
    ViewBag.LayoutModel = LayoutModel;
 
    var controllerName = filterContext.RouteData.Values["controller"].ToString();
    var actionName = filterContext.RouteData.Values["action"].ToString();
 
    ErrorModel model = new ErrorModel(filterContext.Exception, controllerName, actionName);
 
    if (TryHandleNotFound(filterContext, model))
    {
        Response.TrySkipIisCustomErrors = true;
        Response.StatusCode = 404;
        filterContext.Result = View("PageNotFound", model);
        return;
    }
 
    if (TryHandleUnauthorized(filterContext, model))
    {
        Response.TrySkipIisCustomErrors = true;
        Response.StatusCode = 401;
        filterContext.Result = View("Unauthorized", model);
        return;
    }
 
    if (TryHandleInternalError(filterContext, model))
    {
        Response.TrySkipIisCustomErrors = true;
        Response.StatusCode = 500;
        filterContext.Result = View("Error", model);
        return;
    }
}
----

# Catch by Case
Some exception types is thrown because of specific case that need you to take action according to that exception, these types of exception must be caught and handle the exception execution path in way that meet the business requirement.

## `BusinessRuleException`
Type thrown by the business domain developer when a specific business rule is violated and she/he need to report the user that he need to correct the input to meet the business rule. Therefore, it caught in the `ActionMethod` of `Controller` and engineering the `ActionMethod` in a way that meet the business rule and requirement and reporting the user if it is needed.

## `ValidationException`
Type thrown by the business domain developer when a specific business entity is passed to Business Logic Layer with invalid data or invalid format and she/he need to report the user that entered data fields must be corrected accordingly. Therefore, it caught in the `ActionMethod` of Controller and that `ActionMethod` must be engineered in a way that meet the data field validation and user must be reported if needed.
