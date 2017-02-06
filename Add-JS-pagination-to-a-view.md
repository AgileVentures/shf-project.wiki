This article is about adding pagination to a table in a view.  The pagination uses the `will_paginate` gem, but also includes some JavaScript scaffolding to enable an update to a paginated table by updating the DOM element that contains the table as opposed to a complete page load.  This prevents the page from being repositioned at the top of the page when a pagination link is clicked by the user.

The pagination that is used in the companies index view be used as an example.

Reference material for this includes:

1. [will_paginate gem](https://github.com/mislav/will_paginate)
2. [Rails Guide - Working with Javascript in Rails](http://guides.rubyonrails.org/working_with_javascript_in_rails.html)

### Step1: Modify the table view

The example code used here can be seen in its entirety at ```app/views/companies/_companies_list.html.haml```
#### Add standard pagination helpers to the table

```will_paginate``` has built-in support for sorting by column -  make sure you leverage that.  For example:

```
#companies_list
  %table.table.table-hover
    %thead
      %tr
        %th
          = sort_link(@search_params, :business_categories_name, t('.category'))
        %th
          = sort_link(@search_params, :name, t('.name'))
        %th
          = sort_link(@search_params, :region_name, t('.region_land'))
```

#### Embed the table in a div with an ID
In the code snippet above the table is contained in a div with ID == #companies_list.

We will use that ID later in order to replace the div with a new pagination page.

#### Customize the pagination links
In the code snippet below, we are:

1. Using a renderer provided by the ```will_paginate-bootstrap``` gem,
2. Specifying ```link_options``` that will result is an XHR request being sent to the controller, and,
3. Defining a class (here, ```.companies_pagination```) that will be applied to all of the pagination links (we'll use that later)

##### Include specific class for this table
##### Make links send an XHR request to the controller action

### Step 2: Enable controller action to respond to XHR request

### Step 3: Add JS to handle the pagination refresh