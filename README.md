# 카카오페이 역기획 리서치

6명 팀이 카카오페이를 종합 금융 슈퍼앱 관점에서 분석하기 위한 리서치 가이드 페이지.

## 라이브 페이지

https://suyeonoh-web.github.io/kakaopay-reverse-research/

## 기능

- 모든 글자 **클릭해서 직접 수정** 가능
- 영역 위에 마우스 올리면 **✕ 버튼으로 삭제** 가능
- 팀원 이름·진행 상태·마감일·메모 입력
- **Firebase 실시간 동기화** (설정 시) — 팀원이 동시에 편집하면 즉시 반영
- JSON으로 내보내기 / 가져오기 (백업·복원용)
- 인쇄 / PDF 출력 지원

## Firebase 설정 (실시간 공유를 원할 때)

설정하지 않아도 페이지는 작동해요(각자 브라우저에만 저장). 팀원이 같은 화면을 동시에 편집하려면 Firebase 설정이 필요합니다.

### 1단계: Firebase 프로젝트 만들기 (3분)

1. https://firebase.google.com 접속, 구글 계정 로그인
2. 좌상단 **"Get started"** 또는 **콘솔로 이동** 클릭
3. **"프로젝트 추가"** → 프로젝트 이름 입력 (예: `kakaopay-research`)
4. Google Analytics는 **사용 안 함** 선택 가능
5. **"프로젝트 만들기"** 클릭

### 2단계: Realtime Database 활성화

1. 좌측 메뉴 **"빌드" → "Realtime Database"**
2. **"데이터베이스 만들기"** 클릭
3. 위치: **"asia-southeast1"** (싱가포르) 권장
4. 보안 규칙: **"테스트 모드에서 시작"** 선택 → 사용 시작

### 3단계: 익명 로그인 활성화

1. 좌측 메뉴 **"빌드" → "Authentication"**
2. **"시작하기"** 클릭
3. 로그인 방법 탭 → **"익명"** 클릭 → 활성화 → 저장

### 4단계: 웹앱 등록 + config 받기

1. 프로젝트 개요 페이지로 돌아가서 **"</>" (웹) 아이콘** 클릭
2. 앱 닉네임 입력 (예: `kakaopay-web`) → **앱 등록**
3. 보여지는 **`firebaseConfig`** 객체를 통째로 복사

```javascript
// 이런 게 보일 거예요
const firebaseConfig = {
  apiKey: "AIzaSyXXXXX...",
  authDomain: "kakaopay-research.firebaseapp.com",
  databaseURL: "https://kakaopay-research-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "kakaopay-research",
  storageBucket: "kakaopay-research.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc..."
};
```

### 5단계: 코드에 붙여넣기 + 배포

방법 A — 직접 편집:
1. `index.html` 열기
2. 상단 `<script type="module">` 블록 안의 `const firebaseConfig = { ... }` 부분을 4단계에서 복사한 값으로 교체
3. git commit + push

방법 B — Claude에게 부탁:
1. 4단계 config를 그대로 채팅에 붙여넣고 "이걸로 업데이트해 줘"라고 요청
2. Claude가 코드 수정 + 푸시

### 완료 후 확인

페이지 새로고침하면 우상단 배지가 **"실시간 공유"** (초록색)로 표시됩니다. 다른 팀원도 같은 링크 열면 같은 화면을 보고, 한 명이 수정하면 다른 팀원 화면에도 즉시 반영됩니다.

## 보안 참고

- 테스트 모드는 누구나 읽기/쓰기 가능 (30일 후 자동 만료)
- 운영용으로는 익명 인증 사용자만 쓰기 가능하도록 규칙 변경 권장:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

## 페이지 구성 (14개 섹션)

- 01 목적 / 02 방향 / 03 전체 구조
- 04 리서치 상세 내용 (주제별 핵심 질문·조사 항목·결과물·자료)
- 05 팀 운영 / 06 6명 역할 분담
- 07 사용자 리서치 방법 / 08 페르소나 / 09 시장 기회
- 10 정리 기준 / 11 참고 자료 / 12 진행 순서
- 13 산출물 / 14 최종 질문
