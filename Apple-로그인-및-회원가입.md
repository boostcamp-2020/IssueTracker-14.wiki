### Apple 로그인 및 회원가입
| 메소드 | 경로                                      | 짧은 설명                       |
| ------ | ----------------------------------------- | ------------------------------- |
| POST    | api/user/oAuth/apple | 애플 로그인 |

### Request
```
{
    email: 'lcpnine@gmail.com'
    name: '우기'
    hashcode: 'qlalfqjsgh486'
}
```

### Response
status: 200

```
{
   message: 'success',
   nickname: '우기사랑해',
   token: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImxjcG5pbmVAZ21haWwuY29tIiwicGFzc3dvcmQiOiJxbGFsZnFqc2doNDg2IiwiaWF0IjoxNTE2MjM5MDIyfQ.k5U80C275CxEqMvKhe7PtUspN39laogLI8AlnzCzIF4'
}
```