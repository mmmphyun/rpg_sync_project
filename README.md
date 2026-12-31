# RPG Sync Project

> **마인크래프트 RPG 서버 데이터 동기화 디스코드 봇 및 FastAPI 직업 위키 웹 포털**  
> <em>본 프로젝트는 <strong>2026.04 - 2026.07 (4개월) 동안 1인 단독 설계·개발·운영한 실운영 서버 시스템(커뮤니티 유저 약 40명, 최대 동접 20명, 최대 90종 직업군 관리)</strong>입니다. 단일 노드(GCP Free Tier, 1GB RAM)와 대륙 간 네트워크 지연(GCP 미국 ↔ Supabase 한국, RTT 200ms) 환경에서 반복 조회의 인메모리 전환과 비동기 프로세스 격리로 시스템 병목을 완화했습니다.</em>

---

## 핵심 실측 성과

| 핵심 검증 영역 | 개선 전 | 적용 후 | 실측 수치 및 측정 조건 |
|---|---|---|---|
| **물리적 RTT 200ms 극복** | 405.66ms | **16.18ms** (Redis Fast Path) | `405.66ms -> 243.41ms -> 16.18ms` (**96.0% 단축**, `2.47 -> 61.78 RPS`) |
| **이벤트 루프 동결 방지** | 206.04ms (지터) | **14.64ms** (지터) | **하트비트 지터 92.9% 억제**, 병렬 10건 `2.495s -> 0.358s` (85.7% 단축) |
| **경합 동시성 무결성** | 경쟁 상태 발생 | **동시 20건 중 1건 승인 / 19건 차단** | Redis 15초 Safe TTL 단발 분산 락으로 운영진 중복 승인 방지 |
| **원격 소켓 단절 복구** | 비정상 종료 | **강제 단절 6회 주입 시 6/6건 전건 자동 복구 (479.26ms 이내)** | `putconn(close=True)` 소켓 폐기 및 `@db_retry` 재연결 자가 치유 |
| **신규 유저 온보딩** | 30분 이상 (구두 안내) | **5분 이내** (셀프서비스) | **온보딩 83.3% 절감** (웹 가이드 + 매직링크 자동 역할 부여) |

> *상단 지연·처리량·동시성·복구 수치는 로컬 Docker 재현 환경(`docker-compose.dev.yml`)에서 RTT 200ms 지연, `pg_terminate_backend` 6회 강제 단절, 20코루틴 경합을 주입해 계측한 결과입니다. 온보딩 시간 단축은 `2026.04 - 2026.07` 실운영 기간 운영진 구두 안내 흐름 대비 셀프서비스 전환 기준입니다.*

---

## 시스템 아키텍처

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/images/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="public/images/architecture-light.svg">
    <img alt="시스템 아키텍처 다이어그램" src="public/images/architecture-light.svg" width="100%">
  </picture>
</p>

---

## 웹 포털 사용자 흐름 및 화면 (UI Showcase)

**사용자 흐름**: `1. 메인 포털 (index.html)` -> `2. 신규 유저 온보딩 가이드 (guide.html)` -> `3. 직업·스킬 위키 (jobs.html)` -> `4. 공지사항 타임라인 게시판 (board.html)`

> *아래 4장의 화면은 외부 실서버(Discord, Supabase)를 분리한 로컬 격리 환경에서 가상 더미 데이터(`테스트용사`, 가상 직업 10종, 샘플 공지 5건)로 `1440x900` 해상도 캡처한 결과입니다. 실운영 유저 닉네임, Discord ID, 이메일, 실서버 IP/도메인, 실토큰은 포함하지 않았습니다.*

