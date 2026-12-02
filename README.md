<h1 align="center">Beyond the Limits of Code:<br/>Toward Reliable Korean Language Moderation</h1>

<p align="center">
  <b>Tanat</b> (<a href="https://github.com/Tanat05">@Tanat05</a>)<br/>
  <i>Dept. of AI & Big Data, Soonchunhyang University</i>
</p>

<p align="center">
  <a href="https://pypi.org/project/korcen"><img src="https://img.shields.io/pypi/v/korcen.svg?style=flat-square&label=PyPI" alt="PyPI"></a>
  <a href="https://pypi.org/project/korcen/"><img src="https://img.shields.io/pepy/dt/korcen.svg?style=flat-square&label=Downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/github/stars/Tanat05/Korcen?style=flat-square&label=Korcen%20Stars" alt="Stars">
  <img src="https://img.shields.io/github/license/Tanat05/Korcen?style=flat-square" alt="License">
  <img src="https://komarev.com/ghpvc/?username=TANAT05&label=Views&color=0e75b6&style=flat-square" alt="Views">
</p>

---

## Abstract

한국어는 자모 분해, 초성 치환, 특수문자 삽입, 유사 문자 대체 등 다양한 우회 표현이 가능해 욕설·비속어 탐지가 어려운 언어입니다. 본 프로필은 이러한 문제를 해결하기 위해 개발한 **Korcen**과 그 파생 연구(규칙 기반 → 딥러닝 기반)를 중심으로, 실제 서비스(디스코드 봇)에서의 적용 사례를 정리합니다.

**Keywords:** Korean NLP · Profanity Detection · Content Moderation · Discord Bot · Deep Learning

---

## 1. Introduction

> *"내 코드가 가진 한계, 그것이 다음 기술의 출발점."*

저는 AI와 소프트웨어 개발에 관심을 둔 개발자이며, 2021년부터 한국어 욕설 필터링을 지속적으로 연구·개발해 왔습니다. 키워드 규칙의 한계를 실서비스에서 직접 확인하고, 이를 딥러닝 모델로 확장하는 과정을 반복해 왔습니다.

---

## 2. Main Contribution: Korcen

<p align="center">
  <a href="https://github.com/Tanat05/Korcen">
    <img src="https://github-stats-extended.vercel.app/api/pin/?username=Tanat05&repo=Korcen&description_lines_count=2&bg_color=fff&text_color=000" alt="Korcen" />
  </a>
</p>

**Korcen**은 한국어에 특화된 키워드 기반 욕설 필터링 파이썬 라이브러리입니다.

```sh
pip install korcen
```

```python
from korcen import korcen

korcen.check("이런 ㅈ같은 경우를 봤나.")   # True
korcen.check("정말 좋은 날씨입니다.")        # False
```

### 2.1 Key Features

| 구분 | 내용 |
| --- | --- |
| 한국어 특화 탐지 | 한국어의 맥락과 표기 변형에 최적화된 키워드 기반 필터링 |
| 분류 | `일반`, `성적`, `경멸적` 등 범주별 판별 (`general`, `sexual`, `belittle`) |
| 강조 및 마스킹 | `highlight_profanity`로 욕설 위치 표시·가림 |
| 사용자 정의 | 포함/제외 목록으로 도메인별 미세 조정 |
| 다국어 | 영어·일본어·중국어 욕설 지원 |
| 간결한 API | 단 몇 줄로 통합 가능 |

### 2.2 Ecosystem

Korcen은 단일 라이브러리를 넘어 여러 구현과 모델로 확장되었습니다.

