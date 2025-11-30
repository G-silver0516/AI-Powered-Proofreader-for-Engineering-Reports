# Faultless: AI-Powered Proofreader for Engineering Reports

<!-- badges: start -->
![Python Version](<https://img.shields.io/badge/python-3.12.7-green>)
[![Confluence](<https://tonkintaylor.atlassian.net/wiki/spaces/CAPSTONE/pages/1422196737>)
![Licence](<https://img.shields.io/badge/licence-proprietary-red>)
[![Ruff](<https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json>)](<https://github.com/astral-sh/ruff>)
[![pre-commit](<https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit>)](<https://github.com/pre-commit/pre-commit>)
[![SonarQube](<https://img.shields.io/badge/code_analysis-SonarQube-lightgrey>)](<https://tonkintaylor-sonarqube.azurewebsites.net/dashboard?id=tonkintaylor_py-faultless-template_fc9da0e6-8d82-4eb7-bb9d-c81c6497408a>)
<!-- badges: end -->


## Subsystem Overview

### Langfuse

Langfuse is an open-source observability and analytics tool for LLM applications. It helps developers track, evaluate, and improve LLM-based workflows by logging prompts, responses, user feedback, latency, and other metrics in real time. Langfuse supports A/B testing, trace visualization, and prompt performance comparison—making it ideal for debugging and optimizing prompt engineering pipelines. Ensure the following environment variables are set in your `.env` file:

- `LANGFUSE_SECRET_KEY`
- `LANGFUSE_PUBLIC_KEY`
- `GOOGLE_API_KEY`

Additionally, while the default LLM configuration in `llm.yml` can be modified, we recommend keeping it unchanged during development as Google provides free API calls to a robust LLM model.

## Description

### Situation
Ensuring the accuracy and compliance of engineering reports is crucial for maintaining safe, sustainable infrastructure across Aotearoa. These reports guide the development and upkeep of buildings, roads, bridges, and tunnels, directly impacting communities and the environment.

Currently, senior technical engineers manually review reports for clarity, compliance with ISO standards, and structural soundness. However, this process is slow and depends on a small pool of highly experienced experts. By streamlining reviews with AI-powered pre-checks, we can accelerate infrastructure projects, reduce bottlenecks, and allow senior engineers to focus on higher-level decisions that shape resilient, future-ready communities.

### Problem
- The bottleneck in report processing arises because experienced engineers are in short supply.
- Reviews involve multiple iterations, often requiring revisions and feedback loops.
- Reviewers focus on structural clarity, adherence to standards, and technical accuracy, which could be partially automated to reduce their workload.
- Current manual review processes are inefficient and inconsistent.

### Opportunities
- Implement an automated report review system to check for clarity, structure, and compliance before senior engineers conduct final reviews.
- Use a rule-based approach, similar to [software linters](https://docs.astral.sh/ruff/linter/), to flag issues and provide suggestions before human intervention.

### Solution
- **Automated Report Review System**: Develop an AI-driven tool to review reports before they reach senior engineers, identifying common issues and improving efficiency.
- **Structured Review Process**: Implement a system where reports are annotated with suggested changes in a Word document, enabling engineers to accept or reject recommendations.
- **Version Control & Metrics**: Track report quality over time, similar to version control in coding, to monitor improvements or recurring issues.

## System Design

### Definitions
- **Faultless**: The name of the **Automated Report Review System**.
- **Laptop**: The user's device, responsible for **uploading documents for review** and **downloading the reviewed document** after processing is complete.
- **Integration Hub**: The **central orchestrator** that manages document processing, coordinating interactions between all subsystems, storing analysis results, and ensuring smooth data flow.
- **Rule Engine**: Processes documents by **applying validation rules** in the form of prompts fetched from the **Prompt Management System (PMS)** and sending them to **AI Agents** for analysis.
- **Prompt Management System (PMS)**: A system responsible for **storing and managing prompts (rules)** used by the **Rule Engine** to guide AI-based document analysis.
- **AI Agents**: AI-powered components that **evaluate documents based on provided prompts**, performing tasks such as language checks, structural validation, and compliance assessments, and returning structured results.
- **Database**: Stores **document analysis results**, enabling data persistence for later retrieval, audits, or additional processing.
- **Document Server**: The system responsible for **modifying the document**, adding **comments, annotations, and tracked changes** based on analysis results before returning it for review.
## Technology Stack

- **Programming Language:** Python 3.12.7
- **Framework:** Django 5.2.1
- **Key Libraries:**
  - langchain 0.3.21
  - langchain-google-genai 2.1.0 (google-ai-generativelanguage 0.6.17)
  - langfuse 2.60.0
  - pandas 2.2.3
  - python-docx 1.1.2
  - spire 0.4.2 / spire-doc 13.4.6
- **Development Tools:** ruff 0.5.1, pre-commit >=4.0.0


## Python Scripts Overview

| Script Name | Purpose |
|------------|---------|
| manage.py | Django's command-line utility for administrative tasks and project management |
| settings.py | Core Django settings and configuration for the project |
| urls.py | Main URL configuration and routing for the project |
| wsgi.py | WSGI configuration for web server deployment |
| asgi.py | ASGI configuration for asynchronous web server deployment |
| views.py | Contains view functions handling HTTP requests and business logic |
| models.py | Defines database models for Documents, Rules, and Traces |
| urls.py | URL routing configuration for the faultless application |
| forms.py | Form definitions for document and rule management |
| admin.py | Django admin interface configuration |
| apps.py | Application configuration for the faultless app |
| config.py | Configuration utilities and helper functions |
| prompt.py | Handles prompt generation and processing |
| summary.py | Manages document summarization functionality |
| llm.py | Integrates Langfuse with LangChain using Google Gemini for text analysis |
| rules.py | Handles document annotation and comment insertion based on AI analysis |
| upload_file.py | Manages document upload and text extraction from Word files |
| utils.py | Utility functions for document processing and warning removal |

## User Experience Design
@@ -283,28 +300,35 @@ Open your browser and navigate to:
<div align="center">
  <img src="image/selectrule.png" alt="Select Rules" width="600"/>
  <p><em>Rule Selection Interface</em></p>
</div>

**Configuration:**
- ✅ Select applicable rules
- 🚀 Click "Review" to begin analysis

#### Step 3: Review Results
<div align="center">
  <img src="image/output.png" alt="Review Output" width="600"/>
  <p><em>Review Results Dashboard</em></p>
</div>

**Output Features:**
- 📊 Comprehensive error overview
- 📝 Annotated document with:
  - Inline comments
  - Color-coded error highlighting
  - Detailed summary report
- ⬇️ Download option for reviewed document

---

## Future Plan

- Integrate with cloud storage services for easier file management
- Add role-based access controls for teams
- Expand proofreading to multiple languages
- Provide dashboards tracking document quality over time