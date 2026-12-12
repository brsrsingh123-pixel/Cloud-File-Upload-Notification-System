# Cloud File Upload & Notification System

An automated, Infrastructure-as-Code (IaC) file upload web application deployed on AWS (`us-east-1`) using AWS CloudFormation.

The project provisions a custom VPC, deploys a Python Flask web application on EC2 behind Nginx and Gunicorn, stores validated uploads in a private Amazon S3 bucket, and delivers formatted plain-text email alerts via AWS Lambda and Amazon SNS.

## Architecture & Workflow

### 1. Web Application (EC2 + Flask + Nginx + Gunicorn)
- Users access the web interface over HTTP (Port 80).
- Inbound HTTP access is restricted to a single authorized `/32` IPv4 CIDR.
- Supports `.txt`, `.pdf`, `.png`, `.jpg`, and `.jpeg` files.
- Maximum upload size: 5 MiB.
- Flask validates file types and signatures before uploading.

### 2. Secure Storage (S3 + IAM)
- Files are stored in the private S3 bucket: `cfn-file-upload-aditya-20261210`.
- Upload destination: `uploads/`.
- EC2 uses temporary credentials through an IAM Instance Profile.
- IAM permission is restricted to `s3:PutObject` on the `uploads/*` prefix.
- No hardcoded AWS access keys are used.

### 3. Event-Driven Notifications (S3 → Lambda → SNS)

**Version 1 – `file-upload-v1.yaml`**
- S3 triggers `s3:ObjectCreated:*` events directly to SNS.
- Administrator receives raw JSON email notifications.

**Version 2 – `file-upload-v2.yaml`**
- Integrated Python 3.13 AWS Lambda function (`NotificationFormatter`) using a CloudFormation Change Set.
- Lambda extracts file name, bucket name, file size, AWS region, UTC timestamp, and object key.
- Sends formatted plain-text email notifications through SNS.

## Architecture Diagram

```text
User / Browser
      |
      v
EC2 (Nginx + Gunicorn + Flask)
      |
      v
Private Amazon S3 (uploads/)
      |
      v
AWS Lambda (NotificationFormatter)
      |
      v
Amazon SNS
      |
      v
Administrator Email
```

## Repository Structure

```text
├── file-upload-v1.yaml
├── file-upload-v2.yaml
├── screenshots/
│   ├── 01-stack-create-complete.png
│   ├── 02-stack-outputs.png
│   ├── 03-web-app-upload.png
│   ├── 04-s3-uploaded-file.png
│   ├── 05-changeset-cr001.png
│   ├── 06-drift-detected.png
│   ├── 07-drift-resolved.png
│   └── 08-lambda-email-notification.png
└── README.md
```

## Key AWS Services

| AWS Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure as Code |
| Amazon VPC | Custom networking |
| Amazon EC2 | Application hosting |
| Amazon S3 | Private file storage |
| AWS IAM | Secure access permissions |
| AWS Lambda | Email message formatting |
| Amazon SNS | Email notifications |

## DevOps Lifecycle Executed

### 1. Stack Provisioning
- Deployed `file-upload-v1.yaml` in US East (N. Virginia), `us-east-1`.
- Used CloudFormation CreationPolicy and `cfn-signal`.
- Verified Gunicorn and Nginx using the `/health` endpoint.
- Confirmed SNS email subscription.
- Tested end-to-end file uploads.

### 2. Change Set Management (CR001)
- Created and executed `file-upload-changeset-v2`.
- Updated Environment tags from Development to Testing.
- Enabled S3 bucket versioning.
- Added `Owner: DevOps` tag.
- Updated SNS Display Name to `FileUploadTesting`.
- Integrated the NotificationFormatter Lambda function.
- Applied changes without replacing the running EC2 instance.

### 3. Drift Detection & Remediation (INC001)
- Changed ProjectVPC Name tag to `manual-vpc`.
- Changed WebServer Environment tag to `Production`.
- Suspended S3 versioning.
- Modified S3 and SNS tags and display names.
- Executed CloudFormation Drift Detection.
- Identified modified resources.
- Remediated drift using the approved CloudFormation template.
- Verified resources returned to `IN_SYNC`.

### 4. Environment Cleanup
- Emptied all object versions from the S3 bucket.
- Deleted the CloudFormation stack.
- Verified stack-managed AWS resources were removed.

## Security Highlights

- Private S3 bucket with public access blocked.
- IAM least-privilege permissions.
- Temporary credentials using EC2 Instance Profile.
- No hardcoded AWS access keys.
- HTTP access restricted to an authorized `/32` IPv4 CIDR.
- File type and signature validation.
- Maximum upload size restricted to 5 MiB.
- Server-side encryption using AES256.
- Uploaded files are never executed.

## Technologies Used

- AWS CloudFormation
- Amazon EC2
- Amazon S3
- Amazon VPC
- AWS IAM
- AWS Lambda (Python 3.13)
- Amazon SNS
- Python
- Flask
- Boto3
- Nginx
- Gunicorn
- HTML
- CSS
- YAML

## Project Status

Successfully implemented and tested the Cloud File Upload & Notification System, including automated infrastructure provisioning, secure file uploads, email notifications, Change Set execution, drift detection, remediation, and environment cleanup.
