<!-- To see this file in a clean, formatted view, select ▼ in the upper-right corner of the editor pane, then select "Markdown Preview".-->

# CRS-000 Code Repository

![Status](https://img.shields.io/badge/Status-Under%20Development-yellow)
![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Reference OS](https://img.shields.io/badge/Reference%20OS-Ubuntu%2024.04%20LTS-E95420?logo=ubuntu&logoColor=white)
[![Core Validation](https://github.com/GC-STEM/soe/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/GC-STEM/soe/actions/workflows/tests.yml)
[![Command Syntax](https://github.com/GC-STEM/soe/actions/workflows/readme-commands.yml/badge.svg?branch=main)](https://github.com/GC-STEM/soe/actions/workflows/readme-commands.yml)
[![Internal Links](https://github.com/GC-STEM/soe/actions/workflows/internal-links.yml/badge.svg?branch=main)](https://github.com/GC-STEM/soe/actions/workflows/internal-links.yml)
[![External Links](https://github.com/GC-STEM/soe/actions/workflows/external-links.yml/badge.svg?branch=main)](https://github.com/GC-STEM/soe/actions/workflows/external-links.yml)

Welcome to the **CRS-000 Code Repository**! This repository supplements your [**Brightspace**](https://learn.snhu.edu/d2l/home) course with the files, instructions, and resources needed to complete **computing-related assignments**, such as programming, data analysis, and technical projects. Other course activities, including discussions, quizzes, and written assignments, remain in Brightspace.

**New to GitHub?** Don't worry if the folders and files look unfamiliar. Start with the [**Setup Tasks**](#setup-tasks) below, which will guide you through setting up and using your own course repository. After setup, use the module activity link for your current week to open the activity’s README and find the files you’ll work with.

---

> [!CAUTION]
> Do **NOT** fork course code repositories! Forks are public and cannot be made private until they are disconnected from the original repository. If you already did, don't worry. The [**Setup Tasks**](https://github.com/GC-STEM/crs000/wiki/1%E2%80%901-Setup-Tasks) will show you how to unfork it and continue setting up your private course repository.

---

## Table of Contents <!-- omit from toc -->

Complete the following module activities in the order listed to successfully progress through the course.

1. [Setup Tasks](#setup-tasks)
2. [Repository Activities](#repository-activities)
3. [Help and Support](#help-and-support)

## Setup Tasks

Complete the Module One [**1-1 Setup Tasks**](https://github.com/GC-STEM/crs000/wiki/1%E2%80%901-Setup-Tasks) before starting on other repository activities, ideally before the end of Week 1.

### Set up your personal GitHub account

Set up your personal GitHub account only once. If you successfully completed this step in a previous course, skip this step.

**To set up your personal GitHub account**, follow the instructions in the [GitHub Setup](https://github.com/GC-STEM/soe/wiki/GitHub-Setup) guide.

### Set up your Standard Operating Environment

Set up your STEM Standard Operating Environment (SOE) only once per computer. If you successfully completed this step in a previous course, skip this step unless your computer has changed.

**To set up the SOE on your computer**, follow the platform-specific instructions below.

- [**Windows**](https://github.com/GC-STEM/soe/wiki/SOE-Setup-on-Windows)
- [**macOS**](https://github.com/GC-STEM/soe/wiki/SOE-Setup-on-macOS)
- [**Linux**](https://github.com/GC-STEM/soe/wiki/SOE-Setup-on-Linux)

### Set up your Course Computing Environment

Set up your Course Computing Environment (CCE) only once per computer.

**To set up the CCE on your computer**, follow the platform-specific instructions below.

- [**Windows**](https://github.com/GC-STEM/crs000/wiki/CCE-Setup-on-Windows)
- [**macOS**](https://github.com/GC-STEM/crs000/wiki/CCE-Setup-on-macOS)
- [**Linux**](https://github.com/GC-STEM/crs000/wiki/CCE-Setup-on-Linux)

### Copy the course repository

> [!CAUTION]
> Run each command block only once during course setup. Maintain only one local copy and one private GitHub copy of the course repository. Multiple local copies can cause confusion about which copy contains your latest work and may lead to submitting outdated coursework. If a command fails or a copy already exists, stop and resolve the issue before continuing.

Clone the course repository to your local machine.

<!-- ci:command-test id=clone-course-repo fixture=empty-repos expect=repo -->
```shell
gh api --method PUT user/starred/GC-STEM/crs000
git clone --origin upstream https://github.com/GC-STEM/crs000.git "$HOME/Repos/crs000"
```

Copy the course repository to your GitHub account.

<!-- ci:command-test id=copy-course-repo fixture=empty-repos expect=repo -->
```shell
cd "$HOME/Repos/crs000"
gh repo create crs000 --private --source=. --remote=origin --push
```

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/GC-STEM/crs000?quickstart=1)

> [!WARNING]
> This is a temporary option for accessing the course computing environment in your browser. It is not a long-term replacement for the Module 1 Setup Tasks. Free usage is limited. [Learn more](https://github.com/GC-STEM/soe/wiki/Remote-Computing-Options).

## Repository Activities

### Modules {{A-B}}: {{A-B Common Activity Title}}

{{AI TODO: Replace with general description of the assignments in Modules {{A-B}}, including the types of tasks and expected outcomes. Assignment should be completed in order and before the end of each respective week.}}

Find the matching **Guidelines & Rubric** below. Open the corresponding **Repository Activity** and follow the instructions. They will guide you through the listed templates and deliverables. If the instructions are unclear or something does not work as expected, [**get help**](#help-and-support) early and often.

**Table 0.1** - *Module {{A-B}} {{A-B Common Activity Title}}*

| **Week** | **Guidelines & Rubric** | **Repository Activity** | **Templates → Deliverables** |
| :------: | ----------------------- | ----------------------- | --------------------------- |
| **2** | Module Two Assignment | [2-0_Activity](./2-0_Activity_Title/README.md) | `<filename2-0>.<ext>` |
| **3** | Module Three Assignment | [3-0_Activity](./3-0_Activity_Title/README.md) | `<filename3-0>.<ext>` |
| **4** | Module Four Assignment | [4-0_Activity](./4-0_Activity_Title/README.md) | `<filename4-0>.<ext>` |

> [!NOTE]
> *Guidelines & Rubric* are in your [**Brightspace**](https://learn.snhu.edu/d2l/home) course under **Learning Modules** > **Assignment Information**.

### Modules {{C-D}}: {{C-D Common Activity Title}}

{{AI TODO: Replace with general description of the project in Modules {{C-D}}, including the types of tasks and expected outcomes. Project deliverables should be completed in order and before the end of each respective week.}}

**Table 0.2** - *Modules {{C-D}} {{C-D Common Activity Title}}*

| **Week** | **Guidelines & Rubric** | **Repository Activity** | **Templates → Deliverables** |
| :------: | ----------------------- | ----------------------- | --------------------------- |
| **5** | Project One | [5-0_Activity](./5-0_Activity_Title/README.md) | `<filename5-0>.<ext>` |
| **6** | Module Six Milestone | [6-0_Activity](./6-0_Activity_Title/README.md) | `<filename6-0>.<ext>` |
| **7** | Project Two | [7-0_Activity](./7-0_Activity_Title/README.md) | `<filename7-0>.<ext>` |

> [!NOTE]
> *Guidelines & Rubric* are in your [**Brightspace**](https://learn.snhu.edu/d2l/home) course under **Learning Modules** > **Assignment Information**.

### Module 8: Next Steps

Complete the [**Next Steps**](https://github.com/GC-STEM/crs000/wiki/8%E2%80%909-Next-Steps) to continue your progress in the course.

## Help and Support

### AI Support

[**GitHub Copilot**](https://github.com/copilot) is an AI assistant that can help you understand activity instructions, explain technical concepts and errors, and review your work. You can use Copilot on GitHub.com or in Visual Studio Code (VS Code) on your computer.

**Getting help with Copilot:**

- **On GitHub.com:** Open Copilot Chat, select your course repository as context, and ask a question about an activity or file. You can also open a repository file and select the Copilot icon to ask about it.
- **In VS Code:** Open your course repository, sign in to GitHub, and open Copilot Chat. Select the **Course Mentor** from the agent menu, if available. This course-specific assistant is designed to explain concepts, provide feedback, and help you troubleshoot without completing your assignments.

**In VS Code, with Course Mentor agent selected, type `/` in Copilot Chat and choose:**

- `/understand-activity` — Understand an activity's instructions.
- `/debug-my-attempt` — Investigate an error in your own work.
- `/review-my-work` — Get feedback on your existing attempt.
- `/draft-support-post` — Prepare a GitHub Issue or Discussion for your review.

Add your question and relevant details after the command. If these commands
are unavailable, ask Course Mentor a question in ordinary language instead.
On GitHub.com, use ordinary questions; VS Code commands may not be available.

> [!IMPORTANT]
> **AI is a learning assistant, not a substitute for your own work.** You are responsible for completing your assignments, checking AI responses, and following your course's AI-use rules. Do not share passwords, personal information, or private course records with AI tools.

Read [**AI Use and Course Mentor**](https://github.com/GC-STEM/crs000/wiki/AI-USE.md) for permitted uses, restrictions, and additional guidance.

### Live Support

- [**Support for Students**](https://github.com/GC-STEM/crs000/wiki/Support-for-Students)
- [**Support for Faculty**](https://github.com/GC-STEM/crs000-faculty/wiki/Support-for-Faculty)

### Reporting Issues

Students and faculty may use [GitHub Issues](https://github.com/GC-STEM/crs000/issues) to report problems or suggest improvements to this repository's content. For questions about coursework, grades, or other course matters, use the support and communication channels provided in [**Brightspace**](https://learn.snhu.edu/d2l/home).

<!-- Repository Metadata
---
version: "{0.0.0}"
updated: "{YYYY-MM-DDTHH:MM:SS±HH:MM}"
tags: ["{Tag1}", "{Tag2}"]
---
-->
