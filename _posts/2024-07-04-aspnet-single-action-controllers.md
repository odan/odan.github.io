---
title: Use-Case Handlers in ASP.NET Core Without MediatR
layout: post
comments: true
published: true
description:
keywords: aspnet, csharp, handler, MediatR
---

*Exploring Request Handler Strategies*

*Simplicity in ASP.NET Core: Use-Case Handlers vs. MediatR*

When building modern web applications with ASP.NET Core,
the simplicity and efficiency of your architecture can be a
key determinant of both maintainability and performance.
One of the popular libraries often employed to facilitate
the implementation of the Mediator pattern is [MediatR](https://github.com/jbogard/MediatR).

While MediatR is a robust and highly useful library for handling
complex scenarios involving many interdependent services
and handlers, it might not be necessary when using focused use-case handlers.

Use-case handlers provide a focused approach to handling HTTP requests.
Instead of grouping **multiple actions (endpoints)** in one controller,
each handler focuses on **executing one use case**.

**Simplicity and Directness**

Each handler handles **one use case**. ASP.NET Core Minimal APIs map routes
to these handlers without requiring MVC controller classes.
You don't need any additional package or any configuration
to implement focused handlers, because this is just
an architectural choice and everything is already there.

Use-case handlers are designed with simplicity in mind.
Each handler handles one specific use case, making the flow of
data and control straightforward and easy to follow.
MediatR introduces an **additional layer of abstraction** that can obscure this simplicity.

Without MediatR, a route invokes its handler directly, and the handler calls
the required services or repositories. This directness is
beneficial for understanding and maintaining the code.

Adding MediatR means introducing extra steps: the endpoint sends
a request to MediatR, which then dispatches it to the appropriate handler.
For simple use-case handlers, this added complexity is often unnecessary.

By calling dependencies directly from the handler, the request flow stays clear.

This is one of my pain points using MediatR: Debugging issues.

When it comes to maintainability, having fewer moving parts generally
makes life easier. Debugging issues in a simple, direct flow from
the endpoint to the handler and its dependencies is more straightforward than tracing
through multiple layers of abstraction. With MediatR, you might
need to jump through additional hoops to understand the path
a request takes, especially if your handlers are complex
or involve multiple steps.

Unit testing in a system without MediatR is simpler.
Focused handlers allow you to replace dependencies with
alternate implementations as needed, facilitating isolation testing
without the need to accommodate a mediation layer. In contrast,
using MediatR introduces an additional abstraction that requires
careful consideration in test setups, potentially complicating the testing process.

## Example of a Use-Case Handler

To illustrate the concept, here is a simple handler in an ASP.NET Core Minimal API.

**A use-case handler is a class with one method that handles one use case.**

This approach can be particularly useful in microservices or
when you want to adhere to the Single Responsibility Principle (SRP).

```cs
namespace MyApi.Application.Ping;

public static class PingHandler
{
    public static IResult Handle()
    {
        return Results.Ok("Hello, World!");
    }
}
```

Map the route to the handler in `Program.cs`, for example with `app.MapGet("/api/ping", PingHandler.Handle)`. The handler contains only the use-case logic and returns the HTTP result.

**Benefits of Use-Case Handlers**

* Each handler has a single responsibility,
making the codebase easier to understand and maintain.

* New developers can quickly grasp the purpose of each handler and endpoint.

* Each handler focuses on one specific use case, supporting a clean separation of concerns.

* This separation aligns with the Single Responsibility Principle (SRP),
which states that a class should have only one reason to change.

* Unit tests can be more straightforward because each handler has a singular focus.

* Debugging is simplified because the flow of data is direct and less convoluted.

* In large applications or microservices, managing one handler per use case
can lead to a more modular architecture. Each handler can be developed,
tested, and deployed independently.

**Naming Handler Classes**

For applications with many endpoints, this approach can lead to a large number of handlers.
Proper organization and naming conventions are essential.

Handlers can be named based on the specific use case they perform.
The naming should be clear and descriptive to reflect their single responsibility.
Here are some naming examples for handlers:

### Example: Path + HTTP-Method

This convention includes the route (url path), and the used HTTP method.

**Get User**

* Route: `GET api/users/{id}`
* Handler Name: `GetUserHandler`

**Create User**

* Route: `POST api/users`
* Handler Name: `CreateUserHandler`

**Update User**

* Route: `PUT api/users/{id}`
* Handler Name: `UpdateUserHandler`

**Delete User**

* Route: `DELETE api/users/{id}`
* Handler Name: `DeleteUserHandler`

This approach gives each handler a clear use-case name, making it easier to understand, test, and manage.

## A More Complex Scenario with Dependency Injection

In ASP.NET Core Minimal APIs, a use-case handler receives its dependencies directly, validates the request, performs the operation, and returns an HTTP result. The route stays in the composition root.

```cs
namespace Demo.Application.Users.CreateUser;

using Demo.Application.Users.GetUser;
using Demo.Infrastructure.Security;

public static class CreateUserHandler
{
    public static async Task<IResult> Handle(
        CreateUserValidator validator,
        CreateUserRepository repository,
        PasswordHasher passwordHasher,
        ILoggerFactory loggerFactory,
        CreateUserRequest request,
        CancellationToken cancellationToken = default)
    {
        var logger = loggerFactory.CreateLogger(nameof(CreateUserHandler));
        logger.LogInformation("Create new user {request}", request);

        var validationResult = await validator.ValidateRequest(request, cancellationToken);
        if (!validationResult.IsValid)
        {
            return Results.ValidationProblem(validationResult.ToDictionary());
        }

        try
        {
            var userId = await repository.InsertUser(
                request.Username,
                request.Email,
                passwordHasher.Hash(request.Password!),
                request.FirstName,
                request.LastName,
                cancellationToken);

            var response = new CreateUserResponse { UserId = userId };
            logger.LogInformation("User created. User-ID: {userId}", userId);

            return Results.CreatedAtRoute(
                GetUserHandler.RouteName,
                new { id = response.UserId },
                response);
        }
        catch (Exception exception)
        {
            logger.LogError(exception, "Failed to create user");
            throw;
        }
    }
}
```

The route mapping remains outside the handler, in `Program.cs`. This keeps HTTP routing in the composition root and the use case in its own focused class. ASP.NET Core resolves the handler parameters from dependency injection and binds the request body to `CreateUserRequest`.

## Conclusion

MediatR is an excellent tool for complex applications where
decoupling and managing dependencies between various parts of the system is necessary.
However, the benefits of MediatR may not outweigh the costs.
By keeping your architecture simple, direct, and free from unnecessary abstractions,
you can enhance the maintainability, performance, and clarity of your code.

For many scenarios, focused use-case handlers are a more straightforward
approach that also can be the most efficient and effective choice.

