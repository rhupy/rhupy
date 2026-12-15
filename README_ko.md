<div align="center">

[English](https://github.com/rhupy/rhupy/blob/main/README.md) | **한국어**

# 제조 현장을 소프트웨어로 연결합니다

### MES · 반도체 장비 제어 · 디지털 트윈 · 엔터프라이즈 프레임워크

![Experience](https://img.shields.io/badge/경력-15년+-0A66C2?style=for-the-badge)
![Domain](https://img.shields.io/badge/도메인-제조_IT-F59E0B?style=for-the-badge)
![Global](https://img.shields.io/badge/글로벌-4개국_운영중-16A34A?style=for-the-badge)

</div>

---

## 👋 소개

**2011년부터 제조 현장의 소프트웨어를 만들어 온 풀스택 엔지니어입니다.**

MES 구축으로 시작해 반도체 장비 제어, 중공업·조선·의류 MES, 공장 디지털 트윈, 글로벌 사업장 표준 프레임워크까지,
**생산 라인의 장비부터 경영진이 보는 화면까지** 제조 IT의 전 구간을 직접 설계하고 구현해 왔습니다.

- 🏭 **현장을 아는 개발자.** 장비 제어와 MES를 모두 경험해, 설비 데이터가 시스템 지표가 되기까지의 흐름을 이해합니다.
- 🔀 **도메인을 가리지 않는 MES 경험.** 반도체, 중공업, 조선, 의류까지 공정 특성이 전혀 다른 산업의 생산 시스템을 구축해 왔습니다.
- 🧱 **0에서 1을 만드는 아키텍트.** 신규 제품의 아키텍처를 혼자 설계하고, 프론트엔드·백엔드를 단독으로 구현해 프로토타입 출시까지 이끌었습니다.
- 🌏 **운영으로 증명된 결과물.** 직접 개발한 프레임워크가 글로벌 4개국 사업장에 적용되어 현재 실제 생산 환경에서 운영되고 있습니다.
- 🤖 **AI 네이티브 개발.** LLM과 에이전트를 개발 프로세스와 업무 시스템에 녹이는 AX(AI Transformation)를 실무에 적용하고 있습니다.

---

## 🚀 주요 경력

### 🧠 Cosmo AX: 업무 시스템 프레임워크와 그 안에서 일하는 AI `2026 ~ 현재`
> DF 를 만들고 운영한 경험을 바탕으로 **처음부터 새로 설계한 독립 제품**. 서버는 기존 코드 없이 다시 썼습니다.<br>
> [제품 소개](https://cosmoax.pages.dev/ko/) · [만든 과정](https://github.com/rhupy/rhupy/blob/main/cosmo-ax_ko.md) · [ActionGate (오픈소스)](https://github.com/Cosmo-Loop/action-gate)

- 사용자·권한·메뉴·다국어·감사를 **프레임워크가 직접 소유**하고, 고객의 업무 데이터베이스는 어댑터로 연결해 **데이터베이스 교체 없이 도입**
- 화면의 요청과 AI 의 요청이 **같은 지점에서 권한과 데이터 범위를 판정**받고, 모든 판정이 기록으로 남는 구조
- **화면 안에서 일하는 AI 코파일럿**: 화면을 열고 조회하고 변경을 준비하며, 변경은 사람이 확인해야 실행
- AI 가 해도 되는 일을 판정하는 계층을 **[ActionGate](https://github.com/Cosmo-Loop/action-gate) 로 오픈소스 공개** (npm 1.0.0, 공격 시나리오 187건 벤치 포함)
- 버전이 붙은 패키지와 프로젝트 생성 도구로 배포하고, 릴리스마다 **빈 환경 설치부터 로그인까지 자동 검증**
- 현재 단계: 실제 제조 현장의 데이터베이스에 연결한 시스템에서 검증 완료, 고객 운영 전

### 🌐 DF Framework: 멀티테넌트 엔터프라이즈 프레임워크 `2024 ~ 현재`
> 아키텍처부터 프론트엔드, 백엔드, 개발 프로세스, DevOps까지 **1인 전담 설계·개발**

- **글로벌 4개국(한국·호주·체코·중국) 사업장의 WMS를 단일 코드베이스로 운영 중**
- Next.js 모노레포 기반 **멀티테넌트 구조**: 공통 코어는 모든 사업장이 공유하고, 사업장별 화면은 서로 영향 없이 완전 분리
- 모든 업무 호출이 **단일 게이트웨이**를 거치도록 설계해 권한·감사·다국어·AI 연동을 한 지점에서 일관 적용
- 수십 개의 표준 UI 컴포넌트와 커스텀 Hook으로 화면 개발을 표준화해 **소규모 조직으로도 대규모 화면을 일관된 품질로 구현**
- 대용량 그리드, 리포트, 바코드·QR·라벨 출력, 모바일 화면 등 **물류·제조 현장 특화 기능** 내장
- 빌드·배포 파이프라인, 서버 구성, 개발 표준과 프로세스까지 **운영 전 과정을 직접 구축**

### 🏗️ 프리랜서 전환 `2023 ~`
- 프리랜서 개발자로 전환해, 그동안 쌓은 경험을 바탕으로 대기업 MES 구축 프로젝트에 참여

### 🏭 MetaFactory: 공장 디지털 트윈 플랫폼 `2022`
> [메타넷글로벌 MetaFactory](https://metanetglobal.com/product-platform/metafactory/): 디지털 트윈과 AI 기반 Intelligent MOM 플랫폼

- 제품 **초기 개발 단계에 합류**해 **전체 아키텍처를 단독으로 설계**
- **프론트엔드와 백엔드를 혼자 구현**해 프로토타입 출시까지 완수 *(Unity 3D 모델링은 외주 협업)*
- 설비·공정 데이터를 3D 공장 모델과 실시간으로 연결하는 디지털 트윈 구조 설계
- 이 솔루션은 **한국 최대 대기업 S사의 수십 개 생산법인에 적용**

### 🚢 중공업·조선·의류 MES 개발 `2020 ~`
> 장비 제어 경험을 안고 MES 개발로 복귀

- 국내 **중공업, 조선, 의류** 제조사의 MES 개발
- 대형 구조물 단위의 블록·공정 관리부터 다품종 소량 생산까지, **산업마다 다른 생산 방식을 시스템으로 구현**
- 장비 제어 경험을 살려 설비 연동과 현장 데이터 수집까지 고려한 MES 설계

### ⚙️ 반도체 장비 제어 `2015 ~ 2020`
- 반도체 장비 제어 소프트웨어 개발
- 설비 레벨의 실시간 제어와 데이터 수집 경험으로 **장비와 상위 시스템을 함께 이해하는 시야** 확보

### 📊 MES 프로젝트 `2011 ~ 2015`
- 생산관리시스템(MES) 프로젝트로 커리어 시작
- 제조 현장의 생산 실적, 공정, 품질 관리 업무를 시스템화

---

## 🛠️ 기술 스택

**Frontend**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![AG Grid](https://img.shields.io/badge/AG_Grid-002B49?style=flat-square)
![ActiveReports](https://img.shields.io/badge/ActiveReports-1F4E79?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Backend**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**.NET & Desktop**<br>
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0078D6?style=flat-square&logo=windows&logoColor=white)
![WinForms](https://img.shields.io/badge/WinForms-0078D6?style=flat-square&logo=windows&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)

**Database & Cache**<br>
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Communication**<br>
![REST API](https://img.shields.io/badge/REST_API-009688?style=flat-square&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=google&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

**AI**<br>
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![ComfyUI](https://img.shields.io/badge/ComfyUI-172B4D?style=flat-square)

**DevOps & Tools**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

---

## 🔭 지금 하고 있는 일

- 🧠 **[Cosmo AX](https://cosmoax.pages.dev/ko/).** 사람의 화면 조작과 AI 의 실행이 같은 권한 체계 안에서 움직이는 업무 시스템 프레임워크를 만들고 있습니다. [만든 과정](https://github.com/rhupy/rhupy/blob/main/cosmo-ax_ko.md)에 설계 이야기를 적었습니다.
- 🔓 **[ActionGate](https://github.com/Cosmo-Loop/action-gate).** 그 안에서 AI 가 해도 되는 일을 판정하는 계층을 오픈소스로 공개해 유지하고 있습니다.

---

<div align="center">

**제조 현장의 문제를 소프트웨어로 풀고 싶다면, 함께 이야기해요.**

</div>
