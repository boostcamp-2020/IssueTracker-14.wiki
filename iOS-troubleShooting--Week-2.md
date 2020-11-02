# iOS 문제 해결 과정 Week 2

## 2020/11/2(월)

#### 시뮬레이터에서 애플 로그인이 안되던 문제

<img width="30%" alt="스크린샷 2020-11-02 오후 9 00 41" src="https://user-images.githubusercontent.com/50410213/97875314-8d04d400-1d5d-11eb-8dc6-1d73f1871ede.png">

시뮬레이터에서 애플 로그인을 시도했지만 무한로딩이 되는 현상이 있었습니다.

찾아보니 iOS14 시뮬레이터의 문제였고, iOS 13.5 시뮬레이터를 다운받아 실행함으로써 해결하였습니다.

참고: https://developer.apple.com/forums/thread/651533

<img width="30%" alt="스크린샷 2020-11-02 오후 9 00 38" src="https://user-images.githubusercontent.com/50410213/97875332-9130f180-1d5d-11eb-9fcb-e003ce5e9820.png">


#### http에서 요청이 안받아와졌습니다.

- 문제 1

```
plist App Transport Security Settings에 Allow Arbitrary Loads = true로 수정
```



<img width="483" alt="img-1 2020-11-02 오후 3 51 24" src="https://user-images.githubusercontent.com/54564170/97875195-63e44380-1d5d-11eb-8c9b-e9bd6ea4fc68.png">

- 문제 2

  **Content-Type**: 컨텐츠의 타입(MIME)과 문자열 인코딩(utf-8 등등)을 명시할 수 있습니다. 이를 제대로 작성해야 데이터가 받아와집니다.

  **Accept**: 이런 타입의 데이터를 보내줬으면 좋겠다고 명시할때 사용합니다. 굳이 안넣어도 작동합니다.

  ```swift
  urlRequest.setValue("application/json", forHTTPHeaderField: "Content-Type")
  ```

  
