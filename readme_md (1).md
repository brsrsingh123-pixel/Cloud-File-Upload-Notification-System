# Cloud File Upload & Notification System )

An automated, Infrastructure-as-Code (IaC) file upload web application deployed on AWS (`us-east-1`) using **AWS CloudFormation**.

The stack (`stack-1`) provisions a custom VPC, deploys a Python Flask web application on EC2 behind Nginx and Gunicorn, stores validated uploads in a private Amazon S3 bucket, and delivers formatted plain-text email alerts via AWS Lambda and Amazon SNS.

## Architecture & Workflow

1. **Web Application (EC2 + Flask + Nginx):** Users access the web interface over HTTP (Port 80, restricted to a single `/32` IPv4 CIDR) and upload `.txt`, `.pdf`, `.png`, `.jpg`, or `.jpeg` files (up to 5 MiB).

2. **Secure Storage (S3 + IAM):** The Flask backend validates file types and signatures, then uploads files to the `uploads/` prefix in a private S3 bucket (`cfn-file-upload-aditya-20261210`) using temporary credentials from an EC2 IAM Instance Profile (`s3:PutObject` only).

3. **Event-Driven Notifications (S3 -> Lambda -> SNS):**

   * **Version 1 (`file-upload-v1.yaml`):** S3 triggers `s3:ObjectCreated:*` events directly to an SNS topic, sending raw JSON notifications to the subscribed admin email.

   * **Version 2 (`file-upload-v2.yaml`):** Integrated a Python 3.13 **AWS Lambda** function (`NotificationFormatter`) between S3 and SNS via a CloudFormation Change Set to parse event details and send clean, plain-text email alerts.

## Repository Structure

```
├── file-upload-v1.yaml      # Initial IaC template (VPC, EC2, Flask app, S3, direct SNS alerts)
├── file-upload-v2.yaml      # Updated template (S3 versioning, governance tags, Lambda formatter)
├── screenshots/             # Execution, Change Set, Drift Detection, and Email proof
└── README.md                # Project documentation

```

## Key Template Snippets

### 1. Least-Privilege EC2 IAM Role (`file-upload-v1.yaml` & `v2.yaml`)

The EC2 server uses an Instance Profile scoped strictly to uploading objects into the `uploads/` prefix—no hardcoded AWS keys are used.

```
  WebServerRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: UploadOnly
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action: s3:PutObject
                Resource: !Sub '${UploadBucket.Arn}/uploads/*'

```

### 2. Direct S3-to-SNS Event Notification (`file-upload-v1.yaml`)

In `v1`, S3 publishes creation events directly to SNS while referencing the `BucketName` parameter in the Topic Policy to avoid circular dependencies.

```
      NotificationConfiguration:
        TopicConfigurations:
          - Event: 's3:ObjectCreated:*'
            Topic: !Ref NotificationTopic
            Filter:
              S3Key:
                Rules:
                  - Name: prefix
                    Value: uploads/

```

### 3. Lambda Plain-Text Email Formatter (`file-upload-v2.yaml`)

In `v2`, S3 invokes a Lambda function that extracts the original file name, bucket name, file size, region, and UTC timestamp before publishing a readable message to SNS.

```
  NotificationFormatter:
    Type: AWS::Lambda::Function
    DependsOn: NotificationTopicPolicy
    Properties:
      Description: Format S3 object creation events as plain-text SNS emails.
      Runtime: python3.13
      Handler: index.handler
      Role: !GetAtt NotificationFormatterRole.Arn
      Timeout: 30
      MemorySize: 128
      Environment:
        Variables:
          TOPIC_ARN: !Ref NotificationTopic
      Code:
        ZipFile: |
          import os
          import re
          from datetime import datetime
          from urllib.parse import unquote_plus
          import boto3

          sns = boto3.client('sns')

          def handler(event, context):
              sent = 0
              for record in event.get('Records', []):
                  if record.get('eventSource') != 'aws:s3':
                      continue
                  if not record.get('eventName', '').startswith('ObjectCreated:'):
                      continue
                  bucket = record['s3']['bucket']['name']
                  obj = record['s3']['object']
                  key = unquote_plus(obj['key'])
                  if not key.startswith('uploads/'):
                      continue
                  filename = re.sub(r'^[0-9a-f]{32}-', '', key.rsplit('/', 1)[-1])
                  size = obj['size']
                  timestamp = datetime.fromisoformat(record['eventTime'].replace('Z', '+00:00'))
                  message = '\n'.join([
                      'Hello,', '',
                      'Your file has been uploaded successfully to Amazon S3.', '',
                      'Upload details:',
                      f'File name: {filename}',
                      f'Bucket name: {bucket}',
                      f'File size: {size / 1048576:.2f} MiB ({size:,} bytes)',
                      f'Region: {record["awsRegion"]}',
                      f'Upload time (UTC): {timestamp:%Y-%m-%d %H:%M:%S}',
                      f'Object key: {key}',
                      'Status: Successfully uploaded', '',
                      'Thank you,', 'Cloud File Upload Application',
                      'AWS CloudFormation Project'
                  ])
                  sns.publish(TopicArn=os.environ['TOPIC_ARN'],
                              Subject='File Upload Successful', Message=message)
                  sent += 1
              return {'notificationsPublished': sent}

```

