## Purpose

Walk a development team through the steps to acquire access to a common service api. The primary target for this is an agile team using the openshift platform.  

## A. Preparation

1. Application Acronym Approval
- **Assume**: project approval for your application and usage of common services.
- **Do**: Request approval for an acronym to use to create an entry in [IRS](https://a100.gov.bc.ca/int/IRS)  
Application Deliveries is responsible for approving application names/acronyms  
   a. [Launch JIRA](https://apps.nrs.gov.bc.ca/int/jira/) and click **Create** from menu to create and issue  
   b. choose the **Project**: **IRS** and the Issue Type: **Request**  
   c. Fill in **summary**: Approve Acronym  and the **Description**: "Short Name (Acronym), Long Name for your application.  
   d. Assign to: CSNR Application Delivery CSNR:EX  

2. Application Entered in IRS
- **Assume**: IRS approval for acronym  
- **Do**: Create the IRS entry  
   a. Launch [IRS](https://a100.gov.bc.ca/int/IRS) and click: **Add an Application**.  
   b. Register your Short Name & Long Name plus other details
   c. review details with a IITD solutions architect to confirm completeness  

## B. Acquire Access Token
1. Have a GETOK Admin create a user for you with access to manage your app and acquire common service API access  
2. Use [GETOK](https://apps.nrs.gov.bc.ca/getok) to create a service client for your application  
3. Test your app service client through the [API Store](https://apistore.nrs.gov.bc.ca/store/). On the API Console tab you can paste in the temporary access token that was provided to you by GETOK 

## C. Begin Coding
1. Implement foundational elements
   * Team training (Agile Fundamentals, DevOps 101)
   * Team Members IDIR accounts and github accounts
   * [[Setup GitHub Repo]]
   * Access to [RocketChat](https://chat.pathfinder.gov.bc.ca)  
      * DevOps-Request to add team members to BCGov or BCDevOps org
      * Request OpenShift projects
      * Request Keycloak Realms
   * Implement Pipeline as code (example [GETOK Infrastructure as Code and PR-based Pipeline](https://github.com/bcgov/nr-get-token/tree/master/openshift))
   * Determine URL and Reverse Proxy design
     ```      
     acronym-pr-23-namespace-dev.pathfinder.gov.bc.ca/
     acronym-namespace-dev.pathfinder.gov.bc.ca/pr-23/
     vanityurl.gov.bc.ca/
     acronym.nrs.gov.bc.ca/
     ```
   * DNS forwarding
      * [Example Request](https://apps.nrs.gov.bc.ca/int/jira/browse/SHOWCASE-55)
      * Example patterns:
     ```      
     apps.nrs.gov.bc.ca/acronym --> acronym-master-namespace-environment.pathfinder.gov.bc.ca/
     vanityurl.gov.bc.ca/ --> acronym-master-namespace-environment.pathfinder.gov.bc.ca/
     acronym.nrs.gov.bc.ca/ --> acronym-master-namespace-environment.pathfinder.gov.bc.ca/
     ```
2. Identify target technologies    
3. Review showcase applications
4. Utilize code templates for accessing common service APIs

-------

## Old process that GETOK is replacing  

- Assume: Acronym approved and registered  
  Do: get application JIRA (task and issue manager), STASH (source code repository), Confluence (documentation hub) setup for project.  

   url: https://apps.nrs.gov.bc.ca/int/jira/  
   Create Task from menu  
   Project: IMBJIRA  
   Issue Type: Request  

   Fill in summary.  
   Indicate that you want your Acronym application space initialized.  
   
   Assign to: CSNR Application Delivery CSNR:EX  

    -  Assume: all work areas (JIRA, Bitbucket, Confluence) are set up (links to how to use, how to onboard team members?)  
    Do: Create bitbucket repository for webade scripts  
    see example: [GETOK Repo](https://apps.nrs.gov.bc.ca/int/stash/projects/GETOK/repos/getok-webade-cfg/browse)

    In stash, will need to create a repository for the initial WebADE db scripts.  
    ? Naming convention ?   
    And another repository for the webade Json Config  

    - Create the db scripts (documentation on the minimal required scripts, how to register with common services, etc).  Document the standard layout?  Maybe a template to initialize the repo?  


    - Assume: valid WebADE scripts are created  
    Do: create a ticket (?) to have DBA review and run your scripts  
    
    Document what goes in this ticket, who it goes to etc...  
    
    You application is in WebADE (a particular environment), and your application can make use of protected Common Service(s)  
    
    - Assume: Project in WebADE  
    Do: ADAM setup  
    
    Get your application administrator, delegators and auth grantors in place.  
    Assign any roles/profiles to team members for development work (? access to WebADE Rest API)    
    
    - Assume: Permissions can be granted from ADAM, team member(s) have access to WebADE-REST API  
    Do: query WebADE-REST for your current application configuration.  
    
    Need to document steps here, urls, tools, etc.  How to get that initial applicationConfiguration.json file.  
    
    
    -  Assume: WebADE has been queried for current application configuration json file.  
    Do: Create repository for webade json config.  
    
    Initialize the webade JSON config repo  
    Naming standard(?): acronym-webade-cfg  
    
    Folder/File Layout:  
    docs/readme.md  
    
    src/cd/config/configure.include.lst  
    - specify the files under src/main/resources/ to include  
      
    src/cd/assemblies/configure.xml  
                    /install.xml  

    src/main/resources/applicationConfiguration.json  
    - contains webade configuration from WebADE-REST query  
    
    src/main/resources/control.json  
    - contains upload instructions to webade rest api  
    
    pom.xml  
    - contains application name, version, etc.  
    
    
    
    - Set up to use Jenkins for WebADE Config push  
      
     You will need a Jenkins job to pull your code and push to environments.  
     Ask deliveries (how? JIRA ticket?) to create the WebADE configuration deployment job. This will pull from your webade config repo.  

     Do we need RFC/RFD to track all the config changes (ie every time we run the job to push config changes to webade)  
    
    High level, rest of process....  
    
    - If application is only using the service from app to app, no authorizations required.  
    Messaging is a simplified (possibly), not granted to individuals.  Will need to discuss differences and implications on a service to service basis.  
    
    Document how OAuth Scopes relate to webade role/action.  Needed for the application WebADE "expert".   
    
    - Given your application and which common services, how to handle user/group permissions in ADAM.  What would need to be assigned to allow a user to do X.  Is X making use of Common Service scope Y?  This will be application specific, but should be mentioned somewhere.  


