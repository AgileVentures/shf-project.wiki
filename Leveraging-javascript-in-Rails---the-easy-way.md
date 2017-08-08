This is a case study of the use of javascript in a rails app, fully exploiting the capabilities provided by Rails helpers and server-side JS processing.  This uses some of the capabilities defined in the rails guide [Working with JavaScript in Rails](http://guides.rubyonrails.org/working_with_javascript_in_rails.html).

We start with the "before" code, where the javascript-to-server integration was _not_ fully leveraging the rails capabilities.  

The "SHF" app has the concept of a _membership application_ ("application"), submitted by a user ("applicant") who wants to become a member of the organization.  An organization Admin then reviews the application.  

In some situations, the Admin may decide that she needs more information added to the application, and moves the application to _ask applicant for info_ status.  As part of the that, the Admin identifies what kind of information is needed - this can be done by selecting a pre-defined description of the required information, or by entering free-form text which describes the required information.

In the screenshot below, the Admin has selected clicked the _ask applicant for info_ button (moving it to that status).  This results in a POST action to the controller (to set the new state), followed by a rendering of the application-review view, which now displays a subform for specifying the required information:

<screenshot 1>

Then, the Admin selects "Other (enter the reason)".   At that point, a text-entry field (labelled "other reason") appears, and the Admin enter a description of the required information:

<screenshot 2>

When the Admin leaves the text-entry field, the information is sent to the server.
