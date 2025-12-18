# Homeground - 동네 커뮤니티 서비스

> **배포 URL**: https://frontend-three-lake-96.vercel.app
> **Backend API**: https://backend-production-3399.up.railway.app
> **테스트 계정**: ID: `test@test.com` / PW: `test1234`

## 📌 프로젝트 소개

동네 공간 예약 · 모임 일정 · 후기/질문 아카이브를 한 번에 다루는 커뮤니티 서비스입니다. 사용자는 동네 공간을 예약하고, 모임 일정을 관리하며, 후기와 질문을 공유할 수 있습니다.

- **개발 기간**: 2024.12.01 ~ 2024.12.18 (1차)
- **최근 개편**: 2025.12.08 Homeground 리포지셔닝 (프론트/인증/게시글 UX 정리) — [변경 기록](docs/CHANGELOG_HOMEGROUND.md)
- **검증 상태**: Docker Compose 기반 스모크 테스트 완료 — [검증 보고서](docs/VERIFICATION.md)
- **개발 인원**: 1인 (개인 프로젝트)

---

## 📚 문서 (docs/)

- [프로젝트 요약](docs/PROJECT_SUMMARY.md)
- [배포 및 실행 가이드](docs/DEPLOYMENT_GUIDE.md)
- [개선 사항 상세](docs/IMPROVEMENTS.md)
- [비동기 처리 가이드](docs/ASYNC_PROCESSING.md)
- [검증 보고서](docs/VERIFICATION.md)
- [디자인/UX 개편 메모](docs/DESIGN_IMPROVEMENTS.md)
- [Homeground 개편 변경 기록](docs/CHANGELOG_HOMEGROUND.md)
- [시연 영상 촬영 가이드](docs/VIDEO_RECORDING_GUIDE.md)

## 🔍 개선 사항

> 상세 내용: [개선 사항 상세](docs/IMPROVEMENTS.md) / [비동기 처리 가이드](docs/ASYNC_PROCESSING.md)

### 기존 코드의 문제점

| 문제점 | 개선 방법 |
|--------|----------|
| `orElseThrow()`로 모든 예외가 500 에러로 반환, 클라이언트가 원인 파악 불가 | Ktor StatusPages 기반 전역 예외 처리 시스템 구현 |
| LIMIT OFFSET 방식으로 페이지가 깊어질수록 성능 저하, 동기 방식으로 스레드 블로킹 | 커서 기반 무한 스크롤 + Kotlin Coroutines 비동기 처리로 Non-blocking 구현 |
| 부모-자식 관계만으로 댓글 관리, 2-Depth 제한 및 N+1 문제 | Path Model 기반 계층형 댓글로 무한 깊이 지원 |
| 댓글 삭제 시 자식 댓글 강제 삭제 또는 FK 오류 발생 | Soft/Hard Delete 조합한 재귀적 삭제 로직 구현 |
| 서비스 레이어에서만 검증, 라우트마다 중복 로직 | RequestValidation 플러그인으로 입력 선제 검증 |
| 댓글 트리 변환 시 중복 매핑, 정렬 불안정 | 입력 순서 유지하는 댓글 트리 빌더로 안정화 |

### 개선 결과

**개선 1: 전역 예외 처리 시스템**

- **개선 전**: 모든 예외가 500 Internal Server Error로 반환, 비즈니스/시스템 예외 구분 불가
- **개선 후**: `NotFoundException`, `BadRequestException`, `UnauthorizedException` 등 커스텀 예외 정의, StatusPages로 예외별 적절한 HTTP 상태 코드(400, 401, 403, 404, 409) 반환

```kotlin
sealed class BoardException(message: String) : Exception(message)
class NotFoundException(message: String = "리소스를 찾을 수 없습니다.") : BoardException(message)
```

**개선 2: 커서 기반 무한 스크롤 + 비동기 처리**

- **개선 전**: OFFSET 10,000 조회 시 ~500ms, 동기 방식으로 스레드 블로킹
- **개선 후**: `lastId` 커서로 항상 ~50ms 일정 성능, Coroutines로 Non-blocking 처리

```kotlin
suspend fun findAllWithCursor(lastId: Long?, size: Int = 20): List<ArticleListItem> {
    // lastId보다 작은 ID만 조회 → 항상 O(1) 성능
    if (lastId != null) { andWhere { Articles.id less lastId } }
}
```

**개선 3: Path Model 기반 계층형 댓글**

