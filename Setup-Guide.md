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
# Part II: Set Up Email Platform
SendGrid is the email platform you’ll use for password reset emails for your SimpleShifts instance.
1. Go to sendgrid.com
1. Click "Sign Up"
1. Click "Try for Free". The free account limits you to 100 emails/day, so if you anticipate a higher volume of emails based on the size of your organization, choose one of the paid plans instead (you can use other email platforms with SimpleShifts, but the documentation assumes SendGrid).
1. Click on the account name in the upper left corner of the UI
1. Click on Account Details
1. Change the Time Zone field to your time zone (Click Edit, then Click Save)
1. Click Settings in the left navigation panel
That’s all for now, we’ll come back to your SendGrid account later
# Part III: Set Up Hosting
Set up a DigitalOcean droplet for hosting your instance of SimpleShifts (you can select another hosting provider, but the documentation assumes DigitalOcean)
1. Go to digitalocean.com
1. Click Sign Up
1. Enter your email address and a password for the account
1. Click Create Droplet, from the Dashboard
1. Click "One-click apps"
1. Click "NodeJS 6.12.3" on 16.04
1. Scroll down and then under "Standard Droplets", select the 1GB plan. This should be sufficient unless you plan on hosting other applications alongside SimpleShifts. DigitalOcean indicates prices in two ways, "/mo" and also ".007/hr". /mo is actually the maximum that you would be paying per month. Once you take your site live, since your VM will be up constantly to keep SimpleShifts running, you should expect to pay the maximum every month.
1. Skip the block storage option
1. Click on the datacenter region option closest to where your physician practice operates.
1. Under "Select additional options", you don’t need to pick any of these to get SimpleShifts up and running, but you might find "Monitoring" helpful. Read more about this options on DigitalOcean’s website.
    1. Click on "New SSH Key". It’s technically possible to create your droplet first and add SSH keys later, but it’s much more difficult. For that reason you would be wise to get this out of the way now.
    1. You need to generate this SSH key on the same computer that you plan to manage the droplet from. The instructions here are for a Mac system; a different process is required to generate an SSH key on a Windows or Unix machine.
    1. Follow the instructions in this article to generate your SSH key
    1. Enter cd ~/.ssh (on Mac) to go to your SSH key directory
    1. Enter cat id_rsa.pub (WARNING: Do not copy your private key (filename id_rsa), this should never be shared)
    1. Copy the Terminal output, making sure not to copy any prompt lines before and after
    1. Paste your public key into the "SSH key content" field in the New SSH Key modal panel on Digital Ocean
    1. Enter a name for the computer you  will be using for accessing your Digital Ocean hosting account, in the Name field
    1. Leave the "How many Droplets?" option set at 1 Droplet
    1. Enter a memorable hostname for your Droplet, or just stick with the default
    1. You’ll see a progress bar like this one as DO sets up your droplet
    1. Once it’s complete, it will look like this (IP and droplet name obscured since this is a live instance
    1. Hover over the IP address for your new droplet, and you can copy it to your clipboard with a click

