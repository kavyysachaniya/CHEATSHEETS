# Chapter 1: Cloud Concepts Overview

**Course:** AWS Academy Cloud Foundations  
**Source:** AWS Academy Cloud Foundations - Module 1: *Cloud Concepts Overview*  
**Source copyright:** © 2022 Amazon Web Services, Inc. or its affiliates. All rights reserved.

---

## What You Will Learn

This chapter introduces cloud computing, explains why organisations use it, introduces Amazon Web Services (AWS), and describes the AWS Cloud Adoption Framework (AWS CAF).

By the end of this chapter, you should be able to:

1. Explain the different cloud computing service and deployment models.
2. Describe the six main advantages of cloud computing.
3. Recognise the main AWS service categories and some important services in each category.
4. Explain the purpose and six perspectives of the AWS Cloud Adoption Framework (AWS CAF).

The module finishes with a knowledge check to test your understanding.

# 1. Introduction to Cloud Computing

## 1.1 What Is Cloud Computing?

**Reflection prompt from the module:** What does cloud computing mean to you? Try writing a one-sentence definition before reading the explanation below.

**Cloud computing** is the delivery of IT resources - such as computing power, databases, storage, and applications - over the internet whenever they are needed. You pay for the resources you use, usually through a **pay-as-you-go** pricing model.

These resources run on servers in large data centres around the world. When you use a cloud provider such as AWS, the provider owns and maintains the underlying computers and makes their resources available to you.

You can combine different cloud services like building blocks to create solutions for your business or technical needs.

**In simple words:** Instead of buying and maintaining your own servers, you rent the computing resources you need through the internet and pay for what you use.

Further reading: <https://aws.amazon.com/what-is-cloud-computing/>

## 1.2 Infrastructure as Software

Cloud computing changes how we think about IT infrastructure:

- **Traditional approach:** Infrastructure is treated as physical hardware that an organisation must buy, install, protect, and maintain.
- **Cloud approach:** Infrastructure is treated more like software. You can create, change, increase, decrease, or remove resources when needed.

This makes infrastructure easier and faster to manage.

## 1.3 Traditional Computing Model

In traditional computing, an organisation usually owns or manages its physical infrastructure, often in its own data centre. This is called **on-premises infrastructure**.

Traditional hardware solutions require:

- Physical space for servers and other equipment.
- Staff to install, operate, and maintain the equipment.
- Physical security and infrastructure planning.
- A large initial investment, also called **capital expenditure (CapEx)**.
- Time to purchase, receive, configure, and install hardware. This is known as the hardware procurement cycle.

### The capacity problem

Before buying hardware, an organisation must estimate how much computing power and storage it will need. These estimates are often based on expected maximum usage, or **peak demand**.

This creates two possible problems:

1. **Overestimating capacity:** The organisation buys more hardware than it needs. Extra resources remain unused, but the organisation has still paid for them.
2. **Underestimating capacity:** The organisation buys too little hardware. When demand becomes higher than expected, it may not have enough resources to serve users properly.

When requirements change, the organisation must spend more time and money to buy and install additional hardware or replace its existing setup.

**Example:** To launch a new website using the traditional model, a company may need to buy servers, install them in a data centre, connect them to the network, and manage them itself or hire someone to do it. This process can be expensive and slow.

## 1.4 Cloud Computing Model

In cloud computing, infrastructure is treated as software rather than fixed physical hardware.

Cloud resources:

- Are flexible and can be selected according to the application's needs.
- Can be created when required and removed when no longer needed.
- Can scale up or down, often automatically.
- Are charged according to usage, so you generally pay for what you consume.
- Can be changed more quickly, easily, and cost-effectively than physical hardware.

Cloud resources can be treated as temporary: create them when needed and remove them when they are no longer useful.

Cloud computing also reduces routine infrastructure work such as buying hardware, maintaining servers, and estimating capacity. This lets developers and IT teams spend more time on work that directly supports their goals.

**Main idea:** Traditional computing requires you to plan and purchase hardware in advance. Cloud computing lets you request the resources you need when you need them.

