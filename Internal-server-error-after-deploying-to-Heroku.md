For the following fix to work please confirm that these statements are true:
The app works fine locally and you can get to /api/current_user and see the information displayed.

You see the following after running:
heroku logs
[command line error message](https://imgur.com/a/bbUgteF)


The fix that worked for me:
sign into your heroku portal and take a look at your config vars
for me I had GOOGLE.CLIENT_SECERT

instead of 

GOOGLE_CLIENT_SECRET

I updated this and was able to get the app running on Heroku