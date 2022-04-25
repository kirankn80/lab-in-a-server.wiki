# File and folder structure of lab-in-a-server

We have divided the code into four major parts
1. [Ansible folder](https://github.com/kirankn80/lab-in-a-server/tree/master/ansible)
2. [Scripts folder](https://github.com/kirankn80/lab-in-a-server/tree/master/scripts)
3. [Installer.sh](https://github.com/kirankn80/lab-in-a-server/blob/master/installer.sh)
4. [create_lab.sh](https://github.com/kirankn80/lab-in-a-server/blob/master/create_lab.sh)


### Ansible folder

 [ansible](https://github.com/kirankn80/lab-in-a-server/tree/689907cc393d02130f1437cd0ced2ed70f7f5168/ansible)  - This folder contains all the ansible files for automating and bringing up topologies.


### Scripts folder

In the Scripts folder we have all the python scripts for bringing up the topologies.

The Scripts 

- [all_in_one.py](https://github.com/kirankn80/lab-in-a-server/blob/version2/scripts/all_in_one.py)
- [dev_env.py](https://github.com/kirankn80/lab-in-a-server/blob/version2/scripts/dev_env.py)
- [three_node.py](https://github.com/kirankn80/lab-in-a-server/blob/version2/scripts/three_node.py)
- [three_node_vqfx.py](https://github.com/kirankn80/lab-in-a-server/blob/version2/scripts/three_node_vqfx.py)

contains the code specific to that particular topology

for e.g. the all_in_one.py file contains the code specific to bring up all_in_one topology

The files other than the above files and their functionalities are explained below


#### base_template.py

This file contains the common functions shared by all topologies.
some of the functions are 

[validate_feilds()](https://github.com/kirankn80/lab-in-a-server/wiki/_new#:~:text=the%20functions%20are-,validate%20feilds,-%2D%20which%20takes%20the) - which takes the yaml input from the user and perform all the necessary validations like
 - [validate_name()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L65) 
 - [validate_all_managementip()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L90)
 - [validate_os_version()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L128)
 - [validate_flavour()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L136) 
 - [validate_netmask_gateway()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L76))
	
[set management ips()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L195) - based on the user's input this function will set the private and public ips to the vms using functions like
 - [set_hostonly_ips()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L162)
 - [set_floating_ips()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L147)
	
[set_host_names()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L171) - As per the user's input this function takes the number of nodes and set names for each node

[set_switch_names()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L180) -  For the topologies which involving switches this function sets the switch names.

[set_switch_host_interfaces()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L188) -For the topologies which involving switches this function sets switch-host and swich-switch interfaces 

[create_topo()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/base_template.py#L210) - This function checks is_memory_sufficient for bringing up the topology and generates the vagrant file and returns the dir name of the vagrant file


***

#### contents.py

This file contains the code to read and write to the vminfo.json file which contains a json object 
that consists of the details of all topologies in separate json arrays for each topology

The functions and their definitions included in this file are as follows:

[get_all_contents()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/contents.py#L16) - this function checks whether the info file present in its path or not and gets the contents from the info file 

[check_if_topo_exists()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/contents.py#L25) - this function checks whether the topo the user is trying to create or access actually exists or not

[get_topo_info()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/contents.py#L36) - This function returns the topology name

[write_to_file()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/contents.py#L44) - this function writes the info related to a topology created to the info file.

[insert()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/contents.py#L61) - This function gives the content what needs to be written in the info file for that topology like switch names, 
             host names, template name, os version, dirname, flavour, ctrl_data_ips, internal network, vboxnet interfaces etc.,
			 
			 

***


#### interface_handler.py

This file consists of the code to add interfaces like host-host interface, switch-host interface and switch-switch interface

some of the important functions are 

[get_next_ip()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/interface_handler.py#L32) - This function takes the subnet as input and returns the next ip in that subnet basically it returns the series of ip's from that given subnet	 

***

#### parser_commands_impl.py 

This file will parse the input yaml file and also contains all the code for the commands which we use with create_lab like

*  create
*  rebuild
*  poweron
*  poweroff
*  show_resources
*  list
*  destroy
 
 we have a function

[ parse_input_file()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/parser_commands_impl.py#L30) - which parses the input yaml file and returns the input parameters
 
 
***

#### provisioners.py 
 
 This file contains the provisioners of all the predefined topologies (dev, all-in-one, three-node, three-node-vqfx)
 
*   [ShellFileProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L18)   - for file shell provisioning
*   [ShellInlineProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L25) - for inline shell provisioning
*   [AnsibleProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L31)     - for provisioning using ansible
*  [ FileProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L39)        - for provisioning using file

 are some of the provisioners supported by vagrant.

 In case of custom topologies the user needs to create a class with the topology name 
 and add all the provisioners needed for that topology.
 
***

 
#### vagrant_wrappers.py
 
 This file contains the wrapper functions for the vagrant commands
 
 The functions are like
 
* vagrant up
* vagrant halt 
* vagrant provision
* vagrant status
* vagrant destroy
* [create_workspace()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vagrant_wrappers.py#L104)   - for creating the dir to store the vagrant file 
* [destroy_workspace()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vagrant_wrappers.py#L121)   - for destroying the dir containing the vagrant file 
 
***

#### vm_builder.py 
 
 vm_builder.py file the **starting point**  for the script
 
 It contains the code to parse the command given by the user and perform the necessary actions
 
 The commands are
*  create 
*   rebuild
*   list 
*   show
*   show -- resources
*   power off
*   power on 

 and the code to show the help message for the
 user to use the correct command 
 

***

 
#### vm_models.py 
 
 This file mainly contains the code to generate the vagrant file

 some of the functions in this file are 
 
 [generate_vagrant_file()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vm_models.py#L416) - This function generates the vagarnt file by using functions like

* [get_common_file_contents()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vm_models.py#L378) - It returns the block of common contents like vagrant root and vagrant version 
* [get_devices(switches)](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vm_models.py#L391)       - returns the config of switches
* [get_devices(hosts)](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vm_models.py#L391)          - returns the config of hosts
* [provision_groups()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vm_models.py#L398)          - it returns the config block for vagrant provision 
*[ append_end_block()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/vm_models.py#L385)          - appends the end block to the vagrant file
 

Here we have a **server class** and it has two child classes
* Centos 
    * centos 75
    * centos77
* Ubuntu 
    * ubuntu 20_04

and a **swicth class** which has one child
* VQFX				

***

#### vminfo.json

It is a empty json file with a empty json object which stores the data of all 
topologies in seperate json arrays for each topology every time the user creates a new topology.

i.e, The details of all the topologies created by the user will be stored in this file.

Every time the user creates a new topology, the data will be loaded and stored in this file.

***

## create_lab.sh 

The file contains the auto upgrade script to push and pull from the git repo and update the files 


## installer.sh:

This file contains the script to install and check all the necessary requirements needed to run the lab-in-a-server script 
properly


