# LeanDash · 사내 업무 관리 서비스

[Notion 프로젝트 개요](https://boggy-step-812.notion.site/03-LeanDash-445d9a7c095e810b8d8ec1944ba8264c) · [문의·부서 관리 요구사항](https://boggy-step-812.notion.site/445d9a7c095e81239108ff8de7e95c56)

[팀 원본 저장소](https://github.com/kdtLEANDASH/2026leandash) · 2026년 3월 ~ 6월 · 6인 팀 · 김두현, 백엔드 개발

직원이 공지를 조회하고 담당 부서에 문의를 보내는 사내 서비스입니다. 계정과 부서 관리, 공지, 검색, 문의 기능을 맡았습니다. 이 문서에서는 직접 구현한 권한 검사와 브랜치별 변경 기록을 정리합니다.

## 문의를 읽을 수 있으면 답변도 할 수 있을까?

인사팀에 보낸 문의를 예로 들면, 작성자는 문의 내용을 보고 파일을 올릴 수 있습니다. 인사팀 관리자는 내용을 보고 답변할 수 있지만 작성자를 대신해 파일을 올릴 수 없습니다.

| 사용자 | 상세 조회·파일 다운로드 | 파일 등록 | 답변 |
| --- | :---: | :---: | :---: |
| 작성자 본인인 일반 직원 | 허용 | 허용 | 제한 |
| 작성자가 아닌 인사팀 관리자 | 허용 | 제한 | 허용 |
| 작성자가 아닌 다른 부서 관리자 | 제한 | 제한 | 제한 |
| 작성자가 아닌 일반 직원 | 제한 | 제한 | 제한 |

위 표는 서비스 코드의 조건을 정리한 것입니다. 실제 계정으로 수행한 통합 테스트 결과는 아닙니다.

### 요청 처리 경로

```text
React → Spring Security → InquiryController
                                ↓
MySQL ← Spring Data JPA ← InquiryService
```

- [컨트롤러](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/controller/InquiryController.java)는 인증된 사용자 정보를 받아 서비스에 전달합니다. 답변 요청에는 관리자 역할을 요구합니다.
- [조회와 다운로드](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/InquiryService.java#L135-L145)는 작성자 또는 문의 대상 부서의 관리자에게 허용합니다. 다운로드할 때는 첨부파일이 해당 문의에 속하는지도 확인합니다.
- [답변과 파일 등록](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/InquiryService.java#L89-L108)은 각각 대상 부서와 작성자 ID를 검사합니다. [공통 검사 함수](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/InquiryService.java#L165-L194)에서 역할·소유자·부서 조건을 확인할 수 있습니다.
- [부서 삭제](https://github.com/kdtLEANDASH/2026leandash/blob/76fd23b1b83b6c7bf377d33e1bf983dc2788bbec/backend/src/main/java/com/onlyman/leandash/service/DepartmentService.java#L55-L64) 요청은 소속 직원이 남아 있으면 거부합니다.

## 개인 기여 기록

| 범위 | 작업 | 근거 |
| --- | --- | --- |
| main | 회원가입 시 비밀번호 인코딩, 로그인 검증, 직원이 남아 있는 부서 삭제 제한 | [사용자·부서 서비스](https://github.com/kdtLEANDASH/2026leandash/commit/56edb002c45983c2c756efca2b93280aea40b7b5) |
| main | 공지사항 관리 및 통합 검색 | [공지](https://github.com/kdtLEANDASH/2026leandash/commit/d0daeb4d2911dfb5e5ef5e58eb9cbd74e0313dd7) · [검색](https://github.com/kdtLEANDASH/2026leandash/commit/aaf14cc7225fae74ca12ca22e15871f7263680b8) |
| main | 문의·마음의 편지 API와 첨부파일 처리 | [서비스 구현](https://github.com/kdtLEANDASH/2026leandash/commit/7fc82975dbf2c8722c479a9d48ee3eae37f41b86) |
| dev | 전자결재 신청·승인·반려 처리 | [결재 백엔드](https://github.com/kdtLEANDASH/2026leandash/commit/955fdd46c43e6dcccbe9c66b67d23d1de2ed98a5) |
| dev | 대시보드 공지, 채팅, 내 정보 수정 화면과 API 연결 | [공지 연동](https://github.com/kdtLEANDASH/2026leandash/commit/86d5427398fa92af3a3ed8a0fe38486e6cc3c92a) · [채팅·내 정보 연동](https://github.com/kdtLEANDASH/2026leandash/commit/5b1096a59310ae09a7684688c0d2c9d2b37ccd0d) |

`main`은 기본 브랜치에 포함된 작업이며 `dev`는 개발 브랜치에서 확인한 추가 작업입니다. 팀 공통 환경은 Java 21, Spring Boot 3.5.13, Spring Security, JWT, Spring Data JPA, MySQL, React, Vite입니다.

## 빌드 확인 방법

팀 원본의 서로 다른 두 버전을 별도 폴더에서 확인했습니다. 아래 명령은 Windows PowerShell과 JDK 21, Node.js 24 기준입니다.

```powershell
git clone https://github.com/kdtLEANDASH/2026leandash.git lean-main
git -C lean-main switch --detach 76fd23b
cd lean-main/backend
.\gradlew.bat classes testClasses
cd ../..

git clone https://github.com/kdtLEANDASH/2026leandash.git lean-dev
git -C lean-dev switch --detach 1bc390a
cd lean-dev/frontend
npm ci --ignore-scripts
npm run build
```

| 대상 | 결과 |
| --- | --- |
| 기본 브랜치 서버 | 애플리케이션과 테스트 소스 컴파일 성공 |
| 기본 브랜치 화면 | `EvaluationPage.jsx` 79행의 문자열 오류로 빌드 중단 |
| 개발 브랜치 화면 | Vite 빌드 성공 |

전체 서비스 실행에는 같은 버전의 서버와 화면, 테스트용 MySQL, 독립된 인증 설정이 필요합니다. 로그인 로그에 민감한 값이 남지 않도록 조치한 뒤 `backend`에서 `.\gradlew.bat bootRun`, `frontend`에서 `npm run dev`를 실행합니다. 실제 계정 로그인과 DB 연동은 이번 검증에서 제외했습니다.
