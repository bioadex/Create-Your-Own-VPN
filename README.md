# Create-Your-Own-VPN
Using RapsberryPi with Talescale or Wireguard You can create your own VPN so that you can access your HomeServer or Network Around the World. 

Because You cannot Trust Commerical VPN 100% Having Your Own VPN is More Secure and Reliable.  

Requirements needed to setup VPN 

Globaly accessible IP address
   1. A router that supports Port forwarding
   2. Raspberry Pi 3 or newer
   3. microUSB (RPi 3) or USB-C (RPi 4) power supply
   4. microSD card (8GB or bigger, at least Class 4)
   5. Ethernet cable
   6. microSD USB card reader
(optional) microHDMI (RPi 4) or HDMI (RPi 3) to HDMI cable

Step 1: 
download Rapsberrypi OS from here: https://downloads.raspberrypi.com/imager/imager_latest_amd64.AppImage 

Step 2: 
download balenaEtcher: https://www.balena.io/etcher/
this will enable you to convert the download Rapsberrypi OS into ISO so that i can boot up 

Step 3:
Writing the OS image to the SD-CARD 
you can now insert the microSD card into your computer. Then, launch Etcher, choose the Raspberry Pi OS image that you downloaded, select your microSD card and click "Flash".

After the flashing is done before you bootup the SD-CARD 

you'll see a new volume in "This PC" menu called "boot". Go to that volume, create a new text file and call it "ssh" – be careful, it's not "ssh.txt", it's "ssh". 

Step 4:
Booting Up 
Eject the SD-CARD from your computer then put it in your RaspberryPi Plug in your LAN cable into the Rapsberrypi then into your Router then Power cable of RaspberryPi 
Finally USB-C cable into the monitor incase you want to set it up with Monitor for me this is best case or better you ssh into the RapsberryPi then Keyboard at this point.

Step 5: 
Logging into the RapsberryPi System 
follow the instruction on the Monitor 

Step 6:
Changing the default Password of the RapsberryPI for better security 
on the RapsberryPI screen 
passwd     # change password
type current password: raspberry     # usually default password
type new password
press Enter 
type new password again for confirmation 
press Enter 

Step 7:
Setting up UPDATES
sudo apt update && sudo apt upgrade
after update and upgrade is complete 

sudo reboot to reboot the RapsberryPi 

Step 8:
installing piVPN 
curl -L https://install.pivpn.io | bash
press Enter 
follow instruction on the screen 
Choose WireGuard when you get there leave everything else default 
DNS provider choose :  CloudFlare

Step 9: 
After installation is complete in Step 8 reboot the RapsberryPi again
Add client that need to connect to piVPN 
pivpn -a
Enter the name 
Press Enter 

Step 10: 
Port Forwarding Rule   # this depend on your ISP router 

Login to your Router then look for Port Forwarding 
Device: Raspberry Pi's hostname or IP
Protocol: UDP
Port range: 51820-51820
Outgoing port: 51820
Permit Internet access: yes

Step 11:
Installing Wireguard VPN or Tailscale  same procedure 

on your mobile phone either Android or IOS go to google play store or apple store 
search for Wireguard or Tailscale download it 
here we will use Wireguard download it 
on your Phone 

Step 12: 
Click on the + sign(Add a tunnel) then click create from QR code  
Before scan the QR code do this 
pivpn -qr    # this will list client on your pivpn choose the client if you create your phone as client 1 

select 1 then the QR code will be generated then scan the QR with your phone 

Step 13: 
Before you Turn ON VPN make sure you are on different network from the RapsberryPI 
in this case you can use your Mobile Network is ON then click VPN on 

Step 14: 
go back to RapsberryPI
pivpn -d    # for debug 

then follow the instruction on the screen. after this reboot the RapsberryPI this will enable you to connect to outside world from your VPN 

Step 15: 
Connect from Windows Machine into VPN 
download wireguard or tailscale windows client from the internet 

after download it, install the WireGuard or Tailscale 
after installation 
use WINSCP or Filezilla to copy the conf file into the window machine 
click on Import file on the Wireguard or Tailscale 
locate where you copy the confi file then click it 

Final Step:
To test if windows client works disconnect from the wireless network then connect your windows machine to your Phone 

then Click the Wireguard to Turn it ON 

Final Point here 

Useful site 
www.whoer.net      # to check if your ip is behind a proxy   if you see Proxy NO then you are good. 
www.whatismyipaddress.com    # check your ip address if it change 
https://www.youtube.com/watch?v=Q4zlrc0F4NU&t=197s
https://www.youtube.com/watch?v=rtUl7BfCNMY&t=135s
https://notthebe.ee/blog/set-up-your-own-vpn-on-raspberry-pi/#template

IF you want to know which client is connect to the VPN 

pivpn -c    # list client that are connect 

pivpn -bk   # backup configuration for later use 














