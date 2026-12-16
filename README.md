# 3-Teir-AWS-Highly-Avalible-and-Secure-Web-Application-Architecture

1. Project Objective

The objective of this project is to create and deploy a secure, scalable and highly available web application using AWS services.

The project uses VPC, Public and Private Subnets, EC2 Instances, Application Load Balancer, Auto Scaling, Amazon RDS, Route 53, ACM, CloudFront and AWS WAF.

The final application displays employee data stored in an RDS MySQL database through a PHP web application.

Project Flow

Client
  |
  v
Route 53
  |
  v
CloudFront
  |
  v
AWS WAF
  |
  v
Application Load Balancer
  |
  v
EC2-1 / EC2-2
  |
  v
RDS MySQL
  |
  v
Employees Table

---

2. Create VPC

What is VPC?

A VPC (Virtual Private Cloud) is our own private network in AWS. All the AWS resources required for this project are created inside this network.

Steps

Go to:

AWS Console → VPC → Your VPCs → Create VPC

Enter:

- Name: Production-VPC
- IPv4 CIDR: 10.0.0.0/16

Click Create VPC.

Result

Production-VPC was successfully created with CIDR 10.0.0.0/16.

Screenshot – VPC Creation

<img width="1124" alt="Production VPC creation" src="./screenshots/01-vpc.png" />---

3. Create 6 Subnets

What is a Subnet?

A subnet is a smaller network inside our VPC.

Six subnets were created across two Availability Zones.

Public Subnet 1

- Name: Public-Subnet-1
- CIDR: 10.0.1.0/24
- AZ: us-east-1a

Public Subnet 2

- Name: Public-Subnet-2
- CIDR: 10.0.2.0/24
- AZ: us-east-1b

Private App Subnet 1

- Name: Private-App-Subnet-1
- CIDR: 10.0.3.0/24
- AZ: us-east-1a

Private App Subnet 2

- Name: Private-App-Subnet-2
- CIDR: 10.0.4.0/24
- AZ: us-east-1b

Private DB Subnet 1

- Name: Private-DB-Subnet-1
- CIDR: 10.0.5.0/24
- AZ: us-east-1a

Private DB Subnet 2

- Name: Private-DB-Subnet-2
- CIDR: 10.0.6.0/24
- AZ: us-east-1b

Screenshot – Subnet Configuration

<img width="1124" alt="Six subnet configuration" src="./screenshots/02-subnets.png" />---

4. Create Internet Gateway

What is an Internet Gateway?

An Internet Gateway allows resources in the public subnets to communicate with the Internet.

Steps

Go to:

VPC → Internet Gateways → Create Internet Gateway

Enter:

- Name: Production-IGW

Click Create.

Then select the Internet Gateway:

Actions → Attach to VPC → Production-VPC

Traffic Flow

Internet
   |
   v
Internet Gateway
   |
   v
Production-VPC

Screenshot – Internet Gateway

<img width="1124" alt="Internet Gateway attached to VPC" src="./screenshots/03-internet-gateway.png" />---

5. Create 2 NAT Gateways

Why NAT Gateway?

Private instances should not directly connect to the Internet.

A NAT Gateway allows private instances to access the Internet when required.

Two NAT Gateways were created.

NAT Gateway 1

- Name: NAT-GW-1
- Subnet: Public-Subnet-1
- Connectivity: Public
- Elastic IP: Allocate

NAT Gateway 2

- Name: NAT-GW-2
- Subnet: Public-Subnet-2
- Connectivity: Public
- Elastic IP: Allocate

Traffic Flow

Private Subnet
      |
      v
NAT Gateway
      |
      v
Internet Gateway
      |
      v
Internet

Screenshot – NAT Gateways

<img width="1124" alt="Two NAT Gateways" src="./screenshots/04-nat-gateways.png" />---

6. Create Route Tables

What is a Route Table?

A route table tells AWS where network traffic should go.

Three types of routing were configured for the project, with separate private application routes for the two Availability Zones.

6.1 Public Route Table

Create:

Production-Public-RT

Add route:

- Destination: 0.0.0.0/0
- Target: Production-IGW

Associate:

- Public-Subnet-1
- Public-Subnet-2

Public Traffic

Public Subnet
     |
     v
Public Route Table
     |
     v
Internet Gateway
     |
     v
Internet

6.2 Private App Route Table 1

Create:

Production-Private-App-RT-1

Add:

- 0.0.0.0/0 → NAT-GW-1

Associate with:

Private-App-Subnet-1

6.3 Private App Route Table 2

Create:

Production-Private-App-RT-2

Add:

- 0.0.0.0/0 → NAT-GW-2

Associate with:

Private-App-Subnet-2

6.4 Database Route Table

Create:

Production-Private-DB-RT

Associate:

- Private-DB-Subnet-1
- Private-DB-Subnet-2

No Internet route was added for the database.

Screenshot – Route Tables

<img width="1124" alt="AWS Route Tables configuration" src="./screenshots/05-route-tables.png" />---

7. Create Security Group

What is a Security Group?

A Security Group acts like a firewall for EC2 and RDS.

Create:

- Name: Production-SG
- VPC: Production-VPC

Required Traffic

Protocol| Port| Purpose
SSH| 22| Server access
HTTP| 80| Web application
HTTPS| 443| Secure web access
MySQL| 3306| Database connection

For SSH access, My IP can be used instead of allowing SSH from everyone.

Screenshot – Security Group

<img width="1124" alt="Production Security Group" src="./screenshots/06-security-group.png" />---

8. Launch EC2 Instances

EC2 instances were created for the web/application layer.

Four EC2 instances were created for the project. The instances were divided into two public instances and two private instances.

EC2 Instance Details

Instance| Subnet| Purpose
Public-1| Public-Subnet-1| Web/Application Server
Public-2| Public-Subnet-2| Web/Application Server
Private-1| Private-App-Subnet-1| Application Server
Private-2| Private-App-Subnet-2| Application Server

Configurations Selected

- VPC: Production-VPC
- Subnet: Public-Subnet-1
- Operating System: Ubuntu
- Key Pair: Project key pair
- Security Group: Production-SG
- Auto-assign Public IP: Enabled

All four EC2 instances were created inside the Production-VPC.

Screenshot – EC2 Instances

<img width="1124" alt="EC2 Instances" src="./screenshots/07-ec2-instances.png" />---

9. Create Target Group

What is a Target Group?

A Target Group contains the EC2 instances that receive traffic from the Load Balancer.

Steps

Go to:

EC2 → Target Groups → Create target group

Configure:

- Target type: Instances
- Protocol: HTTP
- Port: 80
- Name: Production-Target-Group

Health Check

- Protocol: HTTP
- Path: /

Register the EC2 instances.

Wait until the instances show:

Healthy

Screenshot – Target Group

<img width="1124" alt="Production Target Group" src="./screenshots/08-target-group.png" />---

10. Create Application Load Balancer

What is a Load Balancer?

The Load Balancer receives user requests and sends them to healthy EC2 instances.

Steps

Go to:

EC2 → Load Balancers → Create Load Balancer

Choose:

Application Load Balancer

Configure:

- Name: Production-ALB
- Scheme: Internet-facing
- IP address type: IPv4

Select:

- Public-Subnet-1
- Public-Subnet-2

Listener

- Protocol: HTTP
- Port: 80
- Forward traffic to: Production-Target-Group

Create the Load Balancer.

Screenshot – Application Load Balancer

<img width="1124" alt="Production Application Load Balancer" src="./screenshots/09-application-load-balancer.png" />---

11. Test ALB DNS

After the Application Load Balancer was created, the ALB DNS name was obtained.

Example:

production-alb-xxxxxxxx.us-east-1.elb.amazonaws.com

The DNS name was opened in the browser.

Expected Result

The web application should open successfully.

This confirms:

ALB
 |
 v
Target Group
 |
 v
EC2

is working correctly.

Screenshot – ALB Application Test

<img width="1124" alt="Application tested through ALB DNS" src="./screenshots/10-alb-application-test.png" />---

