# 오늘의 생활꿀팁 · 추천템 모음

인스타그램 [`@_ggul_tip_`](https://www.instagram.com/_ggul_tip_/) 릴스에 소개한 쿠팡 파트너스 상품을 한 페이지에 모은 링크허브입니다.

- 페이지: https://ggul-tip.github.io/
- 데이터: [`products.json`](products.json)
- 화면: `index.html` (GitHub Pages, `main` 브랜치 / 루트)

## 구조

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 UI. 실행될 때 `products.json`을 불러와 카드를 그립니다. 상품이 늘어도 이 파일은 고칠 필요가 없습니다. |
| `products.json` | 상품 목록. **배열 맨 앞이 가장 최신**이고, 그 항목에 `오늘의 릴스 추천템` 배지가 붙습니다. |

## 새 회차 상품 추가하기

1. 저장소를 클론합니다.

   ```bash
   git clone https://github.com/ggul-tip/ggul-tip.github.io.git && cd ggul-tip.github.io
   ```

2. `products.json`의 `items` 배열 **맨 앞**에 새 항목을 넣고 `updated` 날짜를 오늘로 바꿉니다.

   ```json
   {
     "id": "짧은-영문-식별자-YYYYMMDD",
     "date": "YYYY-MM-DD",
     "tag": "주제 태그",
     "emoji": "🧴",
     "topic": "그날 릴스 주제",
     "name": "쿠팡 상품명 그대로",
     "price": "9,900원",
     "reason": "왜 이 제품을 추천했는지 한 줄",
     "reviews": "상품평 1,234건",
     "link": "https://link.coupang.com/a/XXXX",
     "reel": "https://www.instagram.com/reel/XXXX/"
   }
   ```

   - `link`는 쿠팡 파트너스 단축 링크를 그대로 넣습니다. `lptag=AF7935278`이 최종 URL에 붙는지 한 번 확인하세요.
   - `reviews`는 모르면 빈 문자열 `""`로 두면 화면에서 빠집니다. `reel`도 없으면 생략됩니다.

3. JSON이 깨지지 않았는지 확인하고 올립니다.

   ```bash
   python3 -c "import json;d=json.load(open('products.json'));print(len(d['items']),'items ok')"
   git add products.json && git commit -m "추천템 추가: 상품명 (YYYY-MM-DD)" && git push
   ```

4. 1~2분 뒤 https://ggul-tip.github.io/ 를 새로고침해 맨 위 카드를 확인합니다.

## 지켜야 할 것

- 개인 실명·전화번호·사업자 정보는 넣지 않습니다.
- 하단 공정위 대가성 고지 문구는 지우지 않습니다.
- 가격은 확인 시점 기준이므로 페이지에서 "시점에 따라 달라질 수 있음"을 함께 안내합니다.
