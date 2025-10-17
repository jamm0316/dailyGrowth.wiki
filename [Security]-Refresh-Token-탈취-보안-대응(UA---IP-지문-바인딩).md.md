## 1. 문제 사항(무제한 재발급 취약점)
- 증상: 쿠키의 Refresh Token(RT)만 탈취해도 Access Token이 재발급됨.
- 환경 요약: JWT 기반 하이브리드 인증(AT·RT 모두 쿠키 저장, RT는 Redis에 저장/검증)
- 문제정의: 서버가 토큰만 비교하고 요청 맥락(기기·네트워크)를 보지 않아 MITM 등 네트워크 구간 노출 시 무제한 재발급이 가능
> HTTP 경로(브라우저 → 라우터 → CDN/LB → 서버)중 TLS가 끊기거나 잘못 구성되면, 쿠키는 Cookie:헤더로 평문 노출 가능.
> 혼합 콘텐츠/SSL Strpping/잘못된 쿠키 옵션도 위험 요소.
<br>
<br>

## 2. 문제 파악
### 2-1. 기존 인증 구조
- Stateless + Stateful 혼합
  - AT는 서명 검증으로 즉시 사용.
  - RT는 쿠키 + Redis(검증)로 보관.
- 쿠키 보안 옵션: HttpONly, Secure, SameSite=Strict 적용(클라이언트 측 탈취 완화).

### 2-2. 네트워크·쿠키 동작 재점검
- 브라우저는 도메인 매칭 시 자동으로 Cookie 헤더를 전송.
- 다음 상황에서 노출 위험:
  - HTTPS 미적용/혼합 콘텐츠
  - HSTS 미적용으로 SSL Stripping
  - Secure/HttpOnly 누락
  - 서브도메인 범위 오설정

### 2-3. 구조적 취약점
- 검증 로직: 쿠키 RT == 서버 RT → 토큰 발급 OK
- 문제 핵심: "누가, 어디서"요청했는지 맥락 부재 → RT만 있으면 누구나 재발급
<br>
<br>

## 3. 문제 해결 (설계 변경)
### 3-1. 목표
- RT를 기기 세션 단위로 바인딩하고, 요청 환경 지문(UA + IP Prefix)이 일치할 때만 재발급.

### 3-2. 지문 설계
- uaHash: User-Agent를 toLowerCase → SHA-256 → Base64URL(무패딩)
- ipPrefix:
  - IPv4: 앞에서 3 옥탯 (/24, 예: 211.123.45)
  - IPv6: 앞 2블록(/64 예: 예: 2001:0db8:85a3:0000)
  - 이유: 
    - IPv4에서 2옥텟(/16)은 너무 넓어서 동일 ISP의 수만 명이 포함될 수 있음.
    - IPv6 "앞 2블록"은 /32에 해당하며, /64가 일반적인 단일 네트워크 할당 단위.
- deviceId: uaHash:ipPrefix

### 3-3. 저장 키 구조(Redis)
```bash
rt:<userId>:<deviceId>
  - refreshUuid: 76cd0752-...
  - uaHash: VmG4B8LNE_UI...
  - ipPrefix: 211.123
  - createdAt: 1754900882760
  - lastSeen: 1754900882760
```

### 3-4. 재발급 로직(요지)
```mermaid
sequenceDiagram
    participant C as 🧭 Client<br>(Browser)
    participant S as ☕ Server<br>(TokenService)
    participant R as 🗄️ Redis<br>(rt:<userId>:<deviceId>)

    C->>S: POST /reissue<br>{AccessToken, RefreshToken, UA, IP}
    S->>S: uaHash, ipPrefix 계산<br>→ deviceId = uaHash:ipPrefix
    S->>R: GET rt:<userId>:<deviceId>
    R-->>S: {refreshUuid, uaHashStored, ipPrefixStored}

    alt 모든 값 일치
        Note right of S: ✅ 조건 만족<br>① refreshUuid == RT<br>② uaHashNow == uaHashStored<br>③ ipPrefixNow == ipPrefixStored
        S->>S: AccessToken 재발급<br>+ 새로운 RefreshToken(UUID) 회전
        S->>R: rt:<userId>:<deviceId> 갱신<br>(refreshUuid, lastSeen)
        S-->>C: 새 AccessToken 반환
    else 불일치
        Note right of S: ❌ 불일치 → 재발급 거부<br>로그 적재 & 보안 알림
        S-->>C: 401 Unauthorized<br>(INVALID_REFRESH_TOKEN)
    end
```

### 3.5. 클라이언트 IP 추출 규칙
- 신뢰 가능한 프록시 체인에서만 헤더 신뢰
  - X-Forwarded-For(첫 IP) → X-Real-IP → CF-Connnecting-IP → remoteAddr()
<br>
<br>

## 4. 문제 해결 시도(보완 전략 포함)
- RT 회전(1회성 RT): 재발급 시 RT 즉시 교체, 재사용 탐지 시 알림/차단
- 오탐 완화
  - 가변 Prefix 정책: 기본 /24(IPv4), 사용 패턴 따라 /16·/8 완화.
  - 디바이스 재등록 UX: 네트워크 변경 감지 시 안내 후 재로그인으로 지문 갱신
- Setp-Up 인증: 평소와 다른 국가/시간대/망 → 추가 인증 요구
- 전송 보완 강화: HSTS 필수, 쿠키는 HttpOnly + Secure + SameSite=Strict
- 보류/제외안(사유)
  - MAC 주소: 서버 관측 불가(L2)
  - 디바이스 지문(캔버스/폰트): 프라이버스·오탐 리스크
  - TLS 핑거프린트(JA3/JA4): 복잡도/운영비용
  - GeoIP/언어: 정확도 낮음
<br>
<br>

## 5. 효과와 한계
### 5-1 기대 효과
변경 전 | 변경 후
-- | --
RT만 맞으면 누구나 재발급 | RT + UA + IP Prefix 3요소 일치 시에만 재발급
MITM이 RT만 훔쳐도 사용 가능 | UA 스푸핑 + IP 위장까지 필요 → 공격 비용 급상승

### 5-2. 남은 한계
- 동일 와이파이 + 동일 기기/브라우저 + 쿠키 탈취 같은 정교한 시나리오는 여전히 위험
- 사용자 네트워크 이동 빈번 시 오탐 가능 → 앞서 제시한 가변 Prefix·재등록 UX·Step-Up으로 보완.
<br>
<br>

## 6. 구현메모(요약 표)
항목 | 결정/규칙
-- | --
uaHash | lowercase → SHA-256 → Base64URL(no padding)
ipPrefix | IPv4 앞 3 옥텟 / IPv6 앞 2블록
deviceId | uaHash:ipPrefix
키 구조 | rt:<userId>:<deviceId>
IP 추출 | XFF(첫 IP) → X-Real-IP → CF-Connecting-IP → remoteAddr() (신뢰 프록시 필수)
쿠키 | HttpOnly, Secure, SameSite=Strict
운영 | RT 회전, 이상징후 로깅/알림, HSTS 적용
<br>
<br>

## 7. 회고
핵심 배움: “토큰 자체”가 아니라 “토큰이 사용되는 맥락”을 검증해야 한다.
설계 원칙: 완벽 대신 다층 방어와 공격 비용 상승.
이번 개선으로 “RT만 털리면 끝” 구조에서 벗어나, 맥락 일치 요청만 재발급하는 체계로 한 단계 업그레이드했다.