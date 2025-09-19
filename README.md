# Commit Convention Practice

이 레포지토리는 우테코 8기를 준비하며 7기 프리코스에서 제시된 **Git Commit Convention**을 연습하기 위한 실습용 저장소입니다.
주요 목표는 일관된 커밋 메시지를 작성하고, 자동화 도구나 협업 시 가독성을 높이는 것입니다.

## 📌 목적

* AngularJS 기반 **Commit Message Convention** 학습
* `type(scope): subject` 형태의 메시지 작성 연습
* `BREAKING CHANGE`, `body`, `footer` 등 구조 이해 및 적용

## 📝 Commit Message Format

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

### Allowed `<type>`

* **feat**: 새로운 기능 추가
* **fix**: 버그 수정
* **docs**: 문서 수정
* **style**: 코드 스타일 변경 (로직에 영향 없음)
* **refactor**: 코드 리팩토링
* **test**: 테스트 코드 추가/수정
* **chore**: 빌드/도구/환경 설정

### `<scope>` 예시

* `$auth`, `$compile`, `$location`, `api`, `ui`, `db` 등
* 변경된 기능/모듈의 위치를 구체적으로 명시

### `<subject>` 규칙

* 영어는 명령문, 첫 글자 소문자
* 마침표(`.`) 사용하지 않음
* 한 줄에 50자 이내 권장

### `<body>`

* 변경 이유와 맥락 설명
* 한 줄 72자 이내로 줄바꿈

### `<footer>`

* **BREAKING CHANGE**: 호환성 깨짐 변경 시 필수
* 관련 이슈 번호(`Closes #123`) 명시 가능

## 📂 예시

```
feat($auth): jwt 기반 로그인 기능 추가

사용자가 로그인 시 jwt 토큰을 발급받도록 구현:
- 로그인 성공 시 access/refresh 토큰 반환
- 토큰 만료 시 refresh 토큰을 이용해 재발급 처리

BREAKING CHANGE: 기존 session 기반 인증 제거됨
```

---

