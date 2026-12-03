# 에코파워 ECO+ POWER YSP — 판매·상담 랜딩페이지

- 라이브: https://ecoceo32-coder.github.io/ecopawer-kr/
- 판매 주체: 글로벌씨엔에스 (대표 정주필, 사업자등록번호 211-08-02448)
- 단일 파일 사이트: `index.html` (CSS·JS 포함, 외부 라이브러리 없음) + `img/` 3장
  - `img/product.webp` (히어로 제품컷), `img/install.webp` (설치 카드), `img/og.jpg` (OG 카드)

## 동작
- 카카오톡 주문: 버튼 클릭 시 개인 ID `trans01` 클립보드 복사 + 토스트 안내 (`navigator.clipboard` → `textarea` 폴백)
- 주문 접수: 구글 폼 `[에코파워] 주문·상담 접수` 로 자동 기록 + 주문번호 `EP-YYYYMMDD-XXXX` 발급
- 가격: 1대 187,000원 / 2대 세트 374,000원 / 대량은 상담 후 안내
- 검색·AI 봇 안내 파일: `robots.txt`(AI 크롤러 허용), `sitemap.xml`, `llms.txt`(제품 정의·사양·가격·설치·문의 정리)
- 구조화 데이터: `index.html` 안에 `Product`(가격 187000 KRW, 브랜드 ECO+ POWER)·`FAQPage` JSON-LD 2개

## 배포
`index.html` 과 이미지 3장을 `main` 과 `gh-pages` 브랜치에 함께 커밋·푸시하면 GitHub Pages가 자동 반영됩니다(이 저장소의 Pages 소스는 `gh-pages` 브랜치). `bash work/gh-pages/deploy.sh` 가 두 브랜치 푸시와 검증을 한 번에 한다.
절대경로(`/img/...`) 대신 상대경로(`img/...`)를 쓰므로 서브패스 배포에서도 이미지가 깨지지 않습니다.
