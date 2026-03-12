# Project 02 — Loan Management System
### Domain: Lending / NBFC | Role: Business Analyst

---

## Overview
A mid-size NBFC was managing the entire loan lifecycle through 
spreadsheets and manual branch processes — resulting in 7-day 
processing times and frequent data errors. This project covers 
complete BA documentation for a digital Loan Management System 
targeting sub-48-hour processing.

---

## Business Objective
- Reduce loan processing time from 7 days to under 48 hours
- Eliminate manual spreadsheet dependency entirely
- Reduce document rejection rate by 40% via real-time validation
- Automate CIBIL score checks and eligibility determination

---

## Scope
- Online loan application portal (personal and business loans)
- Automated CIBIL score fetch and eligibility check
- Digital document upload and verification
- Credit officer approval and rejection workflow with SLA tracking
- EMI schedule generation using reducing balance method
- SMS and Email notifications at every lifecycle stage

---

## Epics Covered
| Epic | User Stories |
|------|-------------|
| Loan Application | LMS-001 |
| Credit Eligibility | LMS-002 |
| Document Management | LMS-003 |
| EMI & Repayment | LMS-004 |

---

## Key Business Rules
- Minimum CIBIL score: 700 — below triggers auto-rejection
- Maximum personal loan: Rs.25 Lakhs
- Available tenures: 12, 24, 36, 48, 60 months
- Prepayment allowed after 6 EMIs with 2% foreclosure charge
- Applications idle for 30 days auto-expire
- Data retained for 7 years per RBI NBFC mandate

---

## UAT Coverage
8 test cases covering application submission, CIBIL auto-rejection, 
document validation, EMI schedule accuracy, and notification delivery.

---

## Compliance
RBI Fair Practices Code for NBFCs | PMLA Data Retention Requirements

---

## Tools Used
Jira | Figma | Lucidchart | Agile Scrum

---

## Document
[View Full BA Document (PDF)](./Project02_Loan_Management_System.pdf)
