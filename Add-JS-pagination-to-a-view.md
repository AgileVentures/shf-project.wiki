This article is about adding pagination to a table in a view.  The pagination uses the `will_paginate` gem, but also includes some JavaScript scaffolding to enable an update to a paginated table by updating the DOM element that contains the table as opposed to a complete page load.  This prevents the page from being repositioned at the top of the page when a pagination link is clicked by the user.

This results in a much better user experience than just using "vanilla" `will_paginate` functionality.

The pagination that is used in the companies index view is used as an example.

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
2. Specifying ```link_options``` that will result is an XHR request being sent to the controller (read about the ```remote: true``` option for Rails links in the reference cited above), and,
3. Specifying a class (here, ```.companies_pagination```) that will be applied to all of the pagination links (we'll use that later).  This class should be unique to this particular paginated table on this page (that is, if another paginated table is present on this page also then that table should having _another_ class specified here)

```
.center
  = will_paginate @companies,
                  renderer: BootstrapPagination::Rails,
                  link_options: { 'data-remote': true,
                                   class: 'companies_pagination' }
```
(Note that we are also using a div of class ```.center``` to style the pagination links)

For more information, see those links:

https://gist.github.com/jeroenr/3142686, and

https://github.com/bootstrap-ruby/will_paginate-bootstrap

### Step 2: Enable controller action to respond to XHR request
The controller action for this particular example view looks like this:
```
def index
    authorize Company

    @search_params = Company.ransack(params[:q])
    @companies = @search_params.result
      .includes(:region, :business_categories)
      .page(params[:page]).per_page(10)

    render partial: 'companies_list' if request.xhr?
  end
```
The last line references the partial (```companies_list```) that contains the paginated table.  The updated content on the view with be rendered and returned as a response to an XHR request.

### Step 3: Add JS to handle the pagination refresh
In ```applications.js```, add a callback function that looks like this (modified appropriately, of course):
```
$('body').on('ajax:success', '.companies_pagination', function (e, data) {
      $('#companies_list').html(data);
});
```
Here, we are adding a callback function for all elements on the page that have class ```.companies_pagination```.  As we saw above, that is the class we gave to the pagination links ("Next", "Previous", etc.).

The callback fires when an XHR request, initiated by the user clicking on one of the links, completes successfully.  This happens when the controller renders the updated page from the controller action above.

The rendered HTML returned by the controller is represented here in the ```data``` argument to the (anonymous) callback handler function.  That function simply replaces the existing div containing the paginated table with the updated div.

Note that here we are delegating the callback handling to the body of the DOM.  This is because the pagination links that are associated with the callback Will be replaced when the div is replaced.  Delegating to the body ensures that the callback will still be enabled for the replacement links.