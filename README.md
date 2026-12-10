# Customer Inquiry & Lead Management Automation

## Project Overview
This project automates the initial processing of customer enquiries using n8n, Google Forms, and Google Sheets.

When a customer submits an enquiry through the Google Form, the response is recorded in Google Sheets. The workflow then updates the same row with CRM-related information.

## Tools Used
- n8n
- Google Forms
- Google Sheets

## Workflow
1. Customer submits an enquiry through Google Forms.
2. Google Sheets stores the form response.
3. n8n processes the new enquiry.
4. The workflow updates the same row with:
   - Lead Status
   - Follow-up Date
   - Internal Notes
   - Priority
   - Follow-up Status

## Key Features
- Automated enquiry processing
- Lead status tracking
- Follow-up date assignment
- Priority classification
- Centralised lead management in Google Sheets

## Purpose
The project demonstrates how workflow automation can reduce repetitive manual work and help organise customer enquiries.

## Note
This repository contains a sanitised workflow export. To use it, configure your own Google Sheets connection and spreadsheet details in n8n.
