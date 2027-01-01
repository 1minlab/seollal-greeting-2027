# 2027 설날 덕담·인사말 생성기 (seollal-greeting-2027)

2027년 설날(2월 7일)을 앞두고, **대상과 분위기만 고르면 맞춤 덕담이 바로 나오는 무료 웹 도구**입니다.
완전 자립형 단일 `index.html`(외부 CDN·폰트·이미지 0)로 모바일 360px부터 데스크톱까지, 라이트/다크 모드를 지원합니다.

## 기능

- **6가지 대상** — 부모님 / 친척 / 직장 상사 / 동료·거래처 / 친구 / 아기·조카
- **4가지 분위기** — 정중함 / 따뜻함 / 위트·유머 / 짧은 한 줄
- **6 × 4 = 24가지 조합, 덕담 72개** — 조합을 고르는 즉시 첫 문장이 표시됩니다(조합마다 3문장).
- **다른 문장 뽑기** — 현재 조합의 3문장 중 직전과 다른 문장을 무작위로 뽑습니다(3번 이내에 모두 순환).
- **원클릭 복사** — Clipboard API 우선, 막힌 환경에서는 `textarea + execCommand` fallback. 버튼 라벨과 안내 문구로 결과를 알려 줍니다.
- **2027 설날 D-day** — `Asia/Seoul` 기준 2027-02-07까지 남은 일수(`D-38` → `D-DAY` → `D+3`), 60초마다 갱신. 연휴 2/6(토)~2/9(화)·대체공휴일 2/9(화) 안내 포함.
- **하단 자연 연결 링크 4개**
  - 연말정산 간이 계산기 — <https://1minlab.github.io/yearend-tax-calc/>
  - 9급 O/X 암기 퀴즈 — <https://1minlab.github.io/civil-ox-quiz/>
  - 크몽 8호 「직장인 연말정산 세액공제 치트시트 PDF 2종」 — <https://kmong.com/self-marketing/961568/j9PqBYVgxt>
  - 크몽 9호 「2027 올인원 가계부 생활비 습관 엑셀 세트」 — <https://kmong.com/self-marketing/1006689/qEWNgo1c9G>
- 접근성: 칩 `aria-pressed`, 덕담 `aria-live="polite"`, 터치 대상 44px 이상, 포커스 링, `prefers-reduced-motion` 대응.

## 폴더 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 완전 자립형 단일 페이지 (인라인 CSS/JS/SVG, 외부 요청 0) |
| `og.png` | 1200×630 공유 미리보기 (Pillow 생성, `1minlab.github.io/seollal-greeting-2027/` 표기) |
| `preview_mobile.png` · `preview_top.png` | 390×844(DSF 2) 전체 / 첫 화면 스크린샷 |
| `preview_mobile_dark.png` | 390px 다크 모드 전체 스크린샷 |
| `preview_desktop.png` | 1200px 데스크톱(2열) 스크린샷 |
| `tests/check.js` · `tests/run_check_quickjs.py` | 로직·데이터·HTML 정적 검사 (93 assertions) |
| `tests/browser_test.py` | 실제 Chromium(Playwright) 상호작용·복사·D-day·레이아웃 검사 (54 assertions) |
| `tests/make_og.py` | `og.png` 생성 스크립트 |

## 검증 결과 (2026-12-31)

```text
$ python3 mini-apps/seollal-greeting-2027/tests/run_check_quickjs.py
PASS — 93 passed, 0 failed

$ python3 mini-apps/seollal-greeting-2027/tests/browser_test.py
PASS — 54 passed, 0 failed
```

- 로직: 24조합 × 3문장 = 72개(중복 0, 모든 문장에 새해·복·설·명절 키워드 포함), `nextIndex`가 항상 다른 문장을 반환, D-day KST 경계(`2026-12-31 → D-38`, `2027-02-07 → D-DAY`, `2027-02-08 → D+1`, UTC 2/6 15:00 = KST 2/7 00:00 → D-DAY) 등.
- 브라우저: 24조합 전부 클릭 일치, 다른 문장 뽑기(무작위 + 결정적 순환), Clipboard API 복사·fallback 복사, 360/390/1200px 가로 넘침 0, 터치 높이 44px 이상, 외부 요청 0, 콘솔 오류 0.
- `og.png`: 1200×630, 195 KB, 한글 글리프 깨짐 없음.

## 날짜 근거

- 2027년 설날(음력 1월 1일)은 **2027년 2월 7일(일)**, 설 연휴는 2/6(토)~2/9(화) 4일(2/9 화요일 대체공휴일). 2027년은 정미년(丁未年) 양띠.
- 출처: 한국천문연구원 2027년 달력자료(음력 1월 1일 = 양력 2월 7일) · 2027년 월력요항 기준 보도.

## 배포 안내 (이번 작업에서는 저장소 생성·푸시를 시도하지 않음)

1. 스테이징 폴더 준비:
   ```bash
   mkdir -p /workspace/work/seollal-greeting-2027-pages
   cp mini-apps/seollal-greeting-2027/{index.html,og.png,README.md} /workspace/work/seollal-greeting-2027-pages/
   touch /workspace/work/seollal-greeting-2027-pages/.nojekyll
   ```
2. `1minlab/seollal-greeting-2027` 저장소가 준비되면(조직 생성 권한이 이전에 403이었으므로 저장소는 소유자/메인이 먼저 만들어 두면 됨):
   ```bash
   cd /workspace/work/seollal-greeting-2027-pages
   git init -b main && git add -A && git commit -m "seollal-greeting-2027: 2027 설날 덕담·인사말 생성기"
   git remote add origin https://github.com/1minlab/seollal-greeting-2027.git
   git push -u origin main && git branch gh-pages && git push -u origin gh-pages
   # Pages 소스: gh-pages 루트
   ```
3. 공개 URL: <https://1minlab.github.io/seollal-greeting-2027/> — `index.html`·`og.png` 모두 HTTP 200 및 SHA256 일치 확인.
4. `index.html`의 canonical·og/twitter 메타는 위 URL 기준으로 이미 설정되어 있습니다. 도메인이 달라지면 해당 메타와 `SEOL_URL` 상수만 바꾸면 됩니다.
