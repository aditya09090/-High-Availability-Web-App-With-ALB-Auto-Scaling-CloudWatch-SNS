# Project 3 — High Availability Web App on AWS

## What I Built
A production-pattern, highly available web application on AWS. Two EC2 
instances run across two Availability Zones behind an Application Load 
Balancer. Auto Scaling maintains desired capacity and replaces failed 
instances automatically. CloudWatch monitors system health with SNS 
email alerts for critical events. Accessed via the ALB's public DNS 
name — Route53 and ACM were skipped since free domains are no longer 
available.

## Architecture
![Architecture](architecture3.svg)

## AWS Services Used
| Service | Why |
|---|---|
| VPC (custom) | Isolated private network — 10.0.0.0/16 |
| Public Subnets x2 | One per AZ — 10.0.1.0/24, 10.0.2.0/24 |
| Internet Gateway | Allows inbound/outbound internet traffic |
| Route Table | Routes 0.0.0.0/0 traffic to IGW for both subnets |
| Security Group — ALB | Port 80 open to internet |
| Security Group — EC2 | Port 80 from ALB only, SSH from my IP only |
| S3 (private) | Stores app HTML files — no public access |
| IAM Role | EC2 reads S3 without any hardcoded credentials |
| Launch Template | Blueprint ASG uses to create new EC2 instances |
| Auto Scaling Group | Min 2, Desired 2, Max 4 — CPU target tracking 70% |
| Application Load Balancer | Distributes traffic, health checks, multi-AZ |
| Target Group | Roster of EC2s the ALB routes traffic to |
| CloudWatch | 3 alarms monitoring CPU, unhealthy hosts, zero hosts |
| SNS | Email notifications when CloudWatch alarms fire |

## Errors & Fixes (Real Experience)

- **Target group showing 0 registered targets / instances unhealthy** — 
  S3 bucket name in the User Data script didn't match the actual bucket 
  name. Script used `project3-webapp-files-2024` but actual bucket was 
  `project3-ha-webapp`. This caused the `aws s3 cp` command to fail with 
  a 404 error, Apache had no file to serve, and health checks failed. 
  Instances kept cycling — launching, failing health checks, draining, 
  terminating, and being replaced in a loop.  
  Found via: SSH into instance → `sudo tail -f /var/log/cloud-init-output.log` 
  → saw `fatal error: An error occurred (404) when calling the HeadObject 
  operation: Key "index.html" does not exist`  
  Fix: Created a new Launch Template version with the corrected bucket 
  name, set it as default, and ran an Instance Refresh on the ASG.

- **ASG automatically reduced Desired capacity from 2 to 1 during refresh** — 
  This happens when instances repeatedly fail health checks — ASG scales 
  down to avoid an infinite launch/terminate loop.  
  Fix: Once the root cause (bucket name) was corrected and instances were 
  healthy, manually set Desired capacity back to 2.

- **Instances kept terminating and relaunching in a loop** — Health checks 
  failing repeatedly caused ASG to replace unhealthy instances, but new 
  ones also failed, continuing the loop.  
  Fix: Fixed the root cause first (security group / User Data), then 
  increased health check grace period to 400s while debugging to give 
  instances more time to stabilize.

- **ASG repeatedly scaling down from 2 to 1 (not actually an error)** — 
  This was the Target Tracking scaling policy working as designed. With 
  CPU target set to 70% and no real traffic hitting the servers, average 
  CPU stayed far below target, triggering the auto-created "AlarmLow" to 
  scale capacity down from 2 to 1 repeatedly.  
  Fix: Set Minimum capacity to 2 instead of 1, so the ASG always 
  maintains at least 2 instances regardless of low CPU, keeping the 
  multi-AZ setup stable for demonstration purposes.  
  Learning: Target tracking policies create two CloudWatch alarms 
  automatically (AlarmHigh and AlarmLow) — useful to know when debugging 
  unexpected scaling behavior.

- **Instance metadata showing blank values on the webpage** — User Data 
  script used IMDSv1-style metadata calls (`curl http://169.254.169.254/...` 
  without a token). Amazon Linux 2023 requires IMDSv2, which needs a 
  session token first. Without the token, the curl calls returned empty 
  responses, so the `sed` command inserted blank values into `index.html` 
  instead of real instance metadata.  
  Symptom: Webpage loaded correctly but metadata section showed 
  `Instance ID: > Availability Zone: > Private IP: > Instance Type:` 
  with no actual values after each label.  
  Found via: SSH into instance → 
  `cat /var/www/html/index.html | grep -A2 "Instance ID"` → confirmed 
  fields were blank, not just hidden/styled oddly.  
  Fix: Updated User Data script in Launch Template to fetch an IMDSv2 
  token first via a PUT request, then passed that token as a header in 
  all subsequent metadata curl calls. Created a new Launch Template 
  version, set it as default, and ran an Instance Refresh on the ASG.

## Key Concepts Demonstrated
- Custom VPC from scratch — public subnets, IGW, route table
- Multi-AZ deployment for true high availability
- Security Group chaining — EC2 only accepts port 80 traffic from ALB's SG
- Launch Template as a single source of truth for EC2 configuration
- ASG target tracking scaling — CPU > 70% triggers scale-out
- Target tracking auto-creates two alarms (AlarmHigh / AlarmLow) that 
  scale capacity in both directions, not just up
- Health check grace period — gives instances time to boot before judgment
- ALB + Target Group health checks — unhealthy instances removed automatically
- IMDSv2 token-based metadata — required on Amazon Linux 2023
- CloudWatch alarm states: OK / ALARM / INSUFFICIENT_DATA
- SNS subscription confirmation flow

## Self-Healing — Observed Repeatedly During Debugging
While fixing the S3 bucket name and IMDSv2 errors above, the ASG 
self-healing behavior was triggered and observed many times — not just 
once intentionally, but repeatedly as instances failed health checks, 
got terminated, and were replaced automatically by the ASG using the 
corrected Launch Template each time. This effectively served as 
extensive real-world proof that:
- Target Group correctly detects unhealthy instances
- ASG automatically launches replacements without manual intervention
- The site (via ALB) continued routing to the remaining healthy 
  instance throughout every cycle

## What I Learned
- Why production apps span multiple AZs for true high availability
- Security Group chaining is more secure than opening ports to 0.0.0.0/0
- Health check grace period matters — too short causes an infinite 
  terminate/relaunch loop
- Target tracking scaling policies work in both directions — low CPU 
  scales down just as aggressively as high CPU scales up
- Amazon Linux 2023 enforces IMDSv2 by default — old single-step curl 
  metadata calls return blank values, not errors, making this bug 
  harder to spot than a script crash
- IAM Roles attached via Launch Template propagate automatically to 
  every instance the ASG creates — set up once, works forever
- Debugging ASG loops requires checking the Activity tab first to see 
  the actual Cause text before touching any other resource