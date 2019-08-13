Here are the initial rules around subcategories:

1. Like a category, a subcategory also defines a category of service that might be offered by a company.
2. The subcategory is a more granular, and specific, example of the parent category (e.g. "Trimming" is a more specific example of "Grooming").
3. Subcategories are only one level deep (a subcategory cannot have its own subcategories).

We need to define how categories are managed and used, within specific business processes and by each type of user "role" we have in the system.  (role == admin || member || user || visitor (and, perhaps in the future, supporting member)).

Probably the best way to start is to create some user narratives here, which we can discuss and finalize - from which we can derive PT stories for implementation.   We should not start with PT stories yet, as there is much discussion to occur at the SHF organization level about how subcategories will be used.

It might also be useful to think about a phased implementation.  For instance, phase 1 could focus on an admin-centric set of processes.  Phase 2 could bring in more capabilities for a _member_ to perform limited management (such as create subcategories), etc.  Phase 3 could extend capabilities to a user (such as the ability to specific both categories _and_ subcategories in an application that has not yet been approved.