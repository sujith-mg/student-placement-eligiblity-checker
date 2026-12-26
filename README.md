# 🎓 AI-Based College Placement Eligibility Checker

An intelligent, multi-agent automation system built using **n8n** to evaluate student eligibility for campus placement opportunities based on company-specific recruitment criteria.

The system automates student data validation, academic verification, arrear checking, company requirement matching, and eligibility report generation using AI agents and workflow automation.

## 🚀 Project Overview

College placement eligibility checking is often performed manually by placement coordinators. This process can be time-consuming and difficult to manage when multiple companies have different eligibility requirements.

This project introduces an AI-powered automation system that evaluates student profiles against company-specific placement criteria and generates eligibility results with clear explanations.

## 🎯 Objectives

- Automate student placement eligibility verification.
- Validate student academic information.
- Check CGPA, percentages, and arrear history.
- Compare student profiles with company-specific criteria.
- Generate eligibility reports automatically.
- Reduce manual work for placement coordinators.

## 🧠 Multi-Agent Architecture

The system uses specialized AI agents to handle different verification tasks.

| Agent | Responsibility |
|---|---|
| Manager Agent | Coordinates the overall workflow |
| Student Data Validator | Extracts and validates student details |
| Academic Verification Agent | Checks academic percentages and CGPA |
| Arrear Verification Agent | Evaluates current and history of arrears |
| Company Criteria Agent | Matches student profiles with company requirements |
| Eligibility Decision Agent | Generates the final eligibility decision |

## ⚙️ Workflow Architecture

```text
Student Registration
        |
        v
   Manager Agent
        |
        v
 Student Data Validation
        |
        v
 Academic Verification
        |
        v
 Arrear Verification
        |
        v
 Company Criteria Matching
        |
        v
 Eligibility Decision
        |
        v
   Final Report
        |
        v
 Student Notification
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini API | AI agent intelligence |
| Google Sheets | Student and company data storage |
| JavaScript | Data validation and eligibility calculations |
| Webhook | Student data input |
| Gmail | Eligibility notifications |
| Supabase | Database integration (planned) |

## 📋 Student Information

The system can evaluate students based on:

- Student Name
- Register Number
- Department
- Graduation Year
- 10th Percentage
- 12th Percentage
- Current CGPA
- Current Arrears
- History of Arrears
- Technical Skills

## 🏢 Company Eligibility Criteria

Each company can have different eligibility requirements, including:

- Minimum 10th percentage
- Minimum 12th percentage
- Minimum CGPA
- Allowed departments
- Current arrear restrictions
- History of arrear restrictions
- Eligible graduation year

## 📊 Expected Output

The system generates an eligibility report containing:

- Student information
- Company name
- Individual eligibility checks
- Eligible / Not Eligible status
- Reasons for rejection
- Final eligibility summary

## 🔄 Implementation Workflow

1. Collect student information.
2. Validate the submitted student data.
3. Verify academic qualifications.
4. Check current and historical arrears.
5. Retrieve company-specific eligibility criteria.
6. Compare student details against company requirements.
7. Generate the final eligibility report.
8. Store the results and notify students.

## 🔐 Data Validation and Reliability

- Validate required student fields before evaluation.
- Use deterministic calculations for academic eligibility.
- Keep company criteria configurable.
- Maintain decision records for verification.
- Use AI for explanations rather than allowing it to invent eligibility results.

## 🔮 Future Enhancements

- Multi-company eligibility checking.
- Student and placement officer dashboards.
- Automated placement drive notifications.
- Resume analysis and skill matching.
- Department-wise eligibility analytics.
- Placement statistics and reporting.
- Integration with college management systems.

## 👨‍💻 Project Information

**Project Name:** AI-Based College Placement Eligibility Checker

**Category:** AI Automation | Multi-Agent Systems | Workflow Automation 

**Platform:** n8n

**Project Status:** In Development

---

*Built to simplify campus placement eligibility verification through intelligent automation.*