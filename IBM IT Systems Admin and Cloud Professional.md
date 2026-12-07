*Course link: https://www.coursera.org/specializations/ibm-it-systems-administration-and-cloud-operations

# IBM IT Systems Administration and Cloud Operations Professional Certificate
## Foundations of IT Systems Administration
#### Module 1: Read and Inventory an Environment / "What do we have?"

The "IT Estate" includes all technology assets and resources an organization owns and/or uses to support its operations. This can include: servers, PCs, networking devices, software, cloud services, storage and virtualization and security controls. 

Three defining questions will help us structure an unfamiliar estate:
1. What counts as an asset?
2. Who owns it?
3. Where does the boundary end?

When faced with an unfamiliar and undefined estate:
* Define the boundaries of the estate so that the data collected is subjective.  
* Define each asset as a single item in an environment that can be told apart from any other item and pointed at on its own.
* Define discovery routes and blind spots. Which routes are available and what can they possible miss? 
* Define accountable roles, as in who is responsible for assets within the company. Defining owners provides crucial context and accountability. 

**Asset**: A single thing in the environment that can be told apart from every other thing and pointed out on its own: a host, a service, a volume, an application.
* Each asset needs identifying details such as version, address, or associated system.
* Assets may be counted by different approaches, but the approach must be chosen before the count begins. 

**Asset owner**: The role accountable for the asset, what it does, its condition and the decisions surrounding it. Not necessarily the heaviest user of the asset nor the budget that purchased it. 

**Discovery**: Any method by which you learn that something in the environment exists. Every method has a matching blind spot. 
* Self-reporting systems can only identify assets that are switched on and reachable. 
* Platform inventories can only identify assets visible within that platform.
* Purchase records can only identify assets tracks through purchases. 
* Handover notes can only identify prior recorded knowledge.

**Scope boundaries**: Define which parts of an organization are included in an inventory. May identify a physical site, a platform or tech stack, an environment, or a category of assets. 
* The scope boundary must be defined before counting begins.
* An inventory's boundary should be defined in a single boundary statement. An example is "the inventory covers every device issued to full-time employees, and excludes devices issued to contractors and visitors". 

Th inventory register should contain these 6 essential fields:
* Name, platform, ID, date, function, owner. 
___

#### Module 2: Servers, Services, Clients and Network Basics / "How does it all communicate?

Five questions to diagnose any connection:
* Which client is affected?
* What name does it use -- and does it resolve correctly?
* Can traffic reach the host and port?
* Is the service listening?
* Which conditions are checked vs. still unknown?

There are a number of reasons a page can fail to load:
* DNS Failure
* Unreachable Address
* Firewall Block
* No Service Answer

Quick terminology:
* **Host** --> The machine itself, physical or virtual. A host has an IP address.
* **Service** --> A program running on a host. One host can run many services. 
* **Server** --> A host that provides services.
* **Client** --> The device/program that makes a request. 
* **Listening service** --> A service waiting for connections on a specific port. 
* **Port** --> Number identifying which service on a host gets traffic. 
>  IP is the building, port is the apartment.
* **Protocol** --> Agreed upon rules for the conversation. 
	* TCP -> Reliable, connection-based.
	* UDP -> Fast, no guarantee of accuracy.
* **Name resolution** --> Turning a website name (URL) into an IP address.
* **DNS (Domain Name System)** --> The system that transmutes name resolutions.
* **Layered thinking**: Every request passes through layers (name -> IP -> route -> firewall -> port -> service). This approach addresses each layer to figure out which layer failed and who can fix it. 
	* Does the name resolve and to the right IP?
	* Can the client reach that IP at all?
	* Is the firewall rule/zone blocking the port?
	* Is the service listening on the expected port?
	* Does the service respond correctly?
* Connectivity Record: A record of each condition checked, the result and any gaps still unresolved. 
	* Keep results separate: Host result, process result, listening result, client-side result. Colleagues should be able to repeat the diagnosis.
* **Client-server exchange**: A request from a client paired with an answer from a server. 
* **Acknowledgement**: The far end's answer to a client's opening connection request. 
	* No error message =/= acknowledgement. 
* Migrating a host from Windows to Linux or cloud can change a service's IP address, network, or name. 

**Common ports to memorize:**
| Port | Protocol | Service | Use
|--|--|--|--|
| 22 | TCP | SSH | Secure remote login and file transfer |
| 53 | UDP/TCP | DNS | Name resolution |
| 80 | TCP | HTTP | Unencrypted web traffic |
| 443 | TCP | HTTPS | Encrypted web traffic |
| 445 | TCP | SMB | Windows File Sharing |
| 3389 | TCP | RDP | Remote Desktop (Windows) |
| 25 | TCP | SMTP | Sending emails |
| 67/68 | UDP | DHCP | Automated IP assignment |

> **Extra** - Learn and practice these networking commands: 
`nslookup` `ping` `telnet` `curl`

User reports  --> "Did it work?"
vs.
Monitoring reports --> "Is the service running?"
* Which client failed? 
* From which location? 
* Using which name? 
* Can others connect?

**Connectivity troubleshooting sequence (general guideline)**:
1. Physical/Link -> Is it plugged in? Is the Wi-fi connected?
2. Local IP config -> Run `ipconfig` to identify the IP address and port matches the intended address/port. 
3. Loopback -> Ping the host from the host itself to ensure the machine's own network stack works. 
4. Default gateway -> Ping the router. Is the local network reachable?
5. External IP -> Ping an external IP like `8.8.8.8`, is the outside network reachable?
6. DNS -> Ping or `nslookup` a hostname like `google.com`. If the IP works but the name fails, it's a DNS problem.
7. Path/application -> Use `tracert` or `traceroute` and check a specific port or service. 

**Questioning users productively:**
* Identify the exact URL or name the user entered. 
* Ask what exactly the user is seeing: a timeout, certificate warning, error page, or a blank page.
* Ask where the user is located for access: in office, at home, on a VPN?
* Identify if any nearby users are experiencing the same problem.

**Making an unfamiliar system describe itself:**
* Identify the host before actings.
* Confirm your working directory.
* Understand the command's purpose.
* Guiding frameworks:
	* NIST Control Catalog
	* Shell Documentation
* Host -> Account -> Directory -> Command -> Output

Quick terminology:
* **Shell:** The program that interprets the commands you type. 
	* Shells parse lines in order.
	* Shells only accept exact syntax.
	* Troubleshoot silence -> Run the command, interpret the silence, check your expectations.
* **Working directory:** The shell's current location in the file system.
* **Built-in:** A command the shell performs on its own without starting a separate program. 
	* `man` or `help` (Bash) or `Get-Help` (PowerShell)

<!--stackedit_data:
eyJoaXN0b3J5IjpbLTE3NTE2MzM2NDEsLTE2OTQyNDg4MTUsLT
E1NjIwNzk5NTEsLTc2MDY5Njg5NiwtMTMzNTIxMjcwNywtODI0
NzkwMzU5LC0yMDEyMzg5Nzc4LDE5NjU2MDY2NzksLTIwMTk2Nj
IxNjUsOTU0NDY2ODEwLDEyMDY2NzgzMzcsLTExMTc4MzQxNCw1
Mjk0MjQyNSwtMTk5MTYxNDA3LDExMjcxNjM1ODEsLTE1OTg5Mj
MwNyw5OTk1OTI1MDQsLTE4OTM3NzQ3NDgsMjg4OTc4NzA1LC0x
MzI0MzU0NzEzXX0=
-->