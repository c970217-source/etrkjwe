# 🚀 Firebase 설정 완료 - 다음 단계

## ✅ Firebase 설정이 코드에 적용되었습니다!

```javascript
projectId: "learning-platform-860a9"
appId: "1:689831258884:web:a5f30c1cc44f91ad9bfe51"
```

---

## ⚠️ 중요! 지금 바로 해야 할 일

### 1️⃣ Firestore 보안 규칙 설정 (필수!)

현재 오류 발생:
```
Missing or insufficient permissions
```

이는 Firestore 데이터베이스 접근 권한이 없기 때문입니다.

#### 해결 방법:

1. **Firebase Console 접속**
   - https://console.firebase.google.com/project/learning-platform-860a9/firestore

2. **"규칙" 탭 클릭**

3. **아래 코드 전체 복사 후 붙여넣기**

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // ==========================================
    // 🔒 영구 보안 규칙 (평생 무료 사용)
    // ==========================================
    
    // 사용자 컬렉션
    match /users/{userId} {
      // 로그인한 사용자는 본인 정보 읽기 가능
      allow read: if request.auth != null && request.auth.uid == userId;
      
      // 관리자는 모든 사용자 정보 읽기 가능
      allow read: if request.auth != null && 
                     exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
                     get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
      
      // 회원가입 시 자기 정보 생성 가능
      allow create: if request.auth != null && request.auth.uid == userId;
      
      // 관리자는 역할 변경 가능
      allow update: if request.auth != null &&
                       exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
                       get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
      
      // 관리자는 삭제 가능
      allow delete: if request.auth != null &&
                       exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
                       get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // 문제 컬렉션
    match /questions/{questionId} {
      // 로그인한 사용자는 읽기 가능
      allow read: if request.auth != null;
      
      // 관리자만 생성/수정/삭제 가능
      allow create, update, delete: if request.auth != null &&
                                       exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
                                       get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // 결과 컬렉션
    match /results/{resultId} {
      // 본인 결과는 읽기 가능
      allow read: if request.auth != null && resource.data.userId == request.auth.uid;
      
      // 관리자는 모든 결과 읽기 가능
      allow read: if request.auth != null &&
                     exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
                     get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
      
      // 본인만 결과 생성 가능
      allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
      
      // 관리자는 채점 수정 가능
      allow update: if request.auth != null &&
                       exists(/databases/$(database)/documents/users/$(request.auth.uid)) &&
                       get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
  }
}
```

4. **"게시" 버튼 클릭**

---

## 📋 전체 체크리스트

### ✅ 완료된 작업
- [x] Firebase 프로젝트 생성
- [x] Firebase 설정 코드에 적용
- [x] `index.html` 수정 완료

### 🔄 지금 해야 할 작업
- [ ] **Firestore 보안 규칙 설정** ← 🔥 필수!
- [ ] Authentication 활성화 확인
- [ ] GitHub에 업로드
- [ ] 배포

---

## 🎯 단계별 가이드

### Step 1: Firestore 규칙 설정 (2분)

1. 이 링크로 바로 이동:
   https://console.firebase.google.com/project/learning-platform-860a9/firestore/rules

2. 위의 보안 규칙 코드 복사

3. 붙여넣기 → "게시" 버튼 클릭

### Step 2: Authentication 확인 (1분)

1. 이 링크로 이동:
   https://console.firebase.google.com/project/learning-platform-860a9/authentication/providers

2. "이메일/비밀번호" 사용 설정 확인
   - 이미 활성화되어 있으면 OK
   - 비활성화되어 있으면 클릭 → "사용 설정" → "저장"

### Step 3: GitHub 업로드

```bash
git add index.html README.md
git commit -m "Firebase 연동 완료"
git push
```

### Step 4: 배포

Publish 탭 → Deploy 버튼 클릭!

---

## 💡 자주 묻는 질문

### Q: 보안 규칙을 안 바꾸면?
A: 현재 오류("Missing permissions")가 계속 발생하여 **아무것도 작동하지 않습니다**.

### Q: 테스트 모드로 하면?
A: 30일 후 자동으로 차단됩니다. 위의 영구 규칙을 사용하세요.

### Q: GitHub에 올리면 내 Firebase 키가 노출되나요?
A: Firebase Web SDK의 API Key는 **공개되어도 안전**합니다. 보안은 Firestore 규칙으로 제어됩니다.

### Q: 평생 무료인가요?
A: 네! 무료 플랜 제한:
- 읽기: 하루 50,000건
- 쓰기: 하루 20,000건
- 일반 사용에 충분합니다.

---

## 🚨 중요 공지

**보안 규칙을 설정하지 않으면 앱이 작동하지 않습니다!**

위의 Step 1을 **지금 바로** 진행해주세요!

---

## ✅ 완료 후 확인

보안 규칙 설정 후:

1. `index.html` 파일을 브라우저로 열기
2. 콘솔(F12)에서 오류 없이 "Firebase 초기화 완료" 확인
3. 로그인 페이지 정상 표시
4. admin / 1234 로그인 시도

---

## 📞 문제 발생 시

오류 메시지를 복사해서 알려주세요!

**개발 완료일**: 2026-03-03  
**버전**: v5.0.0  
**Firebase 프로젝트**: learning-platform-860a9
