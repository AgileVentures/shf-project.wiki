This article is about adding pagination to a table in a view.  The pagination uses the `will_paginate` gem, but also includes some JavaScript scaffolding to enable an update to a paginated table by updating the DOM element that contains the table as opposed to a complete page load.  This prevents the page from being repositioned at the top of the page when a pagination link is clicked by the user.

The pagination that is used in the companies index view be used as an example.

Reference material for this includes:

1. [will_paginate gem](https://github.com/mislav/will_paginate)
2. [Rails Guide - Working with Javascript in Rails](http://guides.rubyonrails.org/working_with_javascript_in_rails.html)