Now we’re going to install nginx, a popular web server (you could also use another web server like Apache, but this guide assumes you are using nginx for your web server)
1. Enter  `sudo apt-get update`
1. Enter   `sudo apt-get install nginx`
1. You might see this prompt:   "After this operation, some number kB of additional disk space will be used.  Do you want to continue? [Y/n]"
1. Enter `Y` and hit enter
1. You might have seen the output "WARN: / is group writable!" To keep this warning from recurring in the future, we’re going to change the permissions on the box a bit.
1. Enter   `chmod 755 /  1.` [Aidan note to self, check if period should be removed]
1. This just ensures that only the root user has write permissions to the root folder ("/")
1. Now that you’ve installed nginx it should have automatically started and be running. You can test this by entering: `systemctl status nginx  1`. [Aidan note to self, check if period should be removed]
1. As long as "Active: active (running)" is visible in the output message, you’re in good shape.
You can also test that nginx is running by navigating to your IP address in a browser. You should see a page that says "Welcome to nginx!"

[Next: Move on to Part VI...](https://github.com/aidanatwork/simpleshifts/wiki/Part-VI:-Connect-Domain-Name)