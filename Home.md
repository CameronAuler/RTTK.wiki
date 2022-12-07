The RTTK project, also known as the red team toolkit is the swiss army knife of hacking tools offering many capabilities including vulnerability and port scans, reverse shells, DNS enumeration, ARP poisoning, Man in the Middle, etc. The objective of the RTTK project is to provide quick access to essential tools for red team members to be able to maintain a high level of efficiency during their cyber excursions. Although, this tool may come in handy for a variety of different projects and jobs. For more information on each of the tools reference the document index below.

## Tool Documentation Index
| **Tool** | *Tool Description* | *Tool Status* |
| -------- | ------------------ | ------------- |
| [[ Net Scan ]] | *Network and host scanner with support for multiple different protocols currently including `ARP` and `TCP`. UDP will be added along with other features including a service scan which is currently in development.* | Near Completion |
| [[ Dnum ]] | *DNS enumeration utility that retrieves DNS information about IPs, domain names, and DNS exfiltration. Allows users to identify hostnames and domains in a target network.* | Near Completion |
| [[ Brutus ]] | *Brute force for `SSH`, `FTP`, `SMTP`, etc. Similar to John the Ripper, this tool can be run against authentication services to determine information about the services/backend and find potential active credentials.* | In Progress |
| [[ Squeegee ]] | *Web/text crawling, web/text scraping. similar to the `cewl` utility except it will be more accurate with keyword identification and word list generation.* | In Progress |
| [[ Crack ]] | *Password cracking, unhashing, unshadowing, wordlist generation. Users will be able to do anything in terms of hashing, hash cracking, and password manipulation.* | Started |
| [[ Proxy Pong ]] | *Proxy rotation, bounces Connection between proxies. Allows users to stay anonymous during cyber excursions.* | Started |
| [[ Vscan ]] | *Vulnerability scanner that can scan code, `SSH`, web, `SCP`, and other services. This tool will support scans for numerous types of vulnerabilities, however, we cannot cover every situation so we plan on having this tool accept user scripts and payloads to do custom scans against specific targets.* | Not Started |
| [[ Sinject ]] | *SQL/command injection and general command injection functionality. This tool is similar to SQL map except it will cover a lot more than just SQL injection.* | Not Started |

## Feature Documentation Index
| **Feature** | *Feature Description* | *Feature Status* |
| ----------- | --------------------- | ---------------- |
| [[ CLI Functionality ]] | *RTTK can be used by referencing the RTTK tools directly and passing arguments to the system CLI. We plan on having `.deb` file support for quick installation and ease of use. Instead of inputting a command such as `python3 rttk.py ns TCP 10.0.0.215 0-1000` users will be able to shorten the command to `rttk ns TCP 10.0.0.215 0-1000`.* | Completed |
| [[ Shell Functionality ]] | *For new users or for users who require guidance while using the RTTK project, running the RTTK command without any other flag inputs will run an embedded shell in the system CLI which will show menus, available tools, and documentation.* | Completed |
| [[ Multi-threading ]] | *The multi-threading feature of RTTK disperses tool processes to multiple active threads making tools much faster and much more efficient with both time and processing power.* | Completed |
| [[ Notes ]] | *The notes functionality will allow users to save any loot that they find directly to an organized directory where RTTK will format results in an organized and easily readable format. This will make collecting loot more efficient and it will all be stored in one directory where it can easily be referenced for reports or for later use.* | Started |
| [[ Custom Tool Plugins ]] | *RTTK will not have every tool that red team members need for every situation. The tool plugins feature will allow users to create their own Python tools using a specific structural format that will allow them to add the tool to their RTTK environment.* | Not Started |

## Functionality Documentation Index
| **Functionality** | *Functionality Description* | *Functionality Status* |
| ----------- | --------------------- | ---------------- |
| [[ RTTK Tools Package ]] | *While the RTTK tools are neatly organized within the RTTK application structure, the tools themselves can be used on a stand-alone basis which is why they are contained within their own separate Python package in the RTTK Project.` | Completed |
| [[ Application Structure ]] | *Documentation on Menu navigation, command hierarchy, and tool operations. Everything the user needs to know about how the RTTK project works.* | Completed |
| [[ Compatability and Installation ]] | *Documentation on RTTK installation and system/environment dependencies. Everything the user needs to make the RTTK project code function properly.* | started |

## Other Documentation
| Name | Description |
| ---- | ----------- |
| [[ Resources ]] | *All of the resources that were used to create the RTTK including mostly videos but also articles about Python functionality and capability relating to specific cybersecurity topics or actions.* |
| [[ Troubleshooting ]] | *All of the problems we encountered while developing the RTTK and how we fixed them.* |