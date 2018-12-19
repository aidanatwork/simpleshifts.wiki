Now we need to download the SimpleShifts code from Github to your server. 
1. Enter `git clone https://github.com/aidanatwork/simpleshifts `
1. Make the non-root user you are currently using the owner of the new folder for SimpleShifts you’ve just created. Enter (substituting your username for "yourusername"): `  sudo chown -R yourusername:yourusername /home/yourusername/simpleshifts`.
1. Now you need to install all the node dependencies for SimpleShifts. Enter `npm install`.
1. Due to a known issue, you need to manually install one other dependency. Enter `npm install mongoose-diff-history`.

[Move on to Part XI...](https://github.com/aidanatwork/simpleshifts/wiki/Part-XI:-Configure-SimpleShifts-Instance)