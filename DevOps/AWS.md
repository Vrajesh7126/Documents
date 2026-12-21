# AWS IAM

Service helps to **securely control access to AWS resources**.

Allows you to **manage users, roles, and permissions** for accessing AWS resources.

Free Service.

Global service, meaning service created on Europe can available in other regions as well.

By default Root user has been created with all the permissions for the AWS account, but we shouln't use it, we should create IAM users with a specific permissions and roles.

**Functionalities :**
- Can create Users.
- Can Assigns permissions.
- Can create Groups (Add all the same permissions user to the same group and assigns permissions to the group)
- Can create Roles
    - Role for AWS Service
        - Example, Create an IAM Role with S3(AWS Simple Storage Service) permissions.
        - Attach the role to the EC2 instance.
        - EC2 gets temporary credentials to access S3.
    - Role for IAM User
        - Example, Create an IAM Role with specific permissions.
        - Attach the role to the IAM User.
        - IAM User gets the permissions defined in the role.

## MFA

Requires user to provide two or more forms of verification to access their account.

For example, Password + code from their phone.

## Ways to access AWS

AWS Management Console

AWS CLI: Provides CLI.

AWS SDKs and APIs: Allows to integrate AWS directly into the app.

## AWS IAM Best Practices

- Avoid using root account except of account setup.
- Add user to the group and assign permissions to group.
- Use password policy for MFA.
- Use Access Keys for CLI/SDK.

---
---

# AWS EC2

- **Elastic Compute Cloud**.
- Provides resizable virtual servers in the cloud in which you can run your applications.
- Instead of buying and managing physical servers, use AWS EC2.
- EC2 instance is a **Region SPecific**.

**Instance Type :** Select the hardware capacity(CPU, RAM).

**AMI(Amazon Machine Image) :** Select the OS(Windows/Mac/Linux) and software.

**Storage :** Select the storage type and size(EBS volume).

**Security Group :** 
- Setup firewall rules to control inbound/outbound traffic.
- We can **add multiples of Security Group to an EC2 instance**.
- We can define rules like 
    - Protocol(HTTP/HTTPS/SSH)
    - Port Number(80/22)
    - IP addresses(Allows traffic from specific IP addresses).
- If you allow inbound traffic for a specific port, outbound traffic for that port is automatically allowed. 
    
