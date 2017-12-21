## When are emails automatically sent, and what do they say?

Here is a summary of when emails are sent out, why, to whom, and what they say

See [the PivotalTracker epic _Send Email from SHF (milestone)_](https://www.pivotaltracker.com/epic/show/3527731)

- Some events trigger more than one email.



_Could this be automatically generated from .feature files so that it is up-to-date and in-sync with code?   (Ex: from the `features/emails` directory, perhaps?)_


## Summary (see below for details including email contents)


| Event | sent to | reason for email | implemented? |
|-------|---------|------------------|----------------------|
| password reset | user/member | info and link to reset their password | yes (in production) |
| a user submits a SHF application (a _new_ SHF application is created) | all admins | lets admins know that a new application has come in and they need to start reviewing it | yes (in production) |
| new | applicant (user) | acknowledge their application was received | yes (in production) |
| app approved | applicant (user) | let the user know the SHF application has been reviewed and approved | yes (in production) |
| app rejected |applicant (user) | let the user know the SHF application has been reviewed and rejected | _no_ | 
| membership fee paid | applicant (user) | if the company branding license fee has not been paid, then send email with instructions on how to pay it | _no_ |
| membership granted | applicant (now a member) | tells the user they are now a full SHF member | being developed: PR 439 |
| ask applicant for info | applicant (user) | let the user know SHF needs information | _no_ |
| cancel ask applicant for info | ? | | _no_ |
| is_ready_for_review | admin ? | the application is ready and needs to be reviewed  | _no_ |


## Details: Events that trigger emails:


### Event and email:  A logged in user (or member or admin) needs to reset their password (Forgot password)
  - _Email subject line:_ **Instrukionter för att återställa lösenord**
  - _Sent to:_  the requestor
  - _Reason:_  This notifies admins that an application has come in and someone needs to start reviewing it
  - _Implementation/Technical details:_  `Devise::PasswordsController .create  send_reset_password_instructions`
     - _PivotalTracker ref:_ [https://www.pivotaltracker.com/story/show/147883125](https://www.pivotaltracker.com/story/show/147883125)
  - _Content of the email (text format):_
```
Hej Georgeanna Andreasson


Någon har begärt en länk för att ändra ditt lösenord. Du kan göra det genom länken nedan.
   http://localhost:3000/users/password/edit?reset_password_token=faketoken

Om du inte begärt detta, ignorerar du det här e-postmeddelandet.
Ditt lösenord ändras inte förrän du kommer åt länken ovan och skapar ett nytt.

Om länken ovan inte fungerar, kopiera nedan och klistra in i adressfältet i din webbläsare: http://localhost:3000/users/password/edit?reset_password_token=faketoken



----------
SVERIGES HUNDFÖRETAGARE
KOMPETENS – GLÄDJE – OMTANKE
http://www.sverigeshundforetagare.se
http://www.facebook.com/sverigeshundforetagare
http://instagram.com/sverigeshundforetagare

Det här mailet skickades till nathaniel_berggren@binkmail.com
Du får detta e-postmeddelande eftersom du är intresserad av medlemsskap i SVERIGES HUNDFÖRETAGARE eller du är medlem.
```

---

### Event and email:  A user submits a SHF application (a _new_ SHF application is created)
  - _Email subject line:_ **Din ansökan till Sveriges Hundföretagare är mottagen**
  - _Sent to:_  All Admins
  - _Reason:_  This notifies admins that an application has come in and someone needs to start reviewing it
  - _Implementation/Technical details:_  `ShfApplicationsController .create  send_new_app_emails(@shf_application) ` eventually calls `AdminMailer.new_shf_application_received(new_shf_app, admin)`
     - _PivotalTracker ref:_ https://www.pivotaltracker.com/story/show/149374145
  - _Content of the email (text format):_
```
Hej Chad Martinsson


Din ansökan är mottagen, på grund av hög arbetsbelastning tar det en stund innan vi kommer till den. Så var inte orolig om det tar en stund innan du hör från oss.

Om du har några frågor eller förslag, maila oss på medlem@sverigeshundforetagare.se



Med vänliga hälsningar,

Medlemsansvarig
Sveriges Hundföretagare


----------
SVERIGES HUNDFÖRETAGARE
KOMPETENS – GLÄDJE – OMTANKE
http://www.sverigeshundforetagare.se
http://www.facebook.com/sverigeshundforetagare
http://instagram.com/sverigeshundforetagare

Det här mailet skickades till lesley@binkmail.com
Du får detta e-postmeddelande eftersom du är intresserad av medlemsskap i SVERIGES HUNDFÖRETAGARE eller du är medlem.

```

---

### Event and email: A user submits a SHF application (a _new_ SHF application is created)
  - _Email subject line:_ **Din ansökan till Sveriges Hundföretagare är mottagen**
  - _Sent to:_  the applicant
  - _Reason:_  Confirms that the application was received by the SHF system.
  - _Implementation/Technical details:_  `ShfApplicationsController .create  send_new_app_emails(@shf_application) ` calls `ShfApplicationMailer.acknowledge_received(new_shf_app)`
     - _PivotalTracker ref:_ https://www.pivotaltracker.com/story/show/151614904
  - _Content of the email (text format):_
```
Hej Reena Blomqvist


Din ansökan är mottagen, på grund av hög arbetsbelastning tar det en stund innan vi kommer till den. Så var inte orolig om det tar en stund innan du hör från oss.

Om du har några frågor eller förslag, maila oss på medlem@sverigeshundforetagare.se



Med vänliga hälsningar,

Medlemsansvarig
Sveriges Hundföretagare


----------
SVERIGES HUNDFÖRETAGARE
KOMPETENS – GLÄDJE – OMTANKE
http://www.sverigeshundforetagare.se
http://www.facebook.com/sverigeshundforetagare
http://instagram.com/sverigeshundforetagare

Det här mailet skickades till tashina@binkmail.com
Du får detta e-postmeddelande eftersom du är intresserad av medlemsskap i SVERIGES HUNDFÖRETAGARE eller du är medlem.

```

---

### Event and email: A SHF Application has been Approved
  - _Email subject line:_  **Din ansökan till Sveriges Hundföretagare är godkänd.**
  - _Sent to:_  the applicant
  - _Reason:_  Lets the applicant know that this step has been completed.  Tells them that next they have to pay their membership fee and, if it is needed, the branding fee for the company.
  - _Implementation/Technical details:_ `ShfApplication .accept_membership` calls `ShfApplicationMailer.app_approved(self)`
     Note that the "accept_membership" method needs to be renamed to `approve_application` 
     - _PivotalTracker refs:_ https://www.pivotaltracker.com/story/show/133951685
  - _Content of the email (text format):_
```
Hej Bill Carlos Sundberg


Din ansökan har nu blivit godkänd. Det som är kvar innan du är medlem i systemet är att betala din medlemsavgift. Det gör du via http://localhost:3000/anvandare/62

När detta är gjort behöver du göra färdigt din företagssida och betala din H-märkningsvagift. Mer information om hur du gör det kommer i ett mail efter att du betalt din medlemsavgift.

Tack för att du vill vara medlem och bidrar till ett kvalitetssäkrat hundsverige.


Med vänliga hälsningar,

Medlemsansvarig
Sveriges Hundföretagare


----------
SVERIGES HUNDFÖRETAGARE
KOMPETENS – GLÄDJE – OMTANKE
http://www.sverigeshundforetagare.se
http://www.facebook.com/sverigeshundforetagare
http://instagram.com/sverigeshundforetagare

Det här mailet skickades till jarod.henriksson@safetymail.info
Du får detta e-postmeddelande eftersom du är intresserad av medlemsskap i SVERIGES HUNDFÖRETAGARE eller du är medlem.

```

---

### Event and email: Membership Fee has been paid; Company branding license fee needs to be paid
  - _Email subject line:_  **tbd**
  - _Sent to:_  the applicant
  - _Reason:_  Lets the applicant know that the branding license fee (h-märkt) needs to be paid for the company on their application. Gives them instructions how to pay it.
  - _Implementation/Technical details:_ `tbd`
     - _PivotalTracker refs:_ 
  - _Content of the email (text format):_
```
(TBD)
```

---


### Event and email: Membership has been granted (the User is now a Member)
  - _Email subject line:_  **Välkommen som medlem i Sveriges Hundföretagare**
  - _Sent to:_  the applicant
  - _Reason:_  Lets the applicant know that they are now a full SHF member. 
  - _Implementation/Technical details:_  `User .grant_membership`  calls `MemberMailer.membership_granted(self)`
     - _PivotalTracker ref:_  https://www.pivotaltracker.com/story/show/153348015
  - _Content of the email (text format):_
```
Hej Dana Wes Henriksson


Välkommen som medlem i Sveriges Hundföretagare.

Ditt företag är nu H-märkt och du har aktiverats som medlem i systemet. Du kan logga in och hantera din profil och bygga upp din företagssida. När du är inloggad kan du redigera din företagssida här: http://localhost:3000/hundforetag/6/redigera

Som medlem får du även tillgång till vår slutna Facebookgrupp: 
https://www.facebook.com/groups/sverigeshundforetagare/

samt dolda sidor i vårt medlemssystem: http://hitta.sverigeshundforetagare.se

Om du har några frågor eller förslag, maila oss på medlem@sverigeshundforetagare.se



Med vänliga hälsningar,

Medlemsansvarig
Sveriges Hundföretagare


----------
SVERIGES HUNDFÖRETAGARE
KOMPETENS – GLÄDJE – OMTANKE
http://www.sverigeshundforetagare.se
http://www.facebook.com/sverigeshundforetagare
http://instagram.com/sverigeshundforetagare

Det här mailet skickades till carlita.lindstrm@suremail.info
Du får detta e-postmeddelande eftersom du är intresserad av medlemsskap i SVERIGES HUNDFÖRETAGARE eller du är medlem.

```





  
---


