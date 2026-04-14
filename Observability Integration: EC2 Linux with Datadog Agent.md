# 🚀 Observability Integration: EC2 Linux with Datadog Agent

This project demonstrates how to integrate a Linux-based EC2 instance with Datadog Agent for monitoring, logging, and observability.

---

## 📌 Overview

Observability helps in understanding system behavior using:

* 📊 Metrics
* 📁 Logs
* 🔍 Traces

In this project, we configure Datadog Agent on an EC2 instance to collect and visualize these signals.

---

## 🧰 Prerequisites

* AWS EC2 Linux instance (Amazon Linux / Ubuntu)
* Datadog account
* Datadog API Key
* SSH access to EC2

---

## 🌐 Networking Requirements

Ensure your EC2 instance can communicate with Datadog:

### ✅ Security Group (Outbound Rules)

| Type  | Protocol | Port | Destination |
| ----- | -------- | ---- | ----------- |
| HTTPS | TCP      | 443  | 0.0.0.0/0   |

---

### 🔐 Private Subnet Setup

If your EC2 is in a private subnet:

* Use **NAT Gateway** OR
* Use **Proxy Server**

---

### 🔍 Test Connectivity

```bash
curl -I https://api.datadoghq.com
```

Expected:

```
HTTP/1.1 200 OK
```

---

## ⚙️ Datadog Agent Installation

### 🔹 Step 1: Connect to EC2

```bash
ssh ec2-user@<your-ec2-ip>
```

---

### 🔹 Step 2: Install Agent

```bash
DD_API_KEY=<your_api_key> DD_SITE="datadoghq.com" bash -c "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_script.sh)"
```

---

### 🔹 Step 3: Start & Enable Agent

```bash
sudo systemctl start datadog-agent
sudo systemctl enable datadog-agent
```

---

## 🔍 Verification

### ✅ Check Agent Status

```bash
sudo datadog-agent status
```

---

### ✅ Check CPU Metrics

```bash
sudo datadog-agent check system.cpu
```

---

## 📁 Log Collection Setup

### 🔹 Enable Logs

Edit config file:

```bash
sudo vi /etc/datadog-agent/datadog.yaml
```

Update:

```yaml
logs_enabled: true
```

---

### 🔹 Restart Agent

```bash
sudo systemctl restart datadog-agent
```

---

## 📝 Example: Nginx Log Monitoring

Create config:

```bash
sudo vi /etc/datadog-agent/conf.d/nginx.d/conf.yaml
```

Add:

```yaml
logs:
  - type: file
    path: /var/log/nginx/access.log
    service: nginx
    source: nginx
```

---

## 🔍 Log Verification

### 📄 Agent Logs

```bash
sudo tail -f /var/log/datadog/agent.log
```

---

### 📡 System Logs

```bash
sudo journalctl -u datadog-agent
```

---

## 🧪 Debugging Commands

### 🔎 Agent Health

```bash
sudo datadog-agent health
```

---

### 🔎 Process Check

```bash
ps -ef | grep datadog
```

---

## 📊 Validate in Datadog UI

* Go to **Infrastructure → Host Map**
* Go to **Logs → Live Tail**

✔️ Your EC2 instance should appear with metrics & logs

---

## ⚠️ Common Issues & Fixes

| Issue                  | Cause         | Solution                    |
| ---------------------- | ------------- | --------------------------- |
| Agent not sending data | No internet   | Check NAT / outbound rules  |
| Logs not visible       | Logs disabled | Enable `logs_enabled: true` |
| Permission issue       | File access   | Update permissions          |

---

## 🎯 Learning Outcomes

* Understand observability basics
* Configure Datadog Agent on EC2
* Enable metrics & log collection
* Troubleshoot monitoring issues

---

## 💡 Interview Explanation

> Implemented observability by integrating Datadog Agent with EC2 instances, enabling real-time monitoring, log collection, and alerting using secure network configurations.

---

## 📁 Suggested Repo Structure

```
observability-ec2-integration/
│
├── setup/
├── monitoring/
├── logs/
├── terraform/ (optional)
└── README.md
```

---

## 🔥 Future Enhancements

* Add APM (Application Performance Monitoring)
* Setup custom dashboards
* Configure alerts
* Automate setup using Terraform

---

⭐ If you found this useful, consider starring the repo!
