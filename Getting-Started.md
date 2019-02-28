## Running the app locally
Clone the repo to your web server's root directory.
If you are using [XAMPP](https://www.apachefriends.org/index.html) then it should be `xampp/htdocs/`

After cloning the repo, you will want to create and edit the following file: `app/core/database/db_config.ini`

Edit the properties here for your local version of the database (**NOT PRODUCTION**).

| property | description |
|------|------|
|host| hostname and port for your local database (most likely will be `localhost:3306`) |
|name| name of your db/schema |
|user| username of your MySQL user account |
|pass| password of your MySQL user account |

**Note: Make sure you name the file: `db_config.ini`. This file will be ignored by git.**

Make sure MySQL Server is running, then start the web server and in a web browser navigate to `localhost/COMP353Project/`.

You should be greeted with the following page:

![getting_started_1](https://github.com/stevau5/Comp353Project/blob/master/docs/wiki/assets/getting_started_1.png)

Next see:
- [Create a page (view)](https://github.com/stevau5/Comp353Project/wiki/Create-a-page-(view))
