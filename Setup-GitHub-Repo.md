1. GitHub User in the BCGov repo can create new repos  
2. Create the repo with a descriptive name and select a LICENCE  
3. Add collaborators with "write" access  
4. Add a collaborator with "admin" access (use a generic team github account such as "bcgov-nr-csst"  
5. setup branch protection rules  
  - [x] Require pull request reviews before merging  
  - [x] Require status checks to pass before merging  
     - [x] Stage: Deploy - Dev  
     - [x] Stage: RuntimeImages  
6. Prime repo with files  
> README.md  
LICENSE  
CONTRIBUTING.md  
CODE-OF-CONDUCT.md  
.gitignore  
.gitattributes  
.editorconfig  
_config.yml  
7. Create a pull_request_template.md in the .github folder
8. setup the Issue Templates
9. enable the GitHub Wiki
10. turn on GitHub Pages pointing to the main readme
11. In Settings --> Webhooks, you don't need to do anything here if you are going to be leveraging this: bcdevops/jenkins-pipeline-shared-lib    - webhooks will be created for you
12. In Settings --> Security Alerts, select users to be given access to the security tab