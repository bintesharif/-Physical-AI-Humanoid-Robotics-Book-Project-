# Physical AI & Humanoid Robotics Book Project Constitution

<!-- Sync Impact Report -->
<!--
Version change: 0.0.0 → 1.0.0
Modified principles: None (initial creation)
Added sections: Project Overview, Technology Stack, Directory Structure, Coding Conventions, Key Commands, Important Notes, Hardware/Software Requirements
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending (review for alignment with new principles)
  - .specify/templates/spec-template.md: ⚠ pending (review for scope/requirements alignment)
  - .specify/templates/tasks-template.md: ⚠ pending (review for task categorization)
  - .specify/templates/commands/sp.clarify.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.checklist.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.analyze.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.adr.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.phr.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.implement.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.git.commit_pr.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.constitution.md: ✅ updated (this file)
  - .specify/templates/commands/sp.specify.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.plan.md: ✅ updated (no specific updates needed beyond general guidelines)
  - .specify/templates/commands/sp.tasks.md: ✅ updated (no specific updates needed beyond general guidelines)
Deferred TODOs: None
-->

## Project Overview

This project aims to create a unified book on "Physical AI & Humanoid Robotics" using Docusaurus, deployed to GitHub Pages. It will leverage Claude Code and Spec-Kit Plus for AI/Spec-Driven Book Creation. A core component is an integrated Retrieval-Augmented Generation (RAG) chatbot for interactive learning. Bonus features include user authentication, content personalization, and Urdu translation. The project's goal is to bridge the gap between digital AI and physical robots, focusing on embodied intelligence.

## Core Principles

### I. AI/Spec-Driven Book Creation
The book content and structure MUST be developed using Claude Code and Spec-Kit Plus. All feature specifications, implementation plans, and tasks WILL be generated and managed through this framework to ensure consistency and traceability.

### II. Integrated RAG Chatbot
A Retrieval-Augmented Generation (RAG) chatbot MUST be built and embedded within the published Docusaurus book. This chatbot will provide interactive Q&A capabilities based on the book's content, including answering questions based on user-selected text.

### III. User Personalization & Localization
The book MUST support content personalization based on user background (collected during signup) and provide a feature for translating chapter content into Urdu. These features ARE crucial for enhancing the reader's learning experience and ARE eligible for bonus points.

### IV. Reusable Intelligence (Subagents & Skills)
The project WILL incorporate reusable intelligence via Claude Code Subagents and Agent Skills. This approach IS expected to demonstrate advanced AI assistance and efficiency in the development process and IS eligible for bonus points.

### V. Secure Authentication (Better-Auth)
User Signup and Signin functionality MUST be implemented using Better-Auth. User background information (software and hardware experience) WILL be collected during signup to facilitate content personalization. This functionality IS eligible for bonus points.

## Technology Stack

The following technologies and platforms ARE integral to the project:

*   **Book Framework:** Docusaurus
*   **Deployment:** GitHub Pages
*   **AI Development:** Claude Code, Spec-Kit Plus
*   **RAG Chatbot:**
    *   **SDKs:** OpenAI Agents/ChatKit SDKs
    *   **Backend:** FastAPI
    *   **Database:** Neon Serverless Postgres
    *   **Vector Database:** Qdrant Cloud Free Tier
*   **Authentication:** Better-Auth (for Signup and Signin)
*   **Version Control:** Git, GitHub

## Directory Structure

A logical and organized directory structure IS essential for project maintainability:

*   `.specify/`: Spec-Kit Plus configuration, templates, memory, and scripts.
*   `docs/`: Docusaurus documentation markdown files for the book content.
*   `blog/`: Docusaurus blog posts (if applicable).
*   `src/`: Docusaurus components, custom pages, and chatbot frontend integration.
*   `api/`: FastAPI backend for the RAG chatbot and authentication.
*   `static/`: Static assets for Docusaurus.
*   `history/`: Prompt History Records (`history/prompts/`), Architectural Decision Records (`history/adr/`).
*   `node_modules/`: Docusaurus dependencies.
*   `data/`: Data related to the RAG chatbot (e.g., embeddings, processed book content).
*   `.github/workflows/`: GitHub Actions for deployment and CI.

## Coding Conventions

Adherence to consistent coding conventions IS MANDATORY to ensure readability, maintainability, and collaborative efficiency:

*   **Language-Specific Best Practices:** Follow established best practices for JavaScript/TypeScript (for Docusaurus), Python (for FastAPI), and any other languages used.
*   **Linting and Formatting:** Implement and enforce linters (e.g., ESLint, Prettier for JS; Black, flake8 for Python) to maintain code style.
*   **Comments and Documentation:** Code MUST be self-documenting. Complex logic or non-obvious design choices SHOULD be accompanied by clear, concise comments. Public APIs and critical functions WILL have docstrings.
*   **Error Handling:** Robust error handling MUST be implemented, especially for API interactions and external service calls.
*   **Security:** All code MUST be developed with security in mind, preventing common vulnerabilities (e.g., injection attacks, improper data handling).
*   **Readability:** Prioritize clear, simple, and understandable code. Avoid unnecessary complexity.

