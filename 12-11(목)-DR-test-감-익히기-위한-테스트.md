# Terraform DR 테스트 가이드

> DR 감 익히기 위한 간단한 테스트 가이드입니다.
> Route53 Failover를 통해 Main Region 장애 시 DR Region으로 자동 전환되는 것을 확인합니다.

---

## 📋 테스트 개요

### 목적
- Pilot Light DR 전략의 기본 개념 이해
- Route53 Health Check 및 Failover Routing 실습
- Multi-Region 인프라 구축 경험

### 테스트 구성

| 리전 | 역할 | 구성 요소 |
|------|------|----------|
| **Main Region** | 평시 운영 (Primary) | VPC 1, Public Subnet 1, EC2 1, SG, IGW |
| **DR Region** | 재해 복구 (Secondary) | VPC 1, Public Subnet 1, EC2 1, SG, IGW |

### 도메인
- **테스트 도메인**: `pilotlight-test.click`
- Route53 Hosted Zone에 등록된 도메인 사용

---

## ⚠️ 사전 준비사항

### 1. AWS 자격 증명 (Credentials) 설정

> ⚠️ **이 설정이 없으면 Terraform이 AWS에 접근할 수 없습니다!**

Terraform이 AWS API를 호출하려면 **Access Key**와 **Secret Key**가 필요합니다.

#### 방법 1: AWS CLI 구성 (권장)

```bash
# AWS CLI 설치 후 구성
aws configure
```

입력 항목:
```
AWS Access Key ID [None]: AKIA...본인의_ACCESS_KEY...
AWS Secret Access Key [None]: ...본인의_SECRET_KEY...
Default region name [None]: ap-northeast-2
Default output format [None]: json
```

**설정 확인:**
```bash
# 자격 증명 테스트
aws sts get-caller-identity
```

성공 시 출력 예시:
```json
{
    "UserId": "AIDA...",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-username"
}
```

#### 방법 2: 환경 변수 설정

**Windows (PowerShell):**
```powershell
$env:AWS_ACCESS_KEY_ID="AKIA...본인의_ACCESS_KEY..."
$env:AWS_SECRET_ACCESS_KEY="...본인의_SECRET_KEY..."
$env:AWS_DEFAULT_REGION="ap-northeast-2"
```

**Windows (CMD):**
```cmd
set AWS_ACCESS_KEY_ID=AKIA...본인의_ACCESS_KEY...
set AWS_SECRET_ACCESS_KEY=...본인의_SECRET_KEY...
set AWS_DEFAULT_REGION=ap-northeast-2
```

**Mac/Linux:**
```bash
export AWS_ACCESS_KEY_ID="AKIA...본인의_ACCESS_KEY..."
export AWS_SECRET_ACCESS_KEY="...본인의_SECRET_KEY..."
export AWS_DEFAULT_REGION="ap-northeast-2"
```

**환경 변수 설정 확인:**
```powershell
# PowerShell
$env:AWS_ACCESS_KEY_ID
$env:AWS_SECRET_ACCESS_KEY

# CMD
echo %AWS_ACCESS_KEY_ID%

# Mac/Linux
echo $AWS_ACCESS_KEY_ID
```

#### 방법 3: AWS CLI 프로파일 사용

여러 AWS 계정을 사용하는 경우 프로파일로 관리할 수 있습니다.

```bash
# 프로파일 추가
aws configure --profile kdt-msp2
```

**Terraform에서 프로파일 지정 (main.tf 수정):**
```hcl
provider "aws" {
  region  = "ap-northeast-2"
  profile = "kdt-msp2"  # 프로파일 이름 추가
}
```

또는 환경 변수로 프로파일 지정:
```powershell
# PowerShell
$env:AWS_PROFILE="kdt-msp2"

# Mac/Linux
export AWS_PROFILE="kdt-msp2"
```

#### ❌ 자주 발생하는 오류

**오류 메시지:**
```
Error: The security token included in the request is invalid.
```

**원인 및 해결:**

