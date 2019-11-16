# Showcase Team Roadmap
see also the team [Confluence Space](https://apps.nrs.gov.bc.ca/int/confluence/display/SHOWCASE/Common+Service+Showcase+Team)


## [Passed Milestones](Passed-Milestones)
For a description of previously completed work by the Common Service Showcase Team see the [Passed Milestones](Passed-Milestones) page.

## Work in Progress   

### v1.1.0 - Common Document Generation Service (CDOGS) and a Document Generation Showcase app (DGRSC)  
> Documentation Generation API and Showcase Application can merge data into a template and configure file output metadata.  
JIRA Release Dashboard: [v1.1.0 Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/14198#release-report-tab-body) 

### v1.0.0 - CHES has High Availability and Disaster Recovery  
> This release initiates the continuous improvement efforts for the Common Hosted Email Service.  
JIRA Release Dashboard: [v1.0.0 Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/14132#release-report-tab-body) 

### v0.1.0-beta - GETOK Workflow for delegation and authorization approvals  
> This release of GETOK will bring an automated workflow for requesting and approving access to APIs. This will give IITD the ability to monitor and manage who has access.  
JIRA Release Dashboard: [v0.1.0-beta Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/13830#release-report-tab-body)   

### v0.0.9-beta - Dashboard for Hosting Expenses Reduction project
> There is a hosted instance of Metabase running that is serving up Dashboards which are being made viewable  within a secure Dashboard Viewer app that is secured by keycloak using IDIR login. Also included in this work is an instruction guide for setting up an running an instance of metabase "BI Analytics Tool Setup"      
JIRA Release Dashboard: [v0.0.9-beta Release Report](https://apps.nrs.gov.bc.ca/int/jira/projects/SHOWCASE/versions/14067#release-report-tab-body)   

## Future Work

### Backlog Items
See [Product Backlog](https://apps.nrs.gov.bc.ca/int/jira/secure/RapidBoard.jspa?rapidView=2025&projectKey=SHOWCASE&view=planning.nodetail&versions=visible&epics=visible)

## Applications in Scope
|Acronym|Name|Type|Vision|Status|
|---|---|---|---|---|
|[GETOK](https://github.com/bcgov/nr-get-token/)|Get Token|Standard Application|Enable Self Service Access to Common Services for Developers|MVP released to Prod|  
|[MSSC](https://github.com/bcgov/nr-messaging-service-showcase/)|Messaging Service|Showcase Application|To display capabilities and provide documentation for implementing|MVP released to Prod|   
|[CHES](https://github.com/bcgov/common-hosted-email-service/)|Common Hosted Email Service|Common Hosted Service|An API for sending email and doing email merge|Beta Released to Prod|   
|[DOMO-MV](https://github.com/bcgov/nr-document-management-showcase/)|Metabase Dashboard Viewer|Showcase Application|To display capabilities and provide documentation for implementing|Alpha Prototype|  
|[DS4PR](https://github.com/bcgov/nr-showcase-devops-tools/)|Deployment Strategy for Pull Requests|Shared Documentation|A common, reusable deployment strategy for pull-request-based pipeline support on Openshift|Documentation Tested and Ready for use|   
|[DOMO](https://github.com/bcgov/nr-document-management-showcase/)|Document Management|Showcase Application|To display capabilities and provide documentation for implementing|Current-state implementation process documented|  
|[DGRSC](https://github.com/bcgov/document-generation-showcase/)|Document Generation|Showcase Application|To display capabilities and provide documentation for implementing|In Development|  
|[CDOGS](https://github.com/bcgov/document-generation/)|Common Document Generation Service|Common Hosted Service|Provides an API that generates documents from a template, data document & static assets|In Development, to be the modernized version of DGEN-API|  
|[NREM](https://github.com/bcgov/nr-email-microservice/)|Messaging Service Wrapper|Microservice|Can be deployed as a container in your product to enable sending email to the CMSG-Messaging-API, and checking the status|Onboarding to Messaging API V1 not recommended for new apps|  

### Roadmap Opportunities
The follow list has not been expanded upon further than simply identifying them as opportunities where a common service team could add value.

* Common Web Mapping v2 - This could be starting with looking at what the PRC Team built 
* Document Generation v2 - There are a few examples in use currently that we should look - WindWard & [Carbone](https://github.com/Ideolys/carbone)
* Document Management v2 - Want to investigate agile teams' use of Minio and do a prototype with OpenKM. Also figure out how to leverage the new Object Storage (DELL ECS)
* Object storage migration tool (some solution that facilitates moving documents to object storage when appropriate)
* Sprint Zero Accelerator Kit - The biggest headache for new teams is the effort to get started. Each team ends up spending 2-3 months figuring out how to setup automated deployment pipelines, how to implement automated testing, how to setup a github repo, how to setup JIRA project and track backlog.  This Sprint Zero Accelerator Kit would give teams a starting point from which they could get familiar with the tools and begin to adjust their methodology to fit the needs of their team. Currently there are many disparate sources for teams to get help in this area. Bringing it all together and filling the gaps would be the purpose of this product.
* Automated Testing Framework - There is a solution already in place but it has not been polished up and packaged in a way that yet makes it a mature common service offering. The exchange lab will be the stewards of this product, but when my team go to implement the automated test framework on our application, I propose that we do some contribution back to the project at that time to help it become a full common service.
* Ongoing User Experience Research


