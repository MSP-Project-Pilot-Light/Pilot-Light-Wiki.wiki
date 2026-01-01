최종 수정일: 25-12-28
수정자: 한예빈
# 최소 권한 원칙이란?
# RBAC (IAM Role)


# IAM Policy
# 개별 IAM Policy

## AWS Backup Plan 생성 시 사용
변경이 필요한 부분
- 리전명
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
## AWS Backup Plan 생성 시 필요한 KMS policy
변경이 필요한 부분
- 88행: 사용하는 Secondary Region으로 변경
- 18행, 43행, 58행: 유저명 변경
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