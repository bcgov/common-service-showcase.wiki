# SSL Certificate Renewal

## Steps to create or renew a SSL on OpenShift

1. Create a **service desk ticket** with Infrastructure & Middle Tier Services:
<https://apps.nrs.gov.bc.ca/int/jira/servicedesk/customer/portal/1/create/941>

2. Generate a **Certificate Signing Request (CSR)** and Key using openssl cli on your workstation run the following command:

    `openssl req -new -newkey rsa:2048 -nodes -out bcbox.nrs.gov.bc.ca.csr -keyout bcbox.nrs.gov.bc.ca.key -subj "/C=CA/ST=British Columbia/L=Victoria/O=Government of the Province of British Columbia/OU=Ministry of Water Land and Resource Stewardship/CN=bcbox.nrs.gov.bc.ca"`

    This will create the `.csr` and `.key` files in the current directory.

    ***Note:*** `openssl` is bundled with the git cli. if you get errors when you run the command due to escaping of backslashes you can try appending the subject param like `//C=CA/C=CA/ST=British Columbia...`

3. **Attach the `.csr` file** to the service desk ticket.

4. Attach the **iStore billing codes** to the service desk ticket. There are six: 
    - Client
    - Responsibility
    - Service Line
    - Project
    - Expense Authority
    - TCA Account (Also called Financial Reporting account)

    ***Note:*** This step may not be required if you are doing a renewal, or if the infrastructure team have your details already. Referencing the name of the person on Infrastructure and Middle Tier who handled our last certificate renewal should be sufficient.

5. **Infrastructure will place an iStore order** for the certificate and attach the required files to the the service desk ticket. Typically these are:

    - the original .csr file (which we don't need other than to check it matches our request)

    - 4 files:
      - 'bcbox.nrs.gov.bc.ca.pem' (the certificate)
      - 'Entrust OV TLS Issuing RSA CA 2.pem' (the CA certificate)
      - 'Sectigo Public Server Authentication Root R46.pem' (part of the CA certificate) - optional
      - 'TrustedRoot.txt' (part of the CA certificate) - optional

      *CA names are current as of writing. These may change if Infrastructure & Middle Tier Services changes certificate providers.*

6. **Install the new certificate**:

    Go to the route configuration in our openshift namespace. eg: <https://console.apps.silver.devops.gov.bc.ca/k8s/ns/e7679d-prod/routes/bcbox-nrs-vanity>

    Edit the route and paste the contents of the files in the associated fields:

    - **Certificate:** contents of file 'bcbox.nrs.gov.bc.ca.pem'
    - **Key:** contents of file 'bcbox.nrs.gov.bc.ca.key' (that you generated locally in step 2)
    - **CA certificate:** contents of 'Entrust OV TLS Issuing RSA CA 2.pem'

    The site should work immediately after saving these OpenShift settings.
    A tool to verify is: <https://www.ssllabs.com/ssltest/analyze.html?d=bcbox.nrs.gov.bc.ca>
