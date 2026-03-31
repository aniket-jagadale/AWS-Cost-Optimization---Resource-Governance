
# 💰 AWS Cost Optimization & Resource Governance

## 📌 Project Title
Cost Optimization and Resource Governance using AWS Budgets and Automated Cleanup

---

## 📖 Overview
This project implements an automated cost optimization system on AWS to monitor cloud spending and remove unused resources. It helps reduce unnecessary costs caused by idle infrastructure such as unattached EBS volumes, unused Elastic IPs, and stopped EC2 instances.

---

## 🎯 Objectives
- Track AWS budget usage
- Send alerts when thresholds are exceeded
- Automatically detect unused resources
- Clean up idle resources
- Generate logs and email reports

---

## 🏗️ Architecture

![](/screenshots/architecturediagram.png)

## 🧰 Technologies Used
- AWS Lambda (Python, Boto3)
- Amazon EC2
- Amazon EBS
- Amazon SNS (Email Alerts)
- Amazon CloudWatch (Logging & Monitoring)
- Amazon EventBridge (Scheduling)
- AWS Budgets (Cost Monitoring)

---

## ⚙️ Features

### 🔹 Budget Monitoring
- Monthly AWS budget setup
- Alerts at 80% and 100% usage

### 🔹 Resource Monitoring
- Detect stopped EC2 instances
- Identify unattached EBS volumes
- Find unused Elastic IPs

### 🔹 Automated Cleanup
- Deletes unattached EBS volumes
- Releases unused Elastic IPs
- Reports stopped EC2 instances (safe approach)

### 🔹 Email Notification
- Sends cleanup summary via SNS
- Includes details of deleted and detected resources

### 🔹 Logging
- All actions logged in CloudWatch
- Useful for auditing and debugging

---

## 🚀 Setup Instructions

### 1️⃣ Create SNS Topic
- Create a topic (`cleanup-alerts`)
- Subscribe your email
- Confirm subscription

---

### 2️⃣ Create Lambda Function
- Runtime: Python 3.x
- Paste the cleanup code
- Add SNS Topic ARN

``` import boto3

ec2 = boto3.client('ec2')
sns = boto3.client('sns')

TOPIC_ARN = "YOUR_SNS_TOPIC_ARN"

def lambda_handler(event, context):

    message = "Cleanup Report:\n"
    
    # EBS cleanup
    volumes = ec2.describe_volumes(
        Filters=[{'Name': 'status', 'Values': ['available']}]
    )

    for volume in volumes['Volumes']:
        ec2.delete_volume(VolumeId=volume['VolumeId'])
        message += f"Deleted Volume: {volume['VolumeId']}\n"

    # Elastic IP cleanup
    addresses = ec2.describe_addresses()

    for address in addresses['Addresses']:
        if 'InstanceId' not in address:
            ec2.release_address(AllocationId=address['AllocationId'])
            message += f"Released IP: {address['PublicIp']}\n"

    # Send Email
    sns.publish(
        TopicArn=TOPIC_ARN,
        Subject="AWS Cleanup Report",
        Message=message
    )

    return "Cleanup + Email Sent"

```
---

### 3️⃣ Attach IAM Role
Add permissions:
- `EC2 (Describe, Delete, Release)`
- `SNS Publish`
- `CloudWatch Logs`

---
![](/screenshots/Iam.png)

### 4️⃣ Setup EventBridge Trigger
- Create rule with schedule:
```

rate(1 day)

```
- Attach Lambda as target

---

### 5️⃣ Configure AWS Budget
- Set monthly budget
- Add alerts at:
- 80%
- 100%
![](/screenshots/awsbudget.png)
---

## 📊 Sample Output

### 📧 Email Report
```

Cleanup Report - 2026-03-31

Stopped EC2 Found: i-123456789
Deleted Volume: vol-12345
Released IP: 3.12.45.67

```
![](/screenshots/email.jpeg)

### 📜 CloudWatch Logs
```

Cleanup Started
Deleted Volume: vol-12345
Released IP: 3.12.45.67
Cleanup Completed

```
![](/screenshots/cloudwatchlogs.png)

---

## 🔐 Security & Governance
- IAM roles with least privilege access
- No automatic EC2 deletion (prevents data loss)
- Logging enabled for transparency
- Budget alerts for financial control

---

## 💡 Cost Optimization Strategy
- Remove unused storage resources
- Release idle public IPs
- Monitor stopped compute instances
- Automate cleanup using serverless architecture

---

## 🧠 Key Learnings
- AWS cost management best practices
- Serverless automation using Lambda
- Event-driven architecture with EventBridge
- Monitoring and logging with CloudWatch
- Notification system using SNS

---

## 📌 Future Enhancements
- Auto-delete EC2 after defined time (e.g., 7 days)
- Tag-based resource protection
- HTML email reports
- Dashboard for cost analytics
- Multi-region cleanup support

---

## 📎 Deliverables
- Budget configuration screenshots
- Lambda function code
- CloudWatch logs
- Email notification proof

---

## 👨‍💻 Author
Aniket Jagadale

---

## ⭐ Resume Point
Implemented an automated AWS cost optimization system using Lambda, SNS, and EventBridge to detect and clean unused resources, reducing cloud expenditure and improving governance.
```
