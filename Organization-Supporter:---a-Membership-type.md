# Organization Supporter

## Short Definition (What):

A membership for individuals without a company who want to support the organisation. 

## Why? (Motivation / What Organizational need does this satisfy?)

- Money in
- Spread the word
- Get ambassadors

## Rules and information 
- They pay the membership fee of 300 (same fee) 

Questions
- Will they have a member profile page?  **NO. **
- Will they be 'found' by the public when searching for SHF members? ** NO. **
- Will they be able to use the logo on their personal pages? ** NO, maybe a different badge "I support" **

## Membership Rights and Privileges
What rights does this membership come with?

- They will show up in a CSV for extraction to newsletter 
- They will recieve member package. 

### Specific to the SHF site:
  - Current 'full' members have access to
    - member documents
    - edit their member profile page
    - edit their company page

How is this the same/different with a "supportive" member?  
- None of the above. They get the landing page and their partials there. 
(some discounts) 

## Technical Issues and Impacts
 - Payments:  Currently have 2 payment types (although represented in 1 class); will need a third type. So time to refactor
 - Member: will need another class (Have Visitor, Member.  Now will need another type/class.
    - menus: have _lots_ of conditionals in the menu.  Need to simplify; this will add more possibilities and restrictions.

## Future
(checkbox to allow us to list them) 
 When we have more than 8 or so, list them on a public page