- **개선 전**: 2-Depth 제한, 전체 계층 조회 시 N+1 문제
- **개선 후**: Path 컬럼으로 무한 깊이 지원, LIKE 쿼리 1회로 전체 자식 조회

```
Path 예시:
- 최상위 댓글 (id=1): path = "", depth = 0
- 1의 답글 (id=5): path = "1", depth = 1
- 5의 답글 (id=12): path = "1/5", depth = 2
```

**개선 4: 재귀적 댓글 삭제 로직**

- **개선 전**: 자식 댓글 강제 삭제로 데이터 손실, 삭제 댓글 흔적 없음
- **개선 후**: 자식 있으면 Soft Delete("삭제된 댓글입니다"), 없으면 Hard Delete + 고아 부모 재귀 정리

```kotlin
if (childrenCount > 0) {
    commentRepository.softDelete(commentId)  // 자식 있으면 내용만 숨김
} else {
    commentRepository.hardDelete(commentId)  // 자식 없으면 완전 삭제
    recursivelyDeleteOrphanedParents(parentId)  // 부모도 검사
}
```

**개선 5: 요청 검증과 API 방어선**

- **개선 전**: 서비스 레이어 검증으로 라우트 중복, 쿼리 파라미터 방어 부족
- **개선 후**: RequestValidation으로 이메일/비밀번호/제목 등 선제 검증, `userIdOrThrow()` 확장으로 JWT 추출 일원화

**개선 6: 댓글 트리 빌더 안정화**

- **개선 전**: children/parent 매핑 중복, 정렬 불안정
- **개선 후**: 입력 순서 유지하는 childrenIndex 구축, 한 번 복사 후 재귀 조립

---

## ✨ 주요 기능

### 1. 사용자 인증
- 회원가입 / 로그인 / 로그아웃
- JWT 토큰 기반 인증 (24시간 유효)
- 인증 필요 API 보호

### 2. 게시글 관리
- 게시글 CRUD (작성/조회/수정/삭제)
- **커서 기반 무한 스크롤** (심화 기술)
- 작성자 본인만 수정/삭제 가능

### 3. 댓글 기능
- 댓글 CRUD
- **Path Model 계층형 댓글** (무한 깊이 대댓글)
- **재귀적 삭제** (Soft/Hard Delete 자동 처리)

### 4. 공간 예약 시스템
- 동네 공간 목록 조회 (공유주방/공방/회의실)
- 날짜/시간별 예약
- 내 예약 내역 관리

### 5. 모임 일정 관리
- 캘린더 기반 일정 조회
- 모임 일정 생성/참여

---

## 🛠️ 기술 스택

### Backend
- Kotlin 2.2.x
- Ktor 3.3.x (비동기 웹 프레임워크)
- Exposed ORM
- MySQL 8.0
- JWT 인증
- Coroutines (비동기 처리)

### Frontend
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS
- Axios
- Framer Motion

### Deployment
- **Backend**: Railway (Docker 기반)
- **Frontend**: Vercel
- **Database**: Railway MySQL

### Infrastructure
- Docker & Docker Compose
- HikariCP (커넥션 풀)
- Logback (로깅)

---

## 📂 프로젝트 구조

```
guenchan-pyeonga/
├── backend/
│   ├── src/main/kotlin/com/example/
│   │   ├── config/          # 설정 (DB, JWT, CORS, StatusPages)
│   │   ├── domain/
│   │   │   ├── article/     # 게시글 도메인
│   │   │   ├── comment/     # 댓글 도메인 (Path Model)
│   │   │   ├── user/        # 사용자 도메인
│   │   │   ├── place/       # 공간 도메인
│   │   │   ├── event/       # 일정 도메인
│   │   │   └── reservation/ # 예약 도메인
│   │   ├── util/            # 커스텀 예외, 확장 함수
│   │   └── Application.kt
│   ├── Dockerfile
│   └── build.gradle.kts
├── frontend/
│   ├── src/
│   │   ├── app/             # Next.js App Router 페이지
│   │   ├── components/      # 재사용 컴포넌트
│   │   └── lib/             # 유틸리티
│   └── package.json
├── docs/                    # 문서/가이드
├── docker-compose.yml       # 전체 스택 기동
└── README.md
```

---

## 🔗 API 명세

### 헬스 체크

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | 서버 헬스 체크 |

### 인증

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/signup` | 회원가입 |
| POST | `/api/auth/signin` | 로그인 |

### 게시글

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/articles?lastId={id}&size={size}` | 게시글 목록 조회 (커서 기반) |
| GET | `/api/articles/{id}` | 게시글 상세 조회 |
| POST | `/api/articles` | 게시글 작성 🔒 |
| PUT | `/api/articles/{id}` | 게시글 수정 🔒 |
| DELETE | `/api/articles/{id}` | 게시글 삭제 🔒 |