## 1.5 Cloud Service Models

There are three main cloud service models. They provide different levels of control over IT resources.

| Model | Full form | What the provider offers | What it means in simple terms | Level of control |
|---|---|---|---|---|
| **IaaS** | Infrastructure as a Service | Basic IT building blocks such as networking, virtual or dedicated computers, and storage. | You rent the basic infrastructure and have more control over how it is configured and used. | Highest of the three |
| **PaaS** | Platform as a Service | A platform that reduces the need to manage the underlying hardware and operating systems. | You focus mainly on deploying and managing your application instead of managing the underlying infrastructure. | Middle |
| **SaaS** | Software as a Service | A complete software product that the provider runs and manages. | You simply use the software; the provider manages the application and its infrastructure. | Lowest of the three |

### Understanding each model

#### IaaS - Infrastructure as a Service

IaaS provides the basic building blocks of cloud IT. These usually include:

- Networking features.
- Computers, either virtual machines or dedicated hardware.
- Data storage.

It offers the highest level of flexibility and management control among the three service models. It is also the closest to the traditional IT infrastructure that many IT teams already know.

#### PaaS - Platform as a Service

PaaS reduces the amount of underlying infrastructure you must manage. The provider generally takes care of the hardware and operating system, allowing you to focus on deploying and managing your application.

#### SaaS - Software as a Service

SaaS provides a finished software product. The provider runs and maintains the software and manages the infrastructure behind it.

You do not need to worry about maintaining the application or its servers. You mainly focus on using the software.

**Example from the module:** Web-based email is SaaS. You can send and receive emails without managing the email application's servers, operating systems, or product maintenance.

### Easy way to remember

- **IaaS:** Rent the infrastructure.
- **PaaS:** Use a platform to build and run your application.
- **SaaS:** Use a ready-made application.

The amount of control generally decreases from **IaaS → PaaS → SaaS**.

## 1.6 Cloud Deployment Models

A deployment model describes where an application's resources run and how its environment is set up. There are three main models.

| Model | Where it runs | Simple explanation |
|---|---|---|
| **Cloud** | Fully in the cloud | All parts of the application run in the cloud. The application may have been built there or migrated from existing infrastructure. |
| **Hybrid** | A combination of cloud and non-cloud infrastructure | Cloud resources are connected to existing resources, commonly an organisation's on-premises systems. |
| **On-premises (private cloud)** | In the organisation's own environment | Resources run on-premises, often using virtualisation and resource-management tools. |

### Cloud deployment

A cloud-based application is fully deployed in the cloud: all parts of it run there.

It may be:

- Built directly in the cloud.
- Migrated from existing infrastructure to take advantage of cloud computing.

It can use basic infrastructure services or higher-level services that reduce the work of managing, designing, and scaling the underlying infrastructure.

### Hybrid deployment

A hybrid deployment connects cloud resources with resources that remain outside the cloud.

The most common example is connecting a cloud environment to an organisation's existing on-premises infrastructure. This allows the organisation to expand into the cloud while still connecting to its internal systems.

### On-premises deployment (private cloud)

In this model, resources are deployed in the organisation's own environment. Virtualisation and resource-management tools may be used, and this setup is sometimes called a **private cloud**.

It does not provide many of the benefits of public cloud computing, but an organisation may choose it when dedicated resources are important. It is often similar to traditional IT infrastructure, although it may use virtualisation and application-management tools to improve resource usage.

## 1.7 AWS and Traditional IT: Similar Services

AWS offers services that perform jobs similar to parts of a traditional on-premises IT environment.

| Traditional IT component | Similar AWS service or feature | Main purpose |
|---|---|---|
| Firewalls | AWS Security Groups | Control allowed network traffic. |
| Access Control Lists (ACLs) | Network ACLs | Control network access. |
| Administrators and access management | AWS Identity and Access Management (IAM) | Manage identities and permissions. |
| Routers, network pipelines, and switches | Elastic Load Balancing and Amazon VPC | Support networking and traffic distribution. |
| On-premises servers | Amazon Machine Images (AMIs) and Amazon EC2 instances | Provide server computing resources. |
| Direct Attached Storage (DAS) | Amazon EBS | Provide block storage. |
| Storage Area Networks (SAN) | Amazon EFS | Provide network-based file storage. |
| Network Attached Storage (NAS) | Amazon S3 | Provide network-accessible object storage. |
| Relational Database Management System (RDBMS) | Amazon RDS | Provide a managed relational database service. |

