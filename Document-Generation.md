# Document Generation

Document generation consists of a composition of multiple components working together.

## NPM Packages

- [@bcgov/carbone-copy-api](https://www.npmjs.com/package/@bcgov/carbone-copy-api)
  - Implements file caching support for Carbone
- [@bcgov/carbone-render](https://www.npmjs.com/package/@bcgov/carbone-render)
  - Enables document geneneration with pdf generation support
- [@bcgov/file-cache](https://www.npmjs.com/package/@bcgov/file-cache) (NPM Package to improve the performance of file uploads)
  - Improves file upload performance

## Docker Images

See [DockerHub BCGovImages](https://hub.docker.com/search?q=bcgovimages&type=image) for all BCGov Docker images.

- [alpine-node-libreoffice](https://hub.docker.com/r/bcgovimages/alpine-node-libreoffice)
  - Contains Libreoffice and Uno Python wrapper used for PDF generation
  - Base image for doc-gen-api image
  - [Readme](https://github.com/bcgov/common-services-team-library/blob/master/images/alpine-node-libreoffice/README.md)
- [doc-gen-api](https://hub.docker.com/r/bcgovimages/doc-gen-api)
  - Document generation image which implements @bcgov/carbone-copy-api, @bcgov/carbone-render and @bcgov/file-cache npm packages.
  - [Readme](https://github.com/bcgov/common-services-team-library/blob/master/images/doc-gen-api/app/README.md)

## Hosted Services

- [Common Document Generation Service (v2 API)](https://cdogs-master-idcqvl-dev.pathfinder.gov.bc.ca/api/v2/docs)

### Hosted Architecture Diagram

![CDOGS Architecture Diagram](images/cdogs-architecture.png)  
**Figure 1 - CDOGS Infrastructure and Architecture Diagram**

Figure 1 represents how all the npm packages and docker images are used in order to build CDOGS. All discrete common components are represented with rounded rectangles.
