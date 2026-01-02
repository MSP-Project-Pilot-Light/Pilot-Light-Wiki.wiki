## OIDC 인증 Policy Role
변경이 필요한 부분
- 15행: <REPO_NAME> 사용하는 REPO로 변경
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::626614672806:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:MSP-Project-Pilot-Light/<REPO_NAME>:*"
        }
      }
    }
  ]
}

```