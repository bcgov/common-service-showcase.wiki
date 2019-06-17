## Create  
1. GitHub User in the BCGov repo can create new repos  
2. Create the repo with a descriptive name and select a LICENCE, choose to auto create readme.  

## Grant Access  
3. Add collaborators with "write" access  
4. Add a collaborator with "admin" access (use a generic team github account such as "bcgov-nr-csst"  
  a. Login to github as bcgov-nr-csst and accept the invitation to collaborate

## Protect Your Code
5. setup branch protection rules  
  - [x] Require pull request reviews before merging  
  - [x] Require status checks to pass before merging (will need to go back to this after you have built your pipeline stages)   
     - [x] Stage: Deploy - Dev  
     - [x] Stage: RuntimeImages  

## Add Starter Files  
6. Prime repo with files  
> README.md - Suggested [[Readme Headings]]  
LICENSE - [Sample]()  
CONTRIBUTING.md - [Sample]()  
CODE-OF-CONDUCT.md - [Sample]()  
.gitignore - [Sample]()  
.gitattributes - [Sample]()  
.editorconfig - [Sample]()  
_config.yml - [Sample]()  
7. Create a pull_request_template.md ([Sample]()) in the .github folder
8. setup the Issue Templates 

## Make it Transparent  
9. enable the GitHub Wiki for documentation that you want to publish but not version
10. turn on GitHub Pages pointing to the main readme

## After Development Begins
11. In Settings --> Webhooks, you don't need to do anything here if you are going to be leveraging this: bcdevops/jenkins-pipeline-shared-lib    - webhooks will be created for you
12. In Settings --> Security Alerts, select users to be given access to the security tab