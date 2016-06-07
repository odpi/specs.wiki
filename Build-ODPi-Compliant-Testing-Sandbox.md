First, install both [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](http://www.vagrantup.com/downloads.html) on your local machine[1].

If you just installed Vagrant install the required plugins.  You may also need to install these if you already have Vagrant but have not used these plugins before.  You will not need to repeat this step on subsequent sandbox builds.

    vagrant plugin install vagrant-hostmanager
    vagrant plugin install vagrant-cachier

Next, clone the ODPi BigTop repo and run the build script using the commands below.

    git clone https://github.com/odpi/bigtop.git
    cd bigtop/bigtop-deploy/vm/vagrant-puppet-vm
    git checkout --track origin/odpi-master
    ./create-sandboxes.sh
    
You can use the generated image by launching the generated VM image in VirtualBox. Username is *root* and password is *puppet*.

Alternatively, you can use vagrant to launch the image as shown below:

    vagrant up
    vagrant ssh

Note: Upgrade the packages in the Vagrant image using the below command before running any tests ( see [ODPI-130](https://jira.odpi.org/browse/ODPI-130) )

    sudo yum -y upgrade

1.  Make sure your versions of Vagrant and VirtualBox will play well together.  For example VirtualBox 5.x requires Vagrant 1.8