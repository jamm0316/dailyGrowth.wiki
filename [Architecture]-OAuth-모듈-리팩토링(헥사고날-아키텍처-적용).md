> [!important]
> ## 적용 결과
> - 전능한 Service 구조는 DIP/OCP 위반으로 확장성과 테스트를 저해한다.
> - Hexagonal(Port-Adapter) 도입하고 Spring의 Map DI 기능을 활용하여 Controller 레벨에서 분기문 없이 동적으로 Adapter를 선택하도록 구현했다.
> - 그 결과, 신규 벤더 추가 시 `@Service("new_vendor")` 어노테이션을 가진 Adapter 구현체만 추가하면 되는 구조를 확립하여 벤더 교체 비용을 0에 가깝게 만들었다.
> - 또한 단위/통합 테스트 분리를 통해 안정성을 높였다.
> - 구조 변경을 통해 변경 용이성, 테스트성, 응집도 같은 소프트웨어 품질 지표를 개선되었다.
<br>
<br>

> [!Caution]
> ## 1. 문제 사항 (전능한 Service에 의한 확장/테스트 저하)
> - 증상
>   - OAuth 로그인 모듈에서 Service 한 곳이 카카오/구글/네이버를 switch(provider)로 분기하여 HTTP 통신, JSON 파싱, 예외 매핑, DTO → VO 변환, 정책 처리까지 수행
>   - 새로운 벤더 추가 및 테스트 작성 시 변경 범위 급증과 단위 테스트 불가 현상이 발생.
> - 환경 요약
>   - Spring Boot, Java 17
>   - 외부 인증 벤더: Kakao, Google, Naver
> - 문제 정의
>   1. 강한 결합: 도메인 계층이 인프라 세부사항을 직접 참조
>   2. OCP 위반: 분기문 증가에 따른 지속적 코드 변경
>   3. 테스트 곤란: 외부 호출 내재로 단위 테스트 불가 → 느린 통합 테스트 의존
>   4. 도메인 규칙 분산: 하나의 클래스에 IO/정책/변환 혼재로 가독성 및 유지보수성 저하
<br>
<br>

## 2. 문제 파악
### 2-1. 원인 분석(구조/의존성 관점)
항목 | 관찰 결과 | 영향
-- | -- | --
의존 방향 | Domain/Application → Infrastructure | DIP 위반, 교체 비용↑
분기 구조 | switch(provider) 증가 | OCP 위반, 사이클 타임↑
응집도 | IO/정책/변환 혼재 | 가독성↓, 결함 은닉↑
테스트성 | 외부 호출 포함 | 단위 테스트 불가

### 2-2. 품질 지표에 대한 잠재 영향
- 변경 규모 대비 리스크 증가(변경 전파)
- 결함 탐지 시간 증가(통합 테스트 의존)
- 코드 소유권 불명확(여러 책임이 한 클래스에 응집)
<br>
<br>

## 3. 문제 해결 (Hexagonal Architecture 도입)
### 3-1. 설계 목표
- **의존성 역전**: Adapter → Port → Domain 방향으로 의존성 흐름을 역전
- **경게 명확화**: 도메인의 요구사항을 Port(Interface)로 선언하고, 외부 벤더 연동은 Adapter(implement)로 격리
- **테스트 분리**: 단위 테스트(Port를 Mocking)와 통합 테스트(실제 Adapter 호출)를 이원화.

### 3-2. 패키지 구조
```
auth
├─ presentation
│   └─ OAuthController.java  // Adapter 분배(Dispatch) 역할
├─ application
│   └─ AuthService.java      // 내부 인증/등록 책임
├─ domain
│   └─ oauth
│       └─ port
│           └─ OAuthService.java // Port 인터페이스
└─ infrastructure
    └─ oauth
        └─ kakao
            └─ KakaoOAuthService.java // Kakao Adapter
```

### 3-3. 핵심 인터페이스(Port)
도메인은 외부 세계에 필요한 기능을 OAuthService 인터페이스로 정의한다.
이는 특정한 기술과 무관한 순수한 요구사항의 명세이다.

