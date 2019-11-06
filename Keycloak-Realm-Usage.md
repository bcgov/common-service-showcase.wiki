## Common Service Realm  
### Purpose
A single realm is being used to grant access to all the APIs that will be supported by our team. The GETOK app is built as an onboarding tool which has access to create Service Clients in the  Common Service Keycloak Realm.  GETOK could also be given access to other authentication services that are being used to provide access to common services maintain by other teams.  
## Showcase Application Realm  
### Purpose
A single realm is being used to control authentication and authorization for applications that showcase the capabilities of common services. This allows a JWT to contain roles for multiple common service showcase applications.    
## Application Specific Realm  
### Purpose  
For standards applications. Each application will have its own Realm.
  