Other AWS services named in the comparison are:

- **Amazon EBS:** Amazon Elastic Block Store.
- **Amazon EFS:** Amazon Elastic File System.
- **Amazon S3:** Amazon Simple Storage Service.
- **Amazon RDS:** Amazon Relational Database Service.
- **Amazon VPC:** Amazon Virtual Private Cloud.
- **Amazon EC2:** Amazon Elastic Compute Cloud.
- **AMI:** Amazon Machine Image.

The key point is that AWS provides services for many of the tasks traditionally performed in a data centre. AWS services and features can be combined to build solutions similar to those built with traditional IT infrastructure.

### Section 1 - Key Takeaways

- Cloud computing delivers IT resources over the internet on demand, usually with pay-as-you-go pricing.
- It allows infrastructure to be managed more like software than fixed hardware.
- The three service models are **IaaS, PaaS, and SaaS**.
- The three deployment models are **Cloud, Hybrid, and On-premises (Private Cloud)**.
- AWS has services that provide alternatives to many traditional IT components.

# 2. Advantages of Cloud Computing

Cloud computing offers six main advantages. These explain why many organisations choose to move applications and infrastructure to the cloud.

## 2.1 Trade Capital Expense for Variable Expense

**Capital expenditure (CapEx)** is money spent to buy, upgrade, or maintain long-term physical assets, such as buildings, equipment, and servers.

In a traditional data centre, an organisation must invest in hardware before knowing exactly how much of it will be used. It may also have to pay for unused capacity.

With cloud computing, the organisation can pay for resources when it uses them and for the amount it actually consumes. This changes much of the spending from a large upfront investment to a usage-based, or **variable**, expense.

Benefits:

- Less money is needed upfront to buy servers and data-centre equipment.
- The organisation pays for the resources it consumes.
- Resources can be added in minutes instead of waiting weeks or days for hardware.
- Less infrastructure maintenance is required, leaving more time for the organisation's main business goals.

**Remember:** Traditional model = invest in capacity first. Cloud model = pay for the capacity you use.

## 2.2 Benefit from Massive Economies of Scale

Cloud providers such as AWS serve many customers. By combining the resource usage of hundreds of thousands of customers, they can operate at a very large scale.

This is called **economies of scale**. The provider's large combined usage can reduce the cost per customer, and the savings can be passed on through lower pay-as-you-go prices.

**In simple words:** Because AWS serves many customers together, it can achieve lower costs than an individual organisation might achieve by building and operating everything alone.

## 2.3 Stop Guessing Capacity

With traditional infrastructure, organisations must estimate future demand before buying hardware. If they estimate incorrectly, they may have either unused resources or insufficient capacity.

Cloud computing reduces this problem because you can:

- Use more resources when demand increases.
- Use fewer resources when demand decreases.
- Scale resources up or down as required, often within minutes.

This means you do not have to permanently purchase enough hardware for the highest possible demand.

**Remember:** Cloud capacity can follow demand instead of being fixed by an early hardware estimate.

## 2.4 Increase Speed and Agility

In a cloud environment, new IT resources can often be made available with just a few clicks.

In the traditional model, it might take weeks to request, purchase, and install resources. In the cloud, the same type of resources may be available in minutes.

This helps organisations:

- Develop and test ideas faster.
- Experiment more easily.
- Launch applications sooner.
- Reduce the time and cost of development.

**Agility** means being able to respond and make changes quickly.

## 2.5 Stop Spending Money on Running and Maintaining Data Centres

When an organisation uses cloud computing, it can spend less time and money on the physical work involved in running its own data centre.