```java
public interface OAuthService {
    OAuth2Provider getProvider();  //KAKAO, GOOGLE, NAVER
    String getAccessToken(String code);  //인가코드로 부터 액세스 토큰을 발급 받아 반환
    OAuthUserInfo getUserInfo(String accessToken);  //엑세스 토큰으로부터 프로바이더별 사용자 정보 DTO 반환
    //...
}
```

## 3-4. Adapter
KakaoOAuthService는 OAuthService의 구현인 Adapter 역할을 한다.
@Service("kakao") 어노테이션을 통해 Bean이름을 지정하여, 동적 선택의 기준을 마련했다.

```java
@Service("kakao")
@RequiredArgsConstructor
public class KakaoOAuthService implements OAuthService {
    final private KakaoOAuthClient kakaoOAuthClient;
    final private OAuthProperties oAuth2Properties;

    @Override public OAuth2Provider getProvider() { return OAuth2Provider.KAKAO; }
    @Override public String getAccessToken(String code) { /* Kakao API 통신 */ }
    @Override public KakaoUserInfoDto getUserInfo(String accessToken) { /* Kakao API 통신 */ }
    @Override public String buildAuthorizationUrl(String providerName) { ... }
}
```

### 3-5. Presentaion & Application 계층 (흐름 제어)
OAuthController가 Adapter를 선택하고 분배하는 중점 역할을 수행한다.
Spring의 DI(의존성 주입) 기능을 활용하여 siwtch나 if-else 분기문 없이 가능한 구조를 완성했다.

#### 3-5-1. OAuthController (Adapter 분배 및 흐름제어)
```java
@RestController
@RequestMapping("/api/v1/oauth")
@RequiredArgsConstructor
public class OAuthController {
    // Spring이 모든 OAuthService 구현체를 찾아 Map 형태로 주입
    private final Map<String, OAuthService> oAuthServices;
    private final AuthService authService;
    
    @GetMapping("callback/{provider}")
    public void handleCallback(@PathVariable String provider, @RequestParam String code, ...) throws IOException {
        //1. URL의 provider 이름으로 Map에서 적절한 Adapter(구현체) 동적으로 선택
        OAuthService oAuthService = oAuthServices.get(provider.toLowerCase());

        //2. 선택된 Adapter에 외부 연동을 위임하여 표준화된 UserInfo 객체를 받음
        String accessToken = oAuthService.getAccessToken(code);
        OAuthUserInfo userInfo = oAuthService.getUserInfo(accessToken);
        ...

        //3. 내부 인증/등록 책임을 가진 AuthService에 작업을 위임
        TokenResponse tokenResponse = authService.login(userInfo, uaHash, ipPrefix);
        ...
        
        response.sendRedirect(redirectBaseUrl);
    }
    ...
}
```

#### 3-5-2. AuthService (내부 인증/등록 도메인 로직)
Controller로 부터 OAuthUserInfo를 전달받아, 우리 서비스의 회원으로 가입시키거나 로그인 처리 후 JWT 토큰을 발급하는 핵심 도메인 로직 수행.
이 서비스는 외부 API 통신 ㅂ아법에 대해 전혀 알지 못한다.

```java
@Service
@RequiredArgsConstructor
public class AuthService {
    final private MemberRepository memberRepository;
    private final TokenService tokenService;

    @Transactional
    public TokenResponse login (OAuthUserInfo userInfo, String uaHash, String ipPrefix) {
        Member member = memberRepository.findByProviderAndProviderId(
                        userInfo.getProvider(), userInfo.getProviderId())
                .orElseGet(() -> signIn(userInfo));

        return tokenService.generateTokenPair(member.getId().toString(), uaHash, ipPrefix);
    }
```
<br>
<br>

## 4. 효과
지표|Before|After
  :---|:---|:---
  의존 방향|Domain→Infra|Adapter→Port→Controller→Application
  확장성|Service 코드 수정 필수|Adapter 클래스 추가만으로 확장 가능
  테스트|통합 테스트 위주|단위(Mock) + 통합(실 Adapter) 분리
  응집/가독성|외부 연동과 내부 정책 혼재|책임 분리 (외부 연동 / 내부 인증)
  변경 비용|높음|0줄 (기존 Controller, AuthService 코드 변경 없음)