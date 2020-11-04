## 진행사항 ⏰
10:00-11:00 데일리 스크럼 및 코드 리뷰   
12:30-13:00 개발 브랜치로 머지, 역할 분배    

## 데일리 스크럼 및 코드 리뷰 🏃‍♀️

**김예진**
* 이슈 생성 페이지 컴포넌트(input, label, assignee, milestone) 구현
* header 컴포넌트 구현
* history를 사용하여 이슈생성 페이지와 이슈 목록 페이지 연결

**김동현**
* milestone open/closed 받아오는 구조 변경
* New Issue API 작성
* NCP Object Storage 이미지 업로드 구현
* multer-s3 라이브러리 적용

**이상경**
* SearchBar를 사용한 필터 기능 (검색창이 비어있는 상태에서 enter를 누른경우만 구현 -> 전체 이슈 리스트 나타남)
* 기타 팝업 필터(Label, milestone, author, assignee)를 적용한 필터 기능
* 체크박스 기능 구현 (전체선택, 선택해제, 선택한 체크박스 갯수 노출 )
* Mark as 컴포넌트 구현

**한예지**
* 전체 사용자 목록 조회 API 구현
* redirect(개발/배포인지에 따라 처리 다르게 구현)
* 미들웨어 폴더 생성    
  *parameter, body 인자 체크하는 validator.js 구현    
  *express-validator 사용    
* header 컴포넌트 구현


## 역할 분담 🔥
예지, 상경 : 이슈 목록 페이지 API, 이벤트 처리    
예진, 동현 : 이슈 생성 페이지 API, 이벤트 처리    


## 회의 안건 👀
* 라벨은 제목이 아닌, id값을 통해서 찾는 방식으로 변경
* 로컬스토리지에 유저의 id값도 저장하는 방식으로 변경
* 로컬스토리지로 유저 정보를 저장하므로, user state는 삭제하기로 함
-> userContext는 지우고, usersContext만 사용
* 경로 변경 (util->utils)