Instead of concentrating on tasks such as installing, stacking, powering, and maintaining servers, the organisation can focus more on projects that make its business different and better serve its customers.

**Main idea:** Spend less effort managing infrastructure and more effort improving the business and serving customers.

## 2.6 Go Global in Minutes

AWS has Regions around the world. You can deploy an application in multiple AWS Regions with only a few clicks.

This can help you:

- Make an application available in different parts of the world.
- Reduce latency for customers by placing resources closer to them.
- Provide a better experience to users in different locations.
- Expand globally with relatively little effort and cost.

### Section 2 - Key Takeaways

The six advantages of cloud computing are:

1. **Trade capital expense for variable expense.**
2. **Benefit from massive economies of scale.**
3. **Stop guessing capacity.**
4. **Increase speed and agility.**
5. **Stop spending money on running and maintaining data centres.**
6. **Go global in minutes.**

# 3. Introduction to Amazon Web Services (AWS)

## 3.1 What Is a Web Service?

A **web service** is software that makes its functionality available over the internet or a private network (intranet).

It uses a standard format to exchange requests and responses. Examples of these formats include:

- **XML:** Extensible Markup Language.
- **JSON:** JavaScript Object Notation.

A web service commonly communicates through an **Application Programming Interface (API)**. An API allows one application or system to request information or an action from another service.

A web service is not limited to one operating system or programming language. It can describe its interface through an interface definition file and can be discovered by other software.

### Simple request-response flow

1. A client sends a request message.
2. The request travels over the internet or network to the web service.
3. The web service processes the request.
4. The service sends a response message back to the client.

## 3.2 What Is AWS?

**Amazon Web Services (AWS)** is a secure cloud platform that provides a broad range of cloud-based products and services around the world.

AWS gives you on-demand access to resources such as:

- Computing power.
- Storage.
- Networking.
- Databases.
- Other IT resources and management tools.

You can provision and launch AWS resources when you need them. They can often be ready to use within minutes.

### Main features of AWS

- **On-demand access:** Create resources when you need them.
- **Flexibility:** Reconfigure and update your environment as your needs change.
- **Scalability:** Increase or decrease resources automatically to match usage patterns.
- **Usage-based cost:** Pay for the individual services you use, for the time you use them.
- **Resource control:** Shut resources down temporarily or permanently when they are no longer required.
- **Services work together:** Combine services like building blocks to create complete and scalable solutions.

AWS usage is generally treated as an **operational expense (OpEx)** rather than a large upfront capital expense (CapEx).

## 3.3 Categories of AWS Services

AWS services are organised into categories. Each category contains services that perform related tasks. You can select services from different categories and combine them to build a solution.

The module shows the following AWS service categories:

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

Each category has one or more services. You choose the services that match your business goals and technical requirements.

## 3.4 Example: Combining AWS Services

Imagine you are building an application that collects and stores customer data.

The module gives the following example:

1. Customers send data to **Amazon EC2** instances. EC2 belongs to the Compute category.
2. The EC2 servers collect data in one-minute batches.
3. The servers create an object for each customer and store it in **Amazon S3**. S3 belongs to the Storage category.
4. **Amazon DynamoDB**, a non-relational database service, can store an index that helps the application find all objects for a particular customer over a chosen period.
5. The services can run inside an **Amazon VPC**, which belongs to the Networking category.

This example combines services from four categories:

| Category | AWS service | Role in the example |
|---|---|---|
| Compute | Amazon EC2 | Receives and processes customer data. |
| Storage | Amazon S3 | Stores customer data as objects. |
| Database | Amazon DynamoDB | Stores an index to help find the objects. |
| Networking | Amazon VPC | Provides the virtual network environment. |

**Main lesson:** AWS services are designed to work together. You can combine services from different categories to build a complete application.

## 3.5 Choosing the Right AWS Service

The AWS service you choose depends on your business goals and technology requirements. There may be several services that can help with a similar task, but they offer different features and levels of management.

The module lists these compute-related choices and example situations:

| AWS service | When you might choose it |
|---|---|
| **Amazon EC2** - <https://aws.amazon.com/ec2/> | You want complete control over your AWS computing resources. |
| **AWS Lambda** - <https://aws.amazon.com/lambda/> | You want to run your code without managing or provisioning servers. |
| **AWS Elastic Beanstalk** - <https://aws.amazon.com/elasticbeanstalk/> | You want a service that deploys, manages, and scales your web applications. |
| **Amazon Lightsail** - <https://aws.amazon.com/lightsail/> | You need a lightweight cloud platform for a simple web application. |
| **AWS Batch** - <https://aws.amazon.com/batch/> | You need to run hundreds of thousands of batch workloads. |
| **AWS Outposts** - <https://aws.amazon.com/outposts/> | You want to run AWS infrastructure in your on-premises data centre. |
| **Amazon ECS** - <https://aws.amazon.com/ecs/> | A container service option listed by the module. |
| **Amazon EKS** - <https://aws.amazon.com/eks/> | A Kubernetes service option listed by the module. |
| **AWS Fargate** - <https://aws.amazon.com/fargate/> | You want to implement a containers or microservices architecture. |
| **VMware Cloud on AWS** - <https://aws.amazon.com/vmware/> | You have an on-premises server virtualisation platform that you want to migrate to AWS. |

The number of AWS services and available options continues to grow. The important point is to select a service based on the needs of the solution, not simply because it is available.

## 3.6 AWS Services Covered in This Course

The module focuses on commonly used services in seven main groups. The lists below preserve the services named in the course.

### A. Compute Services

Compute services provide the processing resources used to run applications and code.

- **Amazon EC2** - Amazon Elastic Compute Cloud
- **AWS Lambda**
- **AWS Elastic Beanstalk**
- **Amazon EC2 Auto Scaling**
- **Amazon ECS** - Amazon Elastic Container Service
- **Amazon EKS** - Amazon Elastic Kubernetes Service
- **Amazon ECR** - Amazon Elastic Container Registry
- **AWS Fargate**

### B. Storage Services

Storage services let you store and retrieve application data and files.

- **Amazon S3** - Amazon Simple Storage Service
- **Amazon S3 Glacier**
- **Amazon EFS** - Amazon Elastic File System
- **Amazon EBS** - Amazon Elastic Block Store

### C. Database Services

Database services store and manage structured or unstructured application data.

- **Amazon RDS** - Amazon Relational Database Service
- **Amazon DynamoDB**
- **Amazon Redshift**
- **Amazon Aurora**

### D. Networking and Content Delivery Services

These services support private networking, routing, traffic distribution, and content delivery.

- **Amazon VPC** - Amazon Virtual Private Cloud
- **Amazon Route 53**
- **Amazon CloudFront**
- **Elastic Load Balancing**

### E. Security, Identity, and Compliance Services

These services help manage identities, permissions, security, and compliance-related tasks.

- **AWS IAM** - AWS Identity and Access Management
- **Amazon Cognito**
- **AWS Shield**
- **AWS Artifact**
- **AWS KMS** - AWS Key Management Service

### F. Management and Governance Services

These services help monitor, manage, configure, and organise AWS resources and accounts.

- **AWS Trusted Advisor**
- **AWS CloudWatch**
- **AWS CloudTrail**
- **AWS Well-Architected Tool**
- **AWS Auto Scaling**
- **AWS Command Line Interface (AWS CLI)**
- **AWS Config**
- **AWS Management Console**
- **AWS Organizations**

### G. AWS Cost Management Services

These services help review and manage AWS spending.

- **AWS Cost & Usage Report**
- **AWS Budgets**
- **AWS Cost Explorer**

## 3.7 Important AWS Service Abbreviations

The module uses the following full service names:

| Abbreviation | Full name |
|---|---|
| **EBS** | Amazon Elastic Block Store |
| **EC2** | Amazon Elastic Compute Cloud |
| **ECR** | Amazon Elastic Container Registry |
| **ECS** | Amazon Elastic Container Service |
| **EFS** | Amazon Elastic File System |
| **EKS** | Amazon Elastic Kubernetes Service |
| **RDS** | Amazon Relational Database Service |
| **S3** | Amazon Simple Storage Service |
| **VPC** | Amazon Virtual Private Cloud |
| **IAM** | AWS Identity and Access Management |
| **KMS** | AWS Key Management Service |

