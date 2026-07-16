# Gateway Security And Ownership

In a course project like this, to keep things simple, it is a good place to centralize:

- authentication
- route protection
- high-level authorization
- trusted forwarding of user identity

## Current repository approach

This repository currently uses:

- Spring Security
- HTTP Basic authentication
- local `AppUser` storage in `api-gateway`

Direct code examples:

- [`SecurityConfig.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/config/SecurityConfig.java)
- [`AppUser.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/entity/AppUser.java)
- [`AppUserDetailsService.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/security/AppUserDetailsService.java)

That is intentionally done and good enough for a course project when the main goal is to show understanding of authentication and authorization. You can upgrade to JWT easily if you want or if need be.

## Authentication versus authorization

Authentication answers:

- who is the caller

Authorization answers:

- what is the caller allowed to do

In the gateway:

- username and password authenticate the caller
- role-based rules decide whether the route is allowed

## Why trusted headers matter

After authentication, the gateway forwards trusted identity values:

- user id
- username
- role
- customer id

Downstream services use these values for final ownership checks.

The important rule is:

- client-supplied `X-Authenticated-*` headers must not be trusted directly
- the gateway must strip and rebuild them

Direct code examples:

- [`TrustedIdentityHeaderFilter.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/security/TrustedIdentityHeaderFilter.java)
- [`TrustedIdentityHeaders.java`](https://github.com/matijakljajic/rzkuns/blob/main/api-gateway/src/main/java/com/matijakljajic/rzk_cinema/api_gateway/auth/security/TrustedIdentityHeaders.java)

## Where ownership is finally enforced

The gateway should not try to know the entire business world.

In this repository:

- the gateway decides whether a role may attempt a route
- `reservation-service` decides whether a `CUSTOMER` owns a reservation or customer profile
- `payment-service` forwards trusted identity headers to `reservation-service`, which then applies reservation ownership rules

Direct code examples:

- [`ReservationService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/service/ReservationService.java)
- [`CurrentRequestUserService.java`](https://github.com/matijakljajic/rzkuns/blob/main/reservation-service/src/main/java/com/matijakljajic/rzk_cinema/reservation_service/security/CurrentRequestUserService.java)
- [`FeignTrustedIdentityHeaderConfig.java`](https://github.com/matijakljajic/rzkuns/blob/main/payment-service/src/main/java/com/matijakljajic/rzk_cinema/payment_service/config/FeignTrustedIdentityHeaderConfig.java)

## Why this pattern works well

It avoids two bad extremes:

- putting all ownership logic into the gateway
- putting all security logic into every domain service

Instead:

- coarse protection lives in the gateway
- fine ownership rules live in the owning service

## If you want JWT later

HTTP Basic is practically a first step, not a dead end. The current structure is compatible with a later JWT migration because:

- auth code is already isolated in `api-gateway`
- domain services do not own the auth database
- trusted identity forwarding is already a separate concern