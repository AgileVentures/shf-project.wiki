## When are emails automatically sent, and what do they say?

_This is a WIP.  Still need to include the details for the specific emails sent out._

Here is a summary of when emails are sent out, why, to whom, and what they say

See [the PivotalTracker epic _Send Email from SHF (milestone)_](https://www.pivotaltracker.com/epic/show/3527731)


_There may be more than 1 email sent for some events.  There may be no emails sent for some events._

### Summary (see below for details including email contents)


| Event | sent to | reason for email | implemented? |
|-------|---------|------------------|----------------------|
| a user submits a SHF application (a _new_ SHF application is created) | all admins | lets admins know that a new application has come in and they need to start reviewing it | yes (in production) |
| new | applicant (user) | acknowledge their application was received | yes (in production) |
| app approved | applicant (user) | let the user know the SHF application has been reviewed and approved | yes (in production) |
| app rejected |applicant (user) | let the user know the SHF application has been reviewed and rejected | _no_ | 
| membership granted | applicant (now a member) | tells the user they are now a full SHF member | being developed: PR 439 |
| ask applicant for info | applicant (user) | let the user know SHF needs information | _no_ |
| cancel ask applicant for info | ? | | _no_ |
| is_ready_for_review | admin ? | the application is ready and needs to be reviewed  | _no_ |


### Details: Events that trigger emails:

- #### Event:  A user submits a SHF application (a _new_ SHF application is created)
  - Email subject line:
  - Sent to:  All Admins
  - Reason:  This notifies admins that an application has come in and someone needs to start reviewing it
  - Implementation/Technical details:
     - PivotalTracker refs:
  - Content of the email:


- #### Event: A user submits a SHF application (a _new_ SHF application is created)
  - Email subject line:
  - Sent to:  the applicant
  - Reason:  Confirms that the application was received by the SHF system.
  - Implementation/Technical details:
  - Content of the email:



- #### Event: A SHF Application has been Approved
  - Email subject line:
  - Sent to:  the applicant
  - Reason:  Lets the applicant know that this step has been completed.  Tells them that next they have to pay their membership fee and, if it is needed, the branding fee for the company.
  - Implementation/Technical details:
  - Content of the email:


- #### Event: Membership has been granted (the User is now a Member)
  - Email subject line:
  - Sent to:  the applicant
  - Reason:  Lets the applicant know that they are now a full SHF member. 
  - Implementation/Technical details:
  - Content of the email:




  
---


