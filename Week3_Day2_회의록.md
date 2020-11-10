## 진행사항 ⏰
10:00-11:00 데일리 스크럼 및 코드 리뷰   
11:00-12:00 개발 브랜치로 머지, 역할 분배    

## 데일리 스크럼 및 코드 리뷰 🏃‍♀️

**김예진**
* 라벨, 마일스톤 api 리팩토링
* 날짜 형식 변환해주는 함수 utils로 분리 -> Sidebar/Milestone & Milestone 컴포넌트에 적용
* Milestone/Header 컴포넌트에 open, close 마일스톤 개수 반영
* Milestone 컴포넌트에 open, close 이슈 개수 적용
* 마일스톤 status(open, close)에 따른 List 변경
* 새로운 마일스톤 생성 페이지 ui 구현
* 새로운 마일스톤 생성 페이지 input event 적용

**김동현**
* 이미지 파일 선택 시 적용안되는 버그 수정
* Header Line 추가
* 이슈 생성 API 연결 구현
* Issue,Comment 수정 API 구현
* 프로필아이콘, 수직선 css 추가
* Image Link 미리보기 적용

**이상경**
* Label Create/Update/Delete API 연동
* 라벨 목록페이지 Edit 컴포넌트 구현
* 라벨 목록페이지 Edit, Delete 이벤트 구현
* 유저 프로필 이미지 HTML/CSS 작업((드롭다운, newIssue, issueDetail)
* NewIssue hover, 말풍선 css 적용
* 이슈생성으로부터 경과시간을 계산하는 getElapsedTime 함수 구현 및 적용

**한예지**
* 이슈 제목 수정 API 구현
* save 버튼 클릭 시 이벤트 핸들러 생성 -> API 연동
* sidebar 추가


## 역할 분담 🔥
* 동현 : 새로운 이슈 생성 페이지 Preview 구현, 이슈상세페이지 렌더링 수정
* 예진 : 마일스톤 수정 페이지 컴포넌트 재사용, 이벤트 적용, api 적용
* 예지, 상경 : 이슈 페이지 검색창 구현, 필터 적용했을때 적용된 필터 issue 컴포넌트에 띄워주기

## 회의 안건 👀
* 사이드바 크기 
* 이슈 상세페이지 렌더링이 다시 되지 않는 이유 찾아보기
* 깃헙로그인 callback URL이 정상적으로 작동하지 않는 문제 찾아보기