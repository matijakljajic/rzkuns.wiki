# Request Flow Patterns

## Pattern 1: single-service business rule

Example:

- `POST /viewings`

Flow:

1. controller receives DTO
2. validation checks request fields
3. service loads related local entities
4. service computes derived data
5. service enforces business rule
6. repository persists data
7. response DTO is returned

In this repository:

- `ViewingService` calculates `endTime`
- checks hall overlap
- creates seats automatically from the hall layout

Direct code examples:

- [`ViewingController.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/controller/ViewingController.java)
- [`ViewingService.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/service/ViewingService.java)
- [`ViewingRepository.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/repository/ViewingRepository.java)

## Pattern 2: one remote dependency

Example:

- `POST /reservations`

Flow:

1. reservation request enters `reservation-service`
2. service checks the customer locally
3. service loads viewing details remotely
4. service reserves seats remotely
5. service stores local reservation rows
6. if local persistence fails after seat reservation, it tries to release those seats again

Direct code examples:

- [`ReservationController.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/controller/ReservationController.java)
- [`ReservationService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ReservationService.java)
- [`ViewingClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ViewingClientService.java)

## Pattern 3: state machine plus remote confirmation

Example:

- `POST /payments/pay`

Flow:

1. `payment-service` creates a `PaymentAttempt`
2. card data is validated locally
3. reservation is loaded remotely
4. business checks are applied
5. fake processor approves or declines
6. on success, reservation is confirmed remotely
7. latest `PaymentState` becomes `PAID`
8. on failure, latest `PaymentState` becomes `DECLINED` or `VALIDATION_FAILED`

Direct code examples:

- [`PaymentController.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/controller/PaymentController.java)
- [`PaymentService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/PaymentService.java)
- [`CardValidator.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/validation/CardValidator.java)

## Pattern 4: refund with business precondition

Example:

- `POST /payments/{id}/refund`

Flow:

1. load `PaymentAttempt`
2. load latest `PaymentState`
3. allow refund only if latest state is `PAID`
4. create `Refund`
5. create new `PaymentState` with `REFUNDED`
6. cancel the linked reservation remotely if needed

Direct code examples:

- [`PaymentService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/PaymentService.java)
- [`Refund.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/Refund.java)
- [`PaymentState.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/PaymentState.java)

## Layering pattern used across the repo

The current codebase mostly follows:

- controller
- service
- repository
- client
- exception
- dto

## Good thing to remember

Good microservice endpoints should show business flow:

1. validate
2. enforce rules
3. call remote owner if needed
4. persist local state
5. return DTO