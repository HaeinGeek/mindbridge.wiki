# Branch 구조 및 생성 규칙

- **`main`**
    - **목적**: 배포 가능한 안정적이고 검증된 코드를 유지
    - **병합 대상**: 모든 최종 코드가 이 branch에 병합

- **`develop`**
    - **목적**: 모든 새로운 기능과 수정 사항을 통합하여 다음 release를 준비
    - **병합 대상**: `feature-*`, `bugfix-*`, `hotfix-*` branch가 이 branch로 병합됨

- **`release-*`** 
    - **목적**: 릴리스 준비를 위한 최종 테스트 및 수정
    - **병합 대상**: `develop` branch에서 파생되며, 최종적으로 `main` branch로 병합됨

- **`feature-*`** 
    - **목적**: 개별 기능 개발
    - **병합 대상**: 개발 완료 후 `develop` branch로 병합됨

- **`bugfix-*`** 
    - **목적**: 버그 수정
    - **병합 대상**: 수정 완료 후 `develop` branch로 병합됨

- **`hotfix-*`** 
    - **목적**: 프로덕션에서 발생한 긴급 버그 수정
    - **병합 대상**: `main` branch에서 파생되며, 수정 완료 후 `main` 및 `develop` branch로 병합됨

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