12. Create Launch Template

What is a Launch Template?

A Launch Template stores the EC2 configuration.

It tells Auto Scaling how to create a new EC2 instance.

Steps

Go to:

EC2 → Launch Templates → Create launch template

Enter:

- Name: Production-Launch-Template

Select the required:

- AMI
- Instance type
- Key pair
- Security Group
- User data, if required

Create the Launch Template.

Screenshot – Launch Template

<img width="1124" alt="Production Launch Template" src="./screenshots/11-launch-template.png" />---

13. Create Auto Scaling Group

What is Auto Scaling?

Auto Scaling automatically creates or removes EC2 instances according to the configured capacity and scaling rules.

Steps

Go to:

EC2 → Auto Scaling Groups → Create Auto Scaling Group

Enter:

- Name: Production-ASG

Select:

Production-Launch-Template

Select the VPC and the required application/public subnets according to the project design.

Configure Capacity

- Minimum: 2
- Desired: 2
- Maximum: 4

Attach:

Production-Target-Group

Create the Auto Scaling Group.

After creating the Auto Scaling Group, the required EC2 instances are automatically launched and maintained.

Screenshot – Auto Scaling Group

<img width="1124" alt="Production Auto Scaling Group" src="./screenshots/12-auto-scaling-group.png" />Screenshot – Auto Scaling Instances

<img width="1124" alt="Auto Scaling EC2 instances" src="./screenshots/12b-auto-scaling-instances.png" />---

14. Create Amazon RDS MySQL

What is RDS?

Amazon RDS is the managed database service used for the database layer.

Steps

Go to:

RDS → Databases → Create database

Choose:

- Engine: MySQL
- DB identifier: Production-DB
- Username: admin
- Set the required password.

Connectivity

- Public access: No
- Select the private DB subnet group.
- Select the required Security Group.

Create the database.

Wait until the status becomes:

Available

Screenshot – RDS MySQL

<img width="1124" alt="Amazon RDS MySQL database" src="./screenshots/13-rds-mysql.png" />---

15. Connect to RDS from EC2

The first Public Instance-1 was used as a Bastion Host to connect to the first Private Instance-1.

From the local system, SSH was used to connect to Public Instance-1.

Connect to Public Instance

ssh -i "key.pem" ubuntu@<Public-Instance-1-Public-IP>

Switch to root:

sudo -i

Create a private key file on the bastion host and paste the private key content securely:

vi key-pair.pem

Set permissions:

chmod 400 key-pair.pem

Connect to Private Instance-1:

ssh -i "key-pair.pem" ubuntu@<Private-Instance-1-Private-IP>

The connection was successful.

Output

The first private EC2 instance was successfully accessed through the first public EC2 instance.

Install MySQL Client

After connecting to Private Instance-1, the MySQL client was installed.

For Ubuntu:

sudo apt update
sudo apt install mysql-client -y

Connect to RDS

mysql -h YOUR_RDS_ENDPOINT -u admin -p

Enter the RDS password.

If the connection is successful, the MySQL prompt appears:

mysql>

This confirms that the EC2 instance can connect to the RDS MySQL database.

---

16. Create Database

Inside MySQL, create the database:

CREATE DATABASE suri_application;

Select the database:

USE suri_application;

Create the employee table:

CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(100)
);

Insert employee data:

INSERT INTO employees VALUES
(1,'Surendra','AWS'),
(2,'Ravi','DevOps'),
(3,'Kumar','Cloud');

Check the data:

SELECT * FROM employees;

Expected Output

+----+----------+------------+
| id | name     | department |
+----+----------+------------+
|  1 | Surendra | AWS        |
|  2 | Ravi     | DevOps     |
|  3 | Kumar    | Cloud      |
+----+----------+------------+

Exit MySQL:

EXIT;

Screenshot – MySQL Employee Table

<img width="1124" alt="MySQL employee table" src="./screenshots/14-mysql-employee-table.png" />---

17. Check RDS from Another EC2

The Public Instance-2 was accessed.

Connect to the same RDS endpoint:

