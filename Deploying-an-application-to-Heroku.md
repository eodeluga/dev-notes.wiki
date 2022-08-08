1. [Sign up for a Heroku account](https://signup.heroku.com/login)
2. Click **_Create a new app_**
3. Give your app a name and select the region closest to you
4. [Install the Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
5. Open up your code editor, and your application project in it, then open the code editor's terminal (this article assumes you're using [Visual Studio Code](https://code.visualstudio.com/))
6. Enter `heroku login` and enter your credentials.

You should see **_Logged in as <your_email_address>_** in the terminal

Add the Heroku git remote to your project

7. Enter `heroku git:remote -a <your-heroku-app-name>`

Now push your code up to Heroku

8. Enter `git push heroku master`