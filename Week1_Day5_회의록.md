## 진행사항
- 10:00 ~ 12:00
  - 데일리 스크럼 및 코드 리뷰
  - pull request 충돌 해결

## 회의 안건
- cookies에 사용자 정보, JWT 토큰 저장해서 클라이언트에게 전송
  - cookies 파싱한 후 user는 state에 저장
  - token은 localStorage에 저장해서 API 요청 보낼 때 header에 실어서 보낼 예정 
- cookies 파싱하는 방법 간단한거 공유 -> util로 분리해서 getToken 함수에서 파싱

## 문제 해결
- 로그인하고 들어오면 무한루프 
  - 원인: userEffect 안에서 setState를 사용하기 때문에 
  - 해결: 두번째 인자로 빈배열 넣으면 한번만 뜸

## 논의할 점
- Context API는 각자 주말에 공부하고 월요일에 만나서 함께 의논
- auth를 검증하는 과정을 모든페이지 들어갈때마다 해야하는지
  - cookies에 있는지 없는지

