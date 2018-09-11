``Welcome to the My-experience-with-vagrant wiki!

# Initialising Vagrant
I am new to vagrant and here I just share my hands-on experience with it. 

First, we need to create a vagrant virtual machine. So we need to do: 

`mkdir test-vagrant`

`cd test-vagrant/`

Now we initialize a new Vagrant environment by creating a Vagrantfile:

`vagrant init`

After running the above command: 

`A `Vagrantfile` has been placed in this directory. You are now
ready to `vagrant up` your first virtual environment! Please read
the comments in the Vagrantfile as well as documentation on
`vagrantup.com` for more information on using Vagrant.`

Now if you do 
`ls`
you can see a new file has been added called: `Vagrantfile`

Now we need to edit this file using a text editor such as nano or vim to set your requirements in it, the change that you need to do in Vagrantfile for your first experiment is as follow:

As mentioned in the documentation: "Every Vagrant development environment requires a box. You can search for boxes at https://vagrantcloud.com/search."
We chose "bento/ubuntu-16.04" as our box so change:

     `config.vm.box = "bento/ubuntu-16.04"`
Now save your file and exit and run 

`vagrent status` 

the result should be like this:

`Current machine states:`

**`default                   not created (virtualbox)`**

`The environment has not yet been created. Run `vagrant up` to`
`create the environment. If a machine is not created, only the`
`default provider will be shown. So if a provider is not listed,`
`then the machine is not created for that environment.`

# Creating Vagrant
Now run: 

`vagrant up`

So it will take for a while that machine is downloaded and installed: 

Now if you again check: 

`vagrent status`

the result is:

`Current machine states:`

**`default                   running (virtualbox)`**

`The VM is running. To stop this VM, you can run `vagrant halt` to`
`shut it down forcefully, or you can run `vagrant suspend` to simply`
`suspend the virtual machine. In either case, to restart it again,`
`simply run `vagrant up`.`

# Login to VM
So now the machine is up and running and you can also check your VirtualBox to see the new machine has been added to the list of virtual machines. Now you can access your newly created virtual machine by simply ssh to it using: 

`vagrant ssh`

the result is: 

`Welcome to Ubuntu 16.04.4 LTS (GNU/Linux 4.4.0-87-generic x86_64)`

  `* Documentation:  https://help.ubuntu.com`

  `* Management:     https://landscape.canonical.com`

  `* Support:        https://ubuntu.com/advantage`

 `0 packages can be updated.`

 `0 updates are security updates.`


 `Last login: Wed May 30 03:32:56 2018 from 192.168.33.1`

 `vagrant@vagrant:~$`

# Creating a shared folder between guest and local hosts

Now what has been simplified in vagrant and I was in need to use it was a shared folder between the host and guest OSes. So in the vagrant environment (guest machine) do the following: 

`vagrant@vagrant:~$ cd /vagrant/`

`vagrant@vagrant:/vagrant$ ls`

`vagrant@vagrant:/vagrant$ mkdir test`

`vagrant@vagrant:/vagrant$ exit`

Now back to your host machine and do "ls", 

you can see in the "test-vagrant" folder a new folder is added called test. (this is a folder that you created in your VM and you can access it in your host). 

# Clone the VM

Now if you want to clone this VM to use it in another system or to create other virtual machines from it you need to do 

`vagrant package'         

This command packages a running vagrant environment into a box for further usage. 

So if you do ls after that, we will see a new item called "package.box" is added to "test-vagrant" folder. 

Now assume that we want to create a new VM from this "package.box", again we need to create a new folder 

`mkdir test2-vagrant`

`cd test2-vagrant/`

and do the initialisation of the vagrant for this we simply copy the "Vagrantfile" from old folder to new one: 

`cp ~/test-vagrant/Vagrantfile Vagrantfile`

and edit the "Vagrantfile": 

`config.vm.box = "test2-ubuntu"`

or any name that you find it suitable for you. Now let's see what is the list of boxes that we have by

`vagrant box list`

The result is as follow: 

`ubuntu/trusty64    (virtualbox, 20180522.0.2)`

So we don't have any image called "test2-ubuntu" (as we called it in above command), and we need to add it to the list 

`vagrant box add test2-ubuntu ../test-vagrant/package.box`

Now again check the list 

` vagrant box list`

"test2-ubuntu" has been added: 

`test2-ubuntu       (virtualbox, 0)`

`ubuntu/trusty64    (virtualbox, 20180522.0.2)`

Now run 

`vagrant up`

The VM is created and is ready to use:

Do `vagrant ssh` to login to the new machine that you created. 

Now you can see all of your boxes in this folder: 

`cd .vagrant.d/boxes/`

the result is: 

`test2-ubuntu/`
`bento-VAGRANTSLASH-ubuntu-16.04/ `

# Adding Network adaptors

You can also set the host only and nat adaptors by editing the "Vagrantfile" as follows: 

    `# Create a private network, which allows host-only access to the machine`
    `# using a specific IP.`
    `config.vm.network "private_network", ip: "192.168.33.10"`

