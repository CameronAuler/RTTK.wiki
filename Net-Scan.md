The Net Scan tool utilizes Python Network/Socket programming along with the Python Scapy package to scan networks for hosts and scan hosts for open ports and their corresponding services. Similar to Nmap Net Scan supports numerous types of scans that users can use to better understand target networks and possible footholds on target systems.

***Originally the Python Nmap module was going to be used for Net Scan, but there were some dependency issues with the code and it was not successfully implemented in Net Scan. We decided to learn how to manually create each of the types of scans to get a better understanding of what the scans actually do.***

## TCP Scan
The ***TCP scan*** utilizes the TCP protocol to attempt to establish a 3-way handshake with each port on the target system. By using Python multi-processing, specifically the [thread pooling](https://github.com/CameronAuler/RTTK/wiki/Multi-threading) functionality, the TCP scan is exponentially faster than using individual threads like most other TCP scans.

***While multi-threading is set up for Net Scan, adjustments were made to the thread pooling function which resulted in bugs related to the TCP scan working with multi-threaded functionality. We are currently working on fixing these bugs.***

The Net Scan TCP scan takes a host address such as `10.0.0.215` and a range of ports such as `0-10000`. Eventually, different optional flags will be included that will allow users to further customize scans. These flags will include a service flag which will combine the TCP scan and the service scan as one result, a verbosity flag, a timeout flag to control the length of the connection timeout, and more.

Example Command: `python3 rttk.py ns tcp 10.0.0.215 0-10000`

## Service Scan
The ***Service Scan*** gives the service that each port in a given scan is using. It is run in addition to the TCP scan in which case it uses the `getservbyport()` function. This function searches specific identifiers within the response to the TCP handshake initiated by the scan against a database of previously recorded identifiers. This function works similarly to the Nmap service scan.

***The service scan works, however, there is a bug within the code where some ports are not scanned. We are currently working to fix this bug.***

## Arp Scan
The ***ARP Scan*** utilizes the ARP protocol to attempt to request arp information about a specific target or an entire network. Our current code utilizes the Python [Scapy module](https://github.com/CameronAuler/RTTK/wiki/Scapy) which is incredibly fast and efficient. The ARP scan returns active hosts on a network and/or it can identify the MAC addresses of specific hosts.

Example Network Command: `python3 rttk.py ns arp 10.0.0.0/24`

Example Host Command: `python3 rttk.py ns arp 10.0.0.215`

## Future Plans
There are more scans and utilities such as a UDP scan and the flags mentioned earlier that we plan on implementing in the future. As of right now, we are focussing on expanding the number of tools that we have and also keeping documentation up to date. This takes precedence over updating our current tools because we want to make te RTTK project more of an actual toolkit rather than just a small collection of a few tools.

## Resources
- [Python Network Scanner](https://www.tutorialspoint.com/python_penetration_testing/python_penetration_testing_network_scanner.htm)
- [Finding a service name, given the port and protocol](https://subscription.packtpub.com/book/networking-and-servers/9781786463999/1/ch01lvl1sec06/finding-a-service-name-given-the-port-and-protocol)
- [Getservbyport() - Get Service Name From Port Number Using Python](https://pythontic.com/modules/socket/getservbyport)
- [Scapy Examples](https://www.programcreek.com/python/example/103593/scapy.all.srp)
- [Scapy Video](https://www.youtube.com/watch?v=INyRpQzEEbc)