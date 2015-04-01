#Introduction#

This article contains the guidelines to configure a compute node for NFV, ready for data plane workloads. The server must be a Linux system (e.g. RedHat 7.0, CentOS 7.0, Ubuntu Server 14.04) with KVM, qemu and libvirt.

The main configuration that must be applied to the compute node are the following:

- Use kernel 3.14 or higher in order to support huge page TLB cache in IOMMU
- Enable IOMMU
- Enable 1G hugepages, and reserve enough hugepages for running the VNFs
- Isolate CPUs so that the host OS is restricted to run on the first core of each NUMA node.
- Enable SR-IOV
- Enable all processor virtualization features in the BIOS; 
- Enable hyperthreding in the BIOS (optional)

You can run the script for automatic configuration, tested upon RHEL7.1; but it is recomended to read carefully this page before running the script

        wget https://raw.githubusercontent.com/nfvlabs/openmano/master/scripts/configure-compute-node-RHEL7.1-v0.3.sh
        chmod +x ./configure-compute-node-RHEL7.1-v0.3.sh
        sudo ./configure-compute-node-RHEL7.1-v0.3.sh <user> <iface>

Next, a full description for the manual configuration is described:

#BIOS setup#
Ensure that virtualization options are active. You can check if currently active running

        egrep "(vmx|svm)" /proc/cpuinfo

It is recomended to active hyperthreading.

#IOMMU TLB cache support#
- Use kernel 3.14 or higher in order to support huge page TLB cache in IOMMU. In case you are using an older kernel, you should update your kernel. For instance, you can use the following kernel for RHEL7.0 (not needed for RHEL7.1):

        $ wget http://people.redhat.com/~mtosatti/qemu-kvm-take5/kernel-3.10.0-123.el7gig2.x86_64.rpm
        $ rpm -Uvh kernel-3.10.0-123.el7gig2.x86_64.rpm --oldpackage

#Enabling IOMMU#
- Enable IOMMU, by adding the following to the grub command line

        intel_iommu=on 

#Enabling 1G hugepages#
- Enable 1G hugepages, by adding the following to the grub command line

        default_hugepagesz=1G hugepagesz=1G
- Threre are several options to indicate the memory to reserve
  - At boot option, adding **hugepages=24** at grub, (reserves 24GB)
  - With a **hugetlb-gigantic-pages.service** for moderm kernels. You need to create a configuration file **/usr/lib/systemd/system/hugetlb-gigantic-pages.service** with this content

          [Unit]
          Description=HugeTLB Gigantic Pages Reservation
          DefaultDependencies=no
          Before=dev-hugepages.mount
          ConditionPathExists=/sys/devices/system/node
          ConditionKernelCommandLine=hugepagesz=1G
          
          [Service]
          Type=oneshot
          RemainAfterExit=yes
          ExecStart=/usr/lib/systemd/hugetlb-reserve-pages
          
          [Install]
          WantedBy=sysinit.target

    and set the huge pages at each numa node. For instance, in a system with 2 NUMA nodes, in case we want to reserve 4GB for the host OS (2GB on each NUMA node), and all remaining memory for hugepages:  

          totalmem=`dmidecode --type 17|grep Size |grep MB |gawk '{suma+=$2} END {print suma/1024}'`
          hugepages=$(($totalmem-4))
          echo $((hugepages/2)) > /sys/devices/system/node/node0/hugepages/hugepages-1048576kB/nr_hugepages
          echo $((hugepages/2)) > /sys/devices/system/node/node1/hugepages/hugepages-1048576kB/nr_hugepages

#CPU isolation#
- Isolate CPUs so that the host OS is restricted to run on the first core of each NUMA node, by adding the isolcpus field to the grub command line.

        isolcpus=1-9,11-19,21-29,31-39

    The exact CPU numbers might defer depending on the CPU numbers presented by the host OS. In the previous example, CPUs 0, 10, 20 and 30 are excluded because CPU 0 and its sibling 20 correspond to the first core of NUMA node 0, and CPU 10 and its sibling 30 correspond to the first core of NUMA node 1.    

#Enabling SR-IOV#
We assume that you are using Intel X520 NICs. In case you are using other NICs, the configuration might be different.

- Configure 8 virtual functions on each 10G network interface. A larger number can be configured if desired.

        for iface in `ifconfig -a | grep ":\ " | cut -f 1 -d":"| grep -v "_" | grep -v "\." | grep -v "lo"`
        do
            if [ `ethtool -i $iface| awk '($0~"driver"){print $2}'` == "ixgbe" ]; then
                #Create 8 SR-IOV per PF
                echo 0 >  /sys/bus/pci/devices/`ethtool -i $iface | awk '($0~"bus-info"){print $2}'`/sriov_numvfs
                echo 8 >  /sys/bus/pci/devices/`ethtool -i $iface | awk '($0~"bus-info"){print $2}'`/sriov_numvfs
            fi
        done

- Blacklist the ixgbevf module, by adding the following to the grub command line. This must be done after adding this host to the openvim, but not before. The reason for blacklisting this driver is because it causes that the vlan tag of broadcast packets are not properly removed when received by an SRIOV port  

        modprobe.blacklist=ixgbevf

#<a name="pre-provision-of-linux-bridges"></a>Pre-provision of Linux bridges#
Openmano relies on Linux bridges to interconnect VMs when there are no high performance requirements for I/O. This is the case of control plane VNF interfaces that are expected to carry a small amount of traffic.

A set of Linux bridges must be created on every host. Every Linux bridge must be attached to a physical host interface with a specific VLAN. In addition, a external switch must be used to interconnect those physical host interfaces. Bear in mind that the host interfaces used for data plane VM interfaces will be different from the host interfaces used for control plane VM interfaces.

The whole process for pre-provisioning the Linux Bridges is not documented yet.