mysql -h YOUR_RDS_ENDPOINT -u admin -p

Select the database:

USE suri_application;

Check the table:

SELECT * FROM employees;

The same employee records should be displayed.

This proves that both EC2 instances are communicating with the same RDS database.

---

18. Install PHP

PHP was installed to connect the website with the RDS database.

Run:

sudo apt install php libapache2-mod-php php-mysql -y

Check PHP:

php -v

Restart Apache:

sudo systemctl restart apache2

Screenshot – PHP Installation and Application Setup

<img width="1124" alt="PHP installation and application setup" src="./screenshots/16-php-installation-and-app-setup.png" />---

19. Create PHP Application

Open the PHP file:

sudo nano /var/www/html/index.php

Enter:

<?php

$host = "YOUR_RDS_ENDPOINT";
$user = "admin";
$password = "YOUR_RDS_PASSWORD";
$dbname = "suri_application";

$conn = new mysqli($host, $user, $password, $dbname);

if ($conn->connect_error) {
    die("Database connection failed: " . $conn->connect_error);
}

$sql = "SELECT * FROM employees";
$result = $conn->query($sql);

echo "<h1>Surendra AWS Project</h1>";
echo "<h2>Employee Data from RDS</h2>";

echo "<table border='1' cellpadding='10'>";
echo "<tr><th>ID</th><th>Name</th><th>Department</th></tr>";

while ($row = $result->fetch_assoc()) {
    echo "<tr>";
    echo "<td>".$row["id"]."</td>";
    echo "<td>".$row["name"]."</td>";
    echo "<td>".$row["department"]."</td>";
    echo "</tr>";
}

echo "</table>";

$conn->close();

?>

Replace:

- YOUR_RDS_ENDPOINT with the actual RDS endpoint.
- YOUR_RDS_PASSWORD with the RDS password.

Save the file and restart Apache:

sudo systemctl restart apache2

The same application setup was performed on the second EC2 server.

Security Note: Do not commit actual database passwords, private keys or AWS credentials to GitHub.

---

20. Test PHP Application

Open:

http://EC2-IP/index.php

Expected Output

Surendra AWS Project

Employee Data from RDS

ID    Name       Department
1     Surendra   AWS
2     Ravi       DevOps
3     Kumar      Cloud

This confirms that the PHP application is successfully retrieving data from RDS.

---

21. Configure Route 53

The project domain was configured using Amazon Route 53.

Domain:

surendra.store

Steps

Go to:

Route 53 → Hosted Zones → surendra.store

Create an A record.

For the final CloudFront setup, the record points to the CloudFront distribution using an Alias record.

Screenshot – Route 53 Records

<img width="1124" alt="Route 53 hosted zone and DNS records" src="./screenshots/19-route53-records.png" />---

22. Configure ACM Certificate

AWS Certificate Manager (ACM) was used to provide the HTTPS certificate.

Steps

Go to:

AWS Certificate Manager → Request

Choose:

- Public certificate

Enter:

surendra.store

Choose:

- DNS validation

Complete the validation through Route 53.

Wait until the certificate status becomes:

Issued

For CloudFront, the certificate is used in us-east-1.

Screenshot – ACM Certificate

<img width="1124" alt="ACM SSL certificate" src="./screenshots/20-acm-certificate.png" />---

23. Configure CloudFront

Go to:

CloudFront → Create Distribution

For the origin, select:

Production-ALB

Configure viewer protocol:

Redirect HTTP to HTTPS

Add the domain:

surendra.store

Select the ACM certificate.

Create the CloudFront distribution.

Wait until the distribution is deployed.

Screenshot – CloudFront Distribution

<img width="1124" alt="CloudFront distribution configuration" src="./screenshots/21-cloudfront-distribution.png" />---

24. Connect Route 53 to CloudFront

Go to:

Route 53 → Hosted Zone → surendra.store

Edit the A record.

Choose:

- Alias = Yes
- Select the CloudFront distribution.
- Save the record.

Final DNS Flow

surendra.store
       |
       v
   CloudFront
       |
       v
      ALB
       |
       v
      EC2
       |
       v
      RDS

