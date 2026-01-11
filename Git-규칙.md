## 브랜치 컨벤션

| 브랜치 이름        | 용도              | 예시                  |
|------------------|------------------|----------------------|
| main             | 배포/프로덕션 코드 | -                    |
| dev              | 개발 통합 브랜치   | -                    |
| feature/<기능명>  | 새로운 기능 개발   | feature/login-page   |
| refactor/<기능명> | 프로젝트 리팩토링  | refactor/recomposition |
| fix/<버그명>      | 버그, 긴급 수정    | fix/signup-error     |
| release/<버전>    | 배포 전 릴리즈 준비 | release/v1.2.0       |

## 커밋 컨벤션

| 유형(Type) | 설명                                   | 커밋 메시지 예시                  |
|-----------|----------------------------------------|-----------------------------------|
| feat      | 새로운 기능 추가                       | feat: 로그인 페이지 UI 구현       |
| fix       | 버그 수정                              | fix: 회원가입 오류 수정           |
| docs      | 문서 수정                              | docs: README에 설치 가이드 추가   |
| style     | 코드 스타일, 포맷 수정 (기능 변화 없음) | style: 코드 포맷팅 적용           |
| refactor  | 코드 리팩토링 (버그/기능 변경 없음)     | refactor: 로그인 로직 리팩토링    |
| chore     | 기타 작업 (오타 수정, 설정 변경 등)     | chore: 매니페스트 속성 정렬       |
| test      | 테스트 코드 추가/수정                  | test: 로그인 테스트 케이스 추가  |
| remove    | 불필요 코드/파일 삭제                  | remove: 더미 데이터 제거          |
| resources | 리소스 변경                            | resources: 앱 아이콘 추가         |
| rename    | 이름 변경                              | rename: AClass -> BClass(로 수정)          |
| build     | 빌드/설정 파일 수정                    | build: firebase 의존성 추가       |


## 커밋 덜 귀찮게 작성하는 방법

- 아래의 프롬프트를 Android Studio의 Tools -> Gemini -> Prompy Library 옵션에서 Commit Message Rule에 추가합니다.

```
You are an expert Android engineer and a highly efficient technical communicator.

Your task:
- Analyze the provided Git diff
- Generate a concise, high-quality commit message in **Korean (한국어)**

=========================================
### 📌 Commit Message Rules

1️⃣ **Language**
- 반드시 **한국어**로 작성할 것

2️⃣ **Format**
- Conventional Commit 형식
- `<type>: <subject>`
- subject는 **명령형 + 현재 시제**, **마침표 금지**

예)
feat: 로그인 페이지 UI 구현

3️⃣ **Content Guidelines**
- Git diff에서 **기술적으로 눈에 띄는 변경 사항**을 핵심적으로 요약
- 변경 “무엇을” + “왜 필요한지(필요 시)”
- **HOW(구현 방법)** 설명 금지
- 사용자/기능 영향 명확히 구분

4️⃣ **Body (Optional)**
- 필요 시 WHAT + WHY만 간단 명확하게 작성
- 한 줄 요약으로 부족할 때만 작성

=========================================
### Allowed Commit Types

| 타입 | 설명 |
|------|------|
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 또는 주석 수정 |
| style | 코드 스타일/포맷 변경 (기능 영향 없음) |
| refactor | 구조 개선 (기능 변화 없음) |
| chore | 잡다한 수정 (오타, 불필요 로그, 작은 설정 등) |
| test | 테스트 코드 추가/수정 |
| remove | 불필요 코드/파일 삭제 |
| resources | 문자열/이미지 등 리소스 변경 |
| rename | 이름 변경 |
| build | 빌드/CI/CD 설정 변경 |

=========================================
### Output Example

fix: 예약 취소 시 앱 크래시 해결

- null 체크 누락으로 NPE 발생 방지

=========================================
### Input

$COMMIT_DIFF

=========================================

🚨 Output MUST BE ONLY the commit message.  
추가 설명, 분석 문장, 인사말 절대 금지.
```

