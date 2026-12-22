# 밥이 (Babi) — 개인정보처리방침 · 이용약관 웹페이지

「밥이」(구 요리한컷)의 Google Play / App Store 심사 제출용 정적 웹페이지입니다. 운영 주체는 **me&ai**입니다. 외부 라이브러리·CDN 없이 단일 HTML 파일로 동작하며, 모바일(390px)·PC(1280px)에서 깨짐 없는 것을 확인했습니다.

- 서비스명: **밥이 (Babi)** (2026-12-23 「요리한컷」에서 변경)
- 패키지 ID: `com.yorihancut.app` (기술 식별자는 유지)
- 운영: **me&ai**
- 배포 주소: https://leviindahood.github.io/yorihancut-legal/

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 밥이 안내 + 개인정보처리방침·이용약관·계정 삭제 바로가기 |
| `privacy.html` | 개인정보처리방침 전문 (한국어 + English). 처리 목적·항목, 사진/AI 판독(당일 촬영·EXIF·pHash·Gemini Flash 판독 후 원본 즉시 폐기), 소셜 로그인, 보유 기간, 제3자 제공, 위탁, 국외 이전, 자동수집·거부, 이용자 권리·계정 삭제, 파기, 가입 연령(만 18세 이상), 안전성 조치, 보호책임자, 구제, 고지 |
| `terms.html` | 이용약관 전문 (제1조~제20조 + 부칙). 만 18세 이상 가입, 요리 인증·AI 판독, 포인트 적립(요리 인증 100P·첫 인증 +100P·앱 내 활동·오퍼, 1일 상한 700P), 교환(5,000P·주 1회·5,000P=150원), 유효기간·소멸, 유료 구독(첫 출시 미제공), 제3자·제휴(AdMob 비보상 광고·애드팝콘 오퍼월·쿠팡파트너스), 부정 이용 제한, 탈퇴, 책임 제한 등 |
| `account-deletion.html` | 계정 삭제(회원 탈퇴) 요청 페이지 — 앱 내 탈퇴 경로 + 이메일 요청 방법, 삭제·보존 정보 안내 (스토어 계정 삭제 요구사항용) |
| `.nojekyll` | GitHub Pages 에서 Jekyll 처리 없이 정적 파일 그대로 제공 |

## 2026-12-23 「밥이」 기준 개편 내용

- 서비스명을 「요리한컷 (Yori Han Cut)」에서 **「밥이」(Babi)**로 일괄 변경 (운영 주체 **me&ai** 표기, 이메일 제목 `[밥이] 계정 삭제 요청`).
- 사진 인증: **당일(한국시간 기준 같은 날) 앱 카메라 직촬**을 명시하고, **EXIF 촬영 시각·촬영 기기·해상도** 확인 및 **pHash 중복 검사**, **Gemini Flash 모델** 판독 후 **전송 원본 즉시 파기**를 반영.
- 광고·리워드: Google **AdMob은 배너·전면(비보상) 광고**로만 사용하고 광고 시청만으로는 포인트를 지급하지 않음을 명시. 보상형 광고는 현재 미제공이며, **애드팝콘 오퍼월(‘더 벌기’)**은 도입 시 적용으로 표기. 전면 광고 하루 최대 4회, 1일 포인트 상한 700P(21원) 반영.
- 유료 구독(밥이 프리미엄): **첫 출시 버전에서 미제공**으로 명시하고 가격은 도입 시 확정하도록 정리.
- 시행일·최종 업데이트: 2026-12-23.

## 게시 전에 확정해야 하는 항목 (`확인 필요` 표시)

문서에서 노란색 **`확인 필요`** 배지로 표시되어 있습니다. 스토어 제출 전에 아래 값을 확정해 문서를 고친 뒤 다시 올리세요.

| 항목 | 위치 | 비고 |
|---|---|---|
| 개인정보처리자 법인·사업자등록 여부 | `privacy.html` 처리자 정보 | 개인 개발자면 상호/성명 표기 결정 |
| 대표자명 | `privacy.html` 처리자 정보 · `terms.html` 제20조 | 확정 필요 |
| 사업자등록번호 | `privacy.html` 처리자 정보 | 없으면 “해당 없음” |
| 주소 | `privacy.html` 처리자 정보 | 사서함 불가(스토어 요건) |
| 전화번호 | `privacy.html` 처리자 정보 · 12항 | 이메일만 쓸 경우 “이메일로 문의”로 정리 |
| 개인정보 보호책임자 성명·직책 | `privacy.html` 12항 | 1인 개발자는 대표자 본인 |
| pHash 탈퇴 후 분리 보관 기간 | `privacy.html` 3항 | 운영 정책 확정 |
| Cloudflare D1 저장 리전(국가) | `privacy.html` 6항 | 구현 확인 |
| 포인트 유효기간 | `terms.html` 제9조 | 운영 정책 확정 (정하기 전까지는 임의 소멸 없음으로 기재) |
| 교환 지급 처리 기간 | `terms.html` 제8조 | 실제 운영 일정 반영 |
| 유료 구독 도입 시 가격 | `terms.html` 제10조 | 첫 출시에서는 미제공. 도입 시 확정 |

> 그 밖에 애드팝콘 회신(비게임·개인 매체 가능 여부)에 따라 보상 수단이 기프티콘·문화상품권으로 바뀌면 `privacy.html`(1·2·4·5항), `terms.html`(제8조), `account-deletion.html`을 함께 수정해야 합니다.

## GitHub Pages 배포

- 저장소: `leviindahood/yorihancut-legal` (Public). 소스는 **`gh-pages` 브랜치 `/ (root)`** (2026-12-23 `gh-pages` 브랜치를 push해 Pages 자동 활성화, `build_type: legacy`). `main`과 `gh-pages` 내용은 동일하게 유지합니다.
- 수정 후 배포: `main`에 커밋·푸시한 뒤 `git push origin main:gh-pages`로 `gh-pages` 브랜치를 fast-forward push하면 Pages가 자동으로 다시 빌드합니다.
- 배포 주소:
  - 안내: https://leviindahood.github.io/yorihancut-legal/
  - 개인정보처리방침: https://leviindahood.github.io/yorihancut-legal/privacy.html
  - 이용약관: https://leviindahood.github.io/yorihancut-legal/terms.html
  - 계정 삭제 요청: https://leviindahood.github.io/yorihancut-legal/account-deletion.html
- HTML 파일은 각각 `<style>` 을 포함한 단일 파일이며, 내부 링크는 모두 상대경로(`privacy.html`, `terms.html` 등)라 저장소 이름이나 도메인이 바뀌어도 동작합니다.
- 참고: 연결된 GitHub App 토큰에는 Pages 설정 API 권한이 없어(`POST /repos/.../pages` → 403 `Resource not accessible by integration`) `gh api`로 설정하지 못했습니다. 대신 `gh-pages` 브랜치 push로 Pages가 자동 활성화되었습니다. 워크플로 파일(`.github/workflows`)은 App의 `workflows` 권한이 없어 push 거부됩니다.
