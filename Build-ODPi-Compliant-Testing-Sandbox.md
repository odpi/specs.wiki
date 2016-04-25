First, install both [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](http://www.vagrantup.com/downloads.html) on your local machine

Next, clone the ODPi BigTop repo and run the build script using the commands below.

    git clone https://github.com/odpi/bigtop.git
    cd bigtop/bigtop-deploy/vm/vagrant
    git checkout -b odpi-master
    ./create-sandboxes.sh
    
Launch the generated VM image in VirtualBox.