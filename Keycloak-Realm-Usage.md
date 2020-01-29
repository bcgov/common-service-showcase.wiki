# Keycloak Realms

The Common Service Showcase team currently manages three logical Keycloak realms. Each realm is focused on providing a specific purpose or functionality for user/resource/service management.

## NR Get Token Realm (Natural Resources Get Token)

This realm is used to manage the onboarding process for users to the common services. The [GETOK](https://github.com/bcgov/nr-get-token) application leverages this realm to track and manage users and access to the common services through their registered application service clients.

## Common Service Realm (Yes Authorize My Service)

This realm is used to grant access to all common service APIs that are supported by our team. The GETOK application creates and manages the Service Clients that are stored within this realm. This realm will track the direct service client APIs of the common services, as well as the service clients which "subscribe" to them.

## Showcase Application Realm (nr-showcase)

This realm is used to control authentication and authorization for applications which showcase the capabilities of the common services. This allows a JWT to contain specific roles for multiple common service showcase applications.
  