<table width="100%">
  <thead>
    <tr>
      <th width="50%" align="center">1. 메인 포털 (<code>index.html</code>)</th>
      <th width="50%" align="center">2. 신규 유저 온보딩 가이드 (<code>guide.html</code>)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" align="center"><img src="public/images/screenshots/01-home.png" alt="메인 포털 화면" width="100%"></td>
      <td width="50%" align="center"><img src="public/images/screenshots/02-onboarding-guide.png" alt="신규 유저 온보딩 가이드 화면" width="100%"></td>
    </tr>
    <tr>
      <td width="50%" valign="top"><code>GET /api/v1/dashboard/main</code> 통합 Redis 캐시(<code>cache:main_page:all</code>) 및 <code>asyncio.gather</code> 병렬 DB 조회와 <code>mcstatus</code> 60초(오프라인 120초) 인메모리 캐시를 적용했습니다. <code>renderSkeletons()</code> 스켈레톤 UI, API 실패 시 <code>retryDashboardLoad</code> 에러·재시도 UI, 외부 <code>Swiper</code> 미로드 정적 폴백(<code>.swiper-fallback-active</code>)으로 200ms 원격 지연 환경의 체감 UX를 보완했습니다.</td>
      <td width="50%" valign="top">5분 만료 1회용 매직링크를 DB 트랜잭션 내에서 <code>SELECT</code> 후 <code>DELETE</code> 폐기하고, 7일 만료 <code>HttpOnly</code>/<code>Secure</code>/<code>SameSite=Strict</code> JWT 쿠키를 발급합니다. 6탭 열람·수칙 동의·서약 후 DB 선영속화와 Redis Pub/Sub 역할 부여로 온보딩을 <strong>30분 이상 -&gt; 5분 이내 (83.3% 절감)</strong>로 단축했습니다.</td>
    </tr>
    <tr>
      <th width="50%" align="center">3. 직업·스킬 위키 (<code>jobs.html</code>)</th>
      <th width="50%" align="center">4. 공지사항 타임라인 게시판 (<code>board.html</code>)</th>
    </tr>
    <tr>
      <td width="50%" align="center"><img src="public/images/screenshots/03-jobs-wiki.png" alt="직업 및 스킬 위키 화면" width="100%"></td>
      <td width="50%" align="center"><img src="public/images/screenshots/04-notice-board.png" alt="공지사항 타임라인 게시판 화면" width="100%"></td>
    </tr>
    <tr>
      <td width="50%" valign="top">Redis Fast Path(<code>405.66ms -&gt; 243.41ms -&gt; 16.18ms</code>, 96.0% 단축, <code>2.47 -&gt; 61.78 RPS</code>), Jinja2 JSON 주입(<code>jobs_data | tojson</code>) 및 가변 필드 <code>escapeHTML</code>, Pure ASGI <code>SecurityMiddleware</code> CSRF <code>HTTP 403</code> 사전 차단을 결합했습니다. 슬라이드오버 열림 시 리뷰 API 선제 프리패칭(<code>currentJobReviewsPromise</code>)과 <code>POST</code> 200 OK 확정 후 목록 로컬 DOM 갱신(평균 평점은 비동기 재조회)을 수행합니다.</td>
      <td width="50%" valign="top">Discord 공지 단방향 동기화 마크다운 본문을 <code>marked.js</code>와 <code>DOMPurify</code> 3.0.9로 XSS 살균 처리합니다(<code>board.html</code>, <code>tips.html</code> 공통). 페이지·태그별 Redis 24시간 캐시와 변경 시 핵심 3개 키(<code>main_page</code>, 1페이지 기본 목록) 무효화를 적용하고, 관리자 수정·삭제 <code>200 OK</code> 확정 후 <code>GET</code> 재조회 없이 로컬 DOM을 직접 갱신합니다(<code>board.js</code>).</td>
    </tr>
  </tbody>
</table>

---

## 개발 배경 및 문제 정의

* **정보 파편화 해소와 하드코딩 프로토타입의 유지보수 한계 극복**:
  * 80여 종에 달하는 직업군 정보가 디스코드 채널에 흩어져 신규 유저의 탐색 피로가 컸습니다.
  * 커뮤니티 내부에서 정적 웹 위키 프로토타입(JavaScript 객체 내 직업 데이터 하드코딩 구조)을 1차로 시도했으나, 밸런스 패치 때마다 소스 코드 수정과 Git 재배포가 필요해 업데이트가 정체되었습니다.
  * 이를 데이터베이스 중심 아키텍처로 재설계하여, 운영진이 디스코드에 텍스트를 작성하면 봇 파서가 DB와 웹 위키 캐시에 실시간 자동 반영하는 단방향 동기화 파이프라인을 구축했습니다.
