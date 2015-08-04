**This article contains specific instructions to configure a compute node, ready for NFV data plane workloads, based on a Ubuntu 14.04 LTS Linux system.**

In order to apply the configuration, you can do it automatically by using a script that performs all actions apart from BIOS configuration and user key sharing. This script is **only for Ubuntu 14.04 LTS**.

    wget https://raw.githubusercontent.com/nfvlabs/openmano/master/scripts/configure-compute-node-UBUNTU14.04.sh
    chmod +x ./configure-compute-node-UBUNTU14.04.sh
    sudo ./configure-compute-node-UBUNTU14.04.sh <user> <iface>

The [general guidelines](https://github.com/nfvlabs/openmano/wiki/Compute-node-configuration) mostly apply to compute nodes based on UBUNTU 14.04. The main differences are enumerated below.

#IOMMU TLB cache support#
- No action related to the kernel is required since Ubuntu 14.04 LTS includes a kernel version with support of huge page TLB cache in IOMMU.

#Huge pages reservation#
  - Enable the number of desired hugepages in the grub command line, adding the number of required hugepages

        hugepages=24 (reserves 24GB)

#<a name="pre-provision-of-linux-bridges"></a>Pre-provision of Linux bridges#
The network configuration files are different in Ubuntu in comparition with RHEL7.1/CentOS7.1. The example of the [general guidelines](https://github.com/nfvlabs/openmano/wiki/Compute-node-configuration) must be changed to accomodate the Ubuntu way to configure the network:

For example, to create a bridge associated to the physical "em1" vlan 1111 interface, it is required to add three entries per bridge at **/etc/network/interfaces** file:

    auto em1
    iface em1 inet static
            mtu 9000

    auto em1.1111
    iface em1.1001 inet static
            mtu 9000

    auto virbrManX
    iface virbrManX inet static
            bridge_ports em1.1111
            mtu 9000

The name of the bridge and the VLAN tag can be different. In case you use a different name for the bridge, you should take it into account in 'openvimd.cfg'.

#Disable Apparmor#

  Ubuntu haves a secutity feature that blocks the access to some machine resources. One of the problems with it is that apparmor prevents the access to the hugepages by libvirt. To avoid this problem deactivate apparmor:

      /etc/init.d/apparmor stop
      update-rc.d -f apparmor remove