| 원인 | 해결 방법 |
|------|-----------|
| 자격 증명이 설정되지 않음 | `aws configure` 실행 |
| Access Key가 잘못됨 | IAM에서 새 키 발급 |
| 키가 비활성화됨 | IAM에서 키 활성화 |
| 키가 삭제됨 | IAM에서 새 키 발급 |
| 환경 변수 오타 | 환경 변수 값 재확인 |

**새 Access Key 발급 방법:**
1. AWS 콘솔 → IAM → 사용자
2. 본인 사용자 선택 → **보안 자격 증명** 탭
3. 액세스 키 → **액세스 키 만들기**

---

### 2. 키페어 생성 (리전별 필수!)

> ⚠️ **중요**: 키페어는 **리전별로 생성**해야 합니다!

**Main Region 키페어 생성 (예: ap-northeast-2)**
```bash
aws ec2 create-key-pair \
  --key-name kdt-msp2-main-key \
  --region ap-northeast-2 \
  --query 'KeyMaterial' \
  --output text > kdt-msp2-main-key.pem

chmod 400 kdt-msp2-main-key.pem
```

**DR Region 키페어 생성 (예: ap-southeast-1)**
```bash
aws ec2 create-key-pair \
  --key-name kdt-msp2-dr-key \
  --region ap-southeast-1 \
  --query 'KeyMaterial' \
  --output text > kdt-msp2-dr-key.pem

chmod 400 kdt-msp2-dr-key.pem
```

### 3. Terraform 설치 확인
```bash
terraform version
# >= 1.5.0 필요
```

---

## 📁 파일 구조

### ⚠️ 중요: 폴더 분리 필수!

> **같은 폴더에서 Main/DR 리전을 동시에 apply 하면 안됩니다!**

#### 권장 구조: 리전별 폴더 분리
```
dr-test/
├── main-region/          # Main Region (서울) 전용
│   └── main.tf           # 서울 리전 provider + 서울 키페어만!
└── dr-region/            # DR Region (싱가포르) 전용
    └── main.tf           # 싱가포르 리전 provider + 싱가포르 키페어만!
```

> 💡 **Route53 설정**은 AWS 콘솔에서 수동으로 진행합니다. (더 직관적!)

각 폴더에서 별도로 작업:
```bash
# 1. Main Region 먼저 배포
cd main-region
terraform init
terraform plan
terraform apply

# 2. DR Region 배포
cd ../dr-region
terraform init
terraform plan
terraform apply

# 3. Route53 설정은 AWS 콘솔에서!
```

#### 대안: 별도 인스턴스/VM 사용
AWS CLI를 입력할 인스턴스나 VM을 각각 따로 만들어서 작업해도 됩니다.

---

## 📝 Terraform 코드

### 1️⃣ main-region/main.tf (서울 리전 전용)

```hcl
########################
# Terraform & Provider #
########################

terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-2"  # 서울 리전
}

#####################
# Local Variables   #
#####################

locals {
  # ⚠️ 반드시 본인의 키페어 이름으로 수정하세요!
  # 키페어는 해당 리전(서울)에서 미리 생성해야 합니다!
  key_name = "kdt-msp2-main-key"

  ssh_cidr  = "0.0.0.0/0"
  http_cidr = "0.0.0.0/0"
}

#####################
# AMI (Amazon Linux)
#####################

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}

###########################
# VPC + Subnet + Routing  #
###########################

resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "pilot-main-vpc"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "pilot-main-igw"
  }
}

resource "aws_subnet" "main_public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "ap-northeast-2a"
  map_public_ip_on_launch = true

  tags = {
    Name = "pilot-main-public-subnet"
  }
}

resource "aws_route_table" "main_public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "pilot-main-public-rt"
  }
}

resource "aws_route_table_association" "main_public" {
  subnet_id      = aws_subnet.main_public.id
  route_table_id = aws_route_table.main_public.id
}

###########################
# Security Group          #
###########################

resource "aws_security_group" "main_web_sg" {
  name        = "pilot-main-web-sg"
  description = "Allow HTTP & SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [local.ssh_cidr]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [local.http_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "pilot-main-web-sg"
  }
}

###########################
# EC2 (Nginx)             #
###########################

resource "aws_instance" "main_web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.main_public.id
  vpc_security_group_ids = [aws_security_group.main_web_sg.id]
  key_name               = local.key_name

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y nginx
              systemctl enable nginx
              systemctl start nginx
              echo "Main Region (Seoul) - Nginx" > /usr/share/nginx/html/index.html
              EOF

  tags = {
    Name = "pilot-main-web"
  }
}

#################
# Outputs       #
#################

output "main_web_public_ip" {
  description = "Main Region EC2 Public IP"
  value       = aws_instance.main_web.public_ip
}

output "main_web_public_dns" {
  description = "Main Region EC2 Public DNS"
  value       = aws_instance.main_web.public_dns
}
```