* **조직 변화 관리와 Discord 중심 단일 진실 공급원 설계**:
  * 별도 웹 관리자 콘솔을 도입하면 운영진이 Discord에서 논의한 내용을 웹 폼에 다시 옮겨 적는 도구 전환 피로와 휴먼 에러가 발생합니다.
  * 운영진의 기존 업무 흐름을 유지하기 위해 Discord 채널을 단일 진실 공급원(SSOT)으로 두고, 봇 파서가 PostgreSQL과 웹 위키로 데이터를 전파하도록 설계했습니다.
* **운영 중 추가 기능 확장 (화이트리스트 연동 및 심사 자동화)**:
  * 운영 중 운영진 요청에 따라 디스코드 음성 채널 접속자만 인게임에 입장할 수 있도록 제한하는 기능을 추가했습니다.
  * 디스코드 모달 입력, PaperMC 플러그인, Redis 연동을 결합해 유저 심사와 실시간 화이트리스트 반영을 자동화했습니다.
* **1인 개발 방식 및 AI 도구 활용 경계**:
  * 1인 단독으로 아키텍처 설계·구현·운영을 수행하며, 반복 보일러플레이트와 프론트엔드 초안 작성에 AI 코딩 도구를 보조적으로 활용했습니다.
  * 자동 생성 코드에서 드러난 SQLi, XSS, 네트워크 지연, 동시 클릭 경쟁 상태는 직접 리팩토링하고 로컬 Docker 부하·결함 주입 스크립트로 실측 검증했습니다.

---

## 실운영 규모 및 인프라 제약 (실운영 vs 로컬 재현 분리)

### 실운영 환경 (`2026.04 - 2026.07`, 4개월)
* **운영 타임라인**: 2026년 4월 개발 착수 및 내부 프로토타입 온보딩 위키 가동 -> 프론트엔드 개편 및 커뮤니티 공개 -> 2026년 7월 서비스 정상 종료
* **운영 인력 및 커뮤니티 규모**:
  * **엔지니어링**: 1인 단독 설계·개발·운영 (AI 코딩 도구 보조 활용, 부하·보안 직접 검증)
  * **운영진**: 5-6명 (신규 유저 심사 및 접속 사유 우회 승인·거절 권한 동시 행사)
  * **디스코드 커뮤니티 유저**: 약 40명
  * **최대 동시 접속자**: 20명
  * **관리 직업 데이터셋**: 최대 약 90종 (스토리 내 등장인물 기반 직업군)
* **네트워크 경계 보안 및 사설 터널링**:
  * 인게임 마인크래프트 서버는 고정·공인 IP가 없는 비개발자 운영자의 개인 PC에서 구동되었습니다.
  * 공유기 포트포워딩 시 발생하는 외부 무차별 대입 공격 위험을 줄이기 위해 WireGuard 기반 가상 사설 메쉬 VPN인 Tailscale을 구성하여, 공인 포트 노출 없이(공인 포트 0개) 클라우드 VM과 암호화 터널로 연동했습니다.
* **인프라 제약과 무비용 운영**:
  * **호스트 인프라**: GCP Compute Engine Free Tier `e2-micro` (vCPU 2개, **1.0GB RAM**, 미국 오리건 리전)
  * **원격 데이터베이스**: Supabase PostgreSQL 15 (서울 리전, 미국 ↔ 한국 물리적 RTT 200ms)
  * **월 인프라 청구 비용**: **0원 (월 10원 미만)** — GCP 무료 티어와 Supabase 프리 티어를 조합해 도메인 구입비 외 순수 클라우드 유지 비용 0원을 유지했습니다.
* **웹 포털 구축 및 트래픽 수용**:
  * 인게임 미접속 외부 유저에게 **직업 위키 웹 포털**을 제공해 신규 유입과 셀프서비스 온보딩 접근성을 확보했습니다.
  * SEO 메타데이터와 Cloudflare CDN 캐싱을 결합해 외부 유입 트래픽을 수용했습니다.

### 로컬 재현 벤치마크 환경 (`docker-compose.dev.yml`)
* 2026년 7월 서비스 종료로 클라우드 자원을 회수한 뒤, 동일 스키마(`init.sql`)와 컨테이너(`postgres:15-alpine`, `redis:7-alpine`, `FastAPI`)를 로컬 Docker Compose에 기동해 아래 5대 도메인 벤치마크를 재현·계측했습니다.

---

## 5대 도메인 벤치마크 실증 결과

