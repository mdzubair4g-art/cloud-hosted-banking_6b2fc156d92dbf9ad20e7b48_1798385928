# CloudBank — Milestones 1–3

This folder contains the project implementation prepared against the supplied Skill Wallet PDF. The implementation scope is limited to Milestones 1, 2 and 3: the Flask banking web application, Troven Labs AWS environment preparation, and DynamoDB/SNS integration. Later IAM/EC2/deployment milestones are intentionally excluded.

The complete source archive is intended to be committed alongside this guide once the archive blob is added. The project includes registration/login, account management, deposits, withdrawals, transfers, transaction history, analytics, DynamoDB `Users` and `Transactions` table provisioning with GSIs, boto3 integration, SNS banking-event alerts and configurable suspicious-transaction alerts.

AWS resources are not pre-created in a student account. Run the Troven Labs access check and provisioning script only after configuring the assigned temporary AWS credentials and region. Never commit temporary credentials or `.env` files.
