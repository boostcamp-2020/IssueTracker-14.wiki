# 2020/10/26(월) 회의록
**Branch 전략**

![image (2)](https://user-images.githubusercontent.com/52521363/97140875-e5a60100-17a0-11eb-9e44-bf6c2e0b5b71.png)

**페어 프로그래밍**

- JS/iOS 각자 진행

**Ground Rule**

- 미팅 방법
    - Daily Scrum 10시 - Zoom
- 활동 시간
    - 10:00-10:15 Daily Scrum
    - 10:15-11:00 기술 공유
- 코딩 컨벤션
    - 각자 작성하세요 - JS, iOS
- 커밋 컨벤션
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

```
예시)

[FE] Feat: 기능 추가

- 어떤 기능을 어떻게 구현
- 없으면 넣지 마세요^^

#100
```

- 이슈 관리
    - 주 단위로 매주 월요일에 생성, 프로젝트는 매일 수정
    - Commit Footer에 관련 이슈 태그 (e.g. #100)
- CI 도구(JS)

    한주님의 carry with Jenkins & Docker

- Wiki 정리
    - API Documents
    - 회의록
    - Daily Scrum History
    - 회고