# 12/17(수) AWS Bedrock & Next.js 챗봇 실습

> **실습일**: 2025-12-17 (수)  
> **프로젝트**: MSP-Project-Pilot-Light  
> **목적**: AWS Bedrock API와 Next.js 15를 활용한 실시간 스트리밍 AI 챗봇 구축  
> **실습 환경**: Windows + Docker Desktop (또는 로컬 Node.js)

---

## 📋 실습 개요

### 목표
- Docker 컨테이너 환경에서 Next.js 애플리케이션 실행
- AWS Bedrock API를 활용한 AI 챗봇 구현
- 실시간 스트리밍 응답 처리 방식 이해

### 사용 AI 모델

| 모델 | Model ID | 특징 |
|------|----------|------|
| **Claude 3.5 Sonnet** | `anthropic.claude-3-5-sonnet-20240620-v1:0` | 고성능, 복잡한 작업에 적합 |
| **Amazon Nova Lite** | `apac.amazon.nova-lite-v1:0` | AWS 자체 모델, 빠른 응답 |

### 사용 기술 스택

| 분류 | 기술 | 버전/설명 |
|------|------|----------|
| **컨테이너** | Docker | Alpine Linux 기반 경량 컨테이너 |
| **런타임** | Node.js | v18.17.0 이상 (LTS 권장) |
| **프레임워크** | Next.js | 15 (App Router) |
| **AI 서비스** | AWS Bedrock | Claude 3.5 Sonnet, Amazon Nova Lite |
| **UI 라이브러리** | Shadcn UI, Tailwind CSS | 모던 UI 컴포넌트 |

---

## 📁 프로젝트 구조

```
bedrock_space/
├── app.py                  # Streamlit 메인 챗봇 애플리케이션 (Python)
├── verify_api.py           # Bedrock API 연결 검증 스크립트
├── requirements.txt        # Python 의존성 목록 (boto3, streamlit 등)
├── .venv/                  # Python 가상 환경 디렉토리
│
├── web-ui/                 # Next.js 웹 프론트엔드 프로젝트 ⭐ 실습 대상
│   ├── app/                # Next.js App Router (페이지 및 레이아웃)
│   │   ├── api/
│   │   │   └── chat/
│   │   │       └── route.ts    # Bedrock API 호출 엔드포인트
│   │   ├── layout.tsx
│   │   └── page.tsx            # 메인 페이지
│   ├── components/         # 리액트 UI 컴포넌트
│   │   └── chat-interface.tsx  # 채팅 UI 컴포넌트
│   ├── lib/                # 유틸리티 및 라이브러리 코드
│   │   └── bedrock.ts          # Bedrock 클라이언트 설정
│   ├── public/             # 이미지 등 정적 에셋
│   ├── Guide.md            # 프로젝트 개발 가이드 문서
│   ├── USAGE.md            # 사용법 문서
│   ├── Dockerfile          # 도커 빌드 설정
│   ├── docker-compose.yml  # 도커 컴포즈 설정
│   ├── package.json        # Node.js 프로젝트 설정 및 의존성
│   └── tsconfig.json       # TypeScript 설정
│
└── vibe/                   # 프로젝트 기획 및 작업 관리
    ├── todo/               # 할 일 및 계획 (plan1.md, plan2.md)
    └── done/               # 완료된 작업 내역
```

### 프로젝트 구성 요약

| 디렉토리/파일 | 역할 |
|---------------|------|
| `app.py` | Python Streamlit 기반 챗봇 (대안 UI) |
| `verify_api.py` | Bedrock API 연결 테스트용 스크립트 |
| `web-ui/` | **Next.js 웹 프론트엔드** (이번 실습 대상) |
| `vibe/` | 프로젝트 기획 및 작업 관리 문서 |

---

## 🛠️ 실습 환경 구성

### 사전 준비

#### 필수 설치 항목

