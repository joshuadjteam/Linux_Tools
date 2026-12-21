# LinTools

Welcome to LinTools! Used for devices running, WSL, Ubuntu, Edubuntu, ZorinOS, elementaryOS, Debain, RasberryOS, Linux Terminal, and Linux Server Terminal

# apps to open via bash

Android studio - cd /usr/adb/android-studio/bin && ./studio.sh

FireFox - firefox

Code - code


# Remains of old code 

ifconfig

echo Installation Completed

echo use the IP address shown above and rdp to port 3389 or 3390

echo please read the continuing to auto-enable xrdp

echo some packages are not installed... look at the WSL_Lynix.txt file to do a complete install



STOP COPYING FROM HERE (THIS IS IMPORTIANT)

Finish the setup in Android Studio

When your in Android Studio, Click the setting icon and choose "Create Desktop Entry" and choose "create the entry for all users ((requires superuser privillages))

# Wrap Up

Reboot your PC by going to Terminal

reboot

# XRDP Setup

In here we have to start xfce4 when the pc starts... to do so go to your ubuntu terminal and type

sudo nano /etc/xrdp/startwm.sh

**copy the last 4 codes in to the startwm.sh file***

test -x /etc/X11/Xsession && exec /etc/X11/Xsession

exec /bin/sh /etc/X11/Xsession

#test -x /etc/X11/Xsession && exec /etc/X11/Xsession

#exec /bin/sh /etc/X11/Xsession

startxfce4

and it should look like

![Screenshot 2024-11-09 125340](https://github.com/user-attachments/assets/438363ee-3705-4f56-8a68-c57c17261337)

Then exit by pressing (esc) and then (:q) (enter)

startxfce4

sudo systemctl restart xrdp



# TRY VISUAL STUDIO CODE
Now open a new terminal of ubuntu and type type

code

When prompted enter (Y)


# RDP Test

ifconfig

this is what it should look like

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500

        inet 172.26.203.xxx  netmask 255.255.240.0  broadcast 172.26.207.255
        
        inet6 fe80::215:5dff:fe41:16b7  prefixlen 64  scopeid 0x20<link>![image_2024-11-09_125443717](https://github.com/user-attachments/assets/f9bdafb7-537e-4b9e-8d31-bd546b32c360)


        
        ether 00:15:5d:41:16:b7  txqueuelen 1000  (Ethernet)
        
        RX packets 80062  bytes 131540988 (131.5 MB)
        
        RX errors 0  dropped 0  overruns 0  frame 0
        
        TX packets 8367  bytes 891242 (891.2 KB)
        
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536

        inet 127.0.0.1  netmask 255.0.0.0
        
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        
        loop  txqueuelen 1000  (Local Loopback)
        
        RX packets 1154  bytes 138610 (138.6 KB)
        
        RX errors 0  dropped 0  overruns 0  frame 0
        
        TX packets 1154  bytes 138610 (138.6 KB)
        
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

Now on mstsc type 
iP (use eth0 on linux) - 172.26.203.xxx:xxxx
The port could be 3389,3390, or no port
Username - Not Specified (blank)

Logins

root - *password from line 109* - Xfce4

*unixusername* - *unixpasswd* - Xfce4
________WRAP UP______________________
back in mstsc choose the show options & Connections Settings

Choose Save as and save it in the Lynixity Folder!

___OPTIONAL - RDP FROM ANYWHERE WITH GOOGLE RDP____

So this is optional but IF you need the computer for anywhere or its a server... We need to (optionally) make it usable

1. Goto https://remotedesktop.google.com/access/ on the host (if the host is a server, continue on client)
2. Select "Setup via SSH"
3. Select "Begin"
4. Skip the download
5. Choose Debain linux and copy the command

Enter this on your cmd

wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb

sudo apt install ./chrome-remote-desktop_current_amd64.deb -y

sudo apt install -f
