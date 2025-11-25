# CI-CD-PROJECT

# Create and Delete Two S3 Buckets Using AWS CLI

## Description
This guide shows how to create two S3 buckets and delete them using simple AWS CLI commands.

## Steps

### 1. Configure AWS CLI

### 2. Create Two S3 Buckets

aws s3 mb s3://my-bucket-1 --region ap-south-1
aws s3 mb s3://my-bucket-2 --region ap-south-1

### 3. List Buckets
 
   aws s3 ls

### 4. Delete Both Buckets

aws s3 rb s3://my-bucket-1 --force
aws s3 rb s3://my-bucket-2 --force

### Tools Used

AWS Account

AWS CLI

Terminal / Command Prompt

### YouTube Video

Watch the explanation here:
👉https://youtu.be/eZnAoOFVBzg?si=hvfmkt0IhXZk4Eez



