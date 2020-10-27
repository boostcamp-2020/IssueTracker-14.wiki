# iOS 문제 해결 과정



### **2020/10/27(화)**

- Code convention

  - [Swift Lint](https://github.com/realm/SwiftLint) 를 이용한다. 

    협업에서 서로간의 코드 이해를 돕기 위해 Lint를 사용하여 Code convention을 맞췄습니다.

    **Allman방식**

    ```swift
    while x == y
    {
        something()
        somethingElse()
    }
    ```

    **1TBS방식**

    ```swift
    while x == y {
        something()
        somethingElse()
    }
    ```

    S060_최동규는 Allman방식, S065_홍동현은 1TBS방식으로 코드를 작성하였지만, 대부분의 swift sytle guide와 애플 공식 문서에서 1TBS방식을 적용하여 1TBS방식을 따르기로 결정하였습니다.



- Task List 양식

  - 구글 스프레드 시트를 이용

    일정에 따른 진행 속도를 맞추기 위해 한눈에 보기 쉬운  구글 스프레드 시트를 활용하였습니다.

