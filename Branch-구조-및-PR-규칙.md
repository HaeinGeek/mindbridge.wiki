# Branch 구조
- **main**: 배포 가능한 안정된 코드 유지.
- **develop**: 모든 새로운 기능과 수정 사항이 통합되는 branch.
- **release-*`: Release 준비를 위한 최종 테스트 및 수정.
- **feature-*`: 개별 기능 개발.
- **bugfix-*`: 버그 수정.
- **hotfix-*`: 프로덕션에서의 긴급 버그 수정.
<br>
<br>

# Pull Request (PR) 규칙
- **PR 생성 규칙**
    - 모든 코드 변경 사항은 PR을 통해서만 `main`, `develop`, `release-*` branch에 병합.
    - PR 제목과 설명에는 변경된 코드의 목적과 주요 변경 사항을 명확히 기재.

- **코드 리뷰 규칙**
    - 최소 2명 이상의 리뷰어가 PR을 승인해야만 병합 가능.

- **Branch 보호 규칙**
    - `main`, `develop`, `release-*` branch는 보호 설정이 적용되어 있으며, 직접 push가 불가.
    - 모든 PR은 최소 2명의 승인과 자동화된 테스트 통과가 필요.
<br>
<br>

# 작업 흐름 예시
- **새로운 기능 개발**
    - `develop` branch에서 `feature-기능명` branch 생성.
    - 작업 완료 후 PR 생성 및 리뷰어 2명 이상 승인 후 `develop` branch로 병합.

- **버그 수정**
    - `develop` branch에서 `bugfix-버그명` branch 생성.
    - 작업 완료 후 PR 생성 및 승인 후 `develop` branch로 병합.

- **Release 준비**
    - `develop` branch에서 `release-버전명` branch 생성.
    - 작업 완료 후 테스트 완료 후 PR 생성 및 승인 후 `main` branch로 병합.

- **긴급 핫픽스**
    - `main` branch에서 `hotfix-버그명` branch 생성.
    - 작업 완료 후 PR 생성 및 승인 후 `main` 및 `develop` branch로 병합.
<br>
<br>