---

### 2️⃣ dr-region/main.tf (싱가포르 리전 전용)

```hcl
########################
# Terraform & Provider #
########################

terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"  # 싱가포르 리전
}

#####################
# Local Variables   #
#####################

locals {
  # ⚠️ 반드시 본인의 키페어 이름으로 수정하세요!
  # 키페어는 해당 리전(싱가포르)에서 미리 생성해야 합니다!
  key_name = "kdt-msp2-dr-key"

  ssh_cidr  = "0.0.0.0/0"
  http_cidr = "0.0.0.0/0"
}

#####################
# AMI (Amazon Linux)
#####################

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "state"
    values = ["available"]
  }
}

###########################
# VPC + Subnet + Routing  #
###########################

resource "aws_vpc" "dr" {
  cidr_block           = "10.1.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "pilot-dr-vpc"
  }
}

resource "aws_internet_gateway" "dr" {
  vpc_id = aws_vpc.dr.id

  tags = {
    Name = "pilot-dr-igw"
  }
}

resource "aws_subnet" "dr_public" {
  vpc_id                  = aws_vpc.dr.id
  cidr_block              = "10.1.1.0/24"
  availability_zone       = "ap-southeast-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "pilot-dr-public-subnet"
  }
}

resource "aws_route_table" "dr_public" {
  vpc_id = aws_vpc.dr.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.dr.id
  }

  tags = {
    Name = "pilot-dr-public-rt"
  }
}

resource "aws_route_table_association" "dr_public" {
  subnet_id      = aws_subnet.dr_public.id
  route_table_id = aws_route_table.dr_public.id
}

###########################
# Security Group          #
###########################

resource "aws_security_group" "dr_web_sg" {
  name        = "pilot-dr-web-sg"
  description = "Allow HTTP & SSH"
  vpc_id      = aws_vpc.dr.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [local.ssh_cidr]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = [local.http_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "pilot-dr-web-sg"
  }
}

###########################
# EC2 (Nginx)             #
###########################

resource "aws_instance" "dr_web" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.dr_public.id
  vpc_security_group_ids = [aws_security_group.dr_web_sg.id]
  key_name               = local.key_name

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y nginx
              systemctl enable nginx
              systemctl start nginx
              echo "DR Region (Singapore) - Nginx" > /usr/share/nginx/html/index.html
              EOF

  tags = {
    Name = "pilot-dr-web"
  }
}

#################
# Outputs       #
#################

output "dr_web_public_ip" {
  description = "DR Region EC2 Public IP"
  value       = aws_instance.dr_web.public_ip
}

output "dr_web_public_dns" {
  description = "DR Region EC2 Public DNS"
  value       = aws_instance.dr_web.public_dns
}
```

---

### 3️⃣ Route53 설정 (AWS 콘솔에서 수동)

> Route53은 AWS 콘솔에서 직접 설정하는 것이 더 직관적입니다.

#### Step 1: Hosted Zone 확인

1. AWS 콘솔 → **Route53** → **호스팅 영역**
2. 도메인(예: `pilotlight-test.click`) 확인
   - 없으면 새로 생성 또는 도메인 구매 필요

