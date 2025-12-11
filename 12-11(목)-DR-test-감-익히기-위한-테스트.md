<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">Terraform DR 테스트 가이드</h1>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-pre-wrap leading-[1.7]">DR 감 익히기 위한 간단한 테스트 가이드입니다.
Route53 Failover를 통해 Main Region 장애 시 DR Region으로 자동 전환되는 것을 확인합니다.</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📋 테스트 개요</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">목적</h3>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1.5 [li_&amp;]:gap-1.5 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-2 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Pilot Light DR 전략의 기본 개념 이해</li>
<li class="whitespace-normal break-words pl-2">Route53 Health Check 및 Failover Routing 실습</li>
<li class="whitespace-normal break-words pl-2">Multi-Region 인프라 구축 경험</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">테스트 구성</h3>
<div class="overflow-x-auto w-full px-2 mb-6">
리전 | 역할 | 구성 요소
-- | -- | --
Main Region | 평시 운영 (Primary) | VPC 1, Public Subnet 1, EC2 1, SG, IGW
DR Region | 재해 복구 (Secondary) | VPC 1, Public Subnet 1, EC2 1, SG, IGW

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>예상 총 비용:</strong> 약 $0.6/일</p>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">⚠️ <strong>주의:</strong> 테스트 후 반드시 <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">terraform destroy</code> 실행!</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">🔍 트러블슈팅</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">문제 0: terraform plan 시 "security token included in the request is invalid" 오류</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>오류 메시지:</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>Error: Retrieving AWS account details: validating provider credentials: 
</span></span><span>retrieving caller identity from STS: operation error STS: GetCallerIdentity, 
</span><span>api error InvalidClientTokenId: The security token included in the request is invalid.</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>원인:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1.5 [li_&amp;]:gap-1.5 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-2 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">AWS 자격 증명(Access Key, Secret Key)이 설정되지 않음</li>
<li class="whitespace-normal break-words pl-2">자격 증명이 잘못되었거나 만료됨</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>해결:</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># 1. 자격 증명 상태 확인</span><span>
</span></span><span>aws sts get-caller-identity
</span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># 2-1. 자격 증명 설정 (AWS CLI)</span><span>
</span></span><span>aws configure
</span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># 2-2. 또는 환경 변수로 설정 (PowerShell)</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">$env</span><span>:AWS_ACCESS_KEY_ID</span><span class="token" style="color: rgb(97, 175, 239);">=</span><span class="token" style="color: rgb(152, 195, 121);">"AKIA..."</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">$env</span><span>:AWS_SECRET_ACCESS_KEY</span><span class="token" style="color: rgb(97, 175, 239);">=</span><span class="token" style="color: rgb(152, 195, 121);">"..."</span><span>
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># 3. 다시 확인</span><span>
</span></span><span>aws sts get-caller-identity</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">자세한 설정 방법은 위의 <strong>"1. AWS 자격 증명 설정"</strong> 섹션 참고</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">문제 1: Health Check가 계속 "비정상"</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>원인:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1.5 [li_&amp;]:gap-1.5 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-2 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Security Group에서 80 포트가 열려있지 않음</li>
<li class="whitespace-normal break-words pl-2">Nginx가 시작되지 않음</li>
<li class="whitespace-normal break-words pl-2">EC2 인스턴스가 실행 중이 아님</li>
</ul>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>해결:</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># EC2 상태 확인</span><span>
</span></span><span><span>aws ec2 describe-instances --region </span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>region</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span>
</span></span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># SSH 접속 후 Nginx 상태 확인</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">ssh</span><span> -i </span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>key</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span>.pem ec2-user@</span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>public-ip</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span>
</span></span><span><span></span><span class="token" style="color: rgb(97, 175, 239);">sudo</span><span> systemctl status nginx</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">문제 2: Terraform Apply 실패 - 키페어 없음</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>원인:</strong> 해당 리전에 키페어가 존재하지 않음</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>해결:</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__BUAoh" type="button" aria-label="클립보드에 복사" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M12.5 3C13.3284 3 14 3.67157 14 4.5V6H15.5C16.3284 6 17 6.67157 17 7.5V15.5C17 16.3284 16.3284 17 15.5 17H7.5C6.67157 17 6 16.3284 6 15.5V14H4.5C3.67157 14 3 13.3284 3 12.5V4.5C3 3.67157 3.67157 3 4.5 3H12.5ZM14 12.5C14 13.3284 13.3284 14 12.5 14H7V15.5C7 15.7761 7.22386 16 7.5 16H15.5C15.7761 16 16 15.7761 16 15.5V7.5C16 7.22386 15.7761 7 15.5 7H14V12.5ZM4.5 4C4.22386 4 4 4.22386 4 4.5V12.5C4 12.7761 4.22386 13 4.5 13H12.5C12.7761 13 13 12.7761 13 12.5V4.5C13 4.22386 12.7761 4 12.5 4H4.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># 키페어 존재 여부 확인</span><span>
</span></span><span>aws ec2 describe-key-pairs --region ap-northeast-2
</span><span>aws ec2 describe-key-pairs --region ap-southeast-1
</span><span>
</span><span><span></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;"># 없으면 생성</span><span>
</span></span><span><span>aws ec2 create-key-pair --key-name </span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>key-name</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span> --region </span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>region</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span></span></code></pre></div></div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">문제 3: Route53 Zone을 찾을 수 없음</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>원인:</strong> 도메인이 Route53에 등록되어 있지 않음</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>해결:</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1.5 [li_&amp;]:gap-1.5 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-2 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">AWS Console에서 Route53 Hosted Zone 확인</li>
<li class="whitespace-normal break-words pl-2">도메인 이름이 정확한지 확인</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">📝 체크리스트</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">사전 준비</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> AWS 자격 증명 설정 완료 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">aws configure</code> 또는 환경 변수)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">aws sts get-caller-identity</code> 명령 성공 확인</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Main Region (서울) 키페어 생성 완료</li>
<li class="task-list-item"><input disabled="" type="checkbox"> DR Region (싱가포르) 키페어 생성 완료</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Route53 Hosted Zone 존재 확인 (pilotlight-test.click)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 폴더 구조 생성 (main-region, dr-region)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Terraform Apply</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> main-region/main.tf에 서울 키페어 이름 수정</li>
<li class="task-list-item"><input disabled="" type="checkbox"> dr-region/main.tf에 싱가포르 키페어 이름 수정</li>
<li class="task-list-item"><input disabled="" type="checkbox"> main-region 폴더에서 <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">terraform apply</code> 완료</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Main EC2 Public IP 메모: ______________</li>
<li class="task-list-item"><input disabled="" type="checkbox"> dr-region 폴더에서 <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">terraform apply</code> 완료</li>
<li class="task-list-item"><input disabled="" type="checkbox"> DR EC2 Public IP 메모: ______________</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Route53 설정 (AWS 콘솔)</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> Health Check 생성: main-web-healthcheck</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Health Check 생성: dr-web-healthcheck</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Failover 레코드 생성: Primary (Main IP)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Failover 레코드 생성: Secondary (DR IP)</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">테스트 1: 정상 상태 확인</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> 두 Health Check 모두 "정상" 상태 확인</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 도메인 접속 시 "Main Region (Seoul)" 표시 확인</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Main/DR EC2 직접 접속 확인</li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">테스트 2: Failover 테스트</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> Main EC2 인스턴스 중지</li>
<li class="task-list-item"><input disabled="" type="checkbox"> main-web-healthcheck "비정상" 상태 변경 확인 (1~2분 소요)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 도메인 접속 시 "DR Region (Singapore)" 표시 확인</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 🎉 <strong>Failover 성공!</strong></li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">테스트 3: Failback 테스트</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> Main EC2 인스턴스 시작</li>
<li class="task-list-item"><input disabled="" type="checkbox"> main-web-healthcheck "정상" 상태 변경 확인 (1~2분 소요)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 도메인 접속 시 "Main Region (Seoul)" 표시 확인</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 🎉 <strong>Failback 성공!</strong></li>
</ul>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">정리 (삭제 순서 중요!)</h3>
<ul class="contains-task-list">
<li class="task-list-item"><input disabled="" type="checkbox"> Route53 Failover 레코드 삭제 (콘솔)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> Route53 Health Check 삭제 (콘솔)</li>
<li class="task-list-item"><input disabled="" type="checkbox"> dr-region 폴더에서 <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">terraform destroy</code></li>
<li class="task-list-item"><input disabled="" type="checkbox"> main-region 폴더에서 <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">terraform destroy</code></li>
<li class="task-list-item"><input disabled="" type="checkbox"> AWS Console에서 리소스 삭제 확인</li>
<li class="task-list-item"><input disabled="" type="checkbox"> 비용 발생 여부 확인</li></ul><!--EndFragment-->
</body>
</html>