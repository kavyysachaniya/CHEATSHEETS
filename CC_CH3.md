# CC Chapter 3 – Cloud Economics and Billing

**Source:** AWS Academy Cloud Foundations – Module 2: Cloud Economics and Billing  
**Format:** Simplified study notes | No images

---

## Chapter Overview

This module explains how AWS pricing works, how to compare the cost of traditional IT infrastructure with cloud infrastructure, and how to manage AWS accounts, bills, budgets, and technical support.

### Topics Covered

1. Fundamentals of AWS Pricing
2. Total Cost of Ownership (TCO)
3. AWS Organizations
4. AWS Billing and Cost Management
5. AWS Technical Support

### Learning Objectives

After studying this chapter, you should be able to:

- Explain the basic AWS pricing philosophy.
- Identify the main factors that affect AWS costs.
- Explain Total Cost of Ownership (TCO) and its components.
- Understand the purpose of the AWS Pricing Calculator.
- Explain how AWS Organizations manages multiple AWS accounts.
- Identify the main features of the AWS Billing Dashboard.
- Explain AWS Bills, Cost Explorer, Budgets, and Cost and Usage Reports.
- Compare the different AWS Support plans.

---

# 1. Fundamentals of AWS Pricing

## 1.1 Main Factors That Affect AWS Cost

There are three main factors that affect the cost of using AWS:

| Factor | What it means | How you are charged |
|---|---|---|
| **Compute** | Processing power used by your applications, such as EC2 instances. | Usually per hour or per second, depending on the service and instance type. |
| **Storage** | The amount of data you store in AWS. | Usually per GB stored. |
| **Data Transfer** | Data moving into or out of AWS services. | Outbound data transfer is generally charged per GB. |

### Important Data Transfer Rules

- **Inbound data transfer:** Usually free, with some exceptions.
- **Data transfer between AWS services in the same Region:** Usually free, with some exceptions.
- **Outbound data transfer:** Usually charged. Outbound usage can be combined across services and billed as AWS Data Transfer Out.
- Always check the pricing page for the particular service because charges and exceptions can differ.

## 1.2 AWS Pricing Philosophy

AWS follows a utility-based pricing model. This means you generally pay for the resources you actually use instead of buying all the hardware in advance.

The four main ideas are:

1. **Pay for what you use.**
2. **Pay less when you reserve resources.**
3. **Pay less when you use more.**
4. **Pay even less as AWS grows.**

AWS services can generally be started or stopped when needed. The model does not require a traditional long-term contract for every service.

## 1.3 Pay for What You Use

You pay only for the AWS services and resources you consume, and for the time you use them.

**Example:** Instead of buying and maintaining a physical server for a website, you can launch a cloud server when required and pay for its usage.

**Benefits:**

- No large upfront investment in servers or data centers.
- Less money spent on unused capacity.
- Easier to respond to changing business needs.
- More time and money can be spent on developing the actual product or service.

## 1.4 Pay Less When You Reserve Resources

For certain services, such as Amazon EC2 and Amazon RDS, AWS offers reserved-capacity pricing options. The module describes potential savings of up to **75%** compared with equivalent On-Demand capacity.

The three payment options described in the module are:

| Option | Full form | Payment method | Discount level described in the module |
|---|---|---|---|
| **AURI** | All Upfront Reserved Instance | Pay the full amount in advance. | Highest discount |
| **PURI** | Partial Upfront Reserved Instance | Pay part of the amount in advance. | Lower than all-upfront |
| **NURI** | No Upfront Reserved Instance | Pay nothing in advance. | Smaller discount |

**Remember:** A larger upfront payment generally gives a larger discount. A no-upfront option requires less initial money but provides a smaller discount.

Reserved capacity can help an organization:

- Reduce costs for predictable workloads.
- Plan budgets more accurately.
- Meet business policies that require longer-term commitments.

## 1.5 Pay Less by Using More

AWS offers **volume-based discounts** for some services. This means the price per unit can become lower as usage increases.

This is also called **tiered pricing**.

Examples mentioned in the module include:

- Amazon Simple Storage Service (Amazon S3)
- Amazon Elastic Block Store (Amazon EBS)
- Amazon Elastic File System (Amazon EFS)

For these storage services, higher usage can lead to a lower price per GB in applicable pricing tiers.

AWS also provides different storage options based on how often data is accessed and how quickly it needs to be retrieved. Choosing the right storage option can reduce cost while meeting performance, security, and durability needs.

