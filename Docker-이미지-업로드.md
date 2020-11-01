### Docker 이미지 업로드 권한 에러

docker image를 생성하고 ``push``를 통해 docker hub에 업로드할 떄 "denied: requested access to the resource is denied" 에러가 발생할 수 있다.

에러가 나는 원인은 두 가지가 있다.

1. 로그인을 안함
docker hub에 업로드하는 것은 docker 계정을 통해 업로드하는 것이기 때문에 로그인이 필요하다.
``docker login``을 통해 로그인을 할 수 있다.

2. 이미지의 user name과 docker hub의 ID가 일치하지 않는 경우
docker image는 ``<user-name>/<app-name>`` 형식으로 레포지토리 명을 작성할 수 있는데 user-name과 docker 계정이 일치해야 한다.

![image](https://user-images.githubusercontent.com/26531678/97803256-44311a80-1c8c-11eb-8446-8fb6e4427044.png)

현재는 docker 계정에 맞추어 jy2045/issue-tracker로 했지만 zzin0/issue-tracker로 image를 생성하면 denied 에러가 났다.