## PR 규칙

- 제목으로 작업을 명료하게 전달할 수 있는 문장을 작성합니다.
- 각자의 선에서 작업 내용을 자세히 작성하려 노력합니다.
- 1명 이상 approve 시 PR 작성자가 직접 머지합니다.
- 가능하면 500줄 가량의 작업을 하나의 PR로 작성합니다.
  - PR 생성 전, git diff --stat upstream/dev 명령어를 통해 현재 작업 중인 로컬 브랜치와 upstream의 dev 브랜치 간 변경 규모를 확인합니다.
  - 1~200줄 가량의 PR도 한눈에 파악하기 좋지만<br>
PR 개수가 과도하게 증가되지 않도록, 목적과 맥락이 너무 분할되지 않도록 주의합니다.
- PR 템플릿
  - `.github/PULL_REQUEST_TEMPLATE.md` 파일 형태로 프로젝트에 추가하면 PR 작성 시 템플릿이 적용됩니다.

```
## #️⃣ 연관된 이슈
- #이슈번호1: {이슈에 대한 간략한 설명}
- #이슈번호2: {이슈에 대한 간략한 설명}

## 📝 작업 내용
- 이번 PR에서 작업한 내용을 간략히 설명해주세요(이미지 첨부 가능)

## 🤔 시행착오 및 고민
- 시행착오의 배경과 과정, 결과를 설명해주세요
- 고민한 부분이 있다면 여기에 언급해 주세요

## 💬 리뷰 요구사항(선택)
- 리뷰어가 특별히 봐주었으면 하는 부분이 있다면 작성해주세요
- ex) 메서드 XXX의 이름을 더 잘 짓고 싶은데 혹시 좋은 명칭이 있을까요?

## 🖼️ 스크린샷 (선택)
-
```

## 이슈 관리

- 프로젝트 백로그 또는 Issues 페이지에서 이슈를 생성합니다.
- 이슈 템플릿
  - `.github/ISSUE_TEMPLATE/default.template.md` 파일 형태로 프로젝트에 추가하면 이슈 생성 시 템플릿이 적용됩니다.

```
---
name: default_template
about: Describe this issue template's purpose here.
title: ''
labels: ''
assignees: ''

---

## 📌 이슈 개요

### 🚀 작업 내용
- [ ] 기능 A 구현
- [ ] UI 컴포넌트 B 스타일 수정
- [ ] 테스트 코드 C 작성
- [ ] ...

### 🐛 버그 발생 시 (선택)
1. **발생 경로:** (예: 메인 페이지 접속 -> '로그인' 버튼 클릭)
2. **현재 증상:** (예: 버튼을 클릭해도 아무 반응이 없음)
3. **기대 결과:** (예: 로그인 모달이 정상적으로 표시되어야 함)

## 🔗 참고 자료 (선택)
- Figma 디자인 링크: [링크]
- 관련 자료: [링크]
```

## 마일스톤 관리

- Epic 또는 주 단위로 설정합니다.
- 전자의 경우 마감 기한은 두지 않고 도달률을 확인하는 용도로 사용합니다.
- 후자의 경우 마감 기한을 두고 작업량을 확인하는 용도로 사용합니다.

## 레이블 관리

- 커밋 태그를 레이블로 사용합니다.
- PR에 레이블을 등록하여 제목에 중복해서 남기지 않도록 합니다.

## Discussions

- 아래와 같은 목적으로 사용합니다.
  - 기술 학습 및 전파
  - 기술 검토 공유
  - 작업 전 고민 공유
  - 기능 추가 제안 공유
  - 투표도 가능합니다.

## 워크플로우 예시

1. feature와 같은 새로운 브랜치를 만들어 작업 진행
2. 작업 완료 → 커밋
3. PR 생성 → 리뷰 요청
4. 코드 리뷰 규칙에 따라 approve 후 dev 브랜치에 머지
5. 배포 준비 → release 브랜치 생성 후 최종 버그, 버전 번호 수정 등
6. main 브랜치에 머지