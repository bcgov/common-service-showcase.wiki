## Metabase   

Our example below is pulling data from Postgresql statistics table which we are manually writing to. Metabase provides a public dashboard option which are embedding in an iframe in our app. No reverse proxy is necessary for this one.
https://mssc.pathfinder.gov.bc.ca/mssc/app/performance

### Documentation: 
- [Metabase](Metabase)


## Elastic Stack  
Our example below is built with Kibana, pulling data from ElasticSearch which is consuming standardout and is embeded in an iframe on a public page on our app which we are loading via reverse proxy with our Kibana credentials.  (Kibana doesn’t have a public dashboard option)
https://dgrsc-dev.pathfinder.gov.bc.ca/dgrsc/#/performance

### Documentation  
We collected our documentation on how we are using Kibana on our Elastic Stack wiki page: https://github.com/bcgov/nr-get-token/wiki/Elastic-Stack
