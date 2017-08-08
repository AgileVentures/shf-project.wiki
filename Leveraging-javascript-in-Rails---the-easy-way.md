This is a case study of the use of javascript in a rails app, fully exploiting the capabilities provided by Rails helpers and server-side JS processing.  This uses some of the capabilities defined in the rails guide [Working with JavaScript in Rails](http://guides.rubyonrails.org/working_with_javascript_in_rails.html).

We start with the "before" code, where the javascript-to-server integration was _not_ fully leveraging the rails capabilities.  

The "SHF" app has the concept of a _membership application_ ("application"), submitted by a user ("applicant") who wants to become a member of the organization.  An organization Admin then reviews the application.  

In some situations, the Admin may decide that she needs more information added to the application, and moves the application to _waiting for information_ status.  As part of the that, the Admin identifies what kind of information is needed - this can be done by selecting a pre-defined description of the required information, or by entering free-form text which describes the required information.

In the screenshot below, the Admin has selected ""Other - (enter the reason)" as the reason for waiting.  At that point, a text entry field appears where the Admin will enter a description of the required information.

For the latter, the Admin would 1) select the pre-defined reason for waiting "Other - 

The feature which this code implements involves the user (an Admin) moving a _membership application_ to the "waiting for information" state.  In this state, the admin is signaling to the applicant that more information needs to be added to 