## 3.8 Three Ways to Interact with AWS

There are three main ways to create and manage resources on AWS.

| Method | How it works | Best understood as |
|---|---|---|
| **AWS Management Console** | Provides a graphical user interface for most AWS features. | Use the website and click through menus and forms. |
| **AWS Command Line Interface (AWS CLI)** | Provides commands that can be run from scripts or a terminal on Linux, macOS, or Microsoft Windows. | Manage AWS by typing commands. |
| **Software Development Kits (SDKs)** | Provide packages for popular programming languages so applications can access AWS services directly from code. | Manage and use AWS from your own program. |

### 1. AWS Management Console

The console provides an easy-to-use graphical interface for most AWS features. Some newly launched features may not have every capability available in the console immediately.

### 2. AWS Command Line Interface (AWS CLI)

The AWS CLI provides utilities that you can run through individual commands or scripts. It supports Linux, macOS, and Microsoft Windows.

### 3. Software Development Kits (SDKs)

AWS SDKs provide packages for programming languages such as Java and Python. They allow you to use AWS services from existing applications and to build applications that deploy and monitor systems through code.

All three methods use a common REST-like API as the foundation for interacting with AWS.

Further reading: <https://aws.amazon.com/tools/>

### Section 3 - Key Takeaways

- AWS is a secure cloud platform with a wide range of global cloud services.
- AWS services are grouped into categories, and each category contains multiple services.
- Services can be combined like building blocks to create applications and larger solutions.
- Choose services according to your business goals and technical requirements.
- You can interact with AWS through the **Management Console**, **AWS CLI**, or **SDKs**.

# 4. Moving to the AWS Cloud: AWS Cloud Adoption Framework (AWS CAF)

## 4.1 Why Organisations Need a Cloud Adoption Plan

Moving to the cloud is not just a technology change. For most organisations, cloud adoption does not happen instantly.

A successful move requires alignment between three elements:

1. **People** - the employees, leaders, and teams involved.
2. **Processes** - the way work is planned, approved, managed, and completed.
3. **Technology** - the systems, infrastructure, applications, and tools being used.

Cloud adoption changes how technology is obtained, used, managed, budgeted, and paid for. Because of this, the organisation must discuss and plan the changes across all relevant departments, not only the IT department.

Stakeholders both inside and outside IT need to support the transition.

## 4.2 What Is the AWS Cloud Adoption Framework (AWS CAF)?

The **AWS Cloud Adoption Framework (AWS CAF)** provides guidance and best practices to help organisations plan and complete a successful move to cloud computing.

It helps an organisation:

- Understand its current situation and its desired future situation.
- Identify the changes needed to move from the current state to the target state.
- Find gaps in the skills, roles, and processes required for cloud adoption.
- Build a complete approach to cloud computing across the organisation and throughout the IT lifecycle.
- Create focused workstreams to address the gaps and support the cloud journey.

Each organisation's cloud adoption journey is different. However, people, processes, and technology must work together for the transition to succeed.

## 4.3 Six Perspectives of AWS CAF

AWS CAF groups its guidance into six areas called **perspectives**. Each perspective covers a set of capabilities and responsibilities managed by related stakeholders.

The six perspectives are:

1. Business
2. People
3. Governance
4. Platform
5. Security
6. Operations

The perspectives are divided into two broad groups:

| Business capabilities | Technical capabilities |
|---|---|
| Business | Platform |
| People | Security |
| Governance | Operations |

In other words, **Business, People, and Governance** focus mainly on business capabilities. **Platform, Security, and Operations** focus mainly on technical capabilities.

### 4.3.1 Business Perspective

**Main purpose:** Make sure IT supports the organisation's business needs and that IT investments produce clear business results.

**Typical stakeholders:**

