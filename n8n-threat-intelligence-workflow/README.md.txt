# 🔐 n8n Threat Intelligence Workflow

An automated **Threat Intelligence & Security Scanning workflow** built using **n8n**.

## 🚀 Features
- IP reputation scanning
- Domain threat analysis
- File hash intelligence
- Risk scoring (LOW / MEDIUM / HIGH / CRITICAL)
- JSON output for SaaS & API use

## 🧱 Architecture
Client → API → n8n Webhook → Threat Feeds → Risk Engine → Response

## 📦 Installation
1. Install n8n
2. Import workflow JSON from `/workflows`
3. Configure environment variables
4. Activate workflow

## 🔧 Environment Variables
See `env.example`

## 🧪 Sample Input
```json
{
  "ip_address": "8.8.8.8"
}
