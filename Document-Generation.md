## Components
- Common Document Generation Service (API)

### DockerHub Images [see BCGOVIMAGES](https://hub.docker.com/search?q=bcgovimages&source=community)
- doc-gen-api
     - [dockerHub image](https://hub.docker.com/r/bcgovimages/doc-gen-api)
     - [github readme](https://github.com/bcgov/common-services-team-library/blob/master/images/doc-gen-api/app/README.md) (image on DockerHub for Document Generation that implements the below NPM Packages)
- [Alpine Node Libre Office](https://hub.docker.com/r/bcgovimages/alpine-node-libreoffice) (image on DockerHub for PDF generation, used by the doc gen api)

### NPM Packages used by the doc-gen-api image
- File Cache (NPM Package to improve the performance of file uploads)
- Carbone Render (NPM Package enabling doc generation plus pdf generation)
- Carbone Copy API (NPM package that implement file caching for Carbone)