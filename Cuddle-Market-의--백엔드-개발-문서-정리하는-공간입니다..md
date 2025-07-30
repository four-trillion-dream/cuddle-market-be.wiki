브랜치 이름과 커밋 메시지를 규칙적으로 정해서 누가봐도 지금 무슨 작업을 
하는지/했는지/왜 했는지!까지 한눈에 파악 가능하게 하는겁니다

| 종류   | 브랜치명 예시              | 설명                         |
|--------|----------------------------|------------------------------|
| Main   | `main`                     | 최종 배포용 브랜치           |
| Develop| `develop`                  | 기능 통합 및 배포 전 작업 브랜치 |
| Feature| `feature/login`            | 개별 기능 개발 브랜치        |
| Hotfix | `hotfix-1.1.4`             | 배포 이후 긴급 수정 브랜치   |
| Release| `release-1.1`              | 배포 준비용 브랜치           |

[Feat] 회원가입 API 구현
[Fix] 로그인 오류 수정 
[Refactor] Transaction 모델 리팩토링 
[Docs] README 작성 
[Test] 계좌 조회 테스트 코드 추가 
[Chore] requirements.txt 정리 
[Style] 코드 포맷 정리 
