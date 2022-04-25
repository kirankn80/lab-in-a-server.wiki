# Creating new custom topologies

## Steps to create a new custom topology

#### 1. create a file with your topo name in the scripts folder say new_topo.py
      mkdir new_topo.py


#### 2. Implementing bring_up_topo and show functions

you need have a class with the topo name extending BasicTopology say 

      class NewTopo(BasicTopology): 

and implement the bring_up_topo function and the show function in the class you have created
	
      def bring_up_topo(self):
        self.validate_fields()
        self.set_host_names()
        self.set_management_ips()
        self.provision_contrail()
        dirname = self.create_topo()
        vagrant.Vagrant.vagrant_up(dirname)	


In the bring_up_topo one has to modify the 

* validate_feilds function and add necessary validations if any other than the existing validations
* set_host_names function 
* set_management_ips function 
* provision_contrail 
	 
and one can have any other necessary functions and call them inside bring_up_topo

#### 3. Add the topo name in topo_dict 

Add the topo name in topo_dict in parser_commands_impl.py file like
  
           topo_dict = {
               'all_in_one': AllInOne,
               'devenv': DevEnv,
               'three_node':ThreeNode,
               'three_node_vqfx':ThreeNodeVqfx
               'new_topo': NewTopo
          }	 

And make sure that the key value you give should be the one you give in the yaml input file and the Value should match the class 
you have created in step2

### 4. Provisioning the topology

For provision you need to create a class with your topo name in the file provisioners.py
say class NewTopo extending the BasicProvisioner class and have all the code you want to provision 
inside that class

         class Newtopo(BasicProvisioner):
              <code for provisioning the topology>

These are the provisioners supported by vagrant 
*  shell 
*   inline
*   file
*   ansible
	
you can make use of the wrappers for the provisioners mentioned above 
	
*   [ShellFileProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L18)   - for file shell provisioning
*   [ShellInlineProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L25) - for inline shell provisioning
*   [AnsibleProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L31)     - for provisioning using ansible
*  [ FileProvisioner()](https://github.com/kirankn80/lab-in-a-server/blob/689907cc393d02130f1437cd0ced2ed70f7f5168/scripts/provisioners.py#L39)        - for provisioning using file
	
and append files to them

	
### 5.Bring up the new topo

Then you can bring up a new topo with the command 

     create_lab create name_of yml_file.yml

For the fields of the input yaml file, modify in the init function of that NewTopo class.

All your yaml contents go to the init function , and can be used from there. 


### 7. Refer the predefined topology code
 
you can also refer to the scripts of predefined topologies for a good understanding 
  
*  all_in_one.py
*    dev_env.py
*    three_node.py
*    three_node_vqfx.py
