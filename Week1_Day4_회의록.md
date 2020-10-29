## 회의 안건
- Context API 폴더 구조 고민 - 학습 필요
- Context API 적용 -> 월요일에 같이 의논
- webpack에서 proxy 설정하고 utils에 axios.create로 코드 간단히 만들기


## 문제 해결
- GitHub OAuth 요청시 cors 문제 발생 
  - jwt를 session으로 변경하고 해결
  - 로그인 성공 시 res.send()를 사용해 main page로 redirection
- api 받아오는 중 문제 발생
  - 응답 구조 수정 후 해결
