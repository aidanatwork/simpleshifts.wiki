Now we’re going to set up Let’s Encrypt, so we can serve your instance of SimpleShifts using https.
1. Open Terminal, and enter `ssh `, then the username you created earlier for your droplet, then `@`, and then your droplet’s IP
1. Once you've logged in, begin by installing Certbot on your server:
1. 1. Enter   `sudo add-apt-repository ppa:certbot/certbot `
1. 1. Hit Enter to continue
1. 1. Update the package by entering `  sudo apt-get update `
1. 1. Install Certbot’s Nginx package by entering `  sudo apt-get install python-certbot-nginx `
1. 1. You might get a prompt letting you know how much additional disk space will be used, and asking if you want to continue. If so, enter `Y`

[Move on to Part VIII](https://github.com/aidanatwork/simpleshifts/wiki/Part-VIII:-Configure-Nginx)