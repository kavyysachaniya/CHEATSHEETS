# Chapter 2: AWS Global Infrastructure Overview

**Course:** AWS Academy Cloud Foundations  
**Source:** AWS Academy Cloud Foundations - Module 3: *AWS Global Infrastructure Overview*  
**Source copyright:** © 2022 Amazon Web Services, Inc. or its affiliates. All rights reserved.

---

## What You Will Learn

This chapter explains how AWS organises its global infrastructure and introduces the main AWS service categories and commonly used services.

By the end of this chapter, you should be able to:

1. Explain the difference between AWS Regions, Availability Zones, and edge locations.
2. Understand the main AWS infrastructure features.
3. Identify the major AWS service categories.
4. Recognise important AWS services and understand what they are used for.
5. Navigate the AWS Management Console and identify whether selected services or resources are global, Regional, or Availability Zone-level.

The module also includes an educator-led demonstration of the AWS Global Infrastructure map, an AWS Management Console activity, and a knowledge check.

# 1. AWS Global Infrastructure

## 1.1 What Is the AWS Global Infrastructure?

The **AWS Global Infrastructure** is the worldwide network of AWS data centres and networking locations. It is designed to provide a cloud environment that is:

- **Flexible:** Resources can be selected and configured according to your needs.
- **Reliable:** Services are designed to keep working consistently.
- **Scalable:** Resources can grow or shrink as demand changes.
- **Secure:** Infrastructure is designed with security controls and physical protection.
- **High-performance:** AWS operates a global network to provide good network performance around the world.

AWS regularly expands and updates its infrastructure. The number and location of Regions, Availability Zones, and edge locations can change over time. Use the official AWS pages for the latest information:

- AWS Global Infrastructure Map: <https://aws.amazon.com/about-aws/global-infrastructure/#AWS_Global_Infrastructure_Map>
- Regions and Availability Zones: <https://aws.amazon.com/about-aws/global-infrastructure/regions_az/>

On the global infrastructure map, you can select a Region to view summary information about it.

## 1.2 Main Components of AWS Global Infrastructure

The AWS Global Infrastructure is mainly organised into three components:

1. **Regions** - separate geographical areas around the world.
2. **Availability Zones (AZs)** - isolated locations within a Region, made up of one or more data centres.
3. **Points of Presence (PoPs)** - locations such as edge locations and Regional edge caches that help deliver content closer to users.

These components work together to provide reliable cloud services around the world.

## 1.3 AWS Regions

An **AWS Region** is a separate geographical area where AWS has built cloud infrastructure.

Important points about Regions:

- A Region is a geographical location, such as Europe (London) or Asia Pacific (Tokyo).
- Each Region contains two or more Availability Zones.
- Each Region provides redundant infrastructure and network connectivity.
- Communication between Regions uses the AWS backbone network.
- Regions are isolated from one another to improve fault isolation and stability.
- Data is not automatically copied from one Region to another. You control cross-Region data replication.

### Data replication between Regions

When you store data in a particular Region, AWS does not automatically replicate that data to every other Region. You must arrange cross-Region replication when your business or application requires it.

**Example:** If an application stores its database in the London Region, that data will not automatically be copied to the Tokyo Region. You must configure replication or another backup arrangement if you need a copy in Tokyo.

### Region availability and access

The source module explains the following Region-enablement rules:

- Regions introduced before **20 March 2019** were enabled by default.
- Regions introduced after **20 March 2019** were disabled by default. You had to enable them before using them.
- Regions can be enabled or disabled through the AWS Management Console.

Some Regions have restricted access:

- An AWS China account provides access to the **Beijing** and **Ningxia** Regions only. More information: <https://www.amazonaws.cn/en/about-aws/china/>
- The isolated **AWS GovCloud (US)** Region is designed for US government agencies and customers with specific regulatory and compliance requirements for sensitive workloads.

> **Note about the source:** The 2022 training material states that AWS had 22 Regions worldwide at the time it was written. AWS continues to expand its infrastructure, so this number should not be treated as the current total.

## 1.4 How to Choose an AWS Region

The best Region depends on your application's needs, your users, and legal or business requirements.

Consider these four factors:

