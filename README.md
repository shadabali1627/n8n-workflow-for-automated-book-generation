# Automated Book Generation System (Trial Task)

## Project Overview
This project is a modular and scalable book-generation system designed to automate the creation of non-fiction books. It utilizes **n8n** as the automation engine, **Google Gemini** as the AI model, and **Supabase** for state management and storage. The system supports a "human-in-the-loop" workflow, allowing editors to review and provide feedback at the outline and chapter generation stages.

## Objective
To build a system that accepts a title, generates an outline, writes chapters using feedback-based gating logic, and compiles the final draft. The design emphasizes modularity, context awareness (past chapters informing future ones), and conditional branching based on editor feedback.

## Tech Stack
*   **Automation Engine**: [n8n](https://n8n.io/)
*   **AI Model**: Google Gemini (via Google PaLM API / Vertex AI)
*   **Database**: Supabase (PostgreSQL)
*   **Input Source**: Google Sheets
*   **Output Dest**: Google Docs, Supabase
*   **Notifications**: Gmail (SMTP)

## Architecture & Workflow

The system is divided into three main stages, orchestrated by the n8n workflow (`Automated book generation.json`).

### 1. Input + Outline Stage
*   **Trigger**: A new row is added to the **Google Sheet** containing a `Title` and `Notes`.
*   **Process**:
    1.  Checks if `notes_on_outline_before` are provided.
    2.  **Gemini AI** generates a comprehensive book outline based on the title and notes.
    3.  The outline is stored in **Supabase**.
    4.  An email notification is sent to the editor via **Gmail**.
*   **Human-in-the-Loop Logic**:
    *   **Status**: `yes` (Wait for notes), `no_notes_needed` (Proceed), `no` (Pause).
    *   If the editor provides notes (`notes_on_outline_after`), the outline can be regenerated.

### 2. Chapter Generation Stage
*   **Process**:
    1.  The system iterates through the approved outline.
    2.  **Context Awareness**: Before generating Chapter $N$, the system retrieves summaries of Chapters $1$ to $N-1$ from Supabase to ensure continuity.
    3.  **Gemini AI** writes the chapter content.
    4.  **Summarization**: A summary of the new chapter is generated and stored for future context.
*   **Human-in-the-Loop Logic**:
    *   Each chapter allows for editor review (`chapter_notes_status`).
    *   If feedback is given, the chapter is rewritten.

### 3. Final Compilation Stage
*   **Process**:
    1.  Once all chapters are approved (`final_review_notes_status` is `no_notes_needed`), the system compiles the full text.
    2.  The content is compiled into a single document.
    3.  The final draft is exported to **Google Docs**.
*   **Notifications**: Alerts are sent for "Outline Ready", "Waiting for Chapter Notes", and "Final Draft Compiled".

## Database Schema (Supabase)

The system relies on the following tables (implied):
*   **books**: Stores book metadata, outline, current status, and final draft.
*   **chapters**: Stores individual chapter content, order, and approval status.
*   **chapter_summaries**: Stores the summary of each chapter to be used as context for subsequent generation.

## Setup & configuration

1.  **Import Workflow**: Import `Automated book generation.json` into your n8n instance.
2.  **Credentials**: Configure the following credentials in n8n:
    *   Google Sheets OAuth2
    *   Google Gemini (PaLM) API
    *   Supabase API
    *   Gmail OAuth2
    *   Google Docs OAuth2
3.  **Supabase Setup**: Create the necessary tables (`books`, `chapters`) in your Supabase project.
4.  **Google Sheet**: specific columns are required: `Title`, `notes_on_outline_before`, `status_outline_notes`, etc.

## Logic Overview
*   **Gating**: The workflow uses `If` nodes and `Wait` nodes (webhooks) to pause execution until human input is received when status is `yes`.
*   **Context**: The `Supabase Get Context Summaries` node ensures the AI "remembers" previous events in the book.

---
*Created for the Kickstart Automated Book Generation Trial Task.*
