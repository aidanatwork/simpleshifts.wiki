Now we want to obtain SSL certificates using Certbot for your server. 
1. Enter the following (substituting your domain for "yourdomain.com"):   `sudo cerbot --nginx -d yourdomain.com -d www.yourdomain.com`
1. Enter an email address to get notices about certificate renewal, then press Enter
1. To agree to the terms of service, enter `A`
1. You might be asked if you want to share your email address with the Electronic Frontier Foundation. Enter `Y` or `N`, either way you can proceed with your installation.
1. You’ll be asked whether you want HTTP traffic to redirect to HTTPS. I prefer accepting this option, so if users of your SimpleShifts instance forget to add "https://"  to the URL, they can still access your site. But enter `1` or `2` for whichever option you prefer.
1. Certbot should configure your new certificate to auto-renew every 90 days, but to check that auto-renewal is correctly configured enter: `  sudo certbot renew --dry-run`  . If you don’t see any errors you are in good shape.

[Move on to Part X...](https://github.com/aidanatwork/simpleshifts/wiki/Part-X:-Pull-Code-from-Github)