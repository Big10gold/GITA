# GITA Deployment Guide

Status: **Not started.** Preview deployments begin at GITA-PHASE-02. Production configuration is scheduled for GITA-PHASE-16.

Planned workflow:

1. Work on a feature branch.
2. Push the branch to GitHub. Vercel creates a preview link for testing.
3. After testing, merge into `main`.
4. Vercel publishes `main` to the live site.

Production is never updated with untested work.
