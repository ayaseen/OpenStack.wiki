## **Welcome to the OpenStack wiki!**

In this guide We will install **OpenStack Neuton (RDO release)** on 4 nodes (control, network, 2 computes) and in additional 2 **Ceph's** nodes for **OpenStack** storage (images, volumes, nova), also we will use **VXLAN** as a default for internal communications.

### Environment overview:
* Control node public IP (_eth0_): 99.222.111.30
* Network node (Neutron) public IP (_eth0_): 99.222.111.31
* Compute01 node public IP (may consider management network)(_eth0_): 99.222.111.32
* Compute01 node public IP (may consider management network)(_eth0_): 99.222.111.33
* Ceph node osd01 public IP (_eth0_): 99.222.111.34
* Ceph node osd02 public IP (_eth0_): 99.222.111.35
* Private network named eth0.100 will explain later.

Note: we use only one NIC lan port with vlan configuration to support as much as require.

![](https://github.com/ayaseen/OpenStack/blob/master/OpenStack.png?raw=true)


