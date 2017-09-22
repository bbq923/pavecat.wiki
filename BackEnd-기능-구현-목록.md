JWP Adv 시간에 진행했던 trello-template 프로젝트에서 미흡했던 부분을 보완하면 좋을 것 같습니다.
> ### CI, auto deploy with Jenkins & Docker

## Login
* Spring Security
* Spring Session

## Security
* xss, csrf 보안 처리
* ssl 적용 (letsencrypt)

## Server
* 2대 이상의 tomcat 서버에서 동작
* 도메인 연결

### 기능
* youtube videoId로 GET 요청 시 자막 script 반환 
* 자막 text로 검색 시 같은 자막을 다른 영상에선 어떻게 번역되었는지 검색 후 반환
* 자막 수정 후 PUT 요청으로 번역 사항 반영 가능 