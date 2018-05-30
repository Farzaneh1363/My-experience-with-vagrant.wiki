Welcome to the My-experience-with-vagrant wiki!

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

Now we need to edit this file to set our requirements in it, the changes that you need to do in Vagrantfile for your first experiment are as follows:

1. As mentioned in the documentation: "Every Vagrant development environment requires a box. You can search for boxes at https://vagrantcloud.com/search."
We chose "bento/ubuntu-16.04" as our box so change:

`config.vm.box = "bento/ubuntu-16.04"`