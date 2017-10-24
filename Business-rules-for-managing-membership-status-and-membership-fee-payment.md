## Scenario: User becoming a new Member
  - Background
    1. User has submitted one (or more) membership applications.
  - Business Rules
    1. User can pay membership fee _only if_ an application status == _waiting_for_payment_.
    1. When User pays membership fee:
        - application status is _not_ automatically changed.
        - Admin can now move application to _accepted_ status.
          - User is **automatically** (done by app, not Admin) designated as a Member 
        - Admin can also move other applications (from same User) from _under_review_ directly to _accepted_ status.
    1. Expiration date for new membership (set **automatically**):
        - Until the end of 2017:
          - expire date = end of 2018
        - Starting on January 1, 2018:
          - expire date = current_date + one year