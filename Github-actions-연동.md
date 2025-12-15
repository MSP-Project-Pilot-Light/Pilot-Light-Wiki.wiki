# 실습 2: AWS Pilot Light DR 자동화 (GitHub 연동)

## 📋 개요

**목표:** 싱가포르 EC2 장애 시 Lambda가 GitHub Actions를 트리거하고, GitHub Actions가 OIDC/STS로 AWS에 인증하여 Terraform을 실행

**아키텍처 흐름:**
```
싱가포르 EC2 장애
    ↓
CloudWatch Alarm (ALARM)
    ↓
EventBridge (싱가포르 → 시드니)
    ↓
Lambda ──PAT──→ GitHub API (workflow_dispatch)
    ↓
GitHub Actions ──OIDC──→ AWS STS (임시 자격증명)
    ↓
Terraform Apply
    ↓
시드니 DR-Web EC2 생성
```

**인증 3종 역할:**

| 인증 | 위치 | 역할 |
|------|------|------|
| **PAT** | Lambda → GitHub | workflow_dispatch API 호출 |
| **OIDC** | GitHub → AWS | 비밀키 없이 AWS 신뢰 연결 |
| **STS** | AWS | OIDC 검증 후 임시 자격증명 발급 |

---

## 📁 디렉터리 구조

```
pilot-light-dr/              # 기본 인프라 (실습 1에서 생성)
├── backend.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── monitoring.tf
├── eventbridge.tf
├── lambda.tf                # 수정됨 (GitHub API 호출)
└── lambda/
    └── handler.py           # 수정됨 (GitHub API 호출)

dr-terraform/                # GitHub 리포지토리
├── main.tf                  # DR EC2 생성 코드
└── .github/
    └── workflows/
        └── deploy.yml       # GitHub Actions 워크플로우
```

---

## Step 1: GitHub 리포 생성 및 Terraform 코드 Push

### 1-1. GitHub 리포 생성

- GitHub → New Repository
- 이름: `dr-terraform`
- Visibility: Private 권장

### 1-2. 로컬 폴더 구성

```powershell
mkdir D:\dr-terraform
cd D:\dr-terraform
```

### 1-3. main.tf 생성

```hcl
terraform {
  required_version = ">= 1.0.0"
  
  backend "s3" {
    bucket         = "dr-terraform-state-ssw"
    key            = "dr-infra/terraform.tfstate"
    region         = "ap-southeast-2"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-2"
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "dr_web" {
  ami                         = data.aws_ami.amazon_linux.id
  instance_type               = "t2.micro"
  subnet_id                   = "subnet-xxxxx"          # 실제 값으로 교체
  vpc_security_group_ids      = ["sg-xxxxx"]            # 실제 값으로 교체
  associate_public_ip_address = true

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y httpd
              systemctl start httpd
              systemctl enable httpd
              echo "<h1>DR Web Server - Sydney (Failover)</h1>" > /var/www/html/index.html
              EOF

  tags = {
    Name = "DR-Web"
  }
}

output "dr_web_public_ip" {
  value = aws_instance.dr_web.public_ip
}
```

### 1-4. Git Push

```powershell
cd D:\dr-terraform
git init
git add .
git commit -m "Initial DR Terraform code"
git branch -M main
git remote add origin https://github.com/<본인계정>/dr-terraform.git
git push -u origin main
```

---

## Step 2: AWS OIDC Provider 및 IAM Role 생성

### 2-1. OIDC Provider 생성

```powershell
aws iam create-open-id-connect-provider `
  --url https://token.actions.githubusercontent.com `
  --client-id-list sts.amazonaws.com `
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

### 2-2. Trust Policy 생성

**trust-policy.json**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<계정ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:<본인계정>/dr-terraform:*"
        }
      }
    }
  ]
}
```

### 2-3. IAM Role 생성 및 권한 연결

