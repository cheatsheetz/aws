# AWS Cheat Sheet

## Table of Contents
- [Installation and Setup](#installation-and-setup)
- [AWS CLI](#aws-cli)
- [EC2 (Elastic Compute Cloud)](#ec2-elastic-compute-cloud)
- [S3 (Simple Storage Service)](#s3-simple-storage-service)
- [Lambda](#lambda)
- [IAM (Identity and Access Management)](#iam-identity-and-access-management)
- [CloudFormation](#cloudformation)
- [Best Practices and Security](#best-practices-and-security)
- [Integration with Other Tools](#integration-with-other-tools)
- [Troubleshooting Tips](#troubleshooting-tips)

## Installation and Setup

### AWS CLI Installation
```bash
# Install AWS CLI v2 (Linux)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Install AWS CLI v2 (macOS)
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /

# Install via pip
pip install awscli

# Verify installation
aws --version
```

### Configuration
```bash
# Configure AWS credentials
aws configure
# AWS Access Key ID: YOUR_ACCESS_KEY
# AWS Secret Access Key: YOUR_SECRET_KEY
# Default region name: us-west-2
# Default output format: json

# Configure named profiles
aws configure --profile production
aws configure --profile development

# Use environment variables
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-west-2
```

## AWS CLI

### General Commands
```bash
# List all AWS services
aws help

# Get caller identity
aws sts get-caller-identity

# List regions
aws ec2 describe-regions --output table

# Switch profiles
aws --profile production s3 ls

# Output formats
aws ec2 describe-instances --output json
aws ec2 describe-instances --output table
aws ec2 describe-instances --output text

# Query and filter results
aws ec2 describe-instances --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name}'
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"
```

## EC2 (Elastic Compute Cloud)

### Instance Management
```bash
# List instances
aws ec2 describe-instances
aws ec2 describe-instances --instance-ids i-1234567890abcdef0

# Launch instance
aws ec2 run-instances \
    --image-id ami-0abcdef1234567890 \
    --count 1 \
    --instance-type t2.micro \
    --key-name MyKeyPair \
    --security-group-ids sg-903004f8 \
    --subnet-id subnet-6e7f829e

# Start/Stop/Terminate instances
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
aws ec2 reboot-instances --instance-ids i-1234567890abcdef0

# Create AMI from instance
aws ec2 create-image \
    --instance-id i-1234567890abcdef0 \
    --name "My server" \
    --description "An AMI for my server"
```

### Key Pairs
```bash
# Create key pair
aws ec2 create-key-pair --key-name MyKeyPair --output text --query 'KeyMaterial' > MyKeyPair.pem
chmod 400 MyKeyPair.pem

# List key pairs
aws ec2 describe-key-pairs

# Delete key pair
aws ec2 delete-key-pair --key-name MyKeyPair
```

### Security Groups
```bash
# Create security group
aws ec2 create-security-group \
    --group-name my-sg \
    --description "My security group"

# Add inbound rule
aws ec2 authorize-security-group-ingress \
    --group-id sg-903004f8 \
    --protocol tcp \
    --port 80 \
    --cidr 0.0.0.0/0

# List security groups
aws ec2 describe-security-groups

# Delete security group
aws ec2 delete-security-group --group-id sg-903004f8
```

## S3 (Simple Storage Service)

### Bucket Management
```bash
# Create bucket
aws s3 mb s3://my-bucket-name

# List buckets
aws s3 ls

# List objects in bucket
aws s3 ls s3://my-bucket-name
aws s3 ls s3://my-bucket-name/path/ --recursive

# Delete bucket
aws s3 rb s3://my-bucket-name
aws s3 rb s3://my-bucket-name --force  # Delete non-empty bucket
```

### File Operations
```bash
# Upload file
aws s3 cp file.txt s3://my-bucket-name/
aws s3 cp file.txt s3://my-bucket-name/path/

# Download file
aws s3 cp s3://my-bucket-name/file.txt ./

# Sync directories
aws s3 sync ./local-folder s3://my-bucket-name/remote-folder
aws s3 sync s3://my-bucket-name/remote-folder ./local-folder

# Move/Rename objects
aws s3 mv s3://my-bucket-name/old-name.txt s3://my-bucket-name/new-name.txt

# Delete objects
aws s3 rm s3://my-bucket-name/file.txt
aws s3 rm s3://my-bucket-name/path/ --recursive
```

### S3 API Commands
```bash
# Get bucket policy
aws s3api get-bucket-policy --bucket my-bucket-name

# Put bucket policy
aws s3api put-bucket-policy --bucket my-bucket-name --policy file://policy.json

# Enable versioning
aws s3api put-bucket-versioning --bucket my-bucket-name --versioning-configuration Status=Enabled

# Set bucket encryption
aws s3api put-bucket-encryption \
    --bucket my-bucket-name \
    --server-side-encryption-configuration file://encryption.json
```

## Lambda

### Function Management
```bash
# Create function
aws lambda create-function \
    --function-name my-function \
    --runtime python3.9 \
    --role arn:aws:iam::account-id:role/execution-role \
    --handler lambda_function.lambda_handler \
    --zip-file fileb://function.zip

# List functions
aws lambda list-functions

# Get function configuration
aws lambda get-function-configuration --function-name my-function

# Update function code
aws lambda update-function-code \
    --function-name my-function \
    --zip-file fileb://function.zip

# Update function configuration
aws lambda update-function-configuration \
    --function-name my-function \
    --runtime python3.9 \
    --handler lambda_function.lambda_handler

# Invoke function
aws lambda invoke \
    --function-name my-function \
    --payload '{"key1":"value1", "key2":"value2"}' \
    output.txt

# Delete function
aws lambda delete-function --function-name my-function
```

### Event Source Mapping
```bash
# Create event source mapping (SQS)
aws lambda create-event-source-mapping \
    --function-name my-function \
    --event-source-arn arn:aws:sqs:us-east-1:account-id:queue-name

# List event source mappings
aws lambda list-event-source-mappings --function-name my-function

# Delete event source mapping
aws lambda delete-event-source-mapping --uuid mapping-uuid
```

## IAM (Identity and Access Management)

### User Management
```bash
# Create user
aws iam create-user --user-name johndoe

# List users
aws iam list-users

# Get user
aws iam get-user --user-name johndoe

# Delete user
aws iam delete-user --user-name johndoe

# Create access key
aws iam create-access-key --user-name johndoe

# List access keys
aws iam list-access-keys --user-name johndoe

# Delete access key
aws iam delete-access-key --user-name johndoe --access-key-id ACCESS_KEY_ID
```

### Role Management
```bash
# Create role
aws iam create-role \
    --role-name MyRole \
    --assume-role-policy-document file://trust-policy.json

# List roles
aws iam list-roles

# Attach policy to role
aws iam attach-role-policy \
    --role-name MyRole \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Detach policy from role
aws iam detach-role-policy \
    --role-name MyRole \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Delete role
aws iam delete-role --role-name MyRole
```

### Policy Management
```bash
# Create policy
aws iam create-policy \
    --policy-name MyPolicy \
    --policy-document file://policy.json

# List policies
aws iam list-policies --scope Local

# Get policy
aws iam get-policy --policy-arn arn:aws:iam::account-id:policy/MyPolicy

# Get policy version
aws iam get-policy-version \
    --policy-arn arn:aws:iam::account-id:policy/MyPolicy \
    --version-id v1

# Delete policy
aws iam delete-policy --policy-arn arn:aws:iam::account-id:policy/MyPolicy
```

## CloudFormation

### Stack Management
```bash
# Create stack
aws cloudformation create-stack \
    --stack-name my-stack \
    --template-body file://template.yaml \
    --parameters file://parameters.json \
    --capabilities CAPABILITY_IAM

# List stacks
aws cloudformation list-stacks

# Describe stack
aws cloudformation describe-stacks --stack-name my-stack

# Update stack
aws cloudformation update-stack \
    --stack-name my-stack \
    --template-body file://template.yaml \
    --parameters file://parameters.json

# Delete stack
aws cloudformation delete-stack --stack-name my-stack

# Get stack events
aws cloudformation describe-stack-events --stack-name my-stack

# Get stack resources
aws cloudformation describe-stack-resources --stack-name my-stack
```

### Template Validation
```bash
# Validate template
aws cloudformation validate-template --template-body file://template.yaml

# Estimate template cost
aws cloudformation estimate-template-cost --template-body file://template.yaml
```

### Basic CloudFormation Template Example
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Simple EC2 instance'

Parameters:
  InstanceType:
    Type: String
    Default: t2.micro
    Description: EC2 instance type

Resources:
  EC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0abcdef1234567890
      InstanceType: !Ref InstanceType
      KeyName: MyKeyPair
      SecurityGroups:
        - !Ref InstanceSecurityGroup

  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Enable SSH access
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0

Outputs:
  InstanceId:
    Description: Instance ID
    Value: !Ref EC2Instance
  PublicDNS:
    Description: Public DNS name
    Value: !GetAtt EC2Instance.PublicDnsName
```

## Best Practices and Security

### General Best Practices
- Use IAM roles instead of hardcoded credentials
- Enable MFA for root and privileged accounts
- Follow principle of least privilege
- Use resource tagging for cost management
- Enable CloudTrail for auditing
- Use VPCs for network isolation
- Enable encryption at rest and in transit

### Security Best Practices
```bash
# Enable MFA for user
aws iam enable-mfa-device \
    --user-name johndoe \
    --serial-number arn:aws:iam::account-id:mfa/johndoe \
    --authentication-code-1 123456 \
    --authentication-code-2 654321

# Create secure bucket policy
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DenyInsecureConnections",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::my-bucket-name/*",
                "arn:aws:s3:::my-bucket-name"
            ],
            "Condition": {
                "Bool": {
                    "aws:SecureTransport": "false"
                }
            }
        }
    ]
}

# Enable S3 bucket encryption
aws s3api put-bucket-encryption \
    --bucket my-bucket-name \
    --server-side-encryption-configuration '{
        "Rules": [
            {
                "ApplyServerSideEncryptionByDefault": {
                    "SSEAlgorithm": "AES256"
                }
            }
        ]
    }'
```

## Integration with Other Tools

### Terraform Integration
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "example" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t2.micro"

  tags = {
    Name = "example-instance"
  }
}
```

### Ansible Integration
```yaml
- name: Create EC2 instance
  amazon.aws.ec2_instance:
    name: "my-instance"
    image_id: ami-0abcdef1234567890
    instance_type: t2.micro
    key_name: MyKeyPair
    security_group: my-sg
    region: us-west-2
    state: present
```

### Docker Integration
```dockerfile
# Use AWS CLI in Docker
FROM amazon/aws-cli:latest
COPY . /workspace
WORKDIR /workspace
RUN aws s3 sync . s3://my-bucket/
```

## Troubleshooting Tips

### Common Issues and Solutions
```bash
# Check AWS credentials
aws sts get-caller-identity

# Debug with verbose output
aws s3 ls --debug

# Check region settings
aws configure get region

# Verify permissions
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::account-id:user/username \
    --action-names s3:GetObject \
    --resource-arns arn:aws:s3:::my-bucket/*

# Check service limits
aws service-quotas get-service-quota \
    --service-code ec2 \
    --quota-code L-1216C47A

# Monitor CloudWatch logs
aws logs describe-log-groups
aws logs get-log-events \
    --log-group-name /aws/lambda/my-function \
    --log-stream-name latest
```

### Error Handling
```bash
# Handle API rate limiting
aws configure set max_attempts 10
aws configure set retry_mode adaptive

# Set custom retry configuration
aws configure set cli_read_timeout 0
aws configure set cli_connect_timeout 60
```

## Common Use Cases and Patterns

### Auto Scaling Group
```bash
# Create launch configuration
aws autoscaling create-launch-configuration \
    --launch-configuration-name my-lc \
    --image-id ami-0abcdef1234567890 \
    --instance-type t2.micro \
    --key-name MyKeyPair \
    --security-groups sg-903004f8

# Create auto scaling group
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name my-asg \
    --launch-configuration-name my-lc \
    --min-size 1 \
    --max-size 3 \
    --desired-capacity 2 \
    --availability-zones us-west-2a us-west-2b
```

### Load Balancer
```bash
# Create application load balancer
aws elbv2 create-load-balancer \
    --name my-alb \
    --subnets subnet-12345 subnet-67890 \
    --security-groups sg-903004f8

# Create target group
aws elbv2 create-target-group \
    --name my-targets \
    --protocol HTTP \
    --port 80 \
    --vpc-id vpc-12345
```

## Official Documentation Links

- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Security Best Practices](https://aws.amazon.com/security/security-learning/)