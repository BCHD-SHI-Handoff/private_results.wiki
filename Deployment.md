# Window Specifics
Should be able to use http://railsinstaller.org/ to easily install rails on a windows machine using SQL Server as the Database.

For getting the code, git really is the best option. The [github desktop tool](https://desktop.github.com/) is probably the simplest approach.

# Steps to Deploy
1. Install ruby (2.1.5) and rails (4.2.1)
2. Checkout the code
3. run `bundle install`
4. Setup *config/database.yml* with db credentials for production
5. `rake db:setup RAILS_ENV=production`
6. `rake assets::precompile RAILS_ENV=production`
7. `rails s -e production`

Check deployment by visiting localhost:3000/admin and logging in as admin@example.com/adminadmin.

Should also create a new admin user and remove the default admin@example.com user.

# Unknowns
* Mail server integration to get account management working (forgot password / new user email notifications).

