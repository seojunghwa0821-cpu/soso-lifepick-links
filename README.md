# 🌿 소소한 생활픽 — 링크 모음 페이지

인스타그램 **[@soso.lifepick](https://www.instagram.com/soso.lifepick/)** 프로필 링크 1개로
모든 쿠팡 파트너스 상품을 모아 보여 주는 가벼운 정적 페이지입니다.

- 배포 주소: https://seojunghwa0821-cpu.github.io/soso-lifepick-links/
- 저장소: https://github.com/seojunghwa0821-cpu/soso-lifepick-links (public)
- 호스팅: GitHub Pages (`main` 브랜치 루트)

## 파일 구성

```
index.html          페이지 전체 (HTML + CSS + JS 한 장)
assets/momo.png     모모 프로필 이미지 (360×360)
assets/favicon.png  탭 아이콘 (64×64)
README.md           이 문서
```

## 새 상품 추가하는 법

`index.html` 안의 `const PRODUCTS = [ ... ];` 배열 **맨 위(최신순)**에 블록을 하나 추가합니다.
그리고 파일 하나 아래의 `CATEGORIES` 배열에 새 카테고리가 필요하면 한 단어만 더해 주세요.

```js
  {
    category: "단열템",                 // 홈카페템 | 청소템 | 단열템 | 주방템 | 냉장고템 | 충전템 | 스킨템 (필터 칩과 연결)
    title: "단열템 2. 상품 이름",        // 카드 제목 (카테고리 번호. 상품명)
    desc: "한 줄 설명이 들어갑니다.",     // 카드 설명 (한 문장, 짧고 담백하게)
    price: "쿠팡 3만 원대",              // 선택 사항. 가격을 강조할 상품만 넣습니다 (없으면 이 줄을 지우세요)
    url: "https://link.coupang.com/a/XXXX", // 쿠팡 파트너스 단축 링크 — 한 글자도 바꾸지 말 것!
    badge: "NEW · 오늘 릴스"            // 선택 사항. 없으면 이 줄을 지우세요.
  },
```

- 저장 후 GitHub(`main` 브랜치)에 올리면 1~2분 안에 GitHub Pages에 자동 반영됩니다.
- `category`는 아래 `CATEGORIES` 배열의 이름과 똑같이 맞춰야 필터 칩에 잡힙니다.
  - 현재 순서: `전체 / 스킨템 / 홈카페템 / 청소템 / 단열템 / 주방템 / 냉장고템 / 충전템`
  - 새 카테고리 색을 바꾸고 싶으면 CSS의 `.tag.is-*` 클래스에 색 한 쌍만 추가하면 됩니다.
- `NEW` 배지가 오래된 상품에 남아 있지 않게, 새 릴스를 올린 날에만 붙이고 다음에 추가할 때 지워 주세요.

## 현재 등록된 상품 (최신순 10개)

| # | 카테고리 | 상품명 | 가격 표시 | 배지 | 단축 링크 |
|---|---|---|---|---|---|
| 1 | 스킨템 | 스킨템 1. 라로슈포제 시카플라스트 멀티 리페어 크림 B5 (100mL) | 쿠팡 3만 원대 | NEW · 오늘 릴스 | https://link.coupang.com/a/jJFF6OcY9c |
| 2 | 홈카페템 | 홈카페템 1. 전동 우유 거품기 | — | — | https://link.coupang.com/a/jGvHsyVC1Y |
| 3 | 청소템 | 청소템 1. 코멧 스프레이 밀대걸레 세트 | — | — | https://link.coupang.com/a/jE5HG55ljE |
| 4 | 단열템 | 단열템 1. 탐사 국내생산 3중 단열뽁뽁이 | — | — | https://link.coupang.com/a/jDsuRocjsq |
| 5 | 주방템 | 주방템 1. 아스토니쉬 멀티 찌든때 키친샤인 | — | — | https://link.coupang.com/a/jBcNAV8MhM |
| 6 | 냉장고템 | 냉장고템 1. 도어포켓 정리함 | — | — | https://link.coupang.com/a/jztt47kY0a |
| 7 | 냉장고템 | 냉장고템 2. 회전 트레이 | — | — | https://link.coupang.com/a/jztwX7pGAC |
| 8 | 냉장고템 | 냉장고템 3. 봉지집게 | — | — | https://link.coupang.com/a/jzty5EgTIa |
| 9 | 충전템 | 충전템 1. 침대 걸이형 수납함 | — | — | https://link.coupang.com/a/jxTsWxNax2 |
| 10 | 충전템 | 충전템 2. 벨크로 케이블타이 롤 | — | — | https://link.coupang.com/a/jxTumdXFlY |

## 꼭 지켜야 할 것

- **공정위 문구**는 페이지 하단에 그대로 유지합니다:
  `이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 모든 상품 버튼에는 `target="_blank" rel="noopener noreferrer sponsored"`가 들어가 있습니다.
- 이 페이지는 **@soso.lifepick 전용**입니다. 강사 홈페이지(`seojunghwa.com`)와는 별개의 저장소입니다.
