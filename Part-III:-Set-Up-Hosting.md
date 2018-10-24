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

[Next: Move on to Part IV...](https://github.com/aidanatwork/simpleshifts/wiki/Part-IV:-Configure-Sudo-User)