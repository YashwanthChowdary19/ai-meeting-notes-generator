# AI-Powered Meeting Notes Generator Using n8n

## 📌 Project Overview

The **AI-Powered Meeting Notes Generator** is an automated workflow built using **n8n and Google Gemini** to simplify meeting documentation.

It processes meeting recordings, converts them into text, and generates structured meeting notes containing summaries, decisions, action items, and potential risks.

The workflow handles long transcripts by splitting them into smaller chunks and combining the results into a single final report. The generated meeting notes are saved in Google Docs, and the document link is automatically shared through Slack.

## 🎯 Business Problem

Manually preparing meeting notes is time-consuming. Employees need to listen to recordings, identify important discussions, record decisions, track action items, and share meeting outcomes.

This project automates these tasks to reduce manual effort, improve documentation, and help teams keep track of important meeting information.

## ✨ Key Features

- Accepts meeting recordings through an n8n form.
- Supports audio/video transcription through a transcription service.
- Estimates transcript token usage.
- Automatically identifies long transcripts.
- Splits large transcripts into manageable chunks.
- Uses Google Gemini to generate meeting summaries.
- Extracts important decisions, action items, and risks.
- Combines multiple chunk summaries into one final report.
- Generates structured JSON output.
- Saves meeting reports in Google Docs.
- Shares the Google Docs link through Slack.

## 🔄 Workflow Architecture

1. **Form Trigger:** Accepts meeting recording uploads.
2. **File Validation:** Checks the uploaded file.
3. **Transcription:** Converts audio/video into text.
4. **Token Estimation:** Estimates transcript token count.
5. **Conditional Processing:** Checks whether the transcript requires chunking.
6. **Text Chunking:** Splits long transcripts into smaller sections.
7. **AI Summarization:** Google Gemini summarizes each transcript chunk.
8. **Merge and Aggregation:** Combines the intermediate summaries.
9. **Final Report Generation:** Generates one consolidated meeting report.
10. **Google Docs:** Creates and stores the final meeting notes.
11. **Slack Notification:** Shares the document link automatically.

## 🛠️ Technologies Used

- n8n Cloud
- Google Gemini
- JavaScript
- AI Transcription Service
- Google Docs
- Slack
- JSON
- APIs and Workflow Automation

## 💡 Skills Demonstrated

- Workflow Automation
- Generative AI Integration
- Prompt Engineering
- API Integration
- JavaScript Programming
- Data Processing and Validation
- Transcript Chunking
- AI-Based Summarization
- JSON Data Handling
- Workflow Debugging

## 📂 Project Structure

```text
AI-Meeting-Notes-Generator/
│
├── AI-Meeting-Notes-Generator.json
├── README.md
└── screenshots/
    └── workflow.png
