# Interview Blueprint

Version: 1.0

Platform: Hermes Agent

Skill Type: Reusable Workflow Skill

Status: Custom Skill (Designed based on the Hermes Agent Skill architecture)

Author: [Your Name]

---

# Overview

Interview Blueprint is a reusable Hermes Skill designed to transform fragmented interview preparation into a structured, repeatable workflow.

Instead of generating isolated interview answers, this Skill guides the Agent through a complete interview preparation process, including industry research, company analysis, job description interpretation, resume mapping, personalized interview question generation, and final preparation package creation.

The goal is to help job seekers efficiently prepare for interviews while ensuring personalized, evidence-based, and reusable outputs.

---

# Problem Statement

Candidates often submit applications to multiple companies across different industries.

Once an interview invitation arrives, they usually have limited time to prepare.

The preparation process is repetitive but difficult to standardize:

- Learning about an unfamiliar industry
- Understanding the target company
- Interpreting the job description
- Connecting resume experiences with job requirements
- Preparing behavioral interview stories
- Anticipating business-related questions
- Preparing thoughtful questions for interviewers

Interview Blueprint converts this repetitive process into a reusable Agent workflow.

---

# Design Principles

The Skill follows five core principles.

## 1. Research Before Answering

Always establish sufficient background knowledge before generating interview content.

Never produce interview answers without understanding the industry, company, and position.

---

## 2. Personalization First

Every recommendation should be based on the candidate's resume and target position.

Avoid generic interview templates.

---

## 3. Evidence-Based Analysis

Company information, industry trends, and recent news should be collected from reliable public sources whenever available.

Separate facts from assumptions.

---

## 4. Human-in-the-Loop

Career goals, personal experiences, and interview stories require final confirmation by the candidate.

The Agent assists but never replaces personal judgment.

---

## 5. Reusable Workflow

The workflow should remain applicable across different industries, companies, and positions by replacing only the input materials.

---

# Activation

Activate this Skill when the user needs structured interview preparation.

Typical scenarios include:

- Receiving an interview invitation
- Preparing for internship interviews
- Preparing for graduate recruitment
- Preparing for overseas job applications
- Preparing for management trainee programs
- Preparing for cross-industry career transitions

---

# Required Inputs

The following inputs are required.

• Candidate Resume

Supported formats:

- PDF
- DOCX
- Markdown
- Plain Text

---

• Job Description

Supported formats:

- Text
- PDF
- Webpage

---

• Company Name

---

• Target Position

---

• Interview Language

Examples:

- English
- Chinese
- Bilingual

---

# Optional Inputs

Optional information can improve the quality of analysis.

Examples include:

- Country / Region

- Company Website

- Recruiter Message

- LinkedIn Job Posting

- Portfolio

- Previous Interview Notes

- Target Salary

- Preferred Output Format

---

# Workflow

The Skill executes the following workflow.

---

Stage 1

Input Validation

Objectives

- Check input completeness
- Detect missing information
- Request additional materials if necessary

Outputs

Validated project information

---

Stage 2

Industry Analysis

Objectives

- Identify industry characteristics
- Understand business models
- Summarize market trends
- Identify major competitors
- Explain common industry terminology

Outputs

Industry Overview

Industry Trends

Industry Challenges

Key Players

Market Insights

---

Stage 3

Company Research

Objectives

Research the target company.

Include:

- Company overview
- Core products
- Business model
- Company culture
- Mission
- Vision
- Competitive advantages
- Financial highlights (if public)

Retrieve recent information including:

- Product launches
- Partnerships
- Investments
- Acquisitions
- CEO interviews
- Latest company news (last 3–6 months)

Outputs

Company Research Report

---

Stage 4

Position Analysis

Objectives

Interpret the Job Description.

Identify:

Responsibilities

Required qualifications

Preferred qualifications

Hard skills

Soft skills

Hiring priorities

Potential interview focus

Outputs

Position Analysis

---

Stage 5

Resume Mapping

Objectives

Compare the resume with the Job Description.

Identify:

Strong matches

Skill gaps

Transferable experiences

Experiences worth emphasizing

Potential follow-up questions

STAR story opportunities

Outputs

Resume Mapping Report

---

Stage 6

Interview Coaching

Generate personalized interview preparation.

Include:

Self-introduction

Why this industry

Why this company

Why this position

Why you

Behavioral interview questions

Business scenario questions

Role-specific technical questions

Salary discussion suggestions

Questions for interviewers

Outputs

Interview Practice Materials

---

Stage 7

Review & Quality Check

Verify:

Consistency

Resume alignment

Company information accuracy

Recent news relevance

Logical coherence

Potential hallucinations

Identify uncertain conclusions.

Outputs

Quality Review Checklist

Confidence Score

---

Stage 8

Preparation Pack Generation

Compile all results into one document.

Generate:

Executive Summary

Industry Overview

Company Research

Latest News

Position Analysis

Resume Mapping

Interview Questions

STAR Stories

Business Questions

Questions for Interviewers

Interview Tips

Preparation Checklist

Outputs

Interview Preparation Pack

---

# Output Specification

The final report should contain:

1. Interview Overview

2. Industry Overview

3. Company Analysis

4. Latest Company News

5. Position Analysis

6. Resume Matching

7. Why Industry

8. Why Company

9. Why Position

10. Why Me

11. Behavioral Interview Questions

12. Business Scenario Questions

13. Questions to Ask the Interviewer

14. Interview Tips

15. Final Preparation Checklist

---

# Quality Standards

The Skill should satisfy the following requirements.

Accuracy

Avoid factual errors.

Consistency

Maintain consistent terminology.

Personalization

Tailor every recommendation to the candidate.

Transparency

Clearly distinguish facts from assumptions.

Completeness

Avoid missing important interview preparation sections.

---

# Human Review

The following items require manual verification.

Industry trends

Latest company news

Company strategy

Resume accuracy

STAR stories

Career goals

Salary expectations

Personal experiences

Final interview answers

The Agent should assist but should not make final career decisions.

---

# Failure Handling

If required information is missing:

Pause the workflow and request additional input.

If company information cannot be verified:

Clearly state uncertainty.

If recent news is unavailable:

Use the latest publicly available information and indicate the publication date.

If resume and Job Description have low alignment:

Highlight the mismatch instead of forcing positive recommendations.

If confidence is low:

Recommend additional manual research.

---

# Reusability

This Skill can be reused by replacing only the input materials.

Applicable scenarios include:

Internship interviews

Campus recruitment

Graduate programs

Cross-industry transitions

International job applications

Management trainee recruitment

The workflow is platform-independent and can be adapted to Hermes, ChatGPT, Claude, OpenClaw, or other Agent ecosystems with minimal modification.

---

# Limitations

This Skill cannot:

Guarantee interview success

Replace real interview practice

Predict interviewer preferences

Access private company information

Replace human career decisions

---

# End of Skill