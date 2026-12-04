# PDF → JPG 변환

https://jungmookyung.github.io/pdf-jpg/

PDF를 올리면 페이지마다 JPG 한 장으로 바꿔 주는 팀 공용 웹앱 (정무경보험대리점).

- 변환은 전부 브라우저 안에서 한다. PDF·이미지는 서버로 올라가지 않는다.
- 비밀번호 PDF, 글꼴이 안 들어간 한글 PDF(CMap) 지원.
- 화질 3단계(카톡용 1.5배 · 표준 2배 · 선명 3배), 한 장 저장 · ZIP 저장 · 휴대폰 공유(카톡 등).
- 홈 화면·바탕화면 설치(PWA). 설치한 안드로이드 앱은 다른 앱의 [공유]로 PDF를 받고, PC 앱은 PDF 연결 프로그램으로 쓸 수 있다.

## 고칠 때
- 화면·기능: `index.html` 하나. 고친 뒤 `sw.js`의 `VER` 날짜를 바꿔야 설치한 폰에 새 화면이 뜬다.
- 라이브러리: `vendor/` — pdf.js 3.11.174 (Apache-2.0, cmaps·standard_fonts 포함), JSZip 3.10.1 (MIT).