## 1.6 Pay Even Less as AWS Grows

As AWS grows, it can improve its operations and benefit from economies of scale.

AWS works to reduce:

- Data center hardware costs.
- Power consumption.
- Operational costs.
- The cost of running its infrastructure.

AWS can pass some of these savings to customers through lower prices. The course material states that AWS had reduced prices 75 times as of September 2019. This is a historical figure from the course, not a current pricing count.

The module also explains that newer, higher-performing resources may replace older resources without an additional charge for the improvement itself, depending on the service and offering.

## 1.7 Custom Pricing

AWS can provide custom pricing for customers with:

- Very high usage volumes.
- Large projects.
- Special or unique requirements.

Custom pricing is an option when the standard pricing models do not fit a project's needs.

## 1.8 AWS Free Tier

The **AWS Free Tier** is designed to help new customers try AWS services and learn how to use the platform.

The course material describes free usage for up to one year for eligible new customers and selected services. It gives examples such as:

- Amazon EC2 T2 micro instance usage.
- Amazon S3.
- Amazon EBS.
- Elastic Load Balancing.
- Some AWS data transfer usage.

The Free Tier applies only to selected services, usage amounts, and conditions. Do not assume that every AWS service or unlimited usage is free.

Official resource: [AWS Free Tier](https://aws.amazon.com/free/)

## 1.9 Services That Have No Additional Service Charge

The module lists the following services or features as available without an additional service charge:

| Service or feature | Main purpose |
|---|---|
| **Amazon VPC** | Creates a logically isolated virtual network in AWS. |
| **AWS Identity and Access Management (IAM)** | Controls who can access AWS services and resources. |
| **Consolidated Billing** | Combines billing for multiple AWS accounts in an organization. |
| **AWS Elastic Beanstalk** | Helps deploy and manage applications. |
| **AWS CloudFormation** | Creates and manages groups of AWS resources using templates. |
| **Auto Scaling** | Automatically adds or removes resources according to defined conditions. |
| **AWS OpsWorks** | Helps deploy and operate applications. |

**Important:** A service may have no additional service charge, but the AWS resources used by or created through that service may still cost money.

**Example:** Auto Scaling itself may not have an additional service charge, but the extra EC2 instances launched by Auto Scaling are billable resources.

### AWS Accounts and AISPL Accounts

The source material explains that the seller of record can differ:

- AWS accounts are administered by Amazon Web Services, Inc.
- AISPL accounts are administered by Amazon Internet Services Private Limited.
- The module states that an account created using an Indian address may have AISPL as its default seller of record and may be billed in Indian Rupees (INR).

Reference from the course: [Determine your seller of record](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-account-payment-aispl.html#determine-seller)

## 1.10 Key Takeaways – AWS Pricing

- AWS generally follows a **pay-as-you-go** model.
- The three main cost factors are compute, storage, and data transfer.
- Inbound data transfer and same-Region transfer are usually free, but exceptions exist.
- Outbound data transfer is generally charged.
- Reserving resources can reduce costs for suitable workloads.
- Some services offer volume-based or tiered pricing.
- The AWS Free Tier applies only to eligible services and usage limits.
- A service being free does not mean the resources it uses are also free.

---

# 2. Total Cost of Ownership (TCO)

## 2.1 On-Premises vs. AWS Cloud

**On-premises infrastructure** means a company owns and operates its own servers, networking equipment, storage, and data center facilities.

**Cloud infrastructure** means the company uses resources provided by a cloud provider, such as AWS, instead of purchasing and maintaining all the physical infrastructure itself.

| On-premises infrastructure | AWS Cloud |
|---|---|
| Requires purchasing hardware and software. | Resources are provided on demand. |
| Requires data center space, power, and cooling. | AWS manages the physical data center infrastructure. |
| Requires staff to maintain hardware and systems. | AWS manages the underlying cloud infrastructure. |
| Often needs large upfront investment. | Usually uses consumption-based pricing. |
| Scaling up can take time and money. | Resources can be scaled up or down more easily. |
| Fixed costs continue even when capacity is unused. | Resources can often be stopped or removed when no longer needed. |

The main difference is that traditional infrastructure involves buying, building, and maintaining resources, while cloud computing focuses on using resources when required.

## 2.2 What Is Total Cost of Ownership (TCO)?

**Total Cost of Ownership (TCO)** is a financial estimate of all the direct and indirect costs of owning, operating, and maintaining a system.

It is used to compare the cost of running an IT environment on-premises with the cost of running the same workload on AWS.

### Why Is TCO Used?

TCO helps an organization:

- Compare the cost of an on-premises environment with an AWS environment.
- Understand the complete cost of running a system, not just the purchase price.
- Prepare budgets.
- Build a business case for moving to the cloud.
- Make informed infrastructure decisions.

## 2.3 Main On-Premises Cost Categories

The module groups data center costs into four main categories:

| Cost category | Examples |
|---|---|
| **1. Server costs** | Servers, rack chassis, power distribution units (PDUs), top-of-rack (TOR) switches, operating systems, virtualization licenses, and maintenance. |
| **2. Storage costs** | Storage disks, storage area network (SAN) or Fibre Channel (FC) switches, storage administration, and storage facilities. |
| **3. Network costs** | Local area network (LAN) switches, load balancers, bandwidth, network administration, and related facilities. |
| **4. IT labor costs** | Staff time for server administration and other IT operations. |

### Facilities Costs

The physical equipment also requires facilities. These costs can include:

- Space or floor area.
- Electricity and power distribution.
- Cooling.
- Building maintenance and upgrades.
- Physical security and taxes.

Other possible costs include database software, management software, middle-tier software, security administration, and application administration.

### Direct and Indirect Costs

- **Direct costs:** Costs directly associated with running the equipment, such as hardware, power, floor space, and IT staff.
- **Indirect costs:** Supporting costs such as network infrastructure, storage infrastructure, and other services needed to keep the system running.

A good TCO comparison should include both direct and indirect costs. The cost list in the course is an example, not a complete list of every possible expense.

## 2.4 Example: On-Premises vs. AWS Cost Comparison

The course presents a three-year comparison between an on-premises setup and a similar AWS setup.

### On-Premises Setup

- One virtual machine.
- 4 CPUs.
- 16 GB RAM.
- Linux operating system.
- Average utilization of 100%.
- Optimized for RAM.

### AWS Setup

- One Amazon EC2 `m4.xlarge` instance.
- 4 CPUs.
- 16 GB RAM.
- A three-year Partial Upfront Reserved Instance (PURI).

### Cost Comparison From the Course

| Environment | Three-year total cost |
|---|---:|
| On-premises | $167,422 |
| AWS Cloud | $7,509 |
| **Estimated savings** | **$159,913 (96%)** |

The example also states that the AWS estimate includes business-level support and a three-year Partial Upfront EC2 Reserved Instance.

**Why is AWS cheaper in this example?** The on-premises setup continues to incur costs even when its capacity is not fully used. AWS resources can be started when needed and stopped when they are no longer required.

**Note:** The course says that additional direct and indirect costs of the on-premises setup were not included in this example. The figures are an illustration from the course, not a current AWS quote.

## 2.5 AWS Pricing Calculator

The **AWS Pricing Calculator** helps estimate the cost of AWS services before building or deploying a solution.

Official website: [AWS Pricing Calculator](https://calculator.aws/)

### Uses of the Pricing Calculator

- Estimate monthly AWS costs.
- Find opportunities to reduce costs.
- Model a solution before building it.
- Explore the pricing and calculations behind an estimate.
- Compare available instance types and contract terms.
- Organize services into named groups.

Groups can be used to organize estimates by:

- Department.
- Cost center.
- Product.
- Application architecture.

### Understanding a Pricing Estimate

The calculator presents three important totals:

| Estimate field | Meaning |
|---|---|
| **First 12 months total** | Estimated cost for the first 12 months, including upfront and monthly costs for the estimate. |
| **Total upfront** | Estimated amount paid at the beginning when setting up the solution. |
| **Total monthly** | Estimated amount spent each month while the solution is running. |

The course gives this example:

- First 12 months total: **$886.92**
- Total upfront: **$0**
- Total monthly: **$73.91**

You can create different groups for different solution designs and compare their estimated costs.

## 2.6 Hard Benefits and Soft Benefits of Cloud Adoption

Cloud adoption can provide financial benefits as well as business benefits.

### Hard Benefits

Hard benefits are direct and visible savings that are easier to measure.

Examples:

- Reduced spending on compute, storage, networking, and security.
- Reduced hardware and software purchases (capital expenditure or CapEx).
- Lower operational costs.
- Reduced backup and disaster recovery costs.
- Reduced need for operations personnel.

### Soft Benefits

Soft benefits are valuable improvements that may be difficult to measure in exact monetary terms.

Examples:

- Reusing services and applications to build or change solutions more easily.
- Increased developer productivity.
- Improved customer satisfaction.
- More agile business processes.
- Faster response to new business opportunities.
- Increased global reach.

## 2.7 TCO and Return on Investment (ROI)

**TCO** focuses on how much it costs to own and operate a solution.

**Return on Investment (ROI)** considers the value generated compared with the money spent and saved.

A useful cloud evaluation should consider both:

1. Hard benefits, such as measurable cost reductions.
2. Soft benefits, such as faster development, improved customer satisfaction, and greater agility.

Looking only at direct infrastructure costs may not show the full business value of moving to the cloud.

## 2.8 Case Study: Delaware North

The course uses Delaware North as an example of a company that evaluated moving its infrastructure to AWS.

### Background

- Delaware North is a food and hospitality company.
- It serves more than 500 million customers annually.
- It operates at more than 200 locations worldwide.
- The course describes it as a business with approximately $3 billion in annual revenue.

### Challenges

- Its on-premises data center was becoming expensive and inefficient.
- The company needed to deploy new solutions quickly.
- It had to keep upgrading aging hardware.
- Traditional infrastructure made it harder to respond quickly to business growth.

### Requirements for a New Solution

The company wanted a solution that could:

- Handle all its enterprise workloads.
- Support critical business functions.
- Improve efficiency and reduce costs.
- Remove repetitive work, such as software patching.
- Demonstrate a positive ROI.

### Solution

- Delaware North moved its on-premises data center workloads to AWS.
- It eliminated **205 servers**, approximately **90%** of the servers described in the case study.
- It moved nearly all applications to AWS.
- It used three-year Amazon EC2 Reserved Instances.
- It retained about 20 servers on-premises for communications and file-and-print tasks while evaluating whether to move those workloads later.

Applications mentioned in the case study included Fiorano middleware, Crystal Reports, QLIK business intelligence solutions, Citrix virtual desktops, and Microsoft System Center Configuration Manager.

### Financial Result

The course reports estimated savings of **$3.5 million over five years** by moving from the on-premises data center to AWS and using three-year EC2 Reserved Instances and renewals.

### Other Benefits

- Better security and compliance support.
- Improved disaster recovery and business continuity.
- Increased computing capacity.
- Faster deployment of new services.
- Better operational efficiency.
- Continuous cost optimization.

For example, provisioning a new business unit reportedly went from taking two to three weeks to taking about one day. The DevOps team could also launch resources and push out a service in minutes instead of waiting weeks.

### Case Study – Main Lesson

Cloud adoption can provide more than direct cost savings. It can also improve security, disaster recovery, speed, flexibility, and the ability to support business growth.

## 2.9 Key Takeaways – TCO

- TCO includes all direct and indirect costs of owning and operating a system.
- A proper comparison should include servers, storage, networking, facilities, software, and IT labor.
- On-premises infrastructure can have high fixed costs.
- AWS uses consumption-based pricing, making it easier to scale resources according to demand.
- The AWS Pricing Calculator estimates costs before deployment.
- Hard benefits are measurable savings; soft benefits are business improvements that are harder to measure.
- ROI considers both the costs and the value generated.

---

# 3. AWS Organizations

## 3.1 What Is AWS Organizations?

**AWS Organizations** is a free account management service that lets you combine multiple AWS accounts into one organization and manage them centrally.

It helps businesses manage accounts, access policies, security, compliance, and billing from one place.

### Main Benefits

- Centrally manage access policies across multiple AWS accounts.
- Control which AWS services can be used by accounts.
- Automatically create and manage AWS accounts.
- Combine bills from multiple AWS accounts.
- Get a combined view of account charges and benefit from eligible volume discounts based on combined usage.

## 3.2 AWS Organizations Terminology

An AWS Organization has a hierarchical structure.

| Term | Simple meaning |
|---|---|
| **Organization** | The collection of AWS accounts managed together. |
| **Root** | The top-level container of the organization. |
| **Organizational Unit (OU)** | A container used to group AWS accounts. An OU can also contain other OUs. |
| **Account** | A standard AWS account that contains AWS resources. |
| **Policy** | A set of rules or restrictions applied to accounts or organizational units. |

### How the Structure Works

- The root is at the top of the hierarchy.
- OUs are created under the root or under other OUs.
- AWS accounts are placed inside OUs or managed under the organization.
- A policy attached to a node in the hierarchy can affect the child OUs and accounts below it.
- An OU can have only one parent.
- Each account can belong to exactly one OU at a time, according to the course material.

**Easy way to remember:** Root → Organizational Units → Accounts.

## 3.3 Key Features of AWS Organizations

### 1. Policy-Based Account Management

You can create policies that apply rules across multiple AWS accounts.

### 2. Group-Based Account Management

You can group accounts into OUs and attach policies to those groups. This makes it easier to apply the same controls to multiple accounts.

### 3. Automated Account Management

AWS Organizations provides APIs that help automate tasks such as creating and managing AWS accounts.

### 4. Consolidated Billing

Consolidated billing combines charges from multiple AWS accounts into one billing view and allows the organization to use a single payment method.

Benefits include:

- One bill for multiple accounts.
- Easier tracking of charges for each account.
- Combined usage can help qualify for volume-based pricing benefits.
- Centralized billing management.

## 3.4 IAM Policies vs. Service Control Policies (SCPs)

AWS Organizations uses **Service Control Policies (SCPs)** to set permission boundaries for accounts. SCPs do not replace IAM policies.

| IAM Policy | Service Control Policy (SCP) |
|---|---|
| Controls what IAM users, groups, and roles can do. | Controls which AWS services and actions are available to accounts in an organization. |
| Applied to IAM users, groups, or roles. | Applied to the organization root, OUs, or accounts. |
| Can allow or deny access to services, resources, and API actions. | Can allow or deny access for accounts and the IAM identities inside those accounts. |
| Does not restrict the AWS account root user. | Applies to all IAM users, groups, and roles in the affected account, including the account root user. |

**Important distinction:** IAM policies decide what an identity can do. SCPs set the maximum permissions available to accounts in the organization. An SCP does not automatically grant permissions; IAM policies are still needed to grant access.

## 3.5 Steps to Set Up AWS Organizations

The course describes the following basic setup process:

1. **Create an organization.** Use your current AWS account as the primary account. Invite an existing AWS account and create another member account if needed.
2. **Create organizational units.** Make OUs and place the member accounts into the appropriate OUs.
3. **Create service control policies.** Define restrictions on the AWS actions that can be used in member accounts.
4. **Test the policies.** Sign in with users from the relevant accounts or OUs and verify that the policies work as expected. The IAM Policy Simulator can also help test and troubleshoot policies.

Reference: [IAM Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)

## 3.6 AWS Organizations Limits Mentioned in the Course

The course lists the following example limits:

| Item | Limit described in the course |
|---|---:|
| Number of roots | 1 |
| Number of organizational units | 1,000 |
| Number of policies | 1,000 |
| Maximum control policy document size | 5,120 bytes |
| OU nesting | Up to 5 levels under a root |
| Invitations sent per day | 20 |
| Member accounts created concurrently | 5 |
| Entities to which a policy can be attached | Unlimited |
| Name length | Up to 250 Unicode characters |
| Number of accounts | Varies |

These are the limits stated in the course material. Actual service quotas can change, so check the AWS documentation when configuring a real organization.

## 3.7 Ways to Access AWS Organizations

You can manage AWS Organizations using four methods:

| Method | Description |
|---|---|
| **AWS Management Console** | Browser-based graphical interface. |
| **AWS Command Line Interface (CLI)** | Run commands from a terminal or script. |
| **Software Development Kits (SDKs)** | Use AWS libraries in programming languages such as Java, Python, Ruby, and .NET. |
| **HTTPS Query API** | Send HTTPS requests directly to AWS Organizations. Requests must be digitally signed using your credentials. |

## 3.8 Key Takeaways – AWS Organizations

- AWS Organizations centrally manages multiple AWS accounts.
- The organization contains a root, OUs, accounts, and policies.
- OUs help group accounts according to business or technical needs.
- Consolidated billing provides one combined billing view.
- IAM policies manage permissions for identities; SCPs set permission limits for accounts.
- Organizations can be managed through the Console, CLI, SDKs, and HTTPS API.

---

# 4. AWS Billing and Cost Management

## 4.1 What Is AWS Billing and Cost Management?

AWS Billing and Cost Management is the collection of tools used to:

- Pay AWS bills.
- Monitor service usage and spending.
- Understand where money is being spent.
- Create budgets and alerts.
- Forecast future costs and usage.
- Find opportunities to optimize spending.

You can choose a time period and view cost data at monthly or daily levels. You can also filter and group the data to understand costs by different dimensions.

## 4.2 AWS Billing Dashboard

The **AWS Billing Dashboard** gives an overview of your AWS spending.

It helps you:

- Check your month-to-date expenditure.
- Identify the services that account for most of your spending.
- Understand how your costs are changing.
- View a forecast of your spending for the current month.

### Important Dashboard Sections

| Section | What it shows |
|---|---|
| **Spend Summary** | Last month's spending, estimated month-to-date costs, and a forecast of the current month's total cost. |
| **Month-to-Date Spend by Service** | The services used most and the share of costs associated with each service. |

## 4.3 Main AWS Cost Management Tools

The main tools covered in the module are:

1. AWS Bills
2. AWS Cost Explorer
3. AWS Budgets
4. AWS Cost and Usage Reports

## 4.4 AWS Bills

The **AWS Bills** page shows the costs incurred during a billing period.

It provides:

- Costs for each AWS service.
- A breakdown by AWS Region.
- A breakdown by linked AWS account.
- Current and detailed information about charges and usage.

Use AWS Bills when you need to inspect the actual charges that make up your bill.

## 4.5 AWS Cost Explorer

**AWS Cost Explorer** helps you visualize, understand, and manage AWS costs and usage over time.

It presents cost information in charts and reports so that you can identify spending patterns.

### What Can Cost Explorer Do?

- Display charts of AWS costs and usage.
- Show cost data for the previous 13 months, as described in the course.
- Forecast spending for the next 3 months.
- Identify spending patterns and possible cost problems.
- Show which AWS services are used most.
- Analyze metrics such as traffic by Availability Zone or usage by linked account.

The course also describes a default report that shows the services with the highest costs. The monthly running costs report summarizes the previous three months and provides a forecast for the coming month with a confidence interval.

**Remember:** Cost Explorer is mainly for exploring and analyzing past, current, and forecasted cost data.

## 4.6 AWS Budgets

**AWS Budgets** lets you set spending or usage limits and track whether you are staying within them.

You can:

- Set a custom budget.
- Track costs or usage.
- Create monthly, quarterly, or yearly budgets.
- Customize the budget start and end dates.
- Receive alerts when actual or forecasted costs exceed a chosen amount.

### Budget Notifications

Budget alerts can be sent through:

- Email.
- Amazon Simple Notification Service (Amazon SNS).

**Example:** You set a monthly budget of $100. AWS Budgets can notify you when your spending exceeds the limit or when your forecast indicates that you may exceed it.

**Remember:** AWS Budgets is for setting limits and receiving alerts. Cost Explorer is for visualizing and analyzing spending.

## 4.7 AWS Cost and Usage Report (CUR)

The **AWS Cost and Usage Report** provides detailed information about AWS costs and usage in one place.

It includes:

- Usage for each service category.
- Hourly or daily line-item details.
- Usage for an account and its users.
- Tax information when tax allocation is enabled.

You can ask AWS to publish these reports to an Amazon S3 bucket. The course states that the reports can be updated once per day.

**Remember:** The Cost and Usage Report is useful when you need detailed, granular billing and usage information.

## 4.8 Quick Comparison of Billing Tools

| Tool | Main purpose | Remember it as |
|---|---|---|
| **AWS Bills** | Shows charges by service, Region, and linked account. | Detailed bill |
| **Cost Explorer** | Visualizes historical and forecasted costs and usage. | Analyze spending |
| **AWS Budgets** | Sets cost or usage targets and sends alerts. | Track limits and alerts |
| **Cost and Usage Report** | Provides detailed hourly or daily billing and usage records. | Detailed usage report |
| **Billing Dashboard** | Gives a high-level view of current and forecast spending. | Spending overview |

## 4.9 Key Takeaways – Billing and Cost Management

- The Billing Dashboard provides an overview of AWS spending.
- AWS Bills shows the charges that make up the bill.
- Cost Explorer displays spending patterns and forecasts.
- AWS Budgets tracks cost or usage targets and sends alerts.
- The Cost and Usage Report provides detailed usage and cost records.
- These tools help organizations understand, monitor, control, and optimize AWS spending.

---

# 5. AWS Technical Support

## 5.1 AWS Support

AWS Support provides tools and expert guidance for customers at different stages of cloud adoption.

Support can be useful for customers who are:

- Experimenting with AWS.
- Running production applications.
- Using AWS for business-critical workloads.

The level of support depends on the customer's requirements and selected support plan.

## 5.2 Additional Support Resources

The course highlights three important support resources:

| Resource | Purpose |
|---|---|
| **Technical Account Manager (TAM)** | Provides proactive guidance, architectural reviews, and ongoing communication. |
| **AWS Trusted Advisor** | Checks an AWS environment and recommends ways to improve areas such as cost, performance, and security. |
| **AWS Support Concierge** | Helps with billing and account-related questions. It handles non-technical billing and account issues. |

### Easy Way to Remember

- **TAM:** Guidance and planning.
- **Trusted Advisor:** Recommendations and best practices.
- **Support Concierge:** Billing and account assistance.

## 5.3 Four AWS Support Plans

AWS Support has four plans described in the course:

1. Basic Support
2. Developer Support
3. Business Support
4. Enterprise Support

### 1. Basic Support

Designed for customers who need basic self-service resources.

It includes:

- 24/7 access to customer service for account and billing-related assistance as described in the course.
- Documentation, whitepapers, and support forums.
- Product FAQs and the Resource Center.
- Six core AWS Trusted Advisor checks.
- AWS Personal Health Dashboard.

**Important:** Basic Support does not include technical support cases.

### 2. Developer Support

Designed for customers who are testing, experimenting, or doing early development on AWS.

It is suitable for customers who:

- Are exploring AWS services.
- Need guidance during development.
- Run non-production workloads or applications.
- Want technical support while learning or building.

The course describes this plan as providing support during business hours.

### 3. Business Support

Designed for customers running production workloads on AWS.

It is suitable for customers who:

- Run one or more applications in production.
- Use multiple AWS services or rely heavily on important services.
- Need their business applications to be available, scalable, and secure.

The course describes Business Support as providing 24/7 support.

### 4. Enterprise Support

Designed for customers running business-critical or mission-critical workloads.

It is suitable for customers who:

- Need proactive management to improve efficiency and availability.
- Want to build and operate workloads using AWS best practices.
- Need AWS expertise for launches and migrations.
- Need a Technical Account Manager (TAM).

The TAM is the primary point of contact for ongoing support. The TAM learns about the customer's use case and technology architecture and provides technical guidance.

The course describes Enterprise Support as providing 24/7 support.

## 5.4 Case Severity Levels

The severity of a support case affects the response time. The course identifies five levels:

| Severity | Meaning |
|---|---|
| **Critical** | The business is at risk because critical application functions are unavailable. |
| **Urgent** | The business is significantly affected because important application functions are unavailable. |
| **High** | Important application functions are impaired or performing poorly. |
| **Normal** | Non-critical functions are behaving abnormally, or there is a time-sensitive development question. |
| **Low** | A general development question or a feature request. |

## 5.5 Support Plan Response Times

The following response targets are shown in the course's support comparison table:

| Support plan | Critical | Urgent | High | Normal | Low |
|---|---:|---:|---:|---:|---:|
| **Basic** | No case support | No case support | No case support | No case support | No case support |
| **Developer** | No case support | No case support | No case support | 12 hours or less | 24 hours or less |
| **Business** | 1 hour or less | 4 hours or less | 12 hours or less | 12 hours or less | 24 hours or less |
| **Enterprise** | 15 minutes or less | 1 hour or less | 4 hours or less | 12 hours or less | 24 hours or less |

**Important:** These are the response targets shown in the course material. The support plan and its current terms should be checked in AWS documentation when making a real purchasing decision.

## 5.6 Choosing a Support Plan

| Your situation | Plan described in the course |
|---|---|
| You are learning AWS and mainly need documentation and forums. | Basic |
| You are developing or testing applications that are not yet in production. | Developer |
| You are running production applications and need 24/7 technical support. | Business |
| Your workloads are business-critical and you need proactive guidance and a TAM. | Enterprise |

## 5.7 Support Plan Scavenger Hunt Activity

The course includes an activity in which students work in groups of four or five.

The task is to:

1. Read a business case.
2. Recommend the most suitable AWS Support plan.
3. Explain the reasons for selecting that plan.
4. Present the recommendation and decision-making criteria to the class.

The best plan depends on the workload, business importance, need for 24/7 support, and need for proactive guidance.

## 5.8 Key Takeaways – Technical Support

- AWS offers Basic, Developer, Business, and Enterprise Support plans.
- Basic Support has self-service resources but no technical support cases.
- Developer Support is aimed at early development and non-production workloads.
- Business Support is aimed at production workloads.
- Enterprise Support is aimed at business-critical workloads and includes a TAM.
- Trusted Advisor provides recommendations; Support Concierge helps with billing and account questions.
- Case severity affects the expected response time.

---

# 6. Module Summary

This module covered five major areas:

1. **AWS Pricing:** AWS generally charges based on resource usage. Main cost drivers include compute, storage, and data transfer.
2. **Total Cost of Ownership:** TCO compares the complete direct and indirect costs of running infrastructure on-premises and in the cloud.
3. **AWS Organizations:** Helps centrally manage multiple AWS accounts, policies, and consolidated billing.
4. **Billing and Cost Management:** AWS Bills, Cost Explorer, Budgets, and Cost and Usage Reports help monitor and control spending.
5. **Technical Support:** Basic, Developer, Business, and Enterprise plans provide different levels of help.

---

# 7. Sample Exam Question

**Question:** Which AWS service provides infrastructure security optimization recommendations?

A. AWS Price List Application Programming Interface (API)  
B. Reserved Instances  
C. AWS Trusted Advisor  
D. Amazon Elastic Compute Cloud (Amazon EC2) Spot Fleet

**Correct answer: C. AWS Trusted Advisor**

**Why?** The keyword is **recommendations**. AWS Trusted Advisor reviews an AWS environment and provides recommendations to help improve areas such as security, performance, and cost optimization.

---

# 8. Quick Revision Sheet

## AWS Pricing

- **Compute:** Processing resources; usually billed by time used and instance type.
- **Storage:** Usually billed by the amount of data stored.
- **Data transfer:** Outbound transfer is generally charged; inbound and same-Region transfer are usually free, with exceptions.
- **Pay as you go:** Pay for the resources you use.
- **Reserved capacity:** Can reduce costs for predictable workloads.
- **Tiered pricing:** The price per unit can decrease as usage increases.

## TCO

- **TCO:** Total direct and indirect cost of owning and operating a system.
- **Server costs:** Hardware, operating systems, and maintenance.
- **Storage costs:** Disks, storage networks, and administration.
- **Network costs:** Switches, load balancers, bandwidth, and administration.
- **IT labor costs:** Staff who manage and maintain the systems.
- **Hard benefits:** Measurable cost savings.
- **Soft benefits:** Productivity, agility, customer satisfaction, and global reach.
- **ROI:** Value gained compared with money spent and saved.

## AWS Organizations

- **Root:** Top-level organization container.
- **OU:** Groups AWS accounts.
- **Account:** Contains AWS resources.
- **IAM policy:** Controls permissions for users, groups, and roles.
- **SCP:** Sets permission boundaries for accounts in an organization.
- **Consolidated billing:** Combines billing across accounts.

## Billing Tools

- **Billing Dashboard:** Overall spending view.
- **AWS Bills:** Detailed charges.
- **Cost Explorer:** Charts, trends, and forecasts.
- **AWS Budgets:** Cost or usage limits and alerts.
- **Cost and Usage Report:** Detailed hourly or daily cost and usage records.

## Support Plans

- **Basic:** Self-service resources; no technical support cases.
- **Developer:** Early development and non-production workloads.
- **Business:** Production workloads and 24/7 support.
- **Enterprise:** Business-critical workloads, proactive support, and TAM.
- **TAM:** Technical Account Manager.
- **Trusted Advisor:** AWS best-practice and optimization recommendations.
- **Support Concierge:** Billing and account assistance.

## Important Numbers From the Course

| Topic | Figure stated in the course |
|---|---:|
| Potential Reserved Instance savings | Up to 75% |
| On-premises 3-year example cost | $167,422 |
| AWS 3-year example cost | $7,509 |
| Savings in the 3-year example | $159,913 (96%) |
| Delaware North estimated 5-year savings | $3.5 million |
| Servers removed in Delaware North case study | 205 (about 90%) |
| Cost Explorer historical data | Previous 13 months |
| Cost Explorer forecast | Next 3 months |
| Pricing Calculator example – first 12 months | $886.92 |
| Pricing Calculator example – monthly | $73.91 |

---

# 9. Important Resources

- [AWS Pricing](https://aws.amazon.com/pricing/)
- [AWS Pricing Overview (course reference)](https://d0.awsstatic.com/whitepapers/aws_pricing_overview.pdf)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Pricing Calculator – User Guide](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/what-is-pricing-calculator.html)
- [IAM Policy Simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- [AWS Support Plans](https://aws.amazon.com/premiumsupport/plans/)
- [AWS Economics Center](https://aws.amazon.com/economics/)
- [Additional Pricing Exercises](https://dx1572sre29wk.cloudfront.net/cost/)

---

**End of Chapter 3 Notes**
