Here are the initial rules around subcategories:

1. Like a category, a subcategory also defines a category of service that might be offered by a company.
2. The subcategory is a more granular, and specific, example of the parent category (e.g. "Trimming" is a more specific example of "Grooming").
3. Subcategories are only one level deep (a subcategory cannot have its own subcategories).

We need to define how categories are managed and used, within specific business processes and by each type of user "role" we have in the system.  (role == admin || member || user || visitor (and, perhaps in the future, supporting member)).

Probably the best way to start is to create some user narratives here, which we can discuss and finalize - from which we can derive PT stories for implementation.   We should not start with PT stories yet, as there is much discussion to occur at the SHF organization level about how subcategories will be used.

It might also be useful to think about a phased implementation.  For instance, phase 1 _could_ focus on an admin-centric set of processes.  Phase 2 could bring in more capabilities for a _member_ to perform limited management (such as create subcategories), etc.  Phase 3 could extend capabilities to a user (such as the ability to specific both categories _and_ subcategories in an application that has not yet been approved).

**NOTE**: Updated with narrative for phase 1, after discussion with client rep Jenny and Thursday, September 5, 2019.

### Phase 1 description (example narrative)

The admin can manage subcategories (create, edit, delete).  No other role can do so.

A member can _see_ subcategories associated with their approved business categories.  The member can then choose to select any of those categories - to be added to their list of offered business services.  The member can also remove any such subcategory later (presumably because the user decides not to offer that service anymore). There is no admin review or approval process needed for any of these actions.

The added subcategories now show up on the member's company page.

Those subcategories also become part of the metadata seen by search engines, and thus help possible customers find the company.

NOTE: this stuff is difficult to write at the correct level - in the above, I may be getting too much into implementation detail. On the other hand, things like entity status as described are admin-visible items, and also drive the logic paths, so one can argue that this kind of detail needs to be specified in the narrative.

NOTE: phase 1 (as described - which of course is _just_ an example) is too big for one release, so it, in turn, would be broken up into sub phased releases.