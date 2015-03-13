Welcome to the openmano wiki!

#Description#

**OpenMANO** is an open source project that provides a practical implementation of the reference architecture for Management & Orchestration under standardization at ETSI’s [NFV ISG](http://www.etsi.org/deliver/etsi_gs/NFV/001_099/002/01.01.01_60/gs_NFV002v010101p.pdf). It consists of three main SW components:

- **openvim**: reference implementation of an NFV VIM (Virtualised Infrastructure Manager). It interfaces with the compute nodes in the NFV Infrastructure and an openflow controller in order to provide computing and networking capabilities and to deploy virtual machines. It offers a northbound interface, based on REST ([openvim API](http://github.com/nfvlabs/openmano/blob/master/docs/openvim-api-1.0.pdf "openvim API")), where enhanced cloud services are offered including the creation, deletion and management of images, flavors, instances and networks. The implementation follows the recommendations in [NFV-PER001](http://www.etsi.org/deliver/etsi_gs/NFV-PER/001_099/001/01.01.02_60/gs_NFV-PER001v010102p.pdf "ETSI NFV PER001"). 
- **openmano**: reference implementation of an NFV NFVO (Network Functions Virtualisation Orchestrator). It interfaces with an NFV VIM through its API and offers a northbound interface, based on REST ([openmano API](http://github.com/nfvlabs/openmano/blob/master/docs/openmano-api-1.0.pdf "openmano API")), where NFV services are offered including the creation and deletion of VNF templates, VNF instances, network service templates and network service instances.
- **openmano-gui**: web GUI to interact with openmano server, through its northbound API, in a friendly way. 

Check how easy is to use openmano in the following [video]().

#Full documentation
- [Getting started](http://github.com/nfvlabs/openmano/blob/master/docs/getting-started.md "getting started")
- [openmano usage manual](http://github.com/nfvlabs/openmano/blob/master/docs/openmano-usage.md "openmano usage manual")
- [openvim usage manual](http://github.com/nfvlabs/openvim/blob/master/docs/openvim-usage.md "openvim usage manual")
- [openmano API](http://github.com/nfvlabs/openmano/blob/master/docs/openmano-api-1.0.pdf "openmano API")
- [openvim API](http://github.com/nfvlabs/openmano/blob/master/docs/openvim-api-1.0.pdf "openvim API")

#License
Check the [License](http://github.com/nfvlabs/openmano/blob/master/LICENSE.txt) file.

#Contact
For bug reports or clarification, contact [nfvlabs@tid.es](mailto:nfvlabs@tid.es "nfvlabs")
