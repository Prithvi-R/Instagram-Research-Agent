# 📸 Instagram Research Agent
> An automated n8n automation system for content strategy and competitive analysis.

[![n8n](https://img.shields.io/badge/n8n-Workflow-FF6C37?logo=n8n&logoColor=white)](https://n8n.io/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?logo=google-sheets&logoColor=white)](https://sheets.google.com)
[![Gemini](https://img.shields.io/badge/Gemini%203.1%20Flash--Lite-AI-4285F4?logo=google-gemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Apify](https://img.shields.io/badge/Apify-Scraper%20%26%20Transcriber-FF6C37?logo=apify&logoColor=white)](https://apify.com)
---
## 🚀 Project Overview
The **Instagram Research Agent** is a fully automated content discovery and competitive analysis system built on **n8n**. It automates the extraction and evaluation of Instagram Reels by:
1. Scraping high-performing Reels.
2. Transcribing video audio using AI.
3. Conducting deep psychological hook analysis using **Gemini 3.1 Flash-Lite**.
All insights are organized and logged dynamically into a Google Sheet to feed your content creation workflow.
---
## 📐 System Architecture
The codebase is modularized into three distinct phases to fulfill specific research goals:
```mermaid
graph TD
    A[Start] --> B[Phase 1: Self Data]
    A --> C[Phase 2: Competitor Research]
    A --> D[Phase 3: Viral Niche Outlier]
    
    B -->|Analyze own Reels| E[Google Sheets: My Reels]
    C -->|Benchmark top 5 competitors| F[Google Sheets: Competitor List]
    D -->|Gemini Agent looks outside niche| G[Google Sheets: Niche Outliers]
    
    E --> H[Hook Analysis & Insights]
    F --> H
    G --> H
```
* **Phase 1: Self Data (`Phase-1.json`)**: Scrapes your own Instagram Reels, sorts them by views, and identifies your top-performing content patterns.
* **Phase 2: Competitor Research (`Phase-2.json`)**: Tracks up to 5 competitor accounts and pulls their top 3 Reels for benchmarking.
* **Phase 3: Viral Niche Outlier (`Phase-3.json`)**: Utilizes a Gemini-powered Agent to surface viral content patterns from outside your immediate niche for fresh, creative inspiration.
---
## 🛠️ Step-by-Step Setup Instructions
### Step 1: Spreadsheet Preparation
Create a Google Sheet with the following three tabs:
1. `My Reels`
2. `Competitor List`
3. `Niche Outliers`
### Step 2: n8n Workflow Import
1. Open your n8n instance (Desktop or Cloud).
2. Import the three workflow JSON files:
   * `Phase-1.json`
   * `Phase-2.json`
   * `Phase-3.json`
3. Ensure all nodes are connected. If a node shows a red warning badge, it indicates a missing or disconnected credential.
### Step 3: Credential Configuration
You must configure credentials for the following services within your n8n environment:
| Service | Credential Type | Use Case |
|:---|:---|:---|
|**RapidAPI**| API Key | Retrieving similar profile metadata |
|**Apify**| API Token | Reel scraping & downloading videos |
|**Apify**| API Token | Video audio transcription |
|**Gemini**| API Key |Psychological Hook & Angle Analysis |
|**Google Sheets**|OAuth2 API |Data logging and spreadsheet updates |
### Step 4: Credential Setup Details
* **Reel Scraper, Profile Scraper, and Transcript Videos**: Place your **Apify API Token** into the query parameter named `token`.
* **Similar Accounts**: Place your **RapidAPI API Key** into the header parameter named `x-rapidapi-key`.
* **Hook Analyzer**: Connect your Gemini credential by inserting the API Key into the parameter named `API KEY`.
* **Google Sheets**: Configure and connect Google Sheets OAuth2 via the [Google Cloud Console](https://console.cloud.google.com/).
> [!IMPORTANT]
> Make sure the Redirect URI in Google Cloud Console matches your n8n OAuth redirect URL.
### Step 5: Configure Script Variables
Within each imported workflow:
1. Locate the **Google Sheets** nodes.
2. Replace the `Document ID` and `Sheet ID` placeholders with your specific IDs, which can be extracted from the Google Sheet URL in your browser:
   `https://docs.google.com/spreadsheets/d/YOUR_DOCUMENT_ID/edit#gid=YOUR_SHEET_ID`
---
## 📅 Automation Schedule & Triggers
* **Scheduled Execution**: The system is pre-configured with a **Schedule Trigger** to run automatically every **Sunday at 5:00 AM**.
* **Manual Execution**: A **Manual Trigger** is also configured, allowing you to run any phase on demand whenever you want to update your dashboard instantly.
---
## 🎥 Walkthrough & Demo
Watch a full demonstration of the workflow canvas, internal node logic, and Google Sheets outputs:
👉 **[Watch the Walkthrough Demo Video](https://drive.google.com/file/d/1_rzVQycJygcoKo_fQxE7JHoaX-6g2H9G/view?usp=sharing)**
---
<br>
<p align="center">
  <i>Intern Assignment Submission - Submitted by Prithvi Raj</i>
</p>
