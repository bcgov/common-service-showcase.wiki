We have BC Gov IDIR accounts that developers can use specifically for running tests that require authentication.
For example: an end-to-end browser-based simulation that automates a user signing into an application secured by Keycloak; or a programmatic processes that connects to the Keycloak API.

Testing IDIR's (also known as Positional IDIR's) can be obtained through your Ministry's service desk.  
For the Natural Resources Ministry that is:
the NRS Business Service Desk   
http://nrsservicedesk.gov.bc.ca/ 

To request the testing IDIR's take the following steps on that website:
- The first page, choose the type of service you are requesting, you choose 'IT iStore Services'
- then click on 'iStore Service Requests:  Network Access; Email/Outlook Services; IDIR Changes; Computer Needs (Hardware / Software)' 
- in the request form, 
   - check the box next to 'Account Services (IDIR Changes; VPN; Cancel Services; GAL/External GAL)'  
     and 'Add Services (e.g. VPN/DTS; Positional IDIR; _A Account; etc.)'  
     and 'Other (e.g. _A Account. Positional IDIR)'
   - you will need to provide your business area's accounting codes
   - you can then use the text box to enter the requested IDIR usernames.

After a few days, you should receive an IT IStore email with the IDIR.
follow up enquiries can be made by phone: (250) 952-6801 or 1-866-952-6801 (Option 3)

The following test IDIR's were issued in June 2020 (expiring March 31 2021):

* CSSTROL1
* CSSTROL2
* CSSTROL3
* CSSTROL4
* CSSTROL5

When a new testing IDIR is used for the first time, the associated password must be changed.
You will also need to associate a unique email address. This can be updated later in the Keycloak console.

To use these IDIR's for testing within tools running on OpenShift, the password can be stored in an OpenShift secret so it is available to the application. 

