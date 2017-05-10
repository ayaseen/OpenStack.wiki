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
* Centos 7.3

Note: we use only one NIC lan port with vlan configuration to support as much as require.
![](https://github.com/ayaseen/OpenStack/blob/master/OpenStack.png?raw=true)
* For more details on network configuration check the repository at [OpenStack Network](https://github.com/ayaseen/OpenStack).
* For ceph installation check this article [ceph 1.3](https://keithtenzer.com/2016/09/12/ceph-1-3-lab-installation-and-configuration-guide/) OR [ceph 2](https://keithtenzer.com/2017/02/03/red-hat-ceph-storage-2-0-lab-object-storage-configuration-guide/), and for ceph integration with OpenStack please look at my repository at [Ceph&OpenStack](https://github.com/ayaseen/Ceph-OpenStack)


## Openstack installations 
Before you start installation of OpenStack prerequisites must done on all nodes (OpenStack):

`# systemctl disable firewalld`

`# systemctl stop firewalld`

`# systemctl stop NetworkManager`

`# systemctl disable NetworkManager`

`# yum update -y`

`# reboot`

`# yum install -y centos-release-openstack-neuton`




