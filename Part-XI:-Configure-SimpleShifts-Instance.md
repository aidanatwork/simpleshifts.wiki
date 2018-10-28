We’re almost ready to run the app on your server, but first we have to configure the "instance.js" file on your machine. This file contains all the info for logging into your SendGrid account as well as your mLab database.
1. Enter: `cd simpleshifts/config `
1. Enter `cp instance.js.template instance.js  `
1. Enter `  vi instance.js `
1. Enter the database username, password and connection URI for the mLab database you created earlier. Note that for the connection URI, you only need to enter the part after the "@" symbol.
1. Enter the domain name for your SimpleShifts instance. Don’t include the protocol. Example:   **yourdomain.com **
1. Next we’ll add config details for your email service. This guide assumes a SendGrid email setup, as discussed earlier. In the fields under 'emailservice', enter 'SendGrid' for "service", and your SendGrid username and password for "user" and "pass". For "fromname", enter whatever name you want to use for your calendar application within your organization, such as 'MyPracticeName Calendar'
1. Now we need to enter some info related to the secure certificate you created earlier with Certbot. Save and close instance.js, or open another Terminal window and ssh into your server again from that window.
1. Enter: `sudo cd /etc/letsencrypt/live ` (You might have to give your current user permissions to this folder. If you are getting permission errors, use the same command from step 22, but use the path `etc/letsencrypt/live` instead of the original path in that command.)
1. Now let’s go back to your instance.js file on your server for SimpleShifts. Open it with your preferred editor.
Under **options**, for **key** enter (substituting your domain for "yourdomain.com"): `/etc/letsencrypt/live/yourdomain.com/privkey.pem`, and for **cert** enter `/etc/letsencrypt/live/yourdomain.com/cert.pem`.
1. Enter your secret key for running the HTTPS server for **secret**. This can be any string that you aren’t using elsewhere as a username or password. For **title**, enter the name of your practice as you want it to appear in the main header at the top of each page on your SimpleShifts site.
1. Save and quit your editor

[Move on to Part XII...](https://github.com/aidanatwork/simpleshifts/wiki/Part-XII:-Run-and-Setup-PM2)