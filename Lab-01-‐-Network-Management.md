Welcome to this lab, Joe says that "In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties." 

-----------------------------------------------------------------------------------------

First off, we will be setting up our Web01 box

We need to cable the box like usual and log in using the default login for CentOS which is the username of: root and the password of: Ch@mpl@1n!22

<img width="352" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ff4b58ea-a6ea-4049-9bc0-6343fa7cb0ff">


To get into the settings we want to configure, use the command ‘nmtui’ where you will see a blue screen for Network Manager


<img width="154" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/494a7786-1ecf-440c-99fd-701e1d6a7989">


We will make our way into edit, then over to edit and configure the following as shown below


<img width="333" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/0030c7c3-35f5-42f0-bfd0-d571346bf9f3">


After setting this up, we are going to hit “ok” and exit out of this and then use the command ‘systemctl restart network’

After restarting the network we will change the password for the root user with the command ‘passwd root’ and then make a new user and new password with the commands ‘useradd ainsley’ then ‘passwd ainsley’

Lastly, we will add our new user to the wheel group, with the command ‘usermod -aG wheel ainsley’

Now we want to log into that account.

—---------------------------------------------------------------------------------------------


We now want to disable root ssh, we want to sudo into root first, then go into the file we need to edit it with the command ‘vi /etc/ssh/sshd_config’ and go into insert mode. We want to change this from yes to no and activate it.


<img width="161" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/28a0f30a-4e63-4eba-aad4-8eb13ba84ce6">


Get out of insert mode with the esc button, and type this ‘:wq’

Now use the commands ‘systemctl start sshd’ and then ‘systemctl restart sshd’

—----------------------------------------------------------------------------

Enter into mgmt01 and log into ainsley\administratior, we are going to add web01 to our dns

<img width="235" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/d926e37e-070e-47af-982a-1ecbd1457c15">


-----------------------------------------------------------------------------------

Now onto SNMP


Go into WKS01 and make your way into pfsense, I still use my default credentials.


<img width="258" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/fc9bc45a-64c2-4620-9698-c9627e03eabf">


Make your way into SNMP


<img width="116" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/3bff7600-f775-4369-8bc4-e8c4231acf85">


Enable SNMP Daemon and configure the following


<img width="232" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/43624e4b-f77b-423c-a844-aa599c95160f">


<img width="233" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/c6d979a0-d624-4eea-98cd-d34185f11bc2">


--------------------------------------------------------------------------

And save, and restart the SNMP service

<img width="235" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/bf4ce118-7ea7-4128-a8a4-aff50dc257ee">


-------------------------------------------------------------------------

Next up is configuring our NMON box

As usual, set up cabling with LAN and then make a snapshot.


<img width="174" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/27fa9c1f-9a76-491e-9bce-c33232b0bc31">



And now power it on and log in with the base credentials


<img width="172" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/6eb33212-481f-444c-95a7-7db50fe00b81">


And go into configure

<img width="165" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/388319d9-b42f-40d5-ad26-22bc45ed10cb">


After saving this, we are going to exit and restart

<img width="171" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ca9e04f9-d1f1-43c0-b4e1-26d631f37d78">



—----------------------------------------------------------------------------------------------------------

We will now do the same thing we did earlier with adding a user and giving that user a password, along with adding them to the wheel group

<img width="201" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/af4e5dc9-8162-4fca-a492-62e3aa318ca5">


Along with adding NMON to forward and reverse lookup zones.


<img width="162" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/4e6319aa-6913-4c1f-932e-d192cb43cab3">


—----------------------------------------------------------------------------------------------------------

Also, we are going to disable ssh in nmon01 like we did before, by using sudo -i and then the command ‘vi /etc/ssh/sshd_config’ then insert, edit, and ‘:wq’.

<img width="68" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/5d05a6af-d019-46ca-a4c2-a96e3ddc48eb">


—-----------------------------------------------------------------------------------------------------

PuTTY time!!!
I will be downloading and using Putty in spite.

First off, make sure that IE is turned off


<img width="136" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/08786afa-b4b3-4e50-9016-c3df99b841c4">


<img width="238" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/1feb8695-a183-4438-99d1-2ff1139fcf80">


<img width="223" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/63a18dfa-5155-4bf6-91b4-f9162e0a7005">


Download and install.

--------------------------------------------------------------------------------------------


After you have downloaded and installed it, we will be going into our nmon box.


<img width="180" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2b6a7be6-25d1-46c2-a059-2589f78fa27c">


From inside of our box, we are going to install and test SNMP via our PuTTY nmon01

<img width="213" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/64cff2d7-84c2-4efd-a1ff-c20f0204d85c">


When it pops up to confirm that it is okay, put a ‘y’ and you will be finished! Onto our first deliverable!
—--------------------------------------------------------------------

Deliverable 1 

<img width="234" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/d13f5a88-d750-4b29-b58b-c79a5af1b3df">


Explanation - Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname).

