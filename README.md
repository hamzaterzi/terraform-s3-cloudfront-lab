# Terraform AWS S3 + CloudFront Lab

This project provisions a private S3 bucket and serves static content securely through CloudFront using Terraform.

## What this project does

- Creates a private S3 bucket
- Uploads a static `index.html` file
- Blocks all public access
- Configures CloudFront distribution
- Uses Origin Access Control (OAC)
- Serves content securely via CloudFront

## Architecture

S3 (private) → CloudFront → User

## Result

The static site is accessible via CloudFront while S3 remains private.

## Output

CloudFront URL is generated after apply.

![Screenshot](images/s3-cloudfront.jpg)
