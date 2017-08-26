Welcome to the webdev-challenge wiki!

# Install Virtual Box

`sudo sh -c "echo 'deb http://download.virtualbox.org/virtualbox/debian '$(lsb_release -cs)' contrib non-free' > /etc/apt/sources.list.d/virtualbox.list" && wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add - && sudo apt-get update && sudo apt-get install virtualbox-5.0`

# Install Vagrant

Install latest version from [Install Vagrant](https://www.vagrantup.com/downloads.html)

# Homestead

1. vagrant box add laravel/homestead
2. Clone it using `git clone https://github.com/laravel/homestead.git Homestead`
3. create a folder named 'Code' in home directory
4. `cd Code/`
5. bash init.sh(now create yaml file in .homestead)
6. ssh-keygen -t rsa -C "you@homestead"
7. Open the yaml file to map the hostname to the project folder
8. Start the vagrant using `vagrant up`
9. `cd /etc` and edit the hosts file to map hostname to IP address
10. `Vagrant ssh`
11. Download the laravel framework using below command 

    `composer create-project laravel/laravel {directory} "5.0.*"`