**Inbound :** 
- Allows traffic from outside to EC2.
- Example:
    - Allows HTTP(Port 80).
    - ALlows SSH(Port 22)(remotely opening your EC2 computer's terminal from your own laptop).
- By default all inbound traffic is blocked.

**Outbound :**
- Allow traffic going from EC2 to outside.
- By default all outbound traffic is allowed. because without it, EC2 instance can't access the internet to download updates or software.

**Key Pair :** Create a key pair to securely connect to the instance.

**Network settings :** Select the VPC(Entire network), subnet(Smaller network inside VPC) and assign public or private IP address.

**IAM Role :** Assign an IAM role to the instance to access other AWS services.

**User Data :** Add scripts to be executed when the instance starts.

**Elastic IP :** Assign a static public IP address to the instance.

# AWS EBS

- **Elastic Block Store**.
- Cloud based storage.
- Use with EC2 instances.
- It works even your EC2 instance are stopped or terminated.
- For example, MySQL DB instance is running on EC2 instance, EBS stores the data of MySQL DB.

- It's Region and AZ (Availability Zone) (For ex, Mumbain regio contains multiples AZ a,b,c,...) specific.
- EBS volumes are automatically replicated within the same AZ to prevent data loss due to hardware failure.
- Allow Encryption.
- **Use case :** Can take snapshots to another AZ or region for backup and create a new EBS volume from that snapshot and can attach to another EC2 instance.
- Lifecycle Manager: We can create a lifecycle policy to automatically take snapshots of EBS volumes and delete old snapshots.
- Recycle Bin: Deleted EBS volumes are moved to recycle bin to prevent it from the accidental deletion. Can restore within configurable days.
- Scalable
    - No data loss while resizing.
    - No need to restart EC2 while resizing.
- Different volume types
    - gp2/3(General Purpose SSD)
    - io1/2(High Input-Output Operatons Per Second SSD)
    - st1 (HDD for Frequent access large data)
    - sc1 (HDD for Infrequent access large data)

# AWS AMI

- **Amazon Machine Image**.
- It's preconfigured **template** that provides the necessary info to launch.
- From AMI, we can launch EC2 instance directly.
- Real world use case: if you have created EC2 instance for testing purpose and if testing is successful, you can create an AMI from that and launch EC2 instance for the production.
- It includes:
    - Operating Software
    - Application server
    - Pre-installed software and configured

- Types of AMI:
    - Public AMI: Available to all AWS users. Provide basic use cases like popular OS(Ubuntu, Linux).
    - Private AMI: Created by you and available only to you, but can be shared with other AWS users.
    - Paid/Marketplace AMI: Created by third party on AWS, they offers DB, web servers or pre-configured environment.

- We can create a temlate from EC2 instance and launch multiple EC2 instances from that template.

- AMI is a photocopy of EC2 instance with all the configuration, software and data. We can say exact clone of EC2.
- Template is a blueprint of EC2 instance with AMI ID, instance type, network settings, etc.

- **EC2 image builder :** 
    - Automate Image creation.
    - Can configure to run at regular intervals.
    - Can create a pipeline to build, test and distribute to selected regions.
    - Free to use.

# AWS ELB

- **Elastic Load Balancer**.
- Important terms:
    - **Scalibility :** Means ability to grow your system's resources when your app gets more traffic. For ex, t2.micro to m5.large.
        - **Vertical scaling :** Add resources to existing server.
        - **Horizontal scaling :** Add more instances. For ex, add more EC2 instances.
    - **High availability :** Means keeping your service up and running with minimal downtime, so it's always accessible to users. Ex, running multiples EC2 on different AZs.
    - **Elasticity :** Means ability to adjust resources as the demand changes. For ex, adding more when needed and removing when no longer needed. For ex, ASG.

- Types of LoadBalancer:
    - ALB (Application Load Balancer): Works with HTTP/HTTPS. For Web App.
    - NLB (Network Load Balancer): Works with TCP/UDP. For high performance and low latecy.
    - GLB (Gateway Load Balancer): Works with third party virtual appliances.

- Working Procedure:
    -  Selects Network mapping where you need to select AZs where LB will be deployed.
    - Create Security Group which behaves as a virtual firewall to control inbound and outbound traffic.(For ex, traffic from the internet is allowed to reach your ALB on port 80.)
    - Create Listeners(Decides which incoming requests the ALB accepts and on which port) and Routing(Decides where the accepted requests should go).(For ex, ALB listens for HTTP requests on port 80 and forwards them to the configured Target Group.)
    - Create Target group (Can select available instances on which we need to route a traffic from LB)
    - After creating LB successfully, We can see complete Resource map including Listeners, Rules, Target Groups an Targets includes into Target Group.
    - We can request to LB using DNS of the LB provided after successfully creation of the LB.

- Distribute Traffic: It splits incoming traffic across multiple servers.
- Improve availability: If a server goes down, LB distributes traffic to other working servers.
- Scale Resources: It helps to manage high traffic by adding more servers.

# ASG

- **Auto scaling Group**.
- Add/Remove EC2 instances automatically based on demand.

- Functionalities:
    - Automatic scaling.
    - Maintain Instance health: Replace unhealthy instances automatically.
    - Use scaling policies: Set rule to scale up/down based on CPU or request count.
    - Ensure availability: Always keep minimum number of instances running.
    - Schedule scaling: Pre-configure scaling activities for specific times.
    - Distribute instances: Deploy instances across multiples AZs.
    - Integrate with ELB: Attach to ELB to distribute traffic.
    - Optimize cost: Scale down during low demand to save cost.