| Factor | What to consider | Why it matters |
|---|---|---|
| **Data governance and legal requirements** | Laws or regulations may require certain data to remain within a particular geographical boundary. | You may be required to store and process data in a specific Region. |
| **Proximity to customers (latency)** | Choose a Region close to the people and systems using your application. | Shorter network distances usually reduce latency and improve response time. |
| **Services available in the Region** | Not every AWS service is available in every Region. | Confirm that the services your application needs are available in your chosen Region. |
| **Costs** | The price of the same AWS service can vary from one Region to another. | A different Region may have a different running cost. |

### Latency

**Latency** is the time it takes for data to travel between two points. Running an application in a Region closer to its users can reduce latency and make the application feel faster.

The original module mentions CloudPing as a website for testing latency between a user's location and AWS Regions: <http://www.cloudping.info/>.

### Regional service availability

Before selecting a Region, check whether the AWS services you need are available there:

<https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/>

### Regional cost differences

The original 2022 module gives this example for an On-Demand `t3.medium` Linux Amazon EC2 instance:

| Region | Example price in the source material |
|---|---:|
| US East (Ohio) | $0.0416 per hour |
| Asia Pacific (Tokyo) | $0.0544 per hour |

These are historical figures from the source material, not current quotes. Always check AWS pricing for the latest rates.

## 1.5 Availability Zones (AZs)

An **Availability Zone (AZ)** is an isolated location inside an AWS Region. Each Region has multiple Availability Zones.

Important points about Availability Zones:

- An AZ is a fully isolated partition of the AWS infrastructure.
- An AZ consists of one or more separate data centres. The source module says an AZ typically includes around three data centres and, at full scale, can contain hundreds of thousands of servers.
- Each AZ has its own power infrastructure.
- AZs are physically separated from one another to reduce the impact of local disasters or failures.
- AZs within the same Region are connected through high-speed, low-latency, private networking.
- You choose which Availability Zones your resources use.
- AWS recommends spreading important resources across multiple AZs to improve resiliency.

### Why are Availability Zones separate?

Separating Availability Zones helps protect applications from local problems. For example, a lightning strike, fire, flood, or other event affecting one AZ should not automatically affect the other AZs in the same Region.

The source module explains that Availability Zones are separated by many kilometres, while remaining within 100 km of one another. They are connected through redundant, dedicated fibre networking that provides high bandwidth and low latency. The module also describes synchronous replication between Availability Zones.

### High availability across AZs

If an application runs in only one AZ and that AZ has a failure, the application may become unavailable. If the application and its data are designed to work across multiple AZs, another AZ can continue supporting the application when one AZ has a problem.

**Example:** Instead of placing every application server in one AZ, you can place servers in two or more AZs and distribute incoming traffic between them.

You are responsible for selecting the AZs where your systems run and designing your application to handle the temporary or prolonged failure of an AZ.

## 1.6 AWS Data Centres

A **data centre** is the physical facility where data is stored and processed. It contains servers, storage equipment, networking equipment, power systems, and cooling systems.

Important points from the module:

- Data centres are designed with security in mind.
- Each data centre has redundant power, networking, and connectivity.
- Data centres are housed in separate facilities.
- The source slide describes a typical data centre as having around **50,000 to 80,000 physical servers**.
- Customers do not choose an individual data centre when deploying resources. The smallest infrastructure location customers normally select is an Availability Zone.

### How AWS protects its data centres

AWS data centres are designed with several protections:

- Locations are carefully evaluated to reduce environmental risks.
- Infrastructure uses redundant designs that can tolerate component failures while maintaining service levels.
- Critical system components are backed up across multiple Availability Zones.
- AWS monitors service usage and adds infrastructure to support availability and capacity requirements.
- Data centre locations are not publicly disclosed, and physical access is restricted.
- Automated processes can move data traffic away from an affected area when a failure occurs.

The module also notes that AWS uses custom network equipment sourced from **original device manufacturers (ODMs)**. An ODM designs and manufactures a product based on another company's specifications; that other company may then rebrand and sell the product.

## 1.7 Points of Presence (PoPs)

AWS has a global network of **Points of Presence (PoPs)**. These include:

- **Edge locations**
- **Regional edge caches**