로컬 Docker 인프라(`postgres:15-alpine`, `redis:7-alpine`, `FastAPI`)에 부하와 결함을 주입해 계측한 결과입니다.

| 벤치마크 항목 | 핵심 검증 주제 | 실측 조건 및 부하 구성 | 상세 보고서 |
|---|---|---|---|
| **Part 1. 네트워크 & DB** | RTT 200ms 극복과 커넥션 풀 자가 치유 | `data.js` 71종 무작위 질의, RTT 200ms 모의 주입, `pg_terminate_backend` 6회 강제 종료 | [`PART1_CONNECTION_POOL.md`](portfolio/benchmarks/PART1_CONNECTION_POOL.md) |
| **Part 2. 동시성 & 락** | 비동기 이벤트 루프 격리와 Safe TTL 분산 락 | 50ms 주기 WebSocket 하트비트 지터 계측, 동일 키 20개 코루틴 동시 경합 | [`PART2_EVENT_LOOP_AND_LOCK.md`](portfolio/benchmarks/PART2_EVENT_LOOP_AND_LOCK.md) |
| **Part 3. 웹 보안** | Pure ASGI 미들웨어와 도메인 경계 보호 | 보안 헤더 6종 주입, HSTS 로컬 배제, CSRF Origin 경계 검증, Redis SlowAPI | [`PART3_WEB_SECURITY.md`](portfolio/benchmarks/PART3_WEB_SECURITY.md) |
| **Part 4. 데이터 무결성** | 비정형 텍스트 정형화와 일괄 적재 파이프라인 | 디스코드 포스트 계층형 버퍼 파싱, `jobs` 100회 일괄 UPSERT, JSONB 템플릿 | [`PART4_DATA_INTEGRITY_AND_PARSER.md`](portfolio/benchmarks/PART4_DATA_INTEGRITY_AND_PARSER.md) |
| **Part 5. 분산 이벤트** | 크로스 플랫폼 이벤트 브로커와 봇 순단 사후 대사 | Redis Pub/Sub 종단간 지연시간 계측, 봇 오프라인 순단 시 20건 사후 대사 | [`PART5_DISTRIBUTED_PUBSUB.md`](portfolio/benchmarks/PART5_DISTRIBUTED_PUBSUB.md) |

---

## 핵심 엔지니어링 전략 및 구현 원리

### 1. 물리적 네트워크 지연(RTT 200ms) 극복과 자가 치유 커넥션 풀
* **문제 상황**: 미국 리전(GCP VM)과 한국 리전(Supabase PG) 간 RTT 200ms 환경에서 쿼리 직전 `SELECT 1` 확인은 호출마다 400ms 이상의 지연을 누적시켰습니다. Supabase가 유휴 연결을 끊을 때 클라이언트 메모리 플래그(`conn.closed`)가 `0`으로 남아 런타임 쿼리 오류가 발생했습니다.
* **해결 방식**:
  * `SELECT 1` 사전 검증을 제거하고 커널 레벨 TCP Keepalive(`keepalives_idle=30`, `interval=10`, `count=5`)를 적용해 세션을 유지했습니다.
  * `get_connection()` 및 각 DB 함수 예외 처리에서 끊긴 소켓을 풀에서 폐기(`putconn(close=True)`)하고, `@db_retry(max_retries=2)` 데코레이터가 `psycopg2.OperationalError`·`DatabaseError` 발생 시 재연결·재시도(최대 2회 재시도, 총 3회 시도; 벤치마크는 1회 재시도 조건)하도록 구성했습니다.
  * 반복 조회되는 유저·직업(최대 90종) 데이터를 Redis에 캐싱하여 인메모리 Fast Path로 전환했습니다.
* **성과**:
  * 일반 쿼리 평균 지연시간이 **`405.66ms -> 243.41ms`(약 40.0% 단축)**로 감소했습니다.
  * Redis Fast Path 적용 시 **`16.18ms`(96.0% 단축)** 및 처리량 **`2.47 -> 61.78 RPS`**를 기록했습니다.
  * `pg_terminate_backend` 기반 **강제 단절 6회 주입 시 6/6건 전건 자동 복구 (479.26ms 이내)**를 확인했습니다.