#### Step 2: Health Check 생성

**Route53 → 상태 확인 → 상태 확인 생성**

**Main Region Health Check:**
| 항목 | 값 |
|------|-----|
| 이름 | `main-web-healthcheck` |
| 모니터링 대상 | 엔드포인트 |
| IP 주소 | Main EC2 Public IP (예: `52.78.81.115`) |
| 포트 | `80` |
| 경로 | `/` |
| 요청 간격 | 30초 (표준) |
| 실패 임계값 | 3 |

**DR Region Health Check:**
| 항목 | 값 |
|------|-----|
| 이름 | `dr-web-healthcheck` |
| 모니터링 대상 | 엔드포인트 |
| IP 주소 | DR EC2 Public IP (예: `54.169.11.8`) |
| 포트 | `80` |
| 경로 | `/` |
| 요청 간격 | 30초 (표준) |
| 실패 임계값 | 3 |

#### Step 3: Failover DNS 레코드 생성

**Route53 → 호스팅 영역 → 도메인 선택 → 레코드 생성**

**1️⃣ 첫 번째: Main Region (서울) 연결하기**

| 항목 | 값 |
|------|-----|
| 레코드 이름 | (비워두기) → `pilotlight-test.click` 루트 도메인이 됨 |
| 레코드 유형 | A - IPv4 주소 트래픽 라우팅 |
| 값 (Value) | Main EC2 Public IP (예: `52.78.xx.xx`) |
| TTL | **60** 초 |
| 라우팅 정책 | **장애 조치 (Failover)** 👈 핵심! |
| 장애 조치 레코드 유형 | **기본 (Primary)** |
| 상태 확인 (Health Check) | `main-web-healthcheck` 선택 |
| 레코드 ID | `primary` |

**2️⃣ 두 번째: DR Region (싱가포르) 연결하기**

> 위의 레코드 생성 후, **[레코드 생성]** 버튼을 한 번 더 누르세요.

| 항목 | 값 |
|------|-----|
| 레코드 이름 | (비워두기) |
| 레코드 유형 | A - IPv4 주소 트래픽 라우팅 |
| 값 (Value) | DR EC2 Public IP (예: `54.169.xx.xx`) |
| TTL | **60** 초 |
| 라우팅 정책 | **장애 조치 (Failover)** |
| 장애 조치 레코드 유형 | **보조 (Secondary)** |
| 상태 확인 (Health Check) | `dr-web-healthcheck` 선택 |
| 레코드 ID | `secondary` |

**✅ 확인 포인트:**

모두 생성하고 나면:
- 레코드 목록에 **유형: A**인 레코드가 **2개** 보임
- 라우팅 정책에 **FAILOVER**라고 적혀 있어야 함

이제 브라우저에서 `http://pilotlight-test.click` 으로 접속해보세요!

---

## 🧪 테스트 시나리오

### 테스트 1: 정상 상태 확인

**목표**: 도메인 접속 시 Main Region으로 연결되는지 확인

#### 1-1. Health Check 상태 확인

**AWS 콘솔 → Route53 → 상태 확인**

| Health Check | 예상 상태 |
|--------------|-----------|
| main-web-healthcheck | ✅ 정상 |
| dr-web-healthcheck | ✅ 정상 |

> ⏰ Health Check가 "정상"으로 바뀌는 데 1~2분 소요될 수 있습니다.

#### 1-2. 도메인 접속 테스트

```bash
# 브라우저에서 접속
http://pilotlight-test.click

# 또는 curl로 확인
curl http://pilotlight-test.click
```

**예상 결과:**
```
Main Region (Seoul) - Nginx
```

#### 1-3. 각 EC2 직접 접속 확인

```bash
# Main Region 직접 접속
curl http://
# 결과: Main Region (Seoul) - Nginx

# DR Region 직접 접속
curl http://
# 결과: DR Region (Singapore) - Nginx
```

---

### 테스트 2: Failover 테스트 (Main 장애 시뮬레이션)

**목표**: Main Region 장애 시 DR Region으로 자동 전환되는지 확인