They help deliver content to users from locations closer to them, which reduces latency.

### Edge locations

An **edge location** is a location where AWS can deliver content or handle certain network requests closer to the end user.

The module highlights two services that use edge locations:

- **Amazon CloudFront:** A global Content Delivery Network (CDN) that delivers content to users with lower latency.
- **Amazon Route 53:** A Domain Name System (DNS) service that routes users to internet applications.

Requests to these services can be directed to a nearby edge location automatically to improve performance.

AWS Points of Presence are located in many major cities around the world. AWS continuously measures internet connectivity and performance to help choose suitable routes for requests.

The module also names these AWS services as users of Points of Presence:

- Amazon CloudFront
- Amazon Route 53
- AWS Shield
- AWS Web Application Firewall (AWS WAF)

### Regional edge caches

A **Regional edge cache** is a larger caching location that stores content for Amazon CloudFront.

The source module states that Regional edge caches are used by default with Amazon CloudFront. They are useful for content that is not requested often enough to remain in a normal edge location. When a user requests such content, the Regional edge cache can provide it without always having to fetch it directly from the origin server.

**Simple difference:**

- **Edge location:** Helps serve content close to users, especially frequently requested content.
- **Regional edge cache:** Holds less frequently accessed content and reduces the need to retrieve it from the origin server.

## 1.8 AWS Global Infrastructure Features

The source module highlights three important features of the AWS Global Infrastructure.

### 1. Elasticity and scalability

- **Elasticity** means resources can increase or decrease dynamically as demand changes.
- **Scalability** means the infrastructure can grow to support increasing workloads.

In simple words, AWS resources can adjust when application usage goes up or down.

### 2. Fault tolerance

**Fault tolerance** means a system can continue operating properly even when one or more components fail.

AWS supports fault tolerance through built-in redundancy. If one component has a problem, another component can help keep the service running.

### 3. High availability

**High availability** means keeping a service or application operational with very little downtime.

The module describes AWS infrastructure as providing:

- A high level of operational performance.
- Minimized downtime.
- Minimal or no need for human intervention during routine operation.

### Quick comparison

| Feature | Simple meaning |
|---|---|
| **Elasticity** | Increase or decrease resources as demand changes. |
| **Scalability** | Support growth in workload or usage. |
| **Fault tolerance** | Keep operating even when a component fails. |
| **High availability** | Keep services running with minimal downtime. |

### Section 1 - Key Takeaways

- AWS infrastructure is organised into **Regions**, **Availability Zones**, and **Points of Presence**.
- A Region is a geographical area and normally contains two or more AZs.
- An AZ is an isolated location within a Region and contains one or more data centres.
- A data centre is the physical place where data is stored and processed.
- Edge locations and Regional edge caches help deliver content closer to users.
- Choose a Region by considering legal requirements, user location and latency, service availability, and cost.
- Spreading resources across multiple AZs helps improve resiliency.
- AWS infrastructure is designed for elasticity, scalability, fault tolerance, and high availability.

# 2. AWS Services and Service Categories

## 2.1 How AWS Services Are Organised

AWS offers many cloud-based products called **services**. These services act like building blocks that you can combine to create cloud applications and solutions.

AWS services are grouped into categories. Each category contains services designed for related tasks.

AWS services are delivered on demand and use pay-as-you-go pricing. The global infrastructure provides the foundation for these services.

## 2.2 AWS Foundational Services

The source module groups AWS offerings into layers, starting with infrastructure and moving towards applications.

### Infrastructure layer

The foundation consists of:

- Regions
- Availability Zones
- Edge locations

### Foundational services layer

These services provide the basic resources used by applications:

- **Compute:** Virtual computing, automatic scaling, and load balancing.
- **Networking:** Network connectivity and communication.
- **Storage:** Object, block, and archive storage.

### Platform services layer

The platform layer includes several groups of services:

| Group | Examples of what it supports |
|---|---|
| **Databases** | Relational databases, NoSQL databases, and caching. |
| **Analytics** | Cluster computing, real-time analytics, data warehouses, and data workflows. |
| **Application services** | Queuing, orchestration, application streaming, transcoding, email, and search. |
| **Deployment and management** | Containers, DevOps tools, resource templates, usage tracking, monitoring, and logs. |
| **Mobile services** | Identity, synchronisation, mobile analytics, and notifications. |