| 실행 방식 | 필수 설치 |
|-----------|-----------|
| **로컬 실행** | Node.js v18.17.0 이상, AWS CLI |
| **Docker 실행** | Docker Desktop, AWS CLI |

#### AWS 자격 증명 설정
```bash
# AWS CLI로 프로필 설정
aws configure --profile BedrockDevUser-hyebom

# 입력 항목:
# AWS Access Key ID: AKIA...
# AWS Secret Access Key: ...
# Default region name: ap-northeast-2
# Default output format: json
```

#### Bedrock 모델 접근 권한 활성화
1. AWS Console → **Bedrock** 서비스 이동
2. 좌측 메뉴 → **Model access** 클릭
3. **Manage model access** 클릭
4. 다음 모델 활성화:
   - ✅ **Anthropic - Claude 3.5 Sonnet**
   - ✅ **Amazon - Nova Lite**
5. 변경 사항 저장

---

## 🚀 실행 및 테스트

실행 방법은 **로컬 실행**과 **Docker 실행** 두 가지가 있습니다.  
환경에 따라 편한 방법을 선택하세요.

---

### 방법 1: 로컬 환경에서 실행 (Node.js 직접 설치)

> **장점**: 빠른 시작, 간단한 설정  
> **필요 조건**: Node.js v18.17.0 이상 설치

#### 1단계: 의존성 설치

```bash
# web-ui 디렉토리로 이동
cd bedrock_space/web-ui

# 패키지 설치
npm install
```

#### 2단계: 개발 서버 실행

```bash
npm run dev
```

**실행 결과 예시**:
```
▲ Next.js 15.x.x
- Local:        http://localhost:3000
- Environments: .env.local

✓ Ready in 2.3s
```

#### 3단계: 브라우저에서 테스트

브라우저에서 `http://localhost:3000`에 접속하여 다음을 확인합니다:

| 테스트 항목 | 확인 내용 |
|-------------|-----------|
| ✅ 메시지 전송 | 입력창에 질문 입력 후 전송 |
| ✅ 실시간 응답 | 파란색 깜빡임 없이 글자가 타닥타닥 찍히는지 확인 |
| ✅ 모델 변경 | Claude 3.5 Sonnet ↔ Amazon Nova Lite 전환 |
| ✅ 초기화 버튼 | 대화 내용 초기화 동작 확인 |

#### 4단계: 서버 종료

터미널에서 `Ctrl + C`를 눌러 개발 서버 종료

---

### 방법 2: Docker 환경에서 실행

> **장점**: Node.js 설치 불필요, 환경 격리  
> **필요 조건**: Docker Desktop 설치 및 실행

#### Docker 동작 원리

```
┌─────────────────────────────────────────────────────────────────┐
│                    내 컴퓨터 (Windows Host)                      │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │              Docker Container (가상 환경)                │   │
│   │                                                         │   │
│   │   ┌─────────────────┐                                   │   │
│   │   │  Alpine Linux   │  ← 경량 리눅스 OS                  │   │
│   │   │  (기반 이미지)   │                                   │   │
│   │   └────────┬────────┘                                   │   │
│   │            ↓                                            │   │
│   │   ┌─────────────────┐                                   │   │
│   │   │    Node.js 20   │  ← JavaScript 런타임              │   │
│   │   └────────┬────────┘                                   │   │
│   │            ↓                                            │   │
│   │   ┌─────────────────┐                                   │   │
│   │   │   Next.js 15    │  ← 웹 프레임워크                   │   │
│   │   │   (npm install) │                                   │   │
│   │   └────────┬────────┘                                   │   │
│   │            ↓                                            │   │
│   │   ┌─────────────────┐                                   │   │
│   │   │  npm run dev    │  ← 개발 서버 실행                  │   │
│   │   │  (Port 3000)    │                                   │   │
│   │   └─────────────────┘                                   │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                            ↓                                    │
│              http://localhost:3000 접속                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**핵심 동작 과정**:

| 단계 | 동작 | 설명 |
|------|------|------|
| 1️⃣ | **가상 컴퓨터 생성** | Docker가 Alpine Linux 기반의 경량 컨테이너 생성 |
| 2️⃣ | **환경 구축** | Dockerfile 명세서에 따라 Node.js 설치 |
| 3️⃣ | **소스 코드 복사** | 작성한 코드를 컨테이너 안으로 복사 (또는 Volume 연결) |
| 4️⃣ | **의존성 설치** | `npm install`로 Next.js 및 필요한 패키지 설치 |
| 5️⃣ | **서버 실행** | `npm run dev`로 웹 서버 실행 |

> **핵심 포인트**: 내 Windows PC에 Node.js가 설치되어 있지 않아도, Docker 컨테이너 안에서 모든 것이 실행됩니다.

#### 1단계: Docker 컨테이너 빌드 및 실행

```bash
# web-ui 디렉토리로 이동
cd bedrock_space/web-ui

