# 배규리 · Gyuri Bae

**Computer Vision · Efficient AI**<br>한양대학교 인공지능학과 · 2027.02 석사 졸업 예정

확산 모델의 추론 속도를 높이면서 이미지의 세부 묘사를 보존하는 방법을 연구합니다.

[Email](mailto:missrbfl@naver.com) · [Velog](https://velog.io/@softwarerbfl/posts) · [Hugging Face](https://huggingface.co/baegyuli)

## [sCM-NVS](https://github.com/softwarerbfl/sCM-NVS) · 시점 합성 가속화

사진 6장과 카메라 정보로 새로운 시점을 합성합니다. 석사 과정에서 50단계 교사 모델보다 **9.83배 빠른 4단계 모델**을 개발했습니다.

[추론 코드](https://github.com/softwarerbfl/sCM-NVS/tree/main/scm_nvs) · [예제 실행](https://github.com/softwarerbfl/sCM-NVS#quick-start) · [모델 가중치](https://huggingface.co/baegyuli/sCM-NVS) · [실험 결과](https://github.com/softwarerbfl/sCM-NVS#results)

<table>
  <tr>
    <th width="34%"><a href="https://github.com/szqwu/FrameCrafter/tree/ff1e09b066d703bad8ed99731c2cc75c952e14ff/examples/example1">입력 (2/6)</a></th>
    <th width="66%">sCM-NVS 합성 결과</th>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/szqwu/FrameCrafter/ff1e09b066d703bad8ed99731c2cc75c952e14ff/examples/example1/inputs/0.png" width="100%" alt="나무 사이로 건물 안쪽 모서리를 바라본 입력 사진"><br><img src="https://raw.githubusercontent.com/szqwu/FrameCrafter/ff1e09b066d703bad8ed99731c2cc75c952e14ff/examples/example1/inputs/2.png" width="100%" alt="보도에서 건물 옆면과 가로등을 바라본 입력 사진"></td>
    <td align="center"><img src="assets/scm-nvs.png" width="100%" alt="sCM-NVS가 건물 가까이에서 유리창과 가로등을 올려다보는 시점으로 합성한 이미지"></td>
  </tr>
</table>

- **추론 가속** · 일관성 증류(sCM)를 적용해 RTX A6000 한 대에서 시점당 평균 추론 시간을 **62.1초에서 6.3초로** 단축했습니다.
- **화질 개선** · 4단계 모델이 생성한 잠재 표현을 고정하고 VAE 디코더만 LoCON으로 미세조정했습니다. DL3DV 10개 장면, 426개 시점에서 평균 LPIPS가 **0.3835에서 0.3262로** 낮아졌습니다.
- **구현 및 검증** · PyTorch 기반 Python API와 CLI를 공개했습니다. 11개 시점에서 연구 코드와 픽셀 단위로 동일한 결과를 재현했습니다.

## 학술대회 논문

**[Dual-Region Preprocessing for Machine-Friendly JPEG Compression](https://doi.org/10.1109/ITC-CSCC66376.2025.11137672)**<br>ITC-CSCC 2025 · 제1저자<br>객체와 배경을 다르게 전처리해 MS COCO에서 YOLOv5의 검출 정확도를 유지하며 JPEG 비트율을 최대 **26.2%** 줄였습니다.

**[1-스텝 이미지 생성형 모델을 활용한 실시간 시점 합성](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12571760)**<br>한국방송·미디어공학회 2025 동계학술대회 · 공동저자<br>참조 영상과 카메라 포즈를 입력받아 한 번의 순전파로 새로운 시점을 합성하는 방법을 제안했습니다.

## 개발 프로젝트

- **[Vision Transformer](https://github.com/softwarerbfl/SYDLAB_STUDY/blob/main/Vision_Transformer.ipynb)** · PyTorch로 패치 임베딩, 멀티헤드 어텐션, 인코더 구현
- **[이미지 분류 실험](https://github.com/softwarerbfl/TABA_AI_Project)** · HDF5 이미지 변환, 데이터 분할, AlexNet 학습 및 결과 시각화
- **[화상 스터디 플랫폼](https://github.com/softwarerbfl/capstone-backend)** · Java와 Spring Boot로 스터디 개설·검색·가입 및 모집글 API 개발, 프론트엔드 연동

## 학력과 활동

- **한양대학교 대학원 인공지능학과** · 2024.09 – 2027.02 졸업 예정<br>[SYDLAB](https://sydlab.net/people/) 석사 연구생 · 2024.07 – 2026.12
- **단국대학교 소프트웨어학과** · 2020.03 – 2024.08<br>생명정보기술연구실(BITL) 학부 연구생 · 2021.05 – 2022.02
- **교보정보통신 Apple B2B 쇼핑몰** 기능 개발 · 2023.11 – 2024.01
- **멋쟁이사자처럼 교내 아이디어톤 1위** · 2023.06

<details>
<summary>교육 및 동아리 이력</summary>

- H-Mobility Class 수료 (2024.03 – 2024.05) 및 심화 과정 선발·이수 (2024.07)
- SK플래닛 ASAC 웹 풀스택 개발자 과정 수료 (2023.07 – 2024.01)
- 멋쟁이사자처럼 11기 수료 (2023.03 – 2023.12)
- Tmax AI·Bigdata Academy(TABA) 1기 수료 (2022.09 – 2022.12)

</details>