### Applications layer

The applications layer includes ready-to-use application capabilities such as:

- Virtual desktops.
- Collaboration and sharing.

**Main idea:** Infrastructure provides the foundation, foundational services provide computing/networking/storage, platform services provide higher-level capabilities, and applications provide solutions that users work with.

## 2.3 AWS Service Categories

The source module lists **23 AWS service categories**:

1. Analytics
2. Application Integration
3. AR and VR
4. Blockchain
5. Business Applications
6. Compute
7. Cost Management
8. Customer Engagement
9. Database
10. Developer Tools
11. End User Computing
12. Game Tech
13. Internet of Things (IoT)
14. Machine Learning
15. Management and Governance
16. Media Services
17. Migration and Transfer
18. Mobile
19. Networking and Content Delivery
20. Robotics
21. Satellite
22. Security, Identity, and Compliance
23. Storage

This course focuses on a selected group of commonly used categories that are also useful for preparing for the AWS Certified Cloud Practitioner exam:

- Compute
- Cost Management
- Database
- Management and Governance
- Networking and Content Delivery
- Security, Identity, and Compliance
- Storage

The following sections explain the services listed in the module for each of these categories.

## 2.4 Storage Service Category

AWS storage services are used to store data in different ways, depending on the type of application and how the data will be accessed.

| Service | Full name | What it does | Common use |
|---|---|---|---|
| **Amazon S3** | Amazon Simple Storage Service | Object storage designed for scalability, data availability, security, and performance. | Websites, mobile apps, backups, archives, enterprise applications, IoT data, and big data analytics. |
| **Amazon EBS** | Amazon Elastic Block Store | High-performance block storage designed for use with Amazon EC2. | Databases, file systems, enterprise applications, containers, analytics, and media workloads. |
| **Amazon EFS** | Amazon Elastic File System | Fully managed, scalable Network File System (NFS) storage. | Shared file storage for AWS services and on-premises resources. |
| **Amazon S3 Glacier** | Amazon S3 Glacier storage class | Secure, durable, very low-cost storage for archiving and long-term backups. The source module describes it as designed for 99.999999999% (11 nines) of durability. | Data that needs to be retained for a long time but is not accessed frequently. |

### Easy way to remember storage services

- **S3:** Stores objects such as files, images, backups, and data.
- **EBS:** Provides block storage for EC2 workloads.
- **EFS:** Provides a shared file system that can grow or shrink automatically.
- **S3 Glacier:** Provides low-cost storage for long-term archives and backups.

## 2.5 Compute Service Category

Compute services provide the processing power needed to run applications and code.

| Service | What it does | Simple explanation |
|---|---|---|
| **Amazon EC2** | Provides resizable compute capacity as virtual machines in the cloud. | Rent virtual servers and manage the computing environment you need. |
| **Amazon EC2 Auto Scaling** | Automatically adds or removes EC2 instances based on conditions you define. | Adjust the number of EC2 servers as demand changes. |
| **Amazon ECS** | Provides scalable container orchestration and supports Docker containers. | Run and manage containerised applications. |
| **Amazon ECR** | Provides a managed registry for Docker container images. | Store, manage, and deploy container images. |
| **AWS Elastic Beanstalk** | Deploys and scales web applications and services on familiar servers such as Apache and Microsoft IIS. | Deploy an application without manually managing every part of the environment. |
| **AWS Lambda** | Runs code without requiring you to provision or manage servers. You pay for the compute time used, with no charge when the code is not running. | Run code when an event or request triggers it, without managing servers. |
| **Amazon EKS** | Helps deploy, manage, and scale containerised applications that use Kubernetes on AWS. | Use managed Kubernetes on AWS. |
| **AWS Fargate** | A compute engine for Amazon ECS that lets you run containers without managing servers or clusters. | Run containers without managing the underlying servers or clusters. |

### Easy way to remember compute services

- **EC2:** Virtual servers.
- **EC2 Auto Scaling:** Automatically adjusts the number of EC2 instances.
- **ECS:** Manages containers.
- **ECR:** Stores container images.
- **Elastic Beanstalk:** Helps deploy and scale web applications.
- **Lambda:** Runs code without server management.
- **EKS:** Managed Kubernetes service.
- **Fargate:** Runs containers without managing servers or clusters.