---

25. Configure AWS WAF

What is WAF?

AWS WAF is a Web Application Firewall.

It checks incoming web requests and can allow or block requests according to configured rules.

Steps

Go to:

AWS WAF & Shield → Web ACLs → Create web ACL

Choose the correct scope:

- CloudFront → Global/CloudFront WAF
- ALB → Regional WAF

AWS managed rules, such as the Core Rule Set, can be added if required for the project.

Associate the Web ACL with the intended resource.

---

26. Final Website Test

Open the domain:

https://surendra.store

Expected Output

Surendra AWS Project

Employee Data from RDS

ID    Name       Department
1     Surendra   AWS
2     Ravi       DevOps
3     Kumar      Cloud

This is the final application output.

Screenshot – Final Website

<img width="1124" alt="Final PHP website displaying employee data from RDS" src="./screenshots/22-final-php-website.png" />---

27. Final WAF Test

Go to:

AWS WAF → Web ACL → Traffic Overview

Check the incoming requests.

Legitimate requests should appear as:

ALLOW

Requests that match the configured blocking rules should appear as:

BLOCK

This confirms that WAF is working.

Screenshot – WAF Traffic Overview

<img width="1124" alt="AWS WAF traffic overview" src="./screenshots/23-waf-traffic-overview.png" />---

28. Complete Project Architecture

                         USER
                           |
                           v
                     surendra.store
                           |
                           v
                        ROUTE 53
                           |
                           v
                       CLOUDFRONT
                           |
                           v
                          WAF
                           |
                           v
                  APPLICATION ALB
                     /        \
                    /          \
                   v            v
                EC2-1         EC2-2
                   \            /
                    \          /
                     \        /
                         v
                      RDS MySQL
                          |
                          v
                    employees table

The project flow from the user through Route 53, CloudFront, WAF, ALB, EC2 and RDS is represented above.

---

29. Final Verification

The following components were configured and verified:

No.| Component| Verification
1| VPC| Created
2| 6 Subnets| Created
3| Internet Gateway| Attached
4| 2 NAT Gateways| Created
5| Route Tables| Configured
6| EC2 Instances| Running
7| Target Group| Healthy
8| Application Load Balancer| Working
9| ALB DNS| Tested
10| Launch Template| Created
11| Auto Scaling| Configured
12| RDS MySQL| Available
13| MySQL Database| Created
14| Employee Table| Created
15| Second EC2 Database Check| Successful
16| PHP| Installed
17| PHP Application| Working
18| Route 53| Configured
19| ACM| Issued
20| CloudFront| Deployed
21| AWS WAF| Configured
22| Domain Application| Working
23| WAF Allow Test| Verified
24| WAF Block Test| Verified

---

30. Final Result

The AWS Highly Available and Secure Web Application Architecture was successfully implemented.

The VPC, six subnets, Internet Gateway, NAT Gateways and route tables were configured.

EC2 instances were deployed and connected to the Application Load Balancer, Target Group and Auto Scaling Group.

Amazon RDS MySQL was configured as the database. The suri_application database and employees table were successfully created, and the same data was verified from another EC2 instance.

PHP was installed and configured to retrieve employee information from RDS and display it through the web application.

Route 53, ACM and CloudFront were configured for domain-based HTTPS access. AWS WAF was configured and tested using allowed and blocked requests.

---

Technologies & Skills

- Amazon Web Services (AWS)
- VPC and Networking
- EC2
- Internet Gateway and NAT Gateway
- Route Tables
- Security Groups
- Application Load Balancer
- Target Groups
- Auto Scaling
- Amazon RDS MySQL
- Linux and Ubuntu
- Apache and PHP
- Amazon Route 53
- AWS Certificate Manager
- Amazon CloudFront
- AWS WAF
- High Availability
- Cloud Security

---

Author

Maddhuru Surendra

Aspiring Cloud Engineer | AWS | Linux | Terraform

Email: madhuru.surendra@gmail.com

---

⭐ If you find this project useful, feel free to explore and connect!
