First, we are going to set up our box’s hardware for docker, then take a snapshot as per usual. 

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/6accfb01-b639-475e-b860-b4216aa3f1d5)

And now start the box.


***


The IP address for this box is 10.0.5.12
The hostname will be docker01-ainsley

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/21581c06-eac6-4398-ae44-3ec9abf955f1)

The default login for this docker box is:
username - champuser  
password is - Ch@mpl@1n!22 


***

First off, we will be changing our directory and 00-installer-config.yaml file


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2233ab4f-665b-4478-86a7-115f061e4d33)



We will be adding the IP address, default gateway, and DNS server through this file, you will have to go into insert mode to edit this file, and add in the following items:

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/9bc12ac7-7dfd-452c-af25-de03fab59e69)

After this, we will write and quit out of this file.

To make sure that everything is set, we are going to apply this with the command “sudo netplan apply”

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/1a68e1d6-6a1f-4175-8cec-bca285ff89fd)



***

We now want to change the hostname to docker01-ainsley by using the command “sudo vi /etc/hostname”
Go into insert mode and change the name from “ubuntu” to your new hostname

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/a28311f5-6b6f-42e1-99e5-96aa0eb108c4)

Get out of insert mode and write and quit.


***


Now that our host name is changed we want to add a sudo user. Instead of using the command “useradd” as we have done in previous labs, we want to use the command “adduser ainsley” which also allows for a home directory to be made.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/594c1840-9dd6-4074-84cb-6b7503989204)

After using the command, we want to set the new password and just put in your name, we don’t need to put in any information. When prompted, put in “Y” if everything is as you want it to be.


***

We will look at what groups there are with the command “id ainsley”

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/74b46e5f-c590-4902-bc7b-bc324a0465d8)

We now want to add our account into the sudo/adm group using the command “sudo usermod -aG adm ainsley” and run the command “sudo usermod -aG sudo ainsley”

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/46b4db72-9ae7-4e61-823a-c242311502dd)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/e9bb5313-5fe5-49cb-8db9-26dcb6eacb7c)

To switch between user accounts you can use the command “su - ainsley”

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b49f208c-823b-4947-95de-c36e6162c801)



***

While within the account, we will need to update the cloud config file with the command “sudo vi /etc/cloud/cloud.cfg” and go into insert mode and edit “preserve_hostname” to say “true”


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/5b833274-f724-4f9e-b2b3-02f885889fbe)


And write and quit. 
Then run the command “sudo reboot”



***

After reboot, lockin back into champuser and then run the command “su - ainsley”

We also want to disable root login, start out by running the command “sudo vi /etc/ssh/sshd_config” and edit PermitRootLogin by removing the hashtag and changing it to say “no”

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b5cd1ca8-75cc-41c6-9b1b-fcfa3d1215b2)

Restart the ssh service with the command “sudo service ssh restart” and then “sudo service ssh start”


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/daa05c4f-d18b-4256-8915-e915ae854fdb)



***

We will be adding our docker virtual machine to our DNS.

Go into our MGMT box and go to our forward and reverse DNS lookup zones


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/407026bf-758e-44f6-9a39-2828f05925d5)

Add our docker01-ainsley account  and make sure there is a PTR

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2d98bfa0-ca5a-4d6e-8b81-d120b6a80b03)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/95adb40a-34e5-4160-b3f0-c15bb0b9c16d)



***

We will now be installing docker. Follow the instructions for steps 1-3 via this guide [Guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

STEP 1: Installing Docker

The Docker installation package available in the official Ubuntu repository may not be the latest version. To ensure we get the latest version, we’ll install Docker from the official Docker repository. To do that, we’ll add a new package source, add the GPG key from Docker to ensure the downloads are valid, and then install the package.

First, update your existing list of packages: run the command ‘sudo apt update’.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/a52b10d2-3363-436e-83dc-6dcc6ba73209)

