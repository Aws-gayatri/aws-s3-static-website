# AWS S3 Static Website Hosting 🚀

## 📌 Project Overview
This project demonstrates how to host a file on AWS S3 and make it publicly accessible.

## 🛠️ Steps Performed
- Created an S3 bucket
- Uploaded a file
- Faced access issue due to Block Public Access
- Disabled Block Public Access
- Added Bucket Policy for public read access

## 🔐 Bucket Policy Used

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::gayatri-s3-bucket-001/*"
    }
  ]
}

🌐 Output

Successfully accessed the file using the S3 object URL in browser.

💡 Learning

Learned about S3 permissions, bucket policies, and public access control.
