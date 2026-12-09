<div align="center">

# 📷 Photography

**사진 포트폴리오를 주제로 만든 반응형 원페이지 웹사이트**

<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/Sass-CC6699?style=flat-square&logo=sass&logoColor=white" alt="Sass" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222" alt="JavaScript" />
<img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white" alt="jQuery" />

[배포 페이지 보기](https://gyuwonlee.github.io/photography_8/)

</div>

## 📌 프로젝트 소개

사진작가의 소개, 작품, 수상, 블로그, 문의를 한 페이지에 담은 퍼블리싱 학습 프로젝트입니다.
화면 크기에 따라 다시 배치되는 갤러리와 스크롤에 반응하는 화면을 jQuery로 구현했습니다.

| 항목 | 내용 |
| :--- | :--- |
| 배포 | 2023.04, GitHub Pages |
| 구성 | 15개 섹션의 원페이지 |
| 메뉴 | About, Services, Portfolio, Awards, Blog, Contact |

## 🖼️ 화면

<p align="center">
  <img src="docs/images/main.jpg" width="800" alt="첫 화면" />
</p>

| 서비스 소개 | 셔플 갤러리 | 사진 크게 보기 |
| :---: | :---: | :---: |
| <img src="docs/images/services.jpg" width="270" alt="서비스 소개 화면" /> | <img src="docs/images/gallery.jpg" width="270" alt="셔플 갤러리 화면" /> | <img src="docs/images/modal.jpg" width="270" alt="사진 모달 화면" /> |

## ✨ 주요 기능

### 셔플 갤러리
- All, Nature, Objects, People, Wildlife 버튼으로 사진 분류
- 분류를 바꾸면 사진이 새 위치로 움직이며 다시 배치
- 화면 너비에 따라 3칸, 2칸, 1칸으로 변경

| 화면 너비 | 칸 수 |
| :--- | :---: |
| 1170px 초과 | 3 |
| 600px 초과 1170px 이하 | 2 |
| 600px 이하 | 1 |

### 사진 크게 보기
- 사진을 누르면 모달로 크게 표시
- 이전, 다음 버튼으로 이동하고 마지막 사진 다음에는 첫 사진으로 순환
- 모달이 열려 있는 동안 뒤쪽 페이지의 스크롤 차단

### 스크롤 반응
- 스크롤 방향에 따라 헤더 상태 변경
- 현재 보고 있는 섹션의 메뉴 강조
- 섹션이 화면에 가까워지면 등장 효과 실행

### 반응형과 문의 폼
- 1170px부터 400px까지 7개 구간의 미디어 쿼리 적용
- 작은 화면에서는 메뉴를 펼치고 접는 모바일 버튼 제공
- 문의 내용을 AJAX로 전송하고 결과에 따라 성공, 오류 메시지 표시

> [!NOTE]
> GitHub Pages는 PHP를 실행하지 않아 배포 페이지에서는 문의가 전송되지 않습니다.

## 💡 구현하면서 신경 쓴 점

**높이가 다른 사진 배치**<br>
갤러리에는 세로 비율이 다른 두 종류의 사진이 섞여 있습니다. 화면 너비로 사진 크기를 먼저 구하고, 비율로 높이를 계산해 각 사진의 위치와 갤러리 전체 높이를 정했습니다.

**모달 안의 클릭 구분**<br>
배경을 누르면 모달이 닫히고 사진이나 화살표를 누르면 다음 동작이 실행되어야 합니다. `stopPropagation()`으로 클릭이 배경까지 전달되지 않게 막았습니다.

**기능별 코드 분리**<br>
즉시 실행 함수로 전역 변수 충돌을 피하고, 클래스 안에서 헤더, 스크롤 효과, 갤러리, 문의 폼을 메서드로 나눴습니다.

## 🛠 기술 스택

| 분야 | 기술 |
| :--- | :--- |
| 마크업, 스타일 | HTML5, Sass, CSS3 |
| 동작 | JavaScript (ES6 Class), jQuery 2.2.4, AJAX |
| 아이콘 | Font Awesome 4.7 |
| 배포 | GitHub Pages |

## 📁 저장소 구조

```text
photography_8
├── index.html                  # 전체 페이지
├── js/photography_class.js     # 헤더, 스크롤, 갤러리, 문의 폼
├── scss/
│   ├── style.scss              # 기본 스타일
│   └── response.scss           # 반응형 스타일
├── css/                        # 컴파일된 CSS
├── img/                        # 이미지
├── fonts/                      # 아이콘 폰트
└── docs/images/                # README 이미지
```

## ▶️ 실행 방법

설치 없이 `index.html`을 브라우저에서 열면 됩니다.

```bash
git clone https://github.com/GyuWonLee/photography_8.git
```

## 🔧 남은 과제

- 사진마다 직접 지정한 갤러리 위치를 데이터 기반 계산으로 변경
- 스크롤 이벤트를 `IntersectionObserver`로 바꿔 불필요한 연산 줄이기