# Docker 이미지 빌드 및 컨테이너 백그라운드 실행
docker-compose up -d --build

# 실행 로그 확인
docker-compose logs -f
```

**실행 과정**:
1. `docker-compose up -d --build`: Dockerfile 기반 이미지 빌드 후 컨테이너 실행
2. 컨테이너 내부에서 `npm install` 실행 → 필요한 패키지 설치
3. `npm run dev` 실행 → Next.js 개발 서버 시작
4. `http://localhost:3000`에서 접속 가능

#### 2단계: 브라우저에서 테스트

브라우저에서 `http://localhost:3000`에 접속하여 다음을 확인합니다:

| 테스트 항목 | 확인 내용 |
|-------------|-----------|
| ✅ 메시지 전송 | 입력창에 질문 입력 후 전송 |
| ✅ 실시간 응답 | 파란색 깜빡임 없이 글자가 타닥타닥 찍히는지 확인 |
| ✅ 모델 변경 | Claude 3.5 Sonnet ↔ Amazon Nova Lite 전환 |
| ✅ 초기화 버튼 | 대화 내용 초기화 동작 확인 |

#### 3단계: 컨테이너 종료

```bash
# 컨테이너 중지 및 삭제
docker-compose down
```

---

### 로컬 vs Docker 비교

| 항목 | 로컬 실행 | Docker 실행 |
|------|-----------|-------------|
| **Node.js 설치** | ✅ 필요 | ❌ 불필요 |
| **환경 격리** | ❌ 호스트와 공유 | ✅ 완전 격리 |
| **시작 속도** | 🚀 빠름 | 🐢 첫 빌드 느림 |
| **Hot Reload** | ✅ 기본 지원 | ✅ Volume 마운트로 지원 |
| **팀 협업** | ⚠️ 환경 차이 발생 가능 | ✅ 동일 환경 보장 |
| **적합한 상황** | 빠른 개발/테스트 | 배포 환경 시뮬레이션 |

---

## 📝 핵심 코드 분석

### Bedrock 클라이언트 설정 (`web-ui/lib/bedrock.ts`)

```typescript
// lib/bedrock.ts
import { BedrockRuntimeClient } from "@aws-sdk/client-bedrock-runtime";

// AWS Bedrock Runtime 클라이언트 인스턴스 생성
export const bedrockClient = new BedrockRuntimeClient({
  region: "ap-northeast-2", // 서울 리전 사용
});
```

**설명**:
- AWS SDK v3의 `BedrockRuntimeClient`를 사용
- 서울 리전(`ap-northeast-2`)에서 Bedrock 서비스 호출
- 자격 증명은 환경변수 또는 AWS 프로필에서 자동 로드

### Chat API 라우트 (`web-ui/app/api/chat/route.ts`)

