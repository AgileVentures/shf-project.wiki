## When a MembershipApplication is changed, what email is sent?

When the state of a MembershipApplication is changed (= an `event`), when does the system send out an email, to whom, and why?

See [the PivotalTracker chore](https://www.pivotaltracker.com/story/show/147871355)

**_The following table is INCOMPLETE.  Needs to be completed with all states and emails that might be sent_**

_There may be more than 1 email sent for some events.  There may be no emails sent for some events._

| Event | sent to | reason for email | email drafts / content sample |
|-------|---------|------------------|----------------------|
| new | admin | let admin know there's a new application to review | [draft emails below](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#event-new-sent-to-admin-new-application-received) | 
| new | user (applicant) | acknowledge their application was received | [draft emails below](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#event-new-sent-to-applicant-new-application-received-acknowledgment)|
| start review | | | |
| ask applicant for info | user (applicant) | let the user know SHF needs information | |
| cancel ask applicant for info | ? | | |
| is_ready_for_review | admin ? | the application is ready and needs to be reviewed  | |
| ask_for_payment | user (applicant) | ? | |
| cancel_waiting_for_payment  | ? | | |
| received_payment |user (applicant) | let user know the payment was received | |
| accepted | user (applicant) | let the user know they have been accepted | [draft emails below](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#event-accepted-sent-to-applicant)  |
| rejected | user (applicant) | let the user know they have not been accepted (and why?) | |

---

## Drafts / possibilities:


### Event: New, Sent to: Admin, New application received:

_scroll down to see all 4 samples of emails (text/html, SV/EN)_


#### Text, Swedish:
![Swedish, Text](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-admin-NewMemberApp-TEXT-SV.png)

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### Text, English:

![English, text](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-admin-NewMemberApp-TEXT-EN.png)

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### HTML, Swedish:

![HTML, Swedish](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-admin-NewMemberApp-HTML-SV.png)
_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### HTML, English:
  ![English, HTML version](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-admin-NewMemberApp-HTML-EN.png)                  

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---


### Event: New, Sent to: Applicant, New application received (acknowledgment):

_scroll down to see all 4 samples of emails (text/html, SV/EN)_


#### Text, Swedish:
![Swedish, text]https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-AckReceived-TEXT-SV.png)

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### Text, English:

![English, text](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-AckReceived-TEXT-EN.png)

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### HTML, Swedish:

![HTML, Swedish](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-AckReceived-HTML-SV.png)
_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### HTML, English:
  ![English, HTML version](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-AckReceived-HTML-EN.png)                  

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---



### Event: Accepted, Sent to: Applicant:

_scroll down to see all 4 samples of emails (text/html, SV/EN)_


#### Text, Swedish:
![Swedish, text](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-Accepted-TEXT-SV.png)

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### Text, English:

![English, text](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-Accepted-TEXT-EN.png)

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### HTML, Swedish:

![HTML, Swedish](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-Accepted-HTML-SV.png)
_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

#### HTML, English:
  ![English, HTML version](https://github.com/AgileVentures/shf-project/blob/develop/docs/wiki/shf-email-to-applicant-Accepted-HTML-EN.png)                  

_[back up to the table listing all emails sent](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes#when-a-membershipapplication-is-changed-what-email-is-sent)_

---

---


### Events (state changes):

_(from the MembershipApplication model)_

    event :start_review do
   
    event :ask_applicant_for_info do
    event :cancel_waiting_for_applicant do
  
    event :is_ready_for_review do

    event :ask_for_payment do
    event :cancel_waiting_for_payment do
    
    event :received_payment do

    event :accept do

    event :reject do
     


### States:

_(from the MembershipApplication model)_

    state :new, 
    state :under_review
    state :waiting_for_applicant
    state :ready_for_review
    state :waiting_for_payment
    state :accepted
    state :rejected



