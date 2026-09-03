# # Serverless Log Monitoring & Alerting Pipeline

A lightweight, serverless system that automatically detects anomalies in application logs and sends real-time alerts — built with **Terraform** (infrastructure as code) and **Python** (log processing logic) on **AWS**.

> **Status:** In progress. This repo currently contains the project design and architecture. Implementation is underway.

---

## Why This Project

Manually watching logs for failures doesn't scale, and by the time someone notices an issue in a dashboard, it may already be affecting users. This project automates that first line of defense: it watches logs continuously and pushes an alert the moment something looks wrong, instead of waiting for a human to go looking for it.

This mirrors a pattern common in production infrastructure teams — including in latency-sensitive domains like financial trading platforms, where visibility into failures in real time is critical to reliability.

---

## Architecture

```
 ┌─────────────┐      logs       ┌──────────────────┐
 │  EC2 / App   │ ───────────────▶│  CloudWatch Logs  │
 └─────────────┘                  └─────────┬─────────┘
                                             │ triggers
                                             ▼
                                   ┌───────────────────┐
                                   │   AWS Lambda        │
                                   │  (Python)            │
                                   │  - parses log entries│
                                   │  - flags anomalies   │
                                   └─────────┬─────────┘
                                             │ publishes
                                             ▼
                                   ┌───────────────────┐
                                   │    Amazon SNS       │
                                   │  (email/SMS alert)  │
                                   └───────────────────┘

 All resources above are provisioned and managed via Terraform.
 A CloudWatch Dashboard (also Terraform-managed) visualizes error rates over time.
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Infrastructure as Code | Terraform |
| Compute (log source) | AWS EC2 |
| Log aggregation | Amazon CloudWatch Logs |
| Processing logic | AWS Lambda (Python 3.x) |
| Alerting | Amazon SNS |
| Visualization | CloudWatch Dashboard |

---

## How It Works

1. **Terraform** provisions an EC2 instance that emits application logs to CloudWatch Logs, along with the IAM roles, Lambda function, SNS topic, and dashboard needed to support monitoring.
2. **CloudWatch Logs** triggers a **Lambda function** whenever new log entries arrive.
3. The **Python Lambda** parses each entry and checks it against a small set of rule-based anomaly conditions — for example:
   - Multiple errors within a short time window
   - Specific error/failure keywords
   - Unusually high latency values
4. If a condition is met, the Lambda publishes a message to an **SNS topic**, which sends an email/SMS alert.
5. A **CloudWatch Dashboard** (defined in Terraform, not clicked together manually) shows error rate trends over time.

---

## Repository Structure (planned)

```
.
├── terraform/
│   ├── main.tf          # EC2, IAM roles, Lambda, SNS, CloudWatch resources
│   ├── variables.tf      # Configurable inputs
│   └── outputs.tf         # Useful outputs (e.g. dashboard URL)
├── lambda/
│   └── log_processor.py   # Log parsing + anomaly detection logic
├── docs/
│   └── architecture.png    # Architecture diagram
└── README.md
```

---

## Roadmap

- [x] Define architecture and scope
- [ ] Write Terraform for EC2 log source + IAM roles
- [ ] Write Terraform for Lambda + SNS + CloudWatch dashboard
- [ ] Write Python Lambda log-parsing and alerting logic
- [ ] Deploy and test end-to-end with simulated log data
- [ ] Add architecture diagram
- [ ] Write deployment instructions

### Possible future improvements
- Move from static rule-based detection to configurable thresholds via Terraform variables
- Add a Slack webhook as an alternative alert channel to SNS
- Add automated remediation suggestions (not auto-fix) for common failure patterns

---

## About

Built as a learning project to explore infrastructure-as-code and cloud-native monitoring patterns using Terraform and Python on AWS.

**Author:** Mrunali Parmar
