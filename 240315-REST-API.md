### REST API
[REST API 제대로 알고 사용하기](https://meetup.nhncloud.com/posts/92)

### JWT
#### 정의
   - [JWT (Json Web Token)의 구조와 사용하기](https://blog.bizspring.co.kr/%ED%85%8C%ED%81%AC/jwt-json-web-token-%EA%B5%AC%EC%A1%B0-%EC%82%AC%EC%9A%A9/)
   - [우리는 왜 JWT를 사용하는가? / JWT 사용 이유](https://puleugo.tistory.com/138)
   - [쉽게 알아보는 서버 인증 2편(Access Token + Refresh Token)](https://tansfil.tistory.com/59)
#### 개발
1. OAuth2 인증 정의 `api\v1\auth\__init__.py`
   - fastapi에서 제공하는 [OAuth2PasswordBearer](https://fastapi.tiangolo.com/tutorial/security/first-steps/?h=oauth2passwordbearer#fastapis-oauth2passwordbearer)활용

2. 사용자 인증 및 JWT 생성 `api\v1\routers\auth.py`
   - 패스워드 + 탈퇴/차단 + 이메일 인증여부 검증
   - AccessToken, RefreshToken 생성
      - RefreshToken은 Database에 저장
   - AccessToken, RefreshToken 반환
   - 사용자는 HEADER에 AccessToken을 전달

3. JWT(Access Token) 사용 `api\v1\routers\member.py`
   - `get_current_member() > oauth2_scheme`를 통해서 Token 유효성을 검사함
   - 유효한 토큰이면 JWT decode를 통해 내부에 저장된 mb_id를 통해 현재 접속한 회원을 가져옴

4. 토큰 재발급 `api\v1\auth\__init__.py`
   - Access Token 만료 시, 새 토큰을 발행받아야한다.
   - DB에 저장된 Refresh Token을 비교해서 Access Token을 재발급
   - Access Token은 유효기간이 짧기 때문에 자주 재발급 해야한다. AccessToken 만료에 따른 자동으로 재발급 되는 로직을 개발 중
   - 

#### 