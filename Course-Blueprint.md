# Course Blueprint

This page maps a typical microservices course rubric to concrete implementation choices.

Read it as a shortcut for where the points usually are, what is worth building early, and where you can easily lose time.

## Where the points usually are

### 1. Domain microservices

You usually want to show:

- at least 3 domain-specific services
- a clear business split
- separate databases for the services that own data
- business rules beyond plain CRUD

In this repository, that is:

- [`viewing-service`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service)
- [`reservation-service`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service)
- [`payment-service`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service)

### 2. Inter-service communication

You should have at least one meaningful cross-service flow.

In this repository:

- [`ViewingClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/client/ViewingClient.java): `reservation-service` calls `viewing-service`
- [`ReservationClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/client/ReservationClient.java): `payment-service` calls `reservation-service`
- [`ReservationCustomerClient.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/client/ReservationCustomerClient.java): `api-gateway` calls `reservation-service` during registration

### 3. Validation and error handling

You should show:

- Bean Validation on request DTOs
- local business exceptions
- one global exception handler per service
- controlled HTTP status codes and error payloads

Concrete examples:

- [`ViewingRequest.java`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/dto/request/ViewingRequest.java)
- [`CustomResponseExceptionHandler.java` in `viewing-service`](https://github.com/matijakljajic/rzkuns/blob/main/viewing-service/src/main/java/com/matijakljajic/rzk_cinema/viewing_service/exception/CustomResponseExceptionHandler.java)

### 4. API Gateway

Your gateway should do more than simple forwarding.

Useful responsibilities:

- public entry point
- authentication
- route protection
- path routing
- trusted identity forwarding to downstream services

Concrete examples:

- [`SecurityConfig.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/config/SecurityConfig.java)
- [`TrustedIdentityHeaderFilter.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/security/TrustedIdentityHeaderFilter.java)
- [`api-gateway.properties`](https://github.com/matijakljajic/rzkuns/blob/main/config-repo/api-gateway.properties)

### 5. Naming server

Use Eureka or an equivalent naming server so services call each other by service name instead of hardcoded host and port values.

### 6. Config server

Use a central config source so ports, datasource settings, gateway routes, and resilience config do not live only inside each service.

Concrete examples:

- [`config-server`](https://github.com/matijakljajic/rzkuns/blob/main/config-server)
- [`config-repo`](https://github.com/matijakljajic/rzkuns/blob/main/config-repo)

### 7. Docker

For project submission, it helps a lot to have:

- one Dockerfile per application
- one compose file for local container startup
- published image links or a compose file that uses images

Concrete examples:

- [`docker-compose.yml`](https://github.com/matijakljajic/rzkuns/blob/main/docker-compose.yml)
- [`docker-compose.images.yml`](https://github.com/matijakljajic/rzkuns/blob/main/docker-compose.images.yml)
- [`docker-links.txt`](https://github.com/matijakljajic/rzkuns/blob/main/docker-links.txt)

## What not to over-focus on

You can easily lose time on things that do not earn enough points for the effort:

- too many generic CRUD endpoints
- a frontend
- over-engineered abstractions
- premature JWT/OAuth complexity
- distributed consistency patterns before the basic business flow even works

## A good minimum mindset

Build one clean business slice first, then expand.

In this repository, the best mental model is:

1. viewing schedule and seats
2. reservation flow over viewings
3. payment flow over reservations
4. gateway, config, discovery, Docker

That order produces a project that both works and is easy to explain.