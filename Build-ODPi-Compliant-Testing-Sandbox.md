You can create an ODPi compliant sandbox by following these steps

1. Install both [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](http://www.vagrantup.com/downloads.html) on your local machine
2. Clone the ODPi BigTop repo and run the build script.

    git clone https://github.com/odpi/bigtop.git
    cd bigtop/bigtop-deploy/vm/vagrant
    git checkout -b odpi-master
    ./create-sandboxes.sh

3. Launch the VM image generated in VirtualBox.