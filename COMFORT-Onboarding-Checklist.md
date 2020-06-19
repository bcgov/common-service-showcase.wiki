## Some things to consider before you use COMFORT for your form:

### The Form questions

1. What are the form fields you need?  
    For each question you want in the form, we will typically want:
    - A label (for example, the question being asked)
    - The Input control (is this a text field, checkbox, radio button, etc.)
    - Validation rules (formatting requirements, is input optional)
    - Any conditional logic (is this field dependant on another field)

    the COMFORT toolkit has been successfuly used for various 'attestation'-type forms. These forms typically collect a series of contact details and yes/no answers to a list of questions. We can quickly accommodate additional instances of this form type with minimal custom coding required.

    If your business area needs a completely different form structure we will need to allocate the resources to build that.

    Using mobile-friendly mark-up and a modern interface component framework you can design your form using a combination of fields and controls. (think date pickers, interactive maps, drop-downs, checkboxes, etc..)

2. Do you need any form fields populated with data from External BC Govt. API’s? For example,  
    an [Address Geocoder](https://www2.gov.bc.ca/gov/content/data/geographic-data-services/location-services/geocoder)  
    or [OrgBook BC](https://www.orgbook.gov.bc.ca/en/home) directory of registered companies?

### Text, links and images

3. Content for a landing page - Introduction text including and links to any external documents or resources related to the form

4. Form Title (this will get used in the website header, on form submissions and email notifications)

### Form Design

5. If your form has a lot of questions, you may want to simplify navigation by spreading the form across multiple ‘steps’. Typically, we show the form-filler a review page where they can go back and update the data they have entered.

6. After submitting the data, the user could download a PDF version of their submission or send a link to their submission via email.

### Configuration

7. Notification Email: What email address should receive notifications when the form is submitted? This can be a group address or a list of individual addresses.

8. Confirmation Email sender: what email address should the user’s confirmation notification show as being sent from?

9. A Form Administrator: at least one person from the business should request ‘Admin’ access. Once approved they can manage access for the rest of their team. We also have some Instructions for using the [Admin panel](COMFORT-Administrator's-Guide).

10. Dashboard Editor: Email address of somebody who will have permissions to ‘curate’ a usage dashboard powered by [Metabase](Metabase). We already have a template you can use like [this one](https://metabase-vmvfjv-prod.pathfinder.gov.bc.ca/public/dashboard/4c8b1143-03e2-4a97-8dae-c6880961e329).

11. Submission Status Options: The permitted sequence of status changes that can be made by an Administrator to a submission as it is processed. For example, should a submission need to be ‘assigned’ before it can be marked as ‘completed’?

### Access Requirements

12. Is the web form public or does the form filler need to sign in with a password?

13. Does the form need to be reached via a ‘vanity’ URL (something more memorable than the functional URL of the COMFORT system?

14. On what date would you like the form to go live?
