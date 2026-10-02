# AI-Powered HR Screening Agent

**Automating Resume Screening and Candidate Shortlisting with AI**

An AI-powered recruitment automation system designed to streamline the initial stages of hiring by automating resume evaluation, candidate shortlisting, and interview coordination.

Built using **n8n, LLMs, Google Drive, Google Sheets, Gmail, and Calendly**, the agent processes candidate resumes, evaluates them against predefined hiring criteria, and helps HR teams manage recruitment workflows more efficiently.

By combining AI-driven candidate assessment with workflow automation, the system reduces repetitive manual work and enables recruiters to focus on higher-value hiring decisions.

---

## Table of Contents

* [Overview](#overview)
* [Problem Statement](#problem-statement)
* [Solution](#solution)
* [Architecture](#architecture)
* [Workflow](#workflow)
* [Screening Criteria](#screening-criteria)
* [Technology Stack](#technology-stack)
* [Key Features](#key-features)
* [Engineering Considerations](#engineering-considerations)
* [Workflow Import](#workflow-import)
* [Limitations](#limitations)
* [Future Enhancements](#future-enhancements)

---

## Overview

Recruitment teams often receive large volumes of resumes for a single job opening. Manually reviewing each application against job requirements can be time-consuming, repetitive, and difficult to scale.

The HR Screening Agent addresses this challenge by automating resume processing and preliminary candidate evaluation.

The system processes resumes, extracts relevant candidate information, evaluates profiles against predefined criteria, and organizes the results in a centralized tracking system.

It also integrates communication and scheduling tools to support the next steps in the recruitment process.

---

## Problem Statement

How can recruitment teams reduce the manual effort involved in resume screening while maintaining a structured, consistent, and traceable candidate evaluation process?

The objective is to build a system that can:

1. Collect candidate resumes from a centralized source.
2. Extract relevant information from resumes.
3. Evaluate candidates against job-specific requirements.
4. Generate structured screening results.
5. Organize candidate information in Google Sheets.
6. Automate candidate communication.
7. Support interview scheduling for shortlisted applicants.

---

## Solution

The HR Screening Agent uses **n8n as its workflow orchestration layer**, connecting resume storage, document processing, LLM-based evaluation, candidate tracking, and communication tools.

The system follows an automated recruitment pipeline:

**Resume Upload → Text Extraction → AI Evaluation → Candidate Scoring → Google Sheets → Email Communication → Interview Scheduling**

The LLM evaluates candidate profiles against predefined hiring criteria, while n8n manages the execution sequence and integrations between services.

This creates a centralized workflow for handling large volumes of applications with reduced manual intervention.

---

## Architecture

### High-Level Architecture

```mermaid
flowchart TD
    A["Candidate Resume"] --> B["Google Drive"]

    B --> C["n8n Workflow Trigger"]

    C --> D["Resume Retrieval"]

    D --> E["PDF.co / Document Processing"]

    E --> F["Extracted Resume Text"]

    F --> G["LLM Evaluation"]

    G --> H["Candidate Assessment"]

    H --> I["Google Sheets"]

    I --> J{"Screening Outcome"}

    J --> K["Shortlisted Candidate"]
    J --> L["Not Shortlisted"]

    K --> M["Email Communication"]
    L --> M

    M --> N["Calendly Interview Scheduling"]

    N --> O["Recruitment Tracking"]
```

### Component Responsibilities

| Component     | Responsibility                                       |
| ------------- | ---------------------------------------------------- |
| n8n           | Workflow orchestration and automation                |
| Google Drive  | Centralized resume storage                           |
| PDF.co        | Resume text extraction and document processing       |
| LLM           | Candidate profile evaluation against hiring criteria |
| Google Sheets | Candidate records, screening results, and tracking   |
| Gmail         | Automated candidate communication                    |
| Calendly      | Interview scheduling                                 |

---

## Workflow

### Step 1: Resume Collection

Candidate resumes are collected and stored in Google Drive, providing a centralized source for the screening workflow.

### Step 2: Resume Processing

The workflow retrieves the uploaded resumes and uses PDF.co to extract their textual content.

This converts unstructured resume documents into information that can be processed by the LLM.

### Step 3: AI-Powered Candidate Evaluation

The extracted resume text is passed to an LLM along with predefined job requirements and evaluation criteria.

The model analyzes candidate profiles to identify relevant qualifications, experience, skills, and other job-related information.

### Step 4: Candidate Assessment

The LLM generates a structured assessment based on the specified screening criteria.

This assessment helps identify candidates whose profiles align with the requirements of the role.

### Step 5: Centralized Candidate Tracking

Screening results are recorded in Google Sheets.

The sheet serves as a centralized recruitment tracker, allowing HR teams to review candidate information and screening outcomes without manually processing every resume.

### Step 6: Automated Communication

Gmail integration supports automated communication with candidates based on the recruitment workflow.

This reduces repetitive administrative work and helps maintain consistent communication.

### Step 7: Interview Scheduling

Calendly integration supports interview coordination for shortlisted candidates, simplifying the transition from initial screening to the interview stage.

---

## Screening Criteria

The agent evaluates candidate profiles using predefined, job-specific criteria, including:

| Criterion                 | Evaluation Purpose                                            |
| ------------------------- | ------------------------------------------------------------- |
| Educational Qualification | Checks alignment with the role's academic requirements        |
| Work Experience           | Evaluates relevant professional experience                    |
| Location                  | Identifies alignment with location requirements               |
| Technical Skills          | Assesses relevant technical competencies                      |
| Projects                  | Identifies practical experience and demonstrated capabilities |

The evaluation criteria can be adapted according to the requirements of different job openings.

**Important:** AI-generated screening results are intended to support recruiters, not replace human judgment. Final hiring decisions should remain with the recruitment team.

---

## Technology Stack

| Technology                   | Usage                                    |
| ---------------------------- | ---------------------------------------- |
| n8n                          | Workflow automation and orchestration    |
| Large Language Models (LLMs) | Resume analysis and candidate evaluation |
| Google Drive                 | Resume storage                           |
| PDF.co                       | Resume text extraction                   |
| Google Sheets API            | Candidate tracking and result storage    |
| Gmail API                    | Automated email communication            |
| Calendly                     | Interview scheduling                     |

---

## Key Features

* **Automated resume processing:** Retrieves and processes candidate resumes from Google Drive.
* **AI-powered screening:** Evaluates candidate profiles against predefined job requirements.
* **Structured candidate assessment:** Organizes screening results for easier review.
* **Centralized tracking:** Stores candidate information and evaluation outcomes in Google Sheets.
* **Automated communication:** Integrates Gmail to streamline candidate correspondence.
* **Interview coordination:** Connects Calendly to support scheduling.
* **Scalable workflow:** Reduces repetitive manual effort when handling large volumes of applications.
* **Configurable evaluation criteria:** Supports adaptation to different job descriptions and hiring requirements.

---

## Engineering Considerations

### 1. Unstructured Data Processing

Resumes contain information in different layouts and formats. Document extraction converts this unstructured content into text that can be processed by the evaluation pipeline.

### 2. LLM-Based Evaluation

The system uses an LLM to interpret candidate information against predefined requirements rather than relying exclusively on rigid keyword matching.

### 3. Workflow Orchestration

n8n coordinates the movement of information between document processing, AI evaluation, tracking, and communication services.

### 4. Centralized Record Keeping

Google Sheets provides a shared view of candidate information and screening outcomes, supporting recruitment coordination and review.

### 5. Human-in-the-Loop Decision Making

AI-generated assessments provide preliminary screening assistance. Recruiters retain responsibility for validating results, reviewing shortlisted candidates, and making final hiring decisions.

### 6. Data Privacy

Candidate resumes contain personal information. Access to stored resumes, screening results, and communication records should be restricted to authorized recruitment personnel.

---

## Workflow Import

The repository contains the exported n8n workflow in JSON format.

The workflow can be imported into an n8n instance for inspection, configuration, and execution.

### Steps to Import

1. Open your n8n instance.
2. Navigate to **Workflows**.
3. Select **Import from File**.
4. Upload the JSON workflow from this repository.
5. Configure the required API credentials and service connections.
6. Verify the Google Drive, PDF.co, LLM, Google Sheets, Gmail, and Calendly configurations used by the workflow.
7. Execute the workflow to test its functionality.

**Note:** Credentials and environment-specific configurations must be set up separately before execution.

---

## Limitations

* Resume extraction quality depends on document formatting and text readability.
* LLM-generated assessments may contain inaccuracies or omit relevant information.
* Candidate evaluation depends on the quality and specificity of the supplied job requirements.
* External API availability can affect workflow execution.
* Automated screening should not be treated as a substitute for recruiter review.
* Candidate data must be handled in accordance with applicable privacy requirements.

---

## Future Enhancements

Potential improvements include:

* Human approval checkpoints before candidate shortlisting.
* Improved resume parsing for complex layouts.
* Structured evaluation rubrics with explainable assessment results.
* Automated detection of missing candidate information.
* Candidate deduplication.
* Enhanced error handling and retry mechanisms.
* Screening performance evaluation against recruiter decisions.
* Execution logs and workflow monitoring.
* Role-based access controls for candidate information.
* Integration with a dedicated Applicant Tracking System (ATS).

---

## Conclusion

The AI-Powered HR Screening Agent demonstrates how LLMs and workflow automation can simplify repetitive recruitment operations.

By combining document processing, AI-driven candidate evaluation, centralized tracking, automated communication, and interview scheduling, the system provides a practical foundation for streamlining the initial stages of hiring.

**The core engineering principle is simple: use AI to interpret unstructured candidate information, and use deterministic workflows to manage recruitment operations.**

---

*Built with n8n, LLMs, and Google Workspace integrations.*
