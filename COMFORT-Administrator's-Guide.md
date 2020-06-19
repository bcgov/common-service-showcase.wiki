## <a name="teams"></a>Teams

To manage form submissions, you will need to designate at least one Admin user.

Each Admin user's access to features of the Admin panel can be fine-tuned using the
following 4 roles:  
(listed from those allowing the least access to the most):

| Role  | Description |
| ---------------- | ------------- |
| **Form Viewer** | read-only access to all submissions as well as its Status, Assignee and Notes  |
| **Form Reviewer** | read all submissions, update Status, assign users and attach  Notes to any submission  |
| **Form Editor** | currently identical to the ‘Form Reviewer’ role but will include access to some editing features planned for a future COMFORT  version.  |
| **Form Administrator** | the top-level role; has all of the permissions listed above, as well as access to the 'Team' page.  |

#### To create a new Admin user, take the following steps:

- Ask this person to go to the Admin panel for your form. For example:  
<span class="inline">'https://<span></span>comfort.pathfinder.gov.bc.ca/app/**your form name**/admin'</span>  
On this page the person should click the ‘Request Access’ button. This will send an email notification, to the configured Admin Email Address, indicating that this person is requesting Admin access.

- An existing Admin user (with the role ‘Form Administrator’) should then sign into the Admin panel and go to the ‘Team’ page. The new user will show up in the table with current role showing as ‘Request Access’. The role can be updated depending on the level of access required.

- The role can be updated at any time. If the user no longer requires access their role can be set to ‘No Access’.

**We recommend granting at least one other Admin user  the top-level 'Form Administrator' role who can manage the team when you are unavailable to do so.**

***

## <a name="submissions"></a>Submissions

This page shows a table of all the form submissions received.

You can search for submissions using the search box above the table. The text you enter will return results that have a full or partial match on a submission’s: ‘Status', 'Assignee', 'Business Name' or ‘Confirmation ID’. The table can be sorted by clicking on the column headings.

The PDF download is generated using the [CDOGS API](https://github.com/bcgov/common-document-generation-service).

Clicking the ‘View’ link will open the individual submission on the ‘Review’ page.

***

## <a name="review"></a>Review Page

Here you can view all the details of a single form submission. There is also a link to download a PDF copy of the submission at the top of this page.

All Admin users will have ‘read-only’ access to the ‘Status’ pane, showing the current and history of status changes, as well as the Notes that have been added to the case below

User’s granted the ‘Form Reviewer’ role, or another role higher in the scale, will be able to perform the following functions:

- **Update the Status**  
  Each form submission can go through various ‘Status’ changes that may reflect its state in a workflow or operational process. We can also define the permitted sequence of status changes.  
  Typically this would be: Submitted \> Assigned \> Completed  

  When a submission is assigned to a Person, that person will receive an email
  notification.  
  Note: the assignee must also be granted one of the Admin roles to view the submission. Read the [Teams](#teams) section for instructions on how to do this.

- **Add Notes** associated with this submission. Notes are visible to all Admin users.

***


## <a name="dashbaords"></a>Dashboards

Dashboards can be used to present usage statistics about your form and the information you are collecting. You can have multiple dashboards and allow Admin users with a specific role to access them.

When you first use COMFORT, we will create a ‘Submissions’ dashboard that is accessible to all Admin users (with Role Form Viewer’ or above).  
Note: Anyone that has been told the source URL will also be able to see the default ‘Submissions’ dashboard content.

With some database know-how, and use of the Metabase query builder interface, one can create more dashboards and show other data points.

***

## <a name="settings"></a>Settings

This hidden page is located at your url: ‘…admin/settings’ and lists some of the
configuration values used by your application.

These include:

- The email notification templates used by the system and the email addresses sending/receiving these emails.  
  Email notifications are sent using the [CHES API](https://github.com/bcgov/common-hosted-email-service)

- The Metabase dashboard source URL’s and Admin roles with permission to access them.
