## 생활 및 의사소통 규칙
-  기상시간 07시 팀원 간 기상확인 연락
-  회의시 cam은 항상 활성화
-  게더타운 출근 및 팀 프로젝트 시간 08 - 24
-  08시 30분 회의 진행.
-  점시시간 13 - 14 // 저녁시간 19 - 20
-  20시 코드 리뷰 및 결과 공유 
-  이슈에 대한 내용 디스커션에 기록하기
-  2:2 의견이 나눠질 시, 담당자가 결정 권한을 갖기
-  휴일(일요일)은 자율적 참여

## 브랜치 이름 형식
| 종류 | 브랜치 역활 | 
| :----------- | ------------: |
| main | 가장 최신의 배포된 버전, 출시될 수 있는 브랜치 | 
| dev | 릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정 | 
| feature | 기능을 개발하는 브랜치 | 
| hotfix | 출시 버전에서 발생한 버그를 수정 하는 브랜치 | 

## Commit Message Rule
- Title : #issue number/(client) or (server)/이슈명/commit 제목<br>
  ex : client feat 

- FIX (고친부분)
가장 자주 사용되는 커밋 로그 중 하나로 ‘Fix’가 있습니다. 보통 올바르지 않은 동작을 고친 경우에 사용합니다.

- ADD(추가 한 부분)
코드나 테스트, 예제, 문서 등의 추가가 있을 때 사용합니다

- REMOVE(삭제 한 부분)

- REFACTOR
전면 수정이 있을 때 사용합니다.

- SIMPLIFY
복잡한 코드를 단순화 할 때 사용합니다. Refactor의 성격이 강하나 이보다는 약한 수정의 경우 이용하면 좋습니다.

## PR 규칙
- PR 제목 : <p>
[Client or Server] #(number) - 수정사항   
<br> ex) : [Client] #01 - Add footer

## Merge 규칙
- merge 전 꼭 전체 팀원에게 알린 후 merge 한다.
- 회의 때 리뷰 후 같이 Merge 한다.

## 변수 규칙
-  Camel Case (ex : backgroundColor)

## 파일, 생성자 이름 
- Pascal Case (ex : BackgroundColor)

## NODE, NPM 버전 토일
- node : v16.13.2 
- npm : v8.1.2

## Prettier Rule 설정
- Prettier 기본 설정
- Tab Width : 2
- Auto-Semicolon : Yes


