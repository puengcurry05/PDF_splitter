# PDF 페이지 추출기 (PDF Splitter)

브라우저에서 바로 쓰는 무료 PDF 페이지 추출기입니다. PDF 파일을 고르고 원하는 페이지만 클릭해 새 PDF로 저장합니다. 설치도 회원가입도 없고, PDF 파일은 서버로 전송되지 않습니다. 모든 처리가 브라우저 안에서 끝납니다.

**바로 사용하기 → https://puengcurry05.github.io/PDF_splitter/**

## 기능

- **드래그 앤 드롭 / 클릭 업로드** — PDF 파일 하나를 끌어다 놓거나 클릭해서 선택
- **페이지 선택** — 범위(`1-5`), 개별(`7`), 조합(`1-3, 5, 8-10`) 입력과 전체 선택·해제·반전
- **페이지 미리보기** — 썸네일을 클릭해 선택 / 해제
- **새 PDF로 저장** — 고른 페이지만 선택한 순서대로 묶어 다운로드
- **100% 브라우저 처리** — 파일을 서버로 올리지 않아 계약서·증빙처럼 개인적인 PDF도 안심하고 처리

## 이 저장소에 함께 있는 도구

- **2027 원천징수 2.2% 계산기** — `withholding-22-calc/`
  - https://puengcurry05.github.io/PDF_splitter/withholding-22-calc/
  - 2027년 1월 1일 이후 지급분부터 프리랜서·인적용역 사업소득 원천징수 세율이 3.3% → 2.2%로 내려갑니다. 세전 금액으로 2026년 3.3%와 2027년 2.2%의 실수령액·차액을 비교하고, 실수령액 → 세전 역산, 3.3% 유지 업종(의료보건·보험모집인·방문판매·음료품 계약배달), 지급일 기준, 10원 미만 절사까지 반영합니다.

## 기술 구성

- 단일 `index.html` 정적 페이지 (GitHub Pages)
- [pdf-lib](https://pdf-lib.js.org/) 1.17.1 (unpkg) — 선택한 페이지로 새 PDF 생성
- [pdf.js](https://mozilla.github.io/pdf.js/) 3.11 (cdnjs) — 페이지 미리보기·썸네일 렌더링
- 빌드 과정 없음. `index.html`을 열면 바로 동작

## 사용 방법

1. https://puengcurry05.github.io/PDF_splitter/ 를 연다
2. PDF 파일을 페이지에 끌어다 놓거나 클릭해서 고른다
3. 페이지 선택 칸에 `1-3, 5`처럼 입력하거나, 아래 미리보기 썸네일을 클릭해 페이지를 고른다
4. **PDF 저장**을 누르면 선택한 페이지만 담긴 새 PDF가 내려받아진다

## 개인정보

- PDF 파일과 페이지 내용은 브라우저 밖으로 전송·저장되지 않습니다.
- 서버·계정·쿠키·추적 코드가 없습니다.

---

**English**

A free, in-browser PDF page extractor. Pick pages by range, individually, or in combination, preview thumbnails, and save the selected pages as a new PDF. No install, no sign-up, and no upload — the PDF never leaves your browser.

- Live: https://puengcurry05.github.io/PDF_splitter/
- Built with plain HTML/JS, [pdf-lib](https://pdf-lib.js.org/) and [pdf.js](https://mozilla.github.io/pdf.js/).
- Also in this repo: a 2027 Korean withholding tax calculator (`withholding-22-calc/`).
