# 🕯️ 웨딩샘터 가정예배 (Evening Sanctuary)

청년부 웨딩샘터 가정들이 주중에도 부담 없이 가정예배를 드리고, 관리자가 참여 현황과 기도제목을 한눈에 확인할 수 있는 **모바일 웹앱(PWA)** 소스입니다.

---

## 📁 폴더 구성
- `index.html`: 앱 전체 UI 및 로직 (Firebase Firestore 연동 포함)
- `manifest.json`: 모바일 홈 화면에 앱처럼 설치하기 위한 PWA 설정 파일
- `sw.js`: 오프라인 기본 캐싱 및 PWA 설치 지원 서비스 워커
- `icon.svg`: 앱 아이콘
- `README.md`: 배포 및 Firebase 연동 가이드

---

## 🚀 1. Firebase 실시간 데이터베이스 연결하기 (무료)

현재 상태 그대로 배포해도 각 기기에서 테스트(로컬 모드)할 수 있지만, **여러 가정의 예배 완료 여부를 관리자가 실시간으로 확인하려면** 아래 순서대로 Firebase 설정값만 붙여넣으면 됩니다.

1. [Firebase 콘솔](https://console.firebase.google.com/) 접속 → **프로젝트 추가**
2. 좌측 메뉴 **빌드 > Firestore Database** → **데이터베이스 만들기** (테스트 모드 시작 추천)
3. 프로젝트 설정(⚙️) > 일반 > **내 앱(웹 `</>`) 추가** → 생성되는 `firebaseConfig` 복사
4. `index.html` 파일을 열어 상단 `<script>` 안의 `FIREBASE_CONFIG` 부분에 복사한 값을 붙여넣고 저장합니다.
5. 필요 시 `const ADMIN_PIN = "1234";` 부분에서 관리자 비밀번호를 원하는 번호로 변경하세요.

---

## 🌐 2. GitHub 업로드 및 무료 배포 (GitHub Pages / Vercel)

### 방법 A: GitHub Pages로 1분 만에 배포하기
1. GitHub에서 새 저장소(Repository)를 만듭니다. (예: `wedding-worship-app`)
2. 압축을 푼 5개 파일(`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`)을 저장소에 업로드합니다.
3. 저장소 상단 **Settings > Pages** 메뉴로 이동합니다.
4. **Branch**를 `main` (또는 `master`), 폴더를 `/ (root)`로 선택하고 **Save**를 누릅니다.
5. 1~2분 후 생성되는 `https://아이디.github.io/wedding-worship-app/` 주소를 웨딩샘터 단톡방에 공유하면 끝입니다!

### 방법 B: Vercel로 배포하기
1. [Vercel](https://vercel.com/)에 GitHub 계정으로 로그인합니다.
2. **Add New > Project**에서 방금 만든 GitHub 저장소를 선택하고 **Deploy**를 누릅니다.

---

## 📱 3. 모바일 홈 화면에 앱처럼 추가하는 방법
- **아이폰 (Safari):** 링크 접속 → 하단 공유 버튼(⬆️) → **홈 화면에 추가**
- **안드로이드 (Chrome):** 링크 접속 → 우측 상단 메뉴(⋮) → **앱 설치** 또는 **홈 화면에 추가**
