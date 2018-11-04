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
 * GOTO VPC Dashboard
 * Create new VPC,Add NameTag to it,give IPv4 CIDR block range,select yes createbutton
## Internet gateway
   * Select Create internet gateway,Add NameTag to it,Attach Internet gateway to VPC
## Subnets Setup
* Create 2 New public Subnets for Frontend ,Select VPC,select Availability Zone,IPv4 CIDR block,create subnet
* Create 2 New private Subnets for Backend ,Select VPC,select Availability Zone,IPv4 CIDR block,create subnet
* Create 2 Route-Tables,Add NameTag and Select VPC and create Route-table,Associate subnets with Route-table,Add Internet 
Gateway to routes

**Points to add**
 * Create New Subnet in Each Availability zone 
 * Each Availability zone can have multiple Subnets

# FrontEnd setup
  * Launch ec2 intance,install nodeserver using [this](https://gist.github.com/Tahooralisyed/03a76c1d5bfbfd718719a7f477a8e314) script,run [frontend install script](https://gist.github.com/Tahooralisyed/7582c5bbec862e1afe64b4bb5984437e),Create AMI with name Frontend-AMI 
  * Launch 2 ec2 instances with Frontend AMI
  * Add those instances in respective public subnets 
  * Install Web server in ec2 instances 

# BackEnd setup
  *Launch ec2 intance,install nodeserver using [this](https://gist.github.com/Tahooralisyed/03a76c1d5bfbfd718719a7f477a8e314) script,run [Backend install script](https://gist.github.com/Tahooralisyed/6702eacfe3f87740470bf2febe8dd929),Create AMI with name Backend-AMI 
  * Launch 2 ec2 instances with Backend-AMI
  * Add those instances in respective private subnets 
  * Install server in ec2 instances 

# LoadBalancer for FrontEnd(ELB)
 * Create Loadbalancer for frontend
 * Add Availability Zones to frontend ELB.
 * Select/Create Security Group
 * Register FrontEnd Instances in frontend ELB.

# LoadBalancer for BackEnd(ELB)
  * Create Loadbalancer for backend
  * Add Availability Zones to backend ELB.
  * Select/Create Security Group
  * Register BacktEnd Instances in backend ELB.
  