```typescript
// app/api/chat/route.ts
import { bedrockClient } from "@/lib/bedrock";
import { ConverseStreamCommand, Message } from "@aws-sdk/client-bedrock-runtime";
import { NextRequest, NextResponse } from "next/server";

export async function POST(req: NextRequest) {
    // 클라이언트에서 전송한 메시지와 모델 ID 추출
    const { messages, modelId } = await req.json();

    // Bedrock ConverseStream 명령 생성
    const command = new ConverseStreamCommand({
        // 기본값: Claude 3.5 Sonnet, 사용자가 Nova Lite 선택 가능
        modelId: modelId || "anthropic.claude-3-5-sonnet-20240620-v1:0",
        messages: messages as Message[],
        inferenceConfig: {
            maxTokens: 4096,      // 최대 응답 토큰 수
            temperature: 0.7,     // 창의성 조절 (0~1)
            topP: 0.9,           // 확률 기반 샘플링
        }
    });

    // Bedrock API 호출
    const response = await bedrockClient.send(command);

    // 스트리밍 응답 처리
    const stream = new ReadableStream({
        async start(controller) {
            // @ts-ignore
            for await (const event of response.stream) {
                if (event.contentBlockDelta) {
                    // 텍스트 청크를 실시간으로 전송
                    const text = event.contentBlockDelta.delta?.text || "";
                    controller.enqueue(new TextEncoder().encode(text));
                }
            }
            controller.close();
        },
    });

    return new NextResponse(stream);
}
```

**핵심 개념**:

| 항목 | 설명 |
|------|------|
| `ConverseStreamCommand` | 스트리밍 방식으로 AI 응답을 받는 명령 |
| `ReadableStream` | 브라우저로 실시간 데이터 전송을 위한 스트림 |
| `contentBlockDelta` | AI가 생성하는 텍스트 청크(조각) |
| `modelId` | 사용할 AI 모델 지정 (Claude 또는 Nova) |

### Dockerfile (`web-ui/Dockerfile`)

```dockerfile
# Dockerfile
FROM node:20-alpine

# 작업 디렉토리 설정
WORKDIR /app

# Alpine Linux 호환성을 위한 라이브러리 설치
RUN apk add --no-cache libc6-compat

# 소스 코드 복사
COPY . .

# 포트 개방
EXPOSE 3000

# 개발 서버 실행 (실제 실행은 docker-compose에서)
CMD ["npm", "run", "dev"]
```

**라인별 설명**:

| 라인 | 명령어 | 설명 |
|------|--------|------|
| 1 | `FROM node:20-alpine` | Node.js 20이 설치된 Alpine Linux 이미지 사용 |
| 2 | `WORKDIR /app` | 컨테이너 내 작업 디렉토리를 `/app`으로 설정 |
| 3 | `RUN apk add` | Alpine 패키지 매니저로 필수 라이브러리 설치 |
| 4 | `COPY . .` | 현재 디렉토리의 모든 파일을 컨테이너로 복사 |
| 5 | `EXPOSE 3000` | 3000번 포트 개방 |
| 6 | `CMD` | 컨테이너 시작 시 실행할 명령 |

### Docker Compose 설정 (`web-ui/docker-compose.yml`)

```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: bedrock-chatbot-web
    ports:
      - "3000:3000"              # 호스트:컨테이너 포트 매핑
    volumes:
      - .:/app                   # 소스 코드 실시간 반영 (Hot Reload)
      - /app/node_modules        # node_modules는 컨테이너 내부 것 사용
      - ${USERPROFILE}/.aws:/root/.aws:ro  # AWS 자격 증명 마운트 (읽기 전용)
    environment:
      - WATCHPACK_POLLING=true              # 파일 변경 감지 최적화
      - AWS_PROFILE=BedrockDevUser-hyebom   # 사용할 AWS 프로필
      - AWS_SDK_LOAD_CONFIG=1               # AWS 설정 파일 로드 활성화
    command: sh -c "npm install && npm run dev -- -H 0.0.0.0"
```

**주요 설정 설명**:

| 설정 | 용도 |
|------|------|
| `volumes: .:/app` | 로컬 소스 코드 변경 시 컨테이너에 실시간 반영 |
| `${USERPROFILE}/.aws:/root/.aws:ro` | Windows의 AWS 자격 증명을 컨테이너에 전달 |
| `AWS_PROFILE` | 사용할 AWS 프로필 지정 |
| `-H 0.0.0.0` | 외부(호스트)에서 접속 가능하도록 설정 |

---

## 📊 AI 모델 비교

### Claude 3.5 Sonnet vs Amazon Nova Lite

| 항목 | Claude 3.5 Sonnet | Amazon Nova Lite |
|------|-------------------|------------------|
| **제공사** | Anthropic | Amazon |
| **Model ID** | `anthropic.claude-3-5-sonnet-20240620-v1:0` | `apac.amazon.nova-lite-v1:0` |
| **특징** | 고성능, 복잡한 추론 | 빠른 응답, AWS 네이티브 |
| **적합한 용도** | 복잡한 분석, 긴 문서 처리 | 간단한 질의응답, 빠른 응답 필요 시 |
| **비용** | 상대적으로 높음 | 상대적으로 저렴 |

> **Note**: Nova 모델은 서울 리전에서 `apac.` 접두사가 필요합니다.

### 추론 파라미터 설명

| 파라미터 | 설명 | 권장 값 |
|----------|------|---------|
| `maxTokens` | 최대 응답 길이 | 4096 |
| `temperature` | 창의성 (높을수록 다양한 응답) | 0.7 |
| `topP` | 확률 기반 샘플링 범위 | 0.9 |

---

## 🔄 스트리밍 vs 일반 응답 비교

### 일반 응답 (Non-Streaming)
```
사용자 질문 → API 호출 → [전체 응답 생성 대기...] → 한꺼번에 표시
```
- 응답 완료까지 빈 화면
- UX 측면에서 답답함

### 스트리밍 응답 (Streaming)
```
사용자 질문 → API 호출 → 글자1 → 글자2 → 글자3 → ... → 완료
```
- 실시간으로 글자가 나타남
- ChatGPT 같은 "타이핑" 효과
- 훨씬 자연스러운 UX

---

## ✅ 실습 체크리스트

### 환경 설정
- [ ] AWS CLI 설치 및 프로필 설정
- [ ] Bedrock 모델 접근 권한 활성화 (Claude 3.5 Sonnet, Nova Lite)
- [ ] Node.js 설치 (로컬 실행 시) 또는 Docker Desktop 설치 (Docker 실행 시)

### 프로젝트 구성 확인
- [ ] `bedrock_space/web-ui/` 디렉토리 구조 확인
- [ ] `lib/bedrock.ts` - Bedrock 클라이언트 설정
- [ ] `app/api/chat/route.ts` - API 엔드포인트
- [ ] `Dockerfile` - 컨테이너 이미지 명세
- [ ] `docker-compose.yml` - 컨테이너 실행 설정

### 실행 테스트 (로컬)
- [ ] `npm install` 성공
- [ ] `npm run dev` 성공
- [ ] `http://localhost:3000` 접속
- [ ] 메시지 전송 및 스트리밍 응답 확인
- [ ] 모델 변경 기능 테스트 (Claude ↔ Nova)
- [ ] 초기화 버튼 동작 확인
- [ ] `Ctrl + C`로 서버 종료

### 실행 테스트 (Docker)
- [ ] `docker-compose up -d --build` 성공
- [ ] `http://localhost:3000` 접속
- [ ] 메시지 전송 및 스트리밍 응답 확인
- [ ] 모델 변경 기능 테스트 (Claude ↔ Nova)
- [ ] 초기화 버튼 동작 확인
- [ ] `docker-compose down`으로 정리

---

## 🐛 트러블슈팅

### 문제 1: AWS 자격 증명 오류
**오류 메시지**: `CredentialsProviderError: Could not load credentials`

