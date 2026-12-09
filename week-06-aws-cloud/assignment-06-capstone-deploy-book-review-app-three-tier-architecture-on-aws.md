# Assignment 6 — Capstone Assignment — Deploy Book Review App (Three-Tier Architecture) on AWS

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

This is the most important assignment of the course. You will deploy the Book Review App in a fully production-style three-tier architecture on AWS: a Next.js Web Tier behind Nginx and a public ALB, a private Node.js/Express App Tier behind an internal ALB, and a private Multi-AZ MySQL RDS database with a read replica. You are expected to design, deploy, isolate, debug, and document the result independently.

---

# Task 1 — Architecture Diagram

## Goal

Create an architecture diagram showing the custom VPC (10.0.0.0/16), the six subnets across two Availability Zones (two public Web Tier, two private App Tier, two private Database Tier), the public ALB, Web Tier EC2/Nginx, internal ALB, private App Tier EC2, private Multi-AZ RDS with its read replica, and the permitted traffic flow.

### Evidence

#### Diagram image or link

![alt text](screenshots/week-06-screenshot-70.png)

---

# Task 2 — AWS Region & Services Used

## Goal

Record the AWS Region used and list every AWS service used across networking, compute, load balancing, security, and the database.

### Notes

**Region:**

Asia Pacific (Sydney) — ap-southeast-2

---

**Services:**

AWS Services Used:

Amazon VPC – Create and manage the virtual network.
Amazon EC2 – Run Web and App servers.

Amazon RDS for MySQL – Store application data.

Elastic Load Balancing (Application Load Balancer) – Distribute incoming traffic.

Internet Gateway – Provide internet connectivity to public subnets.

NAT Gateway – Allow private instances to access the internet.

Amazon Route Tables – Control network traffic routing.

Amazon Security Groups – Control inbound and outbound traffic.

Network ACLs – Provide subnet-level network security.

Amazon Elastic IP – Provide a static public IP address.

Purpose: These AWS services support a secure three-tier application architecture consisting of Web, Application, and Database tiers.

---

# Task 3 — Public Entry Point

## Goal

Confirm the Book Review App loads through the public ALB DNS name.

### Evidence

#### Public ALB DNS

Paste your public ALB DNS name here:

```plaintext
http://epicbook-alb-552474404.ap-southeast-2.elb.amazonaws.com
```

---

# Task 4 — Evidence Screenshots

## Goal

Capture visual proof of every tier and load balancer.

### Evidence

#### Web EC2

![alt text](screenshots/week-06-screenshot-71.png)

---

#### App EC2

![alt text](screenshots/week-06-screenshot-72.png)

---

#### Public ALB

![alt text](screenshots/week-06-screenshot-73.png)

---

#### Internal ALB

![alt text](screenshots/week-06-screenshot-74.png)

---

#### RDS + Replica

![alt text](screenshots/week-06-screenshot-75.png)

---

#### App UI proof

![alt text](screenshots/week-06-screenshot-76.png)

---

# Task 5 — Summary

## Goal

Summarize what worked in the final deployment, the issues encountered and how each was fixed, and the tools or sources used to research and debug.

### Notes

**What worked:**

The Book Review App was deployed on an AWS EC2 Ubuntu instance. The application uses Node.js and Express, with Amazon RDS MySQL as the database. Nginx was configured as a reverse proxy to forward HTTP requests from port 80 to the application running on port 8080. PM2 was used to manage the Node.js process and enable automatic startup after server restarts

---

**Issues + fixes:**

SSH connection timeout: Checked the EC2 security group, public IP, internet gateway, route table, and network ACL settings to troubleshoot connectivity.

Database connectivity: Configured the RDS instance in private subnets and allowed MySQL traffic on port 3306 from the EC2 security group.

Application configuration: Updated the database connection settings with the RDS endpoint, database name, username, and password.

Nginx configuration: Configured Nginx to forward incoming HTTP requests to the Node.js application on port 8080 and tested the configuration.

Application persistence: Used PM2 to keep the application running and configured startup persistence.

---

**Tools/sources used:**

AWS Management Console – EC2, VPC, Security Groups, and RDS.

Ubuntu Linux terminal – server setup and troubleshooting.

Git and GitHub – source code repository.

Node.js, npm, and Express – application runtime and dependencies.

MySQL – database management.

Nginx – reverse proxy configuration.

PM2 – process management and startup persistence.

Official AWS, Node.js, Nginx, and PM2 documentation.s

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post sharing the capstone deployment, including the public ALB DNS (or a redacted screenshot), three to five lines on what you built and why it is production-style, and one proof screenshot.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://www.linkedin.com/posts/akshaya-bheemanathi-8618a2423_dmibypravinmishra-aws-devops-ugcPost-7535754484119998464-UhIC/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAGtzzEkBOYmQK2WIK_NOclE5XNXW4ISP3qk

---

#### Screenshot of LinkedIn post

![alt text](screenshots/week-06-screenshot-77.png)

---

# Submission Instructions

- Add all required screenshots and links in your submission
- Do not expose passwords, RDS credentials, connection strings, private keys, or account IDs

---

# Completion Checklist

- [✅] Task 1: Architecture diagram completed
- [✅] Task 2: AWS Region and services documented
- [✅] Task 3: Public ALB DNS confirmed working
- [✅] Task 4: All six evidence screenshots captured (Web Tier, App Tier, both ALBs, RDS + replica, app UI)
- [✅] Task 5: Deployment summary completed (what worked, issues/fixes, tools/sources)
- [✅] LinkedIn post published and URL submitted
- [✅] App Tier and Database Tier confirmed not publicly accessible
- [✅] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*