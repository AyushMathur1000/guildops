# API Documentation

## Intended API

The project plans to let a game system send HTTP requests and receive JSON
responses. This is a **REST API**: it uses web addresses for things such as
guilds, and standard HTTP actions to read or change them.

The [project instructions](../GuildOps_Project_Instructions.md) suggest
starting routes with `/api/v1`, checking input at the request boundary, and
returning a consistent error format. Requests and responses should use small
data structures made for the API, rather than exposing database objects.
Problem Details (RFC 9457), a published format for API errors, is preferred
if the chosen Spring Boot version supports it.

The guide gives illustrative guild and membership routes, but final
operations depend on the approved domain behavior and game integration. They
are not current API contracts.

## Implemented API

No controllers, routes, or public request/response contracts were found in
checked-in application source. Spring MVC and Bean Validation dependencies are
present, but no endpoints are implemented.

When routes are added, document their addresses, input, output, access checks,
error behavior, and tests. **Authentication** checks who sent a request;
**authorization** checks whether that caller may do the requested action.
Never return database objects directly or reveal stack traces and sensitive
details in an error response.
