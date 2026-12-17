# 일단, 커피 떡이염 · 택배 주문 페이지

무인카페 **일단, 커피**(경기도 양주시 삼숭로58번길 66 102호)의 떡·간식 **택배 주문 페이지**입니다.
GitHub Pages로 무료 배포되며, 서버나 결제 모듈 없이 동작합니다.

- 주문 페이지: https://sjjakhw2-ui.github.io/ildan-coffee-order/
- 메뉴 관리: https://sjjakhw2-ui.github.io/ildan-coffee-order/admin.html

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 손님용 주문 페이지 (메뉴 사진·장바구니·주문서) |
| `menu.json` | **메뉴 데이터.** 품목·가격·판매여부·사진 경로를 여기서만 고치면 됩니다. |
| `admin.html` | 사장님용 메뉴·가격·사진·배송비 편집기 (사진 올리기 → GitHub 바로 저장 / menu.json 복사·다운로드) |
| `images/` | 메뉴 사진 35개 파일 + 상단 배너 캐릭터 `owner-mascot.png`(따님 3D 캐릭터, 투명 PNG). 메뉴 사진 파일명은 `{id}.jpg` (예: `images/injeolmi-kong.jpg`), 상세 전용 컷은 `{id}-detail.jpg` (예: `images/ice-matbam-detail.jpg`). 메뉴 27종 모두 카드 사진이 있고, 거치대(`stand-1~9.jpg`)처럼 상세 보기용 컷을 더 가진 품목도 있습니다. **27종 모두 사진이 채워져 `사진 준비중` 자리는 없습니다.** |

`index.html`은 화면을 열 때마다 `menu.json?v=날짜`를 새로 불러오므로,
`menu.json`만 바꿔 올리면 주문 페이지에 바로 반영됩니다. (브라우저 캐시에 걸리지 않게 버전을 붙였습니다.)
사진 파일 자체를 같은 이름으로 갈아 끼울 때는 `index.html`의 `ASSET_V`(현재 `20261206g`)를 한 글자 올려 주세요.
상단 배너 오른쪽 캐릭터는 `images/owner-mascot.png`(440×724 투명 PNG, 따님 3D 캐릭터)이며, `index.html`의 `.hero-art` 자리에서 크기·위치를 조정합니다.

> 배포 브랜치: GitHub Pages가 **`gh-pages`** 브랜치를 바라보고 있습니다. `main`과 `gh-pages`는 같은 내용으로 맞춰 두었고,
> GitHub 화면에서 `menu.json`을 직접 고칠 때는 **`gh-pages` 브랜치**에서 고쳐 주세요. (비서에게 맡기시면 둘 다 함께 갱신합니다.)

## 사진 바꾸는 방법 (admin.html에서 바로)

1. `admin.html` 위쪽 **⚙️ GitHub 바로 저장 설정**에 Personal Access Token(`ghp_…`, `repo` 권한)을 한 번만 넣고 **[설정 저장]**.
   토큰은 그 브라우저(폰)에만 저장됩니다. 발급: https://github.com/settings/tokens/new
2. 각 메뉴의 **[📷 사진 변경/올리기]** → 폰 갤러리에서 사진 선택. 자동으로 가로 800px·JPEG로 줄여 미리보기를 보여줍니다.
3. 맨 아래 **[💾 사이트에 바로 저장하기]** → 새 사진은 `images/{id}-{시각}.jpg`로, 이어서 `menu.json`이 `gh-pages`(와 `main`)에 커밋됩니다.
   30초~1분 뒤 주문 페이지에 반영됩니다.

토큰이 없어도 예전처럼 **[menu.json 복사]**·**[내려받기]**로 꺼내 쓸 수 있습니다.

## 배송비 바꾸는 방법 (admin.html 상단 🚚 배송비 설정)

1. `admin.html`을 열면 위쪽에 **🚚 배송비 설정** 카드가 있습니다.
2. **무료배송 기준 금액(원)** 과 **기본 배송비(원)** 두 칸에 원하는 숫자를 넣습니다.
   - 무료배송 기준을 `0`으로 두면 전 상품 무료배송, 기본 배송비를 `0`으로 두어도 무료배송입니다.
3. 입력하는 즉시 `menu.json`의 `shipping.free_threshold`·`shipping.fee`·`shipping.notice`(안내 문구 자동 생성)가 바뀌고,
   카드 아래 **안내 문구 미리보기**와 맨 아래 `menu.json 미리보기`에 반영됩니다.
4. `[💾 사이트에 바로 저장하기]`를 누르면 주문 페이지 상단 배지와 장바구니 배송비 계산이 새 값으로 바뀝니다.

## 방문 · 주문 통계 (admin.html 맨 위 📈 방문 · 주문 통계)

관리자 페이지 맨 위에 **오늘 방문 / 오늘 주문 클릭 / 이번 달 누적 방문 / 이번 달 누적 주문**(예: `12월 누적 방문`) 숫자가 뜹니다. 오른쪽 두 칸은 그 달 1일부터 오늘까지(`일별` 시트의 같은 `YYYY-MM`)를 더한 값입니다. 서버 비용은 0원입니다.

