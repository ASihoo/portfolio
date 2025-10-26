# Portfolio Website

개인 포트폴리오 웹사이트입니다. 모던하고 세련된 디자인의 원페이지 웹사이트로, HTML, CSS, 바닐라 JavaScript로 구축되었습니다.

## 🌟 특징

- **완전 반응형 디자인**: PC, 태블릿, 모바일에서 완벽하게 작동
- **모던한 다크 테마**: 세련된 검정색 배경과 보라색 악센트
- **부드러운 스크롤 애니메이션**: Intersection Observer API를 활용한 자연스러운 애니메이션
- **인터랙티브 UI**: 호버 효과, 버튼 애니메이션, 폼 상호작용
- **단일 페이지 앱**: 한 페이지에 모든 정보를 담은 깔끔한 구성

## 📁 프로젝트 구조

```
portfolio/
├── index.html          # 메인 HTML 파일
├── style.css           # 스타일시트
├── script.js           # JavaScript 기능
└── README.md           # 프로젝트 설명서
```

## 🎨 주요 기능

### 1. 네비게이션 바
- 고정 네비게이션 바 (스크롤 시 그림자 효과)
- 반응형 모바일 메뉴 (햄버거 아이콘)
- 부드러운 스크롤 효과

### 2. 히어로 섹션
- 인상적인 그라데이션 배경
- 페이드 인 애니메이션
- SVG 이미지 플레이스홀더

### 3. About 섹션
- 자기소개 및 기술 스택 표시
- 호버 효과가 있는 스킬 태그

### 4. 프로젝트 섹션
- 3개의 프로젝트 카드 레이아웃
- 프로젝트 이미지, 설명, 기술 태그
- 호버 시 카드 상승 효과

### 5. Contact 섹션
- 연락처 정보 (이메일, 전화번호, 위치)
- 연락 폼 (이름, 이메일, 메시지)
- 폼 제출 애니메이션

## 🚀 사용 방법

1. **파일 다운로드**
   ```bash
   # 해당 디렉토리로 이동
   cd portfolio
   ```

2. **브라우저에서 열기**
   - `index.html` 파일을 더블클릭하거나
   - 로컬 서버를 사용하여 실행
   
3. **로컬 서버 실행 (선택사항)**
   ```bash
   # Python 3를 사용하는 경우
   python -m http.server 8000
   
   # 또는 Node.js http-server 사용
   npx http-server
   
   # 브라우저에서 http://localhost:8000 접속
   ```

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: 모던 CSS (Grid, Flexbox, Animations, Custom Properties)
- **JavaScript (Vanilla)**: 바닐라 JavaScript (ES6+)
  - Intersection Observer API
  - DOM 조작
  - 이벤트 리스닝
  - 애니메이션 제어

## 📱 반응형 브레이크포인트

- **데스크톱**: 1200px 이상
- **태블릿**: 768px ~ 1199px
- **모바일**: 768px 이하
- **작은 모바일**: 480px 이하

## 🎨 색상 팔레트

- **Primary Color**: `#6c5ce7` (보라색)
- **Secondary Color**: `#fd79a8` (핑크)
- **Background Dark**: `#000000`, `#0a0a0a`, `#1a1a1a`
- **Text Light**: `#e0e0e0`

## 📝 커스터마이징

### 개인 정보 변경
1. `index.html` 파일에서 다음을 수정:
   - 히어로 텍스트 (line 34)
   - About 섹션 내용 (line 59)
   - 프로젝트 정보 (line 67-137)
   - 연락처 정보 (line 174-189)

### 색상 변경
`style.css` 파일의 `:root` 변수를 수정:
```css
:root {
    --primary-color: #6c5ce7;  /* 원하는 색상으로 변경 */
    --secondary-color: #fd79a8;
}
```

### 로고 변경
`index.html`의 로고 텍스트 변경 (line 14):
```html
<h2>Do it</h2>  <!-- 원하는 로고로 변경 -->
```

## 🌐 브라우저 호환성

- ✅ Chrome (최신 버전)
- ✅ Firefox (최신 버전)
- ✅ Safari (최신 버전)
- ✅ Edge (최신 버전)

## 📄 라이선스

이 프로젝트는 MIT 라이선스를 따릅니다.

## 👤 저자

**안시후**
- 포트폴리오: 이 웹사이트
- 이메일: email@example.com

## 🙏 감사의 말

이 프로젝트는 개인 포트폴리오를 위해 제작되었습니다.

---

**참고**: 이 웹사이트는 실제 프로젝트 예시로 제작되었습니다. 연락처 정보 및 프로젝트 내용은 샘플입니다.
