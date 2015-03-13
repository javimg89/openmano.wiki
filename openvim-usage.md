#Table of Contents#
* [openvim client](#openvim-client)
* [openvim server](#openvim-server)

#<a name="openvim-client"></a>openvim client#

##Getting help##

    $ ./openvim --help
    usage: openvim [-h] [--version]
               {config,image-list,image-delete,image-edit,image-create,vm-list,vm-delete,vm-edit,vm-create,port-list,port-delete,port-edit,port-create,host-list,host-delete,host-edit,host-create,net-list,net-delete,net-edit,net-create,flavor-list,flavor-delete,flavor-edit,flavor-create,tenant-list,tenant-delete,tenant-edit,tenant-create,vm-shutdown,vm-start,vm-rebuild,vm-reboot,vm-createImage,port-attach,port-detach}
               ...
    
    User program to interact with OPENVIM
    
    positional arguments:
      {config,image-list,image-delete,image-edit,image-create,vm-list,vm-delete,vm-edit,vm-create,port-list,port-delete,port-edit,port-create,host-list,host-delete,host-edit,host-create,net-list,net-delete,net-edit,net-create,flavor-list,flavor-delete,flavor-edit,flavor-create,tenant-list,tenant-delete,tenant-edit,tenant-create,vm-shutdown,vm-start,vm-rebuild,vm-reboot,vm-createImage,port-attach,port-detach}
                        commands
    config              prints configuration values
    image-list          lists information about images
    image-delete        delete one or several images
    image-edit          edit one or several images
    image-create        create a new image
    vm-list             lists information about servers
    vm-delete           delete one or several servers
    vm-edit             edit one or several servers
    vm-create           create a new server
    port-list           lists information about ports
    port-delete         delete one or several ports
    port-edit           edit one or several ports
    port-create         create a new port
    host-list           lists information about hosts
    host-delete         delete one or several hosts
    host-edit           edit one or several hosts
    host-create         create a new host
    net-list            lists information about networks
    net-delete          delete one or several networks
    net-edit            edit one or several networks
    net-create          create a new network
    flavor-list         lists information about flavors
    flavor-delete       delete one or several flavors
    flavor-edit         edit one or several flavors
    flavor-create       create a new flavor
    tenant-list         lists information about tenants
    tenant-delete       delete one or several tenants
    tenant-edit         edit one or several tenants
    tenant-create       create a new tenant
    vm-shutdown         perform this action over the virtual machine
    vm-start            perform this action over the virtual machine
    vm-rebuild          perform this action over the virtual machine
    vm-reboot           perform this action over the virtual machine
    vm-createImage      creates a snapshot of the virtual machine disk into a
                        new image
    port-attach         connect a port to a network
    port-detach         removes a port from a network


    optional arguments:
      -h, --help            show this help message and exit
      --version             show program's version number and exit
You can get additional help for each command by running:

     openvim <command> --help
##General commands##
    openvim -h|--help            # show help message and exit
    openvim --version            # show program's version number and exit
    openvim config               # prints configuration values
##Setting environment variables##

The easiest way to extract this information is from the configuration file openvim server is using (openvim.cfg)

    openvim config file.cfg      # extract and prints de configuration variables
      export OPENVIM_PORT=8081
      export OPENVIM_ADMIN_PORT=8085
      export OPENVIM_TENANT=fc7b43b6-6bfa-11e4-84d2-5254006d6777
      export OPENVIM_HOST=10.95.164.245

Then you can copy and execute the export commands directly in the shell. Also you can add this lines directly to your .bashrc for automatic configuration:

    openvim config file.cfg >> /home/${USER}/.bashrc

##Tenants management##

##Hosts management##
Adding a Host is can be a bit tedious, but you do not have problem using this instructions:

TO COMPLETE
- kvm-quemu, libvirt check
- host ranking cat /proc/cpuinfo
- openflow pci_ports_correspondence
- ssh kesys authoritation
- bridge ifaces
- image folder
- target folder
- local_hostinfo.yaml   

##Images management##

##Flavors management##

##Networks management##

##Ports management##

##Instances management##


#<a name="openmano-server"></a>openvim server#

##<a name="openvimd.cfg"></a>openvimd.cfg##

    #Miscellaneous
    #test_mode: true                                 # Used for testing http API and database without connecting to host or to OFC (by default, false) 
    
    #Openflow controller information
    of_controller_ip: 127.0.0.1                      # IP address where the Openflow controller (floodlight) is listening
    of_controller_port: 7070                         # TCP port where the Openflow controller is listening (REST API server)
    of_controller_dpid: '00:01:02:03:04:05:06:07'    # Openflow Switch identifier (put here the right number)
    of_controller_nets_with_same_vlan: true          # (by default, true)
    
    #Server parameters
    http_host: localhost                 # IP address where openvim is listening (by default, localhost)
    http_port: 8080                      # General port where openvim is listening (by default, 8080)
    http_admin_port: 8085                # Admin port where openvim is listening (when missing, no administration server is launched)
    
    #database parameters
    db_host: localhost                   # by default localhost
    db_user: vim                         # DB user
    db_passwd: vimpw                     # DB password
    db_name: vim_db                      # Name of the VIM DB
    
    #host parameters
    image_path: "/opt/VNF/images"        # Folder where the VNF images are located
    
    #testing parameters
    tenant_id: fc7b43b6-6bfa-11e4-84d2-5254006d6777     # Default tenant identifier for testing
    
    #host bridge interfaces for networks
    # Openvim cannot create bridge networks automatically, in the same way as other CMS do.
    # Bridge networks need to be pre-provisioned on each host and Openvim uses those pre-provisioned bridge networks.
    # Openvim assumes that the following bridge interfaces have been created on each host, appropriately associated to a physical port.
    # The following information needs to be provided:
    #    - Name of the bridge (identical in all hosts)
    #    - VLAN tag associated to each bridge interface
    #    - The speed of the physical port in Gbps, where that bridge interface was created
    # For instance, next example assumes that 11 bridges have been created on each host:
    #    - 10 bridges using vlans 2001 to 2010, associated to a 1Gbps physical port
    #    - 1 bridge using vlan 3001, associated to a 10Gbps physical port
    bridge_ifaces:
       #name:      [vlan, speed in Gbps]
       virbrMan:   [2001, 1]
       virbrMan2:  [2002, 1]
       virbrMan3:  [2003, 1]
       virbrMan4:  [2004, 1]
       virbrMan5:  [2005, 1]
       virbrMan6:  [2006, 1]
       virbrMan7:  [2007, 1]
       virbrMan8:  [2008, 1]
       virbrMan9:  [2009, 1]
       virbrMan10: [2010, 1]
       virbrData1: [3001, 10]
