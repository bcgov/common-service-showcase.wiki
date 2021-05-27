# Initial Getok Architecture

In order to allow users to access certain government API endpoints, it acquires credential acquisition from WebADE which is currently a lengthy process. The goal of this application is to facilitate and reduce the complexity of this process in order to make the government API endpoints more accessible.

Since we are aiming to improve the process of acquiring WebADE credentials, we need some way of presenting users with a "wizard" or flow to get them where they need to go to submit a request.

## Architecture

The following diagram represents the current GETOK infrastructure as of May 27, 2021.

![GETOK ER Diagram](images/getok-architecture.png)  
**Figure 1 - GETOK Architecture Diagram**  

## Considerations

* Some degree of statefulness/persistence for remembering a user's request state
* A UI that facilitates the generation of a WebADE JSON configuration file
* Eventual automation of the JSON WebADE generation instead of depending on existing Jenkins-based pipeline model

## Technology Stack

Our team has elected to use the following technologies to implement the Get-Token componenets:

* Vue.js, Vuetify, node.js
* Database persistence (HA Postgres via Patroni)
* Testing via Jest framework

### Frontend

While the design of the Frontend UI is still under rapid iteration, we are expecting to utilize the Vue.js stack for implementation. The main reason this was chosen is because:

* It has very good documentation
* We know of another government project which is leveraging Vue with good results
* We are not the only project in government that is actively considering using Vue.
* We anticipate that Vue will be able to let us rapidly prototype and interate on the UI design.
* Vuetify was chosen as the front-end style package because it is used by a different project already in government, and it is an implementation of the modern Material UI.
* Should there be a need for graph visualization, the d3.js library could be considered.

### Backend

Since one of the anticipated core functionalities of Get-Token will be to facilitate and track the progress of WebADE credential geneeration. In order to do this, we will eventually require a stateful backend API service which can track the state of requests, store credentials, and manage secrets for the purpose of token generation.

* We have not figured out whether we are going to use a NoSQL or SQL architecture yet
* The backend will be a REST API which will service the front-end calls and queries, as well as eventually issue out calls to appropriate APIs to construct the tokens.

We have tentatively decided to use node.js for the following reasons:

* Node.js is in Javascript, which is a popular development language
* It also reduces the amount of languages this project requires as that the frontend Vue is also in Javascript
* Value can be derived from this more readily by other groups because it should be much simpler for others to pick up

## WebADE Specifics

While we are still teasing out the requirements for how Get-Token would be achieved, we do know the following:

* Token creation for the WEBADE-REST API permission is required

## Notes

There has been some desire for a way to visualize the permission dependency trees of WebADE. As of this time, there is no real way to traverse the tree outside of manually following the chain from the JSON output. This may be able to provide a significant amount of value as that it would allow users to answer the question "what APIs are dependent on which permissions?"
