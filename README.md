# n8n Workflows Backup

This repository contains all workflows exported from TheSixAI's n8n automation platform.

## 📊 Overview

- **Total Workflows:** 18
- **Export Date:** June 5, 2026
- **Source:** http://47.251.1.185:5678
- **Owner:** Switdeveloper (TheSixAI)

## 📁 Workflow Categories

### 🥘 SAVORY Restaurant Automation Suite
- Kitchen Operations Dashboard
- Google Reviews Intelligence
- Smart Booking Engine
- Social Media Command Center
- Customer CRM & Loyalty
- Daily Executive Briefing
- Notification Hub (Sub-workflow)
- Error Handler (Sub-workflow)
- Sentiment Analyzer (Sub-workflow)

### 🚀 Business Automation
- NEXUS — All-in-One Business Automation Engine

### 🤖 AI Content & Video Generation
- AI Content Generation Workflow
- AI Video (multiple versions)
- AI Video copy

### 📱 Social Media
- Option B: Curated Queue Auto-Post (Facebook & Instagram)

### 🔧 Utilities
- Basic Notification Workflow
- My workflow
- Delayed Action (30 Minute Wait)

## 📄 File Naming Convention

Each workflow file follows the pattern:
```
{Workflow Name}__{Workflow ID}.json
```

Example: `🥘 SAVORY — Kitchen Operations Dashboard__3Zbi3fzo7iSXTawc.json`

## 🔄 How to Import

To import a workflow into n8n:

1. Go to your n8n instance
2. Click **"Workflows"** in the sidebar
3. Click **"Add workflow"**
4. Click the three dots menu (⋮) → **"Import from File"**
5. Select the `.json` file you want to import
6. Configure any credentials or environment variables
7. Activate the workflow

## ⚠️ Important Notes

- **Credentials NOT included**: API keys, database connections, and other credentials are NOT stored in these exports. You'll need to reconfigure them.
- **Webhook URLs**: If workflows use webhooks, you may need to update the URLs to match your n8n instance.
- **Environment Variables**: Check for any environment variable references and update accordingly.

## 🛠️ Backup Schedule

This backup was created manually. For automated backups, consider:

```bash
# Example cron job for daily backups
0 2 * * * curl -X GET "http://localhost:5678/api/v1/workflows" \
  -H "X-N8N-API-KEY: your-api-key" \
  -o "/backups/n8n-workflows-$(date +\%Y\%m\%d).json"
```

## 📞 Support

For questions about these workflows, contact:
- **Email:** Clarinet516@gmail.com
- **Twitter:** @Oxide2615

---

**Exported by:** Hermes Agent  
**Date:** 2026-06-05  
**Version:** 1.0