**해결 방법**:
1. AWS CLI 프로필 설정 확인: `aws configure list --profile BedrockDevUser-hyebom`
2. `~/.aws/credentials` 파일에 해당 프로필 존재 여부 확인
3. (Docker) `docker-compose.yml`의 `AWS_PROFILE` 값 확인
4. (Docker) Windows 경로 문제 시 `${USERPROFILE}` 대신 절대 경로 사용

### 문제 2: 포트 충돌
**오류 메시지**: `Bind for 0.0.0.0:3000 failed: port is already allocated`

**해결 방법**:
```bash
# 로컬: 다른 프로세스가 3000 포트 사용 중인지 확인
# Windows
netstat -ano | findstr :3000

# 기존 컨테이너 종료 (Docker)
docker-compose down

# 또는 다른 포트 사용 (docker-compose.yml 수정)
ports:
  - "3001:3000"
```

### 문제 3: Bedrock 모델 접근 불가
**오류 메시지**: `AccessDeniedException`

**해결 방법**:
1. AWS Console → Bedrock → Model access 확인
2. Claude 3.5 Sonnet, Nova Lite 모델이 활성화되어 있는지 확인
3. IAM 정책에 `bedrock:InvokeModel` 권한 포함 여부 확인

### 문제 4: Nova Lite 모델 호출 실패
**오류 메시지**: `ResourceNotFoundException`

**해결 방법**:
- 서울 리전에서는 `apac.amazon.nova-lite-v1:0` 형식으로 호출
- 접두사 없이 `amazon.nova-lite-v1:0`로 호출 시 오류 발생

### 문제 5: npm install 실패 (로컬)
**오류 메시지**: `ENOENT: no such file or directory`

**해결 방법**:
```bash
# Node.js 버전 확인 (18.17.0 이상 필요)
node --version

# package-lock.json 삭제 후 재설치
rm -rf node_modules package-lock.json
npm install
```

---

## 📚 참고 자료

### 공식 문서
- [AWS Bedrock 개발자 가이드](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [AWS SDK for JavaScript v3 - Bedrock Runtime](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/bedrock-runtime/)
- [Next.js 15 공식 문서](https://nextjs.org/docs)
- [Docker Compose 문서](https://docs.docker.com/compose/)

### 프로젝트 내 문서
- `web-ui/Guide.md` - 프로젝트 개발 가이드
- `web-ui/USAGE.md` - 사용법 문서

### UI 라이브러리
- [Shadcn UI](https://ui.shadcn.com/)
- [Tailwind CSS](https://tailwindcss.com/)

---

## 💡 다음 단계 (향후 확장)

1. **VPC Endpoint 구성**: Bedrock을 프라이빗 통신으로 호출 (보안 강화)
2. **Cross-Region Inference**: 토큰 고갈 시 다른 리전으로 자동 전환
3. **Knowledge Base 연동**: RAG 기반 문서 검색 + AI 응답
4. **프로덕션 배포**: EC2/ECS/Lambda 등에 배포

---

## 📝 학습 요약

### 오늘 배운 핵심 개념

| 개념 | 설명 |
|------|------|
| **Docker 컨테이너** | 격리된 환경에서 애플리케이션 실행, 환경 의존성 해결 |
| **Bedrock API** | AWS 관리형 AI 서비스, 다양한 Foundation Model 제공 |
| **스트리밍 응답** | `ConverseStreamCommand`로 실시간 텍스트 전송 |
| **모델 선택** | 용도에 따라 Claude(고성능) vs Nova(빠른응답) 선택 |

### 핵심 명령어 정리

```bash
# === 로컬 실행 ===
npm install           # 의존성 설치
npm run dev           # 개발 서버 실행
# Ctrl + C            # 서버 종료

# === Docker 실행 ===
docker-compose up -d --build   # 컨테이너 빌드 및 실행
docker-compose logs -f         # 로그 확인
docker-compose down            # 컨테이너 종료
```

---

**작성일**: 2025-12-17  
**프로젝트**: MSP-Project-Pilot-Light