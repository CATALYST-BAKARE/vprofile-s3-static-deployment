
# VProfile Static Website Deployment to Amazon S3

##  Project Overview
This project automates the deployment of the **VProfile static website** to **Amazon S3**, using an **EC2 instance** as the deployment tool. It demonstrates how common AWS services can be integrated for a fast, secure, and scalable portfolio-hosting solution.

---

##  AWS Services & Their Roles

| Service | Function |
|---------|----------|
| **EC2** | Acts as deployment host. Uses AWS CLI to sync build files to S3. |
| **S3** | Hosts the static site using S3's static website hosting feature. |
| **IAM** | Secures S3 write access by assigning EC2 instance with least-privilege permissions. |
| **CloudFront (optional)** | Distributes content globally via CDN and enables HTTPS. |
| **Route 53 (optional)** | Maps custom domain to S3 or CloudFront distribution. |
| **ACM (optional)** | Manages SSL certificates for secure HTTPS access through CloudFront. |

---

##  Deployment Scripts

### 1. IAM Setup (run from AWS CLI or console)
```bash
# Create a policy granting S3 write access
aws iam create-policy \
  --policy-name VProfileS3DeployPolicy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }]
  }'

# Attach policy to role or instance profile of EC2
aws iam attach-role-policy \
  --role-name EC2S3DeployRole \
  --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/VProfileS3DeployPolicy

EC2 → S3 Deployment Script
#!/bin/bash
set -e

# ====== CONFIGURE THESE ======
BUCKET_NAME="your-s3-bucket-name"   # Change this to your bucket name
SITE_URL="https://www.tooplate.com/zip-templates/2139_neural_portfolio.zip"
LOCAL_DIR="/tmp/static_site"
AWS_REGION="us-east-1"  # Change to your bucket's region
# ============================

echo "=== Installing required packages ==="
sudo yum update -y
sudo yum install -y unzip wget awscli

echo "=== Creating local working directory ==="
rm -rf "$LOCAL_DIR"
mkdir -p "$LOCAL_DIR"

echo "=== Downloading static website from $SITE_URL ==="
wget -O "$LOCAL_DIR/site.zip" "$SITE_URL"

echo "=== Extracting website files ==="
unzip "$LOCAL_DIR/site.zip" -d "$LOCAL_DIR"

# Find extracted folder (tooplate usually extracts into a subdir)
SITE_FOLDER=$(find "$LOCAL_DIR" -mindepth 1 -type d | head -n 1)

echo "=== Uploading files to S3 bucket: $BUCKET_NAME ==="
aws s3 sync "$SITE_FOLDER" "s3://$BUCKET_NAME" \
    --region "$AWS_REGION" \
    --acl public-read

echo "=== Enabling static website hosting on S3 ==="
aws s3 website "s3://$BUCKET_NAME" \
    --index-document index.html \
    --error-document index.html

echo "=== Deployment complete! ==="
echo "Visit your site at: http://$BUCKET_NAME.s3-website-$AWS_REGION.amazonaws.com"