#### 2-1. Main EC2 인스턴스 중지

**방법 A: AWS 콘솔에서 중지**
1. AWS 콘솔 → EC2 → 인스턴스
2. `pilot-main-web` 인스턴스 선택
3. **인스턴스 상태 → 인스턴스 중지**

**방법 B: AWS CLI로 중지**
```bash
# Main EC2 인스턴스 ID 확인
aws ec2 describe-instances \
  --region ap-northeast-2 \
  --filters "Name=tag:Name,Values=pilot-main-web" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text

# 인스턴스 중지
aws ec2 stop-instances \
  --region ap-northeast-2 \
  --instance-ids 
```

**방법 C: Nginx 서비스만 중지 (SSH 접속 필요)**
```bash
ssh -i  ec2-user@
sudo systemctl stop nginx
```

#### 2-2. Health Check 상태 변화 확인

**AWS 콘솔 → Route53 → 상태 확인**

| Health Check | 변경 전 | 변경 후 (1~2분 후) |
|--------------|---------|-------------------|
| main-web-healthcheck | ✅ 정상 | ❌ **비정상** |
| dr-web-healthcheck | ✅ 정상 | ✅ 정상 |

> ⏰ Health Check가 "비정상"으로 바뀌는 데 약 **1~2분** 소요됩니다.
> (30초 간격 × 3회 실패 = 최소 90초)

#### 2-3. Failover 확인

```bash
# 도메인 접속
curl http://pilotlight-test.click
```

**예상 결과:**
```
DR Region (Singapore) - Nginx
```

🎉 **Main이 죽었을 때 자동으로 DR로 전환되었습니다!**

#### 2-4. DNS 캐시 문제 시

브라우저에서 계속 Main이 보이면 DNS 캐시 문제입니다.

```bash
# Windows: DNS 캐시 삭제
ipconfig /flushdns

# Mac/Linux: DNS 캐시 삭제
sudo dscacheutil -flushcache  # Mac
sudo systemd-resolve --flush-caches  # Linux

# 또는 새 시크릿/프라이빗 창에서 접속
```

---

### 테스트 3: Failback 테스트 (Main 복구)

**목표**: Main Region 복구 시 다시 Main으로 전환되는지 확인

#### 3-1. Main EC2 인스턴스 시작

**AWS 콘솔에서:**
1. EC2 → 인스턴스 → `pilot-main-web` 선택
2. **인스턴스 상태 → 인스턴스 시작**

**AWS CLI로:**
```bash
aws ec2 start-instances \
  --region ap-northeast-2 \
  --instance-ids 
```

#### 3-2. Health Check 상태 확인

| Health Check | 변경 전 | 변경 후 (1~2분 후) |
|--------------|---------|-------------------|
| main-web-healthcheck | ❌ 비정상 | ✅ **정상** |
| dr-web-healthcheck | ✅ 정상 | ✅ 정상 |

#### 3-3. Failback 확인

```bash
curl http://pilotlight-test.click
```

**예상 결과:**
```
Main Region (Seoul) - Nginx
```

🎉 **Main 복구 후 자동으로 Main으로 다시 전환되었습니다!**

---

## 📊 테스트 결과 정리표

| 시나리오 | Main 상태 | DR 상태 | 도메인 접속 결과 |
|----------|-----------|---------|-----------------|
| 정상 상태 | ✅ 정상 | ✅ 정상 | Main Region (Seoul) |
| Failover | ❌ 비정상 | ✅ 정상 | **DR Region (Singapore)** |
| Failback | ✅ 정상 | ✅ 정상 | Main Region (Seoul) |

---

## 🚀 실행 방법

### Step 1: 폴더 구조 생성

```bash
mkdir -p dr-test/main-region
mkdir -p dr-test/dr-region
```

### Step 2: 각 폴더에 main.tf 파일 생성

위의 코드를 각 폴더에 맞게 복사하여 `main.tf` 파일 생성

### Step 3: 키페어 이름 수정

