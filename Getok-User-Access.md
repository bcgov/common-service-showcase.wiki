

## Registering new Service Clients in GETOK

The GETOK app allows teams to request a service client in (dev, test and prod) YAMS realm (jbd6rnxw).
A request to set up a new Service Client is received in the Common Services Showcase team shared email inbox.

- add or find requested `<acronym>_SERVICE_CLIENT` listed in 'Clients' in YAMS realm (jbd6rnxw)
(more instructions coming soon)

## Giving Users Access to Manage their service Client using GETOK

Users need to be given 'admin' access to manage their app's client credentials using GETOK.
The GETOK Keycloak realm is: vehizw2t
We use the 'Prod' instance (https://oidc.gov.bc.ca/auth/admin/vehizw2t/console/#/realms/vehizw2t)

To add users to a service client, whoever in our team is handling the request should follow these steps:

- Look for user that sent the email to request access - in the 'Users' section.
- go to the GETOK website and login. you see an 'Admin' page.
- use the API tester to call this endpoint: `/acronyms/:appAcronym/addUser/:username`

This will associate the person with the service client.
If this succeeds, you will see a JSON response below. You can also check (in a refreshed browser window) that the user is listed in the admin table of service clients.

Note: if the request from GETOK is to 'Add a team member' (additional people that can manage a service client through GETOK), you will need to ask those people to first log in to the GETOK website so they exist in keycloak.
You can then follow the steps above to give them access.

Once you set up an application or give users access.
You should reply to the user with a confirmation, using our GETOK email template.
(easiest way to get that is to look in the shared mailbox 'sent' solder and copy and paste it from a past confirmation)
