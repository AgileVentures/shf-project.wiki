The following assumes that you have the Heroku CLI installed on your machine, and that you are a collaborator (or owner) of the `shf-project`. 

You should see the project when you run the CLI command `heroku list`, for example:
```
Patricks-MBP:shf-project pbolger$ heroku list
=== patmbolger@gmail.com Apps
pets-patrick
shf-test

=== Collaborated Apps
pets-cruncher  pets_admin@metplus.org
pets-dev       joaopapereira@gmail.com
pets-master    pets_admin@metplus.org
shf-project    lullisuss@gmail.com
```

1) Delete all data from the DB:
```
heroku pg:reset --app shf-project
```

2) Connect to heroku and start a bash shell:
```
heroku run bash -a shf-project
```

3) Create the DB schema:
```
rake db:migrate
```

4) Seed the DB:
```
rake db:seed
```

5) Exit from the bash shell (`exit`)