⚠️ **Apply 전에 반드시 수정해야 할 항목:**

**main-region/main.tf**
```hcl
locals {
  key_name = "본인의-서울-키페어-이름"  # 서울 리전에서 생성한 키페어
}
```

**dr-region/main.tf**
```hcl
locals {
  key_name = "본인의-싱가포르-키페어-이름"  # 싱가포르 리전에서 생성한 키페어
}
```

### Step 4: Main Region 배포

```bash
cd dr-test/main-region
terraform init
terraform plan
terraform apply
```

**출력값 확인 (IP 메모해두세요!):**
```bash
terraform output
# main_web_public_ip = "52.78.xxx.xxx"
```

### Step 5: DR Region 배포

```bash
cd ../dr-region
terraform init
terraform plan
terraform apply
```

**출력값 확인 (IP 메모해두세요!):**
```bash
terraform output
# dr_web_public_ip = "54.169.xxx.xxx"
```

### Step 6: Route53 설정 (AWS 콘솔)

위의 **"3️⃣ Route53 설정 (AWS 콘솔에서 수동)"** 섹션을 참고하여:
1. Health Check 2개 생성 (Main, DR)
2. Failover DNS 레코드 2개 생성 (Primary, Secondary)

### Step 7: 배포 확인

```bash
# 각 EC2 직접 접속 테스트
curl http://
curl http://

# 도메인 접속 테스트 (Route53 설정 후)
curl http://pilotlight-test.click
```

---

## 🧹 정리 (Destroy)

테스트 완료 후 **반드시** 리소스를 정리하세요!

### ⚠️ 삭제 순서 중요!

Route53 (콘솔) → DR Region → Main Region 순서로 삭제해야 합니다.

#### 1. Route53 삭제 (AWS 콘솔)

**레코드 삭제:**
1. Route53 → 호스팅 영역 → 도메인 선택
2. Failover 레코드 2개 삭제 (Primary, Secondary)

**Health Check 삭제:**
1. Route53 → 상태 확인
2. `main-web-healthcheck`, `dr-web-healthcheck` 삭제

#### 2. DR Region 삭제 (Terraform)

```bash
cd dr-test/dr-region
terraform destroy
# yes 입력
```

#### 3. Main Region 삭제 (Terraform)

```bash
cd ../main-region
terraform destroy
# yes 입력
```

### 삭제 확인

```bash
# Main Region 리소스 확인
aws ec2 describe-instances \
  --region ap-northeast-2 \
  --filters "Name=tag:Name,Values=pilot-*"

# DR Region 리소스 확인
aws ec2 describe-instances \
  --region ap-southeast-1 \
  --filters "Name=tag:Name,Values=pilot-*"

# Route53 Health Check 확인
aws route53 list-health-checks
```

---

## 📊 비용 예상

### 테스트 기간 비용 (1일 기준)

| 리소스 | 수량 | 단가 (대략) | 예상 비용 |
|--------|------|------------|----------|
| EC2 t2.micro | 2개 | 약 $0.0116/시간 (서울) | 약 $0.56/일 |
| Route53 Health Check | 2개 | $0.50/월 | 약 $0.03/일 |
| Route53 Hosted Zone | 1개 | $0.50/월 | 약 $0.02/일 |

**예상 총 비용:** 약 $0.6/일

> ⚠️ **주의:** 테스트 후 반드시 `terraform destroy` 실행!

---

## 🔍 트러블슈팅

### 문제 0: terraform plan 시 "security token included in the request is invalid" 오류

**오류 메시지:**
```
Error: Retrieving AWS account details: validating provider credentials: 
retrieving caller identity from STS: operation error STS: GetCallerIdentity, 
api error InvalidClientTokenId: The security token included in the request is invalid.
```

**원인:**
- AWS 자격 증명(Access Key, Secret Key)이 설정되지 않음
- 자격 증명이 잘못되었거나 만료됨

