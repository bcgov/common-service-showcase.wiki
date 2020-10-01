# Purpose

This page is to help people choose between the various form solutions available. Some options include:

- [[Common Forms Toolkit]]
(#common-forms-toolkit---comfort)
- [[Forms Flow AI]]
(#forms-flow-ai)
- [Common Hosted Forms Service](#common-hosted-forms-service---chefs)
- [Orbeon Forms](#orbeon-forms)

## Common Forms Toolkit - COMFORT

**Target use case**:

| **Business needs** | **Business DOES NOT need** |  
| --- | --- |
| a form to collect some data | to make frequent changes to forms |  
| a database to store the data | to make and publish new forms frequently |  
| an admin page to view submission | |  
| a function to assign status to submissions | |  
| a dashboard to report out on the data collected | |

- [Github](https://github.com/bcgov/common-forms-toolkit)  
- [Wiki](https://github.com/bcgov/common-forms-toolkit/wiki)

If you are interested in using COMFORT for your form, please read the [Onboarding Checklist](https://github.com/bcgov/common-forms-toolkit/wiki/Onboarding-Checklist).

### Example Apps with COMFORT

In response to the recent Covid-19 outbreak, the following workplace safety forms were built:

#### v1 - Single Form

- [Silviculture Operator Screening](https://silviculture-ipc-dev.pathfinder.gov.bc.ca/app/#/home)  

> Statistics for v1 are on the [Usage Dashboard](https://metabase-wxpbtr-prod.pathfinder.gov.bc.ca/public/dashboard/975f023c-6d5a-4c01-a1b6-7437332f02bb)

#### v2 - Multiple Forms

- [Mines Operator Screening](https://comfort-dev.pathfinder.gov.bc.ca/app/minesoperatorscreening/)
- [Agriculture Seafood Operator Screening](https://comfort-dev.pathfinder.gov.bc.ca/app/agriseafoodopscreening/)
- [Forestry Sector Operator Screening](https://comfort-dev.pathfinder.gov.bc.ca/app/forestrysectoropscreening/)

> Statistics for v2 are on the [Usage Dashboard](https://metabase-vmvfjv-prod.pathfinder.gov.bc.ca/public/dashboard/4c8b1143-03e2-4a97-8dae-c6880961e329)  

## Forms Flow AI

This app is built with [Form.io](https://www.form.io/) and [Camunda](https://camunda.com/) to enable Form Builder and workflow capability  

- [Github](https://github.com/bcgov/forms-flow-ai)  

### Example Apps with Forms Flow AI

#### v1 - Form.io implementation

- [Drone PIA](https://dev-letmefly.pathfinder.gov.bc.ca/form)

## Common Hosted Forms Service - CHEFS

**Features completed v0.0.1:**  
* View list of forms you have some access on  
* Create a new form  
* Form builder (simple view)  
* Form builder (advanced view)  
* Save Form Design  
* View a form and Submit a form to the database  
* Authentication for IDIR users  
* Form visibility for all IDIR  
* Share button for a form to get the direct link, and generate a QR Code  
* Role based access control to manage a form with 5 roles (owner, team manager, editor, form reviewer, submitter)   

**Features needed for first candidate release v0.1.0:**  
* Edit form and save new version  
* View submission page styled without the app navigation header
* Styling fixes for accessibility
* Privacy Risk Assessment (draft)
* Download form schema in the form designer view  
* Back, Refresh or Close warning before leaving the page (designer or submission)  

**Features planned for MVP v1.0.0:**  
* export submissions for a form within date range  
* Disclaimer and Statement of Responsibility for Users 
* email notifications for a submission to the form reviewer
* email notifications for a submission to the submitter
* generate pdf of submission  
* marking forms as deleted  
* User orientation materials  
* Home page / landing page content  
* Form Visibility for select list of Users
* ability to refresh your browser without losing your form design progress
* ability to save partially completed form submissions  
* Publish and unpublish a form

**Features planned for post MVP:**  
* state management for each form submission record  
* email notification for state changes
* authentication with BC Services Card, BCeID
* Offline data capture


- [Github](https://github.com/bcgov/common-hosted-form-service)

If you think CHEFS might be the right tool for your next forms project, please contact the Common Services Team to find out more.

## Orbeon Forms

GCPE hosts a service using Orbeon Forms for implementing forms within the gov.bc.ca website.
This is a good solution for those that are asking for information in the context of their online gov.bc.ca website.  The reason that the Common Forms Toolkit, and the Common Hosted Forms Service are being built is to help software development teams who want to embed forms into their existing applications, or just need something that provides the full web application experience.
