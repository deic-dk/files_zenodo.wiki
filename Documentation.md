The app uses a Zenodo token, set in Admin preferences, to authenticate with Zenodo. This method is described in detail on the Zenodo API pages.

## Structure

/ajax
 send.php expedites the formed request to publish to Zenodo
 settingsactions.php handles saving of tokens to DB upon pressing the Save button in the Admin panel
 db.php is a library function for getting and setting tokens in the database

/appinfo
 app.php registers CLASSPATH entries (db.php) and adds JS for fileactions in the apps bar

/img 
 contains images used in the UI, mostly Zenodo icons

/js
 fileactions.js has the functions called when clicking the Z button in the apps bar
 settings.js handles the Admin panel actions, Save and Validate

/templates
 settings.tpl.php is the Admin panel

settings.php - loads the js/settings.js file and returns the template above
