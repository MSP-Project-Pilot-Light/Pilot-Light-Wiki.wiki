최종 수정일: 26-01-06

수정자: 한예빈



# 서비스 개요

## AWS WAF&Shield란?

|  | WAF | Shield Standard | Shield Advanced | Firewall Manager |
| :--- | :--- | :--- | :--- | :--- |
| 역할 | 웹 애플리케이션 방화벽 | WAF web access control list를 사용하여 DDoS 공격 최소화 | Shield Standard보다 추가 보호 | 계정과 리소스 전체에서 보안 관리 및 정비 작업 간소화 |
| 기능 | - 최종 사용자가 애플리케이션에 보내는 웹 요청을 모니터​링, 이에 기반한 액세스 제어 ​<br> - SQL Injection 방어 ​<br> ​- cross-site scripting | - ​무료 ​<br> ​- AWS 리소스의 L3, L4, L7에서 DDoS 공격에 대한 보호 | - 추가 요금 발생 ​<br> ​- L7의 DDoS 자동 완화 ​<br> ​- 고급 이벤트 가시​성 ​​<br> - Shield 대응팀(SRT)의 전담 지원                                                                       | - 보호 기능을 한 번만 설정하면 새로운 리소스가 추가될 때에도 계정 및 리소스 전반에 걸쳐 WAF와 Shield와 같은 보호 장치 관리 |
| 적용 가능한 서비스 | - CloudFront distribution ​​<br> - API Gateway REST API ​<br> ​- ALB ​<br> ​- Cognito user pool | - WAF 등의 서비스에 추가 비용 없이 자동으로 포함 | - EC2 instance ​<br> ​- ELB ​​<br> - CloudFront distribution ​​<br> - Route53 Hosted zone ​<br> ​- Global Accelerator ​​<br> => 방문객이 많은 웹사이트 소유, 빈번히 DDoS 공격이 예상되는 경우 구입을 추천 | - WAF ​​<br> - Shield Advanced ​​<br> - VPC SG, network ACL ​<br> ​- Network Firewall ​<br> ​- Route53 Resolver DNS firewall |

API, SDK, CLI 등에서 관리도 가능하므로 필요 시 다음의 문서 확인: [AWS WAF API Reference](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/08be48d3-b7f7-41d1-b84b-85564a91fcec)



## 리소스 선택 이유

WAF와 Shield의 경우, 클라이언트(멘토님)의 요구사항 중 DDoS 방어에 최적화되어 있는 솔루션이므로 필수적

Shield 서비스는 Standard와 Advanced로 구분 가능: 현재 프로젝트 구성상 Shield Advanced까지 사용하는 것은 오버스펙이라고 생각되나, 추후 트래픽이 증가한다면 Advanced로 전환 고려 가능

