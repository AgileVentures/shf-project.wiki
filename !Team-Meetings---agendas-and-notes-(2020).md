
## Agenda for 22 juni, 2020 

**Next client meeting scheduled: ..?..**


### [Top Priorities (from our list)](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities):
1. [Users Acknowledge ("sign") the list of Ethical Guidelines](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-users-acknowledge-sign-the-list-of-ethical-guidelines)
2. [Update Member landing page/dashboard](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2-business-subcategories)
2. [Business Subcategories](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2-business-subcategories)
2. [SEO information for Members](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2--seo-information-for-members)
3. [Anything that makes it easier for Visitors to search and find Member Company pages](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#4-anything-that-makes-it-easier-for-visitors-to-search-and-find-member-company-pages)
1. [Supporting Memberships](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-supporting-memberships)


### 1. Scrum

### 2. Parking lot items

- Active/Inactive Members [Ashley]: [review updates to wiki page](https://github.com/AgileVentures/shf-project/wiki/Member-Status:-Active,-Paused,-Suspended)

- Production server [Ashley]: (sysadmin work) FYI - I updated packages on the server for security

- Review Priorities and update as needed


### 3. PT Stories

   #### 3 a. Current Sprint Work: Review current stories/chores/bugs being worked on
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



   #### 3 b. Backlog: priorities and order ok?  points assigned?

   #### 3 c. Icebox:
- review any newly added items:  person that added them should give a brief explanation and answer questions


#### Any BLOCKERs?

#### Any pair programming that would be helpful?

### 4. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 5. Upcoming or Needed Client Discussions
- Is the next needed discussion scheduled and confirmed with the client?
   - agenda / notes ready?
   - Ready with client demo(s)?

- topics that need discussion with the client:




### 6. Other items


---

## Agenda for 18 juni, 2020 

**Next client meeting scheduled: ..?..**


### [Top Priorities (from our list)](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities):
1. [Users Acknowledge ("sign") the list of Ethical Guidelines](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-users-acknowledge-sign-the-list-of-ethical-guidelines)
2. [SEO information for Members](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2--seo-information-for-members)
1. [Supporting Memberships](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-supporting-memberships)
2. [Managing Membership Status](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2-managing-membership-status)
3. [Approving new (additional) categories for a Member](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#3-approving-new-additional-categories-for-a-member)
4. [Proof of Membership for Individuals and Companies](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#4-proof-of-membership-for-individuals-and-companies)


### 1. Scrum

### 2. Parking lot items

- Active/Inactive Members [Ashley]: [Start of discussion (new wiki page)](https://github.com/AgileVentures/shf-project/wiki/Member-Status:-Active,-Paused,-Suspended)
   - We talked about this.  Ashley will revise the wiki page with what we discussed.


- Admin changes the membership status () [Ashley]
   - The current business rule is: 
   ```
      app/models/concerns/payment_utility.rb:

      # This is our current rule:  an admin cannot edit the  status if there are no payments [2019-12-05]
      def admin_can_edit_status?
        has_successful_payments?
      end
   ```
   An admin can only change the membership status if a user _already has made successful payments._

   Do we need to revisit and discuss this?  Is this still correct? 

   Susanna:  Yes, this business rule is still correct.  
   _SHF applicants/members should use the SHF system to do payments._  This is what SHF want to happen; it's best for the organization if applicants/members use the SHF system (and thus HIPS) to make their payments.

   If someone does not want to pay through the system, Susanna will manually do a 'payment' for them through HIPS choosing the option that _sends an invoice_ to the applicant. 
      - this will (1) be a successful payment from HIPS and reported back to our system (via the webhooks)
   This will then be a successful payment in the system.

   So the business rule still stands:  Members must have at least 1 successful electronic payment done through our system.



### 3. PT Stories

   #### 3 a. Current Sprint Work: Review current stories/chores/bugs being worked on
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



   #### 3 b. Backlog: priorities and order ok?  points assigned?

   #### 3 c. Icebox:
- review any newly added items:  person that added them should give a brief explanation and answer questions


#### Any BLOCKERs?

#### Any pair programming that would be helpful?

### 4. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 5. Upcoming or Needed Client Discussions
- Is the next needed discussion scheduled and confirmed with the client?
   - agenda / notes ready?
   - Ready with client demo(s)?

- topics that need discussion with the client:




### 6. Other items


---



## Agenda for 27 februari, 2020 

**Next client meeting scheduled: ..?..**


### [Top Priorities (from our list)](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities):
1. [Users Acknowledge ("sign") the list of Ethical Guidelines](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-users-acknowledge-sign-the-list-of-ethical-guidelines)
2. [SEO information for Members](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2--seo-information-for-members)
1. [Supporting Memberships](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-supporting-memberships)
2. [Managing Membership Status](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2-managing-membership-status)
3. [Approving new (additional) categories for a Member](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#3-approving-new-additional-categories-for-a-member)
4. [Proof of Membership for Individuals and Companies](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#4-proof-of-membership-for-individuals-and-companies)


### 1. Scrum

### 2. Parking lot items
- What is the date of the SHF Annual Meeting?  

  - Will we have "Ethical Guidelines" done by then? (implemented, deployed)
    - UI/UX is the most work right now
    - reviewing PRs

- Merge PT 767 (cluster map markers) ?


### 3. PT Stories

#### 3 a. Current Sprint Work: Review current stories/chores/bugs being worked on
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



#### 3 b. Backlog: priorities and order ok?  points assigned?

#### 3 c. Icebox:
- review any newly added items:  person that added them should give a brief explanation and answer questions


#### Any BLOCKERs?

#### Any pair programming that would be helpful?

### 4. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 5. Upcoming or Needed Client Discussions
- Is the next needed discussion scheduled and confirmed with the client?
   - agenda / notes ready?
   - Ready with client demo(s)?

- topics that need discussion with the client:




### 6. Other items


---


## Agenda for 11 februari, 2020 

**Next client meeting scheduled: ..?..**


### [Top Priorities (from our list)](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities):
1. [Users Acknowledge ("sign") the list of Ethical Guidelines](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-users-acknowledge-sign-the-list-of-ethical-guidelines)
2. [SEO information for Members](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2--seo-information-for-members)
1. [Supporting Memberships](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-supporting-memberships)
2. [Managing Membership Status](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2-managing-membership-status)
3. [Approving new (additional) categories for a Member](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#3-approving-new-additional-categories-for-a-member)
4. [Proof of Membership for Individuals and Companies](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#4-proof-of-membership-for-individuals-and-companies)


### 1. Scrum

### 2. Parking lot items



### 3. PT Stories

#### 3 a. Current Sprint Work: Review current stories/chores/bugs being worked on
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_



#### 3 b. Backlog: priorities and order ok?  points assigned?

#### 3 c. Icebox:
- review any newly added items:  person that added them should give a brief explanation and answer questions


#### Any BLOCKERs?

#### Any pair programming that would be helpful?

### 4. Code Quality: Reviewing, Refactoring, technical debt

#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*

- What needs to be specifically reviewed and refactored?


- Status of current refactoring work


### 5. Upcoming or Needed Client Discussions
- Is the next needed discussion scheduled and confirmed with the client?
   - agenda / notes ready?
   - Ready with client demo(s)?

- topics that need discussion with the client:




### 6. Other items


---



## Agenda for 16 January, 2020 

**Next client meeting scheduled: ..?..**

### [Top Priorities (from our list)](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities):
1. [Users Acknowledge ("sign") the list of Ethical Guidelines](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-users-acknowledge-sign-the-list-of-ethical-guidelines)
2. [SEO information for Members](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2--seo-information-for-members)
1. [Supporting Memberships](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#1-supporting-memberships)
2. [Managing Membership Status](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#2-managing-membership-status)
3. [Approving new (additional) categories for a Member](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#3-approving-new-additional-categories-for-a-member)
4. [Proof of Membership for Individuals and Companies](https://github.com/AgileVentures/shf-project/wiki/!A-list-of-priorities#4-proof-of-membership-for-individuals-and-companies)
 
### 1. Scrum

### 2. Parking lot items

- Ashley: Review the [rules for changing a Master Checklist: (new wiki page)](https://github.com/AgileVentures/shf-project/wiki/Checklists)

### 3. PT Stories

#### 3 a. Current Sprint Work: Review current stories/chores/bugs being worked on
_Mark as "Accept" (feature),  "Deliver" (bug), or  "Finished" (chore) if team agrees_
#### 3 b. Backlog: priorities and order ok?  points assigned?
#### 3 c. Icebox:

- review any newly added items:  person that added them should give a brief explanation and answer questions
#### Any BLOCKERs?

#### Any pair programming that would be helpful?

### 4. Code Quality: Reviewing, Refactoring, technical debt
#### Review the most recent RubyCritic report of the `develop` branch and of the *deployed code*
- What needs to be specifically reviewed and refactored?
- Status of current refactoring work

### 5. Upcoming or Needed Client Discussions
- Is the next needed discussion scheduled and confirmed with the client?
   - agenda / notes ready?
   - Ready with client demo(s)?
- topics that need discussion with the client:

### 6. Other items

---


### [Meeting notes and agendas for 2019 are in a separate page](Team-Meetings-Agendas-and-Notes-for-2019) to keep this page length manageable.


### [Meeting notes and agendas for 2018 are in a separate page](Team-Meetings-Agendas-and-Notes-for-2018) to keep this page length manageable.

### [Meeting notes and agendas for 2017 are in a separate page](Team-Meeting-agendas-and-notes-for-2017) to keep this page length manageable.