This is an outline of useful material to review with a new team member.

## Project Overview
**Client Organization**: The organization (which we refer to in shorthand as "SHF" is a trade association, based in Sweden, for companies that provide various services to dog owners.  Description (from the SHF Brochure):

> Sweden's Dog Entrepreneur (SHF) is the industry organization founded
under the name IMMI in 1983. Then now we are here for you - dog owners and
dog employed. Under one roof we collect dog services of high quality
quality with shared values ​​in a stable ethical philosophy.

> To be connected as H-marked entrepreneurs, high standards of ethics are imposed,
competence and professionalism.

> For you as a dog owner, this means you will feel safe with that.

An SHF member (and also a member of the SHF Board), Susanna Larsdotter, is very active in the project and acts in multiple roles, including product owner, client-liaison and developer.
	
## System Overview
* Purpose(s) of app
  * The primary purpose is membership management.  This includes:
    1. Account creation (become a "user" on the site)
    1. Membership application (app) submission (by a user)
    1. App review and status update (accept, reject, ask for addition info, etc.)
    1. Member payments (paid annually):
        * membership fee
        * "h-branding" fee (to allow the member to use SHF branding elements for their company)
    1. Provide useful information to the member, and how they can get the most from their membership
  * Allow the member to promote their company
    1. The member can create a company description with HTML, graphics, etc., using a WYSWYG editor
  * Allow visitors to find companies suitable to their needs
    1. Company locations are shown on map
    1. Visitor can search for companies by location, service(s) offered, etc.
    1. Search results links go to company page, which includes description, details and contact info. 

* User roles
  * Visitor
  * User (has an account on the site, but is not yet an accepted SHF member)
  * Member
  * Admin
	
## System Architecture

  * The stack is standard Ruby on Rails.  We do use javascript in various places in order to improve the user experience.  For the latter, we generally follow the "Rails way" of using unobtrusive javascript, with XHR calls back to the server for processing, followed by DOM updates.
    * Database is Postgresql
    * HAML is our primary template language
  * Significant services we use:
    * [HIPS.com](https://github.com/AgileVentures/shf-project/wiki/HIPS-Overview) - this is a Sweden-based payment processor which we use for member payments.
    * Google geocoding and Google maps
    * Mailgun (email delivery)
  * Some gems we use:
    * creditor (an embedded, JS-driven WYSWYG editor)
    * jquery-rails (we mostly use jQuery for javascript)
    * devise (user registration and authentication)
    * will_paginate (tables are paginated with this gem and homegrown javascript mechanism)
    * pundit (user authorization)
    * ransack (DB search)
    * paperclip (file/image management)
    * geocoded (geocodes addresses, interfaces with multiple geocode services
    * HTTParty (develop API to external services)


We use I18n translations (English and Swedish) for most user-visible text.  The English is primarily a convenience to the developer, since all of our users otherwise use Swedish.
	
## Environments
  * Github
    * Code repo ( https://github.com/AgileVentures/MetPlus_PETS )
    * Tracker repo (issues, plus ERD) ( https://github.com/AgileVentures/MetPlus_tracker )
      * Usually viewed via Waffle ( https://waffle.io/AgileVentures/MetPlus_tracker )
    * http://pets-dev.herokuapp.com - updated after each merged pull request (PR)
    * http://pets-master.herokuapp.com - updated every two weeks after client meeting

## Status
  * MVP features:  http://www.agileventures.org/projects/metplus/documents/mvp-planning
    * See linked google sheet for status

## Demos
  * https://github.com/AgileVentures/MetPlus_PETS/wiki/PETS-Demos

## Standing up the dev environment
  * https://github.com/AgileVentures/MetPlus_PETS/wiki/Project-Setup

## Team process
  * Scrum meeting Monday - Thursday, 2:00 PM EST
  * Scrum meeting Monday, Wednesday and Friday, 6:30 AM EST (oriented towards team members for whom the 2:00 PM scrum is not viable)
  * Slack channels
    * #metplus
    * #metplus-notify
    * #general - scrum/standup notifications
    * #standup_notifications - scrum/standup notifications
  * PP as needed (someone is stuck, needs more orientation, etc.)
  * Client meeting every two weeks - Saturday, 10:00 AM EST

## Recommended steps to get oriented
1. Review [Agile Ventures project](http://www.agileventures.org/projects/metplus) pages, especially
  * 'About' description
  * Documents > Project overview
  * Documents > Client meetings (scan the latest 1 or 2 docs to get a flavor)
  * Documents > Scrum > MVP Planning (list of required features for release 1 - green indicates complete)
  * Documents > System Behavior and Design (quick scan to see what's in here .... some of our design considerations are here and others in the project wiki (Github) (the wiki is preferred going forward))
2. Stand up the application on your machine
  * Review the code directories to get a feel for where everything is (standard Rails architecture).
  * Scan some code - app code, javascript, cucumber, rspec
  * Review DB schema (to get a feel - no need to absorb detail)
3. Run through a few of the [demos](https://github.com/AgileVentures/MetPlus_PETS/wiki/PETS-Demos).
  - Note that the login credentials for various roles are at the bottom of this page
4. Attend standups - see "Team process" above for times and notification channels (Slack)
5. On Slack, private message your github user name (not password) to responsible person - you will be added as a "collaborator" to our Github repo
6. Review stories on [Waffle](https://waffle.io/AgileVentures/MetPlus_tracker) to find stories of interest, and discuss with the team
		
## Seeded login accounts
	
| Role | Email | Password |
| --- | --- | --- |
| Agency Admin | pets_admin@metplus.org | qwerty123
| Job Developer | jane@metplus.org | qwerty123
| Case Manager | kevin@metplus.org | qwerty123
| Job Developer and Case Manager | chet@metplus.org | qwerty123
| Company Admin (Widgets Inc.) | hr@widgets.com | qwerty123
| Company Contact (Widgets Inc.) | finance@widgets.com | qwerty123
| Job Seeker | tomseekerpets@gmail.com | qwerty123