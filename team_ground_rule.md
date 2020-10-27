코딩 컨벤션
들여쓰기 두 칸

세미콜론 사용

문자열은 홑따옴표 사용 ('')

컴포넌트 선언시에 function / 이하 나머지 함수는 Arrow Function을 사용

참고

git commit message rule

[Feat] 기능 추가
[Fix] 버그 수정
[Refactor] 리팩토링
[Chore] 패키지 매니저 수정, 빌드 업무 수정
[Delete] 기능 삭제
[Style] 레이아웃 및 스타일 수정
[Docs] 문서
git branch
[master] 공식 릴리즈 기록을 저장
[develop] 분기 기능 개발들의 통합 지점
[feature] 기능 개발 브랜치
[release] 브랜치에서 출시를 위한 준비
// 예시
master
   |
   |--- develop
       |--- feature/makeFunction
       |--- feature/lowerCamelCase
   |--- release
참고

PR rule

제목 : #이슈번호: 이슈제목
내용 : 작업 내용, 의논할 내용
comment 한개 이상씩 달아주기
