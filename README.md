# AWS Troubleshooting Guide  
 
📘 A collection of common AWS troubleshooting steps & solutions.  
 
## 🔧 Topics Covered  
- EC2 startup & SSH connection issues  
- S3 access & permissions problems  
- IAM role & policy misconfigurations  
 
## 🚀 Examples  
 
### EC2: Check instance logs
```bash
aws ec2 get-console-output --instance-id i-1234567890abcdef

 S3: Fix Access Denied
 
Check bucket policy permissions.
Verify IAM role has s3:GetObject permission.
 
