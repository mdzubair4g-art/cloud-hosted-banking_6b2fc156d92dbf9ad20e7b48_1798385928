# CloudBank — Milestones 1–3

This folder contains the project source archive for the first three milestones of the Skill Wallet CloudBank assignment.

**[Download the complete project source (TAR.GZ)](CloudBank-Analytics-Milestones-1-to-3.tar.gz)**

## Included scope

- **Milestone 1 — Flask web application:** responsive banking interface, registration and login, session-based access, account management, deposits, withdrawals, transfers, transaction history and analytics.
- **Milestone 2 — AWS environment preparation:** Troven Labs setup notes and an AWS access-check script. Use only the temporary AWS credentials and region assigned for the lab.
- **Milestone 3 — DynamoDB and SNS:** provisioning script for the Users and Transactions tables and indexes, boto3 integration, and SNS notification setup for banking events and suspicious-transaction alerts.

## Run locally

1. Extract the archive. It contains a `cloudbank-analytics/` project directory.
2. Open a terminal in that directory and create/activate a Python virtual environment.
3. Install dependencies with `pip install -r requirements.txt`.
4. Copy `.env.example` to `.env` and set the required configuration. Do not commit `.env`, passwords, access keys or temporary credentials.
5. Start the Flask app with `python run.py`.

## AWS lab setup

Read `docs/TROVEN_LABS_SETUP.md` first. Run `scripts/check_troven_access.py` and the DynamoDB/SNS provisioning script only while your assigned Troven Labs credentials are active and after configuring the AWS region.

**AWS resources have not been created in your account by this upload.** The scripts and setup instructions are included, but actual AWS provisioning and verification must be completed in the assigned lab environment. IAM/EC2 and later deployment milestones are not included in this Milestone 1–3 package.

This is an educational demonstration project, not a production banking system.
