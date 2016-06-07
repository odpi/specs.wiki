# Prerequisites 

First, install both [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](http://www.vagrantup.com/downloads.html) on your local machine<sup id="a1">[1](#f1)</sup>.

If you just installed Vagrant install the required plugins.  You may also need to install these if you already have Vagrant but have not used these plugins before.  You will not need to repeat this step on subsequent sandbox builds.

    vagrant plugin install vagrant-hostmanager
    vagrant plugin install vagrant-cachier

Either way, you should clone the ODPi Bigtop repo for the code and then cd to the directory with the Vagrant files.

    git clone https://github.com/odpi/bigtop.git
    cd bigtop/bigtop-deploy/vm/vagrant-puppet-vm
    git checkout --track origin/odpi-master

# Build options

You can build either a standalone VM, or a Vagrant machine.
    
## Build Vagrant machine

You can use vagrant to launch the image and connect to it by doing the following after executing the above commands<sup id="a2">[2](#f2)</sup>.

    vagrant up
    vagrant ssh

## Build Standalone VM

You can build a standalone VM by using the provided script.

    ./create-sandboxes.sh
    
You can use the generated image by launching the generated VM image in VirtualBox. Username is *root* and password is *puppet*<sup id="a2">[2](#f2)</sup>.


<b id="f1">1.</b> Make sure your versions of Vagrant and VirtualBox will play well together.  For example VirtualBox 5.x requires Vagrant 1.8 [↩](#a1)<br>
<b id="f2">2.</b> Upgrade the packages in the Vagrant image using <code>sudo yum -y upgrade</code> before running any tests ( see [ODPI-130](https://jira.odpi.org/browse/ODPI-130) ) [↩](#a2)