- 집계: `index.html`이 열릴 때 Google Apps Script 웹 앱에 `?type=visit`을 한 번 보내고(같은 탭에서는 1회만), 주문 버튼(문자·복사)을 누르면 `?type=order`를 보냅니다(같은 탭에서 1회만).
- 저장: Google Sheets **일단커피 떡 주문 통계**의 `일별` 시트에 `날짜 / 방문 / 주문 클릭`으로 하루 한 줄씩 쌓입니다.
  https://docs.google.com/spreadsheets/d/10sZOJ0IpzcB1c-2XzfQjns5_g65NaM48yVgGad1cFAI/edit
- 표시: `admin.html`이 같은 웹 앱에서 `?type=stats`를 JSONP로 읽어 카드에 보여줍니다. `[↻ 새로고침]`으로 즉시 갱신. 응답 필드는 `todayVisits`·`todayOrders`·`monthVisits`·`monthOrders`·`monthNum`이고, 전체 누적 `totalVisits`·`totalOrders`도 함께 내려옵니다.
- 관리자 페이지 방문은 집계에서 빠집니다. 같은 사람이 창을 새로 열면 다시 세어질 수 있어 '회'로 표시합니다.
- 웹 앱 주소(두 파일에 들어 있음): `https://script.google.com/macros/s/AKfycbwcUNwjFFt05d6IU5pJd5u0hcru3q6tunRcqVwmMZBlonXFAbOJWx2y-_gtJJNeoy1cgw/exec`
  스크립트: https://script.google.com/home/projects/1AcUWPLvZneWqKKeioODk_YCoexb57nW2wOllx4xqCUXxtsksqaPikJva/edit
  (코드를 고치면 **배포 → 배포 관리 → 수정 → 새 버전**으로 올려야 라이브에 반영됩니다.)

## 메뉴 고치는 방법 (둘 중 편한 쪽)

**1) 편집기에서 클릭으로**
1. `admin.html`을 엽니다.
2. 가격·이름을 고치고, `판매중` 스위치로 품절(숨김)을 정하고, 필요하면 `＋ 새 메뉴 추가`·`✕` 삭제를 씁니다.
3. `[수정된 menu.json 복사]` 또는 `[menu.json 다운로드]`를 누릅니다.
4. 복사한 내용을 비서에게 보내거나, GitHub에서 `menu.json` 파일을 열어 붙여넣고 커밋합니다.

**2) GitHub에서 직접**
`menu.json` 파일을 열어 값을 고치고 `Commit changes`를 누릅니다(브랜치는 `gh-pages`). 반영까지 1분 정도 걸립니다.

## menu.json 형식

```json
{
  "updated_at": "2026-12-06",
  "shipping": { "free_threshold": 50000, "fee": 3000, "notice": "5만 원 이상 무료배송 · 미만 시 배송비 3,000원" },
  "items": [
    {
      "id": "injeolmi-kong",
      "category": "설기·인절미·전통떡",
      "image": "images/injeolmi-kong.jpg",
      "name": "콩고물 인절미",
      "unit": "1봉 200g",
      "price": 4980,
      "original_price": 8400,
      "available": true,
      "note": "냉동 보관 · 드시기 전 실온에서 10분쯤 해동"
    }
  ]
}
```

- `id`: 품목 고유값(영문·숫자). 한 번 정하면 바꾸지 않는 것이 좋습니다. 장바구니 저장에 쓰입니다.
- `category`: `설기·인절미·전통떡` / `찹쌀떡·빙고` / `간식·기타`
- `image`: 카드 썸네일 경로(예: `images/injeolmi-kong.jpg`). 비우면 `사진 준비중` 자리표시가 나옵니다.
- `detail_images`: (선택) 상세 보기 모달에 세로로 보일 이미지 경로 배열. 있으면 카드에 `📄 상세 보기 (N장)` 버튼이 생깁니다.
- `price`: 방문 할인가(정수, 원)
- `original_price`: 소비자가. 모르면 `null`
- `available`: `false`이면 주문 페이지에서 숨겨집니다(품절).
- `note`: 카드에 표시되는 짧은 안내 한 줄. 없으면 `""` 또는 생략.

## 주문 흐름

1. 손님이 메뉴를 담고 받는 분·연락처·주소를 입력합니다.
2. `📱 문자로 주문 요청하기` → 휴대폰 문자 앱에 주문서가 채워집니다(010-7751-2517).
   `📋 주문서 복사하기` → 카카오톡·문자에 붙여넣을 수 있게 복사됩니다.
3. 사장님이 확인 후 **입금 계좌와 발송 일정을 문자로 회신**합니다.

계좌번호는 페이지에 노출하지 않습니다. 배송비는 `menu.json`의 `shipping` 값(현재 상품 합계 50,000원 이상이면 0원, 그 미만은 3,000원)을 따릅니다.

## 배송 제외 품목

얼음컵, 쫀득한 찰떡아이스, 찰떡 아이스 in 우주 떡집, 아이스 홍시는 택배가 어려워 목록에서 제외했습니다.
필요하면 `menu.json`에 `"available": true`로 다시 넣을 수 있습니다.
