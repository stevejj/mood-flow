# 오늘의 결 — 감정 기록 PWA

홈 화면에 설치해서 쓰는 감정 기록 앱이에요. GitHub Pages에 올리면
Claude 계정 없이도, 오프라인에서도 폰에서 앱처럼 쓸 수 있어요.

## 배포하는 방법 (GitHub 웹사이트에서, 코딩 없이)

1. **github.com**에 로그인 → 오른쪽 위 **+** → **New repository**
   - Repository name: 원하는 이름 (예: `mood-flow`)
   - Public으로 설정 (Pages 무료 사용을 위해 필요)
   - **Create repository**

2. 방금 만든 저장소 페이지에서 **Add file → Upload files** 클릭

3. 이 폴더 안의 파일 5개를 전부 드래그해서 올리기
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-512-maskable.png`

4. 아래 **Commit changes** 클릭해서 저장

5. 저장소 상단 메뉴 **Settings → Pages** 이동

6. **Build and deployment → Source**를 **Deploy from a branch**로 설정
   - Branch: `main` (또는 `master`), 폴더: `/ (root)` 선택 → **Save**

7. 1~2분 기다리면 페이지 상단에 다음과 같은 주소가 생겨요:
   ```
   https://[내아이디].github.io/mood-flow/
   ```
   이 주소가 완성된 앱 링크예요.

## 폰에 설치하기

1. 폰 브라우저(사파리/크롬)로 위 주소 접속
2. **아이폰**: 하단 공유 버튼 → 홈 화면에 추가
   **안드로이드**: 우측 상단 메뉴 → 앱 설치 (자동으로 설치 팝업이 뜰 수도 있어요)
3. 홈 화면에 아이콘이 생기고, 탭하면 브라우저 주소창 없이 앱처럼 열려요
4. 한 번 접속한 뒤에는 **오프라인에서도** 열리고 기록도 저장돼요

## 데이터는 어디에 저장되나요?

이 폰의 브라우저 저장공간(localStorage)에 저장돼요.
- 같은 폰, 같은 브라우저에서는 계속 유지돼요
- 다른 폰이나 다른 브라우저와는 자동으로 동기화되지 않아요
  (각자 설치한 기기마다 독립적으로 기록이 쌓여요)
- 브라우저의 "방문 기록/데이터 삭제"를 하면 기록이 함께 사라질 수 있어요

## 업데이트하고 싶을 때

나중에 디자인이나 기능을 더 바꾸고 싶으면, 수정한 `index.html`을
GitHub 저장소에 다시 업로드(덮어쓰기)하면 돼요. Claude한테 다시
요청해서 파일을 받은 뒤 같은 방식으로 업로드하면 됩니다.
