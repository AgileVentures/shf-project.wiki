
## Pushing to the development server:
- uses CI set up via sempaphore (github hook)
  - need to see what that is; 
    - what is set? 
    - is the standard Semaphre build settings and script used or are there any additional settings?
    - what is `Rails.env` ?

- happens whenever a github PR is merged into the `develop` branch


## Deploying to the production server:
- uses config/deploy.rb and Capfile
  - how is APP_PATH set?  


- happens when....?

