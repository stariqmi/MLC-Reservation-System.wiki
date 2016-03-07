Welcome to the MLC-Reservation-System wiki!

This is a project to learn how to create a custom payment system and deploy it anywhere using vagrant.
For this purpose I have created a vagrant base box with Ruby, Node and Mongo Installed. The project has the following important files for configuration:

* Vagrantfile - Creating the dev/production environment
* package.json - Installing Node dependencies
* Gemfile - Installing Ruby dependencies as Gems

Please follow the steps in order:

## Bring up the virtual environment
1. Download oleg.box from Dropbox (sorry that's private)
2. Add this box to your local Vagrant => **vagrant box add olegbox oleg.box**
3. Use the Vagrantfile in the repository to bring up the box => **vagrant up**
4. ssh into the box => **vagrant ssh**

## Configure Ruby environment
1. Install **bundler** gem => **gem install bundle**
2. Install required gems => **bundle install**

## Configure Node environment
1. Install npm packages => **npm install**. You might need to do an **rm -rf node_modules**

## Configure Thin/Sinatra Server
1. Edit the config.rb file

## Launch!
1. Bring up MongoDB => **sudo service mongod start/restart**
2. Bring up the application server => **ruby server**

Note:
MongoDB port is default 27017. Application server port is default 3458. If you change the application server port, please stop the Vagrant box and edit the Vagrantfile to export the new port. Otherwise you can't access the application via the host machine.
