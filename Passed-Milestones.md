# Passed Milestones

### v1.2.0 - Showcase application for storage, cataloguing and retrieval of attachments, documents, maps, photos and brief videos

### v1.1.0 - Common Document Generation Service (CDOGS) and a Document Generation Showcase app (DGRSC)

> Documentation Generation API and Showcase Application can merge data into a template and configure file output metadata.  
JIRA Release Dashboard: [v1.1.0 Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/14198#release-report-tab-body)

### v1.0.0 - CHES has High Availability and Disaster Recovery

> This release initiates the continuous improvement efforts for the Common Hosted Email Service.  
JIRA Release Dashboard: [v1.0.0 Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/14132#release-report-tab-body)

### v0.1.0-beta - GETOK Workflow for delegation and authorization approvals

> This release of GETOK will bring an automated workflow for requesting and approving access to APIs. This will give IITD the ability to monitor and manage who has access.  
JIRA Release Dashboard: [v0.1.0-beta Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/13830#release-report-tab-body)

## v0.0.9-beta - Dashboard for Hosting Expenses Reduction project

> There is a hosted instance of Metabase running that is serving up Dashboards which are being made viewable  within a secure Dashboard Viewer app that is secured by keycloak using IDIR login. Also included in this work is an instruction guide for setting up an running an instance of metabase "BI Analytics Tool Setup"  
JIRA Release Dashboard: [v0.0.9-beta Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/14067#release-report-tab-body)

## v0.0.8-beta - Email message queueing, delay send, cancel pending, outage recovery and persistance

> This release of CHES implements a robust, persistent, logged, and reliable message queue to ensure email submission integrity.  
JIRA Release Dashboard: [v0.0.8-beta Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/13929#release-report-tab-body)

## v0.0.7-beta - Common Hosted Email Service (CHES)

> This is an API that replaces the CMSG-Messaging-API acting as "Common Messaging v2".  
JIRA Release Dashboard: [v0.0.7-beta Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/13829#release-report-tab-body)  

## v0.0.6-beta - GETOK - Create Roles and Store users in Database

- check for merge conflicts  
- (possibly) delete the configuration after it goes to prod, or maintain it for rollback (maybe?)  
- user request for GETOK Administrator role
  - submit their IRS URL, RFC URL, Approvers
- IIT approves the request for Administrator role
- User with Administrator role can grant a Developer Role
- Developer role and Application Administrator role can
  - validate and submit JSON for creating or updating webade configuration using the GETOK_SERVICE client

## v0.0.5-beta - GETOK - API BETA

- setup a database (using postgresql and [Sequelizejs](http://docs.sequelizejs.com/manual/) for the ORM)  
- track events  
  - who, what, when, change comments  
- store configuration changes  
- show the changes that will be made  
- Track state (Draft, Requested, Deployed Int, Deployed to Test, Deployed to Prod)  
- logic to validate what a user can make changes to (can only change their app)  

## v0.0.4-beta - GETOK  - API ALPHA

- setup a backend using
  - node.js
  - backend will make calls out to the WebADE rest api
  - the GETOK_SERVICE will have the "profilerole" APPLICATION_ADMINISTRATOR
- backend api will
  - validate the JSON
  - generate the password for each service client in the JSON configuration
  - an environment specific webade configuration is built (passwords are inserted)
  - called the WEBADE-REST-API endpoint "POST applicationConfigurations"
  - confirm successful response from the WEBADE-REST-API
- [[secure password generation and encrypted transport|Password-Generation]]

## v0.0.3-alpha - GETOK - Secure GETOK_SERVICE Password Management

- minimal backend for serving the Bearer Authorization Token to the front end web page
- back end calls get /token OAuth2-API (protects the password of the webade GETOK_SERVICE client)
- Submit JSON with a call to WEBADE-REST-API using GETOK_SERVICE
- OIDC Login and stateless JWT authorization  

## v0.0.2-alpha - GETOK/MSSC - Front End BETA  

- Complete a user friendly form (replace having to write the webade config manually)
- display the JSON output
- (optional) copy or download the JSON to go through the current process with Stash, RFDs and App Deliveries Jenkins deployment Job  
- Validation Tests for WebADE Config JSON output
- Submit JSON for \<app\> with the GETOK_SERVICE password

## v0.0.1-alpha - GETOK - Front End ALPHA

- Setup front end application using
  - Vue (progressive JavaScript framework - includes webpack)
  - Vuetify (material design component framework)
  - Vuex (state machine)
  - d3.js (data visualization library)
  - Data Visualization of WebADE Configuration
- Submit JSON for \<app\> with the GETOK_SERVICE password
