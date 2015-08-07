#Table of Contents#
* [Introduction](#openstack-intro)
* [Configure openmano controller](#openstack-openmano-config)
* [Configure openstack](#openstack-config)
* [Configuration](#configuration)
* [Getting started](#openstack-getting-started)
* [Pending issues](#openstack-pending)

#<a name="openstack-intro"></a>Introduction#

(DRAFT)

openMano component can use openstack as a VIM instead of openvim. 

Currently upon development/test in the [openstack branch](https://github.com/nfvlabs/openmano/tree/openstack "openstack branch"). Once tested it will be merged on the master branch. The python module that implements this functionality is **os_connector.py**. It uses openstack python clients

#<a name="openstack-openmano-config"></a>Configure openmano controller#

(DRAFT)

Python openstack clients are required in the server where openMano is running::

        #Ubuntu
        sudo apt-get install python-novaclient python-keystoneclient python-glanceclient python-neutronclient

        #Redhat, Centos
        yum install python-devel easy_install python-novaclient python-keystoneclient python-glanceclient python-neutronclient

Last version of openstack branch is needed in openMano:

        service-openmano stop       #stop all openmano components
        git checkout openstack      #if fails run 'git pull' first and retry
        ./openmano/openmano/database_utils/migrate_mano_db.sh
        service-openmano openmano start #openvim is not required when using openstack as a VIM 

#<a name="openstack-config"></a>Configure openstack#

(DRAFT)

Tested on RH OSP 6 (Red Hat Openstack Platform 6, based on Juno release).   

- Create tenant networks to be used as the control plane by the openmano scenarios (the example scenarios need a network called "default"). These networks must be "shared". If you need external connectivity, you have to connect this tenant network to a public network available in Openstack. For example if your public network is called "public", we can create a "default" tenant network and a router to connect it with the "public" network:

        neutron net-create default --shared
        neutron subnet-create default 192.168.222.0/24
        neutron router-create default-public
        neutron router-interface-add default-public <subnet-of-network-public>
        neutron router-interface-add default-public <subnet-of-network-default>

- Configure a dataplane network for connecting the SR-IOV interfaces (the example scenarios need it). TO COMPLETE.

- Configure compute nodes to use SR-IOV. TO COMPLETE.
		
- Provide a mechanism to connect the SR-IOV interfaces. As they will be connected to a provider network, neutron will not connect them. You can use a physical switch programmed to interconnect the vlan tags among them. Another solution is to use a ML2 openflow plugin (currently in beta).

- Create a valid tenant/user
You need to create a tenant/user with rights to create/delete images and flavors. One option is to use the admin tenant. The other is to change the flavor management policies of your tenant/user by changing at **/etc/nova/policy.json** 

        "compute_extension:v3:flavor-manage": ""

- Upload images. (optional). Openmano will create the needed images into openstack, but the process can take a long time. You can create manually the needed images. If so, it is very important to insert a "location"  key in the image metadata. Openmano uses this metadata instead of the name to localize the image. The "location" content of the image metadata must be the same of the "VNFC":"VNFC image" field in the openmano VNF descriptor. If you do not load the images manually, then openmano will use this location to load the image into openstack, so that this field must contain a reachable path or url. However if you will upload the image on openstack manually it is not necesary to be real path/url. 

        #If you upload from a local file:
        glance image-create --file=<file> --is-public=True --container-format=bare --name=<name> --disk-format=<qcow2, raw, ...>
        #If you download from the web, e.g. cirros:
        glance image-create --location="http://download.cirros-cloud.net/0.3.3/cirros-0.3.3-x86_64-disk.img" --is-public=True --container-format=bare --name=cirros-cloud --disk-format=qcow2
        
        #insert the location metadata:
        nova image-meta <name-or-uuid>  set location=<absoluete-path or url>

#<a name="openstack-getting-started"></a>Getting started#

See the script **/openmano/test/test_os.sh** (section "create")

- Create a tenant at openmano if it was not done before:

        ./scripts/service-openmano.sh openmano start
        ./openmano tenant-create mytenant-os --description=tenant-description
        #- Take the uuid and update the environment variable associated to the openmano tenant:
        export OPENMANO_TENANT=<obtained uuid> 

- Add openstack as a VIM for openmano:

        ./openmano datacenter-create  myos <OS_AUTH_URL> --type=openstack --config='<OS_CONFIG>'
        #OS_AUTH_URL is the url of openstack controller, e.g http:/openstack:35357/v2.0
        #OS_CONFIG (optional), put the name of the physical dataplane net, e.g.: 'network_vlan_ranges: sriov_net'
        	
        #Attach openstack tenant to this datacenter
        ./openmano datacenter-attach myos --user=<OS_USERNAME> --password=<OS_PASSWORD> --vim-tenant-name=<OS_TENANT_NAME> #optionally --vim-tenant-id=<OS_TENANT_ID>
        
        #Take the uuid and update the environment variable, needed when several  datacenters added:
        export OPENMANO_TENANT=<myos uuid>
        ./openmano datacenter-list                                 #must show 'myos' datacenter
        #incorporate shared nets
        ./openmano datacenter-net-update myos

- Create VNF, scenarios, deploy in the normal way, e.g. in the test:

        ./openmano vnf-create vnfs/examples/linux.yaml  --image-path=<image1>
        #--image-path is optional to use THIS image path instead of the one in the yaml file
        ./openmano vnf-create vnfs/examples/dataplaneVNF_2VMs.yaml --image-path=<image2,image3>
        ./openmano vnf-create vnfs/examples/dataplaneVNF3.yaml --image-path=<image4>
        	
        ./openmano scenario-create scenarios/examples/simple.yaml
        ./openmano scenario-create scenarios/examples/complex2.yaml
        
        ./openmano scenario-deploy simple simple-instance    #good luck :-)
        ./openmano scenario-deploy complex2 complex2-instance
	
#<a name="openstack-pending"></a>Pending issues#

(DRAFT)

- Currently, openstack has not any mechanism to connect PF (passthrough) ports, therefore when using openstack they need to be connected manually
- Currently there is not a mechanism to set the virtual PCI address at the VM in openstack
- Some of openmano core/paired hyperthreading requirements are not yet ready at openstack
- Openmano has not a implemented a mechanism to push user metadata at Virtual machines (and at VNF), as cloud init, configuration scripts, ...