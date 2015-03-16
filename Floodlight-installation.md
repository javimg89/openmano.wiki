This article includes thee steps to install Floodlight 0.90 Openflow controller. You can download it from its [oficial page](http://www.projectfloodlight.org/download/ "floodlight download").
#Installation#
Follow these steps to install a Floodlight Openflow Controller:

1. Install Java JDK and Ant packages at the VM

        $ sudo apt-get install build-essential default-jdk ant python-dev

2. Configure Java environment variables

        $ vim .bashrc

3. Include following lines at the end of the file

        export JAVA_HOME=/usr/lib/jvm/default-java
        export PATH=$PATH:$JAVA_HOME

4. Check the path

        $ echo $JAVA_HOME

5. Untar and compile floodlight

        $ tar xzf floodlight-source-0.90.tar.gz
        $ cd floodlight-0.90
        $ ant

6. Install configuration files and starting scripts

        $ cd
        $ tar xzf vpop_scrips.tar.gz
        $ cp vpop_scrips/floodlight_vpop_* floodlight-90
        $ cp vpop_scrips/*.sh floodlight-90