## 2.6 Database Service Category

AWS database services provide different ways to store, organise, and query data.

| Service | What it does | Simple explanation |
|---|---|---|
| **Amazon RDS** | Makes it easier to set up, operate, and scale relational databases in the cloud. It automates tasks such as hardware provisioning, database setup, patching, and backups. | A managed relational database service. |
| **Amazon Aurora** | A MySQL- and PostgreSQL-compatible relational database. The source module states that it can be up to five times faster than standard MySQL databases and three times faster than standard PostgreSQL databases. | A high-performance relational database compatible with MySQL and PostgreSQL. |
| **Amazon Redshift** | Runs analytics queries against petabytes of data stored in Redshift and directly against exabytes of data stored in Amazon S3. | A data warehouse service for large-scale analytics. |
| **Amazon DynamoDB** | A key-value and document database with single-digit millisecond performance at any scale, plus built-in security, backup, restore, and in-memory caching features. | A managed NoSQL database for fast lookups. |

### Easy way to remember database services

- **RDS:** Managed relational databases.
- **Aurora:** MySQL- and PostgreSQL-compatible relational database.
- **Redshift:** Data warehousing and analytics.
- **DynamoDB:** Key-value and document NoSQL database.

## 2.7 Networking and Content Delivery Service Category

These services connect cloud resources, manage network traffic, and deliver content to users.

| Service | What it does | Simple explanation |
|---|---|---|
| **Amazon VPC** | Creates logically isolated sections of the AWS Cloud. | Your private, logically separated network inside AWS. |
| **Elastic Load Balancing (ELB)** | Automatically distributes incoming application traffic across targets such as EC2 instances, containers, IP addresses, and Lambda functions. | Shares incoming traffic across multiple resources. |
| **Amazon CloudFront** | A fast CDN that securely delivers data, videos, applications, and APIs around the world with low latency and high transfer speeds. | Caches and delivers content closer to users. |
| **AWS Transit Gateway** | Connects multiple VPCs and on-premises networks through a central gateway. | A central connection point for networks. |
| **Amazon Route 53** | A scalable DNS service that routes users to internet applications and translates domain names into IP addresses. | Converts domain names, such as `www.example.com`, into IP addresses. |
| **AWS Direct Connect** | Establishes a dedicated private network connection from a data centre or office to AWS. | Provides a dedicated connection between an organisation's network and AWS; the module notes that it can reduce network costs and increase bandwidth throughput. |
| **AWS VPN** | Provides a secure private tunnel from a network or device to the AWS global network. | Creates a secure connection to AWS over a VPN. |

### Easy way to remember networking services

- **VPC:** Creates an isolated network in AWS.
- **ELB:** Distributes incoming traffic.
- **CloudFront:** Delivers content globally with lower latency.
- **Transit Gateway:** Connects multiple networks through one gateway.
- **Route 53:** DNS and domain-name routing.
- **Direct Connect:** Dedicated private network connection to AWS.
- **VPN:** Secure private tunnel to AWS.

## 2.8 Security, Identity, and Compliance Service Category

These services help manage identities, permissions, security, encryption, and compliance.

| Service | What it does | Simple explanation |
|---|---|---|
| **AWS IAM** | Manages access to AWS services and resources. It lets you create users and groups and allow or deny permissions. | Controls who can access AWS and what they can do. |
| **AWS Organizations** | Helps manage multiple AWS accounts and restrict which services and actions are allowed in those accounts. | Centrally manages and controls multiple AWS accounts. |
| **Amazon Cognito** | Adds user sign-up, sign-in, and access control to web and mobile applications. | Handles authentication for your application's users. |
| **AWS Artifact** | Provides on-demand access to AWS security and compliance reports and selected online agreements. | Lets you access AWS compliance documents and reports. |
| **AWS Key Management Service (KMS)** | Lets you create and manage keys and control encryption across AWS services and applications. | Manages encryption keys. |
| **AWS Shield** | A managed Distributed Denial of Service (DDoS) protection service for applications running on AWS. | Helps protect applications from DDoS attacks. |

