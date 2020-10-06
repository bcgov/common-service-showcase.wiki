## Looking at logs in OpenShift

possible scenario: An error alert comes in from our CHES application showing: 
`CHES (9f0fbe-prod) Error Alert - ches - HTTP response status code 500, hostname: ches-app-master-67-x2tsp, namespace: 9f0fbe-prod, agent: Java/11.0.8, method: POST, path: /api/v1/email`

To investigate the cause of this message we can check logs on OpenShift.
Logging process:
- CHES node application container ('app') on pod `ches-app-master-67-x2tsp` logged a record showing the error.
- The log was also forwarded to the Platform-level Elasticsearch index and is visible on the Kibana dashboard linked to the OpenSHift console
- The original log record was also sent to the logging sidecar, which itself forwarded the log to our error alert service (Fluentd)

The first place to get more info about the error could be to open the platform-level Kibana dashboard.
- on OpenShift console, go to the pod (Applications > Pods > ches-app-master-67-x2tsp)
- click on 'Logs` tab
- click on the 'view archive' link on right hand side of screen (to open Kibana dashbaord)
- in Kibana dsashboard you need to click on 'Discover' from the left hand nav.
- you will want to add some filters. click 'add filter' link below query bar. for example: message is not *kube* and 'kubernetes.container_name' is `ches-app-master-67-x2tsp`
- You can narrow down the time-frame by clicking the date range by clicking the time frame shown in the top right hand corner above the query bar. We know the error happened around 12:00 am on Sep 6th.

for this example this was the [url](https://kibana.pathfinder.gov.bc.ca/app/kibana#/discover?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:'2020-10-05T07:59:00.000Z',mode:absolute,to:'2020-10-06T07:59:00.000Z'))&_a=(columns:!(kubernetes.container_name,message),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'project.9f0fbe-prod.22ee22c6-c2a4-11e9-8500-005056832285.*',key:message,negate:!t,type:phrase,value:'*kube*'),query:(match:(message:(query:'*kube*',type:phrase)))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'project.9f0fbe-prod.22ee22c6-c2a4-11e9-8500-005056832285.*',key:kubernetes.container_name,negate:!f,type:phrase,value:app),query:(match:(kubernetes.container_name:(query:app,type:phrase))))),index:'project.9f0fbe-prod.22ee22c6-c2a4-11e9-8500-005056832285.*',interval:auto,query:(query_string:(analyze_wildcard:!t,query:'kubernetes.pod_name:%22ches-app-master-67-x2tsp%22%20AND%20kubernetes.namespace_name:%229f0fbe-prod%22')),sort:!('@timestamp',asc))) of the search. 

: 
![Log Search Screenshot](images/monitoring/discover_kibana.png)

