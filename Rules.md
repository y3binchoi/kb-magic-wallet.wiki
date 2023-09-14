# 규칙

## 깃허브 규칙 

### 브랜치 전략 

- main branch : 중심 branch
- feat branch: 이슈 댠위 branch

### 워크 플로우

1. 할 일 issue 생성 
- 상단 탭에서 `Issues` 로 들어갑니다.
- New issue > Get started 로 들어갑니다.
- 이슈 제목에 할 일을 간결하게 작성해주세요.(한글로)
- 오른쪽 `Assignees`에서 `assign yourself`로 작업자 등록하고 이슈 생성

2. 생성된 issue 번호로 최신 main에서 branch 생성 후 작업
- ex) `feat/{이슈번호}`
- ⛔️ 같은 이슈 번호로 브랜치 동시 생성 금지
- ⭐️ 커밋 메시지 끝에 이슈번호 적어주세요!! ex) Feat: 모임지갑 생성 인터페이스 작성 #1

========== 🛠️ 열심히 작업 🛠️ ==========

3. local main 브랜치 업데이트
```
git checkout main
git pull origin main
```

4. main -> {현재 이슈 브랜치} 로 변경사항 가져오기 
```
# main에서 현재 이슈 브랜치로 보내고 이동
git merge {현재 이슈 브랜치}
git checkout {현재 이슈 브랜치}
```

5. local에서 모든 충돌 해결 후 최종 커밋
- 그동안의 main에 변경 사항이 있다면 conflict 가 있을거예요. 없으면 다음단계로!

6. 원격 저장소에 푸시 `git push origin {현재 이슈 브랜치}`

7. Github에서 main 브랜치로 Pull Request 생성
- comment에 이슈 번호 꼭 쓰기!
- 개발 사항도 적어주면 좋아요.

8. 충돌 없음 확인하고 merge

9. 꼭 local main 브랜치 업데이트하고 다음 작업을 시작하세요!
```
git checkout main
git pull origin main
```


### 커밋 명명 규칙 

```
Feat: 새로운 기능 추가
Fix: 버그 수정 또는 typo
Refactor: 리팩토링
Design: CSS 등 사용자 UI 디자인 변경
Comment: 필요한 주석 추가 및 변경
Style: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
Test: 테스트(테스트 코드 추가, 수정, 삭제, 비즈니스 로직에 변경이 없는 경우)
Chore: 위에 걸리지 않는 기타 변경사항(빌드 스크립트 수정, assets image, 패키지 매니저 등)
Init: 프로젝트 초기 생성
Rename: 파일 혹은 폴더명 수정하거나 옮기는 경우
Remove: 파일을 삭제하는 작업만 수행하는 경우
```

### 패키지 구조
```
web.mvc
├── KbFinalApplication.java
├── ServletInitializer.java
├── common
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── exception
│   └── module
├── exchange
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── exception
│   ├── repository
│   └── service
├── group
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── exception
│   ├── repository
│   └── service
├── member
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── exception
│   ├── repository
│   └── service
├── mypage
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── repository
│   └── service
├── personal
│   ├── controller
│   ├── dto
│   ├── entity
│   ├── repository
│   └── service
└── saving
    ├── controller
    ├── dto
    ├── entity
    ├── exception
    ├── repository
    └── service
```