**2025.12.18**

**[10:00 - 20:00]**

기록 : 장재혁

🤝 **참석자**

- J048_김승호, J055_김예빈, J100_문예찬, J237_장재혁

⭐ **요약**

- 시니어 리뷰를 받기 위한 **피드백 문서(서비스 목적/기능/완성도 기준/질문 리스트)** 를 정리하고, 리뷰 포인트를 명확히 하기 위해 목차/섹션 구조를 확정했다.
    - 기능별 “기술적 완성도 기준(DoD)”를 어떻게 설정할지, 데이터 정합성과 예외 처리 범위를 어디까지 잡을지 논의했다.
    - “메모리 vs DB 저장” 기준 및 실시간 이벤트(좋아요/댓글/알림) 처리 범위를 질문 항목으로 정리했다.
- 프로젝트 진행을 위한 **기술 스택을 확정**하고(개발 도구/테스트/CI 포함), 문서 및 이미지 형태로 산출물화했다.
    - 프로젝트 관리: GitHub / Notion / Slack / GitHub Projects
    - 기본 환경: ESLint / Prettier / Husky(Git Hooks) / Turborepo
    - FE: Next.js + React + TypeScript + TailwindCSS + Zustand
    - FE Test: Vitest
    - BE: NestJS + TypeScript + TypeORM
    - BE Test: Jest
    - Data: MySQL + Redis
    - Infra/CI: NCP + Docker + GitHub Actions Runner
- NCP 기반 인프라를 **VPC 3계층 구조로 설계**하고, 외부 노출 최소화 원칙을 네트워크 구조로 강제하는 방향을 확정했다.
    - **Public Subnet**: ALB(단일 진입점), Bastion Host(운영 SSH 게이트웨이), NAT Gateway(아웃바운드 전용)
    - **Private Subnet**: FE(Nginx) / BE(NestJS) 컨테이너 운영, Watchtower 기반 자동 배포(이미지 pull & update)
    - **Private-DB Subnet**: MySQL VM(도커 없이 직접 설치), DB 포트(3306) 외부 미개방, BE 서버에서만 접근
    - **외부 연동**: Spotify API / CLOVA Studio(HyperCLOVA X) 호출은 NAT를 통한 outbound로 제한
- NCP에서 실제로 **서버 생성 및 기본 연결(접속/배포 경로)**을 진행했다.
    - Container Registry를 중심으로 “GitHub Actions 빌드 → 이미지 Push → 서버 Pull 배포” 흐름을 운영 관점에서 확인했다.
    - (프로토타입) 배포 URL을 기준으로 접근 흐름(Users→ALB→App/FE/BE)을 점검했다.

✅ **작업 항목**

- **시니어 리뷰 문서 보강**
    - 기능별 DoD/완성도 기준을 “측정 가능한 지표(응답시간 p95, 오류율, 동시성, 상태복구 등)” 형태로 재정리
    - “메모리 vs DB 저장” 기준을 표로 정리(예: now playing은 메모리, playlist 구성은 DB 등)
    - 실시간 상호작용(좋아요/댓글/알림)의 범위: MVP에서는 단일 서버 브로드캐스트/폴링 혼합, 스케일아웃 시 Redis Pub/Sub 검토 문구 추가
- **기술 스택 문서화**
    - 스택 선정 이유(선택 근거/트레이드오프) 1~2줄씩 추가
    - Husky + lint-staged 적용 범위(pre-commit/pre-push) 확정
- **NCP 아키텍처 산출물 정리**
    - 아키텍처 다이어그램 최종본(요소별 역할 + 트래픽 흐름) 캡션 작성
    - ACG 규칙 요약(SSH/HTTPS/DB 접근 범위) 및 “DB 포트 미개방” 원칙 명시
- **인프라 후속**
    - ALB 헬스체크/타겟 그룹 설정 체크리스트 정리
    - 운영 안정화를 위한 최소 모니터링/로그 수집 방안 초안 작성

---

🧰 VIBR 기술 스택 선정 (Tech Stack)

<img width="604" height="660" alt="image" src="https://github.com/user-attachments/assets/95fb4712-014d-4053-b858-6da9b4716d84" />

☁️ NCP 인프라 아키텍처 설계도

<img width="934" height="688" alt="image" src="https://github.com/user-attachments/assets/8225ba82-1afa-402d-996e-51cc7a99013d" />
