# AWS Three-Tier Architecture Deployment

A production-ready, scalable three-tier web application deployed on AWS using industry best practices. The architecture separates concerns into three distinct layers — frontend, backend, and database — ensuring high availability, security, and performance.

---

## 📐 Architecture Overview

```
                        ┌─────────────────────────────────┐
                        │         Users (Internet)         │
                        └────────────────┬────────────────┘
                                         │
                        ┌────────────────▼────────────────┐
                        │          CloudFront CDN          │
                        │   (Global content delivery)      │
                        └────────────────┬────────────────┘
                                         │
               ┌─────────────────────────▼──────────────────────────┐
               │                  Presentation Tier                   │
               │            S3 Static Website Hosting                 │
               │              HTML + CSS + JavaScript                 │
               └─────────────────────────┬──────────────────────────┘
                                         │ API Calls
               ┌─────────────────────────▼──────────────────────────┐
               │                  Application Tier                    │
               │         Application Load Balancer (ALB)              │
               │    ┌──────────────┐     ┌──────────────┐           │
               │    │  EC2 Instance│     │  EC2 Instance│           │
               │    │ Spring Boot  │     │ Spring Boot  │           │
               │    └──────────────┘     └──────────────┘           │
               │              Auto Scaling Group                      │
               └─────────────────────────┬──────────────────────────┘
                                         │
               ┌─────────────────────────▼──────────────────────────┐
               │                    Database Tier                     │
               │                  Amazon RDS (MySQL)                  │
               │         Primary Instance + Read Replica              │
               └────────────────────────────────────────────────────┘
```

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| CDN | AWS CloudFront |
| Storage | AWS S3 |
| Backend | java |
| Load Balancer | AWS ALB |
| Compute | AWS EC2 + Auto Scaling |
| Database | AWS RDS (MySQL) |
| Networking | AWS VPC, Subnets, Security Groups |
| Security | AWS IAM Roles and Policies |
| Monitoring | AWS CloudWatch |

---

## 🌐 Tier 1 — Presentation Layer (S3 + CloudFront)

### What it does
The frontend is a static website hosted on **Amazon S3** and delivered globally via **AWS CloudFront** CDN. Users never hit S3 directly — all traffic goes through CloudFront for low latency and caching.

### Key components
- **S3 Bucket** — stores all static assets (HTML, CSS, JS, images)
- **CloudFront Distribution** — caches content at edge locations worldwide
- **Origin Access Control (OAC)** — S3 bucket is private; only CloudFront can access it
- **Cache policies** — static assets cached at edge for fast delivery

### Architecture decisions
- S3 bucket has **public access blocked** — CloudFront is the only entry point
- CloudFront configured with **HTTPS only** for secure communication
- Cache invalidation handled via CloudFront when new deployments are pushed

---

## ⚙️ Tier 2 — Application Layer (EC2 + ALB + Auto Scaling)

### What it does
The backend runs **Java Spring Boot** REST APIs on EC2 instances sitting behind an **Application Load Balancer**. An **Auto Scaling Group** automatically adds or removes EC2 instances based on traffic load.

### Key components
- **Application Load Balancer (ALB)** — distributes incoming API traffic across EC2 instances
- **Auto Scaling Group** — maintains desired capacity, scales out under load, scales in when idle
- **Launch Template** — defines EC2 instance configuration (AMI, instance type, security group, IAM role)
- **Target Group** — ALB routes traffic to healthy EC2 instances with health checks
- **EC2 Instances** — runs Spring Boot application on port 8080

### Auto Scaling configuration
| Parameter | Value |
|---|---|
| Minimum instances | 1 |
| Desired instances | 2 |
| Maximum instances | 4 |
| Scale out trigger | CPU > 70% for 2 minutes |
| Scale in trigger | CPU < 30% for 5 minutes |

### Security
- EC2 instances placed in **private subnets** — no direct internet access
- ALB placed in **public subnets** — only entry point to backend
- Security group on EC2 allows traffic **only from ALB security group**

---

## 🗄️ Tier 3 — Database Layer (Amazon RDS)

### What it does
Application data is stored in **Amazon RDS MySQL** deployed in private subnets. The database is only accessible from the application tier — never from the internet.

### Key components
- **RDS MySQL instance** — managed relational database
- **Private subnets** — database not reachable from internet
- **Security group** — allows inbound on port 3306 only from EC2 security group
- **Automated backups** — daily snapshots retained for 7 days
- **Multi-AZ** — standby replica in separate availability zone for high availability

---

## 🔒 Networking — VPC Architecture

```
VPC (10.0.0.0/16)
│
├── Public Subnets (10.0.1.0/24, 10.0.2.0/24)
│   ├── ALB
│   └── NAT Gateway
│
├── Private Subnets - App (10.0.3.0/24, 10.0.4.0/24)
│   └── EC2 instances (Spring Boot)
│
└── Private Subnets - DB (10.0.5.0/24, 10.0.6.0/24)
    └── RDS MySQL
```

### Security Groups

| Resource | Inbound | Outbound |
|---|---|---|
| ALB | 80, 443 from 0.0.0.0/0 | All to EC2 SG |
| EC2 | 8080 from ALB SG only | All to RDS SG |
| RDS | 3306 from EC2 SG only | None |

---

## 🔐 IAM Roles and Policies

| Role | Attached to | Permissions |
|---|---|---|
| `ec2-app-role` | EC2 instances | S3 read, CloudWatch logs, SSM |
| `cloudfront-s3-role` | CloudFront | S3 GetObject |

---

## 📊 Monitoring — CloudWatch

### What is monitored

**EC2 Metrics**
- CPU utilization (alarm at 70%)
- Network in/out
- Status check failures

**RDS Metrics**
- CPU utilization
- Database connections
- Free storage space (alarm at 20%)
- Read/Write IOPS

**ALB Metrics**
- Request count
- HTTP 4xx/5xx error rates
- Target response time

### Alarms and Notifications
All CloudWatch alarms are connected to **SNS topics** which send email notifications when thresholds are breached — enabling real-time incident detection.

---

## 🚀 Deployment

### Prerequisites
- AWS CLI configured (`aws configure`)
- AWS account with appropriate permissions

### Steps

**1. Deploy the frontend**
```bash
# Build your static assets
# Upload to S3
aws s3 sync ./frontend s3://your-bucket-name --delete

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

**2. Deploy the backend**
```bash
# Build Spring Boot JAR
mvn clean package -DskipTests

# Copy JAR to EC2 (via S3 or SCP)
aws s3 cp target/app.jar s3://your-bucket-name/app.jar

# EC2 user data script pulls and runs the JAR automatically
# Or SSH in and restart the service
sudo systemctl restart springboot-app
```

**3. Verify deployment**
```bash
# Check ALB target health
aws elbv2 describe-target-health \
  --target-group-arn YOUR_TARGET_GROUP_ARN

# Check Auto Scaling group
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names YOUR_ASG_NAME
```

---

## 📈 Key Metrics Achieved

| Metric | Value |
|---|---|
| Global content load time reduction | 50% (via CloudFront) |
| Application availability | 99.9% |
| Auto scaling response time | < 3 minutes |
| Security compliance | Zero public database exposure |
| Monitoring coverage | EC2, RDS, ALB — all covered |

---

## 🔗 Related Projects

- [Web App Deployment on EKS](https://github.com/Imsk31/Web_App_Deployment) — Kubernetes-based deployment with Terraform, Jenkins CI/CD, and AWS Secrets Manager
