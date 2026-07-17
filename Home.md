# Cinema Booking System – Wiki

This wiki is meant to help future students learn how to build a Spring Boot microservice backend for the Faculty of Sciences course **Razvoj zasnovan na komponentama** (eng. _Component Based Development_).

It uses this repository as a concrete case study, but the main goal is broader:

- understand how to split a project into microservices
- understand where business rules should live
- understand how services call each other
- understand how to add gateway, config server, discovery server, and Docker without turning the project into boilerplate soup

## Important warning

This wiki is written by a past student for future students who'll take the same course.

The project is good enough to demonstrate course architecture and typical backend patterns, but it is **not** meant to be presented as an ideal real-world production design.

Important limitations of the current implementation:

- it does not implement JWT for authorization 
(hypothetically, there would only be [TLS](https://www.geeksforgeeks.org/computer-networks/difference-between-secure-socket-layer-ssl-and-transport-layer-security-tls/) to safeguard basic account info)
- authentication data is coupled with `api-gateway` for simplicity
- some model and flow decisions are intentionally simplified
- some parts of the model may be somewhat redundant, even if they are still adequate for explaining the architecture

So the right way to use this wiki is:

- learn how to structure and explain a microservice system
- learn how gateway, discovery, config, Feign, validation, and error handling fit together
- do not treat every implementation choice here as a best-practice production template

## What this repository already demonstrates

- 3 domain microservices with separate databases
- service-to-service communication through OpenFeign
- business flows that are more than plain CRUD
- validation and centralized error handling
- API Gateway with authentication and authorization
- Eureka naming server
- Spring Cloud Config Server
- local H2 runs and containerized MySQL runs

## Recommended reading order

1. [Course Blueprint](https://github.com/matijakljajic/rzkuns/wiki)
2. [Recommended Development Order](https://github.com/matijakljajic/rzkuns/wiki/Recommended-Development-Order)
3. [Service Split And Data Ownership](https://github.com/matijakljajic/rzkuns/wiki/Service-Split-And-Data-Ownership)
4. [Request Flow Patterns](https://github.com/matijakljajic/rzkuns/wiki/Request-Flow-Patterns)
5. [Gateway Security And Ownership](https://github.com/matijakljajic/rzkuns/wiki/Gateway-Security-And-Ownership)
6. [Feign Resilience And Error Handling](https://github.com/matijakljajic/rzkuns/wiki/Feign-Resilience-And-Error-Handling)
7. [Using This Repository As A Template](https://github.com/matijakljajic/rzkuns/wiki/This-Repository-As-A-Template)

## The central lesson

Do not split services by table. Split them by **business capability**.

In this repository:

- `viewing-service` owns schedule and seat state
- `reservation-service` owns reservations and reservation status
- `payment-service` owns payment attempts, payment state history, and refunds
- `api-gateway` owns authentication data and public route protection

That single design decision makes the rest of the architecture easier to explain and defend.

## Good first code examples

If you want to connect the wiki to the actual implementation quickly, start here:

- [`SecurityConfig.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/config/SecurityConfig.java)
- [`TrustedIdentityHeaderFilter.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/security/TrustedIdentityHeaderFilter.java)
- [`ViewingService.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/service/ViewingService.java)
- [`ReservationService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ReservationService.java)
- [`PaymentService.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/service/PaymentService.java)