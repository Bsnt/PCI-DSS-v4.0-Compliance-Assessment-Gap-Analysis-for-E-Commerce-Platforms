# PCI DSS v4.0 Compliance Assessment & Gap Analysis

Final project for the GRC Bootcamp: a PCI DSS v4.0 assessment of **TrendStyle Retail Group**, an e-commerce platform.

## Contents
- Executive summary and scope
- System architecture and data flow diagram
- Audit findings across all 12 PCI DSS requirements
- Compliance assessment matrix
- Prioritized remediation roadmap
- ISO/IEC 27001:2022 Annex A control mapping

## Key Findings
- CVV codes temporarily stored in plain text
- Card data exposed in production debug logs
- Shared SSH keys with no MFA
- No EDR, SAST/SCA or quarterly ASV scans
- No internal network segmentation

## Report
[View the full report](GRC_Bootcamp_organized.pdf)