```powershell
# Role 생성
aws iam create-role `
  --role-name github-actions-dr-role `
  --assume-role-policy-document file://trust-policy.json

# 권한 연결
aws iam attach-role-policy `
  --role-name github-actions-dr-role `
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess

aws iam attach-role-policy `
  --role-name github-actions-dr-role `
  --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

aws iam attach-role-policy `
  --role-name github-actions-dr-role `
  --policy-arn arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess
```

---

## Step 3: GitHub Actions 워크플로우 작성

### 3-1. 워크플로우 폴더 생성

```powershell
mkdir D:\dr-terraform\.github\workflows -Force
```

### 3-2. deploy.yml 생성

**.github/workflows/deploy.yml**

```yaml
name: DR Failover - Terraform Apply

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<계정ID>:role/github-actions-dr-role
          aws-region: ap-southeast-2

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.14.0

      - name: Terraform Init
        run: terraform init

      - name: Terraform Apply
        run: terraform apply -auto-approve
```

### 3-3. Git Push

```powershell
cd D:\dr-terraform
git add .
git commit -m "Add GitHub Actions workflow"
git push
```

---

## Step 4: PAT 생성 및 Secrets Manager 저장

### 4-1. GitHub PAT 생성

1. GitHub → Settings → Developer settings → Personal access tokens → **Tokens (classic)**
2. Generate new token (classic)
3. 권한 체크:
   - `repo` (전체)
   - `workflow`
4. Generate → 토큰 복사

### 4-2. Secrets Manager에 저장

```powershell
aws secretsmanager create-secret `
  --name github-pat-dr `
  --secret-string "<복사한PAT>" `
  --region ap-southeast-2
```

---

## Step 5: Lambda 코드 수정

### lambda/handler.py (GitHub API 호출)

```python
import json
import boto3
import urllib.request
import urllib.error

def handler(event, context):
    print("DR Failover Lambda 시작 - GitHub Actions 트리거")
    
    # 1. Secrets Manager에서 PAT 가져오기
    secrets = boto3.client("secretsmanager", region_name="ap-southeast-2")
    try:
        secret_value = secrets.get_secret_value(SecretId="github-pat-dr")
        github_pat = secret_value["SecretString"]
    except Exception as e:
        print(f"Secrets Manager Error: {e}")
        return {"statusCode": 500, "body": str(e)}
    
    # 2. GitHub Actions workflow_dispatch 호출
    url = "https://api.github.com/repos/<본인계정>/dr-terraform/actions/workflows/deploy.yml/dispatches"
    
    headers = {
        "Accept": "application/vnd.github+json",
        "Authorization": f"Bearer {github_pat}",
        "X-GitHub-Api-Version": "2022-11-28",
        "Content-Type": "application/json"
    }
    
    data = json.dumps({"ref": "main"}).encode("utf-8")
    
    try:
        req = urllib.request.Request(url, data=data, headers=headers, method="POST")
        with urllib.request.urlopen(req) as response:
            print(f"GitHub API Response: {response.status}")
    except urllib.error.HTTPError as e:
        print(f"GitHub API Error: {e.code} - {e.read().decode()}")
        return {"statusCode": 500, "body": f"GitHub API Error: {e.code}"}
    
    return {
        "statusCode": 200,
        "body": "GitHub Actions 트리거 완료"
    }
```

### lambda.tf (수정 - Layer 제거, Secrets Manager 권한 추가)

```hcl
# Lambda 실행 Role
resource "aws_iam_role" "lambda_role" {
  provider = aws.sydney
  name     = "dr-lambda-terraform-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy" "lambda_policy" {
  provider = aws.sydney
  name     = "dr-lambda-terraform-policy"
  role     = aws_iam_role.lambda_role.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogGroup",
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "arn:aws:logs:*:*:*"
      },
      {
        Effect = "Allow"
        Action = [
          "secretsmanager:GetSecretValue"
        ]
        Resource = "arn:aws:secretsmanager:ap-southeast-2:*:secret:github-pat-dr*"
      }
    ]
  })
}

