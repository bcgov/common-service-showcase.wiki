The Common Services team is proud to become an active supporter of the [QuickStart for OpenShift](https://github.com/bcgov/quickstart-openshift)(QS). The Quickstart is a fully functional set of GitHub Actions workflows and a starter application stack intended to help Agile teams hit the ground running.

This page of our wiki will be evolving over the next few days as we document our own experiences with the QuickStart and a supplementary guide that may help other teams get started.

## Table of Contents

- [Useful Links](#useful-links)
- [CSS Demo Instance](#css-demo-instance)

## Useful links

- [Quickstart Openshift code repo](https://github.com/bcgov/quickstart-openshift)
- [OpenShift Registry](https://registry.developer.gov.bc.ca/login)
- [MS Teams Support Channel]() *(coming soon)*

## CSS Demo Instance

The Common Services team have deployed a sandbox app using the **QS**.

#### Notes taken throughout the process of deploying with QS to a sandbox environment

1. Use the [Quickstart Openshift](https://github.com/bcgov/quickstart-openshift) repo as a template
2. In your GitHUb repo, add secrets and variables to GH Settings as described in the [QS readme](https://github.com/bcgov/quickstart-openshift/blob/main/README.md)
3. If you require code-analysis, request SonarCloud projects from BCDevOps using [this form](https://github.com/bcgov/devops-requests/issues/new?template=sonarcloud_request.md)
    - https://sonarcloud.io/project/configuration?id=bcgov-quickstart-one-backend
    - https://sonarcloud.io/project/configuration?id=bcgov-quickstart-one-frontend
    To allow integration, go to SonarCload project/account settings, generate a token and add it to the Tokens section in your GitHub repo setting
4. Configure rulesets
    - create a demo PR to see the different actions
    - create a ruleset [main](https://github.com/bcgov/qs1/settings/rules/new?target=branch&enforcement=disabled)
    (see [QS readme](https://github.com/bcgov/quickstart-openshift/blob/main/README.md) and config)
5. Setup environments test and prod
6. PR will only deploy if code has changed for front or backend. To test pipeline, alter code in one of those directories.
7. Sandbox deployment:
    - https://github.com/bcgov/qs1
    - https://console.apps.silver.devops.gov.bc.ca/k8s/ns/1dca6b-dev/apps~v1~Deployment
    - https://qs1-prod-frontend.apps.silver.devops.gov.bc.ca
    - https://qs1-prod-frontend.apps.silver.devops.gov.bc.ca/api
    (note: there is a React runtime error)
8. Deployment notifications sent to our [MS Teams channel](https://teams.microsoft.com/l/channel/19%3A0f89f63d04964bc2a3e1a7d19a2f0fe1%40thread.tacv2/Team%20Only?groupId=bef8086f-20c7-43a4-bd07-29ce764e818c&tenantId=6fdb5200-3d0d-4a8a-b036-d3685e359adc&ngc=true)