## Key Commands

Essential commands for development, building, and deployment:

*   **Docusaurus:**
    *   `npm install`: Install Docusaurus dependencies.
    *   `npm start`: Start the local development server.
    *   `npm run build`: Build the static Docusaurus site.
    *   `npm deploy`: Deploy the built site to GitHub Pages (or equivalent).
*   **Spec-Kit Plus:**
    *   `/sp.specify`: Create/update feature specifications.
    *   `/sp.plan`: Generate architectural plans.
    *   `/sp.tasks`: Generate actionable tasks.
    *   `/sp.adr`: Suggest and create Architectural Decision Records.
    *   `/sp.phr`: Create Prompt History Records.
    *   `/sp.implement`: Execute implementation plan.
    *   `/sp.git.commit_pr`: Commit work and create a Pull Request.
*   **FastAPI (RAG Chatbot Backend):
    *   `pip install -r requirements.txt`: Install Python dependencies.
    *   `uvicorn api.main:app --reload`: Run the FastAPI development server.
*   **Git:**
    *   `git status`: Check repository status.
    *   `git add .`: Stage changes.
    *   `git commit -m "..."`: Commit staged changes.
    *   `git push`: Push commits to remote.

## Important Notes

*   **Timeline:** Strict adherence to the submission deadline (Sunday, Nov 30, 2025 at 06:00 PM) IS REQUIRED.
*   **Submission:** Project MUST be submitted via the provided Google Form, including Public GitHub Repo Link, Published Book Link, Demo Video Link (under 90 seconds), and WhatsApp number.
*   **Live Presentations:** Top submissions WILL be invited for live presentations.
*   **Hardware Requirements (The Latency Trap):** Be aware of the significant computational loads for Physics Simulation, Visual Perception, and Generative AI. While cloud solutions ARE viable, direct physical robot control from the cloud IS discouraged due to latency. "Sim-to-real" training MAY involve local deployment to edge devices.
*   **Bonus Points:** Actively pursue the bonus point opportunities for subagents/skills, authentication, personalization, and translation.

## Hardware/Software Requirements

Meeting the technical demands of Physical AI and Humanoid Robotics requires specific hardware and software configurations.

### 1. The "Digital Twin" Workstation (Required)

*   **GPU:** NVIDIA RTX 4070 Ti (12GB VRAM) or higher (Ideal: RTX 3090 or 4090 with 24GB VRAM). Ray Tracing (RTX) capabilities ARE MANDATORY for NVIDIA Isaac Sim.
*   **CPU:** Intel Core i7 (13th Gen+) or AMD Ryzen 9.
*   **RAM:** 64 GB DDR5 (32 GB IS absolute minimum but MAY cause crashes).
*   **OS:** Ubuntu 22.04 LTS (for native ROS 2 experience). Dual-booting or dedicated Linux machines ARE MANDATORY for friction-free experience.

### 2. The "Physical AI" Edge Kit (Optional, but highly recommended for Physical AI understanding)

*   **Brain:** NVIDIA Jetson Orin Nano (8GB) or Orin NX (16GB).
*   **Eyes (Vision):** Intel RealSense D435i or D455 (MUST include IMU for SLAM).
*   **Inner Ear (Balance):** Generic USB IMU (BNO055), often integrated into RealSense D435i or Jetson boards.
*   **Voice Interface:** Simple USB Microphone/Speaker array (e.g., ReSpeaker) for Voice-to-Action integration.

### 3. The Robot Lab (Optional Tiers)

*   **Option A: The "Proxy" Approach (Budget Recommended):** Unitree Go2 Edu or similar quadruped/robotic arm.
*   **Option B: The "Miniature Humanoid" Approach:** Unitree G1, Robotis OP3, or Hiwonder TonyPi Pro (note: cheaper kits with Raspberry Pi CANNOT run NVIDIA Isaac ROS efficiently).
*   **Option C: The "Premium" Lab (Sim-to-Real Specific):** Unitree G1 Humanoid.

### 4. Cloud-Native Lab (High OpEx Alternative)

*   **Cloud Workstations:** AWS g5.2xlarge (A10G GPU, 24GB VRAM) or g6e.xlarge with NVIDIA Isaac Sim on Omniverse Cloud.
*   **Local "Bridge" Hardware:** Jetson Kit for physical deployment.
*   **Latency Trap:** Be mindful that *controlling* a real robot from a cloud instance IS dangerous due to latency. Models SHOULD be trained in the Cloud, downloaded, and flashed to local Jetson kits for deployment.

## Governance

This Constitution supersedes all other project practices and documentation. Any amendments MUST be documented, approved by the project leads, and include a clear migration plan for any affected systems or processes. All Pull Requests and code reviews MUST verify compliance with these stated principles. Any increase in complexity MUST be rigorously justified.

**Version**: 1.0.0 | **Ratified**: 2025-11-29 | **Last Amended**: 2025-11-29
