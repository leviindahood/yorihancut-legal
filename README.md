# 요리한컷 (Yori Han Cut) — 개인정보처리방침 · 이용약관 웹페이지

Google Play / App Store 심사 제출용 정적 웹페이지입니다. 외부 라이브러리·CDN 없이 단일 HTML 파일로 동작하며, 모바일(390px)·PC(1280px)에서 깨짐 없는 것을 확인했습니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 요리한컷 안내 + 개인정보처리방침·이용약관·계정 삭제 바로가기 |
| `privacy.html` | 개인정보처리방침 전문 (한국어 + English). 처리 목적·항목, 사진/AI 판독, 소셜 로그인, 보유 기간, 제3자 제공, 위탁, 국외 이전, 자동수집·거부, 이용자 권리·계정 삭제, 파기, 가입 연령(만 18세 이상), 안전성 조치, 보호책임자, 구제, 고지 |
| `terms.html` | 이용약관 전문 (제1조~제20조 + 부칙). 만 18세 이상 가입, 요리 인증·AI 판독, 포인트 적립(100P·하루 3편 등), 교환(5,000P·주 1회·5,000P=150원), 유효기간·소멸, 월 구독, 제3자·제휴(쿠팡파트너스·오퍼월), 부정 이용 제한, 탈퇴, 책임 제한 등 |
| `account-deletion.html` | 계정 삭제(회원 탈퇴) 요청 페이지 — 앱 내 탈퇴 경로 + 이메일 요청 방법, 삭제·보존 정보 안내 (스토어 계정 삭제 요구사항용) |
| `legal-preview.png` | PC·모바일 렌더링 미리보기 이미지 |
| `publish.sh` | (선택) 본인 `gh` 인증으로 저장소 생성·푸시·Pages 활성화를 한 번에 하는 스크립트 |
| `.nojekyll` | GitHub Pages 에서 Jekyll 처리 없이 정적 파일 그대로 제공 |

## 게시 전에 확정해야 하는 항목 (`확인 필요` 표시)

문서에서 노란색 **`확인 필요`** 배지로 표시되어 있습니다. 스토어 제출 전에 아래 값을 확정해 문서를 고친 뒤 다시 올리세요.

| 항목 | 위치 | 비고 |
|---|---|---|
| 개인정보처리자 상호·사업자등록 여부 | `privacy.html` 처리자 정보 | 개인 개발자면 상호/성명 표기 결정 |
| 대표자명 | `privacy.html` 처리자 정보 · `terms.html` 제20조 | 확정 필요 |
| 사업자등록번호 | `privacy.html` 처리자 정보 | 없으면 “해당 없음” |
| 주소 | `privacy.html` 처리자 정보 | 사서함 불가(스토어 요건) |
| 전화번호 | `privacy.html` 처리자 정보 · 12항 | 이메일만 쓸 경우 “이메일로 문의”로 정리 |
| 개인정보 보호책임자 성명·직책 | `privacy.html` 12항 | 1인 개발자는 대표자 본인 |
| pHash 탈퇴 후 분리 보관 기간 | `privacy.html` 3항 | 운영 정책 확정 |
| Cloudflare D1 저장 리전(국가) | `privacy.html` 6항 | 구현 확인 |
| 포인트 유효기간 | `terms.html` 제9조 | 운영 정책 확정 (정하기 전까지는 임의 소멸 없음으로 기재) |
| 교환 지급 처리 기간 | `terms.html` 제8조 | 실제 운영 일정 반영 |
| 구독 최종 가격 | `privacy.html` 1항 · `terms.html` 제10조 | 현재 1,900원 기재. 2,900원 인상안 검토 중이므로 스토어 등록 전 확정 |

> 그 밖에 애드팝콘 회신(비게임·개인 매체 가능 여부)에 따라 보상 수단이 기프티콘·문화상품권으로 바뀌면 `privacy.html`(1·2·4·5항), `terms.html`(제8조), `account-deletion.html`을 함께 수정해야 합니다.

## GitHub Pages 배포 방법

자동 배포는 연결된 Pickle GitHub 토큰 권한으로 막혀 있습니다(저장소 생성 API 403, Pages API 403 — 아래 “자동 배포 시도 결과” 참고). 아래 두 방법 중 하나로 올릴 수 있습니다.