### 2. 이벤트 루프 기아 방지와 ThreadPoolExecutor 격리
* **문제 상황**: `discord.py`는 단일 비동기 이벤트 루프 기반이라 동기식 `psycopg2` 쿼리가 루프를 200ms 이상 점유하면 게이트웨이 하트비트가 지연되어 `1006 Connection Closed` 재연결 루프가 발생합니다.
* **해결 방식**:
  * 메인 이벤트 루프에 전용 `ThreadPoolExecutor(max_workers=20)`를 지정하고, 동기 DB I/O 작업을 `await asyncio.to_thread`로 위임해 별도 스레드로 격리했습니다.
* **성과**:
  * 병렬 10건 DB 쿼리 부하 환경에서 하트비트 최대 지터를 **`206.04ms -> 14.64ms`(92.9% 억제)**로 낮췄습니다.
  * 전체 처리 소요 시간을 **`2.495s -> 0.358s`(85.7% 단축, 27.94 RPS)**로 단축했습니다.

### 3. 1GB RAM 단일 노드 환경의 15초 Safe TTL 경량 분산 락
* **문제 상황**: 여러 운영진이 디스코드 채널에서 유저 접속 사유 우회(`ReasonBypassView`) 승인·거절 버튼을 동시에 클릭하면 중복 처리 경쟁 상태가 발생할 수 있습니다. 1GB RAM 단일 VM에서 Redlock이나 백그라운드 Watchdog을 띄우면 메모리 부담이 컸습니다.
* **해결 방식**:
  * 단일 Redis 노드의 원자적 명령어 `SET key val EX 15 NX`를 채택했습니다. 임계 구역 처리 시간(약 50ms) 대비 300배 여유를 둔 15초 Safe TTL을 설정하고 처리 완료 시 명시적으로 `DEL`합니다.
* **성과**:
  * 동일 키 20개 세션 동시 경합 테스트에서 **동시 20건 중 1건 승인 / 19건 차단**으로 중복 실행을 방지했습니다.

