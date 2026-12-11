# AI Job Application Assistant

A self-hosted AI-powered job application assistant designed to reduce the time spent tailoring cover letters and CVs while maintaining authentic writing, factual accuracy and human oversight.

## Project Motivation

As a professional in international development cooperation, I spend considerable time tailoring my application documents to individual job opportunities.

While conventional generative AI tools can draft cover letters, their outputs often require substantial editing to reflect my personal writing style, professional experiences and motivation.

I developed this workflow to explore how AI automation can address this challenge through structured professional knowledge, personalised writing instructions and specialised AI components.

## Core Features

- Job description and URL intake through n8n Chat.
- Local career knowledge base retrieval.
- Automated job description analysis.
- Personalised, one-page cover letter generation.
- Evidence-based CV tailoring recommendations.
- Factual and stylistic quality control.
- Editable placeholders for missing administrative information.
- HTML document generation.
- Automated document delivery through Discord.
- English and German application support.
- Human review before application submission.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Docker Compose | Local infrastructure |
| OpenAI GPT-5 mini | Language model |
| Markdown | Structured career knowledge base |
| JavaScript | Data transformation and validation |
| HTML/CSS | Document generation |
| Discord Webhooks | Automated document delivery |

## Workflow Architecture

```mermaid
flowchart TD
    A[n8n Chat Trigger] --> B[Load Career Knowledge Base]
    B --> C[Extract and Aggregate Context]
    C --> D[Analyse Job Description]
    D --> E[Prepare Application Context]
    E --> F[Cover Letter Writer]
    E --> G[CV Tailoring Specialist]
    F --> H[Merge Results]
    G --> H
    H --> I[Quality Control]
    I --> J[Generate HTML Document]
    J --> K[Convert to File]
    K --> L[Discord Delivery]
    L --> M[Human Review]
```

## Design Principles

### Personalised Writing

The cover letter generator uses a hierarchy of writing samples to reproduce the applicant's preferred tone, vocabulary, storytelling approach and concise writing style.

### Evidence-Based CV Tailoring

The workflow improves how existing professional experience is communicated rather than modifying the experience itself.

Recommended changes must be supported by the career knowledge base. Unsupported responsibilities, qualifications and achievements must not be introduced for the sake of ATS optimisation.

### Human-in-the-Loop

The system automates application preparation rather than application submission. The applicant retains responsibility for reviewing documents, completing missing administrative information and submitting applications.

### Privacy and Data Management

The career knowledge base is stored locally and connected to the n8n Docker container through a read-only bind mount.

Relevant professional context is transmitted to the OpenAI API for processing, and generated application materials are delivered through Discord.

Personal documents and credentials are excluded from this public repository.

## Challenges and Lessons Learned

During development, I encountered several technical and prompt-engineering challenges:

- Connecting local professional documents to a Docker-based n8n environment.
- Resolving external task runner connection issues.
- Preserving context across multiple workflow nodes.
- Debugging JavaScript syntax errors.
- Preventing downstream execution when essential inputs are missing.
- Maintaining an authentic personal writing style during AI quality control.
- Preventing unsupported CV claims during ATS optimisation.
- Overcoming Discord's message length restriction through HTML file attachments.

These challenges highlighted the importance of reliable data pipelines, defensive programming, structured prompts and human oversight in AI-powered automation.

## Project Status

Version 1 — Working prototype, undergoing output-quality refinement.

## Future Development

- Automated Word document generation.
- Excel application tracking integration.
- Automated company research using SearXNG.
- Structured feedback from manually edited cover letters.
- Further optimisation of model performance and API costs.

## Author

Jeffrey Adusei Opoku

International Development Cooperation | Sustainable Development | AI Workflow Automation
