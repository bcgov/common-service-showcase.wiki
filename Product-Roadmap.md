# Roadmap 

GETOK is an application.

The getok-webade-cfg component will create a service client and grant it the webade-rest profilerole of application_administrator.

This app will be a front end access point for authorized IDIR users to request and approve the creation and deployment of webade-cfg files that will in turn create/update webade service clients, profiles, roles and actions.

## Summary

GETOK_SERVICE will be given a WEBADE-REST ProfileRole Application_Administrator

## Foundational setup
* Openshift
* Keycloak Realm
     - Routes
     - Application Roles
     - grant users ability to use GETOK by entering their IDIR, and the APP Acronym in KeyCloak
* DNS forwarding (apps.nrs.gov.bc.ca/int/getok)
* Pipeline

## v0.0.1-alpha - GETOK - Front End ALPHA  
* Setup front end application using
     - Vue (progressive JavaScript framework - includes webpack)
     - Vuetify (material design component framework)
     - Vuex (state machine)
     - d3.js (data visualization library)
* Data Visualization of WebADE Configuration 
* Submit JSON for \<app\> with the GETOK_SERVICE password

## v0.0.2-alpha - GETOK/MSSC - Front End BETA
* Complete a user friendly form (replace having to write the webade config manually)
* display the JSON output
* (optional) copy or download the JSON to go through the current process with Stash, RFDs and App Deliveries Jenkins deployment Job  
* Validation Tests for WebADE Config JSON output  
* Submit JSON for \<app\> with the GETOK_SERVICE password

## v0.0.3-alpha - GETOK - Secure GETOK_SERVICE Password Management
* minimal backend for serving the Bearer Authorization Token to the front end web page 
* back end calls get /token OAuth2-API (protects the password of the webade GETOK_SERVICE client)
* Submit JSON with a call to WEBADE-REST-API using GETOK_SERVICE
* Login

## v0.0.4-beta - GETOK  - API ALPHA
* setup a backend using
     - node.js
     - backend will make calls out to the webade rest api
     - the GETOK_SERVICE will have the profilerole APPLICATION_ADMINISTRATOR
* backend api will 
     - validate the JSON
     - generate the password for each service client in the JSON configuration
     - an environment specific webade configuration is built (passwords are inserted)
     - called the WEBADE-REST-API endpoint "POST applicationConfigurations"
     - confirm successful response from the WEBADE-REST-API
     - create password protected file and provide it to the front end application as a download link
     - email the user with a access code to open the file

## v0.0.5-beta - GETOK - Create Roles and track users in Database
* setup a database 
* user request for GETOK Administrator role
     - submit their IRS URL, RFC URL, Approvers
* IIT approves the request for Administrator role
* User with Administrator role can grant a Developer Role
* Developer role and Application Administrator role can 
     - validate and submit JSON for creating or updating webade configuration using the GETOK_SERVICE client

## v0.0.6-beta - GETOK - API BETA
* Track state (Draft, Requested, Deployed Int, Deployed to Test, Deployed to Prod)
* logic to validate what a user can make changes to (can only change their app)
* /request
* /create/{env}
* /validateWebadeConfig
* track events
     - who, what, when, change comments
* store configuration changes
* show the changes that will be made, check for merge conflicts
* (possibly) delete the configuration after it goes to prod, or maintain it for rollback (maybe?)

