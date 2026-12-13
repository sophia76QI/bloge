# 산과들비빔밥 본점 — 홍보용 랜딩 페이지

손님이 휴대폰으로 보는 1페이지 웹사이트입니다. (한국어 / English / 中文)

- `index.html` : 페이지 전체 (HTML·CSS·JS 한 파일)
- `img/` : 메뉴판에서 잘라낸 작은 원본 사진 17장 + 메뉴판 원본(`menu.jpg`)
- `img/hd/` : 페이지에 실제로 쓰는 사진 (가로 900px)
  - 메뉴 사진 17장: 위 원본을 힉스필드(GPT Image 2)로 **같은 구도 그대로 선명하게만** 복원
  - `hero.jpg`: 첫 화면 대문 사진 (힉스필드로 새로 생성한 상차림 이미지)
  - AI 이미지라서 페이지에 "※ 사진은 이해를 돕기 위한 이미지로, 실제 음식과 다를 수 있어요" 안내를 넣었어요
- `photos/` : 실제 음식 사진을 넣을 곳 → [photos/README.md](photos/README.md) 참고

> 이 폴더가 **원본(마스터)** 입니다. claude.ai 아티팩트 "산과들비빔밥 본점"은 미리보기용 옛 사본이에요.

## Vercel로 배포하기 (처음 한 번)

1. https://vercel.com 접속 → **Continue with GitHub** 로 로그인 (Hobby 요금제 = 무료)
2. **Add New… → Project** → 저장소 목록에서 `sophia76QI/bloge` 의 **Import**
   - 목록에 안 보이면 "Adjust GitHub App Permissions"에서 bloge 저장소 접근을 허용
3. 설정 화면에서
   - **Project Name** : `sangwadeul-jeju` 처럼 영어로 → 주소가 `sangwadeul-jeju.vercel.app` 이 됩니다
   - **Root Directory** : **Edit** 눌러서 `sangwadeul` 선택 ← 가장 중요!
   - **Framework Preset** : `Other` (빌드 명령 없음)
4. **Deploy** → 1분 안에 주소가 나옵니다
5. 배포 후 **Settings → Git → Production Branch** 가 `main` 인지 확인
   (이 작업 내용이 `main` 에 합쳐져야 정식 주소에 반영됩니다)

## 수정하면?

GitHub에 올리기만 하면 Vercel이 자동으로 다시 배포합니다. (1분 이내)

## 배포 후 할 일

- 정식 주소가 정해지면 → QR코드 만들기, 카톡·인스타 미리보기 이미지(`og:image`) 넣기
