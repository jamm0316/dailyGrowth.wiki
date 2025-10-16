## 트러블 슈팅
| Category         | Topic                                                                         | Detailed Wiki Link |
| ---------------- | ----------------------------------------------------------------------------- | ------------------ |
| **Security**     | Refresh Token 재발급 보안 강화 아키텍처 설계 | 메인 문서로 이동 |
|                  | └ JWT 단일 구조 취약점 진단 및 개선 | 자세히 보기 |
|                  | └ Redis 기반 상태관리 (Stateful Refresh Token) 적용 | 자세히 보기 |
|                  | └ IP / User-Agent 검증 절차 강화 및 쿠키 보안 옵션 적용 | 자세히 보기 |
| **Architecture** | 인증/인가 아키텍처 (Access / Refresh 흐름) 설계도 | 메인 문서로 이동 |
|                  | └ Stateless vs Stateful 토큰 설계 비교 | 자세히 보기 |
|                  | └ TokenService 책임 분리 (OAuthService → AuthService → TokenService → CookieUtil) | 자세히 보기 |
| **Infra**        | 데이터베이스 부하 및 레플리케이션 문제 | 메인 문서로 이동 |
|                  | └ Docker / EC2 배포 관련 리소스(디스크, 메모리) 이슈 | 자세히 보기 |
| **Concurrency**  | 동시성 문제 (좌석 선점/자원 경합 → 예: 할일 동시 수정 충돌) | 메인 문서로 이동 |
|                  | └ 낙관적 락(ObjectOptimisticLockingFailureException) 처리 | 자세히 보기 |
|                  | └ 트랜잭션 경계와 재시도 전략(비동기 작업 포함) | 자세히 보기 |
<br>
<br>
## 프로젝트 플로우
| 구분 | 주요 역할 |
| --- | ------- |
| 2-Mode 로그인 플로우 | Wiki로 이동|
<br>
<br>
## 실제 서비스
- 배포 URL: https://dailygrowth.shop
- GitHub Repository: https://github.com/jamm0316/dailygrowth
- CI/CD 구성: GitHub Actions + Docker Compose + EC2