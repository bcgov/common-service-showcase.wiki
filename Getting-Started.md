# Getting Started Notes

> for on-boarding to Common Services  

## Purpose of this Getting Started page

Document how to get a Common Services client application up and running from an idea to Production.  

Some steps are not required if you already have an application in the pipeline and just want to add/use a common service.  

## Notes for the Showcase Team

- Learn about common services, high level synopsis of the service, will need fine grained detail on things such as the endpoints and the scopes (security) and what WebADE configuration is required to use the service (SERVICE_CLIENT scripts etc), possibly what environments the services are available in?  Notes on setting up discussions with Enterprise Architects?  Is there an approval process to use a common service?

## All steps required to become a client/consumer of a Common Service.

- Assume: approval for application and usage of common services.
  Do: Get an acronym from IRS  

   Application Deliveries is responsible for approving application names/acronyms.  
   url: https://apps.nrs.gov.bc.ca/int/jira/  
   Create Task from menu  
   Project: IRS  
   Issue Type: Request  

   Fill in summary.  
   Approve Acronym  
   
   Fill in Description:  
   Short Name (Acronym), Long Name for your application.  

   Assign to: CSNR Application Delivery CSNR:EX  

- Assume: IRS approval for acronym  
  Do: Create the IRS entry.  

     Url: a100.gov.bc.ca/int/IRS  
     Click button: Add an Application.  

     Register your Short Name & Long Name plus other details.  


- Assume: Acronym approved and registered  
  Do: get application JIRA (task and issue manager), STASH (source code repository), Confluence (documentation hub) setup for project.  

   url: https://apps.nrs.gov.bc.ca/int/jira/  
   Create Task from menu  
   Project: IMBJIRA  
   Issue Type: Request  

   Fill in summary.  
   Indicate that you want your Acronym application space initialized.  
   
   Assign to: CSNR Application Delivery CSNR:EX  

## 2. Acquire Access Token
- Have a GETOK Admin create a user for you with access to manage your app and acquire common service API access  
- Use [GETOK](https://apps.nrs.gov.bc.ca/getok) to create a service client for your application  
- Test your app service client through the [API Store](https://apistore.nrs.gov.bc.ca/store/). On the API Console tab you can paste in the temporary access token that was provided to you by GETOK 

## 3. Begin Coding
- At this point, you could start coding.    


- Different paths such as current NRS path (STASH, RFC/RFD scheduled, Jenkins). Maybe document how to get a java web app into INT?  
- Open Shift path: what is needed to continue on in Open Shift world - getting GitHub going, get Open Shift environments etc.  


## Old process that GETOK is replacing  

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


