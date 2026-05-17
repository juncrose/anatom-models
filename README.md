# ANAT·OS — 3D 인체 해부학 AI

> AnatomyTOOL의 **Open 3D Man** 모델을 기반으로 제작된 GLB 모델 기반 3D 인체 골격 뷰어 + AI 의료 어시스턴트

---

## 개요

GLB 모델 기반의 3D 인체 골격 뷰어와 Claude API를 연동한 AI 의료 어시스턴트입니다. 254개의 클릭 가능한 해부학적 부위와 한국어 인터페이스를 제공합니다.

---

## 파일 구성

- `anatomy-viewer.html` — 메인 HTML
- `overview-skeleton.glb` — 전신 골격 (척추·흉곽·사지)
- `colored-skull-base.glb` — 두개골 (디테일 보강)

---

## 설치 및 실행

이 폴더에서 정적 서버를 띄워 실행하세요. 파일 시스템 직접 접근은 GLB 로드를 막습니다.

```bash
# Python 3
python3 -m http.server 8080
# 또는 Node.js
npx serve .
```

브라우저에서 `http://localhost:8080/anatomy-viewer.html` 접속.

---

## 핵심 기능

- **GLB 모델 자동 로드**: DRACO 압축 GLB를 Three.js GLTFLoader + DRACOLoader로 로드
- **자동 미러링**: GLB가 한쪽만 가진 사지(우측 표기)를 X축 반전으로 좌측 자동 생성 (~81개 부위)
- **한국어 번역**: 200+ 부위명 자동 변환 (`Humerusr` → `우측 상완골`)
- **Region 분류**: 두개골/척추/흉곽/상지/하지/손/발/골반 자동 분류
- **3D 인터랙션**: 드래그 회전, 스크롤 깊이 조절, 클릭 부위 정보, 호버 툴팁
- **AI 챗봇**: Claude API 연동 — 부위 선택 + 증상 입력 → 의학적 설명

---

## 통계

- 원본 메시: 173개 (skeleton 144 + skull 29)
- 미러링 생성: 81개 부위
- **총 ~254개 클릭 가능한 부위**

---

## 사용된 모델 구성 요소

본 프로젝트에서 사용한 Open 3D Model의 구성 요소:

- [ ] 골격 (Skeleton) – 두개골 포함
- [ ] 상지 (Upper limb)
- [ ] 하지 (Lower limb)
- [ ] 골반 및 회음부 (Pelvis and perineum)
- [ ] 서혜관 (Inguinal canal)
- [ ] 흉부·복부·등 근육 (Muscles of thorax, abdomen and back)

---

## 원본 모델 출처 및 라이선스

이 프로젝트에 포함된 3D 해부학 모델은 다음을 기반으로 합니다:

- **원본 프로젝트**: [Open 3D Man – AnatomyTOOL](https://anatomytool.org/open3dmodel)
- **제작 기관**: Leiden University Medical Center (LUMC), UMC Utrecht, Maastricht University, KU Leuven, Amsterdam UMC, Radboud UMC, University of Gent
- **전신(前身) 모델**: [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html) (Database Center for Life Science, Japan) 및 [Z-Anatomy](https://www.z-anatomy.com/)
- **라이선스**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

> 본 프로젝트 역시 CC BY-SA 4.0 라이선스를 따릅니다. 이 저장소를 기반으로 파생물을 만들 경우 동일 라이선스를 적용해야 합니다.

---

## 크레딧

### 원본 모델 제작팀

Open 3D Model은 아래 기관 해부학자들의 협업으로 제작되었습니다:

- Leiden University Medical Center (주관)
- University Medical Center Utrecht
- Maastricht University
- KU Leuven (Campus Kulak)
- Amsterdam University Medical Center (VUmc)
- Radboud University Medical Center Nijmegen
- University of Gent

전체 기여자 목록: https://anatomytool.org/open3dmodel-credit

### 이 프로젝트

<!-- 본 프로젝트 기여자/제작자 정보를 여기에 추가하세요 -->

---

## 라이선스

이 저장소는 **CC BY-SA 4.0** 라이선스 하에 배포됩니다.

원본 3D 모델의 라이선스 조건에 따라:
- **저작자 표시(Attribution)**: 원본 모델 출처(AnatomyTOOL / Open 3D Man)를 명시해야 합니다.
- **동일 조건 변경 허락(ShareAlike)**: 이 저작물을 변형·가공한 경우 동일 라이선스(CC BY-SA 4.0)를 적용해야 합니다.

[![CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)

---

## 면책 조항

이 모델은 교육 목적으로 제작되었습니다. 임상적 진단이나 의료 목적으로 사용하지 마십시오.