### 4. Flask Validation & Encrypted S3 Upload (`EC2 UserData`)

Bootstrapped automatically via CloudFormation `UserData` and verified with `cfn-signal`:

```
key = 'uploads/' + uuid.uuid4().hex + '-' + name
s3.put_object(
    Bucket=BUCKET,
    Key=key,
    Body=data,
    ContentType='application/octet-stream',
    ContentDisposition='attachment',
    ServerSideEncryption='AES256'
)

```

## DevOps Lifecycle Executed

### 1. Stack Provisioning (`stack-1`)

* Deployed `file-upload-v1.yaml` in **US East (N. Virginia) `us-east-1`**.

* Used `CreationPolicy` and `cfn-signal` so CloudFormation waits until Gunicorn and Nginx pass the local `/health` check before marking the stack `CREATE_COMPLETE`.

* Confirmed the SNS email subscription and verified end-to-end file uploads.

### 2. Change Set Management (`CR001`)

* Created and executed Change Set **`file-upload-changeset-v2`** using `file-upload-v2.yaml` to safely apply updates without replacing running EC2 instances:

  * Updated `Environment` tags across VPC, EC2, S3, and SNS from `Development` to `Testing`.

  * Enabled **S3 Bucket Versioning** (`EnableVersioning: true`) on `cfn-file-upload-aditya-20261210` and added `Owner: DevOps`.

  * Updated SNS Display Name to `FileUploadTesting` and integrated the `NotificationFormatter` Lambda function.

### 3. Drift Detection & Remediation (`INC001`)

* Simulated unauthorized manual console changes (modifying the `ProjectVPC` Name tag to `manual-vpc`, updating the `WebServer` `Environment` tag to `Production`, suspending S3 versioning, and modifying S3/SNS tags and display names).

* Ran **Detect Drift** on `stack-1`, identifying `ProjectVPC` and `WebServer` as **`MODIFIED`**.

* Updated the stack with the approved CloudFormation template to remediate drift and bring all resources back to **`IN_SYNC`**.

### 4. Environment Cleanup

* Emptied all object versions from `cfn-file-upload-aditya-20261210` and deleted the CloudFormation stack to terminate all AWS resources cleanly.

## Screenshots

| \# | File | Description | 
| ----- | ----- | ----- | 
| 1 | `screenshots/01-stack-create-complete.png` | CloudFormation stack `CREATE_COMPLETE` status | 
| 2 | `screenshots/02-stack-outputs.png` | Stack outputs (`ApplicationURL`, `BucketName`, `SNSTopicARN`, `VpcId`) | 
| 3 | `screenshots/03-web-app-upload.png` | Successful file upload confirmation in the Flask web UI | 
| 4 | `screenshots/04-s3-uploaded-file.png` | Uploaded object stored under `uploads/` in S3 | 
| 5 | `screenshots/05-changeset-cr001.png` | Change Set (`file-upload-changeset-v2`) preview and execution | 
| 6 | `screenshots/06-drift-detected.png` | Drift Detection flagging `ProjectVPC` and `WebServer` as `MODIFIED` | 
| 7 | `screenshots/07-drift-resolved.png` | Post-remediation drift check confirming all resources `IN_SYNC` | 
| 8 | `screenshots/08-lambda-email-notification.png` | Plain-text email notification formatted by Lambda via SNS | 
