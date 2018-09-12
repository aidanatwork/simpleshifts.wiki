This page walks you through each step to set up a typical installation of SimpleShifts at your organization. Keep in mind that you might need to follow a slightly different process if your system architecture is different.

# Part I: Set up DB
1. Create an mLab account for your mongoDB database
1. Go to your email to verify
1. Click on the Create New button for MongoDB deployments
1. Select AWS for Cloud Provider (you can select another provider, but the documentation assumes AWS)
1. For plan type choose Sandbox. We recommend creating both a free Sandbox plan to serve as a development DB and a paid plan to serve as your Production DB. The "Shared" paid plan should be sufficient for most small practices.
1. Click on the DB you just created in the "Deployments" column
1. Copy the connection URI that shows under "To connect using a driver via the standard MongoDB URI". When you enter this into your SimpleShifts configuration later, you only need the part after the "@" symbol
1. Click "Add Collection"
1. For collection name, enter "contentDB". You’ll be creating the following collections:
    * contentDB
    * empDB
    * shiftDB
    * userDB
1. Click "Users"
1. Click "Add database user"
1. Enter a database username and password for the new user. This login is for your instance of the application to use, not for a member of your organization. Save this info to enter into your application later.
# Part II: Set Up SendGrid
SendGrid is the email platform you’ll use for password reset emails for your SimpleShifts instance.
1. Go to sendgrid.com
1. Click "Sign Up"
1. Click "Try for Free". The free account limits you to 100 emails/day, so if you anticipate a higher volume of emails based on the size of your organization, choose one of the paid plans instead (you can use other email platforms with SimpleShifts, but the documentation assumes SendGrid).
1. Click on the account name in the upper left corner of the UI
1. Click on Account Details
1. Change the Time Zone field to your time zone (Click Edit, then Click Save)
1. Click Settings in the left navigation panel
1. That’s all for now, we’ll come back to your SendGrid account later