Advanced와 Standard 차이 확인([https://youtu.be/4WhNMbgxKUk?si=4goR-OkjiwoY99de](https://youtu.be/4WhNMbgxKUk?si=4goR-OkjiwoY99de))

필요 시 Advanced로의 전환 과정 자체는 간단하며 별도 인프라 교체 및 서비스 가동 중단 없음

단, Advanced는 1년 단위 약정으로 구독해야 사용 가능한 서비스(+월 $3,000 고정 비용 및 데이터 전송량에 따른 추가 비용 발생)이기 때문에 비용 면에서의 고려 필요

Firewall Manager를 활용하여 DR 상황에서 리전 간 WAF 동일 적용이 가능하나, 현재 프로젝트 계정으로는 AWS Organizations 접속이 불가능하며 더욱이 CloudFront와 테라폼 IaC를 사용하기 때문에 대체 가능



## 아키텍처 배치 구조
![image](https://github.com/user-attachments/assets/9d564c6a-a75f-4316-a29e-870833084e17)

- 워크플로우: Shield standard와 WAF의 결합으로 엣지 계층 보안 구성 -> CloudFront에 연결하여 모든 트래픽을 필터링(이를 위해 CloudFront와 연결되는 ALB의 SG 구성 시 CloudFront를 통해서 들어오는 트래픽만 허용하도록 설정하여 보안 강화 가능)

- WAF의 버지니아 리전 배치 이유: CloudFront가 글로벌 서비스이기 때문에 WAF를 CloudFront에 연결하기 위해서는 버지니아 리전의 엔드포인트를 통해서만 관리 가능 

- WAF의 CloudFront 연결 이유: 만약 CloudFront가 아니라 ALB에 연결할 시 리전마다 WAF 보호 팩을 생성해야 하지만 CloudFront에 연결한다면 버지니아 리전에 위치하는 하나의 WAF로 관리 가능

    - WAF는 Global Accelator를 지원하지 않기 때문에 CloudFront를 사용해야 하는 당위성 확보

    - 보안 강화가 필요하다면 리전별 WAF를 생성하여 각 ALB에 추가적으로 연결할 수도 있음




### WAF 구성 요소

- protection packs (web ACLs): 웹 요청 검사 기준을 정의하는 규칙이 포함된 rule group 및 작업을 포괄하여 보호 팩을 생성 

- rule group: 보호 팩을 생성할 때 규칙을 직접 정의하거나 rule group을 재사용하여 정의 가능




# 구성 프로세스

### CloudFront) Distribution

1. Choose a plan 단계에서 Pay-as-you-go 선택

    - Free 플랜을 선택할 수 있는 CloudFront 개수 제한이 있으며, 구독제 플랜이기 때문에 한 달이 지나야 삭제 가능

2. Get started 단계에서 Distribution options 입력

    | Distribution name | (임의의 이름) |
    | :----- | :-------- |
    | Distribution type | Single website or app |
    | Domain            | pilotlight-test.click |
    | Add a subdomain   | www |

3. Specify origin 설정

    | Origin type                   | Elastic Load Balancer                                         |
    | :---------------------------- | :------------------------------------------------------------ |
    | Elastic Load Balancing origin | (Browse load balancers - Region: Seoul - 프로젝트에서 사용 중인 ALB 선택) |
    | Customize origin settings     |                                                               |
    | Protocol                      | HTTP only                                                     |
    | Customize cache settins       |                                                               |
    | Viewer protocol policy        | HTTP and HTTPS                                                |

4. EC2) ALB Security groups의 인바운드 설정 변경

    | Type | HTTP (80) |
    | :----- | :-------- |
    | Source | cloudfront.origin-facing |

5. Enable security - Do not enable security protections 선택

    - 하단에서 WAF 생성 후 부착 필요

6. Create distribution


### CloudFront) Origins + Behaviors + Error Pages

1. Create origin 클릭

    | Origin domain       | (DR Region ALB) |
    | :------------------ | :-------------- |
    | Name                | (임의 지정)         |
    | Additional settings |                 |
    | Connection attempts | 1               |
    | Connection timeout  | 5               |
    | Response timeout    | 30              |
    | Keep-alive timeout  | 60              |

2. Create origin group

    | Origins           | (Add를 클릭하여 Main Region과 DR Region의 ALB 모두 선택) ​*이때, Main Region의 ALB 먼저 선택해야 Main을 Primary로 지정 가능 |
    | :---------------- | :------------------------------------------------------------------------------------------------ |
    | Name              | (임의 지정)                                                                                           |
    | Failover criteria | 500, 502, 503, 504 체크                                                                             |

3. [점검] 각 리전의 ALB Idle Timeout 시간 체크

    유휴 제한 시간이 CloudFront의 Response Timeout보다 같거나 길어야 하므로 30초 이상인지 확인 필요

4. 실제 트래픽이 origin group을 사용하도록 Behavior 설정 수정

    Default 경로 Edit

    | Origin and origin groups       | (위에서 생성한 origin group으로 지정)                       |
    | :----------------------------- | :------------------------------------------------ |
    | Compress objects automatically | Yes                                               |
    | Viewer protocol policy         | Redirect HTTP to HTTPS                            |
    | Allowed HTTP methods           | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE      |
    | Cache policy                   | CachingDisabled                                   |
    | Additional settings            |                                                   |
    | Enable real-time logs          | No  ​*실시간 로그 확인을 하면 좋겠지만, Logs 붙이려면 Kinesis 연결 필요 |

5. Error Pages 탭 - Create error page response

    | HTTP error code            | 502: Bad Gateway |
    | :------------------------- | :--------------- |
    | Error caching minimum TTL  | 0                |
    | Customize error reponse    | No               |



### WAF) Protection packs (web ACLs)

1. AWS Console -> WAF & Shield 검색하여 접속

2. 좌측 사이드바의 Protection packs (web ACLs) 클릭

    ![image](https://github.com/user-attachments/assets/dfe260f0-2a30-4825-8b41-344f140f6465)

3. 하단의 주황색 버튼 Create protection pack (web ACL) 클릭

4. Tell us about your app 설정

    ![image](https://github.com/user-attachments/assets/cc4d41ff-2922-4943-8a09-e96286fbdf4b)

    1. App category로 `E-commerce & transaction platforms`, `API & intergration services` 선택

    2. App focus는 Both API and web 선택

    해당 설정은 우리가 운영하는 서비스에 관한 정보 기반하여 규칙을 구성하기 위해 필요

    **카테고리 설정 이유**

    - E-commerce & transaction platforms

        - 티켓 예매 사이트라는 특성 상 결제 프로세스, 티켓 구매 트랜잭션을 보호해야 함

        - 특히 예매 상황에서 발생하는 매크로와 Bot을 통한 부정 예매(Scalping) 차단을 위한 Bot Control 및 계정 탈취 방지(ATP) 규칙을 포함하기 위해 선택

    - API & integration services

        - AI 챗봇 서비스가 API 통신에 기반하여 작동하기 때문에 선택

        - 챗봇 API 엔드포인트를 비정상적으로 호출하거나 Injection 공격이 들어오는 상황을 방어하며 백엔드 로직 보호 최적화 목적

    **focus 설정 이유**

    애플리케이션이 무엇을 전용으로 하는지에 따라 선택이 달라지는데, 우리 서비스는 챗봇을 포함하고 있기 때문에 API와 web 유형의 트래픽을 모두 처리해야 함

5. Select resources to protect 설정

    1. Add resources - Add CloudFront or Amplify resources 클릭

        ![image](https://github.com/user-attachments/assets/d623383f-b1fb-4705-9bf9-097749ab1b33)

    2. Resources에서 보호하길 원하는 리소스 선택 (CloudFront 혹은 ALB에 연결)

        ![image](https://github.com/user-attachments/assets/4ba90072-e54c-4978-b42b-03add00d07c5)

6. Choose initial protections 설정

    1. 비용 및 서비스 최적화를 위해 Build your own pack from all of the protections AWS WAF offers 클릭

        ![image](https://github.com/user-attachments/assets/8a9f31e6-21bd-4a64-9da3-30fd44b97357)

    2. Add rule 클릭 후 AWS-managed rule group 클릭

        ![image](https://github.com/user-attachments/assets/5846dfdd-a786-43a8-879f-ec4d97562112)

        ![image](https://github.com/user-attachments/assets/6a349879-b45e-4426-820f-2fd8c39c8d5a)

        1. Amazon IP reputation list 활성화: AWSManagedIPDDoSList를 Block으로 변경

            ![image](https://github.com/user-attachments/assets/04e88ec3-0858-4951-98f6-4ac34d944783)

        2. Bot Control 활성화: Inspection level을 Common으로 설정 / CategorySearchEngine과 CategorySocialMedia를 Count로 설정

            - 티켓 예매, 결제 등 고가치 거래를 노리는 지능형 봇을 탐지하고자 Targeted Bot Control으로 설정하는 것이 이상적이지만, 고비용이므로 프로젝트 환경에서는 Common으로 설정 (추후 실제 운영 시 Targeted로 업그레이드 가능)

            - CategorySearchEngine, CategorySocialMedia의 Count 설정: 전자는 애플리케이션을 포털 사이트의 검색 결과에 포함시키는 검색 엔진 봇, 후자는 SNS에서 링크 공유할 때 미리보기 이미지를 생성하는 봇이기 때문에 차단하면 안 됨

        3. Account Takeover Prevention 활성화: Login path와 Field names를 우리 서비스에 맞춰 설정 / AttributeCompromisedCredentials를 Count로 변경

            - AttributeCompromisedCredentials의 Count 설정: 이미 유출된 적 있는 비밀번호의 사용자를 차단하는 규칙이지만 실제 사용자일 수도 있으므로, count만 해둔 뒤 비밀번호 변경을 안내하는 것이 사용자 편의성 면에서 유리

            - ATP는 브라우저 행동 분석을 연동하기 때문에 완벽한 보호기능을 위해 애플리케이션 소스 코드에 WAF SDK 삽입 필요

        4. Core rule set 활성화: SizeRestrictions_BODY와 GenericLFI_BODY를 Count로 변경 / Inspection을 Match statement로 변경한 후 아래 이미지와 같이 설정하고 String to match에 챗봇 API 경로 입력(e.g. /api/v1/chatbot)

            ![image](https://github.com/user-attachments/assets/373f49b5-2487-4754-8194-240f2ebd2497)

            - 두 가지 설정 모두 우리 서비스의 AI 챗봇까지 차단하지 않게끔 하기 위한 설정

    3. Add rule 클릭 후 Custom rule group 설정

        1. JSON 파일 복붙 (공연 예매 오픈 직후 급증하는 트래픽을 DDoS로 오인하지 않게끔 하기 위한 규칙)

            ```json
            {
              "Name": "Ticketing-Burst-Protection",
              "Priority": 5,
              "Statement": {
                "RateBasedStatement": {
                  "Limit": 3000,
                  "AggregateKeyType": "IP",
                  "ScopeDownStatement": {
                    "ByteMatchStatement": {
                      "FieldToMatch": {
                        "UriPath": {}
                      },
                      "PositionalConstraint": "STARTS_WITH",
                      "SearchString": "/api/v1/reservations",
                      "TextTransformations": [
                        {
                          "Type": "NONE",
                          "Priority": 0
                        }
                      ]
                    }
                  }
                }
              },
              "Action": {
                "Block": {}
              },
              "VisibilityConfig": {
                "SampledRequestsEnabled": true,
                "CloudWatchMetricsEnabled": true,
                "MetricName": "TicketingBurstRateLimit"
              }
            }
            ```

    4. 위에서 설정한 순서대로 따라오면 Edit rule order는 조정할 필요 없음

        ![image](https://github.com/user-attachments/assets/f7b527b0-e4ec-4ec3-ae5f-d77aff63d826)

    5. Name은 간단히 test-webACL로 설정

    6. Logging destination type은 Amazon CloudWatch Logs로 설정


최종 JSON 파일
```json
{
    "ARN": "arn:aws:wafv2:us-east-1:626614672806:global/webacl/test-webACL/9af455f5-9870-4d69-bf13-76ea8f947560",
    "ApplicationConfig": {
        "Attributes": [
            {
                "Name": "ApplicationCategory",
                "Values": [
                    "eCommerceAndTransaction",
                    "apiAndIntegration"
                ]
            },
            {
                "Name": "TrafficSource",
                "Values": [
                    "api",
                    "web"
                ]
            },
            {
                "Name": "ProtectionsName",
                "Values": [
                    "BYO"
                ]
            }
        ]
    },
    "Capacity": 831,
    "DefaultAction": {
        "Allow": {}
    },
    "Description": "",
    "Id": "9af455f5-9870-4d69-bf13-76ea8f947560",
    "LabelNamespace": "awswaf:626614672806:webacl:test-webACL:",
    "ManagedByFirewallManager": false,
    "Name": "test-webACL",
    "OnSourceDDoSProtectionConfig": {
        "ALBLowReputationMode": "ACTIVE_UNDER_DDOS"
    },
    "RetrofittedByFirewallManager": false,
    "Rules": [
        {
            "Name": "AWS-AWSManagedRulesAmazonIpReputationList",
            "OverrideAction": {
                "None": {}
            },
            "Priority": 0,
            "Statement": {
                "ManagedRuleGroupStatement": {
                    "Name": "AWSManagedRulesAmazonIpReputationList",
                    "RuleActionOverrides": [
                        {
                            "ActionToUse": {
                                "Block": {}
                            },
                            "Name": "AWSManagedIPDDoSList"
                        }
                    ],
                    "VendorName": "AWS"
                }
            },
            "VisibilityConfig": {
                "CloudWatchMetricsEnabled": true,
                "MetricName": "AWS-AWSManagedRulesAmazonIpReputationList",
                "SampledRequestsEnabled": true
            }
        },
        {
            "Name": "AWS-AWSManagedRulesBotControlRuleSet",
            "OverrideAction": {
                "None": {}
            },
            "Priority": 1,
            "Statement": {
                "ManagedRuleGroupStatement": {
                    "ManagedRuleGroupConfigs": [
                        {
                            "AWSManagedRulesBotControlRuleSet": {
                                "EnableMachineLearning": true,
                                "InspectionLevel": "TARGETED"
                            }
                        }
                    ],
                    "Name": "AWSManagedRulesBotControlRuleSet",
                    "RuleActionOverrides": [
                        {
                            "ActionToUse": {
                                "Count": {}
                            },
                            "Name": "CategorySearchEngine"
                        },
                        {
                            "ActionToUse": {
                                "Count": {}
                            },
                            "Name": "CategorySocialMedia"
                        }
                    ],
                    "VendorName": "AWS"
                }
            },
            "VisibilityConfig": {
                "CloudWatchMetricsEnabled": true,
                "MetricName": "AWS-AWSManagedRulesBotControlRuleSet",
                "SampledRequestsEnabled": true
            }
        },
        {
            "Name": "AWS-AWSManagedRulesATPRuleSet",
            "OverrideAction": {
                "None": {}
            },
            "Priority": 2,
            "Statement": {
                "ManagedRuleGroupStatement": {
                    "ManagedRuleGroupConfigs": [
                        {
                            "AWSManagedRulesATPRuleSet": {
                                "EnableRegexInPath": false,
                                "LoginPath": "/login",
                                "RequestInspection": {
                                    "PasswordField": {
                                        "Identifier": "/form/password"
                                    },
                                    "PayloadType": "JSON",
                                    "UsernameField": {
                                        "Identifier": "/form/username"
                                    }
                                }
                            }
                        }
                    ],
                    "Name": "AWSManagedRulesATPRuleSet",
                    "RuleActionOverrides": [
                        {
                            "ActionToUse": {
                                "Count": {}
                            },
                            "Name": "AttributeCompromisedCredentials"
                        }
                    ],
                    "VendorName": "AWS"
                }
            },
            "VisibilityConfig": {
                "CloudWatchMetricsEnabled": true,
                "MetricName": "AWS-AWSManagedRulesATPRuleSet",
                "SampledRequestsEnabled": true
            }
        },
        {
            "Name": "AWS-AWSManagedRulesCommonRuleSet",
            "OverrideAction": {
                "None": {}
            },
            "Priority": 3,
            "Statement": {
                "ManagedRuleGroupStatement": {
                    "Name": "AWSManagedRulesCommonRuleSet",
                    "RuleActionOverrides": [
                        {
                            "ActionToUse": {
                                "Count": {}
                            },
                            "Name": "SizeRestrictions_BODY"
                        },
                        {
                            "ActionToUse": {
                                "Count": {}
                            },
                            "Name": "GenericLFI_BODY"
                        }
                    ],
                    "ScopeDownStatement": {
                        "NotStatement": {
                            "Statement": {
                                "ByteMatchStatement": {
                                    "FieldToMatch": {
                                        "UriPath": {}
                                    },
                                    "PositionalConstraint": "STARTS_WITH",
                                    "SearchString": "/api/v1/chatbot",
                                    "TextTransformations": [
                                        {
                                            "Priority": 0,
                                            "Type": "NONE"
                                        }
                                    ]
                                }
                            }
                        }
                    },
                    "VendorName": "AWS"
                }
            },
            "VisibilityConfig": {
                "CloudWatchMetricsEnabled": true,
                "MetricName": "AWS-AWSManagedRulesCommonRuleSet",
                "SampledRequestsEnabled": true
            }
        },
        {
            "Action": {
                "Block": {}
            },
            "Name": "Ticketing-Burst-Protection",
            "Priority": 5,
            "Statement": {
                "RateBasedStatement": {
                    "AggregateKeyType": "IP",
                    "EvaluationWindowSec": 300,
                    "Limit": 3000,
                    "ScopeDownStatement": {
                        "ByteMatchStatement": {
                            "FieldToMatch": {
                                "UriPath": {}
                            },
                            "PositionalConstraint": "STARTS_WITH",
                            "SearchString": "/api/v1/reservations",
                            "TextTransformations": [
                                {
                                    "Priority": 0,
                                    "Type": "NONE"
                                }
                            ]
                        }
                    }
                }
            },
            "VisibilityConfig": {
                "CloudWatchMetricsEnabled": true,
                "MetricName": "TicketingBurstRateLimit",
                "SampledRequestsEnabled": true
            }
        }
    ],
    "VisibilityConfig": {
        "CloudWatchMetricsEnabled": true,
        "MetricName": "test-webACL",
        "SampledRequestsEnabled": true
    }
}
```


# DR 시나리오 적용

*CloudFront와 연동하여 실제 DR 상황에서 Secondary Region의 ALB와 연결되었을 때 WAF가 정상적으로 트래픽을 제어하는지 확인 필요



# 마무리

## 확장 가능성

1. WAF: 활성화된 ALB를 사용하여 작업 전체에서 HTTP(S) L7 트래픽을 라우팅하고 보호할 수 있도록 ECS 구성 가능 -> 추후 ECS로 확장 시 WAF 구성도 함께 변화하면 좋을 것 같음

2. 전체 모니터링과 로깅 확인




## 비용 추산 (us-east-1)

AWS WAF 

| Resource Type | Price           |
| :------------ | :-------------- |
| Web ACL       | 월별 $ 5.00       |
| Rule          | 월별 $ 1.00       |
| Request       | 요청 백만 건당 $ 0.60 |

AWS WAF Bot Control

| AWS WAF Bot Control                      | Request Fee          | Captcha                    | Challenge           |
| :--------------------------------------- | :------------------- | :------------------------- | :------------------ |
| Bot Control AMR 구독 요금은 웹 ACL당 매월 $ 10.00 |                      |                            |                     |
| Common                                   | 검사된 요청 백만 건당 $ 1.00  | 분석된 captcha 시도 만 건당 $ 4.00 | 처리된 응답 백만 건당 $ 0.40 |
| Targeted                                 | 검사된 요청 백만 건당 $ 10.00 | 기본 포함                      | 기본 포함               |

AWS WAF DDoS Protection

| Resource Type | Price           |
| :------------ | :-------------- |
| Web ACL       | 월별 $ 20.00      |
| Request       | 요청 백만 건당 $ 0.15 |

위의 Custom rule group에 의하면 Bot Control 등 종합하여 **월별 백만 건의 요청에 $ 1018.00 ~ 1019.00** 비용 발생 추산



# Reference

[AWS WAF, AWS Shield Advanced, AWS Shield 네트워크 보안 디렉터 및 AWS Firewall Manager란 무엇인가요? - AWS WAF, AWS Firewall Manager, AWS Shield Advanced, 및 AWS Shield...](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/501a55fe-b697-48b8-b09e-7174e40ba512)

[Pricing - AWS WAF](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/2c5706e1-5842-49f8-aaa0-0960ace336e0)

[Mitigating Advanced Bad Bot Traffic with AWS Bot Control for Targeted Bots | Amazon Web Services](https://app.capacities.io/591ed618-527f-418a-8db6-9fcb125ad407/a44dbe17-4a78-44d8-84f3-c7c75f245efe)