**해결:**
```bash
# 1. 자격 증명 상태 확인
aws sts get-caller-identity

# 2-1. 자격 증명 설정 (AWS CLI)
aws configure

# 2-2. 또는 환경 변수로 설정 (PowerShell)
$env:AWS_ACCESS_KEY_ID="AKIA..."
$env:AWS_SECRET_ACCESS_KEY="..."

# 3. 다시 확인
aws sts get-caller-identity
```

자세한 설정 방법은 위의 **"1. AWS 자격 증명 설정"** 섹션 참고

---

### 문제 1: Health Check가 계속 "비정상"

**원인:**
- Security Group에서 80 포트가 열려있지 않음
- Nginx가 시작되지 않음
- EC2 인스턴스가 실행 중이 아님

**해결:**
```bash
# EC2 상태 확인
aws ec2 describe-instances --region 

# SSH 접속 후 Nginx 상태 확인
ssh -i .pem ec2-user@
sudo systemctl status nginx
```

### 문제 2: Terraform Apply 실패 - 키페어 없음

**원인:** 해당 리전에 키페어가 존재하지 않음

**해결:**
```bash
# 키페어 존재 여부 확인
aws ec2 describe-key-pairs --region ap-northeast-2
aws ec2 describe-key-pairs --region ap-southeast-1

# 없으면 생성
aws ec2 create-key-pair --key-name  --region 
```

### 문제 3: Route53 Zone을 찾을 수 없음

**원인:** 도메인이 Route53에 등록되어 있지 않음

**해결:**
- AWS Console에서 Route53 Hosted Zone 확인
- 도메인 이름이 정확한지 확인

---

## 📝 체크리스트

### 사전 준비
- [ ] AWS 자격 증명 설정 완료 (`aws configure` 또는 환경 변수)
- [ ] `aws sts get-caller-identity` 명령 성공 확인
- [ ] Main Region (서울) 키페어 생성 완료
- [ ] DR Region (싱가포르) 키페어 생성 완료
- [ ] Route53 Hosted Zone 존재 확인 (pilotlight-test.click)
- [ ] 폴더 구조 생성 (main-region, dr-region)

### Terraform Apply
- [ ] main-region/main.tf에 서울 키페어 이름 수정
- [ ] dr-region/main.tf에 싱가포르 키페어 이름 수정
- [ ] main-region 폴더에서 `terraform apply` 완료
- [ ] Main EC2 Public IP 메모: ______________
- [ ] dr-region 폴더에서 `terraform apply` 완료
- [ ] DR EC2 Public IP 메모: ______________

### Route53 설정 (AWS 콘솔)
- [ ] Health Check 생성: main-web-healthcheck
- [ ] Health Check 생성: dr-web-healthcheck
- [ ] Failover 레코드 생성: Primary (Main IP)
- [ ] Failover 레코드 생성: Secondary (DR IP)

### 테스트 1: 정상 상태 확인
- [ ] 두 Health Check 모두 "정상" 상태 확인
- [ ] 도메인 접속 시 "Main Region (Seoul)" 표시 확인
- [ ] Main/DR EC2 직접 접속 확인

### 테스트 2: Failover 테스트
- [ ] Main EC2 인스턴스 중지
- [ ] main-web-healthcheck "비정상" 상태 변경 확인 (1~2분 소요)
- [ ] 도메인 접속 시 "DR Region (Singapore)" 표시 확인
- [ ] 🎉 **Failover 성공!**

### 테스트 3: Failback 테스트
- [ ] Main EC2 인스턴스 시작
- [ ] main-web-healthcheck "정상" 상태 변경 확인 (1~2분 소요)
- [ ] 도메인 접속 시 "Main Region (Seoul)" 표시 확인
- [ ] 🎉 **Failback 성공!**

### 정리 (삭제 순서 중요!)
- [ ] Route53 Failover 레코드 삭제 (콘솔)
- [ ] Route53 Health Check 삭제 (콘솔)
- [ ] dr-region 폴더에서 `terraform destroy`
- [ ] main-region 폴더에서 `terraform destroy`
- [ ] AWS Console에서 리소스 삭제 확인
- [ ] 비용 발생 여부 확인