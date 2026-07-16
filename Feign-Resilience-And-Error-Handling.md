# Feign Resilience And Error Handling

This is the part that usually feels the most "microservice-like", because it is where local business logic meets remote calls, failures, retries, and mapped exceptions.

## Feign setup pattern

A clean project uses three pieces:

1. `@EnableFeignClients` on the application class
2. a small `@FeignClient` interface
3. a wrapper service around that client

In this repository:

- `ViewingClient` is the raw client
- `ViewingClientService` is the wrapper
- `ReservationClient` is the raw client
- `ReservationClientService` is the wrapper

Direct code examples:

- [`ReservationServiceApplication.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/ReservationServiceApplication.java)
- [`PaymentServiceApplication.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/PaymentServiceApplication.java)
- [`ViewingClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/client/ViewingClient.java)
- [`ReservationClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/client/ReservationClient.java)

The wrapper is where remote concerns belong.

## Why not call Feign directly from business services

If you put Feign directly into core business methods, you usually end up mixing:

- business rules
- remote error mapping
- retry logic
- circuit breaker logic

The wrapper keeps those concerns in one place.

Good wrapper examples:

- [`ViewingClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ViewingClientService.java)
- [`ReservationClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/ReservationClientService.java)

## How Feign exceptions are mapped

Remote business errors come back as `FeignException`.

The wrapper catches them and converts them into local exceptions:

- `400` -> `BadRequestException`
- `403` -> `ForbiddenException`
- `404` -> `ResourceNotFoundException`
- `409` -> `ConflictException`

If the remote response body contains a useful `message`, the wrapper reuses it through `fromRemoteMessage(...)` helper methods.

This is why the local service can still return its own controlled error JSON even when the problem started in another service.

Look at:

- [`ViewingClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ViewingClientService.java)
- [`ReservationClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/ReservationClientService.java)
- [`AuthService.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/service/AuthService.java)

## How the global error handler fits in

Each service has:

- `CustomResponseExceptionHandler`

The flow is:

1. service throws local exception
2. global handler catches it
3. HTTP response is produced with controlled status and JSON body

That keeps controllers clean and responses consistent.

Direct code examples:

- [`CustomResponseExceptionHandler.java` in `reservation-service`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/exception/CustomResponseExceptionHandler.java)
- [`CustomResponseExceptionHandler.java` in `payment-service`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/exception/CustomResponseExceptionHandler.java)

## Retry

`Retry` is for temporary technical failures.

Typical use:

- remote service is still starting
- brief timeout
- short connection issue

It should not retry normal business rejections.

That is why business exceptions are ignored in Resilience4j config.

Config files:

- [`reservation-service.properties`](https://github.com/matijakljajic/rzkuns/blob/main/config-repo/reservation-service.properties)
- [`payment-service.properties`](https://github.com/matijakljajic/rzkuns/blob/main/config-repo/payment-service.properties)

## Circuit breaker

The circuit breaker protects the caller from repeatedly waiting on a failing remote service.

If too many recent technical failures happen:

- the circuit opens
- the wrapper goes straight to fallback
- the service returns a controlled `503`

In this repository, fallbacks throw `ServiceUnavailableException`.

## Why ignored exceptions exist

Ignored exceptions tell Resilience4j:

- do not treat `400`, `404`, `409`, and similar business results as infrastructure instability

Example:

- seat already reserved -> `409 Conflict`

That is not a broken service. It is a valid business outcome.

## Study pattern from this repo

- Feign interface for the raw remote API
- wrapper service for mapping and resilience
- business service for actual domain logic
- global exception handler for final HTTP response