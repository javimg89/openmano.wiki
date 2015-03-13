#Table of Contents#
* [openmano client](#openmano-client)
* [openmano server](#openmano-server)

#<a name="openmano-client"></a>openmano client#

##Getting help##

    $ openmano --help
    usage: openmano [-h] [--version]
                  {config,vnf-create,vnf-list,vnf-delete,scenario-create,scenario-list,scenario-delete,scenario-deploy,scenario-verify,instance-scenario-list,instance-scenario-delete,instance-scenario-status}
                  ...
    
    User program to interact with openmano
    
    positional arguments:
      {config,vnf-create,vnf-list,vnf-delete,scenario-create,scenario-list,scenario-delete,scenario-deploy,scenario-verify,instance-scenario-list,instance-scenario-delete,instance-scenario-status}
                            commands
        config              prints configuration values
        vnf-create          adds a vnf into the catalogue
        vnf-list            lists information about a vnf
        vnf-delete          deletes a vnf from the catalogue
        scenario-create     adds a scenario into the NFVO DB
        scenario-list       lists information about a scenario
        scenario-delete     deletes a scenario from the NFVO DB
        scenario-deploy     deploys a scenario
        scenario-verify     verifies if a scenario can be deployed (deploys it and
                            deletes it)
        instance-scenario-list
                            lists information about a scenario instance
        instance-scenario-delete
                            deletes a scenario instance (and deletes all VM and
                            net instances in VIM)
        instance-scenario-status
                            show the status of a scenario instance
    
    optional arguments:
      -h, --help            show this help message and exit
      --version             show program's version number and exit

You can get additional help for each command by running:

     openmano <command> help

##General commands##

    openmano -h|--help            # show help message and exit
    openmano --version            # show program's version number and exit
    openmano config               # prints configuration values

##Setting environment variables##


##VNFs##

##Network scenario descriptor##

##Running instances##


#<a name="openmano-server"></a>openmano server#

##<a name="openmanod.cfg"></a>openmanod.cfg##
    #HTTP Server parameters (MANO API)
    http_host: 0.0.0.0                    # IP address where openmano is listening (by default, 0.0.0.0 means that it will listen in all interfaces)
    http_port: 9090                       # General port where openmano is listening (by default, 9090)
    http_admin_port: 9095                 # Admin port where openmano is listening (when missing, no administration server is launched)
    
    #database parameters
    db_host: localhost                    # by default localhost
    db_user: mano                         # DB user
    db_passwd: manopw                     # DB password
    db_name: mano_db                      # Name of the MANO DB
    
    #other MANO parameters
    vnf_repository: /home/user/workspace/openmano/openmano/vnfrepo   # Folder where the VNF descriptors will be stored 
    
#NFV Descriptors#

##VNF Descriptor (VNFD)##

##Network Scenario Descriptor (NSD)##
