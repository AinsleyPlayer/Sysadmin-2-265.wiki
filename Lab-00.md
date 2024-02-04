Welcome to your new FW0 box, it's time to set it up.

We will start with cabling.

<img width="436" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/a9adeeaa-5a23-404e-a99d-f92db9bb7922">


After setting up your cabling, take a snapshot of your system just in case we need to revert to that later. 

-------------------------------------------------------------------------------------------------------

Next, you want to power on the box and configure it
It will take a minute or so for a timeout to occur when configuring interfaces.  It is waiting for a dhcp server that just does not exist.
We are not using VLANs
VMX0/em0 and VMX1/em1 are WAN and LAN respectively
Your WAN interface will be set to your assigned IP, while the LAN IP will be set to 10.0.5.2/24
Your WAN upstream gateway address is 10.0.17.2
We are not using IPv6 on WAN nor LAN
We are not using the firewall for DHCP on the LAN

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/d608ca9b-28d0-4622-ad46-2ea23899b0fa)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2b43de81-69c6-4cd5-b371-09eb71eb07ce)


Your set up should look something like this


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/611551d6-e733-421d-bc18-fd5e8236f5d8)



Enter 8 and ping google.com just to make sure everything is working


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/97d4e3c8-bced-4b08-a17e-dbd666d04ea8)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b612d20d-8661-411e-a8a4-23f2ced64406)


----------------------------------------------------------------------------------------------------------

We will now go into WKS-01 and cable, snapshot, and start it, and add a new local named administrator account, then log into that account. 

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/81a23b6d-6a28-4e1f-bc7c-e48928cf7357)


Set up your IPv4 as shown above


Next we are setting up FW wizard

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/73e0899c-dbe5-4222-83a1-63eccf08cc80)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/75df542d-7959-477a-b570-1afbcfca84b9)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/e54d5afa-aafe-4374-a42b-4dba048b547c)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/be9cc691-df23-4ed4-b963-655ff00166a1)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ebaaea68-0c2b-46ba-b215-337f35e167c0)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/f0130a40-cc98-43fc-b698-b302e1e771ca)


---------------------------------------------------------------------------------------------------------------


Your WKS01 should now be able to ping 10.0.5.2 and google.com


---------------------------------------------------------------------------------------------------------------

Cable and open up ad01

After you cable, you need to set up your password. 

After setting up your password, you need to use the command ‘sconfig’ to set up the network settings. 
After setting it up (view reference from other lab on github if needed), it should look like this.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/8eafa67f-a248-4148-b812-61459c6d80d2)


-------------------------------------------------------------------------------------------------------------

We will next install AD on Server Core via Powershell 

Run the command “powershell”  followed by installing AD Domain Services with the command “Install-Windows AD-Domain-Services -IncludeManagementTools



![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/078ad717-b6b9-4a40-b096-2431b3347b52)


This will take a while to do, just be patient

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/5a66287f-d7ec-4fd2-b21b-fcc887c4424b)



You next want to run the command “Install-ADDSForest -DomainName ainsley.local” to install Forest


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/d16fe8fa-fa98-44fb-82ba-adbd3904280d)


After that is complete, you should be able to see that you are the administrator


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/c26cfd90-dc0d-473b-b70c-d664c09c3394)


----------------------------------------------------------------------------------------------------

Next up is configuring MGMT01 - to cable this one we are changing the Network Adapter to LAN


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2e3d8d82-968e-43c2-b4eb-e5a7c8ef48b8)


After saving that, then boot it up.

Once it is up, you’ll need to put in a password.

After you put in a password, you’ll need to go into the command line and run the command “sconfig” and we want to make updates “manual” if they aren’t already. 


--------------------------------------------------------------------------------------------------

SOS we ran into a burning car fire. So, while trying to set up my mgmt01 box, I followed the usual instructions and set up and cabled everything correctly, everything prior also ran and functioned correctly, but while in the new box, I tried to go into sconfig and edit the network adapters, and every time I tried, I got this error message.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/a42a5a11-cead-4e4a-a262-83e6278256fb)


While looking into it, someone had suggested disabling and enabling ipv6 saying that could be the issue, and alas, it was not. I had been looking into this for a while now and trying to fix it, yet was unable to.so I asked Joe for help, and he fixed it.

Joe’s help:
“References I'm finding at first pass suggest IPv6 as well. 

However, there's another clue here --> Network Adapter has IP of 169.254.x.x = that's Microsoft's [APIPA](https://en.wikipedia.org/wiki/Link-local_address) IP.




![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/445f394d-150b-41d3-b48e-3d493d7b47f8)


169.254.X.X. = Clue! Very this indicates the network adapter is set to receive DHCP IP, however it is not getting DHCP service.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/03792fa5-77ac-4740-a2f1-3a051ed74213)


Via Server Manager: confirmed MGMT set to DHCP IP


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/0a4cdb27-c2bf-4e0d-b67f-5218ece7989c)



Via IPv4 Properties: double confirm; the network adapter is waiting for DHCP service which is not available. 



![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/f65c60cf-4b59-4b05-845f-460c084c61ba)



Gave a static IP w/ the usuals (went 5.55 for host IP cuz why not? You can change it to lab IP). Notice the Ethernet0 network adapter (highlighted top-left), indicates it is no longer on a "Unidentified network" as previously.



![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ce27c9f6-cb32-438e-ade3-55174263ddd9)


Because I prefer CLI's, validated configs again and then successfully tested LAN-LAN and LAN-WAN connections.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/47146610-6d5f-47b4-8481-c91cf9a9c4a2)