Private network allows your VM to connect to your localhost machine using the IP address. 

Save your changes and exit the editor now you need to reconfigure the VM with new updates

`vagrant reload`

Now from another terminal do: 

`ssh vagrant@192.168.33.10`

Now you can login to the system, the username/password is both vagrant. 

But the goal of using ssh is to login to the system without username and password, so we need to add the private key as follows: 

`ssh  -i ~/test-vagrant/.vagrant/machines/default/virtualbox/private_key vagrant@192.168.33.10`

Now we could login without username and password. 

(Please note that when you create a new VM from packege.box (existing in your local host), the private-key of existing VM will not be copied in the new VM, So you need to manually copy the private key to the new VM and then login to the new VM via ssh without username and password, otherwise, you have to use username and password.)

In the same way, we can add the public IP to our VM, so it is accessible from other hosts in the public network, the simplest way is to uncomment this line : 

`config.vm.network "public_network"`

Save and exit and do `vagrant reload`

Now the VM will ask you which of your interface is connected to the public network (the Internet), you can choose the interface that is connected to your router at your home your office. (for example your WiFi access point), running this command and the result in my system:

`vagrant reload`

`==> default: Attempting graceful shutdown of VM...`

`==> default: Checking if box 'bento/ubuntu-16.04' is up to date...`

`==> default: Clearing any previously set forwarded ports...`

`==> default: Clearing any previously set network interfaces...`

`==> default: Available bridged network interfaces:`

`1) en0: Wi-Fi (AirPort)`

`2) p2p0`

`3) awdl0`

`4) en1: Thunderbolt 1`

`5) en2: Thunderbolt 2`

`6) bridge0`

`==> default: When choosing an interface, it is usually the one that is`

`==> default: being used to connect to the internet.`

    `default: Which interface should the network bridge to?  `

I will choose option 1, as this is an interface that connects me to the internet. 
Now you can access your VM from other hosts in that network and then it will continue setup my VM. 
 
This is my experience until now from Vagrant, more documentation is available here: 

https://www.vagrantup.com/docs/

# How to run XTERM in vagrant? 

First, do this to see if you have X11 forwarding: 

`cat /etc/ssh/sshd_config | grep X`

Result:

`X11Forwarding yes`

`X11DisplayOffset 10`

If the result is the same as above then install:

`sudo apt-get install xauth`


Check to see if your Display has been set: 

`echo $DISPLAY`

`localhost:10.0`


Now, run 

`xclock`


A new window should pop up with the analog clock in it. 

So you are done and set your XTERM. 


**How to Copy One File from Vagrant Virtual Machine to Local Host**
**February 10, 2017 by Alex Kras 1 Comment**

Step 1.
Find what port Vagrant is connected to by running vagrant port

The output Will look as follow:

The forwarded ports for the machine are listed below. Please note that
these values may differ from values configured in the Vagrantfile if the
provider supports automatic port collision detection and resolution.

    22 (guest) => 2200 (host)
Indicating that Vagrant is running on port 2200


 

Step 2.
Get the absolute path for the file that you want to copy i.e. /vagrant/some-file.txt

You can get it by ssh’ing into the machine and locating the needed file

Step 3.
Make sure you are in your host machine and use SCP command to copy over the file

scp -P 2200 vagrant@127.0.0.1:/vagrant/some-file.txt .

Note that:

-P points to port from step 1
username is vagrant
Your password, is most likely vagrant as well
IP is 127.0.0.1 which is just your localhost
There is a : after the IP and before the path to the file
There is a space and . after the path of the file, indicating that you want to save the file into the current directory.
You can use the same trick to ssh into vagrant the machine (instead of the built in vagrant ssh command) by running ssh -p 2200 vagrant@127.0.0.1 with he only difference being that -p for port is lower case.