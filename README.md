# AI Resume Screening System
### Built for Nutrabay — AI Automation Intern Assessment

A dual-layer AI-powered resume screening tool that ranks candidates against a Job Description using both custom scoring logic and Claude AI.

## Live Demo
[Click here to open the tool](https://1sarthak9.github.io/ai-resume-screener/AI_Resume_Screener_v2.html)

## How It Works

**Layer 1 — Keyword Matching Engine (60% weight)**
Custom JavaScript that extracts required skills from the JD and matches them against each resume using a non-linear scoring curve. Runs entirely without AI.

**Layer 2 — AI Qualitative Scoring (40% weight)**
Claude AI evaluates depth of experience, career trajectory, and project quality — scoped to only what code can't do.

**Final Score = (Keyword Score × 0.6) + (AI Score × 0.4)**

## Features
- PDF resume upload (drag & drop)
- Manual resume text input
- Ranked summary table with scores
- Key strengths & gaps per candidate
- Strong Fit / Moderate Fit / Not Fit recommendation
- CSV export
- One-click Google Sheets integration
- Light & Dark theme toggle

## How to Use
1. Open the live link above
2. Paste a Job Description
3. Upload PDF resumes or paste text
4. Enter your Anthropic API key *(free at [console.anthropic.com](https://console.anthropic.com))*
5. Hit **Screen Candidates**

## Tools Used
HTML · CSS · JavaScript · PDF.js · Anthropic Claude API

## Built by
Sarthak Gupta
