**Can I use compute nodes with Core i3, i5 or i7 processors or AMD processors?**

Host addition is managed by openvim module using the command "openvim host-add [file]":

* *Automatic host addition*. If you don't include a file, you should answer the questions and then openvim will try to add the host automatically, getting the parameters directly from the host.
* *Manual host addition*. If the file is included, the file describes the internal architecture of the host and the appropriate parameters. You could follow the examples provided with the code.

Manual host addition should work with any processor as long as the host file is appropriately written.

Automatic host addition has been tested with servers based on Xeon E5 Intel processors with Ivy Bridge architecture. No tests have been carried out with Intel Core i3, i5 and i7 families or AMD processors, so there are no guarantees that the automatic host addition will be seamless.