### Easy way to remember security services

- **IAM:** Users, roles, and permissions.
- **Organizations:** Manage multiple AWS accounts.
- **Cognito:** User sign-up and sign-in for applications.
- **Artifact:** Security and compliance reports.
- **KMS:** Encryption-key management.
- **Shield:** DDoS protection.

## 2.9 AWS Cost Management Service Category

These services help you understand, track, and control AWS spending.

| Service | What it does | Simple explanation |
|---|---|---|
| **AWS Cost and Usage Report** | Provides detailed AWS cost and usage data, including metadata about services, pricing, and reservations. | Gives detailed records of AWS spending and usage. |
| **AWS Budgets** | Lets you set custom budgets and alerts you when actual or forecasted costs or usage exceed your budget. | Sets spending limits and sends alerts when you approach or exceed them. |
| **AWS Cost Explorer** | Provides an interface to visualise, understand, and manage AWS costs and usage over time. | Helps analyse where and when you spend money on AWS. |

### Easy way to remember cost services

- **Cost and Usage Report:** Detailed spending and usage data.
- **Budgets:** Set budgets and receive alerts.
- **Cost Explorer:** Visualise and analyse costs over time.

## 2.10 Management and Governance Service Category

These services help you access, monitor, manage, audit, and improve AWS resources.

| Service | What it does | Simple explanation |
|---|---|---|
| **AWS Management Console** | Provides a web-based graphical interface for accessing an AWS account. Some newly launched features may not have all capabilities available in the console immediately. | Manage AWS through a website and graphical interface. |
| **AWS Config** | Tracks resource inventory and changes. | Records resource configurations and changes over time. |
| **Amazon CloudWatch** | Monitors AWS resources and applications. | Collects monitoring information and helps you observe performance. |
| **AWS Auto Scaling** | Provides features to scale multiple resources according to demand. | Automatically adjusts resources as demand changes. |
| **AWS Command Line Interface (AWS CLI)** | Provides a unified command-line tool for managing AWS services. | Manage AWS by entering commands in a terminal. |
| **AWS Trusted Advisor** | Helps optimise performance and security. | Provides recommendations for improving an AWS environment. |
| **AWS Well-Architected Tool** | Helps review and improve workloads using AWS architectural best practices. | Reviews workloads and highlights areas for improvement. |
| **AWS CloudTrail** | Tracks user activity and API usage. | Records actions taken in an AWS account for auditing. |

### Easy way to remember management services

- **Management Console:** Graphical web interface.
- **Config:** Tracks resource configurations and changes.
- **CloudWatch:** Monitors resources and applications.
- **Auto Scaling:** Adjusts resource capacity.
- **CLI:** Manages AWS through commands.
- **Trusted Advisor:** Gives optimisation recommendations.
- **Well-Architected Tool:** Reviews workloads.
- **CloudTrail:** Tracks account activity and API calls.

## 2.11 Quick Service Category Revision

| Service category | Main purpose | Important services from this module |
|---|---|---|
| **Storage** | Store files, objects, blocks, and archives. | S3, EBS, EFS, S3 Glacier |
| **Compute** | Run virtual machines, code, and containers. | EC2, EC2 Auto Scaling, ECS, ECR, Elastic Beanstalk, Lambda, EKS, Fargate |
| **Database** | Store and query structured or non-relational data. | RDS, Aurora, Redshift, DynamoDB |
| **Networking and Content Delivery** | Connect networks and deliver traffic or content. | VPC, ELB, CloudFront, Transit Gateway, Route 53, Direct Connect, VPN |
| **Security, Identity, and Compliance** | Manage access, identity, encryption, and protection. | IAM, Organizations, Cognito, Artifact, KMS, Shield |
| **Cost Management** | Track and control AWS costs. | Cost and Usage Report, Budgets, Cost Explorer |
| **Management and Governance** | Monitor, configure, audit, and manage resources. | Management Console, Config, CloudWatch, Auto Scaling, CLI, Trusted Advisor, Well-Architected Tool, CloudTrail |

### Section 2 - Key Takeaways

