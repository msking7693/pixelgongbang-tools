# 셀러 마진 계산기 · SEO/GEO 자가진단 (리드 마그넷 웹툴)

크몽 7호(키워드·경쟁사 분석 리서치)와 8호(쇼핑몰 SEO·GEO 진단), 9호(B2B 원페이지 제작)로 유입을 보내는 **무료 마이크로 웹툴**입니다.
`index.html` 단일 파일로 동작하며, 외부 CDN·폰트·유료 API·서버가 필요 없습니다. 폴더째 GitHub Pages에 올리면 바로 공개됩니다.

## 파일
- `index.html` — 완성된 도구 (HTML/CSS/JS 1파일, 오프라인에서도 동작)
- `_qa/` — 검증 스크립트와 캡처 (배포해도 무해하며, 필요 없으면 빼고 올려도 됩니다)

## 기능
1. **실질 마진 계산기** — 판매가·원가·택배비·포장비·플랫폼 수수료·광고비(ROAS 또는 매출 대비 %)·목표 마진율 입력 → 개당 순이익, 마진율, 손익분기 ROAS, 목표 마진 기준 권장 판매가(100원 올림), 월 순이익, 판매가 구조 막대·표를 실시간 계산.
   - 프리셋: 스마트스토어 6.63% / 쿠팡 10.8% / 크몽 21.7% / 자사몰(PG) 3.3% / 직접 입력.
2. **SEO·GEO 자가진단** — 10개 항목(가중치 합 100점) 체크 → 점수·S~D 등급·가장 급한 개선 3가지. 체크 상태는 브라우저에만 저장(localStorage).
3. **안내 섹션** — 크몽 7호 키워드·경쟁사 리서치(2.9·6.9·11.9만 원), 크몽 8호 정밀 진단(10·17·25만 원), 크몽 9호 랜딩페이지(7.9·14.9·24.9만 원), 제작 샘플 링크, FAQ 4문항(+FAQPage JSON-LD).

## 로컬 확인
```bash
cd studio/web-tools/seller-margin-seo-check
python3 -m http.server 8765        # http://127.0.0.1:8765/index.html
```
`index.html`을 브라우저로 직접 열어도 됩니다(file:// 동작 확인됨).

## GitHub Pages 배포
1. 저장소 생성 → 이 폴더의 `index.html` 업로드(루트 또는 `/seller-margin-seo-check/`).
2. Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)` → Save.
3. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 공개. 크몽 상세페이지·인스타 바이오·핀터레스트 링크에 이 주소를 넣습니다.

## CTA 링크 (크몽 공개 상품 연결)
2026-12-21 크몽 7·8·9호 승인·판매중 전환 후 실제 상품 주소로 연결되어 있습니다.
- `id="cta-research"` → 크몽 7호 키워드·경쟁사 분석 리서치 `https://kmong.com/gig/933821`
- `id="cta-diagnosis"` → 크몽 8호 쇼핑몰 SEO·GEO 진단 `https://kmong.com/gig/934052`
- `id="cta-landing"` → 크몽 9호 원페이지 랜드페이지 제작 `https://kmong.com/gig/941269` (옆 `제작 샘플 보기` 링크는 `https://msking7693.github.io/kmong-9-sample/`)

상품이 내려가거나 번호가 바뀌면 각 버튼의 `href`만 교체하면 됩니다.

## 요율 기본값 근거 (2025년 공개 자료)
- 스마트스토어: Npay 수수료 3.63%(일반 등급, VAT 포함) + 판매수수료 3%(2.73% VAT 별도) — [고객센터](https://help.sell.smartstore.naver.com/faq/content.help?faqId=15759)
- 쿠팡: 카테고리별 4~10.9% — [수수료표](https://cloud.mkt.coupang.com/Fee-Table)
- 크몽: 70만 원 이하 16.4% + 결제망 3.3% + VAT 10% ≈ 21.7% — [판매 수수료 정책](https://kmong.com/support/expert-center/posts/751)

플랫폼이 요율을 바꾸면 `index.html`의 `.chip[data-rate]` 값과 안내 문구만 고치면 됩니다.

## 검증
```bash
python3 _qa/_test.py            # 계산식·배점·DOM 계약·문법·금지어(개인정보) 정적 검사
python3 _qa/_browser_test.py    # 실제 Chromium으로 기능 55개 + 데스크톱·모바일 캡처(_qa/shots)
                                # 사전 준비: pip install playwright && python3 -m playwright install chromium
                                # (테스트 서버가 필요하므로 먼저 python3 -m http.server 8765 실행)
```
최종 검증: 정적 47개 / 브라우저 55개 전부 통과, 콘솔·페이지 오류 0, 320px 가로 스크롤 없음.
