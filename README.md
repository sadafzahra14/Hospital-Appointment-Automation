# Hospital Appointment & Patient Reminder System

An automated hospital appointment management and patient reminder system built using **n8n**.

This project automates appointment registration, patient data handling, AI-generated confirmation messages, and scheduled reminders.

## Project Overview

The workflow allows patients to submit appointment details through a form or an API webhook. The submitted information is processed, validated, and stored in Google Sheets. An AI Agent generates a personalized appointment confirmation, followed by automated notifications and reminders.

## Key Features

- Appointment registration through n8n Form Trigger
- API-based appointment submission using Webhook
- Centralized data mapping using Edit Fields
- Appointment date and time validation using IF node
- AI-generated appointment confirmation messages
- Patient appointment records stored in Google Sheets
- Automated email and message notifications
- Scheduled patient reminders
- Pakistan timezone support (Asia/Karachi)

## Workflow Architecture

Form Trigger / Webhook  
↓  
Edit Fields  
↓  
IF (Appointment Validation)  
↓  
AI Agent  
↓  
Send Message  
↓  
Wait (24 Hours Before Appointment)  
↓  
Email Notification  
↓  
Wait (2 Hours Before Appointment)  
↓  
Send Message

<img width="1147" height="466" alt="workflow hospital" src="https://github.com/user-attachments/assets/43a9dcba-5a74-4a36-b9ee-19244021999a" />


## Technologies Used

- n8n — Workflow Automation
- Google Sheets — Appointment Data Storage
- AI Agent — Confirmation Message Generation
- Webhook — API Integration
- Email — Patient Notifications
- DateTime / Luxon — Date and Time Processing

## Project Screenshots

<img width="513" height="672" alt="form" src="https://github.com/user-attachments/assets/3deb035d-a89f-41c5-875e-4edda45e8a51" />

<img width="670" height="406" alt="email confirmation" src="https://github.com/user-attachments/assets/49aa5e79-8854-4d32-acfe-0aac047638a4" />

<img width="1142" height="56" alt="drive" src="https://github.com/user-attachments/assets/8f7e420b-6de6-40ea-b01f-b48f7d5c5f65" />

<img width="1297" height="276" alt="workflow post" src="https://github.com/user-attachments/assets/caaeed1e-eedb-4e3b-8208-8313c41b928f" />

<img width="1047" height="273" alt="email rejection" src="https://github.com/user-attachments/assets/e85f320a-b837-4674-a7b4-c2926c8f72f7" />



## Author

Sadaf Zahra

**Project:** Hospital Appointment & Patient Reminder System
