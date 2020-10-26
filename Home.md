# Issue Tracker 팀 10

## 팀원 소개

아이디 | 이름 | 
--- | ---
J012 | 공태경 🐳
J079 | 박수연 🐈
J109 | 안샛별 🐘
S001 | 강민석 🐧
S058 | 채훈기 🐥

## 타임 테이블

. | 월 | 화 | 수 | 목 | 금 
--- | --- | --- | --- | --- | ---
10:00 ~ 11:00 | 스프린트 회의| 데일리 스크럼 | 데일리 스크럼 | 데일리 스크럼 | 데일리 스크럼 
11:00 ~ 12:00 | 스프린트 회의 | 개발 | 마스터 클래스 | 개발 | 버그 수정, 배포
12:00 ~ 13:00 | 점 | 심 | 시 | 간 | 🍚
13:00 ~ 14:00 | 마스터클래스 | 개 | 개 | 개 | 데모 및 발표
14:00 ~ 17:00 | 개 | 발 | 발 | 발 | 데모 및 발표
17:00 ~ 18:00 | 발 | 하 | 하 | 하 | 마스터 피드백
18:00 ~ 18:30 | 하 | 기 | 기 | 기 | 회
18:30 ~ 19:00 | 기 | ✨ | ✨ | 코드 프리징 | 고

## Rules

- [Ground Rules](https://github.com/boostcamp-2020/IssueTracker-10/wiki/01.-Ground-Rules)

## Style Guides

- [PR Template](https://github.com/boostcamp-2020/IssueTracker-10/wiki/02.-PR-Template)
- [Commit Template](https://github.com/boostcamp-2020/IssueTracker-10/wiki/03.-Commit-Template)


### Branch

- 브랜치 네이밍은 `feat/{기능 이름}#{관련 이슈번호}`로 설정한다.
    - ex. `feat/validation#1`
- 기능 구현이 끝나면 feature 브랜치는 web/iOS 브랜치로 머지 후 삭제한다.
- 데일리스크럼 마무리할 때 web/iOS 브랜치를 dev에 머지한다.
- `매주 금요일 배포 전`에 dev 브랜치를 master에 머지한다.

```
- master
    ㄴ dev
        ㄴ web
            ㄴ feature 브랜치 1
            ㄴ ...
        ㄴ iOS
            ㄴ feature 브랜치 1
            ㄴ ...
```
