# 🚇 서울 지하철 정차역 알림 PWA

## 📁 파일 구조
```
subway-pwa/
├── index.html          ← 메인 앱 (1~9호선 전체 역 데이터 포함)
├── manifest.json       ← PWA 설정 파일
├── service-worker.js   ← 오프라인 캐싱 + Push 알림
├── icons/              ← 앱 아이콘 (72~512px)
└── README.md
```

## 🚀 배포 방법 (무료 HTTPS 필수)

### ① GitHub Pages (추천)
```bash
git init && git add .
git commit -m "subway pwa init"
git remote add origin https://github.com/[아이디]/subway-alarm.git
git push -u origin main
```
저장소 Settings > Pages > Branch: main 선택 → 저장  
→ https://[아이디].github.io/subway-alarm 접속

### ② Netlify (드래그&드롭, 가장 쉬움)
1. netlify.com 접속 → 로그인
2. subway-pwa 폴더 전체를 드래그&드롭
3. 즉시 HTTPS URL 발급 완료

### ③ Vercel CLI
```bash
npm i -g vercel && vercel --prod
```

## 📱 홈화면 추가 (앱처럼 사용)

| 기기 | 방법 |
|---|---|
| **Android Chrome** | 주소창 우측 메뉴(⋮) → "홈 화면에 추가" |
| **iOS Safari** | 공유버튼(□↑) → "홈 화면에 추가" |
| **PC Chrome** | 주소창 우측 설치 아이콘 클릭 |

## ⚠️ 주의사항
- **반드시 HTTPS**에서 실행 (localhost는 개발용 허용)
- Push 알림은 브라우저 권한 허용 필요
- 서울시 실시간 API: data.seoul.go.kr 무료 키 발급 후 연동 가능
