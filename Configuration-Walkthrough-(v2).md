# Ombi (v2):  Setup Wizard
## URL
In the address bar, you need to access Ombi at localhost:3579 and you will be redirected to the wizard.

![](http://www.ombi.io/img/wiki/image002.png)

Hit next

![](http://www.ombi.io/img/wiki/image003.png)

## Installation Type

![](http://www.ombi.io/img/wiki/image004.png)

We will be going through the setup for Plex Server.

 
Enter the username and password you use to log into your Plex account and hit ‘Request Token’

![](http://www.ombi.io/img/wiki/image005.png)

## Plex Server Info

Verify your Plex info is correct and choose SSL if you are running Plex in SSL then hit ‘Next’

![](http://www.ombi.io/img/wiki/image006.png)

## Default search settings

![](http://www.ombi.io/img/wiki/image007.png)

Select what searching you will allow your users to do when making requests on Ombi

## Default User Settings

Choose if you would like to enable security on your requests page
Checking the boxes will determine if your page will require a visitor to enter their Plex username and/or password.

![](http://www.ombi.io/img/wiki/image008.png)

## Create Admin Account

Create an administrator account.  This will be different than your Plex user.  Using a different username and password will help to avoid confusion when wanting to do administrative tasks.

![](http://www.ombi.io/img/wiki/image009.png)

## Admin Screen

Now you should be setup and ready to configure Ombi
In the top right corner, under the Admin menu, select settings

![](http://www.ombi.io/img/wiki/image010.png)
 
## Settings Page

This is the main settings screen

![](http://www.ombi.io/img/wiki/image011.png)

Please use the information on this screen when filling out bugs on the github page
Things like your version number, OS and branch need to be entered into your bug tickets

Now we will take you step by step through the configuration, starting with Ombi Configuration

# Ombi:  Ombi Configuration

![](http://www.ombi.io/img/wiki/image012.png)

## Port

Default is set to 3579 but you may change it.  Just remember that if you change it the Ombi will need to be restarted and you will need to use the new port in when accessing it via your browser.  You will also need to configure your router to allow this port to the computer you installed Ombi on.  There are many walkthroughs online on how to do port forwarding or open firewall ports for every router brand.

## Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## API Key

This is currently working but also under development.  This is reserved for advanced users that wish to use the Ombi API to interact with the application.  You will more than likely leave this field blank.
If you use the API Key, then select which API you would like to use by checking the box next to it.

## Custom Donation URL

You can enter a link to your paypal donate page, or other payment sites you may use that allow a link for someone to donate to you.

## Donation Button Message

This will allow you to change the message for your custom donate button.  This will be to the right of the standard donate button for Ombi.

## Request Limits

Standard is set to 0 which means there are no limits to the number of requests your users can make.  Later, we will discuss the ability to override this function on a per user basis.
Once you have configured your settings hit submit.

![](http://www.ombi.io/img/wiki/image013.png)

# Ombi:  Customization Settings

![](http://www.ombi.io/img/wiki/image014.png)

## Application Name

This will change the name that shows up in your top left area of  the page that currently says ‘Ombi’.

## Theme

You can currently choose from a Dark Theme and the Original Blue theme.

## Default Language

Select from a variety of languages that Ombi has been translated to.

## Default Admin Sort Order

Choose the default sort order you would like to see requests displayed in.

## Default Admin Filter

Choose the default filter you would like applied when viewing the requests.

## Enable Issues

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Enable Netflix results to be shown in the search

When searching for movies / tv shows if this is enabled we will also call the Netflix Roulette API to check if this is available on Netflix. If so it will show a "Available on Netflix" iconOnce you have changed the settings to your preference, hit the ‘Submit’ button.

![](http://www.ombi.io/img/wiki/image015.png)

# Ombi:  Landing Page

![](http://www.ombi.io/img/wiki/image016.png)

This will allow you to have your users come to a landing page you can add messages to and gives them the status of your server.

## Enable

Enable or disable the landing page

## Show before the login

When landing page is enabled, this will determine if the user sees the page before they login, or after they login.

## Enable a notice

You can create a custom notice to show users on the landing page.

## Enable a time limit for the notices

Set a schedule for the notice to run.  I set my first one to stay active for 7 days.

![](http://www.ombi.io/img/wiki/image017.png)

# Ombi:  Authentication

## Enable User Authentication

![](http://www.ombi.io/img/wiki/image018.png)

Require users to login with their passwords.
This setting was set during the wizard, but you can also change the setting here.

## User Management

This button takes you to the same user management page that you can get to using the ‘User Management’ button on the top of the page

## Denied users

Enter a comma separated list of users you want to deny access to your request page.
 
# Ombi:  User Management Settings

![](http://www.ombi.io/img/wiki/image019.png)

The settings here are personal preference, so you can set them how you want your page to function.
User Management Screenshot

## Permissions

Choose the setting that corresponds with how you want your page to function.  I personally do not share music, so I do not use the music settings, for example
Also, these settings will only be applied to new users that you invite to your Plex server.  Current users you will be able to change in the User Management.

## Features

Again, this will be for new users.  But these settings will determine if the new users receives the Newsletter, or will receive notifications when the items they have requested become available.

# Ombi:  Plex

![](http://www.ombi.io/img/wiki/image020.png)

## Enable

If you will be using Ombi with Plex, check this box

## Plex Hostname or IP

Put either the hostname or the IP of the computer Plex is running on.  If you installed Ombi on the same server, it will have the IP in it already

## Port

This will use the default port that Plex uses.  If you have changed Plex to run on a different port, put that in here

## SSL

If your Plex server is running in SSL mode, check this box.

## Use Advanced Search

Searches your entire Plex library, so searches can take a long time if your library is large.

## Enable Episode Searching

Again, this will make searching take a long time, and will cause a load on your server if your library is large.  This feature will search all episodes to be sure a user does not request a duplicate episode of a TV show.

## Plex Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Plex Authentication Token

This field will be filled in automatically in a few steps.

## Machine Identifier

This field will be filled in automatically in a few steps.

## Username and Password

Enter your Username and Password for your Plex account and hit the ‘Request Token’ button.
You will get a green status box that lets you know the authentication to Plex was a success and will populate the Plex 

## Authentication Token and Machine Identifier fields.  

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to Plex.
Hit the ‘Submit’ button.

![](http://www.ombi.io/img/wiki/image021.png)
 
# Ombi:  Emby

These directions will be as close as I can get since I do not run Emby.

![](http://www.ombi.io/img/wiki/image022.png)

## Enable

If you will be using Ombi with Emby, check this box

## Emby Hostname or IP

Put either the hostname or the IP of the computer Emby is running on.  

## Port

This will use the default port that Emby uses.  If you have changed Emby to run on a different port, put that in here

## SSL

If your Emby server is running in SSL mode, check this box.

## Enable Episode Searching

Again, this will make searching take a long time, and will cause a load on your server if your library is large.  This feature will search all episodes to be sure a user does not request a duplicate episode of a TV show.

## Emby Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Emby API Key

Put your Emby API key here. 

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to Emby.
Hit the ‘Submit’ button.

![](http://www.ombi.io/img/wiki/image023.png)

# Ombi:  CouchPotato

![](http://www.ombi.io/img/wiki/image024.png)

## Enabled

Select this to enable CouchPotato

## CouchPotato Hostname or IP

Enter the hostname or the IP of CouchPotato here  **If using localhost, type it in**

## Port

Enter the port for CouchPotato

## CouchPotato API Key

This field will get filled in automatically in a few steps

## Username and Password

Enter your username and password for CouchPotato

## Request API Key

With your username and password entered, hit this button and your CouchPotato API Key will be added

## SSL

Select this if you are running CouchPotato in SSL mode

## CouchPotato Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Quality Profiles

Once you have successfully imported the CouchPotato API Key, click the ‘Get Quality Profiles’ button to import your quality profiles

Next, select which quality profile you want Ombi to assign as the default for new movie requests

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to CouchPotato.

Hit the ‘Submit’ button.

![](http://www.ombi.io/img/wiki/image025.png)
 
# Ombi:  Watcher (beta)

![](http://www.ombi.io/img/wiki/image026.png)

## Enabled

Check this box to enable Watcher

## Watcher Hostname or IP

Enter the hostname or IP of Watcher  **If using localhost, type it in**

## Port

Enter the port Watcher is running on

## Watcher API Key

Manually enter the API Key for Watcher

## SSL

Select this box if you are running Watcher in SSL mode

## Watcher Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to Watcher.

Hit the ‘Submit’ button.

# Ombi:  Radarr (beta)

![](http://www.ombi.io/img/wiki/image027.png)

## Enabled

Check this box to enable Radarr

## Radarr Hostname or IP

Enter the hostname or IP of Radarr  **If using localhost, type it in**

## Port

Enter the port Radarr is running on

## Watcher API Key

Manually enter the API Key for Radarr

## SSL

Select this box if you are running Radarr in SSL mode

## Radarr Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Quality Profiles

Hit the ‘Get Quality Profiles’ button and select the default profile for user requests

## Get Root Folders

Use this to import and set the root folders for Radarr

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to Radarr.

Hit the ‘Submit’ button.

# Ombi:  Sonarr

![](http://www.ombi.io/img/wiki/image028.png)

## Enabled

Select this to enable Sonarr

## Sonarr Hostname or IP

Enter the hostname or the IP of Sonarr here  **If using localhost, type it in**

## Port

Enter the port for Sonarr

## Sonarr API Key

Manually enter your API Key for Sonarr

## SSL

Select this if you are running Sonarr in SSL mode

## Sonarr Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Quality Profiles

Once you have successfully added the Sonarr API Key, click the ‘Get Quality Profiles’ button to import your quality profiles and set a default quality profile for TV Show requests

## Root Folders

Click the ‘Get Root Folders’ button and make sure all your folders for TV Shows are available

## Enable Season Folders

If your TV Shows have individual folders for each season, check this box

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to Sonarr.

Hit the ‘Submit’ button

![](http://www.ombi.io/img/wiki/image029.png)

# Ombi:  SickRage

![](http://www.ombi.io/img/wiki/image030.png)

## Enabled

Click this to enable SickRage

## SickRage Hostname or IP

Enter the hostname or IP for SickRage here  **If using localhost, type it in**
## Port

Enter the port for SickRage

## SickRage API

Manually enter the SickRage API Key here

## SSL

Select this if SickRage is running in SSL mode

## SickRage Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

## Quality Profiles

Once you have successfully added the SickRage API Key, click the ‘Get Quality Profiles’ button to import your quality profiles and set a default quality profile for movies

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to SickRage.

Hit the ‘Submit’ button

# Ombi:  Headphones

![](http://www.ombi.io/img/wiki/image031.png)

## Enabled

Click this to enable Headphones

## SSL

Select this if Headphones is running in SSL mode

## Headphones Hostname or IP

Enter the hostname or IP for Headphones here  **If using localhost, type it in**

## Port

Enter the port for Headphones

## Headphones API

Manually enter the SickRage API Key here

## Headphones Base URL

This is for when the user wants to use some sort of reverse proxy. Once the base URL is entered (ex. base) everything on the website will be the following: http://localhost/base/ including all scripts and assets.

Now you can hit the ‘Test Connectivity’ button.  You will get another green status box that says that you have successfully been connected to Headphones.

Hit the ‘Submit’ button

# Ombi:  Notifications

![](http://www.ombi.io/img/wiki/image032.png)

We are going to go through the setup of mail settings ahead of time because this is requires for the Newsletter and mass Email functions

## Notifications:  Email

You will need to have access to an SMTP server and know what their settings are to set this up

## Enabled

Click this to enable email notifications

## Enable SMTP Authentication

Most mail services require you to use SMTP authentication and enabling this will require you to also enter the username and password for your mail account

## SMTP Host name or IP

Enter the hostname or IP address of your email providers SMTP service

## SMTP Port

Enter the SMTP port your email provider allows mail to be sent via SSL

## Email Sender

When someone gets an email from Ombi, this will be who the email says that it is from – it can be a name or an email address

## Email Recipient

Enter the email address that your users will reply to and that Ombi uses as the admin email

## Username and Password

Enter the username and password for your SMTP authentication. Note: If you're using 2FA on your Google account you'll first need to [generate an app password.](https://support.google.com/accounts/answer/185833?hl=en) and use this in place of your normal password.

You can now test the settings and if you have setup Email notifications correctly, click the ‘Submit’ button

![](http://www.ombi.io/img/wiki/image033.png)

# Notifications:  Pushbullet

![](http://www.ombi.io/img/wiki/image034.png)

**Please note. Before setting up Pushbullet Notifications, must have a valid Pushbullet account. (It's Free)

## Enabled

Click this to enable Pushbullet notifications

Access Token

Enter the access token from your Pushbullet account (Pushbullet instructions below)

Pushbullet Account Steps

1.    Click on settings, click on account and scroll down to Access Tokens. Click on create Access Token.

![](http://www.ombi.io/img/wiki/image035.png)

2.    Copy the Access Token and paste it into an open notepad file for easy access

![](http://www.ombi.io/img/wiki/image036.png)

3.    If you only have one device registered with Pushbullet or if you want to send push notifications to ALL registered devices, then copy and paste this access token to the access token box in Ombi. Proceed to Step 6

4.    If you want to send to specific devices only, in our example an iPhone, we need the Pushbullet Identification for that device. (You can go to https://docs.pushbullet.com/ to educate yourself on the Pushbullet API.) Open up a new browser tab and proceed to https://api.pushbullet.com/v2/devices. You will be prompted for a user name and password, enter your Access Token as both the User Name and Password. This is the API function to call for the list of all devices associated with your Pushbullet Account.

![](http://www.ombi.io/img/wiki/image037.png)

5.    After you enter in your access token as both the username and the password, it will return a list of devices both active and inactive associated with your account. Look for the device that you want to send the Pushbullet Notifications to and grab the string of characters and numbers to the right of the "iden:" tag. (In Photo 6, it is highlighted blue and underlined) You do not need the quotations "" just everything in between. Copy and paste this into an empty notepad and proceed to Step 6.

![](http://www.ombi.io/img/wiki/image038.png)

6.    If you are pushing to all devices or only have one device registered, leave the device Identification blank and only enter in your Access Token. If you are wanting to only push to certain devices, enter the Device Identification under "Device Identifier".

## Device Identifier

Enter the “Device Identifier” you created from Pushbullet

You can now test the settings and if you have setup Email notifications correctly, click the ‘Submit’ button

![](http://www.ombi.io/img/wiki/image039.png)
 
# Notifications:  Other

You also have the option to let Ombi send alerts and updates to several notification services
If you are using any of these services, the setup here should be straightforward

Just enable the notification you wish to use, enter your API Key and test

Once your test is successful, click the ‘Submit’ button to save the setup

# Ombi:  Newsletter Settings

![](http://www.ombi.io/img/wiki/image040.png)

Now that we skipped ahead and entered the email settings, we can configure the Newsletter Settings

## Enable Newsletter

Click this to enable the Newsletter feature **requires email setup in the Notifications area**

## Email addresses to send to

Use this field to add additional email addresses to send the Newsletter to that are not Ombi users

Once enabled, you can send a test email to the admin email and save your settings

# Ombi:  Mass Email

![](http://www.ombi.io/img/wiki/image041.png)

## Subject

Enter a subject for the email

## Body

Enter the email message you want to send to all users

You can also send the email as a test message to the admin email

# Ombi:  Logs

![](http://www.ombi.io/img/wiki/image042.png)

If you fill out bug reports on the Github page for Ombi, you will need to gather log information for your ticket
 
## Log Level

There are several types of logs you can select from here, but we recommend using the default level of ‘Error’ so it will be easier to grab logs for support

## Clear Logs

When you have issues, clearing the log and reproducing the error can make it easier to find the right error when submitting a ticket

Or, you may just want to clear out your logs occasionally for the sake of saving space on your drive

## Sorting and Searching

You can select the number of entries to show and even search for keywords in the logs
 
# Ombi:  Updates

![](http://www.ombi.io/img/wiki/image043.png)

## Status

The Status tab shows you the current version, the branch you are running and whether or not there is an update available

If you are ever asked to use the EAP branch for testing, you will need to select Early Access Preview in the Code Branch drop down menu

## Recent Changes

The Recent Changes tab shows a history of changes made to the Ombi releases
 
# Ombi:  Scheduled Jobs

![](http://www.ombi.io/img/wiki/image044.png)

## Job Last Run table

This table shows the last time each job has run and also allows you to run the job manually by hitting the refresh icon to the right
 
## Scheduler Settings

The cachers for each program are set to run every 60 minutes

This process searches your programs for files to keep the request system up to date

If an item is set to 0, it is likely you did not setup that program in Ombi and doesn’t need to be change

## User Request Limit (hours)

You can edit the time that the request limit resets for users

## Recently Added Email (CRON)

This is a CRON Expression that will determine the frequency and the time that the newsletter is sent

For more information on setting up a CRON Expression, [visit this link.](http://www.cronmaker.com)
 
# Ombi:  Request Fault Queue

When there is an error either adding a request, OR sending a request to a third party client e.g. Sonarr/Radarr/CP then we will put it into this queue and keep trying. So, if the error is that Sonarr is down when we try and send that media to it, it will add it to the queue and keep retrying until Sonarr is back up and we get a successful result. 

# Ombi:  User Management

You can get to the user management from either the button on the top of the screen or from the Authentication screen in the Admin Settings area

The first time you enter User Management it will take a few seconds to load your current users

![](http://www.ombi.io/img/wiki/image045.png)

## User, Password and Email address

You can manually enter a user to give them access to the Ombi request page

## Permissions

You can custom set permissions when you manually add users in this section

## Add

Click this button to add the new user manually

## Settings

The settings button takes you to the User Management Settings in the Admin Settings area

![](http://www.ombi.io/img/wiki/image046.png)

# Details/Edit

## Modify Permissions

You can customize the permission of each user here by placing a check in the circle for the access you wish to grant to each user

## Modify Features

You can customize the features available to each user here by placing a check in the circle for the feature you wish to be available to each user

![](http://www.ombi.io/img/wiki/image047.png)

Once you have selected the permissions and features, you can update the users permissions

Now your user permissions are setup

![](http://www.ombi.io/img/wiki/image048.png)