| 구현 | 접근 방식 | 설명 |
| --- | --- | --- |
| [Korcen](https://github.com/Tanat05/Korcen) | Rule-based (Python) | 핵심 라이브러리 |
| [korcen.ts](https://github.com/Tanat05/korcen.ts) | Rule-based (TypeScript) | NPM 모듈 |
| [korcen-kogpt2](https://github.com/Tanat05/korcen-kogpt2) | Deep Learning | KoGPT2 기반 판별 |
| [Korcen-13M-EXAONE](https://github.com/Tanat05/Korcen-13M-EXAONE) | Deep Learning | EXAONE 기반 고정밀 분류 모델 |
| [Korcen-vdcnn-HyperCLOVAX](https://github.com/Tanat05/Korcen-vdcnn-HyperCLOVAX) | Deep Learning | HyperCLOVAX 기반 분류 모델 |
| [Korcen-Laya](https://github.com/Tanat05/Korcen-Laya) | Extension | 확장 프로젝트 |
| [korcen.example](https://github.com/Tanat05/korcen.example) | Examples | 모듈별 사용 예제 |
| [korean-profanity-resources](https://github.com/Tanat05/korean-profanity-resources) | Resources | 한국어 욕설·혐오 표현 데이터셋/라이브러리/API 모음 |

---

## 3. Applications: Deployed Systems

연구 결과를 실서비스에 적용한 디스코드 봇입니다.

| 시스템 | 설명 | 규모 (서버 수) | 운영 기간 |
| --- | --- | --- | --- |
| [고운 (TNS 봇)](https://discord.com/oauth2/authorize?client_id=848795383751639080) | 비속어·욕설·비하 표현 자동 삭제 | 3,300 | 2021.05 – 2025.08 |
| [활성화](https://discord.com/oauth2/authorize?client_id=1163043726311039066) | 디스코드 전문 유튜버와 협력한 서버 관리 봇 | 15,700 | 2025.03 – |

---

## 4. Other Projects

| 프로젝트 | 설명 | 언어 |
| --- | --- | --- |
| [Uni-Route](https://github.com/Tanat05/Uni-Route) | 대학 강의실·건물 검색 및 경로 안내 | JavaScript |
| [chzzk-now](https://github.com/Tanat05/chzzk-now) | 치지직 방송 상태 실시간 표시 | Python |
| [DISTORE](https://github.com/Tanat05/DISTORE) | 디스코드 커스텀 이미지 상점 봇 | Python |
| [discord-voice-checker](https://github.com/Tanat05/discord-voice-checker) | 음성 채널 녹음 및 볼륨 표시 | Python |
| [Discord-RPC](https://github.com/Tanat05/Discord-RPC) | 사용하기 쉬운 디스코드 RPC | Python |
| [Profanity-Image-Blur](https://github.com/Tanat05/Profanity-Image-Blur) | 이미지 내 욕설 블러 처리 | Python |
| [Naver-Form-AutoFill](https://github.com/Tanat05/Naver-Form-AutoFill) | 네이버 폼 자동 입력 | JavaScript |
| [KOR-Remittance-deeplink](https://github.com/Tanat05/KOR-Remittance-deeplink) | 국내 송금 딥링크 | JavaScript |

---

## 5. Methods & Tools

| 분류 | 기술 |
| --- | --- |
| Languages | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=java&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) |
| AI / ML | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |
| Tools | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white) ![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=flat-square&logo=pypi&logoColor=white) |

---

## 6. Statistics

<table>
  <tr>
    <td width="50%"><img width="100%" src="https://github-stats-extended.vercel.app/api?username=Tanat05&bg_color=45,D9E5FF,4374D9&title_color=000&text_color=000&icon_color=000&hide_border=true&show_icons=true&count_private=true&rank_icon=github" alt="GitHub Stats" /></td>
    <td width="50%"><img width="100%" src="https://github-stats-extended.vercel.app/api/top-langs?username=Tanat05&bg_color=45,4374D9,D9E5FF&title_color=000&text_color=000&icon_color=000&hide_border=true&show_icons=true&count_private=true&layout=compact&langs_count=8" alt="Top Languages" /></td>
  </tr>
</table>

---

## 7. Author

| | |
| --- | --- |
| **Education** | 신천고등학교 (2021 – 2023) · 순천향대학교 AI빅데이터학과 (2024 – ) |
| **Military Service** | ROKA (2025.08 – 2027.02) |
| **Website** | [tanat.kr](https://tanat.kr) |
| **Discord** | `tanat05` |
| **Email** | [shrbwjd05@gmail.com](mailto:shrbwjd05@gmail.com) |

---

## Citation

```bibtex
@software{tanat_korcen,
  author = {Tanat},
  title  = {Korcen: Korean Profanity Filtering Library},
  url    = {https://github.com/Tanat05/Korcen},
  license = {MIT}
}
```