### 방법 A — 브라우저에서 1분 (권장)

1. GitHub 에 로그인(`leviindahood`)한 뒤 오른쪽 위 **+ → New repository** 를 누릅니다.
2. Repository name 에 **`yorihancut-legal`**, 공개 범위는 **Public** 을 선택하고 **Create repository** 를 누릅니다. (README 추가는 체크하지 않습니다.)
3. 생성된 저장소의 **uploading an existing file** 링크를 누르고, 이 폴더의 파일들(`index.html`, `privacy.html`, `terms.html`, `account-deletion.html`, `README.md`, `.nojekyll`)을 모두 끌어다 놓고 **Commit changes** 를 누릅니다.
   - 휴대폰 브라우저에서는 파일 선택이 번거로우니 PC 브라우저 사용을 권장합니다.
   - `.nojekyll` 이 숨김 파일이라 업로드가 안 되면 없어도 동작합니다.
4. 저장소의 **Settings → Pages** 로 이동합니다.
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / 폴더 `/(root)` → **Save**
5. 1~2분 뒤 아래 주소를 열어 확인합니다.
   - 안내: `https://leviindahood.github.io/yorihancut-legal/`
   - 개인정보처리방침: `https://leviindahood.github.io/yorihancut-legal/privacy.html`
   - 이용약관: `https://leviindahood.github.io/yorihancut-legal/terms.html`
   - 계정 삭제 요청: `https://leviindahood.github.io/yorihancut-legal/account-deletion.html`

### 방법 B — 터미널에서 한 번에 (`publish.sh`)

본인 PC 터미널에서 `gh auth login` 으로 `leviindahood` 계정에 로그인한 상태에서:

```bash
cd downloads/legal
bash publish.sh
```

이 스크립트는 ① 공개 저장소 `yorihancut-legal` 생성 ② 이 폴더를 `main` 브랜치로 푸시 ③ GitHub Pages 활성화(`main` / root) 를 차례로 수행하고 배포 주소를 출력합니다.

### 방법 C — 이미 만든 저장소에 파일만 직접 푸시

```bash
cd downloads/legal
git init -b main
git add -A
git commit -m "Add 요리한컷 legal pages"
git remote add origin https://github.com/leviindahood/yorihancut-legal.git
git push -u origin main
```

푸시 후 저장소 **Settings → Pages** 에서 `main` / `/(root)` 를 선택합니다.

## 페이지 수정 방법

- HTML 파일은 각각 `<style>` 을 포함한 단일 파일입니다. 텍스트를 고치면 같은 폴더의 모든 페이지에 자동 반영됩니다.
- 내부 링크는 모두 상대경로(`privacy.html`, `terms.html` 등)라 저장소 이름이나 도메인이 바뀌어도 동작합니다.
- `확인 필요` 배지를 실제 값으로 바꿀 때는 `<span class="tbd">확인 필요</span>` 를 지우고 텍스트를 넣으면 됩니다.
- 수정 후 다시 자동 검증하려면(`python3` + Playwright 환경):

  ```python
  # 390×844 / 1280×900 뷰포트에서 가로 넘침·콘솔 오류·내부 링크 확인
  ```

  이번 확인 결과: 4개 페이지 × 모바일·PC 모두 가로 넘침 없음, 콘솔 오류 없음, 내부 링크·앵커 정상, 13px 미만 본문 폰트 없음.

## 자동 배포 시도 결과 (2026-12-18)

| 시도 | 결과 |
|---|---|
| `gh auth status` | `leviindahood` 로그인 정상 (GitHub App 통합 토큰) |
| `gh repo list` | 비공개 `leviindahood/yorihancut-app` 1개만 조회됨 |
| 공개 저장소 생성 API (`POST /user/repos`) | **403** `Resource not accessible by integration` — 토큰에 저장소 생성 권한 없음 |
| 기존 `yorihancut-app` 푸시 | `git push --dry-run` 가능하나 **비공개 저장소**이며 `has_pages=false` → 공개 웹 호스팅 불가(앱 코드 공개도 불가) |
| GitHub Pages API (`GET /repos/.../pages`) | **403** — 토큰에 `pages` 권한 없음 |

→ 그래서 파일과 배포 안내만 준비했고, 저장소 생성·Pages 활성화 토글은 사용자 계정에서 해야 합니다.