# Lambda Function
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_dir  = "${path.module}/lambda"
  output_path = "${path.module}/lambda.zip"
}

resource "aws_lambda_function" "dr_terraform_runner" {
  provider          = aws.sydney
  filename          = data.archive_file.lambda_zip.output_path
  function_name     = "dr-terraform-runner"
  role              = aws_iam_role.lambda_role.arn
  handler           = "handler.handler"
  source_code_hash  = data.archive_file.lambda_zip.output_base64sha256
  runtime           = "python3.11"
  timeout           = 30
  memory_size       = 128

  environment {
    variables = {
      GITHUB_REPO = "<본인계정>/dr-terraform"
    }
  }
}
```

### 적용

```powershell
cd D:\pilot-light-dr
terraform apply -auto-approve
```

---

## 🚀 실행 명령어 요약

| 경로 | 용도 | 명령어 |
|------|------|--------|
| `D:\pilot-light-dr` | 기본 인프라 배포 | `terraform apply -auto-approve` |
| `D:\dr-terraform` | GitHub 코드 Push | `git push` |

---

## ✅ 통합 테스트

### 사전 확인 (시드니 DR-Web 없는지)

```powershell
aws ec2 describe-instances --filters "Name=tag:Name,Values=DR-Web" "Name=instance-state-name,Values=running" --region ap-southeast-2 --query "Reservations[].Instances[].InstanceId"
```

### 테스트 실행

```powershell
cd D:\pilot-light-dr
aws ec2 stop-instances --instance-ids $(terraform output -raw primary_web_instance_id) --region ap-southeast-1
```

### 검증 체크리스트

| 순서 | 확인 항목 | 방법 |
|------|----------|------|
| 1 | CloudWatch Alarm | 싱가포르 콘솔 → `ALARM` 상태 |
| 2 | Lambda 로그 | `aws logs tail /aws/lambda/dr-terraform-runner --region ap-southeast-2 --since 5m` |
| 3 | GitHub Actions | 리포 → Actions 탭 → 워크플로우 실행됨 ✅ |
| 4 | Terraform Apply | Actions 로그 → 녹색 체크 |
| 5 | DR EC2 생성 | 시드니 콘솔 → EC2 → `DR-Web` Running |

### 최종 확인

```powershell
aws ec2 describe-instances --filters "Name=tag:Name,Values=DR-Web" "Name=instance-state-name,Values=running" --region ap-southeast-2 --query "Reservations[].Instances[].PublicIpAddress" --output text
```

---

## 🧹 정리

```powershell
# 인프라 삭제
cd D:\pilot-light-dr
terraform destroy -auto-approve

# Backend 리소스 삭제
aws s3 rb s3://dr-terraform-state-ssw --force --region ap-southeast-2
aws dynamodb delete-table --table-name terraform-lock --region ap-southeast-2

# Secrets Manager 삭제
aws secretsmanager delete-secret --secret-id github-pat-dr --force-delete-without-recovery --region ap-southeast-2

# IAM Role 삭제
aws iam detach-role-policy --role-name github-actions-dr-role --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
aws iam detach-role-policy --role-name github-actions-dr-role --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess
aws iam detach-role-policy --role-name github-actions-dr-role --policy-arn arn:aws:iam::aws:policy/AmazonDynamoDBFullAccess
aws iam delete-role --role-name github-actions-dr-role
```

---

## 📊 실습 1 vs 실습 2 비교

| 항목 | 실습 1 (S3 기반) | 실습 2 (GitHub 연동) |
|------|------------------|---------------------|
| Terraform 실행 위치 | Lambda 내부 | GitHub Actions |
| 코드 저장소 | S3 | GitHub |
| Lambda Layer | 필요 (Terraform 바이너리) | 불필요 |
| 인증 방식 | IAM Role | PAT + OIDC + STS |
| 장점 | 단순 구조 | 코드 버전 관리, CI/CD 확장 용이 |