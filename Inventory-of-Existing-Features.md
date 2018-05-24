
_Note: This is a **work-in-progress document**. The inventory will not be reflective of truth until this document is complete._

# Table of Existing Features
See [below](#more-info-on-existing-features) for screenshots and more information about each of these features. For feature gaps, check out the [sibling page](https://github.com/usds/us-forms-system/wiki/Inventory-of-Feature-Gaps) on the wiki. 

| List Number | Feature  | Description |
| ------------- | ------------- | ------------- |
| [1](#1-form-instructions) | Form Instructions  | Provide important information, warnings, or step-by-step instructions |
| [2](#2-form-footer-as-opposed-to-site-footer) | Form Footer  | Footer on every page of form (if multi-page) |
| [3](#3-progress-bar) | Progress Bar  | Non-interactive visual element |
| [4](#4-title) | Title  | Title of Form |
| [5](#5-subtitle) | Subtitle  | Appears below title of form |
| [6](#6-date) | Date | Date Picker (and validations?) | 
| [7](#7-alerts) | Alerts | Indicate a warning, an error, or contextual information. Many colors and icons. | 
| [8](#8-hidden-contextual-information) | Hidden Contextual Information | Hide and show contextual information |
| [9](#9-radio-button-group) | Radio Button Group | User selects one option from a group |
| [10](#10-checkbox-group) | Checkbox Group | User selects any number of options from a group |
| [11](#11-contextual-error-message) | Contextual Error Message | Field validation, including option for custom message |
| [12](#12-required-field) | Required Field | Require any field. Validation is included. |
| [13](#13-action-buttons) | Action Buttons | Section navigation (Proceed / Return) or Submit Form |
| [14](#14-password) | Password | **Description TBD** |
| [15](#15-password-or-any-duplicate-field-validation) | Password (or any duplicate field) Validation | User enters duplicate data in two field. Validation included. |
| [16](#16-conditional-form-fields) | Conditional Form Fields | Subsequent questions will appear only if the user provides particular answer |
| [17](#17-sequential-duplicate-form-groups) | Sequential Duplicate Form Groups | Collect multiple items with the same form questions |
| [18](#18-linear-form-sections) | Linear Form Sections | Break form into sections. Automatically tied to Progress Bar (#3) |
| [19](#19-review-page) | Review Page | User can edit all their entered data at end of form. Validation included. |
| [20](#20-required-checkbox-before-form-submission) | Required Checkbox Before Form Submission | User must read a text and validate reading it. Validation included. |
| [21](#21-document-upload) | Document Upload | User uploads a file from local server to cloud location? |



# More Info on Existing Features

## 1. Form Instructions
This widget allows you to provide important information, warnings, or step-by-step instructions to users before they fill out a form.

![Image of Instructions](images/Instructions.png)

[↑ Top](#table-of-existing-features)

## 2. Form Footer (as opposed to Site footer)
This widget appears at the bottom of every page of the form (if it has multiple pages).

![Image of Form Footer](images/Footer.png)

[↑ Top](#table-of-existing-features)

## 3. Progress Bar
This widget indicates to the user where they are in the process of the form. It includes a non-interactive, sectioned progress bar, a number to indicate how many pages there are within each section, and a title of that section.  

![Image of Progress Bar](images/Progress-Bar.png)

[↑ Top](#table-of-existing-features)

## 4. Title

![Image of Form Title](images/Title.jpg)

[↑ Top](#table-of-existing-features)

## 5. Subtitle

![Image of Form Subtitle](images/Subtitle.jpg)

[↑ Top](#table-of-existing-features)

## 6. Date

![Image of a string of three Date fields](images/Date.jpg)

[↑ Top](#table-of-existing-features)

## 7. Alerts
This feature can be used in several color variations, with or without icons, to indicate a warning, an error, or contextual information.

![Image of three alert variations](images/Alerts.jpg)

[↑ Top](#table-of-existing-features)

## 8. Hidden Contextual Information
This feature hides contextual info so that the user is not distracted by it unless they don't understand the question.

![Image of Hidden Contextual Info Box](images/Contextual-info-hidden.jpg)

[↑ Top](#table-of-existing-features)

## 9. Radio Button Group
A group of options where the user can only select a single item.

![Image of Radio Button Group](images/Boolean-radio.jpg)

[↑ Top](#table-of-existing-features)

## 10. Checkbox Group
A group of options where the user can select multiple items.

![Image of Checkbox Group](images/Boolean-checkbox.jpg)

[↑ Top](#table-of-existing-features)

## 11. Contextual Error Message
This indicates to the user that they have either not filled out a required field or they have not done so within the form's parameters. You can set a custom error message to help the user progress with the form. 

![Image of error message](images/Error.jpg)

[↑ Top](#table-of-existing-features)

## 12. Required Field
You can require a user to fill out any discrete form item. If user does not fill the item, they will automatically get an contextual error message (see above).

![Image of Date fields](images/Required-field.jpg)

[↑ Top](#table-of-existing-features)

## 13. Action Buttons
You can use buttons to proceed to another form section, return to a previous form section, or submit the form.

![Image of action buttons](images/Action-Buttons.jpg)

[↑ Top](#table-of-existing-features)

## 14. Password

## 15. Password (or any duplicate field) Validation
When you need a user to re-enter the same information (e.g. password or email) in subsequent form fields and need to validate that they correctly entered that info, use this feature.

![Image of Email Address Validation](images/Duplicate-Field-Validation.jpg)

[↑ Top](#table-of-existing-features)

## 16. Conditional Form Fields 
You can set follow up questions to appear only if the user answers a form question a particular way.

![Image of Conditional Form Fields](images/Conditional-Fields.jpg)

[↑ Top](#table-of-existing-features)

## 17. Sequential Duplicate Form Groups
When you need to collect multiple items with the same form questions, such as Addresses in a time period, Jobs in a time period, or Employment in a time period, you can use this feature.

![Image of Sequential Duplicate Form Groups](images/Sequential-Duplicate-Form-Groups.jpg)

[↑ Top](#table-of-existing-features)

## 18. Linear Form Sections
When you have a long form, or a form that has a lot of conditional questions, you can break up your form into sections that make it less overwhelming for users. The sections you designate will automatically correspond to the Progress Bar feature (see #3 above).

## 19. Review Page
When you build a form with more than one section (shown by the segments in a progress bar), the review page lets users edit all of their entered form data without having to go back one page at a time.

![Image of Review Page](images/Review-Page.jpg)

[↑ Top](#table-of-existing-features)

## 20. Required Checkbox Before Form Submission
If your form requires a user to indicate they have read Terms & Conditions, a Privacy Policy, or any other text before submitting the form, you can use this feature. It includes a checkbox and short-form text that can include relevant link/s to the full text on separate page/s on your site.

![Image of Privacy Policy Checkbox](images/Required-Checkbox.jpg)

[↑ Top](#table-of-existing-features)

## 21. Document Upload

![Image of Document Upload feature](images/Doc-Upload.jpg)

[↑ Top](#table-of-existing-features)





