Welcome to the armTemplates wiki!

# ** Vnet  deployment using JSON templates**
Last edited: 27/04
### Introduction
VPC (Virtual Private Cloud) in AWS is a virtual network and associated sub networks dedicated to a subscription which in Azure defined as Virtual  Network (Vnet) and subnets. For the Tentixo VPC design we are following several principle 
     - One VPC per needed Environment
     - Following a standard naming system
     - Forming groups of Environments for the same user, service and network for stability.
     - One NSG (Network security groups) or FW (Firewall) per NW  (Network) and per Srv (Server).
     - Separating internet facing (IF) and non internet facing (NIF) services.
     - Implementing IPv6 for all services and all NW
     - Making VPC /Vnet (Azure) easily understandable for administrators and users, So that they can understand where or which environment they are working just looking at the IP address.
### Defining the Vnet and Subnets name
In Tentixo VPC, we have two environments for our Vnet which is placed in no availability zone.  'Vnet-txo-prod' is for the production environment and 'vnet-txo-test'  is for the test environment. Our sub nets name for the prod environment are as below-
 
'nw-prod-if-proch' for the porch network
'nw-prod-if-vpn' for the Vpn connectivity with internet facing
'nw-prod-if-web' for the internet facing web services
'nw-prod-if-app' for the internet facing app services
'nw-prod-nif-web' for the non internet facing web services
'nw-prod-nif-app' for the non internet facing app services
'nw-prod-nif-db' for database services that should only access from Web and App services (if and nif)
'nw-prod-nif-coop' for co operative services like shared storage or disk
'nw-prod-nif-infrasec' for services like AD, DNS and internal certificates
'nw-prod-nif-siem' for management and monitoring services
For the test environment the naming is same except 'prod' we use 'test' to define the names
 
'nw-test-if-proch' for the porch network
'nw-test-if-vpn' for the Vpn connectivity with internet facing
'nw-test-if-web' for the internet facing web services
'nw-test-if-app' for the internet facing app services
'nw-test-nif-web' for the non internet facing web services
'nw-test-nif-app' for the non internet facing app services
'nw-test-nif-db' for database services that should only access from Web and App services (if and nif)
'nw-test-nif-coop' for co operative services like shared storage or disk
'nw-test-nif-infrasec' for services like AD, DNS and internal certificates
'nw-test-nif-siem' for management and monitoring services
### Defining Network Address
According to Tentixo principle, the network ip should be assigned by following a standard so that admin or geek can easily understand which environment and which network he is maintaining or working with, and not get confused the mess with mixed ip address environment.  Suppose en environment has several subnets and each subnets have web, app, db and DNS servers. If the database server in one subnet get some problem or need to do some maintenance then it very likely that admin can make mistake of working on wrong server in another sub net.  
Keep the problems in consideration, in Tentixo we group up the servers in a particular subnets with specific ip address according to their services. It also help us to configure Network security groups and its rules, so we get more security through out the hole network and better performance. 
 
IP address for the VPC is define as '10.XXX.0.0/16 where the 'XXX'  or second octet is used for network separation as below
 
Range	Use
0-27	<free 1>
28-99	Prod
100-127	<free 2>
128-199	Test
200-249	<free 3>
250.XXX	Link NW Open VPN
251-255	<free 3>
 
Here the lower range is for the production environment and the upper range is used for test environment.
For example our ip for the prod environment is
 
                       10.37.0.0 / 16
 
and our test environment ip address is
 
                       10.137.0.0 / 16
 
For the sub nets we define the network ip as '10.XXX.YYY.0 / 24' where 'YYY' or third octet is used for separation of the network 
 
Type	Last digit
link nets	0
porch, raw internet	1
vpn, filtered internet	2
web	3
app	4
db	5
coop	6
siem, ids	7
infrasec	8
mgmt, tech	9
 
For example if want to define a sub net for the internet facing application in the test environment then the IP will be
                           10.137.3.0/24
 
According to our standard network principle our test cloud environment will be as follow
 
 
 Network Name	IP address
nw-test-if-proch
10.137.1.0/24
nw-test-if-vpn	10.137.2.0/24
nw-test-if-web	
10.137.3.0/24
nw-test-if-app	10.137.4.0/24
nw-test-nif-web	10.137.33.0/24
nw-test-nif-app	10.137.34.0/24
nw-test-nif-db
10.137.35.0/24
nw-test-nif-coop	10.137.36.0/24
nw-test-nif-infrasec	10.137.37.0/24
nw-test-nif-siem	10.137.38.0/24
 
 
 
### Defining Network Security groups
Network security group play an important role to filter network traffic to and from Azure resources in an Azure virtual network. Every Network Security group have some rules that allow or deny inbound network traffic to, or outbound network traffic from, several types of Azure resources such as different sub-network.  For each rule, source, destination, port, and protocol are specified. According to Tentixo we have 10 different sub-network under VPC/VNet where every sub-network contains specific security rules depends on their own network connectivity requirements.
1. if-web
 
                             Fig-1: If-web
 
 
 
 
1. ICMP port are open to check the connectivity.
2. Traffic from internet to if-web port 80 is open
3. Traffic from internet to if-web port 443 is open
4. Traffic from VNet to if-web port is not defined???????
 
 
2. if-app
 

                                          Fig-2: If-app
 
 
1. ICMP port are open to check the connectivity.
2. Traffic from VNet to if-app inbound ports are not defined but it will be open depends on customer requirements
3. Traffic from if-web to if-app port is not defined???????
 
 
 
 
 
3. nif-web
 

                                           
 
1. ICMP port are open to check the connectivity.
2. Traffic from VNet to nif-web inbound ports are not defined but it will be open depends on customer requirements
3. Allow web page visiting from VNet to nif-web port 80 is open
4. Allow web page visiting from VNet to nif-web port 443 is open
 
 
4. nif-app
 

 
1. ICMP port are open to check the connectivity.
2. Traffic allow from VNet to nif-web TCP ports are not defined but it will be open depends on customer requirements
3. Traffic allow from if-web to nif-app service port is not defined???????
4. Traffic from nif-web to nif-app service port is not defined???????
 
 
5. nif-db
 

 
 
1. ICMP port are open to check the connectivity.
2. Traffic allow from VNet to nif-db  ports are not defined but it will be open depends on customer requirements
3. Traffic allow from if-web to nif-db  ports are not defined but it will be open depends on customer requirements
4. Traffic allow from if-app to nif-db  ports are not defined but it will be open depends on customer requirements
5. Traffic allow from nif-web to nif-db  ports are not defined but it will be open depends on customer requirements
6. Traffic allow from nif-app to nif-db  ports are not defined but it will be open depends on customer requirements
 
 
6. nif-coop
 
 

 
1. ICMP port are open to check the connectivity.
2. Traffic allow from VNet to nif-coop  service ports are not defined
3. Traffic allow from office to nif-coop  service port is not defined???????
4. Traffic allow from nif-infrasec to nif-coop  service port is not defined???????
 
 
7. nif-infrasec
 

 
 
1. ICMP port are open to check the connectivity.
2. Traffic allow from VNet to nif-infrasec  service ports are not defined
 
 
8. nif-siem
 

 
 
 
1. ICMP port are open to check the connectivity.
2. Traffic allow from VNet to nif-siem  service ports are not defined
 