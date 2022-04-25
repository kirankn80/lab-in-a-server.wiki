# Steps to perform when provisioning fails

## 1. check the log file

### steps to check the logs

If the user encounters any issue and wants to debug one can find the logs of vagrant up by using the below commands

```
create_lab list 
```
copy the path of the topology

```
cd <path>
```
```
cat vagrantup.log
```
This will open the log file where the user can check for errors

## 2. If the issue is related to bringing up vm 
### steps to check and resolve the issues related to bringing up vm

check the image /contrail-version provided in the input yml file 
is present in artifactory if the deployment is failing 
       
      https://svl-artifactory.juniper.net/artifactory/contrail-nightly/contrail-command-deployer/

## 3. For provisioning related issues  
### steps to try re-provisioning :

      ssh into the vm
      run /tmp/all.sh

## 4. If the issue is still unresolved reach out to respective teams