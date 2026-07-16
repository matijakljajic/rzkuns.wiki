# Service Split And Data Ownership

This page explains the design rule that matters most in this course project: **data ownership**.

If you understand this part well, most of the rest of the architecture becomes much easier to justify.

## The rule

Each service owns:

- its own database
- its own tables
- its own business rules

Another service may store only the foreign ID it needs, then call the owning service when details are required.

## Current repository split

### `viewing-service`

Owns:

- `Film`
- `Hall`
- `Viewing`
- `ViewingSeat`

Why:

- this service is responsible for cinema schedule and seat availability

Code examples:

- [`Film.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/entity/Film.java)
- [`Hall.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/entity/Hall.java)
- [`Viewing.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/entity/Viewing.java)
- [`ViewingSeat.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/entity/ViewingSeat.java)

### `reservation-service`

Owns:

- `Customer`
- `Reservation`
- `ReservationSeat`
- `ReservationStatusHistory`

Why:

- this service is responsible for the reservation process and reservation lifecycle

Code examples:

- [`Customer.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/entity/Customer.java)
- [`Reservation.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/entity/Reservation.java)
- [`ReservationSeat.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/entity/ReservationSeat.java)
- [`ReservationStatusHistory.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/entity/ReservationStatusHistory.java)

### `payment-service`

Owns:

- `PaymentAttempt`
- `PaymentState`
- `Refund`

Why:

- this service is responsible for payment attempts, payment outcomes, and refunds

Code examples:

- [`PaymentAttempt.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/PaymentAttempt.java)
- [`PaymentState.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/PaymentState.java)
- [`Refund.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/Refund.java)

### `api-gateway`

Owns:

- `AppUser`

Why:

- this service holds authentication and authorization data

Code examples:

- [`AppUser.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/entity/AppUser.java)
- [`UserRole.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/entity/UserRole.java)

## A useful pattern: store IDs, not whole remote entities

Examples from this repository:

- `Reservation` stores `customerId` and `viewingId`
- `PaymentAttempt` stores `reservationId`
- `AppUser` stores `customerId`

Direct file references:

- [`Reservation.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/entity/Reservation.java)
- [`PaymentAttempt.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/PaymentAttempt.java)
- [`AppUser.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/entity/AppUser.java)

What it does **not** do:

- `reservation-service` does not import a JPA entity from `viewing-service`
- `payment-service` does not import a JPA entity from `reservation-service`

That is correct microservice practice for a course project.

## Why one-sided linking can be enough

The auth model is a good example.

- `AppUser` stores `customerId`
- `Customer` does not store `appUserId`

That is enough because:

- authentication belongs to the gateway
- business customer data belongs to `reservation-service`
- the link is needed mostly from auth toward business data, not the other way around

## Good signs that the split is healthy

- service names describe capabilities, not raw tables
- one service can explain clearly why it owns its entities
- remote IDs appear in the model where cross-service relationships exist
- there is no shared database access between services

## Common anti-patterns

Avoid these:

- one service per table
- shared database reads across services
- copying all remote entity fields locally without a clear reason
- putting auth fields into business customer tables
- exposing entities directly from controllers