최종 수정일: 25-12-28

수정자: 한예빈

*콘솔, API, CLI 모두 사용 가능하지만 AWS Backup을 모니터링 하기에 콘솔이 가장 편하므로 콘솔 기반으로 문서 작성



# 서비스 개요

## AWS Backup이란?

**중앙 집중식 완전 관리형 백업 서비스**

- AWS Backup 서비스만 사용하여 AWS의 (지원되는) 모든 리소스의 백업 정책과 모니터링 설정 가능

- 일관성 있는 규정에 기반하여 애플리케이션 데이터 백업 가능

- AWS Backup이 아니라 리소스 자체적으로 시행하는 백업(e.g. 데이터베이스 스냅샷)은 관리하지 않음

- 콘솔 화면으로 백업 및 로그 확인 가능

=> 즉, AWS Backup 서비스에서 아키텍처의 모든 백업을 설정하여 관리하는 것이 추후 운영 대응에 유리할 것으로 생각됨

=> 다만 AWS Backup은 실시간 동기화를 지원하지 않으므로, 변경이 잦은 DB table(e.g. Reservations table)은 DynamoDB의 PITR(Point-In-Time Recovery)로 백업하여 누락 데이터 최소화 필요 

**정책 기반**

- Backup Plans 기능으로 각각의 리소스에 맞춰서 백업 정책을 통합 및 분리 가능

=> 현재 구성된 DynamoDB table은 시트 간 참조하는 데이터가 존재하기 때문에 분리하여 Backup Plan 설정 시 데이터 정합성이 깨질 우려 존재 -> 세 개의 table을 하나의 Backup Plan으로 통합

=> Backup Plans은 on-demand backup과 backup plan으로 구분되는데, 테스트 단계에서는 on-demand backup 위주로 사용하면 됨 (backup plan 형식으로 사용하고 싶다면 스케줄을 가장 근접한 시간대로 설정하여 정해진 시간마다 백업되는지 확인 필요)

- 백업 스케줄링 자동화

**태그 기반**

- Backup Plans 생성 시 태그에 기반하여 리소스를 분류하고 지정하는 것이 빠른 적용에 유리

**Lifecycle 관리**

- 보존 및 수명 주기 관리 자동화

- 오래되어 미사용하는 백업은 주기적으로 자동 삭제 설정 가능

**Cross-Region 백업**

- DR 아키텍처에서 필수적

**Vault**

- Vault Lock을 걸어서 아무도 삭제 불가능하게 설정할 수 있으며, Lock이 걸린 상태가 이상적

- 중앙 집중식 관리(모든 리소스의 복구 지점Recovery Points을 한곳에서 모니터링 가능)를 위해 하나의 Vault에 EC2 백업 플랜, DynamoDB 백업 플랜 포괄



# 관련 있는 개념

# DynamoDB

1. Global Tables: 여러 리전에 걸쳐 동일한 테이블을 실시간으로 동기화 가능한 복제 방식

    - AWS Backup과 병행 사용 이유: AWS Backup은 정해진 시간에 맞춰 백업을 진행하지만, DynamoDB의 자체 실시간 백업은 밀리초 단위의 데이터 동기화 제공 / DR 상황에서 CloudFront의 엔드포인트 변경 시 즉각 동일한 DB 사용 가능

2. PITR(Point-In-Time Recovery): DynamoDB에서 완전히 관리되며 초당 최대 35일 동안 제공되는 시점 복구(연속 백업) / 데이터의 과거 시점을 보호하여 선택 복구 가능

    - AWS Backup과 병행 사용 이유: DR 상황 시 아키텍처 복구 과정에서 데이터가 잘못 삭제되는 등의 오류가 발생한다면, PITR으로 데이터 복구를 꾀할 수 있음

=> 단, PITR은 최대 35일 간의 시점 복구만 제공하며 Global Tables은 지속적으로 DR Region에도 사용하지 않는 DB를 둬야 하기 때문에 비용이 발생하므로 AWS Backup을 통한 copy 진행으로 비용 절감 및 Pilot-Light 전략에 최적화 가능

3. TTL(Time to Live): 특정 시간이 지나면 데이터가 자동으로 삭제되도록 설정하는 기능

    - 공연 예매 사이트 특성상 ExpiredAt 변수를 사용하고 있기 때문에 활성화 필요 



