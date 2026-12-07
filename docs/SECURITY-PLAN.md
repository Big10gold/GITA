# GITA Security Plan

Status: **Initial principles recorded. Full plan scheduled for GITA-PHASE-04, reviewed in GITA-PHASE-15.**

## Principles from the brief

- The browser is never trusted for permissions or payment confirmation.
- Paid content is never publicly accessible, and a hidden link is never treated as protection.
- Google credentials and service-account keys are never exposed to the frontend or committed to Git.
- Course access is granted only after the server verifies authentication, enrolment, course status and lesson permissions.
- Payments are verified directly with Paystack on the server before access is granted.
- Personal and financial data are protected by Row Level Security and audit logs.
- Owner retains administrative control of all third-party accounts.
