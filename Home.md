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

`Current machine states:

**default                   not created (virtualbox)**

The environment has not yet been created. Run `vagrant up` to
create the environment. If a machine is not created, only the
default provider will be shown. So if a provider is not listed,
then the machine is not created for that environment.`

# Creating Vagrant
Now run: 

`vagrant up`

So it will take for a while that machine is downloaded and installed: 

Now if you again check: 

`vagrent status`

the result is:

`Current machine states:

**default                   running (virtualbox)**

The VM is running. To stop this VM, you can run `vagrant halt` to
shut it down forcefully, or you can run `vagrant suspend` to simply
suspend the virtual machine. In either case, to restart it again,
simply run `vagrant up`.`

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



