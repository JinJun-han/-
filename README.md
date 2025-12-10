# React로 제공된 랜딩 페이지 코드를 띄우는 방법

아래 단계대로 하면 질문에 주신 React 코드(언어 전환, 섹션 네비게이션 포함)가 정상적으로 브라우저에 렌더링됩니다. Vite + Tailwind CSS 조합을 기준으로 설명합니다.

## 1) 개발 환경 준비
- **Node.js 18+**가 설치되어 있어야 합니다. (macOS/Linux 기준) `node -v`로 버전을 확인하세요.

## 2) Vite 새 프로젝트 생성
```bash
# 새 폴더를 만들고 Vite React 템플릿으로 초기화
npm create vite@latest gijang-immigrant-center -- --template react
cd gijang-immigrant-center

# 의존성 설치
npm install
```

## 3) Tailwind CSS 세팅
Tailwind 유틸리티 클래스가 코드에 이미 사용되고 있으므로 다음을 추가합니다.
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```
- `tailwind.config.cjs`의 `content` 항목을 Vite 기본 구조에 맞게 수정:
```js
// tailwind.config.cjs
export default {
  content: [
    './index.html',
    './src/**/*.{js,ts,jsx,tsx}',
  ],
  theme: { extend: {} },
  plugins: [],
};
```
- `src/index.css` 내용을 Tailwind 기본 지시문으로 교체:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## 4) 아이콘 라이브러리 설치
코드에서 사용한 `lucide-react`를 설치합니다.
```bash
npm install lucide-react
```

## 5) 제공된 코드 붙여 넣기
- `src/App.jsx`의 내용을 질문에 주신 코드로 교체합니다.
- `src/main.jsx`는 Vite 기본값 그대로 두면 됩니다.(`<App />`를 렌더링)

> 팁: 코드 상단의 `NAV_LINKS` 상수, 다국어 상태(`lang`), Tailwind 클래스 등이 그대로 동작합니다. 이미지 URL과 외부 링크는 코드에 포함된 기본값을 사용해도 됩니다.

## 6) 개발 서버 실행 및 확인
```bash
npm run dev
```
- 터미널에 표시되는 `http://localhost:5173` 주소를 브라우저로 열면 완성된 페이지를 볼 수 있습니다.
- 모바일 메뉴와 언어 토글이 정상 동작하는지 스크롤 이동을 포함해 확인하세요.

## 7) 배포(선택)
정적 파일을 만들려면:
```bash
npm run build
npm run preview   # 로컬에서 빌드 결과 확인
```
`dist/` 폴더가 생성되며, 이를 정적 호스팅(S3, Netlify 등)에 업로드하면 됩니다.