- Business managers
- Finance managers
- Budget owners
- Strategy stakeholders

**Capabilities:**

- IT finance
- IT strategy
- Benefits realisation
- Business risk management

**Simple explanation:** The Business perspective connects technology decisions with business goals. It helps the organisation build a strong business case for cloud adoption and decide which cloud initiatives should be prioritised.

### 4.3.2 People Perspective

**Main purpose:** Prepare employees and teams for the new roles, skills, and ways of working required by cloud adoption.

**Typical stakeholders:**

- Human resources (HR)
- Staffing teams
- People managers

**Capabilities:**

- Resource management
- Incentive management
- Career management
- Training management
- Organisational change management

**Simple explanation:** Cloud adoption may require new skills, responsibilities, and team structures. The People perspective helps identify these needs and plan training, staffing, and organisational changes so the organisation can become more agile.

### 4.3.3 Governance Perspective

**Main purpose:** Align IT strategy and goals with business strategy and goals, while increasing the value of IT investments and reducing business risks.

**Typical stakeholders:**

- Chief Information Officer (CIO)
- Programme managers
- Enterprise architects
- Business analysts
- Portfolio managers

**Capabilities:**

- Portfolio management
- Programme and project management
- Business performance measurement
- Licence management

**Simple explanation:** Governance makes sure cloud work is properly planned, measured, and managed. It helps the organisation make sure that technology investments support business goals and risks are controlled.

### 4.3.4 Platform Perspective

**Main purpose:** Understand, design, and communicate the organisation's IT systems and how they connect. It also helps define the architecture of the target cloud environment.

**Typical stakeholders:**

- Chief Technology Officer (CTO)
- IT managers
- Solutions architects

**Capabilities:**

- Compute provisioning
- Network provisioning
- Storage provisioning
- Database provisioning
- Systems and solution architecture
- Application development

**Simple explanation:** The Platform perspective focuses on the technical design of the cloud environment. It includes planning how computing, networking, storage, databases, and applications will be provided and connected. AWS CAF also offers principles and patterns for building new cloud solutions and migrating existing on-premises workloads to the cloud.

### 4.3.5 Security Perspective

**Main purpose:** Make sure the organisation meets its security objectives, including visibility, auditability, control, and agility.

**Typical stakeholders:**

- Chief Information Security Officer (CISO)
- IT security managers
- IT security analysts

**Capabilities:**

- Identity and access management
- Detective control
- Infrastructure security
- Data protection
- Incident response

**Simple explanation:** The Security perspective helps the organisation choose and implement the security controls it needs to protect systems and data and respond to security incidents.

### 4.3.6 Operations Perspective

**Main purpose:** Define and support the organisation's day-to-day, quarterly, and yearly operations.

**Typical stakeholders:**

- IT operations managers
- IT support managers

**Capabilities:**

- Service monitoring
- Application performance monitoring
- Resource inventory management
- Release management and change management
- Reporting and analytics
- Business continuity and disaster recovery
- IT service catalogue

**Simple explanation:** The Operations perspective focuses on keeping services running and supporting normal business activities. It helps define operating procedures and identify the process changes and training needed for successful cloud adoption.

## 4.4 AWS CAF - Quick Revision Table

| Perspective | Main focus | Stakeholders to remember |
|---|---|---|
| **Business** | Connect IT investments with business needs and measurable results. | Business managers, finance managers, budget owners, strategy stakeholders |
| **People** | Identify skill gaps and manage training, staffing, and organisational change. | HR, staffing teams, people managers |
| **Governance** | Align IT and business strategies; manage projects, performance, and risks. | CIO, programme managers, enterprise architects, business analysts, portfolio managers |
| **Platform** | Design and provide the technical cloud environment. | CTO, IT managers, solutions architects |
| **Security** | Protect systems and data and meet security objectives. | CISO, IT security managers, IT security analysts |
| **Operations** | Run, monitor, support, and maintain business services. | IT operations managers, IT support managers |

### Section 4 - Key Takeaways

