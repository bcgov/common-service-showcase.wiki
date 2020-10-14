# Operations Manual

This section contains instructions for operational tasks required for maintaining  our common services in production.
Note: This page is a work in progress. Please check with the common services team for more information.

## Document Generation common components

We offer our Document Generation code in re-usable common components:

### Document Generation NPM Packages

- [@bcgov/carbone-copy-api](https://www.npmjs.com/package/@bcgov/carbone-copy-api)
  - Implements file caching support for Carbone
- [@bcgov/carbone-render](https://www.npmjs.com/package/@bcgov/carbone-render)
  - Enables document generation with pdf generation support
- [@bcgov/file-cache](https://www.npmjs.com/package/@bcgov/file-cache) (NPM Package to improve the performance of file uploads)
  - Improves file upload performance

### Document Generation Docker Image

- [alpine-node-libreoffice](https://hub.docker.com/r/bcgovimages/alpine-node-libreoffice)
  - Contains Libreoffice and Uno Python wrapper used for PDF generation
  - Base image for doc-gen-api image
  - [Readme](https://github.com/bcgov/common-services-team-library/blob/master/images/alpine-node-libreoffice/README.md)
- [doc-gen-api](https://hub.docker.com/r/bcgovimages/doc-gen-api)
  - Document generation image which implements @bcgov/carbone-copy-api, @bcgov/carbone-render and @bcgov/file-cache npm packages.
  - [Readme](https://github.com/bcgov/common-services-team-library/blob/master/images/doc-gen-api/app/README.md)

## Updating our Common Components

-[Publishing NPM packages](Publishing-NPM-Packages) (for example: Document Generation components)
-[Publishing Docker Images](Publishing-Docker-images) (for example: Document Generation components)

## Developing new features for the Document Generation hosted service

Our Hosted Document Generation service is not currently deployed using the Docker Image above, but installs some of the NPM packages.

- [Common Document Generation Service (v2 API)](https://cdogs-master-idcqvl-dev.pathfinder.gov.bc.ca/api/v2/docs)
