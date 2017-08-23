
## Connecting Windows Instances through Linux Bastion Host

1. Open Pageant and add Private SSH Key of Bastion Host
      
2. Connect to Bastion Host – xx.xx.xx.xx using Putty
 
3. Login with your user;  e.g. bastion

4. Right-click on current Putty session of Bastion Host and select “Change Settings”; “Putty Reconfiguration” window appears

5. Go to SSH  Tunnels; add targeted Windows instance IP-Address:3389 (e.g. 10.10.10.10:3389 ) in “Destination” field and add random port number (e.g. 3427) in “Source Port” field, click on Add button and then click on Apply button
 
6. Open Remote Desktop Connection (mstsc) and add “Localhost:Source port” in Computer field e.g. localhost:3427 and click on Connect button; Windows Security Window appears
 
7. Enter the credentials of the targeted Windows instance and click on OK button; RDP connection establishes