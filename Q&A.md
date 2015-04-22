**Can I use compute nodes with Core i3, i5 or i7 processors or AMD processors?**

Host addition is managed by openvim module using the command "openvim host-add [file]":

* *Automatic host addition*. If you don't include a file, you should answer the questions and then openvim will try to add the host automatically, getting the parameters directly from the host.
* *Manual host addition*. If the file is included, the file describes the internal architecture of the host and the appropriate parameters. You could follow the examples provided with the code.

Manual host addition should work with any processor as long as the host file is appropriately written.

Automatic host addition has been tested with servers based on Xeon E5 Intel processors with Ivy Bridge architecture. No tests have been carried out with Intel Core i3, i5 and i7 families or AMD processors, so there are no guarantees that the automatic host addition will be seamless.

**When I try deploying a network scenario, I get the following message: "No room at data center for allocating the server" What's the meaning?**

This means that there are not enough resources in the hosts to allocate all the VMs of a network scenario.

The error can also appear in 'test mode'. Although in test mode VMs are not deployed in the hosts, the resource orchestration is still done, so enough room is needed in any case. In test mode, you should have 'fake' hosts, like the ones provided as examples in the Getting Started guide:
    ./openvim host-add test/hosts/host-example0.json
    ./openvim host-add test/hosts/host-example1.json
    ./openvim host-add test/hosts/host-example2.json
    ./openvim host-add test/hosts/host-example3.json
