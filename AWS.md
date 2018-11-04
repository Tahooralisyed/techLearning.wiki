```
Question: Create a sample node webapp with below details
- 2 Front end servers behind a load balancer - generate just the views i.e. html/css/js
- 2 Back end servers behind a load balancer - generate json output (optional can do a db query)
- Put the above hosts in a VPC
- Make public subnets, private subnets as required
- Make following diagrams. Take photo of freeflow diagrams on notebook, upload to imgur and add the link
 1. Flow diagram
 2. Architecture diagram
- Give detailed steps of the setup
- Divide in sections as needed
```
-------

* **Index**
* VPC setup   
    -- Subnets setup  
    -- Internet gateway   
    -- Routing table    
* FrontEnd setup
* BackEnd setup
* Load balancers
* Auto Scale
* Route53/DNS
----------------------------------------------------
# VPC Setup
 --GOTO VPC Dashboard
 --Create new VPC,Add NameTag to it,give IPv4 CIDR block range,select yes createbutton
## Internet gateway
   -- Select Create internet gateway,Add NameTag to it,Attach Internet gateway to VPC
## Subnets Setup
  --Select CreateNew Subnet,Add NameTag,Select VPC,select Availability Zone,IPv4 CIDR block,create subnet
  --Select Route-Table,Add NameTag and Select VPC and create Route-table,Associate subnet with Route-table,Add Internet Gateway to routes
  **Poionts to add **
1 Create NewSubnet in Each Availability zone 
2 Each Availability zone can have multiple Subnets