- AWS services are grouped into categories based on the tasks they perform.
- The source module lists 23 AWS service categories.
- The course focuses on seven categories: Compute, Cost Management, Database, Management and Governance, Networking and Content Delivery, Security Identity and Compliance, and Storage.
- Each category contains multiple services with different purposes.
- Choose AWS services according to the application's requirements.

# 3. Hands-on Activity: AWS Management Console Clickthrough

The module includes an activity in which you explore the AWS Management Console and learn where services are located and how AWS resources are organised.

## 3.1 Activity Instructions

1. Launch the Sandbox hands-on environment and connect to the AWS Management Console.
2. Explore the AWS Management Console.
3. Open the **Services** menu and notice how AWS services are grouped into categories.
   - For example, Amazon EC2 appears in the **Compute** category.
4. Answer these questions:
   - **Question 1:** Under which service category does IAM appear?
   - **Question 2:** Under which service category does Amazon VPC appear?
5. Open the **Amazon VPC** service.
6. Check the Region menu in the top-right corner. It may show a Region such as **N. Virginia**.
7. Change the Region to another location, such as **EU (London)**.
8. Select **Subnets** from the left-side menu.
   - The activity describes three subnets in the selected Region.
   - Select one subnet and view its details.
   - **Question 3:** Does a subnet exist at the Region level or the Availability Zone level?
9. Select **Your VPCs**.
   - An existing VPC is already selected.
   - **Question 4:** Does a VPC exist at the Region level or the Availability Zone level?
10. Consider the following services:
    - Amazon EC2
    - IAM
    - AWS Lambda
    - Amazon Route 53
    - **Question 5:** Which of these services are global instead of Regional?

## 3.2 Activity Answer Key

| Question | Correct answer | Explanation |
|---|---|---|
| **1. Under which category does IAM appear?** | Security, Identity, and Compliance | IAM manages identities and permissions. |
| **2. Under which category does Amazon VPC appear?** | Networking and Content Delivery | VPC provides logically isolated networking in AWS. |
| **3. At what level do subnets exist?** | Availability Zone level | A subnet belongs to a specific Availability Zone within a Region. |
| **4. At what level does a VPC exist?** | Region level | A VPC is associated with a Region and can contain subnets in multiple AZs. |
| **5. Which listed services are global?** | IAM and Route 53 | In this activity, EC2 and Lambda are Regional, while IAM and Route 53 are global. |

### Important distinction: Global, Regional, and Availability Zone-level

The activity demonstrates that AWS services and resources do not all operate at the same geographical level.

- **Global:** The activity identifies IAM and Route 53 as global services.
- **Regional:** The activity identifies Amazon EC2 and AWS Lambda as Regional services. A VPC also exists at the Region level.
- **Availability Zone-level:** A subnet exists within a specific Availability Zone.

**Remember:** A Region contains multiple AZs, and an AZ contains one or more data centres. A subnet is associated with an AZ, while a VPC is created at the Region level.

# 4. Module Wrap-up

## 4.1 Module Summary

After completing this module, you should be able to:

1. Identify the differences between AWS Regions, Availability Zones, and edge locations.
2. Identify AWS services and service categories.

The most important infrastructure concepts are:

- **Region:** A geographical area where AWS operates infrastructure.
- **Availability Zone:** An isolated location inside a Region, made up of one or more data centres.
- **Data centre:** The physical facility where data is stored and processed.
- **Edge location:** A Point of Presence used to deliver content or handle requests closer to users.
- **Regional edge cache:** A cache that stores less frequently accessed content closer to users than the origin server.

The main service categories discussed in the module are Storage, Compute, Database, Networking and Content Delivery, Security Identity and Compliance, Cost Management, and Management and Governance.

## 4.2 Sample Exam Question

**Question:** Which component of AWS Global Infrastructure does Amazon CloudFront use to ensure low-latency delivery?

| Option | Answer choice |
|---|---|
| A | AWS Regions |
| B | AWS edge locations |
| C | AWS Availability Zones |
| D | Amazon Virtual Private Cloud (Amazon VPC) |

<details>
<summary><strong>Show answer and explanation</strong></summary>

**Correct answer: B - AWS edge locations**

**Keywords in the question:** CloudFront and low-latency delivery.

