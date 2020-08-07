## Important Upcoming Events:

- **[Client review meetings](https://github.com/AgileVentures/shf-project/wiki/!Client-Meetings)**

   - Review "Active/Inactive" membership with Fredrik, SHF Board chair: 9 July, 16:00 UTC (= 18:00 sv time).

   - Next meeting: 5 Sept at 18:00pm UTC

- Next [Team Meeting](https://github.com/AgileVentures/shf-project/wiki/!Team-Meetings---agendas-and-notes-(2020)) on our regular schedule of every Monday and Thursday at 15:30 UTC 

  ([World Time Buddy](https://www.worldtimebuddy.com/) is a website that shows and converts time zones. Many of us use it to convert UTC and to see the local time in multiple locations at once.)

---
## Contents 

### Developing and Contributing
- Working with Git and Github
   - [Developing a Feature (or bug or chore)](https://github.com/AgileVentures/shf-project/wiki/Developing-a-Feature-(or-bug,-chore))
   - [Resolving Pull Request merge conflicts](https://github.com/AgileVentures/shf-project/wiki/Resolving-Pull-Request-merge-conflicts)
- [Workflow: Using PivotalTracker](https://github.com/AgileVentures/shf-project/wiki/Workflow:-Using-Pivotal-Tracker) - how we use PivotalTracker

- [Testing Guidelines](https://github.com/AgileVentures/shf-project/wiki/Testing-Guidelines-(RSpec-and-Cucumber,-etc.))



### Meeting Agendas and Notes
We have a weekly **team** meeting (scrum & review) every **MONDAY and THURSDAY at 17:30 UTC** (== 18:30 CET, 12:30 EDT, 9:30 PDT). We review the current state of the project with each other and plan ahead for the upcoming client meeting.  _(Here is a blank agenda you can copy and paste for each meeting: [[Team Meeting Agenda template]])_

We meet with the **client** every other week. (That's as often as her schedule currently allows.)  The meeting date and time varies a bit because of scheduling issues, but it generally is on **Tuesdays around 17:00 UTC [18:00 CET] **. We always list the next client meeting date/time in the [Client Meeting notes (below)](https://github.com/AgileVentures/shf-project/wiki/Client-Meetings). _Be sure to check the Client Meetings doc (below) to see the date and time for the next meeting(s)._  

  - **[Team Meetings](https://github.com/AgileVentures/shf-project/wiki/Team-Meetings)**
  - **[Client Meetings](https://github.com/AgileVentures/shf-project/wiki/Client-Meetings)**

### Partners

- [HIPS - Payment Processing Services](https://github.com/AgileVentures/shf-project/wiki/HIPS-Overview)
  - [Notes related to payment processing](https://github.com/AgileVentures/shf-project/wiki/Notes-related-to-payment-processing)
  - [HIPS Example Code - using the "Checkout-API"](https://github.com/AgileVentures/shf-project/wiki/HIPS-example-code---using-the-%22Checkout-API%22)

### SHF Business: Goals, Rules, Decisions, Features

- [Major SHF Areas](https://github.com/AgileVentures/shf-project/wiki/Major-SHF-Functionality-in-Priority-Order) of Functionality 

- [SHF Business Goals, Rules, and Decisions](https://github.com/AgileVentures/shf-project/wiki/SHF-Business-Goals,-Rules,-and-Decisions)

- [Payment Services Providers - Discussion Topics](https://github.com/AgileVentures/shf-project/wiki/Payment-Services-Provider:-Discussion-Topics)

- [Classes, Events, and Integration with DinKurs.se](https://github.com/AgileVentures/shf-project/wiki/Classes,-Events-and-Integration-with-DinKurs.se)

- [Business rules around payments - membership and H Branding](https://github.com/AgileVentures/shf-project/wiki/Business-rules-around-payments---membership-and-H-Branding)

### Design Considerations - discussions and decisions
  - [Addresses and Geolocation ](https://www.pivotaltracker.com/n/projects/1904891/stories/140192663) This takes you to the item in PivotalTracker.  There is a discussion there in the 'Activity' section about the considerations, classes, and decisions for handling addresses and geocoding and mapping. 
    - [Useful site showing valid Swedish addresses](http://www.postnummerservice.se/en/find-postcodes-and-addresses-in-sweden/)

  - [MembershipApplication State Diagram and Transition Table](https://github.com/AgileVentures/shf-project/wiki/Membership-Application-State-Diagram-and-Transition-Table)

  - [Addresses that SHF needs and defaults for the UI](https://github.com/AgileVentures/shf-project/wiki/Addresses-SHF-must-track)

  - [Emails Sent When a Membership Application changes](https://github.com/AgileVentures/shf-project/wiki/Emails-sent-when-a-Membership-Application-changes)

  - [Business rules for managing membership status and membership fee payment](https://github.com/AgileVentures/shf-project/wiki/Business-rules-for-managing-membership-status-and-membership-fee-payment)

  - [Model destroy actions for associated models](https://github.com/AgileVentures/shf-project/wiki/Model-destroy-actions-for-associated-models)

### Production configuration
  - [Production server configuration](https://github.com/AgileVentures/shf-project/wiki/Production-server)
  - [Pushing to the development and production servers](https://github.com/AgileVentures/shf-project/wiki/Pushing-to-the-development-and-production-servers)

### Deployment Notes
  - [Payments deployment](https://github.com/AgileVentures/shf-project/wiki/Deploying-payments-(membership-and-h-branding)-features)

### How-tos:
  - [How to Use I18n to Localize SHF](https://github.com/AgileVentures/shf-project/wiki/How-to-Use-I18n-to-Localize-SHF) : A guide for using I18n to localize SHF, with an example that walks through localizing a menu
  - [Notes on looking at DB info on Heroku](https://github.com/AgileVentures/shf-project/wiki/Notes-on-looking-at-DB-info-on-Heroku-(postgres))
  - [Add JS pagination to a view](https://github.com/AgileVentures/shf-project/wiki/Add-JS-pagination-to-a-view)
  - [Configure Postgesql DB for correct text sorting by locale](https://github.com/AgileVentures/shf-project/wiki/Configure-DB-for-correct-text-sorting-by-locale)
  - Manage Heroku environment:
    - [Seed the DB on Heroku](https://github.com/AgileVentures/shf-project/wiki/Seed-the-DB-on-Heroku)
    - [Configure email for correct URLs](https://github.com/AgileVentures/shf-project/wiki/Configure-email-(default-url-host)-on-Heroku)
  - [Add a new member page](https://github.com/AgileVentures/shf-project/wiki/Add-a-new-member-page)
  - [Run webhook(s) in development](https://github.com/AgileVentures/shf-project/wiki/Run-web-hook(s)-in-development)
  - [Work-around for Capybara driver visibility to select field option values](https://github.com/AgileVentures/shf-project/wiki/Work-around-to-Capybara-webdriver-visibility-to-%22select%22-fields)
  - [Execute HIPS payment processing in development](https://github.com/AgileVentures/shf-project/wiki/Execute-HIPS-payment-processing-in-development)
  - [Fix test error "PG::UndefinedTable: ERROR: relation "membership_number_seq" does not exist"](https://github.com/AgileVentures/shf-project/wiki/Fix-test-error-%22PG::UndefinedTable:-ERROR:--relation-%22membership_number_seq%22-does-not-exist%22)
  - [Dates and Times and Timezones (oh my!) - working with Dates and Times and timezones](https://github.com/AgileVentures/shf-project/wiki/Dates-and-Times-and-Timezones-(oh-my!))

### Resources:
 - [[Mapping and Geolocating | Mapping-and-Geolocation-in-Ruby-on-Rails]]
 - [[Security and User File Uploads and Downloads]]