Switch back to Terminal. Now that we’ve created our droplet, we’ll want to create a new sudo user. First we’ll log into the droplet as the root user, but as soon as we have another user available we want to use that instead. In most cases it's not a good idea to use the root user; this is one of the exceptions.
1. Enter `ssh root@` followed by the IP address for your droplet
1. You’ll see a message "The authenticity of host 'your IP' can’t be established" followed by the ECDSA key fingerprint and "Are you sure you want to continue connecting (yes/no)?". This isn’t anything to worry about since it’s your first time logging in, so type `yes` and then enter. You’ll see a message "Warning: Permanently added 'your IP' (ECDSA) to the list of known hosts."
1. You might then see "Authentication failed." This is ok, just try the ssh command with root again.
1. If you established a passphrase for your SSH Key, you’ll see a prompt requesting it now. Enter your passphrase.
1. Decide on a username for the sudo user you’re going to create, then enter `adduser`, a space, and then your new username. You'll see the message "Enter new UNIX password".
1. Enter a strong password for your new user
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
chmod 700 /home/**username**/.ssh/ `
1. Enter   `chmod 600 /home/**username**/.ssh/authorized_keys `
1. Enter `exit` to logout. Now you’ll login with your new user, instead of as root.
1. Enter   `ssh **username**@yourIP`

[Next: Move on to Part V...](https://github.com/aidanatwork/simpleshifts/wiki/Part-V:-Install-Nginx)