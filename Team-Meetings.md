## Agenda for 5 Sept 2019

### 1. Scrum

### 2. Parking lot items
- [Ashley] Need to clean up and revamp our PT stories

- Will meet with SHF Board member Jenny.  Main agenda topic = Subcategories


### 3. PT/PR reviews
- Current Sprint
- Backlog
- Icebox:  newly added


### 4. Blockers?  




---
## Agenda for 22 Aug 2019
Rodrigo, Herman, Susanna, Ashley

### 1. Scrum

### 2. Parking lot items

- [Ashley] We need to regularly view the Google Analytics information for the site as a whole and also for the Company Pages.
   1. Manually view and review the information.  (ex: First developer meeting each month?)  Susanna would need to get that info from Google Analytics page and share it (print -> pdf or something?) 
   2. Next step is to automate it: Get info from Google Analytics to (1) show to the admin, and then (2) use to show value to members. (e.g. showing if their company page is being viewed more/less this [quarter/month] ?)  Seems like a _possible_ next path 

  Discussion:
    Rodrigo:  **be sure to identify the _business objectives_.**  Don't get lost in all of the possible numbers and analytics.  Insights... rankings.. how do they work within the site page rankings? How does it reflect on individual companies (they may change their pages and have their own impact(s) etc.
    **GTM** = Google Tag Manager (more than page views, bounce, etc.)  Enhances ability to track an **_event_** on a page.  (could even have a template for each business page).  Allows you to track separate events (our SHF site vs. the objectives of an individual company/business).  

  - opened a PT story as a place to collect more ideas about this: [Ideas about tracking use of this site](https://www.pivotaltracker.com/story/show/168062028)   _Yes the task/story needs a better title._



### 3. PT/PR reviews
  [#164983459 Link categories to categories show #706]() - merged!  🎉 

  [[WIP] #164878049 Disable contextmenu on H mark image #707](https://github.com/AgileVentures/shf-project/pull/707)
  - both Herman Lule and Rodrigo had good ideas for improving the UI.  Ideas noted in the PR
  - PT story: [review how/when H-markt image is generated](https://www.pivotaltracker.com/story/show/168061360) need to discuss when/how the image is created.  (needs to be created as 1 flat image; etc.) 



### 4. Blockers?  
(none)


---


## Agenda for 12 Aug 2019
Patrick, Herman Lule, Ashley

### 1. Scrum

### 2. Parking lot items
(none)

### 3. PT/PR reviews

- Ashley will have more for [PR #686 - Capistrano One Time Tasks](https://github.com/AgileVentures/shf-project/pull/686):  How to incorporate the one-time tasks that we have already manually run.  

- Patrick will create a wiki page for Business Categories & Subcategories to capture open questions, especially about the related business processes.  (Ex: Review process(es) that might need to happen if/when a member adds a new subcategory to their company.)

   - Subcategory abilities for different roles:  admins, members, users, visitors
   - Phase 1 might be very limited abilities; later phases more involved (esp. if SHF business processes need to be defined/changed/approved)


- Herman will start on [Link Categories to Categories Show for the ADMIN](https://www.pivotaltracker.com/story/show/164983459). Fits in with the work we (Patrick) are doing to add functionality and value to BusinessCategories (Will also be a good intro to [Pundit](https://github.com/varvet/pundit)).  Ashley will help.


### 4. Blockers?


---
## Agenda for 17 June 2019

### 1. Scrum

### 2. Parking lot items

1. AWS credentials [Ashley]
   

2. emails
   1. emails:
      - admin@sveriges  = system administration (e.g. disk space), technical support (customer questions about how the app works; something is broken, etc.)
         currently = Susanna

      - info@  = **the public email**; where the public (including members) can ask questions about SHF (the organization) or _anything._  
         currently = Jenny

      - medlem@ (membership)  = specific questions about membership (for SHF members, applicants)
         - used as the `reply_to:`  email in some emails are sent out
         currently = Susanna


2. Backups: How many to keep?  [Ashley | Patrick]
   - `current.tar` is everything under `/app` which includes both code and data (`/public` attachments)

       -  `/docs` = our notes, including images, etc. for this (GitHub) wiki.    Should only keep 1 copy of this?
       - `/spec/fixtures` is BIG

       - should review to see if there are other directories that we 


   - `du -h` = disk usage [-h = human readable, to show kB, etc.] 


### 3. PT/PR reviews


### 4. Blockers?



---

## Agenda for 13 June, 2019

### 1. Scrum

### 2. Parking lot items

- User problem:
   
   A user said she _had_ uploaded 2 files for her application, but she received an email that said she did not have any uploaded files
   We checked Mailgun logs - she got an acknowledgement email at 9:51am (her local time)

   Looks like it was a matter of timing when the application was submitted, acknowledgement email sent, and then files uploaded:

   1. she submitted her application with no files uploaded
   2. acknowledgment email sent, and said that no files were uploaded
   3. she uploaded her 2 files
   4. she checked her email

  **Need to add text to the acknowledgment email** saying something like "if you have uploaded emails since this email was sent, ... nevermind about 'none being uploaded'"
     

- business templates:  

  Patrick Q: what do we need to do?
  Susanna: just need to change text to make this work (change text from 'upload meeting minutes')

  Do we have any PDFs to put into there? ("business templates/files")?
    nope.  Hence none of the words have been changed.

  We do need to change the words in the cucumber features:
   
- showing recent instaGram activity
  - discussion about what this might look like, how it might work



### 3. Deploy today
We deployed (after getting through a little confusion by Ashley)

Ran the task:  `shf:one_time:format_city_names` to correct city names that had poorly formatted/inconsistent entries.

- We learned that if you're logged into the production system as a user other than deploy, you are not able to run/execute the same gems, etc -- which will cause an error if you try to run a rake file or even run rails!


---

## Agenda for 25 Mar, 2019

### 1. Scrum

### 2. Parking lot items

1. System admin items:
 - password
 - accounts
 - update packages (requires a reboot)

### 3. Deploy today




---


## Agenda for 18 Mar, 2019

### 1. Scrum

### 2. Parking lot items

1. Alert bug:  PR needs review.
   - we will keep getting the error every day until a fix is deployed.  Not a big deal for users (they don't see the errors) except people are not getting reminder emails (alerts) that they need to submit their documentation.
  

1. NewLook design (PR # )
   - All tests are passing
   - what "review" needs to be done?  
     - Code?
     -  UI?  What parts are not being displayed correctly?  or incomplete?  Different platforms?
   - Can we address HoundCI issues in another PR so that we can get this deployed quickly?

2. "Organization Supporter" - new Wiki page to track design and discussion:
[Organization-Supporter: a Membership type](https://github.com/AgileVentures/shf-project/wiki/Organization-Supporter:---a-Membership-type)


---

## Agenda for 25 February, 2019

### 1. Scrum

### 2. Parking lot items
1. [Ashley] Company H-Brand image - what is it supposed to be?
   - the H-Brand image shows up when I am logged in as an admin  BUT if try to look at the image for a company, I get an ERROR.  Very confusing.

   - Need this for the meta image for the company page

   - the `images_utility` is not very clear.  The functions are fine, but the _intent_ is unclear.

   - this part has not be easy to untangle; have had to refactor some things so I have access to info/methods

2. Security vulnerability with the paperclip .. provide image
   Should NEVER provide or expose a path that isn't under the /public directory!


---
## Agenda for 7 February, 2019

### 1. Scrum

### 2. Parking lot items
1. [Ashley] Alert when Company information is not "complete"
   2 things that will cause a company to be "incomplete"
   1. company name is blank
   2. an address for a company has a nil Region

   What is the "day 0" date for sending out an alert?
   - when the company is created?  (This seems most straightforward.)
   - the earliest membership date for a current member?

2. [Ashley] Starting the meta-tag story
   - will implement a general mechanism for setting the meta-tags for a page:  will get the meta info from the locale file if it exists, else will use sensible defaults
   - should we also implement [schema.org tags?](https://schema.org)  (as a separate PT story).  Might be helpful to tag each [Company](https://schema.org/Organization) and [Event](https://schema.org/Event) to improve the search results for it.

**After the client meeting with Jenny, Ashley added a page for recording SEO ideas and info:
https://github.com/AgileVentures/shf-project/wiki/SEO**

---
## Agenda for 28 January, 2019

### 1. Scrum

### 2. Parking lot items
1. [Pat] UX behavior associated with (application) file delivery method selection (new or update)

  - No files uploaded, _no_ file delivery method selected, application saved without errors:
    - User sees "app saved, but please upload files or select other delivery method"
  - No files uploaded, method "upload now" selected:
    - same message as above
  - No files uploaded, method other than "upload now" selected:
    - User sees "app saved, but please **remember** to deliver files via selected method"

  - Should add option **All required files for my application are now uploaded**

  - We will need an admin setting, for the application: **Do not show file delivery choices**
    - Do we check this automatically upon app acceptance?
    - We would "uncheck" this when app is first created
    - This could be checked (by admin or auto) when annual(?) app review begins

  - **Team discussion decisions**:
    - Warnings should be yellow
    - Delivery methods selection should be below the "files download" box
    - Make file delivery method required via validation
    - Client-side validation of delivery method selection (before form submit)


---

## Agenda for 27 December, 2018
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


#### Priorities:
- End of year membership renewals are coming up: 
  - Send out emails: Still waiting for membership payment; Still waiting for H-Branding fee payment
  - additional emails: membership about to expire, has lapsed, need more info, etc.


### 1. Scrum

### 2. Parking lot items
1. [Pat] Wah!!! I need my debugger back!
2. [Pat] Chromedriver version
  - This is now breaking tests locally - do we still need it?:
    ``` Chromedriver.set_version "2.24" unless ENV.has_key?('SEMAPHORECI') ```
3. [Ashley] h-branding due calculation - what is zero day?


## Agenda for 20 December, 2018
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


#### Priorities:
- End of year membership renewals are coming up: 
  - Send out emails: Still waiting for membership payment; Still waiting for H-Branding fee payment
  - additional emails: membership about to expire, has lapsed, need more info, etc.


### 1. Scrum

### 2. Parking lot items

[Susanna] Next e-mail to send out should be pay H-branding
Because not everyone remembers that while paying their membership fee.

- Will we have the same issue as membership fee ‘overdue’:  do we need to know what the ‘start date’ is for the H-Branding fee so that we can determine how many days ‘overdue’ it is?

    Or…

    for now,  should we just define a simple ‘alert’ that runs every X nights (perhaps weekly) and if a h-branding fee is owed, send out an email?


[Ashley] Date to start counting a member as "overdue" for paying membership fee
   - for legacy members?
   - or am I misinterpreting?
   - is this the same as [PT: Email alert to: Member's application = Accepted but have not paid their membership fee](https://www.pivotaltracker.com/story/show/161889630)

[Ashley] Since we're sending out so many email now (or will be very soon), is getting info from Mailgun a higher priority?  E.g. showing bounced, sent, etc. on the admin dashboard

[Susanna] Possible feature: When an application is deleted, allow that membership number to be reused
   - this implies that an admin can manually assign a membership number
 

### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail



#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items

[Ashley] After the New Year, I'd like to discuss the pros and cons of using Github for issue tracking.  Pro: would make the project much more public, and so would open up the possibility of having more help.  Con: We'd have to figure out a new tool (one that integrates with Github).

---
## Agenda for 10 December, 2018
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


#### Priorities:
- End of year membership renewals are coming up: 
  - Send out emails: Still waiting for membership payment; Still waiting for H-Branding fee payment
  - additional emails: membership about to expire, has lapsed, need more info, etc.


### 1. Scrum

### 2. Parking lot items

[Ashley] design of `process conditions` and `slack notifications`

[Ashley] any feedback about the big conference in Stockholm?


### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail



#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items

[Ashley] After the New Year, I'd like to discuss the pros and cons of using Github for issue tracking.  Pro: would make the project much more public, and so would open up the possibility of having more help.  Con: We'd have to figure out a new tool (one that integrates with Github).

---
## Agenda for 29 November/november, 2018
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


#### Priorities:
- Big Dog conference in Stockholm (Dec 7th):
  - Goal: have _Find Companies Near Me_ ready to demo there
- End of year membership renewals are coming up: 
  - Send out emails: Still waiting for membership payment; Still waiting for H-Branding fee payment
  - additional emails: membership about to expire, has lapsed, need more info, etc.


### 1. Scrum

### 2. Parking lot items

[Ashley] Someone should figure out how to clean up the git `develop` branch.  Am I doing something wrong with my PRs?  

[Ashley] what happened to the vertical white space in code?   I miss it.


### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail



#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items

[Ashley] After the New Year, I'd like to discuss the pros and cons of using Github for issue tracking.  Pro: would make the project much more public, and so would open up the possibility of having more help.  Con: We'd have to figure out a new tool (one that integrates with Github).

---

## Agenda for 15 November/november, 2018
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


#### Priorities:
- Big Dog conference in Stockholm (Dec 7th):
  - Find Companies Near Me
- End of year membership renewals are coming up: 
  - Send out emails: Still waiting for membership payment; Still waiting for H-Branding fee payment
  - additional emails: membership about to expire, has lapsed, need more info, etc.




### 1. Scrum

### 2. Parking lot items

[Ashley] No meeting 22 november? (U.S. Thanksgiving Holiday)

### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail




#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items



---
---
## Agenda for 12 November/november, 2018
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


#### Priorities:
- Big Dog conference in Stockholm (Dec 7th):
  - Find Companies Near Me
- End of year membership renewals are coming up: 
  - Send out emails: Still waiting for membership payment; Still waiting for H-Branding fee payment
  - additional emails: membership about to expire, has lapsed, need more info, etc.




### 1. Scrum

### 2. Parking lot items



### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail




#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items



---
---

## Agenda for 8 November/november, 2018


_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


### 1. Scrum

### 2. Parking lot items

- review current priorities (at the bottom of today's agenda) in light of recent SHF board meeting: Where does  'Requalification' fit in the priorities now?

### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail




#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items


#### Current priorities:

**Top Priorities:**
- Upgrade Rails - done!
- Sender name of emails - done!
- Member Requalification: Define and describe Requirements - board reviewed, will take up again in March
- Admin delete user accounts - done!


---
---

## Agenda for 5 November/november, 2018


_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


### 1. Scrum

### 2. Parking lot items

- [Ashley] Requirements/Observer pattern as first step toward all of the 'notify user' stories?


### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs.  VOTE on points

- new Bug: Users/members cannot change contact e-mail




#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items


#### Current priorities:

**Top Priorities:**
- Upgrade Rails
- Sender name of emails
- Member Requalification: Define and describe Requirements
- Admin delete user accounts


---
---

## Agenda for 29 October, 2018

_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._


### 1. Scrum

### 2. Parking lot items

- [Ashley] What's the current sprint number?  Should we start with a new number?  Maybe a number that has the year in it so it's obvious to anyone looking at the sprint numbers (e.g. within git) the time frame of the work?

- [Ashley] SSL certificate - Need to install new one.  Need to assign the work (PT task, etc.)

- [Patrick] Method of allowing admin to delete a user
  - Sufficient?
  - Add logging as a separate story?

- [Patrick] Accept rails upgrade PR?


### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs


#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items


#### Current priorities:

**Top Priorities:**
- Upgrade Rails
- Sender name of emails
- Member Requalification: Define and describe Requirements
- Admin delete user accounts


---

## Agenda for 8 January, 2018 (end of sprint 32)  
 
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._

Reminder: **Next client meeting is Wednesday, January 17, 19:00 UTC (= 20:00 Stockholm time)**

**Meeting Notes**
  - Attendees: Ashley, Pat
  - Issue with changing a member's association with a company (from one company to another)
    - Susanna saw an exception in production when trying to do this
    - We decided to:
      - Fix the problem in production by a manual change in the DB (Susanna deleted a member's application and
subsequently was not able to login as that user)
      - Work on the longer-term problem of allowing a member to be associated with "N" (zero or more) companies
      - We developed near-term and longer-term diagrams to conceptually represent the approach (Ashley will post these to the wiki)
      - We created an epic, with initial stories: https://www.pivotaltracker.com/epic/show/3846829
  - Bella has requested that we provide the ability to enter user payments manually, due to one or more offline payments that have occurred.
    - This raises the question as to whether our app will be the "system of record" for payments.
  - We discussed the results of reviewing _destroy_ actions for primary models
    - See: https://github.com/AgileVentures/shf-project/wiki/Model-destroy-actions-for-associated-models
    - Outcome:
      - We need an overall strategy for managing payment records (allow delete?, retain?).  This is, of course, related to the "system of record" question noted above.
      - The user model has two problems that will cause the user to see an exception:
        - Deleting a user with a payment
        - Deleting a user with an application
      - We will need to decide how to manage records retention across the board, eventually, but for _now_ we need to decide what to do about the user-delete problems

  - Dinkurs - discussion deferred due to more urgent matters

### 1. Scrum

### 2. Parking lot items

[Ashley]  Design and code review of DinKurs Spike  PR #397 after we finish with the team meeting
   - identify goals (What are we trying to accomplish with the next deliverable?  the ones after that...?)
   - agree on basic design / approach
   - define PT tasks so that work can move forward

[All]  Susanna's problem with changing application for a member
   - Work-around for current manifestation 
   - Restructuring for fully supporting this - and similar - situations

[Pat]  Review model destroy actions (see wiki page)


### 3. Review finished/delivered stories/chores/bugs**
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



### 4. Current Sprint Work: Review outstanding stories/chores/bugs


#### Any BLOCKERs?

#### Any pair programming that would be helpful?


### 5. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 6. Ready with client demo(s)?


### 7. Other items

- Deleting/destroying information:  Prompted by Susanna's situation (described in Slack), we need to discuss the rules about deleting things.  (See notes in the wiki page:   [insert here]
 business rules/requirements:  What historical information needs to be saved?  Financial info is different than "regular" info.
   - where does this fit into priorities?


#### Current priorities:

**Top Priorities:**
- Payments: continue to monitor, work with Hips
- Proof of Membership
- DinKurs


 
---



## Agenda for 4 Jan, 2018 (sprint 32)  
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._

### 1. Scrum


### 2. Parking lot items

- Susanna won't be able to meet on Mondays for the next _x_ weeks. (x = 4) 

- [Ashley] DinKurs is an upcoming priority.  We need to get the first part implemented.  And the next step is to talk about the spike I did:  PR # 397
   - can we talk on Monday?  Susanna cannot meet on Mondays, so she won't be there. (She's already made comments on the PR).  We can talk about the technical aspects.

- [Ashley] **Technical debt!** 
   Now that we know lots more about requirements and underlying design, we have to review and revise (iterate).  We need to identify and prioritize some things.  
    Related:  tools that help us examine our code quality:
    - RubyCritic  https://github.com/whitesmith/rubycritic   Can be run easily on local development 
    - CodeClimate  We can pay more attention to that.  (The testing metric is now being calculated and displayed).  FYI: There is a CodeClimate Chrome plug-in that shows you the scores for any code you're browsing in GitHub
    - Ashley showed the RubyCritic report for the current development branch

    - Discussion:
      - we should include rubycritic gem in the development group
      - When doing a PR that is refactoring, include a before and after RubyCritic report
        - The important thing is to know why the scores changed in the particular context/situation.  It's possible that scores may be worse afterwards if, for example, the code is being changed so that it supports future changes.  Ex: the "Open/Closed" principle in SOLID is the focus or high priority for the PR.  The code complexity score may worsen, but that might be expected.
   




### 3. Review finished/delivered stories/chores/bugs

- some PRs need 2nd reviews 
- some just need updating



### 4. Current Sprint Work: Review outstanding stories/chores/bugs

- [Ashley] FYI:  After the email was reviewed by the client (Suss and Bella) on 3 January, Suss noticed that the content of the email needed to be changed.  I marked the PT task as _rejected_ just to see how Pivotal Tracker would handle it and how it would work in our workflow.  https://www.pivotaltracker.com/story/show/153348015  (But since it was really a _requirement_ change, it is not technically a "rejected" feature.)


#### Any BLOCKERs?

#### Any pair programming that would be helpful?



### 5. Ready with client demo(s)?


### 6. Other items


---

## Agenda for 21 Dec, 2017 (sprint 31)  
_Note items for discussion and put them in the "parking lot". That way we won't forget about it and we'll be sure to go over it in the meeting. Put your name in there so we know whose idea it is._

### 1. Scrum

FYI We deployed after the client meeting on Tuesday



### 2. Parking lot items

- [Pat's PR]


- [Ashley] When and how to review the DinKurs spike?
  Optimally, we would do a group walk-through and discussion to review and then come up with a good design for actual implementation.  But logistics (time-zones!  sleep!) may not allow for that.  So -- what can we do as a globally distributed project?
  Perhaps I should write up a _few_ points about my thoughts and the design?  Or maybe just have a meeting (HangOut or Jitsi) with whomever can make it and go from there?




### 3. Review finished/delivered stories/chores/bugs

- some PRs need 2nd reviews 
- some just need updating



### 4. Current Sprint Work: Review outstanding stories/chores/bugs

#### Any BLOCKERs?

#### Any pair programming that would be helpful?



### 5. Ready with client demo(s)?


### 6. Other items

---

### [Meeting notes and agendas for 2017 are in a separate page](Team-Meeting-agendas-and-notes-for-2017) to keep this page length manageable.