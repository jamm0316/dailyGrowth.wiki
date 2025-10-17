> [!note]
> ## 요약
> 1. 현상: 소셜 로그인 직후 `/auth/me`가 401 error 발생. <br>
>    <img width="600" height="90" alt="image" src="https://github.com/user-attachments/assets/74308607-1015-4352-9f33-4061ce7dc2d8" />
> 2. 원인: `/callback`에서 사용자 INSERT가 커밋되기 전, 프론트가 `/auth/me`를 더 빠르게 호출.
> 3. 결정: 백엔드 트랜잭션 정책 변경 대신, 프론트에서 첫 1회만 인증 체크를 건너뛰는 2-Mode 로직 도입.
> 4. 효과: 401 재현 불가, 플로우 단순화
<br>
<br>

## 1. 배경/환경
- FE: React + Vite, 쿠키 기반 인증(Access/Refresh), withCredentials: true
- BE: Spring Boot 3.5.4, @Transactional 기반 회원가입 + 로그인, JPA/MySQL, Redis(Refresh Token)
- 인증 흐름: OAuth provider → `/callback/{provider}` → 쿠키 Set → 프론트 Redirect → `/auth/me`

> 참고 이미지
<table>
  <tr>
    <th>기존 흐름</th>
    <th>개선된 흐름</th>
  </tr>
  <tr>
    <td>
      <img width="580" height="685" alt="image" src="https://github.com/user-attachments/assets/7d6a1803-e36a-4333-bd13-8c3956b0173f" />
    </td>
    <td>
      <img width="580" height="685" alt="image" src="https://github.com/user-attachments/assets/39e6cb75-0cb2-4dc0-bbac-bab6b422a4e0" />
    </td>
  </tr>
</table>
<br>
<br>

## 2. 증상
- 증상: 첫 방문 사용자가 로그인 버튼 클릭 후 `/auth/me`가 401 error가 발생하며 `/dashboard` 페이지로 넘어가지 않는 현상 발생
- 관찰
  - 회원가입이 제대로 되지 않아 Cookie가 생성되지 않았는지 확인.
  - DevTools Application → Cookies에 access_token, refresh_token 존재<br>
    <img width="580" height="181" alt="image" src="https://github.com/user-attachments/assets/8d8adfb8-078a-4293-be8b-8e6073733fc0" />
  - 요청을 보낼 때 Cookie 헤더에 access_token을 포함하지 않는지 확인.
  - Network 탭 → /auth/me  → Request Headers 탭에 access_token 존재<br>
    <img width="580" height="187" alt="image" src="https://github.com/user-attachments/assets/b082e280-bc6d-4800-a484-f77e77f57e1a" />
  - 서버 로그에서 `UsernameNotFoundException` 발생
- 증상 요약

  항목 | 관찰
  -- | --
  쿠키 저장 | OK (access/refresh 보임)
  /auth/me 헤더 | OK (쿠키 첨부됨)
  서버 | User 조회 실패(존재하지 않음)
  브라우저 | 401 → 로그인 화면으로 리다이렉트
<br>
<br>

## 3. 시나리오 & 가설
### 3-1. 시나리오
1. 브라우저가 `/callback` 리다이렉트를 받고 프론트 앱 로드
2. 프론트가 즉시 `/auth/me` 호출
3. 동시에 백엔드는 `/callback` 트랜잭션 커밋 이전 상태
4. `auth/me`가 먼저 DB에 도착 → 사용자 미존재 → 401 발생

### 3-2. 가설
- Spring의 `@Transactional`은 메서드 종료 시점에 커밋
- `sendRedirect()`는 커밋 보장 지점이 아님 → 프론트가 먼저 움직일 창(window) 존재.
- 기존 흐름 시퀀스
```mermaid
sequenceDiagram
  participant B as Browser
  participant F as Frontend (React)
  participant S as Backend (Spring)
  participant DB as DB

  rect rgb(245,245,245)
    S->>DB: BEGIN tx (INSERT user)
  end
  S-->>B: 302 Redirect + Set-Cookie
  B->>F: Load /oauth/callback
  F->>S: GET /auth/me (cookie attached)
  Note over S,DB: 아직 COMMIT 전
  S->>DB: SELECT user by id
  DB-->>S: Not found
  S-->>F: 401 Unauthorized
  S->>DB: COMMIT (뒤늦게)
```
<br>
<br>

## 4. 원인 분석
- 트랜잭션 커밋 타이밍: `@Transactional` 메서드는 정상 종료 후 커밋
- `/callback` 내부에서 `sendRedirect()` 호출 시점은 아직 커밋 확정 전
- 따라서 프론트의 최초 `/auth/me` 호출이 더 먼저 서버에 도달하면 401
<br>
<br>

## 5. 해결안
- Mode 1(면제 모드): 로그인 직후 한 번만, `sessionStorage.jsutLoggedIn === true`면 `auth/me`를 건너뛰고 성공처리 → 즉시 플래그 삭제
- Mode 2(정상 모드): 이후에는 항상 `/auth/me` 호출 → 쿠키 자동 첨부 → 200/401에 따라 정상 분기
<img width="580" height="685" alt="image" src="https://github.com/user-attachments/assets/f9042640-435a-45ec-bc10-99c8fab43af3" />
