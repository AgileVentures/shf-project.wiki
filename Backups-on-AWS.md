# Backups on AWS

**“Backups”** mean the data in the system, and _does not include the files that members upload._  We can back those up separately and less frequently.  It _does_ include files uploaded by SHF admins.

**Financial info** must be kept for 10 years



**SHF Board reviewed and approved** the schedule and how long information must be kept on the Google Doc "Frågor från utvecklarna av hemsidan" ("Questions from the website developers") 2021-04-12.  (Owner of that document is @thesuss)


## Unanswered Questions

1. [ ] How long do we need to keep backups for answering and dealing with members and applicants (for someone has a dispute or problem or question)?

 
2. [ ] How long do we need to keep backups for organization audits and reporting?

3. [ ] GDPR: What about the right to be forgotten?  https://gdpr.eu/right-to-be-forgotten/
Does this include backups?


4. [ ] How long do we need to keep membership and purchase information for financial audits and reporting?
financial info 10 yrs 

5. [ ] @thesuss: _Perhaps put on Loopia instead of a monthly charging place?_ 


## Backup schedule

| backup frequency  | how long to keep  | AWS storage class| notes  | 
|-------------------|-------------------|------------------|--------|
| daily  | 2 months  | STANDARD IA  | Ex: months 1 & 2  |   
| weekly  | -  |   | not needed  |   
| monthly  | 12 months  | Glacier  | Ex: months 3 - 15  |   
| yearly  |  all years | Deep Archive  | backup on 1 January  |   


#### Ex: Today is 31 March, 2021

We would have these backups:
- Every day for the past 2 months: all of March and all of February
- Monthly for the previous 12 months: January 1, 2021 and the first of the month for Dec 2020 (Dec. 1) and backwards to Feb 1, 2020
- Then every January 1 for all years  2020, 2019, 2018, …


