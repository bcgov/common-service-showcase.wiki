## Object Storage available for BC Gov projects

### NRS Object Storage

The Natural Resources Ministry have their own Object Storage service.
Access to the service is set up through the [NRM Business Service Desk](https://apps.nrs.gov.bc.ca/int/jira/servicedesk/customer/portal/1).
Instructions on how to get started can be seen here:
<https://apps.nrs.gov.bc.ca/int/confluence/display/OPTIMIZE/How+to+Request+Object+Storage>

As well as completing this online application, you need to submit the following two [Object Storage Onboarding Forms](https://apps.nrs.gov.bc.ca/int/confluence/display/OPTIMIZE/Object+Storage+Forms) to the Business Service Desk.

For additional information about the NRS Object storage [click here](https://apps.nrs.gov.bc.ca/int/confluence/display/OPTIMIZE/NRS+Object+Storage)

***

#### Connecting to the Object Storage

The NRS object storage is 'S3 compatible'. We ca use the AWS SDK (Amazon Web Services software development kit) as an interface to the Object Storage.
A browser application can include the SDK in a web-page:

```html
<script src="https://sdk.amazonaws.com/js/aws-sdk-2.820.0.min.js"></script>
```

In a node.js application, you can include the AWS SDK S3 NPM package with `const S3 = require('aws-sdk/clients/s3');`
For an example, see: [sample upload code](https://docs.aws.amazon.com/code-samples/latest/catalog/javascript-s3-s3_upload.js.html)

For more documentation about accessing the NRS object storage using the AWS SDK see the [AWS user guide](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/welcome.html)

***

### Additional Object Storage Projects

The Climate Action Secretariat group have also used Object storage for a pilot use of Google Container Platform with the OCIO Cloud Pathfinder team, stored in Google's Montreal Datacentre.
