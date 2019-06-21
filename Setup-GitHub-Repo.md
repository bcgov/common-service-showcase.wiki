# GitHub Repo Setup

In order to set up a high quality GitHub repository, ensure that the following guidelines are considered and implemented.

## Create

- You will require a GitHub User in the BCGov repo who can create new repos.  
- Create the repo with a descriptive name and select a LICENCE. Choose to auto create readme.  

## Grant Access

- Add collaborators with "write" access  
- Add a collaborator with "admin" access (use a generic team github account such as `bcgov-nr-csst`
- Login to github as your generic team account such as `bcgov-nr-csst` and accept the invitation to collaborate

## Add Starter Files

- Prime the repository with standard files

| File | Example |
| --- | --- |
| CONTRIBUTING.md | [Sample](https://developer.gov.bc.ca/Code-Management/Sample-Contributing-File) |
| CODE-OF-CONDUCT.md | [Sample](https://developer.gov.bc.ca/Code-Management/Sample-Code-of-Conduct) |
| LICENSE | [Guidelines](https://developer.gov.bc.ca/Code-Management/Licensing-Your-Project) |
| README.md | [Sample](https://developer.gov.bc.ca/Code-Management/Sample-Readme-File) |
| .editorconfig | [Sample](https://github.com/bcgov/nr-get-token/blob/master/.editorconfig) |
| .gitignore | [Templates](https://github.com/github/gitignore) |
| .gitattributes | [Sample](https://github.com/bcgov/nr-get-token/blob/master/.gitattributes) |
| _config.yml | [Sample](https://github.com/bcgov/nr-get-token/blob/master/_config.yml) |

- Create a `pull_request_template.md` in the .github folder ([Sample](https://raw.githubusercontent.com/bcgov/nr-get-token/master/.github/pull_request_template.md))
- Setup the Issue Templates in the .github folder ([Sample](https://github.com/bcgov/nr-get-token/tree/master/.github/ISSUE_TEMPLATE))

## Make it Transparent

- Enable the GitHub Wiki for documentation that you want to publish but not version
- Turn on GitHub Pages pointing to the main readme

## After Development Begins

- Setup any needed webhooks under Settings --> Webhooks. You will not need to do anything if you are using [BCDevOps/jenkins-pipeline-shared-lib](https://github.com/BCDevOps/jenkins-pipeline-shared-lib) as the webhooks will be created for you automatically.
- Under Settings --> Security Alerts, select users to be given access to the security tab
- In the Security tab, consider enabling the Automated security fixes in the top right dropdown menu

## Protect Your Code

This step assumes you have set up a PR based pipeline which will report back to Github the pipeline stages.

- Setup branch protection rules under Settings --> Branches and adding a new rule
  - Set the branch name pattern to `master` or whatever your main branch will be
  - [x] Require pull request reviews before merging  
  - [x] Require status checks to pass before merging
    - Select the stages that you will want to require passing. Refer to your pipeline for details.
