Now we’ll update the Nginx default config file. 
1. Enter   `sudo vi /etc/nginx/sites-available/default  `
(Or substitute vi with nano or your preferred text editor)
1. In the `server {` block, go to the line that starts with `server_name _`
1. Replace the `_` after `server_name` with your domain name and www alias. It should read:   `server_name yourdomain.com www.yourdomain.com  `
1. Save the file and quit your editor
1. Check that you didn’t make any typos by entering:   `sudo nginx -t `
1. Reload Nginx to load the new config. Enter:   `sudo systemctl reload nginx  `
1. We also want to make sure the firewall on your server will permit HTTPS traffic. To do this, enter:   `sudo ufw allow 'Nginx Full' `  

[Move on to Part IX](https://github.com/aidanatwork/simpleshifts/wiki/Part-IX:-Get-SSL-Certificates)