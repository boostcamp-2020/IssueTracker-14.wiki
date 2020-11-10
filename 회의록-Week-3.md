## 3주차( 2020/11/09 ~ 2020/11/13)

## 11/09(월)

### J090 박진영

#### 어제 한 일
- FE 이슈 생성화면 마크업 진행중

#### 오늘 할 일
- FE 이슈 생성화면 마크업
- 3주차 스프린트 회의


### J153 이유택
#### 어제 한 일
* FE 메인 페이지 화면 구성
* FE Label 페이지 화면 구상

#### 오늘 할 일
* FE Label 페이지 화면 구성
* Context 구상

### J165 이한주

#### 어제 한 일
* 리액트 reducer, context api 공부

#### 오늘 한 일
* 팀 회의
* 3주차 스프린트 계획, 이슈 정리
* 마일스톤 스키마 작업

### S060 최동규
#### 어제 한 일
- 이슈 상세화면 Edit 화면 구현
#### 오늘 할 일
- 팀 회의
- 3주차 이슈 생성
### S065 홍동현

#### 어제 한 일
- 배포 공부
#### 오늘 할 일
- 팀 회의
- 3주차 계획 짜기
- 이슈 상세화면 서버와 연동

# 이번 주 목표
완성!
### WEB
#### 유효성검사

- Front Back 겸용
- id는 6~16자리
- pw 6~12자리



#### 이슈목록

* open만 보여준다 (back에서 default: open, front만 하면 됨)
* filter의 state 관리 => 다같이 내일
* labels 화면 이동 => 진영

* issuePage useeffect : get labels, milestones, issues
* milestone 목록 이동 => 한주

* Card component 따로 만들기

* 각 옵션들(label, milestone, assignee) 클릭 이벤트 달기, component (재활용) 만들기
* 이슈 리스트 null일때 예외처리

* 드롭다운 팝업시 다른 곳 누르면 닫히는 이벤트



#### 이슈생성

* 작성자 이미지(없으면 default) 받아오기
* object storage 연동
* title 채워짐 여부에 따라서 버튼 활성화
* 저장 버튼을 누르면 이슈 상세화면으로
* cancel 누르면 이슈목록화면으로
* 글자를 타이핑하지 않고 2초가 지나면 글자수가 2초간 나타났다가 사라진다.
* No one - assign yourself 누르면 자기자신이 할당
* markdown.js
* label, milestone 팝업에서 선택시 텍스트가 바뀌는 것



#### 이슈상세

* open, close 상태 보여주기
* 이슈 제목, 이슈번호, 오픈 여부, 작성자, 해당이슈가 오픈된시간, 코멘트 개수를 표시
* title edit 버튼 누르면 버튼이 save, cancel로 바뀌고 수정 가능
* cancel을 누르면 그대로 돌아감
* save되면 바뀐 것으로 수정
* assignee, labels, milestone 정보 보여주기
* db column의 description => comment로 바꾸기



#### 마일스톤 상세

* 유효한 날짜값이 아닌 경우 해당 값을 빨간색으로 표시한다.
* 오픈 클로즈 이슈의 개수
* close, delete, edit