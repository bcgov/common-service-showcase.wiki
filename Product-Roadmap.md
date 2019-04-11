# Roadmap 

GETOK is an application.

The getok-webade-cfg component will create a service client and grant it the webade-rest profilerole of application_administrator.

This app will be a front end access point for authorized IDIR users to request and approve the creation and deployment of webade-cfg files that will in turn create/update webade service clients, profiles, roles and actions.

## Summary

GETOK_SERVICE will be given a WEBADE-REST ProfileRole Application_Administrator

## A - Foundational setup
* Openshift
* Keycloak Realm
     - Routes
     - Application Roles
     - grant users ability to use GETOK by entering their IDIR, and the APP Acronym in KeyCloak
* DNS forwarding (apps.nrs.gov.bc.ca/int/getok)
* Pipeline

## B - GETOK - Front End ALPHA  
* Setup front end application using
     - Vue (progressive JavaScript framework - includes webpack)
     - Vuetify (material design component framework)
     - Vuex (state machine)
     - d3.js (data visualization library)
* Data Visualization of WebADE Configuration 
* Submit JSON for <app> and GETOK_SERVICE password
* Validate JSON schema 

## C - GETOK - Front End BETA
* Complete a user friendly form (replace having to write the webade config manually)
* (placeholder for entering items to backlog) minimal backend for serving pages and connecting to the webade rest api (protects the password of the webade GETOK_SERVICE client)
* display the JSON output
* (optional) copy or download the JSON to go through the current process with Stash, RFDs and App Deliveries Jenkins deployment Job
* Submit JSON directly

## D - GETOK  - API ALPHA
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

## E - GETOK - Create Roles and track users in Database
* setup a database 
* user request for GETOK Administrator role
     - submit their IRS URL, RFC URL, Approvers
* IIT approves the request for Administrator role
* User with Adminstrator role can grant a Developer Role
* Developer role and Application Administrator role can 
     - validate and submit JSON for creating or updating webade configuration using the GETOK_SERVICE client

## F - GETOK - API BETA
* Accept form data from the front end
* Track state (Draft, Requested, Deployed Int, Deployed to Test, Deployed to Prod)
* logic to build or compose and validate, 
     - ensuring both a well formed JSON file and 
     - limitations on what a user can make changes to
* /request
* /create/{env}
* /validateWebadeConfig
* track events
     - who, what, when, change comments
* store configuration changes
* show the changes that will be made, check for merge conflicts
* (possibly) delete the configuration after it goes to prod, or maintain it for rollback (maybe?)

