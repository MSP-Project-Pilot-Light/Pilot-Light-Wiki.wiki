# DR

# DR Strategy

# Pilot Light


# 1) 데이터 동기화 기술 (Data Replication) 
> Pilot Light에서 'Light'는 데이터베이스를 의미합니다. 가장 중요한 부분입니다.
### 핵심 리서치: Primary 리전과 DR 리전 간의 데이터 복제 방식.

RDBMS: AWS RDS Read Replica(Cross-Region) 설정 및 승격(Promote) 시간 테스트.

NoSQL: DynamoDB Global Tables의 복제 지연 시간(Replication Lag) 확인.

Storage: S3 Cross-Region Replication(CRR) 설정 및 옵션(RTC - Replication Time Control) 검토.

# 2) IaC (Infrastructure as Code) 및 자동화 
> 재해 발생 시 꺼져 있던 서버들을 얼마나 빨리, 정확하게 띄우느냐가 관건입니다. 수동 구축은 RTO(복구 목표 시간)를 맞출 수 없습니다.
### 핵심 리서치: Terraform 또는 AWS CloudFormation.

DR 리전의 VPC, Subnet, SG 등 기본 네트워크 구성 코드화.

장애 감지 시 Auto Scaling Group의 Desired Capacity를 0에서 N으로 변경하는 자동화 스크립트 또는 Lambda 함수 로직.

# 3) 이미징 및 배포 전략 (AMI Strategy) 
> 서버가 부팅될 때 패키지를 설치하면 시간이 오래 걸립니다.
### 핵심 리서치: 'Golden Image' (사전 구축된 AMI) 생성 및 관리 파이프라인.

EC2 Image Builder 등을 사용하여 소스 코드가 업데이트될 때마다 양쪽 리전(Primary, DR)에 최신 AMI를 복사해 두는 전략.

# 4) 트래픽 전환 및 헬스 체크 (DNS Failover)
### 핵심 리서치: DNS 기반의 트래픽 제어

AWS Route 53의 Health Check 기능과 Failover Routing Policy 구성 방법.

Active-Passive 구성에서 트래픽이 DR로 넘어가는 시점의 DNS 전파 시간(TTL) 최적화.


# Reference
[AWS Disaster Recovery Book](https://pages.awscloud.com/rs/112-TZM-766/images/AWS_DisasterRecocery_eBook.pdf)