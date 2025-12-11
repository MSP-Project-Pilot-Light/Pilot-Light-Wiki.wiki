<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Terraform DR 테스트 가이드</h1>
<blockquote>
<p>DR 감 익히기 위한 간단한 테스트 가이드입니다.
Route53 Failover를 통해 Main Region 장애 시 DR Region으로 자동 전환되는 것을 확인합니다.</p>
</blockquote>
<hr>
<h2>📋 테스트 개요</h2>
<h3>목적</h3>
<ul>
<li>Pilot Light DR 전략의 기본 개념 이해</li>
<li>Route53 Health Check 및 Failover Routing 실습</li>
<li>Multi-Region 인프라 구축 경험</li>
</ul>
<h3>테스트 구성</h3>

리전 | 역할 | 구성 요소
-- | -- | --
Main Region | 평시 운영 (Primary) | VPC 1, Public Subnet 1, EC2 1, SG, IGW
DR Region | 재해 복구 (Secondary) | VPC 1, Public Subnet 1, EC2 1, SG, IGW


<p><strong>예상 총 비용:</strong> 약 $0.6/일</p>
<blockquote>
<p>⚠️ <strong>주의:</strong> 테스트 후 반드시 <code>terraform destroy</code> 실행!</p>
</blockquote>
<hr>
<h2>🔍 트러블슈팅</h2>
<h3>문제 0: terraform plan 시 "security token included in the request is invalid" 오류</h3>
<p><strong>오류 메시지:</strong></p>
<pre><code>Error: Retrieving AWS account details: validating provider credentials: 
retrieving caller identity from STS: operation error STS: GetCallerIdentity, 
api error InvalidClientTokenId: The security token included in the request is invalid.
</code></pre>
<p><strong>원인:</strong></p>
<ul>
<li>AWS 자격 증명(Access Key, Secret Key)이 설정되지 않음</li>
<li>자격 증명이 잘못되었거나 만료됨</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 1. 자격 증명 상태 확인
aws sts get-caller-identity

# 2-1. 자격 증명 설정 (AWS CLI)
aws configure

# 2-2. 또는 환경 변수로 설정 (PowerShell)
$env:AWS_ACCESS_KEY_ID="AKIA..."
$env:AWS_SECRET_ACCESS_KEY="..."

# 3. 다시 확인
aws sts get-caller-identity
</code></pre>
<p>자세한 설정 방법은 위의 <strong>"1. AWS 자격 증명 설정"</strong> 섹션 참고</p>
<hr>
<h3>문제 1: Health Check가 계속 "비정상"</h3>
<p><strong>원인:</strong></p>
<ul>
<li>Security Group에서 80 포트가 열려있지 않음</li>
<li>Nginx가 시작되지 않음</li>
<li>EC2 인스턴스가 실행 중이 아님</li>
</ul>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># EC2 상태 확인
aws ec2 describe-instances --region &lt;region&gt;

# SSH 접속 후 Nginx 상태 확인
ssh -i &lt;key&gt;.pem ec2-user@&lt;public-ip&gt;
sudo systemctl status nginx
</code></pre>
<h3>문제 2: Terraform Apply 실패 - 키페어 없음</h3>
<p><strong>원인:</strong> 해당 리전에 키페어가 존재하지 않음</p>
<p><strong>해결:</strong></p>
<pre><code class="language-bash"># 키페어 존재 여부 확인
aws ec2 describe-key-pairs --region ap-northeast-2
aws ec2 describe-key-pairs --region ap-southeast-1

# 없으면 생성
aws ec2 create-key-pair --key-name &lt;key-name&gt; --region &lt;region&gt;
</code></pre>
<h3>문제 3: Route53 Zone을 찾을 수 없음</h3>
<p><strong>원인:</strong> 도메인이 Route53에 등록되어 있지 않음</p>
<p><strong>해결:</strong></p>
<ul>
<li>AWS Console에서 Route53 Hosted Zone 확인</li>
<li>도메인 이름이 정확한지 확인</li>
</ul>
<hr>
<h2>📝 체크리스트</h2>
<h3>사전 준비</h3>
<ul>
<li>[ ] AWS 자격 증명 설정 완료 (<code>aws configure</code> 또는 환경 변수)</li>
<li>[ ] <code>aws sts get-caller-identity</code> 명령 성공 확인</li>
<li>[ ] Main Region (서울) 키페어 생성 완료</li>
<li>[ ] DR Region (싱가포르) 키페어 생성 완료</li>
<li>[ ] Route53 Hosted Zone 존재 확인 (pilotlight-test.click)</li>
<li>[ ] 폴더 구조 생성 (main-region, dr-region)</li>
</ul>
<h3>Terraform Apply</h3>
<ul>
<li>[ ] main-region/main.tf에 서울 키페어 이름 수정</li>
<li>[ ] dr-region/main.tf에 싱가포르 키페어 이름 수정</li>
<li>[ ] main-region 폴더에서 <code>terraform apply</code> 완료</li>
<li>[ ] Main EC2 Public IP 메모: ______________</li>
<li>[ ] dr-region 폴더에서 <code>terraform apply</code> 완료</li>
<li>[ ] DR EC2 Public IP 메모: ______________</li>
</ul>
<h3>Route53 설정 (AWS 콘솔)</h3>
<ul>
<li>[ ] Health Check 생성: main-web-healthcheck</li>
<li>[ ] Health Check 생성: dr-web-healthcheck</li>
<li>[ ] Failover 레코드 생성: Primary (Main IP)</li>
<li>[ ] Failover 레코드 생성: Secondary (DR IP)</li>
</ul>
<h3>테스트 1: 정상 상태 확인</h3>
<ul>
<li>[ ] 두 Health Check 모두 "정상" 상태 확인</li>
<li>[ ] 도메인 접속 시 "Main Region (Seoul)" 표시 확인</li>
<li>[ ] Main/DR EC2 직접 접속 확인</li>
</ul>
<h3>테스트 2: Failover 테스트</h3>
<ul>
<li>[ ] Main EC2 인스턴스 중지</li>
<li>[ ] main-web-healthcheck "비정상" 상태 변경 확인 (1~2분 소요)</li>
<li>[ ] 도메인 접속 시 "DR Region (Singapore)" 표시 확인</li>
<li>[ ] 🎉 <strong>Failover 성공!</strong></li>
</ul>
<h3>테스트 3: Failback 테스트</h3>
<ul>
<li>[ ] Main EC2 인스턴스 시작</li>
<li>[ ] main-web-healthcheck "정상" 상태 변경 확인 (1~2분 소요)</li>
<li>[ ] 도메인 접속 시 "Main Region (Seoul)" 표시 확인</li>
<li>[ ] 🎉 <strong>Failback 성공!</strong></li>
</ul>
<h3>정리 (삭제 순서 중요!)</h3>
<ul>
<li>[ ] Route53 Failover 레코드 삭제 (콘솔)</li>
<li>[ ] Route53 Health Check 삭제 (콘솔)</li>
<li>[ ] dr-region 폴더에서 <code>terraform destroy</code></li>
<li>[ ] main-region 폴더에서 <code>terraform destroy</code></li>
<li>[ ] AWS Console에서 리소스 삭제 확인</li>
<li>[ ] 비용 발생 여부 확인</li>
</ul></body></html><!--EndFragment-->
</body>
</html>