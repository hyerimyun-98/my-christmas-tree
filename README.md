# 🎄 나만의 크리스마스 트리

트리를 만들고 링크를 공유하면, 링크로 들어온 사람 누구나 메시지를 달 수 있는 코딩(ASCII) 크리스마스 트리예요.
메시지가 10개 쌓일 때마다 트리가 레벨업하고(최대 16), 이스터에그 16개가 숨어 있어요.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 사이트 전체 (첫 화면 + 트리) |
| `manifest.json`, `sw.js` | 홈 화면 앱(PWA) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | 앱 아이콘 |
| `firebase-rules.json` | Firebase 규칙 (GitHub에는 안 올려도 돼요) |

## 설치 순서

1. **Firebase 프로젝트 만들기**: [console.firebase.google.com](https://console.firebase.google.com) → 프로젝트 추가 → 빌드 → Realtime Database → 데이터베이스 만들기 (위치: 싱가포르 `asia-southeast1`, **잠금 모드**로 시작)
2. **규칙 붙여넣기**: Realtime Database → 규칙 탭 → `firebase-rules.json` 내용을 통째로 붙여넣고 **게시**
3. **주소 넣기**: 데이터 탭 위쪽의 주소(`https://…firebasedatabase.app`)를 복사해서 `index.html`의 `FIREBASE_DB_URL: ""` 따옴표 안에 붙여넣기
4. **GitHub에 올리기**: 새 저장소에 파일들을 올리고 → Settings → Pages → Branch `main` / `(root)` → Save
5. 1~2분 뒤 `https://아이디.github.io/저장소이름/` 에 들어가서 트리를 만들고, 나온 링크를 공유하면 끝!

## 동작 방식

- 트리 링크: `…/?t=트리ID` — 데이터는 Firebase `trees/{트리ID}/` 아래에 저장돼요.
- 트리를 만든 기기만 트리 이름·집 모양·색·꼭대기 글자를 바꿀 수 있어요 (🎨 내 트리).
- 메시지는 쓴 기기에서만 수정·삭제할 수 있어요.
- 로그인이 없어서 "기기"로 주인을 구분해요. 트리를 만든 폰에서 꾸미기를 하세요.
- 미리보기: 주소 뒤에 `?preview=75`를 붙이면 가짜 메시지 75개로 레벨을 확인할 수 있어요 (저장 안 됨).
