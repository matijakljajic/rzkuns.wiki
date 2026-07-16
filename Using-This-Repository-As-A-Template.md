# Using This Repository As A Template

This repository can be reused as a pattern library for similar course projects.

Do not copy everything blindly. Copy the structure and the approach.

The safest mindset is probably: "reuse what helps me understand the architecture, but simplify anything I cannot clearly explain myself."

## It's a Reference, NOT a Blueprint

This repository is primarily a course project, not a production-ready blueprint.

In particular:

- JWT is not implemented
- authentication is kept inside `api-gateway` for simplicity
- some modeling decisions are slightly redundant but still useful for teaching and defense

That means the repository is best reused as:

- a microservice learning example
- a defense preparation example
- a starting point for course-level architecture

and not as a direct real-world template without redesign.

## Good things to reuse

### 1. Service split by capability

This is the strongest reusable idea in the whole project.

Representative files:

- [`ViewingService.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/service/ViewingService.java)
- [`ReservationService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ReservationService.java)
- [`PaymentService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/PaymentService.java)

### 2. `controller -> service -> repository/client` layering

This keeps the code simple enough for oral defense.

Representative files:

- [`ViewingController.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/controller/ViewingController.java)
- [`ViewingService.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/service/ViewingService.java)
- [`ViewingRepository.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/repository/ViewingRepository.java)

### 3. DTO validation plus global exception handling

This gives controlled request validation and good error responses without cluttering controllers.

Representative files:

- [`FilmRequest.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/dto/request/FilmRequest.java)
- [`ReservationCreateRequest.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/dto/request/ReservationCreateRequest.java)
- [`PaymentPayRequest.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/dto/request/PaymentPayRequest.java)
- [`CustomResponseExceptionHandler.java` in api-gateway](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/exception/CustomResponseExceptionHandler.java)

### 4. Feign wrapper pattern

Reuse:

- raw Feign interface
- wrapper service
- local exception mapping
- resilience annotations on the wrapper

Representative files:

- [`ViewingClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/client/ViewingClient.java)
- [`ViewingClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ViewingClientService.java)
- [`ReservationClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/client/ReservationClient.java)
- [`ReservationClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/ReservationClientService.java)

### 5. Gateway ownership model

Reuse the idea that:

- auth data can live in the gateway
- business customer data can live elsewhere
- gateway forwards trusted identity headers
- owning services perform final ownership checks

Representative files:

- [`AppUser.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/entity/AppUser.java)
- [`AuthService.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/service/AuthService.java)
- [`TrustedIdentityHeaderFilter.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/security/TrustedIdentityHeaderFilter.java)
- [`ReservationService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ReservationService.java)

## Things to simplify if you are starting from zero

If the project feels too large, simplify in this order:

1. keep HTTP Basic first
2. keep only one resilience boundary at a time
3. build only the first cross-service flow before adding refunds
4. add Docker only after local runs work

## Things not to skip

Even in a smaller project than this, do not skip:

- validation
- exception handling
- one meaningful business rule per service
- at least one cross-service flow
- central gateway protection
- separate ownership of data

## Final advice

You have to be able to clearly explain:

- why the services are split this way
- where each business rule lives
- how services communicate
- how errors are handled
- how the full request path works from gateway to database
- how auth functions