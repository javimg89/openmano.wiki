This article includes thee steps to install Floodlight 0.90 Openflow controller. You can download it from its [oficial page](http://www.projectfloodlight.org/download/ "floodlight download").
#Installation#
Follow these steps to install a Floodlight Openflow Controller:

1. Install Java JDK and Ant packages at the VM

        $ sudo apt-get install build-essential default-jdk ant python-dev

2. Untar and compile floodlight

        $ tar xzf floodlight-source-0.90.tar.gz
        $ cd floodlight-0.90
        $ ant

3. Edit the following configuration files **scripts/flow.properties** and **scripts/flow-logback.xml** in case you want to change the listening ports.

4.- Run with the command (**./openmano/scripts/start-openflow.sh**)

        #Assuming floodlight and openmano directories are upon current folder
        $ java  -Dlogback.configurationFile=openmano/scripts/flow-logback.xml \
          -jar floodlight-0.90/target/floodlight.jar -cf openmano/scripts/flow.properties
        #Optionally Run the script ./openmano/scripts/start-openflow.sh for launching inside a screen
        #you can provide floodlight folder as the first parameter

