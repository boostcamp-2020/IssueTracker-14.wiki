## 3주차( 2020/11/09 ~ 2020/11/13)

## 14조
로그인
- 백에서 다 구현함

이슈목록
- 레이블에 백엔드에서 뭔가 문제가 있음..
- 필터 중첩, textarea 통해 필터 기능

마일스톤
- 생성할때 optional 제외하고 없으면 막아주나요?

이슈 상세
- preview와 이미지 업로드까지 ㄷㄷㄷ

배포
- jenkins(CI), docker(CD) 써서 배포 자동화

프로젝트 구조
- atoms, organisms 폴더 안에 index.js를 따로 두고, 거기서 export를 몰아서 해주는 방식 좋네요..

페어 프로그래밍 진행
- live share + 줌
- 오프라인


### 질문
1. state를 안쓰신 이유가 있나요? reducer가 더 유용해서? 설명 감사합니다.

2. atomic 패턴으로 분류해도, molecule가 너무 많아지지 않았나요?
- event는 organism에 다 넣고,
- import A, O, M 좋아보입니다..

3. browerserslistrc는 뭔가요? babel 할때 필요한것.

4. 백엔드 오래걸린 이유 ?
- iOS와의 협업을 하다보니 리엑트 학습 시작이 늦어짐.

5. component를 폴더로 만든 이유?
- style 코드 같은걸 분리하기 유용하다.

6. DB 서버

7. 비구조할당?

## 18조

1. Sequelize ORM 문서에 있는것 활용해서 N:N 관계 구현
    - through를 통해 관계를 설정해주면 모델 파일이 없어도 알아서 DB를 만들어준다.
2. 서버는 한군데에서 백엔드, 프론트 모두 돌림

## 크롱님

1. provider 쓰는걸 model이라고 보면 유사하다.

2. refresh 시 404 page 문제 

client -> github login -> server에서 콜백 받음. -> callback url qeury로 토큰을 보냄.


# Peer Session Week 3

# 20201113(금)
| Team 14 | Team 18 |
|:--------:|:--------:|
|S060 최동규|S015 류연수|
|S065 홍동현|S016 문성주|


## 진행순서

- Team 14 앱 리뷰
    - edit 시에 셀이 밀리는 모습이 아주 자연스러워서 좋네요!
    - 날짜 선택이나 색상 선택에서 디테일한 부분까지 신경쓰신 것 같아요 👍
    - 테스트 코드 쓰신 것 대박이에요 ,,!! TDD 그 자체,,
    - 마일스톤 생성할 때 완료날짜 날짜형식 자동생성 신기하네요!

- Team 18 앱 리뷰
    - SwiftUI에 도전하신 모습이 멋있습니다!!
    - 아이콘이 이쁘네요!
    - 전체적인 기능이 다 서버와 연동되어 있어서 멋있엉요!
    - 세부적인 아이콘이나 UI를 신경쓰신 것 같아서 좋네요.

- 공통
    - 메모리 릭 찾기
    - instrument 툴 사용 
    - alamofire memory leak 이슈