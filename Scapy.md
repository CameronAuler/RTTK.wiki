Scapy is a Python module imported as `scapy.all` that has many different functionalities. In addition to the `ARP` scan functionality in the Net Scan tool, Scapy also provides so many other things such as sending invalid frames, injecting [802.11 action frames](https://community.arubanetworks.com/blogs/gstefanick1/2020/10/20/80211-action-frames), VLAN hopping, ARP cache poisoning and more. This amazing tool is also very easy to understand and allows for easy manipulation and collection of packets over networks. In addition to this, it also already has pre-programmed output parsing to allow programmers to easily understand the output. However, Scapy also offers raw data output which was used for the `ARP` scan functionality of Net Scan so that a custom output could be created for that tool.

![](https://github.com/CameronAuler/RTTK/blob/eced68a602b3b2e80299e78f22bf54e10d1521e1/ARP%20scanner.png)

What the script above does is it accesses the ARP table for the Network and retrieves the entries associated with a specific network or host address and their corresponding MAC addresses. The important thing to note about Scapy is that it does not have multi-threading, but it is fast nonetheless. It uses an `ARP` broadcast message to update the ARP table for the current host and then retrieves the data for the ARP table that was just updated.

Scapy can also be used to detect scans that were run against a network or host and it is also able to access specific network device information connected to MAC addresses that are associated with hosts on the network.

## Resources
- [Scapy: All-in-One Networking Tool](https://resources.infosecinstitute.com/topic/scapy-all-in-one-networking-tool/)
- [ARP info](https://afteracademy.com/blog/what-is-arp-and-how-does-it-work/)
- [How to Detect ARP Spoof Attack using Scapy in Python](https://www.thepythoncode.com/article/detecting-arp-spoof-attacks-using-scapy)
- [ARP Cache Poisoning using Scapy](https://medium.datadriveninvestor.com/arp-cache-poisoning-using-scapy-d6711ecbe112)