—-------------------------------------------------------------------------

Using PuTTY we will be logging into web01



<img width="183" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/585810aa-6a30-4f32-9879-f340a5c26d44">


And use the same command as before to install snmp

<img width="231" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ccaab7c8-ce9f-4006-829a-d25103573aad">



And type ‘y’ when prompted again.

—----------------------------------------------------------------------------

So, in its default state, it is not how we want it, so we are going to change it, but first we will make a copy. 


<img width="153" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/39539ded-1aab-475f-ac9e-2dea600ea821">


<img width="222" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/255a3c38-f992-4cca-9e8a-f61c6ea32e2d">


Now, because the original is too big and we dont care about it due to making a copy, we will remove it, and then make a new one under the same name, then we want to go into it with the command ‘sudo vi snmpd.conf’


<img width="172" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/254f75aa-8b4e-4e35-82a3-18037080e4c1">


Go into insert mode and do the following


<img width="209" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/dae13ba6-467b-4bd3-a5d3-ccdd3d010573">


And esc and wq

To exit out of this directory use the command ‘cd’

—----------------------------------------------------------------------------------------------------------

Enable snmpd 

<img width="236" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b5be729e-81d6-4d96-85d2-bcbf2ed703d5">


And start the service, along with checking it’s status


<img width="230" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/72eab8b3-1b10-4358-a2bf-be9e597723e9">


—----------------------------------------------------------------------------------------------------------

Time to allow port 161 through firweall



<img width="235" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ab0e7705-9be4-4d04-b69f-011658e14357">


<img width="237" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/1f1de108-33fe-4918-88b3-9436d7c6a2cd">


Success

—--------------------------------------------------------------------------------------------------------

Now we will venture through PuTTY back to nmon

Query 10.0.5.200 to make sure everything is pretty


<img width="223" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/c2e7574d-f1b3-4db9-ba11-a67768d46282">


Deliverable 2

<img width="234" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/e1b39219-c2f6-4b3b-8ca4-a4278ef128f6">


Explanation - Provide the output from the following command run on nmon01.

—--------------------------------------------------------------------------------------------


Next up on the roster - installing snmp on AD

First stop, go to manage and go to add roles and features


<img width="235" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/8672cb8b-5b51-4890-921e-2d8cdf110130">


<img width="233" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/6544c7d7-7741-4dcd-8d08-adf9f0ce7bb5">


And install!

—-------------------------------------------------------------------------------------------

We now need to install SNMP services on MGMT

<img width="231" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/5fdd3eca-8647-4e87-9a57-5c768b6ebd34">


<img width="247" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/3c490c8d-1815-4629-a11c-a589831cfa95">


Install and on to the next thing.

—----------------------------------------------------------------------------------------------------------

We need to enable remote management on AD01


<img width="234" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/d8a8a44f-9246-4113-9a3f-dfb32a870930">


We get this pop up - and we need to fix it 

<img width="168" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/f9ebb684-ec5a-4f6f-a3e5-45118d05685b">


To fix this, we need to go into PowerShell


<img width="236" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/92e42c96-16b7-4e07-8e32-89f7a1db43b1">

And type in your ainsley\Administrator account when prompted


<img width="232" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/0a06b3d1-c17a-4f60-92fb-45a907af4988">


If this loads correct, you’ll get a brief pop up confirming your actions.

You should no longer get that pop up issue.

—--------------------------------------------------------------------------

We want to open up our Computer Management again, and click the drop down menu for Services and Applications, and click on Services. From services, scroll down to SNMP Service and right click, then click on Properties.


<img width="234" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/75a67ef2-30e2-4250-9313-a4f57ebb3620">


<img width="182" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/8424effa-a0c0-4674-90f8-01c4632ba6ce">


Configure the following and apply/hit ok, the restart the service

<img width="99" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/39e07e5b-da31-4ede-a5a7-62700d7f08d3">


—-----------------------------------------------------------------

We want to find out how much snmp information is available.  In this case, 12037 lines were returned from the SNMP query to ad01.


<img width="234" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/9d4a01ba-afdc-4c3d-b3d5-6f8c0c088919">



—---------------------------------------------------------------------------------------------------

We need to back into our nmon PuTTY for deliverable 3

Deliverable 3


<img width="234" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/3731caec-08f0-4af3-a280-04dee26cf693">


Explanation -  The output of the SNMP system values on ad01 with the following command



—-------------------------------------------------------------------------------------------
We will run queries against eachother, do one in PuTTy and one in the box itself 

In Web01 type


<img width="235" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/85a18696-43f0-4f3b-b626-4e8751f59766">



In Nmon type

<img width="238" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/8f228d26-78ca-4b47-aa4b-493066301ae5">


Deliverable 4


<img width="236" alt="image" src="https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/c768857a-a365-494b-874b-5bc9b27fdda3">



Explanation - screenshot from the tcpdump session on web01 that shows the clear text community string.


Choo Choo!