### 댓글

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/comments/article/{articleId}` | 댓글 목록 조회 (계층형) |
| POST | `/api/comments` | 댓글 작성 🔒 |
| DELETE | `/api/comments/{id}` | 댓글 삭제 (재귀적) 🔒 |

### 공간 (Spots)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/spots?size={size}` | 공간 목록 조회 |

### 모임 일정 (Events)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/events/weekly` | 주간 일정 조회 |
| GET | `/api/events?limit={limit}` | 일정 목록 조회 |
| GET | `/api/events/{id}` | 일정 상세 조회 |
| GET | `/api/events/calendar/month/{year}/{month}` | 월별 일정 조회 |
| GET | `/api/events/calendar/day/{year}/{month}/{day}` | 일별 일정 조회 |
| POST | `/api/events` | 일정 생성 |
| PUT | `/api/events/{id}` | 일정 수정 |
| DELETE | `/api/events/{id}` | 일정 삭제 |

### 예약 (Reservations)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/reservations` | 예약 생성 (선택: `X-User-Id` 헤더) |
| GET | `/api/reservations/{id}` | 예약 상세 조회 |
| GET | `/api/reservations/event/{eventId}` | 이벤트별 예약 조회 |
| GET | `/api/reservations/user/{userId}` | 사용자별 예약 조회 |
| GET | `/api/reservations/email/{email}` | 이메일로 예약 조회 |
| PATCH | `/api/reservations/{id}/status` | 예약 상태 변경 (`confirmed`/`cancelled`) |
| DELETE | `/api/reservations/{id}` | 예약 삭제 |

> 🔒 = 인증 필요 (JWT 토큰)

---

## 💻 로컬 실행 방법

> 자세한 실행/배포/트러블슈팅: [docs/DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md)

### 1. 레포지토리 클론
```bash
git clone https://github.com/heodongun/guenchan-pyeonga.git
cd guenchan-pyeonga
```

### 2. Docker Compose 실행 (권장)
```bash
docker compose up -d --build
# 또는 (구버전): docker-compose up -d --build
```
- Frontend: http://localhost:3000
- Backend API: http://localhost:8080
- Health Check: http://localhost:8080/health
- MySQL: localhost:3306

> Frontend의 `/api/*` 요청은 Next.js `rewrites()`로 `BACKEND_API_ORIGIN`(Docker Compose 기본값: `http://backend:8080`)에 프록시됩니다.

### 3. 개별 실행

#### Backend
```bash
cd backend

# 환경 변수 설정
export DB_URL="jdbc:mysql://localhost:3306/board_db?useSSL=false&allowPublicKeyRetrieval=true"
export DB_USER="board_user"
export DB_PASSWORD="boardpassword"
export JWT_SECRET="my-super-secret-jwt-key-change-in-production"
export JWT_ISSUER="board-api"
export JWT_AUDIENCE="board-users"

# 실행
./gradlew run
```
> 로컬 MySQL 설정에 따라 `DB_USER/DB_PASSWORD`는 조정이 필요할 수 있습니다. (Docker Compose 기본값: `board_user` / `boardpassword`)

#### Frontend
```bash
cd frontend

# 의존성 설치
npm install

# (권장) Next.js 프록시 사용: /api/** -> BACKEND_API_ORIGIN
cat > .env.local << 'EOF'
BACKEND_API_ORIGIN=http://localhost:8080
EOF

# 개발 서버 실행
npm run dev
```
> `NEXT_PUBLIC_API_URL`을 설정하면 백엔드를 직접 호출합니다. 이 경우 CORS 이슈가 생기면 [배포 및 실행 가이드](docs/DEPLOYMENT_GUIDE.md)의 문제 해결 섹션을 참고하세요.

---

## 🎥 시연 영상

- YouTube 링크: 추가 예정
- 촬영 가이드: [docs/VIDEO_RECORDING_GUIDE.md](docs/VIDEO_RECORDING_GUIDE.md)

---

## 📚 참고 자료

- [Ktor Documentation](https://ktor.io/docs/)
- [Exposed ORM](https://github.com/JetBrains/Exposed)
- [Next.js Documentation](https://nextjs.org/docs)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)

---

## 📝 라이선스

MIT License

---

## 👤 개발자

- **Name**: 허동운
- **GitHub**: [@heodongun](https://github.com/heodongun)
