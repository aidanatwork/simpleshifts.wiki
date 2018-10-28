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

[Move on to Part XIII...](https://github.com/aidanatwork/simpleshifts/wiki/Part-XIII:-Prep-Site-for-Users)