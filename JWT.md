Jasao에서는 인증을 위해 JWT를 사용합니다. 이 문서는 Jasao의 JWT 로직에 대해 설명합니다.

## 순서
1. [F] 로그인 요청
2. [B] Credentials 검증 후 JWT, refresh 토큰 생성 DB저장 및 전송. refresh 토큰은 http-only쿠키에 저장
3. [F] 새로고침, 20분 마다 refresh 요청
4. [B] refresh 토큰과 JWT를 DB에서 검증, 새로운 JWT를 만들어 저장 및 전송. 일치하지 않으면 토큰이 훔쳐진 것으로 보고 전부 로그아웃(refresh_token 삭제).
5. [F] 응답을 보고 로그인 유지, 해제