### 4. Pure ASGI 미들웨어 웹 보안과 IP 기반 트래픽 제어
* **문제 상황**: 외부 불특정 다수가 접속하는 직업 위키 특성상 크롤링·비정상 트래픽 및 CSRF 시도가 유입될 수 있습니다. Cloudflare 프록시 뒤에서 실제 클라이언트 IP를 식별하지 못하면 레이트 리미팅이 단일 프록시 IP로 뭉칩니다.
* **해결 방식**:
  * Pure ASGI `SecurityMiddleware`를 구현해 보안 헤더 6종(`X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `X-Process-Time`)을 주입하고, `localhost`/`127.0.0.1` 요청에서는 HSTS를 배제했습니다.
  * 상태 변경 요청(`POST`, `PUT`, `PATCH`, `DELETE`)의 `Origin`/`Referer` 도메인 경계를 검사해 비신뢰 출처는 `HTTP 403`으로 사전 차단했습니다.
  * `cf-connecting-ip` 헤더를 기준으로 Redis 연동 SlowAPI 레이트 리미팅을 적용하고, 게시판·팁 마크다운 렌더링에는 `DOMPurify` 3.0.9 살균을 결합했습니다.
* **성과**:
  * 위키·게시판 페이지(`/jobs`, `/tips`, `/notice`, `/event`, `/board`)에 `30/min` SlowAPI 레이트 리미팅(`/guide`는 `20/min`, `/api/v1/auth/verify`는 `5/min`, 목록 API는 `60/min`)을 적용했습니다.
  * 보안 헤더 6종 전건 주입을 확인했고, 변조 `Origin` 3종을 `HTTP 403`으로, 임계치(`30/min`) 초과 요청을 `HTTP 429`로 차단했습니다.

### 5. Redis Pub/Sub 이벤트 브로커와 연결 단절 시 사후 상태 대사
* **문제 상황**: 마인크래프트 서버·웹 포털과 디스코드 봇 간 실시간 이벤트 동기화에 Fire-and-Forget 특성의 Redis Pub/Sub을 사용하면 봇 순단 시 메시지가 유실될 위험이 있습니다.
* **해결 방식**:
  * Redis Pub/Sub은 실시간 통지 통로로만 사용하고, 최종 상태 원천(SSOT)은 PostgreSQL에 두었습니다.
  * 실운영 봇 `on_ready`는 음성 접속자 캐시 예열과 `ReasonBypassCog.on_ready_recovery_check`를 수행하며, 별도 벤치마크(`tests/benchmark_pubsub.py`)에서는 DB 선영속화(`users.is_guide_completed`) 후 봇 오프라인 순단 누락분을 단일 대사 쿼리로 일괄 복구하는 패턴을 검증했습니다.
* **성과**:
  * 벤치마크에서 봇 오프라인 상태에서 유입된 **오프라인 대사 20건을 23.58ms 이내에 20/20건 전건 복구**했습니다(실시간 전달 평균 1.42ms).

### 6. Discord 3초 인터랙션 타임아웃 방어와 비동기 온보딩 파이프라인
* **문제 상황**: 신규 유저 온보딩 시 Mojang 외부 계정 검증 API와 대륙 간 원격 DB 쓰기가 직렬 결합되면 Discord 게이트웨이의 3초 인터랙션 제한 시간을 초과해 응답이 끊겼습니다.
* **해결 방식**:
  * 모달 제출 즉시 `interaction.response.defer(ephemeral=True)`를 호출해 3초 타임아웃을 선제 방어했습니다.
  * 전역 `aiohttp.ClientSession` 풀링으로 재연결 오버헤드를 줄이고, Redis 기반 3회 오입력 잠금과 **5분 만료 1회용 매직링크(DB 트랜잭션 내 `SELECT` 후 `DELETE` 폐기) + 7일 만료 `HttpOnly`/`Secure`/`SameSite=Strict` JWT 쿠키 기반 웹 가이드 서약**을 결합했습니다.
* **성과**:
  * 외부 API 지연 상황에서도 타임아웃 실패를 억제하고, 신규 유저 온보딩을 **30분 이상 구두 안내 -> 5분 이내 셀프서비스(83.3% 절감)**로 전환했습니다.

---

## 장애 관제 및 서비스 종료 아카이빙

### 1. 실시간 디스코드 도커 로그 관제
* **배경**: 1GB 단일 VM에서 별도 로깅 스택을 상주시키기 어려웠고, 장애 시마다 SSH로 `docker logs`를 확인하는 절차는 대응 속도가 느렸습니다.
* **구현**: Discord 메시지 최대 길이(2,000자) 한도에 맞춰 트레이스백을 잘라 관리자 전용 관제 채널로 실시간 전송해, 별도 모니터링 스택 없이 모바일·데스크톱에서 예외와 `@db_retry` 로그를 즉시 확인했습니다.

### 2. 서비스 정상 종료 및 콜드 아카이빙 파이프라인 ([`db_backup.py`](db_backup.py))
* **배경**: 2026년 7월 서비스 종료 시 운영 데이터를 유실 없이 보존하기 위해 정적 콜드 아카이빙 파이프라인을 구축했습니다.
* **구현**: Cloudflare R2 도메인 정규식 필터링으로 검증된 정적 이미지만 선별 다운로드하고, `DateTimeEncoder` 직렬화로 PostgreSQL 관계형 테이블·JSONB 필드를 덤프해 `public/archive/`로 백업 전환했습니다.

---

## 프로젝트 구조

```
rpg_sync_project/
├── plugins/                # 마인크래프트 인게임 동기화 플러그인 서브모듈 (rpg_sync_plugin)
├── src/
│   ├── bot/                # Discord.py 봇 메인 (이벤트 루프, Cogs, 스레드 풀 격리)
│   │   ├── cogs/           # 도메인별 Cog (auth, board, jobs, system, users)
│   │   └── utils/          # 계층형 버퍼 텍스트 파서, S3 클라이언트, 권한 체크
│   ├── database/           # PostgreSQL 커넥션 풀 (@db_retry 자가 치유) 및 Redis 캐시 계층
│   └── web/                # FastAPI 웹 포털 (직업 위키, Pure ASGI 보안 미들웨어, SlowAPI, SSR)
│       ├── routers/        # 인증, 대시보드, 직업 위키, 게시판, 팁, 서버 상태 라우터
│       └── templates/      # Jinja2 서버사이드 렌더링 템플릿
├── public/                 # 정적 자산 및 다이어그램/스크린샷
│   └── images/
│       ├── architecture-light.svg
│       ├── architecture-dark.svg
│       └── screenshots/    # UI Showcase 캡처 (가상 더미 데이터, 1440x900)
│           ├── 01-home.png
│           ├── 02-onboarding-guide.png
│           ├── 03-jobs-wiki.png
│           └── 04-notice-board.png
├── portfolio/              # 포렌식 개발 로그, 아키텍처 백서, 트러블슈팅 가이드
│   ├── benchmarks/         # 5대 도메인별 벤치마크 실증 보고서 (Part 1 - Part 5)
│   └── TROUBLESHOOTING.md  # 실제 발생 장애 및 4대 핵심 트러블슈팅 케이스
├── tests/                  # 재현 가능한 벤치마크 계측 스크립트 5종
├── db_backup.py            # 서비스 종료 시 R2 이미지 백업 및 DB JSON 덤프 스크립트
├── docker-compose.yml      # 프로덕션 컨테이너 정의
├── docker-compose.dev.yml  # 로컬 실증용 DB & Redis 인프라 정의
├── init.sql                # PostgreSQL 15 초기 스키마 및 인덱스 정의
└── requirements.txt
```

### 인게임 플러그인(`plugins/rpg_sync_plugin`) 모듈 관리 및 아카이빙
* **로컬 빌드 환경과 사후 아카이빙**:
  * 운영 당시 PaperMC 서버 디렉터리에서 로컬 빌드로 jar 아티팩트를 직접 배치했기 때문에 별도 원격 저장소 이력을 남기지 않았습니다.
  * 서비스 종료 후 포트폴리오 정리 과정에서 독립 저장소([mmmphyun/rpg_sync_plugin](https://github.com/mmmphyun/rpg_sync_plugin))로 분리하여 서브모듈로 등록했습니다.
  * 커밋 이력은 단일 커밋이지만, 2026년 4-6월에 작성된 본 저장소의 Redis 발행/구독 채널 규약, `init.sql` 유저 테이블 구조, 접속 사유 우회 분산 락 로직과 맞물려 실서버에서 함께 구동된 코드입니다.

---

## 핵심 트러블슈팅 사례 요약

상세 트러블슈팅 로그와 코드 해결책은 [`portfolio/TROUBLESHOOTING.md`](portfolio/TROUBLESHOOTING.md)에서 확인할 수 있습니다.

1. **Supabase 유휴 연결 강제 종료와 `conn.closed` 감지 불가**
   * *원인*: 원격 프록시가 소켓을 비정상 종료했을 때 클라이언트 메모리 플래그(`conn.closed`)가 `0`으로 남아 장애 감지를 우회했습니다.
   * *해결*: `@db_retry` 데코레이터를 적용해 `OperationalError`·`DatabaseError` 발생 시 끊긴 소켓을 폐기하고 재연결해 재시도하는 자가 치유 체계를 구축했습니다(강제 단절 6회 주입 시 6/6건 복구).
2. **동기 I/O 쿼리로 인한 Discord Gateway Heartbeat Starvation**
   * *원인*: 200ms RTT DB 쿼리가 단일 비동기 이벤트 루프를 블로킹해 하트비트 전송 누락과 `1006` 연결 끊김이 발생했습니다.
   * *해결*: 메인 루프에 전용 `ThreadPoolExecutor(max_workers=20)`를 할당하고 `asyncio.to_thread`로 위임해 하트비트 최대 지터를 `206.04ms -> 14.64ms`(92.9% 억제)로 낮췄습니다.
3. **AI 생성 코드 수용 시 발생한 웹 보안 취약점 (SQLi & DOM XSS)**
   * *원인*: 초기 프로토타입에서 f-string 쿼리와 CSR 구조가 섞여 보안 취약점이 노출되었습니다.
   * *해결*: 전체 DB 쿼리에 파라미터 바인딩을 강제하고, 직업 위키는 Jinja2 JSON 주입(`jobs_data | tojson`) + 가변 필드 `escapeHTML`, 게시판·팁 마크다운 본문은 `DOMPurify` 3.0.9 살균으로 전환해 공격 표면을 줄였습니다.
4. **1GB RAM VM 환경에서 유저 사유 우회 중복 클릭 경쟁 상태**
   * *원인*: 여러 운영진이 동일 유저의 접속 사유(`ReasonBypassView`)를 동시에 승인·거절할 때 경쟁 상태가 발생했습니다.
   * *해결*: 별도 Watchdog 프로세스 없이 15초 Safe TTL 단발 분산 락(`SET key val EX 15 NX`)을 도입해 동시 20건 경합 중 1건 승인 / 19건 차단을 검증했습니다.

---

## 심층 엔지니어링 의사결정 로그 (기술 블로그 시리즈)

시스템 기획부터 분산 인프라 구축, 웹 보안 점검, 운영 장애 해결까지의 상세 기록입니다.

| 편차 | 주제 | 핵심 내용 | 의사결정 로그 링크 |
|---|---|---|:---:|
| **Part 1** | 아키텍처 & SSOT | 디스코드 중심 단일 진실 공급원 및 제로 코스트 분산 아키텍처 설계 | [포스트 보기](https://mmmphyun.github.io/security-agent-toolkit/blog/proj-rpg-sync-project-01-problem-definition-and-architecture/) |
| **Part 2** | 분산 연동 & 옵저버빌리티 | Tailscale 사설망 연동, Redis Pub/Sub, 관제 알림 체계 | [포스트 보기](https://mmmphyun.github.io/security-agent-toolkit/blog/proj-rpg-sync-project-02-troubleshooting-and-collaboration/) |
| **Part 3** | 풀스택 웹 보안 | XSS 무해화, 순수 ASGI 보안 미들웨어, HSTS 락아웃 방어 | [포스트 보기](https://mmmphyun.github.io/security-agent-toolkit/blog/proj-rpg-sync-project-03-fullstack-security-hardening/) |
| **Part 4** | 비동기 온보딩 | 3초 인터랙션 타임아웃 격리, 선제 defer, 세션 풀링 | [포스트 보기](https://mmmphyun.github.io/security-agent-toolkit/blog/proj-rpg-sync-project-04-external-api-and-async-onboarding/) |
| **Part 5** | 데이터 엔지니어링 | 비정형 마크다운 정형화, 계층형 컨텍스트 파서, 일괄 적재 | [포스트 보기](https://mmmphyun.github.io/security-agent-toolkit/blog/proj-rpg-sync-project-05-state-machine-parser-and-bulk-sync/) |
| **Part 6** | 실용적 엔지니어링 타협 | 1GB RAM & RTT 200ms 물리적 제약 속 4가지 실용 타협 | [포스트 보기](https://mmmphyun.github.io/security-agent-toolkit/blog/proj-rpg-sync-project-06-pragmatic-engineering-compromises/) |

---

## 로컬 재현 및 벤치마크 실행 방법

> **인프라 자원 회수 및 로컬 재현성 안내**:  
> 2026년 7월 서비스 운영이 정상 종료됨에 따라 클라우드 자원은 모두 회수했습니다. 시스템 구성과 성능 측정은 아래 개발용 도커 환경(`docker-compose.dev.yml`)과 초기 스키마(`init.sql`)로 로컬에서 재현할 수 있습니다.

```powershell
# 1. 로컬 테스트 인프라 기동 (PostgreSQL 15 & Redis 7)
docker compose -f docker-compose.dev.yml up -d db redis

# 2. Part 1: 커넥션 풀 자가 치유 및 레이턴시 벤치마크 실행
uv run --with psycopg2-binary --with redis --with python-dotenv python tests/benchmark_connection.py

# 3. Part 2: 이벤트 루프 격리 및 Safe TTL 분산 락 동시성 벤치마크 실행
uv run --with psycopg2-binary --with redis --with python-dotenv python tests/benchmark_event_loop.py

# 4. Part 3: 웹 보안 미들웨어 및 레이트 리미팅 벤치마크 실행
docker compose -f docker-compose.dev.yml up -d api
uv run --with httpx --with pytest python tests/benchmark_web_security.py

# 5. Part 4: 계층형 버퍼 파서 및 벌크 UPSERT 벤치마크 실행
uv run --with psycopg2-binary --with python-dotenv python tests/benchmark_data_integrity.py

# 6. Part 5: 크로스 플랫폼 Pub/Sub 및 사후 대사 벤치마크 실행
uv run --with redis --with psycopg2-binary --with python-dotenv python tests/benchmark_pubsub.py

# 7. 인프라 종료
docker compose -f docker-compose.dev.yml stop
```