- Cloud adoption usually takes planning; it is not an instant change for most organisations.
- Successful adoption requires alignment between **people, processes, and technology**.
- AWS CAF provides guidance and best practices for planning the cloud adoption journey.
- AWS CAF has six perspectives: **Business, People, Governance, Platform, Security, and Operations**.
- Each perspective contains capabilities owned or managed by relevant stakeholders.

# 5. Module Wrap-Up

After completing this module, you should be able to:

- Define different types of cloud computing models.
- Describe the six advantages of cloud computing.
- Recognise the main AWS service categories and core services.
- Review the AWS Cloud Adoption Framework (AWS CAF).

The module asks you to complete a knowledge check to review these concepts.

## 5.1 Sample Certification Exam Question

**Question:** Why is AWS more economical than traditional data centres for applications with varying compute workloads?

| Option | Answer choice |
|---|---|
| **A** | Amazon Elastic Compute Cloud (Amazon EC2) costs are billed on a monthly basis. |
| **B** | Customers retain full administrative access to their Amazon EC2 instances. |
| **C** | Amazon EC2 instances can be launched on-demand when needed. |
| **D** | Customers can permanently run enough instances to handle peak workloads. |

<details>
<summary><strong>Correct answer and explanation</strong></summary>

**Correct answer: C - Amazon EC2 instances can be launched on-demand when needed.**

The question is about applications whose computing needs change. With AWS, customers can launch EC2 instances when they need extra capacity and avoid keeping unnecessary instances running all the time. This helps reduce the cost of unused capacity.

Why the other choices are not correct:

- **A:** Monthly billing is not the reason AWS is more economical for workloads that change. The important point is the ability to provision resources when needed.
- **B:** Administrative access is about control, not the cost advantage described in the question.
- **D:** Keeping enough instances running permanently for peak demand can leave resources unused during quieter periods. That is the capacity problem cloud computing helps reduce.

</details>

## 5.2 Additional Learning Resources

The original module recommends these resources for further learning:

1. **What is AWS? - YouTube video:**  
   <https://www.youtube.com/watch?v=mZ5H8sn_2ZI&feature=youtu.be>
2. **Cloud computing with AWS / What is AWS?:**  
   <https://aws.amazon.com/what-is-aws/>
3. **Overview of Amazon Web Services whitepaper:**  
   <https://d1.awsstatic.com/whitepapers/aws-overview.pdf>
4. **An Overview of the AWS Cloud Adoption Framework whitepaper:**  
   <https://d1.awsstatic.com/whitepapers/aws_cloud_adoption_framework.pdf>
5. **6 Strategies for Migrating Applications to the Cloud - AWS Cloud Enterprise Strategy blog post:**  
   <https://aws.amazon.com/blogs/enterprise-strategy/6-strategies-for-migrating-applications-to-the-cloud/>

---

## Quick Revision: Chapter 1 at a Glance

### Cloud computing

- IT resources delivered over the internet.
- Available on demand.
- Usually pay-as-you-go.

### Service models

- **IaaS:** Infrastructure - most control.
- **PaaS:** Platform - focus on applications.
- **SaaS:** Finished software - least infrastructure management.

### Deployment models

- **Cloud:** Everything runs in the cloud.
- **Hybrid:** Cloud + on-premises resources.
- **On-premises / Private cloud:** Resources run in the organisation's own environment.

### Six advantages of cloud computing

1. Trade capital expense for variable expense.
2. Benefit from massive economies of scale.
3. Stop guessing capacity.
4. Increase speed and agility.
5. Stop spending money on running and maintaining data centres.
6. Go global in minutes.

### Three ways to interact with AWS

1. AWS Management Console - graphical interface.
2. AWS CLI - commands and scripts.
3. SDKs - use AWS services from code.

### Six AWS CAF perspectives

- **Business:** Business goals and IT value.
- **People:** Skills, staffing, and training.
- **Governance:** Strategy, projects, and risk.
- **Platform:** Cloud architecture and infrastructure.
- **Security:** Protection and security controls.
- **Operations:** Monitoring and day-to-day running.

---

*End of Chapter 1.*
