## 문제점
Jenkins를 이용한 자동 배포를 설정하던 중 마지막으로 GitHub Webhook만 설정하면 되는데 계속해서 나는 아래와 같은 에러!

<img width="1156" alt="Screen Shot 2020-11-02 at 9 14 17 PM" src="https://user-images.githubusercontent.com/52521363/97868167-9177bf80-1d52-11eb-8d0c-a6971ed5ff14.png">

## 해결방법

구글을 찾아 본 결과 ```403 No valid crumb was included in the request```는 Jenkins의 CSRF와 관련된 문제였다. 그래서 'Configure Global Security'에서 CSRF Protection의 Crumb Issuer를 추가 플러그인을 설치해 최대한 느슨하게 만들어 보았지만 작동하지 않았다. 계속해서 무의미한 시도가 이어졌고 구글에 나와있는 해당 관련된 정말 거의 모든 글을 살펴 보던 중 어떤 사이트의 작은 부분에 Nginx 때문에 발생한 문제라는 글을 보았다. Nginx의 Authentication과 관련해 문제가 생긴 것이라서 Payload URL에 id와 pw를 같이 입력해주어야 한다는 것이었다. 그 결과 드디어 성공. Nginx를 이용해서 띄우시는 분들은 꼭 Payload URL에 아이디와 패스워드를 넣도록 하세요...

<img width="739" alt="Screen Shot 2020-11-02 at 9 15 00 PM" src="https://user-images.githubusercontent.com/52521363/97868154-8de43880-1d52-11eb-8129-a365d71a6c1c.png">