Amazon CloudFront is a Content Delivery Network (CDN). It uses AWS edge locations to deliver content closer to end users, helping reduce latency.

Why the other options are incorrect:

- **A - AWS Regions:** Regions are geographical areas that contain AWS infrastructure, but they are not the specific component named for CloudFront's nearby content delivery in this question.
- **C - AWS Availability Zones:** AZs are isolated infrastructure locations inside a Region and are mainly used to improve application availability and resiliency.
- **D - Amazon VPC:** A VPC provides a logically isolated network inside AWS; it is not the component CloudFront uses for edge content delivery.

</details>

## 4.3 Additional Resources

The source module recommends these resources for further learning:

- **AWS Global Infrastructure:** <https://aws.amazon.com/about-aws/global-infrastructure/>
- **AWS Regional Services List:** <https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/>
- **AWS Cloud Products:** <https://aws.amazon.com/products/>

---

# Quick Revision Sheet

## AWS Global Infrastructure

| Term | Remember this |
|---|---|
| **Region** | A geographical area containing two or more Availability Zones. |
| **Availability Zone (AZ)** | An isolated location within a Region, containing one or more data centres. |
| **Data centre** | A physical facility where data is stored and processed. |
| **Point of Presence (PoP)** | A global network location that includes edge locations and Regional edge caches. |
| **Edge location** | Helps deliver content close to end users. |
| **Regional edge cache** | Stores less frequently accessed CloudFront content before it must be fetched from the origin. |

## Region Selection Factors

1. Data governance and legal requirements.
2. Proximity to customers and latency.
3. Availability of required AWS services.
4. Cost of services in the Region.

## Infrastructure Features

- **Elasticity:** Resources increase or decrease as demand changes.
- **Scalability:** Infrastructure can grow to support more workload.
- **Fault tolerance:** A system continues working despite component failures.
- **High availability:** Services remain operational with minimal downtime.

## Important Services at a Glance

| Service | One-line meaning |
|---|---|
| **EC2** | Virtual servers. |
| **S3** | Object storage. |
| **EBS** | Block storage for EC2. |
| **EFS** | Managed shared file storage. |
| **S3 Glacier** | Low-cost archive storage. |
| **Lambda** | Run code without managing servers. |
| **RDS** | Managed relational database. |
| **Aurora** | MySQL- and PostgreSQL-compatible relational database. |
| **Redshift** | Data warehouse for analytics. |
| **DynamoDB** | Managed key-value and document NoSQL database. |
| **VPC** | Logically isolated network in AWS. |
| **ELB** | Distributes incoming application traffic. |
| **CloudFront** | CDN that delivers content with low latency. |
| **Route 53** | DNS and domain-name routing. |
| **IAM** | Manages users, roles, and permissions. |
| **Cognito** | Adds sign-up and sign-in to applications. |
| **KMS** | Manages encryption keys. |
| **Shield** | DDoS protection. |
| **CloudWatch** | Monitors AWS resources and applications. |
| **CloudTrail** | Tracks account activity and API usage. |
| **AWS Config** | Tracks resource configurations and changes. |
| **AWS Budgets** | Sets budgets and spending alerts. |
| **Cost Explorer** | Visualises and analyses AWS costs. |

## Exam-Focused Facts

- A Region normally contains **two or more Availability Zones**.
- An Availability Zone consists of **one or more data centres**.
- Customers select an AZ, not an individual data centre.
- Data is **not automatically replicated between Regions**; you control cross-Region replication.
- AWS recommends distributing important resources across multiple AZs for resiliency.
- **CloudFront uses edge locations** to deliver content with low latency.
- **Regional edge caches** help with content that is not accessed frequently enough to remain in an edge location.
- **IAM and Route 53** are identified as global in the module's console activity.
- **EC2 and Lambda** are identified as Regional in the module's console activity.
- A **VPC** exists at the Region level.
- A **subnet** exists at the Availability Zone level.
- The sample exam question's answer is **B - AWS edge locations**.

---

*These notes simplify the wording of AWS Academy Cloud Foundations, Module 3 (2022), while retaining the module's topics, service names, examples, activity instructions, answer key, sample exam question, and recommended resources. Historical prices and infrastructure counts are labelled as figures from the source material.*
