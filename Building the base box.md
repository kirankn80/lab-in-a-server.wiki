# Building the base box


## Steps to build a basebox:

1. go to https://app.vagrantup.com/boxes/search
 
2. search and find the required vagrant box 

3. After you’ve chosen a box, initialize the Vagrant box. Each one is slightly different, but here’s how to do it for the example we’re doing:
      
         vagrant init hashicorp/precise64
	
4. This will also create a Vagrant file for you. Now, boot the box with Vagrant by doing (it will need to download if it’s the first time using it):
   
         vagrant up
	 
5. If you want to customize the box you can ssh into the box and customize it
     
         vagrant ssh

6. After you do necessary configurations repackage the VM into a New Vagrant Box 
     
         vagrant package --output mynew.box
	 
7. The previous command will have created a “mynew.box” file.

   You can technically put this wherever you want on your computer. Now, let’s add this new Vagrant Box into Vagrant:

          vagrant box add mynewbox mynew.box	 

8. This now will “download” the box into your Vagrant install allowing to initiate this from any folder, but before we do this,
   let’s delete and remove the Vagrant file we built this box from.

         vagrant destroy

         rm Vagrantfile
	 
9. Initialize Your New Vagrant Box
   We need to now initialize a Vagrant environment from our brand new box using the same command from earlier but referencing the new Box.

         vagrant init mynewbox	

10. https://www.digitalocean.com/community/tutorials/how-to-create-a-vagrant-base-box-from-an-existing-one 
   
    Refer this doc for creating package.box for more info if needed
	
11. Add the name for the box in os_version map dict in base_template.py

    for eg.,
	
           os_version_map = {
                'centos-7.5': vm.CENTOS75,
                'centos-7.7': vm.CENTOS77,
                'centos-7.8': vm.CENTOS77,
                'centos-8.2': vm.CENTOS77,
                'ubuntu-20.04': vm.UBUNTU_20_04,
	            'new_version': vm.NEW_VERSION,
                'default': vm.CENTOS77
           }


12. In vm_models.py create a class with the boxname NEW_VERSION extending with Ubuntu class 
    if it is a ubuntu box or extending Centos if it is a centos version
          
               class NEW_VERSION(UBUNTU/CENTOS):
	 
13.  Add the box name you have added in step 7  inside the class  and for the os_version 
     give the name of the key value you have given in os_vesion map

14. copy the box to the path 10.204.217.158/images/kirankn/your box

15. In Installer.sh add the box 

        if [ `vagrant box list | grep boxname | wc -l` -eq "0" ]; then
        wget http://10.204.217.158/images/kirankn/boxname
        vagrant box add --name kirankn/ubuntu-20.04 /var/tmp/boxname
        fi
