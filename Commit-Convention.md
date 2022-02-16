### Gitlab commit 규칙 🌵

1. 커밋 유형 예시
```
* FEAT : 새로운 기능의 추가
* FIX: 버그 수정
* DOCS: 문서 수정
* STYLE: 스타일 관련 기능(코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
* REFACTOR: 코드 리펙토링
* TEST: 테스트 코트, 리펙토링 테스트 코드 추가
* CHORE: 빌드 업무 수정, 패키지 매니저 수정(ex .gitignore 수정 같은 경우)
* PULL : 팀원 간 코드 리뷰 후 코드 병합
```
1. 커밋 메시지 구조

```
$ <type>(<scope>): <subject> -- 헤더 
<BLANK LINE> -- 빈 줄 
<body> -- 본문 
<BLANK LINE> -- 빈 줄 
<footer> -- 바닥 글
```

1. 예시

```
Feat: 관심지역 알림 ON/OFF 기능 추가(#123)

시군구의 알림을 각각 ON/OFF 할 수 있도록 기능을 추가함

 - opnion0055: 구분 코드 

해결: close #123
``