Next, install a few prerequisite packages which let apt use packages over HTTPS: run the command ‘sudo apt install apt-transport-https ca-certificates curl software-properties-common’. When prompted, press ‘y’.


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/7aa7f761-21a1-41e0-85d4-167e7dfd2921)

Then add the GPG key for the official Docker repository to your system: run the command ‘curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add 

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/4eb27790-ad06-45d3-9672-66ed085ca5c1)

Add the Docker repository to APT sources: run the command ‘sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"’


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/bc588b35-490c-4bd0-9cca-ddf7bb93d41b)


This will also update our package database with the Docker packages from the newly added repo.

Make sure you are about to install from the Docker repo instead of the default Ubuntu repo: run the command ‘apt-cache policy docker-ce’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ba05e4a7-a728-41ad-9909-0eb3b210c0cf)

You’ll see output like this, although the version number for Docker may be different:

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/f0527443-0250-4bd0-a023-604f7a0add6d)

Notice that docker-ce is not installed, but the candidate for installation is from the Docker repository for Ubuntu 20.04 (focal).
Finally, install Docker: run the command ‘sudo apt install docker-ce’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2c66d8a8-db10-4617-9be3-e164a8e95844)

Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running: run the command ‘sudo systemctl status docker’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2d189fa8-09ac-4308-9c8d-2c3779455b44)


STEP 2: [Executing the Docker Command Without Sudo (Optional)](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04#step-2-executing-the-docker-command-without-sudo-optional)

By default, the docker command can only be run the root user or by a user in the docker group, which is automatically created during Docker’s installation process. If you attempt to run the docker command without prefixing it with sudo or without being in the docker group, you’ll get an output like this:


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/86a1b766-3378-42ae-9d42-afe748eed838)


If you want to avoid typing sudo whenever you run the docker command, add your username to the docker group: run the command ‘sudo usermod -aG docker ${USER}’ with your username in place of ‘USER’.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/ae495e24-47ea-4701-963e-46cc386f621d)

To apply the new group membership, log out of the server and back in, or type the following: run the command ‘su - ${USER}’ with your username in place of ‘USER’.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/fa0d6928-8327-4154-9908-9450756154d8)

You will be prompted to enter your user’s password to continue.
Confirm that your user is now added to the docker group by typing: run the command ‘groups’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/b410ee30-5b8c-4bf3-b556-f986d2a2a4d8)

If you need to add a user to the docker group that you’re not logged in as, declare that username explicitly using: run the command ‘sudo usermod -aG docker username’

STEP 3: Using The Docker Command
Using docker consists of passing it a chain of options and commands followed by arguments. The syntax takes this form:

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/622764b8-f52b-48a1-9c2d-0a3ea5c46160)

To view all available subcommands, type: run the command ‘docker’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/51825cf9-d048-4e63-a7b2-669ebe4c7464)

As of Docker 19, the complete list of available subcommands includes:

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/09a382a8-46ec-441d-8269-817aa8ab5288)


![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/e3aa4cee-f4cb-4c56-a077-273bf09f37a6)


To view the options available to a specific command, type: run the command ‘docker docker-subcommand --help’ (put the command itself in place of ‘docker-subcommand’.

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/2dac6929-d96d-4def-9ea8-fb6d4d9ccea4)



***
Docker Compose - [Guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04)


STEP 1: Installing Docker Compose
The following command will download the 1.29.2 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose: run the command ‘sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/5e3467bc-851e-45a0-96ad-f00aa551eec2)


Next, set the correct permissions so that the docker-compose command is executable: run the command ‘sudo chmod +x /usr/local/bin/docker-compose’

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/33872513-2f31-4add-8105-ee30f6b5f08a)


To verify that the installation was successful, you can run: run the command ‘docker-compose --version’ 

![image](https://github.com/AinsleyPlayer/Sysadmin-2-265/assets/90421152/a416c9a6-f394-412f-9b90-73ea096092e9)


Ty to Lily for the help on this.