# Recommended Development Order

Build in layers.

If you want something that is both defendable and realistically finishable before the deadline, this order works well.

## 1. Decide the business capability split

Before writing code, decide:

- which service owns which data
- which business actions cross service boundaries
- which IDs will be stored as references only

This is the most important architectural step.

## 2. Build one strong single-service slice first

Start with the simplest service that can already show:

- entities
- repositories
- validation
- exception handling
- one non-trivial business rule

In this repository, that service is `viewing-service`.

Why this is a good starting point:

- no remote communication is needed yet
- it already shows entities, DTOs, validation, and business rules
- it gives you demo data for later services

Good files to inspect:

- [`ViewingController.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/controller/ViewingController.java)
- [`ViewingService.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/service/ViewingService.java)
- [`DataInitializer.java` in viewing-service](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/config/DataInitializer.java)

## 3. Add a second service that depends on the first

Only after the first service is solid, add a second service that calls it.

In this repository:

- `reservation-service` depends on `viewing-service`

This introduces:

- OpenFeign
- service discovery
- cross-service business flow
- remote exception mapping

Good files to inspect:

- [`ReservationService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ReservationService.java)
- [`ViewingClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/client/ViewingClient.java)
- [`ViewingClientService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ViewingClientService.java)

## 4. Add a third service with state transitions or history

At this point, add the third service that shows a richer domain model.

In this repository:

- `payment-service` stores `PaymentAttempt`
- `PaymentState` stores the changing lifecycle
- `Refund` models reversal separately

Good files to inspect:

- [`PaymentAttempt.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/PaymentAttempt.java)
- [`PaymentState.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/entity/PaymentState.java)
- [`PaymentService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/PaymentService.java)

## 5. Add the gateway after the domain flows work

If you start with the gateway too early, you will spend time on:

- security setup
- route matching
- auth bugs

Representative files:

- [`SecurityConfig.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/config/SecurityConfig.java)
- [`AuthService.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/service/AuthService.java)

before the business code even exists.

## 6. Add discovery and centralized config

Once service-to-service calls exist, add:

- Eureka for service names
- Config Server for central settings

Representative files:

- [`DiscoveryServerApplication.java`](https://github.com/matijakljajic/rzkuns/blob/main/discovery-server/src/main/java/com/matijakljajic/rzk_cinema/discovery_server/DiscoveryServerApplication.java)
- [`ConfigServerApplication.java`](https://github.com/matijakljajic/rzkuns/blob/main/config-server/src/main/java/com/matijakljajic/rzk_cinema/config_server/ConfigServerApplication.java)
- [`config-repo/api-gateway.properties`](https://github.com/matijakljajic/rzkuns/blob/main/config-repo/api-gateway.properties)

These matter most after there is more than one service.

## 7. Add Docker last

Docker should package a working system, not rescue a broken one.

If the project does not run locally first, containerization will almost always make debugging slower.

## Short version

Use this sequence:

1. service split
2. first domain service
3. second service with Feign
4. third service with richer state
5. gateway
6. discovery and config
7. Docker and demo assets