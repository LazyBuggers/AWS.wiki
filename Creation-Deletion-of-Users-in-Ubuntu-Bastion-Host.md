
## Creation/Deletion of Users in Ubuntu Bastion Host 
1. Logon to Bastion Host – XX.XX.XX.XX with Ubuntu account using Putty

2. Create new user using below command 
    ### sudo adduser newuser 
    e.g. sudo adduser venkat-boppana

3. Switch to new user 
    #### sudo su - newuser
    e.g. sudo su - venkat-boppana

4. Create .ssh Directory in newuser home directory  mkdir .ssh

5. Change the permissions of .ssh directory files   chmod 700 .ssh

6. Create new file by name “authorized_keys"   touch .ssh/authorized_keys

7. Change the permissions of "authorized_keys"  chmod 600 .ssh/authorized_keys

8. Change Directory to .ssh and generate public/private rsa key pair with passphrase
   #### ssh-keygen -t rsa -N "Venkat@b2020"
   Enter file in which to save the key (/home/user/.ssh/id_rsa): <leave blank> & press enter

9. Copy the content of .ssh/id_rsa file or download load it and save it as user.pem to the PC with Putty installed

10. Using Putty key gen, import the user.pem, retrieve and save the private & public keys

11. Copy the Public Key content to .ssh/authorized_keys file and save the changes

12. Share the Private Key with user for login to Bastion Host

### To remove the user from Ubuntu Host
#### sudo userdel -r olduser
