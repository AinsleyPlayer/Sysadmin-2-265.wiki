Objectives: 
Setup GPO
Deploy Application 
Prepare an OU, user & workstation

Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/8ae2ce36-aff2-4c0b-bb38-07dcf4235cca)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/cea2cd6f-bcb5-41e1-b3f8-0c1b9b630e9d)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ad11b4aa-4ce3-4c5a-9dc0-8a3d0da6f062)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/3dc49523-7370-43af-9970-a880e3c77b4e)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/f8960e00-1b11-4e1c-ae41-34655130c25c)

Run Powershell as an administrator


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/a333106c-b9c1-4ebf-9ff4-166de64a363f)


For some fun … use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

(Depending on hoy you had created "Test OU", you may have to take different steps when deleting it)


New OU, moving objects to new OU, get and set commands. And removing the old OU


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/1bf77b0e-ee09-4070-947e-e440236883dc)

The commands above shows Powershell commands & output on AD01 via MGMT01: Creating another OU called Software Deploy under ainsley.local, moving WKS01 and regular named account into it, and then, deleting the Test OU.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/9af2f99e-8d9c-4993-b6b6-6a8e80ca6732)


The new OU should show up 

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/c268ae50-728d-4f93-a831-215645a464e1)


***



Deploying Software via GPO

One popular GPO feature is deploying software across an AD domain.

On MGMT01, download the current Putty x64-bit Windows Installer Package. (Unless it has already been downloaded, as such as on this VM)

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b50a5085-7d8f-4e39-9ff5-3f9e9a01fcba)

Make it a quick SMB share.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/041173d4-ff74-46f2-81c4-4c76583ebf37)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/392d53c2-50a7-4d79-804d-d6b36031d9e3)


Name this share "Software"


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/f2505f19-1150-4431-a784-2932109c58a9)


Make sure to remember the path, for mine the path is ‘\\mgmt01-ainsley.ainsley.local\Software

And click “Create”


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/e1f1c569-f8ca-41bd-b205-a892ed51db39)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/80aec90d-fcd2-4762-866c-282ccccc137e)


Now open our WKS01 box and make sure the share was successful, click into the Network tab and paste the path.



![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ef11aa9d-f55d-4b78-b160-da6368d5b095)


—--------------------------------------------------

Via Group Policy Management feature on MGMT (You may need to install this), create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

Make sure that Group Policy Management is a feature you have installed, if not, make sure to install it now. 


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/224ed9ab-ad09-4a27-976e-ef90cb863f01)

After it is installed, enter into it via Tools.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/88f1d58e-5edd-472e-a326-b73d4ef64cc5)


Enter into ‘Software Deploy” and Create a GPO in this domain, and Link it here


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/c7a315f2-56d4-4a37-ba49-ae70d0979907)


Name that New GPO “Deploy SW”


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2a1dcfbe-9e02-4e86-af45-a0f2ce6e6152)


Now right click on the New GPO and click “edit”

Make your way down to Software Instillation and click New and then Package 


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/1eb7240b-3f6d-4e42-ab02-9fbcb718cb29)


Click on Putty (I had to redownload the installer for this part)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/92415f3e-f718-4113-94a4-96269ad69005)


***


With the new GPO setting, run “gpupdate /force” on WKS01, and then allow the restart when prompted. As always, read the message MS provides to understand why.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/99cb8e6d-0dee-4b38-8888-c7035b3c391f)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/6ce5b806-c42a-4bd9-bf8d-00c1ac573361)


Log on WKS01 under your regular named account, and voila ... your new GPO installed Putty.



![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/8d88dcc4-96a5-4c17-bc52-27f67600ee94)



***



Lastly, we will be opening Event Viewer on our WKS box and checking our logs, use the following tags to get to the information we want.  



![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/119866c9-dd43-4e4b-8fbb-161e80155dfb)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/009cbce0-54c8-4139-b3c4-c6b740367eb1)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/44bf7e2b-6dfe-4270-b093-81d0b3d9af3b)


And you're done!!

Some commands I had issues finding, so I referenced my friend's github:

https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9007

