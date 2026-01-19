# Project 1: Using AWS Elastic Beanstalk to Set Up RDS and Access It from an EC2 Instance

### This project demonstrates how to deploy a web application using **AWS Elastic Beanstalk**, automatically provision an **Amazon RDS database**, and securely access the database from a separate **EC2 instance** within the same **VPC** using **security groups**.

## Project Architecture:
- How the Architecture Works

- User accesses the web app hosted on Elastic Beanstalk

- Elastic Beanstalk runs the application on EC2 instances

- RDS database is created automatically inside the same VPC

- A separate EC2 instance is launched for database testing

- Security Groups allow DB access only from:

     - Elastic Beanstalk EC2 instances

     - Test EC2 instance

![alt text](img/elastic-beanstalk-and-amazon-rds.jpeg)

## Prerequisites

- AWS account

- IAM 

- Elastic Beanstalk

- EC2

- RDS

- VPC

- CloudWatch

- EC2 key pair
- Basic Linux commands

##  Steps to Create Project:

### Step 1. Create Elastic Beanstalk Application
- Open Elastic Beanstalk 
- In AWS console --> Go to Elastic Beanstalk
- In Elastic Beanstalk Console click on `Create Application`

- Create **Application**
    - Give name to Application
    - and click on`create`
    ![alt text](<img/Screenshot 2026-01-13 235453.png>)

### Step 2. Create Environment with RDS
- Now Create **Environment** 
- Configure Environment:
    - Environment tier `Web server environment`
    - Platform `choose the platform to create app eg., PYTHON, JAVA, etc`
    - Application code `Sample code`
- Configure service access:
    - Service role `create role for ElasticBeanstalk service role`
    - EC2 instance profile `Create role for EC2 to permissions for Elastic Beanstalk`
    - EC2 Key pair `add key pair`
- Set Up Network:
    - In VPC, choose default VPC or create new VPC
    - choose 2-3 subnets
- Set up Database:
    - Enable Database
    - Select Engine `mysql` or other
    - Select Instance class `db.t3.small` or other
    - Storage `as needed`
    - **USERNAME** - `ebdatabase` I
    - **PASSWORD** - `********`
- Create RDS in same VPC
- ADD LoadBalancer as neededd
- Attach Security group from SG's
- Make some cofiguration of MONITORING
- click next and Create
     ![alt text](<img/Screenshot 2026-01-13 235429.png>)

### Step 3. Verify RDS Creation
- Go to RDS Console
- Confirm : 
    - Status - Available
    - VPC - Same as Beanstalk
    - Endpoints - Available
![alt text](<img/Screenshot 2026-01-13 235358.png>)

### Step 4. Configure Security Group
- Go to EC2
- Then go to Security Groups
- click on the SG which created by Beanstalk
- Add SSH, MySQL ports
![alt text](<img/Screenshot 2026-01-14 002101.png>)

### Step 5. Launch Seperate EC2 Instance
- Go to EC2 Console
- Click on Launch Instance 
- EC2 Configuration:
    - AMI - `Amazon Linux`
    - Instance type - `t2.micro`
    - VPC - `Same as Beanstalk`
    - Key pair - `Exixting key`
    - SG - `created by Beanstalk`
    ![alt text](<img/Screenshot 2026-01-14 002135.png>)

### Step 6. Install Database Client on EC2 instance
- SSH into EC2 instance
```bash
ssh -i key.pem ec2-user@<EC2-PUBLIC-IP>
```
- Install MySQL 
```bash
# First update

sudo yum update -y

# install mysql

sudo yum install mariadb105-server -y
```
### Step 7. Connect to RDS from EC2
- for connecting the RDS we need RDS Endpoints, Username, Password which we used in creating RDS database
- Lets connect
```bash
# command to connect RDS

mysql -h <RDS-EndPoint> -u <USERNAME> -p 
```
- Then after clicking enter it required PASSWORD to Connect, Password which we used in RDS creating
![alt text](<img/Screenshot 2026-01-13 235315.png>)
- We successfully connect the RDS from EC2 Instance
- We see that `ebdb` database was created in RDS  

```bash 
 use ebdb;
 SHOW tables;
```
- But nothing to show in that Database
- lets test it

### Step 8. Add Optional Test Script
- Exit the MySQL terminal
- Then create one test script
```bash
sudo vim /home/ec2-user/rds_test.sh
```
- After that it opens the vim editor, where we write the script
```bash
# enter (i) to write
#!/bin/bash

# RDS details
DB_HOST="your-rds-endpoint.rds.amazonaws.com"
DB_USER="your_rds_username"
DB_PASS="your_rds_password"
DB_NAME="ebdb"   # or internshipdb

echo "Connecting to RDS and running test operations..."

mysql -h $DB_HOST -u $DB_USER -p$DB_PASS $DB_NAME <<EOF

-- Create table
CREATE TABLE IF NOT EXISTS interns (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    role VARCHAR(50)
);

-- Insert data
INSERT INTO interns (name, role)
VALUES ('Onkar', 'DevOps Intern');

-- Read data
SELECT * FROM interns;

EOF

echo "Database test completed successfully."


# Then press (esc) btn
# Then (:wq) to save and exit the editor
```
  ![alt text](<img/Screenshot 2026-01-14 001538.png>)

- Now give **Execute Permission** to the .sh file
```bash 
chmod +x rds_test.sh
```
- Now RUN the script
```bash
./rds_test.sh
```
- Then you see the Output that Query run Successfully
![alt text](<img/Screenshot 2026-01-14 001629.png>)

### 9. Now check Test on RDS
- Connect the RDS
- Open the `ebdb` database
- Show tables
- And their we go 
![alt text](<img/Screenshot 2026-01-14 001801.png>)

### 10. Enable Monitoring
- Enable Amazon CloudWatch
- Monitor CPU, DB connections, storage
![alt text](<img/Screenshot 2026-01-14 003204.png>)

### Verify Auto Scaling Group created by Beanstalk
- Go to EC2 
- Click on Auto Scaling Group
![alt text](<img/Screenshot 2026-01-14 002025.png>)

### Optional Enhancements
- **Secure Credentials**

    - Use AWS Systems Manager

    - Or AWS Secrets Manager

## Project Summary:
In this project, I deployed a web application using AWS Elastic Beanstalk and provisioned an integrated Amazon RDS instance within the same VPC. The environment was configured to securely manage application and database communication using VPC networking and Security Groups. A separate Amazon EC2 instance was launched to validate external database access by installing a database client and performing read/write operations. Database credentials were securely managed using environment variables and optionally AWS Secrets Manager, while application and database monitoring was enabled through Amazon CloudWatch. This project demonstrates practical experience in deploying scalable cloud applications, implementing secure networking, and managing AWS managed services following best practices.

#### - Onkar Lad
