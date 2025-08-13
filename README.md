
# S3 Static Website Hosting

This project demonstrates how to create, configure, and host a static HTML/CSS website on AWS S3 with public access and optional monitoring.

## Overview
Amazon S3 (Simple Storage Service) can be used to host static websites without the need for a web server.  
This guide walks through:
- Creating and configuring an S3 bucket
- Enabling static website hosting
- Uploading HTML/CSS files
- Configuring public access
- Optional: Adding monitoring using CloudWatch

## Prerequisites
Before you begin:
- An AWS account
- Basic knowledge of AWS S3
- HTML/CSS files ready to host

## Setup Instructions

### 1. Create an S3 Bucket
1. Go to the **AWS Management Console** → **S3** → **Create bucket**
2. Enter a unique bucket name (e.g., `my-static-website-bucket`)
3. Choose the AWS region closest to your target audience
4. **Uncheck** “Block all public access” (you will confirm this later)
5. Create the bucket

### 2. Enable Static Website Hosting
1. Open your S3 bucket
2. Go to the **Properties** tab
3. Scroll to **Static website hosting** and click **Edit**
4. Enable static website hosting
5. Set `index.html` as the index document
6. Save changes

### 3. Upload Website Files
1. Go to the **Objects** tab
2. Click **Upload**
3. Add your `index.html` and `style.css` files
4. Click **Upload**

### 4. Configure Bucket Policy for Public Access
Go to the **Permissions** tab → **Bucket Policy** and paste this policy (replace `YOUR_BUCKET_NAME`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
````

Save changes.

### 5. (Optional) Enable Monitoring with CloudWatch

1. In the S3 bucket, go to **Metrics**
2. Enable request and data transfer metrics
3. View usage graphs in CloudWatch

### 6. Access Your Website

Go to **Properties** → **Static website hosting** → **Bucket website endpoint**.
Open that link in your browser to view your hosted website.

## Files in This Repo

* `index.html` → Main HTML page
* `style.css` → Styling for the page

## Author

**Om Chaudhari**
Cloud & DevOps Enthusiast
