# Showcase Team Roadmap

## Applications in Scope
|Acronym|Name|Type|Vision|Status|
|---|---|---|---|---|
|[GETOK](https://github.com/bcgov/nr-get-token/)|Get Token|Standard Application|Enable Self Service Access to Common Services for Developers|Awaiting NR Security approval of Database Auditing requirements before deployment to PROD|  
|[MSSC](https://github.com/bcgov/nr-messaging-service-showcase/)|Messaging Service|Showcase Application|To display capabilities and provide documentation for implementing|Can send Emails using the INT environment API|   
|[DOMO](https://github.com/bcgov/nr-document-management-showcase/)|Document Management|Showcase Application|To display capabilities and provide documentation for implementing|Current-state Process Documented|  
|[WORG](https://github.com/bcgov/nr-document-generation-showcase/)|Document Generation|Showcase Application|To display capabilities and provide documentation for implementing|Current-state Process Documented|  
|[MSSC-API](https://github.com/bcgov/nr-email-microservice/)|Messaging Service Wrapper|Microservice|Can be deployed as a container in your product to enable sending email, and checking the status|Ready for onboarding to Messaging API V1|
|[DS4PR](https://github.com/bcgov/nr-showcase-devops-tools/)|Deployment Strategy for Pull Requests|Common Component|A common, reusable deployment strategy for pull-request-based pipeline support on Openshift|Component being pull out into its own Repo for re-use across products|   


## [Passed Milestones](Passed-Milestones)

## v0.0.4-beta - GETOK  - API ALPHA

- setup a backend using
  - node.js
  - backend will make calls out to the webade rest api
  - the GETOK_SERVICE will have the profilerole APPLICATION_ADMINISTRATOR
- backend api will
  - validate the JSON
  - generate the password for each service client in the JSON configuration
  - an environment specific webade configuration is built (passwords are inserted)
  - called the WEBADE-REST-API endpoint "POST applicationConfigurations"
  - confirm successful response from the WEBADE-REST-API
- [[secure password generation and encrypted transport|Password-Generation]]

## v0.0.5-beta - GETOK - Create Roles and track users in Database

- setup a database 
- user request for GETOK Administrator role
  - submit their IRS URL, RFC URL, Approvers
- IIT approves the request for Administrator role
- User with Administrator role can grant a Developer Role
- Developer role and Application Administrator role can 
  - validate and submit JSON for creating or updating webade configuration using the GETOK_SERVICE client

## v0.0.6-beta - GETOK - API BETA

- Track state (Draft, Requested, Deployed Int, Deployed to Test, Deployed to Prod)
- logic to validate what a user can make changes to (can only change their app)
- /request
- /create/{env}
- /validateWebadeConfig
- track events
  - who, what, when, change comments
- store configuration changes
- show the changes that will be made, check for merge conflicts
- (possibly) delete the configuration after it goes to prod, or maintain it for rollback (maybe?)
