# RecyCup (DKU Zerotone Hackathon)

단국대학교 교내 해커톤 **Zerotone**에서 제작한 프로젝트입니다.  
모바일 앱에서 **빈 컵 사진 + 쓰레기통(또는 버리는 장면) 사진**을 촬영해 서버로 업로드하고, 추론 결과가 통과되면 **Firestore에 인증 기록/마일리지**가 저장됩니다.

---

## 소개 
AI 기반 재활용 인증 및 마일리지 적립을 통해 올바른 분리배출을 유도하는 환경 보호 어플

---

## 구성
- **Frontend (Expo / React Native)**: 로그인, 촬영/업로드, 지도, 마이페이지
- **Backend (Flask)**: 이미지 추론 API (`/predict`, `/detect`)
- **Firebase**: Auth(이메일/비밀번호), Firestore(유저/인증 기록)

---

## 주요 기능
- Firebase Auth 로그인/회원가입
- 인증: 사진 2장 업로드 → 통과 시 마일리지 +10, 인증횟수 +1
- 지도: 쓰레기통 위치 + 내 인증 위치 표시
- 마이페이지: 레벨/뱃지/활동 기록/로그아웃

---

## Tech Stack
- Frontend: React Native (Expo), React Navigation
- Backend: Flask, TensorFlow(Keras), ONNX Runtime
- Auth/DB: Firebase Auth, Firestore
- Map/Location: react-native-maps, expo-location

---

## 폴더 구조


```
Zerotone/
├─ assets/
├─ backend/
│  └─ backend.py
├─ requirements.txt
├─ App.js
├─ firebaseConfig.js
├─ package.json
├─ package-lock.json
├─ app.json
├─ .gitignore
└─ README.md
```

---

## API
### POST /predict - 빈 컵 분류
- Request: `multipart/form-data`
  - key: `file` (image)
- Response 예시
```json
{ "result": "empty", "probability": 0.93 }
```

### POST /detect - 쓰레기통 탐지
- Request: `multipart/form-data`
  - key: `image` (image)
- Response 예시
```json
{ "detected": true, "score": 0.52 }
```

## 앱 실행 ##
 
npm install
npm start