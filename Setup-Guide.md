This page walks you through each step to set up a typical installation of SimpleShifts at your organization. Keep in mind that you might need to follow a slightly different process if your system architecture is different.
 
# Part I: Set Up the Database 
1. Create an mLab account for your mongoDB database
1. Go to your email to verify
1. Click the **Create New** button for MongoDB deployments
1. Select AWS for Cloud Provider (you can select another provider, but the documentation assumes AWS)
1. For plan type choose Sandbox. We recommend creating both a free Sandbox plan to serve as a development DB and a paid plan to serve as your Production DB. The "Shared" paid plan should be sufficient for most small practices.
1. Click on the DB you just created in the "Deployments" column
1. Copy the connection URI that shows under "To connect using a driver via the standard MongoDB URI". When you enter this into your SimpleShifts configuration later, you only need the part after the "@" symbol
1. Click **Add Collection**
1. For collection name, enter "contentDB". You’ll be creating the following collections:
    * contentDB
    * empDB
    * shiftDB
    * userDB
1. Click **Users**
1. Click **Add database user**
1. Enter a database username and password for the new user. This login is for your instance of the application to use, not for a member of your organization. Save this info to enter into your application later.
# Part II: Set Up Email Platform
SendGrid is the email platform you’ll use for password reset emails for your SimpleShifts instance.
1. Go to sendgrid.com
1. Click **Sign Up**
1. Click **Try for Free**. The free account limits you to 100 emails/day, so if you anticipate a higher volume of emails based on the size of your organization, choose one of the paid plans instead (you can use other email platforms with SimpleShifts, but the documentation assumes SendGrid).
1. Click the account name in the upper left corner of the UI
1. Click **Account Details**
1. Change the Time Zone field to your time zone (Click **Edit**, then Click **Save**)
1. Click **Settings** in the left navigation panel
That’s all for now, we’ll come back to your SendGrid account later
# Part III: Set Up Hosting
Set up a DigitalOcean droplet for hosting your instance of SimpleShifts (you can select another hosting provider, but the documentation assumes DigitalOcean)
1. Go to digitalocean.com
1. Click **Sign Up**
1. Enter your email address and a password for the account
1. Click **Create Droplet**, from the Dashboard
1. Click **One-click apps**
1. Click **NodeJS 6.12.3** on 16.04
1. Scroll down and then under **Standard Droplets**, select the 1GB plan. This should be sufficient unless you plan on hosting other applications alongside SimpleShifts. DigitalOcean indicates prices in two ways, "/mo" and also ".007/hr". "/mo" is actually the maximum that you would be paying per month. Once you take your site live, since your VM will be up constantly to keep SimpleShifts running, you should expect to pay the maximum every month.
1. Skip the block storage option
1. Click the datacenter region option closest to where your physician practice operates.
1. Under **Select additional options**, you don’t need to pick any of these to get SimpleShifts up and running, but you might find **Monitoring** helpful. You can read more about this option on DigitalOcean’s website.
1. Click on **New SSH Key**. It’s technically possible to create your droplet first and add SSH keys later, but it’s much more difficult. For that reason you would be wise to get this out of the way now.
    1. You need to generate this SSH key on the same computer that you plan to manage the droplet from. The instructions here are for a Mac system; a different process is required to generate an SSH key on a Windows or Unix machine.
    1. Follow the instructions in this article to generate your SSH key
    1. Enter `cd ~/.ssh` to go to your SSH key directory
    1. Enter `cat id_rsa.pub` (WARNING: Do not copy your private key (the file named `id_rsa`), this should never be shared)
    1. Copy the Terminal output, making sure not to copy any prompt lines before and after
    1. Paste your public key into the **SSH key content** field in the New SSH Key modal panel on Digital Ocean
    1. Enter a name for the computer you  will be using for accessing your Digital Ocean hosting account, in the Name field
    1. Leave the **How many Droplets?** option set at 1 Droplet
    1. Enter a memorable hostname for your Droplet, or just stick with the default
    1. You’ll see a progress bar like this one as DO sets up your droplet
    1. Once it’s complete, it will look like this (IP and droplet name obscured since this is a live instance
    1. Hover over the IP address for your new droplet, and you can copy it to your clipboard with a click
# Part IV: Configure Sudo User
Switch back to Terminal. Now that we’ve created our droplet, we’ll want to create a new sudo user. First we’ll log into the droplet as the root user, but as soon as we have another user available we want to use that instead. In most cases it's not a good idea to use the root user; this is one of the exceptions.
1. Enter `ssh root@` followed by the IP address for your droplet
1. You’ll see a message "The authenticity of host 'your IP' can’t be established" followed by the ECDSA key fingerprint and "Are you sure you want to continue connecting (yes/no)?". This isn’t anything to worry about since it’s your first time logging in, so type `yes` and then enter. You’ll see a message "Warning: Permanently added 'your IP' (ECDSA) to the list of known hosts."
1. You might then see "Authentication failed." This is ok, just try the ssh command with root again
1. If you established a passphrase for your SSH Key, you’ll see a prompt requesting it now. Enter your passphrase.
1. Decide on a username for the sudo user you’re going to create, then enter `adduser` a space and then your new username. You'll see the message "Enter new UNIX password".
1. Enter a strong password for your new user.
1. The system will then ask for further information about the user. You can enter this info if you want, but it isn't necessary. Hit enter after each info request. Then it will ask "Is the information correct? [Y/n]
1. Enter `Y`
1. Add the user to the "sudo" group using the usermod command, replacing "username" with your desired username:   
    ```shell_session
    usermod -aG sudo username
1. Now we need to copy over your public key to the directory for this new user, so you can SSH into your box with this user instead of root 
1. Refer to [these instructions](https://www.digitalocean.com/community/questions/secure-ubuntu-server-for-non-root-user-using-only-ssh-keys?answer=22286) to set up an .ssh folder for your new user 
1. Enter the following, replacing "username" with your username: 
    ```shell_session
    cd /home/username/
1. Enter: 
     ```shell_session
    mkdir .ssh
1. Enter the following, replacing "username" with your username: 
    ```shell_session
    cp /root/.ssh/authorized_keys /home/username/.ssh/ 
1. Enter the following, replacing "username" with your username: 
    ```shell_session
    chown username:username /home/username/.ssh
1. Enter the following, replacing "username" with your username: 
    ```shell_session
    chown username:username /home/username/.ssh/authorized_keys
1. Enter the following, replacing "username" with your username:     
    ```shell_session
    chmod 700 /home/**username**/.ssh/ 
1. Enter   the following, replacing "username" with your username:
    ```shell_session
    chmod 600 /home/**username**/.ssh/authorized_keys 
1. Enter `exit` to logout. Now you’ll login with your new user, instead of as root.
1. Enter   the following, replacing "username" with your username:
    ```shell_session
    ssh username@yourIP
# Part V: Install Nginx
Now we’re going to install nginx, a popular web server (you could also use another web server like Apache, but this guide assumes you are using nginx for your web server)
1. Enter:     
    ```shell_session
    sudo apt-get update
1. Enter   
    ```shell_session
    sudo apt-get install nginx
1. You might see this prompt:   "After this operation, some number kB of additional disk space will be used.  Do you want to continue? [Y/n]"
1. Enter `Y`
1. You might have seen the output "WARN: / is group writable!" To keep this warning from recurring in the future, we’re going to change the permissions on the box a bit.
1. Enter: 
    ```shell_session
      chmod 755 /  1
1. This just ensures that only the root user has write permissions to the root folder ("/")
1. Now that you’ve installed nginx it should have automatically started and be running. You can test this by entering: 
    ```shell_session
    systemctl status nginx  1
1. As long as "Active: active (running)" is visible in the output message, you’re in good shape.
You can also test that nginx is running by navigating to your IP address in a browser. You should see a page that says "Welcome to nginx!"
# Part VI: Connect Domain Name
Next we’re going to connect a domain name to this IP. Although you don’t have to manage your DNS with Digital Ocean to use SimpleShifts, you might prefer to do so for convenience. If so, use the following steps:
1. Go to the control panel for your domain name provider, and point the nameservers for your domain to the following: 
    * ns1.digitalocean.com
    * ns2.digitalocean.com
    * ns3.digitalocean.com 
1. Now log into the Digital Ocean web-based control panel (do not use ssh)
1. Click on **Networking** in the top menu
1. You should see the message "Looks like there are no domains here."
1. Enter your domain in the **Enter domain** field and click **Add Domain**
1. Under **Hostname**, enter `@`
1. Put focus on the **Will Direct To** field, and select the Droplet that you created in previous steps
1. Now we need to enter a value for TTL, which stands for Time To Live. This is how long content you serve for your site is cached by your site visitors. For now we want a very low TTL, since we’ll be developing and want to see our changes live very quickly. I’d suggest 60 for one minute. Once your instance of SimpleShifts is up and running, you might want a longer cache time, say 3600. 
1. Click **Create Record**
1. Next we’re going to create a CNAME record, which is an alias. We’re putting this in so "www." plus your hostname also directs to your new site. Under **Create new record**, click CNAME
1. Enter `www.` under **Hostname**
1. Enter `@` under **Is an alias of**
1. Enter `60` under TTL. After you finish setup you might want to increase this to 3600 or higher.
1. Click **Create Record**
# Part VII: Configure Encryption for HTTPS
Now we’re going to set up Let’s Encrypt, so we can serve your instance of SimpleShifts using https.
1. Open Terminal, and enter `ssh `, then the username you created earlier for your droplet, then `@`, and then your droplet’s IP
1. Once you've logged in, begin by installing Certbot on your server:
1. 1. Enter   `sudo add-apt-repository ppa:certbot/certbot `
1. 1. Hit **Enter** to continue
1. 1. Update the package by entering `  sudo apt-get update `
1. 1. Install Certbot’s Nginx package by entering `  sudo apt-get install python-certbot-nginx `
1. 1. You might get a prompt letting you know how much additional disk space will be used, and asking if you want to continue. If so, enter `Y`
# Part VIII: Configure Nginx
Now we’ll update the Nginx default config file. 
1. Enter:   
    ```shell_session
    sudo vi /etc/nginx/sites-available/default  
(Or substitute vi with nano or your preferred text editor)
1. In the `server {` block, go to the line that starts with `server_name _`
1. Replace the `_` after `server_name` with your domain name and www alias. It should read (substituting yourdomain.com with your actual domain name):   
    ```nginx
    server_name yourdomain.com www.yourdomain.com  `
1. Save the file and quit your editor
1. Check that you didn’t make any typos by entering:   `sudo nginx -t `
1. Reload Nginx to load the new config. Enter:   `sudo systemctl reload nginx  `
1. We also want to make sure the firewall on your server will permit HTTPS traffic. To do this, enter:   `sudo ufw allow 'Nginx Full' `  
# Part IX: Get SSL Certificates
Now we want to obtain SSL certificates using Certbot for your server. 
1. Enter the following (substituting yourdomain.com with your actual domain name):   
    ```shell_session
    sudo cerbot --nginx -d yourdomain.com -d www.yourdomain.com
1. Enter an email address to get notices about certificate renewal, then press Enter
1. To agree to the terms of service, Enter `A`
1. You might be asked if you want to share your email address with the Electronic Frontier Foundation. Enter `Y` or `N`, either way you can proceed with your installation.
1. You’ll be asked whether you want HTTP traffic to redirect to HTTPS. I prefer accepting this option, so if users of your SimpleShifts instance forget to add "https://"  to the URL, they can still access your site. But enter `1` or `2` for whichever option you prefer.
1. Certbot should configure your new certificate to auto-renew every 90 days, but to check that auto-renewal is correctly configured enter: `  sudo certbot renew --dry-run`   If you don’t see any errors you are in good shape.
# Part X: Pull Code from Github
Now we need to download the SimpleShifts code from Github to your server. 
1. Enter `git clone https://github.com/aidanatwork/simpleshifts `
1. Make the non-root user you are currently using the owner of the new folder for SimpleShifts you’ve just created, by entering the following (substituting your username for "yourusername"): 
    ```shell_session
      sudo chown -R yourusername:yourusername /home/yourusername/simpleshifts
1. Now you need to install all the node dependencies for SimpleShifts. Enter `npm install`.
# Part XI: Configure SimpleShifts Instance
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
Under **options**, for **key** enter (substituting your domain for yourdomain.com) `/etc/letsencrypt/live/yourdomain.com/privkey.pem`, and for **cert** enter (substituting your domain for yourdomain.com) `/etc/letsencrypt/live/yourdomain.com/cert.pem`.
1. Enter your secret key for running the HTTPS server for **secret**. This can be any string that you aren’t using elsewhere as a username or password. For **title**, enter the name of your practice as you want it to appear in the main header at the top of each page on your SimpleShifts site.
1. Save and quit your editor
# Part XII: Run and Setup PM2
Your app should be ready to run now. To test this out, open another Terminal window and ssh into your Digital Ocean box from it. Then go to the top directory of your SimpleShifts site and enter:  `curl https://localhost:8443`.  If all is well you should get the HTML code of the index page of SimpleShifts output in the terminal. Your app is now successfully running, but we still have some work to do. We need to set up an application, called PM2, on your server that will keep SimpleShifts running continuously, even when you’re not logged into the server.
1. To install PM2 globally, enter   `sudo npm install -g pm2 `
1. Now let’s start up SimpleShifts using PM2. Enter `sudo pm2 start server.js --name simpleshifts  `. This adds your SimpleShifts app to PM2’s managed processes. We still need to take some additional action though to ensure that the app gets restarted by PM2 when the server boots or reboots.
1. Enter   `sudo pm2 startup systemd` 
1. We're going to edit your Nginx configuration to set up a reverse proxy server, so external requests to your server can bring up your app, instead of just local requests. Enter `sudo vi /etc/nginx/sites-available/default `.
1. Go to the block starting with "location /" within the file, and replace the contents of the block so it looks like the following:    

    ```nginx
      location / {   
        proxy_pass https://localhost:8443;   
        proxy_http_version 1.1;   
        proxy_set_header Upgrade $http_upgrade;   
        proxy_set_header Connection 'upgrade';   
        proxy_set_header Host $host;   
        proxy_cache_bypass $http_upgrade;   
      } 

1. To test for typos in the configuration you’ve added, enter `  sudo nginx -t `
1. Now restart Nginx: `  sudo systemctl restart nginx `
1. Test out your configuration by accessing your app via its domain in a browser. You should see the SimpleShifts calendar view appear.
# Part XIII: Prep Site for Users
Now your SimpleShifts instance is up and running! You’ll just want to create at least one app user, so either you or someone on your team can start entering in physicians and shifts. In the URL location bar, enter: https://**yourdomain.com**/signup 
1. Enter a username and password to create a new user. After doing so you’ll be logged in with that user right away, and get a success message from the system.
Now your installation is complete, and you can start adding in employees and shifts to the system!



