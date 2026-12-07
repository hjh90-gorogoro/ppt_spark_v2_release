# PPT Spark v2 — 다운로드 & 사용자 매뉴얼

연구·학회·랩 세미나용 PowerPoint(`.pptx`) 자동 스타일링 & 학술 발표 스튜디오 **PPT Spark v2**의 공식 배포 페이지입니다.  
별도의 Python 설치 없이 **Windows와 macOS**에서 바로 실행할 수 있습니다.

![PPT Spark v2 메인 스튜디오](docs/images/01_studio_main.png)

---

## 다운로드 (Windows & macOS)

👉 **[최신 버전 다운로드 (Releases 페이지)](https://github.com/hjh90-gorogoro/ppt_spark_v2_release/releases/latest)**

### Windows (10 / 11)
1. **`PPT_Spark_v2_Windows.zip`**을 내려받아 압축을 풉니다.
2. 폴더 안의 **`PPT Spark v2.exe`**를 더블클릭해 실행합니다.
3. 처음 실행 시 Windows *"PC 보호(SmartScreen)"* 파란 창이 뜨면 **`추가 정보` → `실행`**을 누르세요.

### macOS (Apple Silicon M1~M4 / Intel)
1. 사용 중인 Mac에 맞는 파일을 내려받아 압축을 풉니다:
   - M1 / M2 / M3 / M4 Mac: **`PPT_Spark_v2_macOS_Apple_Silicon_arm64.zip`**
   - Intel Mac: **`PPT_Spark_v2_macOS_Intel_x86_64.zip`**
2. **`PPT Spark v2.app`**을 **응용 프로그램(`/Applications`)** 폴더로 끌어다 놓습니다.
3. 처음 실행 시 보안 경고가 뜨면 터미널에서 아래 한 줄을 실행한 뒤 열어 주세요:
   ```bash
   xattr -cr "/Applications/PPT Spark v2.app"
   ```

> **참고**: 기본 변환, 2발표 분리, 화학식·표기 통일, LaTeX 수식, XRD 그래프, X–Y 산점도, QR 코드, BibTeX 참고문헌, 사전 점검은 **100% 오프라인·PowerPoint 없이도** 동작합니다. (`빠른 미리보기`, `PowerPoint로 그리기`, `PDF 저장`, `핸드아웃 PDF`, `연습 대본 PDF`는 Microsoft PowerPoint 설치 시 자동 연동)

---

## 사용자 매뉴얼

- 📖 **[온라인 매뉴얼 바로 보기 (docs/MANUAL.md)](docs/MANUAL.md)** — 실제 화면 스크린샷과 전체 기능 가이드
- 🖨️ 압축 파일 안의 `docs/PPT_Spark_v2_매뉴얼.html`을 브라우저에서 열고 `Ctrl+P` / `Cmd+P`를 누르면 PDF 매뉴얼로도 저장할 수 있습니다.

---

## 주요 기능

- **템플릿 5종 + 마법사 · 색상 복제 · 큰 화면 미리보기**: `레드 그레이 · 랩 세미나`, `로열 블루`, `네이비 골드`, `블랙 레드`, `바이올렛` 기본 제공 + 더블클릭 라이트박스 미리보기
- **슬라이드 편집 & 자동화**: 스마트 목차 자동 추가, 한 파일에 발표 두 개 자동 감지·분리 변환, 바둑판 정리 & 2·4·6분할 A4 핸드아웃 PDF
- **기관·학회 로고 직접 배치**: GIST·EMSL 및 외부 학회 로고 자동 배경 제거, 로고 없는 미리보기 위 표지/본문 별도 드래그·리사이즈·화살표 0.1 cm 미세 이동
- **디자인 갤러리 46종 & 내 조각함**: 범용 연구 레이아웃 39종 + 고압·결정학 특화 7종(Rietveld, P–T Phase Diagram, 결정 구조, 논문 리뷰, BM3 EOS 수식, SEM/TEM 주석, References & Appendix)
- **연구 발표 전용 오프라인 도구 10종**: 화학식·결정학 서식, 표기 통일, LaTeX → 네이티브 OMML 수식, XRD 그래프(드래그 줌·파장 변환·Bragg Tick), X–Y 산점도(선형 추세선 R²), QR 코드, BibTeX 참고문헌·각주, Pre-Flight 사전 점검 & 클린 배포본 저장
