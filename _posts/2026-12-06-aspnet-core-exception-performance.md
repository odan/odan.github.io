---
title: ASP.NET Core - The Performance Cost of Throwing Exceptions
layout: post
comments: true
published: true
description: Compare FluentValidation exceptions with returning validation errors as Problem Details in ASP.NET Core.
keywords: aspnet, csharp, fluentvalidation, validation, problemdetails
---

With [FluentValidation](https://docs.fluentvalidation.net/), a handler can deal with invalid input in two ways: throw a [`ValidationException`](https://docs.fluentvalidation.net/en/latest/advanced.html#throwing-exceptions) for middleware to handle, or return the validation errors directly.

## Throwing a ValidationException

FluentValidation can throw when a request fails validation:

```csharp
await validator.ValidateAndThrowAsync(request, cancellationToken);

var userId = await repository.InsertUser(request, cancellationToken);
return Results.Created($"/api/users/{userId}", new { UserId = userId });
```

Middleware must catch `ValidationException` and turn it into an HTTP 400 response. Without that mapping, the request may result in a 500 response.

## Returning validation errors from the handler

Or validate normally and return the errors from the handler:

```csharp
var validationResult = await validator.ValidateAsync(request, cancellationToken);

if (!validationResult.IsValid)
{
    return Results.ValidationProblem(validationResult.ToDictionary());
}

var userId = await repository.InsertUser(request, cancellationToken);
return Results.Created($"/api/users/{userId}", new { UserId = userId });
```

`Results.ValidationProblem` returns an HTTP 400 response with the errors in Problem Details format. The handler stops before doing any database work. This keeps the flow clear, though the handler now creates the HTTP response itself.

## The performance difference

Throwing exceptions in .NET is much slower than returning a result. In one measurement, validation took about **140 ms** when using exceptions and **10 ms** when returning a result. These are example measurements, not fixed timings; results depend on the application and benchmark. Database and network time can also outweigh validation in a real request.

Why does throwing take longer? .NET records a stack trace when it creates an exception. ASP.NET Core then unwinds the call stack until exception-handling middleware catches it. The middleware has to recognize the validation error, build a response, and write it. Returning `Results.ValidationProblem(...)` skips the exception and stack unwinding, so the handler can create the response directly.

I have not seen the same slowdown when throwing exceptions in Java. That makes me think ASP.NET Core may still have room to improve here. This is my experience, not a benchmark comparing the two runtimes. A fair comparison would use the same validation rules, response handling, and test setup in both.

## Which approach should you choose?

Use `Results.ValidationProblem(...)` for expected validation failures. Throw exceptions for rare, unexpected events that indicate a technical error. This is what exceptions are for: failures that should not happen during normal operation.

Returning an error result for every possible technical failure can lead to repeated `if` checks throughout the call chain, as is common in Go. That can make the normal path harder to read and maintain. Keep expected outcomes, such as invalid input, in the result flow; reserve exceptions for exceptional failures.

If you want to handle, transform, and log validation failures centrally in middleware, throwing `ValidationException` is also an option. Just keep in mind the performance cost when validation failures are frequent.

## Read more

* [Microsoft: Best practices for exceptions](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions) - recommends avoiding exceptions for common conditions and using them for exceptional events.
* [Microsoft: ASP.NET Core performance best practices](https://learn.microsoft.com/en-us/aspnet/core/performance/performance-best-practices) - advises against using exceptions for normal program flow, especially in hot code paths.
* [dotnet/runtime: Exception handling performance discussion](https://github.com/dotnet/runtime/issues/77568) - runtime developers discuss measurements and possible sources of exception-handling overhead.
