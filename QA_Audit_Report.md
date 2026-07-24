# Data Quality & QA Audit Report

**Project Title:** E-Commerce Customer Data Audit  
**Auditor:** [Your Name Here]  
**Date:** [Insert Date]  
**Dataset Reviewed:** raw_data.csv  

---

## 1. Executive Summary
During the routine data quality review of `raw_data.csv`, a total of **[Insert Number]** anomalies were detected using AI-assisted QA validation workflows. The issues identified ranged from formatting errors to data integrity risks.

---

## 2. Detailed Findings & AI Audit Logs

| Row ID | Field Name | Issue Description | Severity | Suggested Remediation |
| :--- | :--- | :--- | :--- | :--- |
| 102 | Email & Orders | Inconsistent email format (`_at_`) and negative order count (`-3`) | High | Correct email format and flag account for order reset. |
| 103 | Registration Date | Wrong date format (`YYYY/MM/DD` instead of `YYYY-MM-DD`) | Medium | Standardize date structure. |
| 104 | Email | Missing email field (Null) | High | Request missing contact details from source. |
| 105 | All | Exact duplicate of Row 101 | Medium | Remove duplicate row. |

---

## 3. Recommended Actions
1. **Automate Input Validation:** Implement regex rules on the user signup form to prevent invalid email syntax.
2. **Database Constraints:** Set a non-negative constraint (`>= 0`) for the `total_orders` column.
3. **Deduplication Routine:** Run an automated deduplication script prior to weekly data syncs.