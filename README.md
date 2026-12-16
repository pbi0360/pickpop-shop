# 픽팝 PickPop 쇼핑페이지

유튜브 채널 **픽팝 PickPop (@2개의세상)** 프로필에 거는 모바일 쇼핑 링크허브입니다.

**공개 주소: https://pbi0360.github.io/pickpop-shop/**

- `index.html` 한 파일로 완결됩니다(외부 CDN·서버·DB 없음). GitHub Pages(`main` 브랜치, `/` 루트)로 서비스됩니다.
- 쇼츠별 링크는 `?item=<상품 id>`로 걸 수 있습니다. 예) `?item=kiko-gloss`, `?item=mediheal-mask`
- 가격은 표시하지 않습니다. 판매처에서 확인하는 구조입니다.
- 상품·묶음 수정은 `index.html`의 `PRODUCTS`·`BUNDLES`·`STORES` 배열을 고쳐 `main`에 푸시하면 반영됩니다.