# AWS Backup 리소스 사용 이유

- 기본적으로 초반 정책을 잘 설정해두면 이후 운영 시에는 로그 확인만 주기적으로 해주면 되는 서비스

- Cross-Region copy를 지원하기 때문에 Primary/Secondary Region의 백업 vault 간 자동 복제 가능

- Backup vault Lock 기능을 통해 데이터 삭제 불가 설정 가능 -> 데이터 불변성 확보

- 사전에 정해진 스케줄대로 백업되어 있는 데이터를 DR 발생 시 불러오기만 하면 되기 때문에 RTO 감소에 도움

- 백업 실패 시 SNS와의 연동 가능

- S3와 EC2 증분 백업 가능



# 아키텍처 배치 구조

![image](https://github.com/user-attachments/assets/d8fb3b56-725d-4786-853d-dca21fc27c2f)

*실제 서비스와 유사한 환경으로 백업 테스트

- Primary: ap-northeast-3(Osaka) / Secondary: eu-west-3(Paris)

- 기본적인 인프라는 콘솔으로 구성, 비용 발생하는 리소스는 테라폼으로 구성

- 태그 정책: Project:test 태그를 활용하여 콘솔로 구성한 인프라의 삭제도 용이하도록 설정



# Method (1): DynamoDB/EC2 AMI Cross-Region 백업

## 구성 프로세스

## Console: 네트워크

### Primary Region

1. VPC

    | Name tag  | han-main-vpc |
    | :-------- | :----------- |
    | IPv4 CIDR | 10.0.0.0/16  |
    | Tags      |              |
    | Name      | han-main-vpc |
    | Project   | test         |

2. Subnet

    | Subnet 1 of 4          |                            |
    | :--------------------- | :------------------------- |
    | Subnet name            | han-main-publicA-subnet    |
    | Availability Zone      | apne3-az3(ap-northeast-3a) |
    | IPv4 subnet CIDR block | 10.0.1.0/24                |
    | Tags                   |                            |
    | Name                   | han-main-publicA-subnet    |
    | Project                | test                       |
    | Subnet 2 of 4          |                            |
    | Subnet name            | han-main-publicB-subnet    |
    | Availability Zone      | apne3-az1(ap-northeast-3b) |
    | IPv4 subnet CIDR block | 10.0.2.0/24                |
    | Tags                   |                            |
    | Name                   | han-main-publicB-subnet    |
    | Project                | test                       |
    | Subnet 3 of 4          |                            |
    | Subnet name            | han-main-privateA-subnet   |
    | Availability Zone      | apne3-az3(ap-northeast-3a) |
    | IPv4 subnet CIDR block | 10.0.16.0/20               |
    | Tags                   |                            |
    | Name                   | han-main-privateA-subnet   |
    | Project                | test                       |
    | Subnet 4 of 4          |                            |
    | Subnet name            | han-main-privateB-subnet   |
    | Availability Zone      | apne3-az1(ap-northeast-3b) |
    | IPv4 subnet CIDR block | 10.0.32.0/20               |
    | Tags                   |                            |
    | Name                   | han-main-privateB-subnet   |
    | Project                | test                       |

3. Route table

    | Name                | han-main-rt-public                               |
    | :------------------ | :----------------------------------------------- |
    | VPC                 | han-main-vpc                                     |
    | Tags                |                                                  |
    | Name                | han-main-rt-public                               |
    | Project             | test                                             |
    | Route settings      |                                                  |
    | Destinations        | 0.0.0.0/0                                        |
    | Target              | han-main-igw                                     |
    | Subnet associations | han-main-publicA-subnet ​han-main-publicB-subnet |

    | Name                | han-main-rt-private                                |
    | :------------------ | :------------------------------------------------- |
    | VPC                 | han-main-vpc                                       |
    | Tags                |                                                    |
    | Name                | han-main-rt-private                                |
    | Project             | test                                               |
    | Route settings      |                                                    |
    | Destinations        | 0.0.0.0/0                                          |
    | Target              | (추후 테라폼으로 NAT GW 추가 예정)                   |
    | Subnet associations | han-main-privateA-subnet ​han-main-privateB-subnet  |

4. Internet Gateway (생성 후 VPC에 attach)

    |  Name tag | han-main-igw |
    | :-------- | :----------- |
    | Tags      |              |
    | Name      | han-main-vpc |
    | Project   | test         |

5. Security Group (Chain of Trust)

    | Security group name | han-main-sg-alb              |
    | :------------------ | :--------------------------- |
    | Description         | for alb                      |
    | VPC                 | han-main-vpc                 |
    | Inbound             | ​HTTP(80) -> 0.0.0.0/0        |
    | Outbound            | ​HTTP(80) -> han-main-sg-ec2  |
    | Tags                |                              |
    | Name                | han-main-vpc                 |
    | Project             | test                         |

    | Security group name | han-main-sg-ec2                                |
    | :------------------ | :--------------------------------------------- |
    | Description         | for ec2                                        |
    | VPC                 | han-main-vpc                                   |
    | Inbound             | ​HTTP(80) -> han-main-sg-alb ​SSH(22) -> My IP   |
    | Outbound            | ALL -> 0.0.0.0/0                               |
    | Tags                |                                                |
    | Name                | han-main-vpc                                   |
    | Project             | test                                           |


### Secondary Region

1. VPC

    | Name tag  | han-dr-vpc  |
    | :-------- | :---------- |
    | IPv4 CIDR | 10.1.0.0/16 |
    | Tags      |             |
    | Name      | han-dr-vpc  |
    | Project   | test        |

2. Subnet

    | Subnet 1 of 4          |                        |
    | :--------------------- | :--------------------- |
    | Subnet name            | han-dr-publicA-subnet  |
    | Availability Zone      | euw3-az1 (eu-west-3a)  |
    | IPv4 subnet CIDR block | 10.1.1.0/24            |
    | Tags                   |                        |
    | Name                   | han-dr-publicA-subnet  |
    | Project                | test                   |
    | Subnet 2 of 4          |                        |
    | Subnet name            | han-dr-publicB-subnet  |
    | Availability Zone      | euw3-az2 (eu-west-3b)  |
    | IPv4 subnet CIDR block | 10.1.2.0/24            |
    | Tags                   |                        |
    | Name                   | han-dr-publicB-subnet  |
    | Project                | test                   |
    | Subnet 3 of 4          |                        |
    | Subnet name            | han-dr-privateA-subnet |
    | Availability Zone      | euw3-az1 (eu-west-3a)  |
    | IPv4 subnet CIDR block | 10.1.16.0/20           |
    | Tags                   |                        |
    | Name                   | han-dr-privateA-subnet |
    | Project                | test                   |
    | Subnet 4 of 4          |                        |
    | Subnet name            | han-dr-privateB-subnet |
    | Availability Zone      | euw3-az2 (eu-west-3b)  |
    | IPv4 subnet CIDR block | 10.1.32.0/20           |
    | Tags                   |                        |
    | Name                   | han-dr-privateB-subnet |
    | Project                | test                   |

3. Route table

    | Name                | han-dr-rt-public                             |
    | :------------------ | :------------------------------------------- |
    | VPC                 | han-dr-vpc                                   |
    | Tags                |                                              |
    | Name                | han-dr-rt-public                             |
    | Project             | test                                         |
    | Route settings      |                                              |
    | Destinations        | 0.0.0.0/0                                    |
    | Target              | han-dr-igw                                   |
    | Subnet associations | han-dr-publicA-subnet ​han-dr-publicB-subnet  |

    | Name                | han-dr-rt-private                              |
    | :------------------ | :--------------------------------------------- |
    | VPC                 | han-dr-vpc                                     |
    | Tags                |                                                |
    | Name                | han-dr-rt-private                              |
    | Project             | test                                           |
    | Route settings      |                                                |
    | Destinations        | 0.0.0.0/0                                      |
    | Target              | (추후 테라폼으로 NAT GW 추가 예정)               |
    | Subnet associations | han-dr-privateA-subnet ​han-dr-privateB-subnet  |

4. Internet Gateway (생성 후 VPC에 attach)

    |  Name tag | han-dr-igw |
    | :-------- | :--------- |
    | Tags      |            |
    | Name      | han-dr-vpc |
    | Project   | test       |

5. Security Group (Chain of Trust)

    | Security group name | han-main-sg-alb              |
    | :------------------ | :--------------------------- |
    | Description         | for alb                      |
    | VPC                 | han-main-vpc                 |
    | Inbound             | ​HTTP(80) -> 0.0.0.0/0        |
    | Outbound            | ​HTTP(80) -> han-main-sg-ec2  |
    | Tags                |                              |
    | Name                | han-main-vpc                 |
    | Project             | test                         |

    | Security group name | han-dr-sg-ec2                                  |
    | :------------------ | :--------------------------------------------- |
    | Description         | for ec2                                        |
    | VPC                 | han-dr-vpc                                     |
    | Inbound             | ​HTTP(80) -> han-main-sg-alb ​SSH(22) -> My IP   |
    | Outbound            | ALL -> 0.0.0.0/0                               |
    | Tags                |                                                |
    | Name                | han-main-vpc                                   |
    | Project             | test                                           |


## Console: AWS Backup

### Global: IAM

DynamoDB와 EC2의 Backup Plan 생성 시 최소 권한 IAM role

| Trusted entity type  | AWS service                            |
| :------------------- | :------------------------------------- |
| Use case             | AWS Backup                             |
| Permissions policies | han-main-backup-least-privilege-policy |
| Role name            | han-backup-executor-role               |

최소 권한 IAM policy (`han-main-backup-least-privilege-policy`)

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BackupCorePermissions",
            "Effect": "Allow",
            "Action": [
                "backup:DescribeBackupVault",
                "backup:CopyIntoBackupVault",
                "backup:CopyFromBackupVault",
                "backup:GetBackupPlan",
                "backup:StartBackupJob",
                "backup:StartCopyJob",
                "backup:ListBackupJobs",
                "backup:GetRecoveryPointRestoreMetadata"
            ],
            "Resource": "*"
        },
        {
            "Sid": "EC2AndEBSBackupPermissions",
            "Effect": "Allow",
            "Action": [
                "ec2:CreateSnapshot",
                "ec2:CreateSnapshots",
                "ec2:DeleteSnapshot",
                "ec2:DescribeSnapshots",
                "ec2:DescribeInstances",
                "ec2:DescribeVolumes",
                "ec2:CreateTags"
            ],
            "Resource": "*"
        },
        {
            "Sid": "DynamoDBBackupPermissions",
            "Effect": "Allow",
            "Action": [
                "dynamodb:CreateBackup",
                "dynamodb:DescribeTable",
                "dynamodb:DescribeBackup",
                "dynamodb:ListBackups",
                "dynamodb:ListTagsOfResource"
            ],
            "Resource": "*"
        },
        {
            "Sid": "TagBasedSelectionPermissions",
            "Effect": "Allow",
            "Action": [
                "tag:GetResources",
                "tag:GetTagKeys",
                "tag:GetTagValues"
            ],
            "Resource": "*"
        },
        {
            "Sid": "KMSUsageInBothRegions",
            "Effect": "Allow",
            "Action": [
                "kms:DescribeKey",
                "kms:GenerateDataKey*",
                "kms:Decrypt",
                "kms:CreateGrant"
            ],
            "Resource": [
                "arn:aws:kms:ap-northeast-3:626614672806:key/*",
                "arn:aws:kms:eu-west-3:626614672806:key/*"
            ]
}
    ]
}
```

AWS Backup의 일부 액션은 리소스 레벨의 권한을 지원하지 않기 때문에, Resource 필드를 *으로 지정해야 작동 가능

대신 Condition절을 추가하여 특정 태그가 붙은 리소스에 대해서만 액션을 허용하도록 범위를 좁힐 수 있음

### Primary Region

1. KMS - Customer managed keys

    생성 이유

    - 보안: 특정 백업의 Action이나 담당자에게만 권한 할당 가능

    - 감사: 모든 사용 기록이 CloudTrail에 상세 기록

    - DR 복제: Cross Region Replication 시 명확한 권한 구성 => Secondary Region에서도 별도의 KMS 키를 구성하고, Primary Region의 Key 정책에 Secondary Region의 IAM Role이 접근할 수 있도록 설계하여 최소 권한 원칙 준수

    Backup 자체에 익숙해진다면 Multi-Region key KMS를 생성하여 Primary/Secondary 모두 적용할 수도 있음

    | Key type            | Symmetric           |
    | :------------------ | :------------------ |
    | Key usage           | Encrypt and decrypt |
    | Advanced options    |                     |
    | Key material origin | KMS                 |
    | Regionality         | Single-Region key   |
    | Add labels          |                     |
    | Alias               | han-main-backup-kms |
    | Tags                |                     |
    | Project             | test                |
    | Key administrators  | hanyebin            |
    | Key users           | hanyebin            |
    | Edit key policy     | (하단 코드문에 삽입) |

    ```json
    {
      "Id": "key-consolepolicy-3",
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "Enable IAM User Permissions",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:root"
          },
          "Action": "kms:*",
          "Resource": "*"
        },
        {
          "Sid": "Allow access for Key Administrators",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:user/hanyebin"
          },
          "Action": [
            "kms:Create*",
            "kms:Describe*",
            "kms:Enable*",
            "kms:List*",
            "kms:Put*",
            "kms:Update*",
            "kms:Revoke*",
            "kms:Disable*",
            "kms:Get*",
            "kms:Delete*",
            "kms:TagResource",
            "kms:UntagResource",
            "kms:ScheduleKeyDeletion",
            "kms:CancelKeyDeletion",
            "kms:RotateKeyOnDemand"
          ],
          "Resource": "*"
        },
        {
          "Sid": "Allow use of the key",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:user/hanyebin"
          },
          "Action": [
            "kms:Encrypt",
            "kms:Decrypt",
            "kms:ReEncrypt*",
            "kms:GenerateDataKey*",
            "kms:DescribeKey"
          ],
          "Resource": "*"
        },
        {
          "Sid": "Allow attachment of persistent resources",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:user/hanyebin"
          },
          "Action": [
            "kms:CreateGrant",
            "kms:ListGrants",
            "kms:RevokeGrant"
          ],
          "Resource": "*",
          "Condition": {
            "Bool": {
              "kms:GrantIsForAWSResource": "true"
            }
          }
        },
        {
          "Sid": "Allow AWS Backup to use the key",
          "Effect": "Allow",
          "Principal": {
            "Service": "backup.amazonaws.com"
          },
          "Action": [
            "kms:Decrypt",
            "kms:GenerateDataKey*",
            "kms:CreateGrant",
            "kms:ListGrants",
            "kms:DescribeKey"
          ],
          "Resource": "*",
          "Condition": {
            "StringEquals": {
              "kms:ViaService": "backup.eu-west-3.amazonaws.com"
            }
          }
        },
        {
          "Sid": "Allow cross-region replication permissions",
          "Effect": "Allow",
          "Principal": {
            "Service": "backup.amazonaws.com"
          },
          "Action": [
            "kms:CreateGrant",
            "kms:DescribeKey",
            "kms:Decrypt",
            "kms:GenerateDataKey*"
          ],
          "Resource": "*"
        }
      ]
    }
    ```

    - 활용 시 88행을 사용하는 Secondary Region명으로 변경, 18/43/58행의 유저명 변경 필요

2. AWS Backup - Vaults

    | Vault name     | han-main-vault      |
    | :------------- | :------------------ |
    | Vault type     | Backup vault        |
    | Encryption key | han-main-backup-kms |
    | Vault tags     |                     |
    | Project        | test                |

3. AWS Backup Plan

    | Backup plan options      | Build a new plan                                 |
    | :----------------------- | :----------------------------------------------- |
    | Backup plan name         | han-main-bkplan                                  |
    | Tags                     |                                                  |
    | Project                  | test                                             |
    | Backup rule name         | han-main-bkrule                                  |
    | Backup vault             | han-main-vault                                   |
    | Backup frequency         | (빠른 테스트를 위해) Hourly                       |
    | Backup window            |                                                  |
    | Start time               | (생성 시간 기준 가장 빠른 정각)                    |
    | Start within             | 1 hour                                           |
    | Complete within          | 2 hours                                          |
    | Point-in-time recovery   | enable                                           |
    | Lifecycle                |                                                  |
    | Total retention period   | 1 Days                                           |
    | Copy to destination      |                                                  |
    | Region                   | Paris                                            |
    | Destination vault        | han-dr-vault                                     |
    | Lifecycle                | Use the same settings from backup rule           |
    | Tags                     |                                                  |
    | Project                  | test                                             |
    | Advanced backup settings |                                                  |
    | S3 backup settings       | all enable                                       |

    **Assign Resource**

    | Resource assignment name       | han-main-bkresource                                                                           |
    | :----------------------------- | :-------------------------------------------------------------------------------------------- |
    | IAM role                       | Choose an IAM role                                                                            |
    | Role name                      | han-backup-executor-role                                                                      |
    | Define resource selection      | Include specific resource types                                                               |
    | Select specific resource types | DynamoDB - han-main-performances, han-main-reservations, han-main-venues ​EC2 - All instances  |
    | Refine selection using tags    | Project / Equals / test                                                                       |

4. DynamoDB

    프로젝트 환경과 유사하게 총 3개의 데이터베이스 생성

    ![image](https://github.com/user-attachments/assets/92ceaf14-047f-4f1b-90ee-45f97de3facc)


### Secondary Region

1. KMS - Customer managed keys

    | Key type            | Symmetric           |
    | :------------------ | :------------------ |
    | Key usage           | Encrypt and decrypt |
    | Advanced options    |                     |
    | Key material origin | KMS                 |
    | Regionality         | Single-Region key   |
    | Add labels          |                     |
    | Alias               | han-dr-backup-kms   |
    | Tags                |                     |
    | Project             | test                |
    | Key administrators  | hanyebin            |
    | Key users           | hanyebin            |
    | Edit key policy     | (하단 코드문에 삽입) |

    ```json
    {
      "Id": "key-consolepolicy-3",
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "Enable IAM User Permissions",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:root"
          },
          "Action": "kms:*",
          "Resource": "*"
        },
        {
          "Sid": "Allow access for Key Administrators",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:user/hanyebin"
          },
          "Action": [
            "kms:Create*",
            "kms:Describe*",
            "kms:Enable*",
            "kms:List*",
            "kms:Put*",
            "kms:Update*",
            "kms:Revoke*",
            "kms:Disable*",
            "kms:Get*",
            "kms:Delete*",
            "kms:TagResource",
            "kms:UntagResource",
            "kms:ScheduleKeyDeletion",
            "kms:CancelKeyDeletion",
            "kms:RotateKeyOnDemand"
          ],
          "Resource": "*"
        },
        {
          "Sid": "Allow use of the key",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:user/hanyebin"
          },
          "Action": [
            "kms:Encrypt",
            "kms:Decrypt",
            "kms:ReEncrypt*",
            "kms:GenerateDataKey*",
            "kms:DescribeKey"
          ],
          "Resource": "*"
        },
        {
          "Sid": "Allow attachment of persistent resources",
          "Effect": "Allow",
          "Principal": {
            "AWS": "arn:aws:iam::626614672806:user/hanyebin"
          },
          "Action": [
            "kms:CreateGrant",
            "kms:ListGrants",
            "kms:RevokeGrant"
          ],
          "Resource": "*",
          "Condition": {
            "Bool": {
              "kms:GrantIsForAWSResource": "true"
            }
          }
        },
        {
          "Sid": "Allow AWS Backup to use the key",
          "Effect": "Allow",
          "Principal": {
            "Service": "backup.amazonaws.com"
          },
          "Action": [
            "kms:Decrypt",
            "kms:GenerateDataKey*",
            "kms:CreateGrant",
            "kms:ListGrants",
            "kms:DescribeKey"
          ],
          "Resource": "*",
          "Condition": {
            "StringEquals": {
              "kms:ViaService": "backup.ap-northeast-3.amazonaws.com"
            }
          }
        },
        {
          "Sid": "Allow cross-region replication permissions",
          "Effect": "Allow",
          "Principal": {
            "Service": "backup.amazonaws.com"
          },
          "Action": [
            "kms:CreateGrant",
            "kms:DescribeKey",
            "kms:Decrypt",
            "kms:GenerateDataKey*"
          ],
          "Resource": "*"
        }
      ]
    }
    ```

2. AWS Backup - Vaults

    | Vault name     | han-dr-vault      |
    | :------------- | :---------------- |
    | Vault type     | Backup vault      |
    | Encryption key | han-dr-backup-kms |
    | Vault tags     |                   |
    | Project        | test              |

3. DynamoDB

    AWS Backup Plan에 리소스로 등록해두면 Secondary 리전에 자동으로 테이블 복제 완료됨

    추가 작업: Secondary Region의 DynamoDB 테이블에도 수동으로 PITR 켜둘 것



## Terraform: 컴퓨팅

1. 비용이 발생하는 리소스를 테라폼으로 배포

    [Backup Test 목적 main.tf](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/4fa8734f-093f-40aa-9372-2c4a8cb1a327)

    ```bash
    terraform init
    terraform apply
    # Plan: 14 to add, 0 to change, 0 to destroy.
    ```

2. ALB DNS 주소로 접속하여 화면 확인

    ![image](https://github.com/user-attachments/assets/5978b38a-1515-49aa-8011-289c2be2f6d8)

## 백업 진행

1. 위의 웹사이트에서 PK input으로 텍스트 입력 시 Primary/Secondary Region의 DynamoDB에 실시간 연동되는 모습 확인 가능

    Primary Region

    ![image](https://github.com/user-attachments/assets/44b5f168-38d5-42ae-9452-e34b6e8bae41)

    Secondary Region

    ![image](https://github.com/user-attachments/assets/f0704c5f-3804-4c20-8ae8-139485159d37)

2. EC2 Backup - 동작 중인 웹 서버 EC2를 백업하여 Secondary Region으로 복제

    1. AWS Backup - Create on-demand backup

        | Resource type          | EC2                |
        | :--------------------- | :----------------- |
        | Instance ID            | (복제하고자 하는 인스턴스 선택) |
        | Backup window          | Create backup now  |
        | Total retention period | 1 Days             |
        | Backup vault           | han-main-vault     |
        | IAM role               | Default role       |
        | Tags                   |                    |
        | Project                | test               |

        ![image](https://github.com/user-attachments/assets/210df988-db18-4708-ac51-bd984c8a359e)

    2. Backup jobs가 Completed 된 것을 확인한 후, Primary Region의 Vault에 접속하여 Recovery points 확인

        ![image](https://github.com/user-attachments/assets/2de54126-7c12-48a2-8939-09ae823535ea)

    3. 단일 point를 선택한 후 Actions - Copy 클릭

    4. Copy configuration

        | Region                 | eu-west-3            |
        | :--------------------- | :------------------- |
        | Destination vault      | han-dr-vault         |
        | Total retention period | (테스트 용도기 때문에) 1 Days |
        | IAM role               | Default role         |

        ![image](https://github.com/user-attachments/assets/1a451a5b-aef0-402e-bf00-956ee084a9f6)

    5. Copy jobs가 Completed 된 것을 확인한 후, Secondary Region의 EC2에 접속해서 AMI가 복제된 것을 확인

        ![image](https://github.com/user-attachments/assets/70a4a0f5-7ffa-4c28-8652-f99646dcba1c)

        ![image](https://github.com/user-attachments/assets/f5e94e8b-debe-4260-822d-62329ff495f6)


## 자원 정리

1. terraform destroy

2. KMS key disable

3. DynamoDB PITR Turn off




# 마무리

## 확장 가능성

1. S3 버킷

2. Kinesis Data Firehose와 Athena를 연결하여 실시간 WAF 액세스 로그와 ALB 로그 백업

3. CloudWatch 이벤트와 지표

4. 백업 실패 시 SNS를 거쳐 알림 전송



## 비용 추산

DynamoDB는 Table의 크기에 따라 비용이 달라지는 경우가 많아서 DB 구성을 최종화 한 뒤에 비용 추산 필요



# Reference

[Managing Cross-region Copies of Backups With AWS Backup](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/74923c6d-2241-4a48-a5ee-377343b231f4)

[DynamoDB에 대한 백업 및 복원 - Amazon DynamoDB](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/86b6c3ac-1046-4cb4-9e4f-2dee3b68f2a2)

[AWS Backup란 무엇인가요? - AWS Backup](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/c329ea62-fd3e-4435-8575-50e6140d9d76)

[AWS Backup 기능 가용성 - AWS Backup](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/c8a91f2d-ca36-495e-b0d9-ab5ccb343ba1)