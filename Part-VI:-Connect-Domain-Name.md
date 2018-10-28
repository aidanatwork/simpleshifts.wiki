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

[Next: Move on to Part VII...](https://github.com/aidanatwork/simpleshifts/wiki/Part-VII:-Configure-Encryption-for-HTTPS)