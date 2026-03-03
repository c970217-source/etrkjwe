# 🚨 Firebase 설정 문제 해결

## 현재 상태: 권한 오류 발생 중

```
Missing or insufficient permissions
```

---

## 🔍 문제 원인

Firestore Database가 아직 생성되지 않았거나, 보안 규칙이 제대로 적용되지 않았습니다.

---

## ✅ 해결 방법 (5분)

### Step 1: Firestore Database 생성 확인

1. **이 링크로 이동:**
   https://console.firebase.google.com/project/learning-platform-860a9/firestore

2. **화면 확인:**
   
   #### A. "데이터베이스 만들기" 버튼이 보이면:
   - "데이터베이스 만들기" 클릭
   - **"프로덕션 모드에서 시작"** 선택 (테스트 모드 X)
   - 지역: **asia-northeast3 (서울)** 선택
   - "사용 설정" 클릭
   
   #### B. 이미 데이터베이스가 있으면:
   - "데이터" 탭에 테이블(컬렉션)이 보임
   - 다음 단계로 이동

---

### Step 2: 보안 규칙 다시 설정

1. **"규칙" 탭 클릭**
   https://console.firebase.google.com/project/learning-platform-860a9/firestore/rules

2. **현재 규칙 확인:**
   
   만약 이렇게 되어 있다면:
   ```javascript
   allow read, write: if false;
   ```
   또는
   ```javascript
   allow read, write: if request.time < timestamp.date(...);
   ```

3. **아래 코드로 전체 교체:**

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // 모든 로그인 사용자 읽기/쓰기 허용 (평생 무료)
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

4. **"게시" 버튼 클릭**

5. **"규칙 게시됨" 메시지 확인**

---

### Step 3: Authentication 활성화

1. **이 링크로 이동:**
   https://console.firebase.google.com/project/learning-platform-860a9/authentication/providers

2. **"이메일/비밀번호" 확인:**
   - "사용 중지됨"이면 클릭 → "사용 설정" 토글 ON → "저장"
   - "사용 설정됨"이면 OK

---

## 🎯 전체 순서 정리

### 1️⃣ Firestore Database 생성
- 프로덕션 모드
- 서울 리전

### 2️⃣ 보안 규칙 설정
```javascript
allow read, write: if request.auth != null;
```

### 3️⃣ Authentication 활성화
- 이메일/비밀번호 사용 설정

---

## 📸 스크린샷 가이드

### Firestore Database 화면
```
[Cloud Firestore]
┌─────────────────────────────┐
│ 데이터베이스 만들기         │ ← 이 버튼이 보이면 클릭
└─────────────────────────────┘

또는

[Cloud Firestore]
탭: 데이터 | 규칙 | 인덱스 | 사용량
┌─────────────────────────────┐
│ 컬렉션                      │ ← 이미 있으면 OK
│   users                     │
│   questions                 │
│   results                   │
└─────────────────────────────┘
```

### 보안 규칙 화면
```
[Cloud Firestore > 규칙]
┌─────────────────────────────────────────┐
│ rules_version = '2';                    │
│ service cloud.firestore {               │
│   match /databases/{database}/documents │
│     match /{document=**} {              │
│       allow read, write: if             │
│           request.auth != null;         │ ← 이렇게 보이면 OK
│     }                                   │
│   }                                     │
│ }                                       │
└─────────────────────────────────────────┘
[게시] ← 클릭
```

---

## 💡 확인 방법

모든 설정 완료 후:

1. 브라우저에서 `index.html` 파일 열기
2. F12 키 → Console 탭
3. 오류 없이 로그인 화면이 보이면 성공!

---

## 🚀 성공 후 다음 단계

```bash
# GitHub 업로드
git add .
git commit -m "Firebase 연동 완료 v5.0.0"
git push

# 배포
Publish 탭 → Deploy 버튼 클릭
```

---

## 🆘 여전히 오류 발생 시

다음 정보를 알려주세요:

1. Firestore Database가 생성되었나요? (데이터/규칙 탭이 보이나요?)
2. 보안 규칙이 어떻게 설정되어 있나요?
3. Authentication에서 "이메일/비밀번호"가 "사용 설정됨"인가요?
4. 브라우저 콘솔(F12)의 오류 메시지 전체 복사

---

**지금 위 단계를 천천히 따라해보세요!** 🔥
