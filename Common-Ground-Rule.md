# Common Ground Rule
## Contents
- [Git Branching Model](#git-branching-model)
- [Commit Convention](#commit-convention)
- [Issue Management](#issue-management)
- [CI Tool](#ci-tool)
- [Wiki](#wiki)

<br>

#### Git Branching Model
![image (2)](https://user-images.githubusercontent.com/52521363/97140875-e5a60100-17a0-11eb-9e44-bf6c2e0b5b71.png)

<br>

#### Commit Convention
    - Commit Footer에 관련 이슈 태그 (e.g. #100)

| Folder 구분 | 설명                         |
| ----------- | ---------------------------- |
| [FE]        | Frontend                     |
| [BE]        | Backend                     |
| [iOS]       | iOS Swift |

| 타입     | 설명                                              |
| -------- | ------------------------------------------------- |
| Feat     | 새로운 기능 추가(CSS 포함)                        |
| Fix      | 버그 수정                                         |
| Docs     | 문서 수정                                         |
| Refactor | 코드 리팩토링                                     |
| Style    | 코드 포맷팅 (코드 변경이 없는 경우)(줄바꿈, 오타) |
| Test     | 테스트 코드 작성                                  |
| Chore    | 소스 코드를 건들지 않는 작업(빌드 업무 수정)      |

- e.g
```

[FE] Feat: 기능 추가

- 어떤 기능을 어떻게 구현(단순한 커밋시 생략 가능)

#100
```
<br>

#### Issue Management
- 주 단위로 매주 월요일에 생성합니다.
- Commit Footer에 관련 이슈 태그 (e.g. #100)를 작성합니다.
- 그 외 상세사항은 Web, IOS팀끼리 조정합니다.

<br>

#### CI Tool
- Web, IOS팀끼리 각 각 조율합니다.

<br>

#### Wiki
- API Documents를 작성합니다.
- 매주 첫날 회의록을 작성합니다.
- 매일매일 Daily Scrum History를 기록합니다.
- 매주 마지막날 회고록을 작성합니다.