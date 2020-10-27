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

- Programmatically vs xib vs storyboard

  - 입력 View를 코드로 작성한다.

    입력 View는 회원가입, 로그인 화면에서 재사용이 되어, storyboard보다는 xib나 코드로 작성하는 방식이 합당하다고 생각했습니다. 또한,  xib 사용보다 코드로 작성하는 방식이 View에 대한 모든걸 제어하므로, 협업시 디버깅이 쉬워서, Programmatically 방식으로 입력 View를 만들기로 하였습니다.

- Alamofire vs URLSession

  - Alamofire가 더 쉽게 구현이 가능하지만, 학습적인 관점에서 Apple의 기본 API인 URLSession을 이용하여 네트워킹 레이어를 구현하기로 하였습니다.

  참고 

  <img src="https://user-images.githubusercontent.com/54564170/97291074-c5ec0700-188c-11eb-9565-6bc7d78ce94c.png" alt="image" width="70%" />



