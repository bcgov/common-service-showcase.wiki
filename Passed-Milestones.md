# Passed Milestones

## v0.0.1-alpha - GETOK - Front End ALPHA

- Setup front end application using
  - Vue (progressive JavaScript framework - includes webpack)
  - Vuetify (material design component framework)
  - Vuex (state machine)
  - d3.js (data visualization library)
  - Data Visualization of WebADE Configuration
- Submit JSON for \<app\> with the GETOK_SERVICE password

## v0.0.2-alpha - GETOK/MSSC - Front End BETA

- Complete a user friendly form (replace having to write the webade config manually)
- display the JSON output
- (optional) copy or download the JSON to go through the current process with Stash, RFDs and App Deliveries Jenkins deployment Job  
- Validation Tests for WebADE Config JSON output
- Submit JSON for \<app\> with the GETOK_SERVICE password

## v0.0.3-alpha - GETOK - Secure GETOK_SERVICE Password Management

- minimal backend for serving the Bearer Authorization Token to the front end web page
- back end calls get /token OAuth2-API (protects the password of the webade GETOK_SERVICE client)
- Submit JSON with a call to WEBADE-REST-API using GETOK_SERVICE
- OIDC Login and stateless JWT authorization
