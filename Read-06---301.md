# Network Address Translation (NAT)

The idea of NAT is to allow multiple devices to access the Internet through a single public address.
**Network Address Translation (NAT)** is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts.
### Why mask port numbers ?   
Suppose, in a network, two hosts A and B are connected. Now, both of them request for the same destination, on the same port number, say 1000, on the host side, at the same time. If NAT does only translation of IP addresses, then when their packets will arrive at the NAT, both of their IP addresses would be masked by the public IP address of the network and sent to the destination. Destination will send replies to the public IP address of the router. Thus, on receiving a reply, it will be unclear to NAT as to which reply belongs to which host (because source port numbers for both A and B are the same). Hence, to avoid such a problem, NAT masks the source port number as well and makes an entry in the NAT table. 

### NAT inside and outside addresses – 
* **Inside local address** – An IP address that is assigned to a host on the Inside (local) network. The address is probably not an IP address assigned by the service provider i.e., these are private IP addresses. This is the inside host seen from the inside network. 
* **Inside global address** – IP address that represents one or more inside local IP addresses to the outside world. This is the inside host as seen from the outside network. 
* **Outside local address** – This is the actual IP address of the destination host in the local network after translation. 
* **Outside global address** – This is the outside host as seen from the outside network. It is the IP address of the outside destination host before translation. 

### Network Address Translation (NAT) Types

* **Static NAT** – In this, a single unregistered (Private) IP address is mapped with a legally registered (Public) IP address i.e one-to-one mapping between local and global addresses. This is generally used for Web hosting. These are not used in organizations as there are many devices that will need Internet access and to provide Internet access, a public IP address is needed. 
Suppose, if there are 3000 devices that need access to the Internet, the organization has to buy 3000 public addresses that will be very costly. 

* **Dynamic NAT** – In this type of NAT, an unregistered IP address is translated into a registered (Public) IP address from a pool of public IP addresses. If the IP address of the pool is not free, then the packet will be dropped as only a fixed number of private IP addresses can be translated to public addresses. 
Suppose, if there is a pool of 2 public IP addresses then only 2 private IP addresses can be translated at a given time. If 3rd private IP address wants to access the Internet then the packet will be dropped therefore many private IP addresses are mapped to a pool of public IP addresses. NAT is used when the number of users who want to access the Internet is fixed. This is also very costly as the organization has to buy many global IP addresses to make a pool. 

* **Port Address Translation (PAT)** – This is also known as NAT overload. In this, many local (private) IP addresses can be translated to a single registered IP address. Port numbers are used to distinguish the traffic i.e., which traffic belongs to which IP address. This is most frequently used as it is cost-effective as thousands of users can be connected to the Internet by using only one real global (public) IP address. 

### Port Fowarding

There’s another type of network address translation you may find on your routers called port forwarding. This allows someone on the outside to gain access to the devices that you might have on the inside of your network. So if you’re hosting your own web server or gaming server and that device has a private IP address, you’ll use port forwarding to be able to take the external communication and allow it access to that internal private IP.

### Advantages of NAT – 
 
* NAT conserves legally registered IP addresses. 
* It provides privacy as the device’s IP address, sending and receiving the traffic, will be hidden. 
* Eliminates address renumbering when a network evolves. 


### Disadvantage of NAT – 
 
* Translation results in switching path delays.  
* Certain applications will not function while NAT is enabled.  
* Complicates tunneling protocols such as IPsec.  
* Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 
 

## Common Network Types

* **LAN** (Local Area Network)
* **WLAN** (Wireless LAN)
* **MAN** (Metropolitan Area Network)
* **WAN** (Wide Area Network)
* **CAN** (Campus Area Network)
* **NAS** (Network Attached Storage)
* **SAN** (Storage Area Network)
* **PAN** (Personal Area Network)







