> [!note]
> ## 요약
> 1. 현상: 소셜 로그인 직후 /auth/me가 401 error 발생.
> 2. 원인: /callback에서 사용자 INSERT가 커밋되기 전, 프론트가 /auth/me를 더 빠르게 호출.
> 3. 결정: 백엔드 트랜잭션 정책 변경 대신, 프론트에서 첫 1회만 인증 체크를 건너뛰는 2-Mode 로직 도입.
> 4. 효과: 401 재현 불가, 플로우 단순화
<br>
<br>

## 1. 배경/환경
- FE: React + Vite, 쿠키 기반 인증(Access/Refresh), withCredentials: true
- BE: Spring Boot 3.5.4, @Transactional 기반 회원가입 + 로그인, JPA/MySQL, Redis(Refresh Token)
- 인증 흐름: OAuth provider → /callback/{provider} → 쿠키 Set → 프론트 Redirect → /auth/me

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

## 증상
- 증상: 첫 방문 사용자가 로그인 버튼 클릭 후 /dashboard 페이지로 넘어가지 않고 다시 /login 페이지로 넘어가는 현상 발생
- 관찰
  - 회원가입이 제대로 되지 않아 Cookie가 생성되지 않았는지 확인.
  - DevTools Application → Cookies에 access_token, refresh_token 존재<br>
    <img width="580" height="181" alt="image" src="https://github.com/user-attachments/assets/8d8adfb8-078a-4293-be8b-8e6073733fc0" />
  - 요청을 보낼 때 Cookie 헤더에 access_token을 포함하지 않는지 확인.
  - Network 탭 → /auth/me  → Request Headers 탭에 access_token 존재<br>
    <img width="580" height="187" alt="image" src="https://github.com/user-attachments/assets/b082e280-bc6d-4800-a484-f77e77f57e1a" />
  - 서버 로그에서 UsernameNotFoundException 발생
- 증상 요약

  항목 | 관찰
  -- | --
  쿠키 저장 | OK (access/refresh 보임)
  /auth/me 헤더 | OK (쿠키 첨부됨)
  서버 | User 조회 실패(존재하지 않음)
  브라우저 | 401 → 로그인 화면으로 리다이렉트

