# zynq_AXI4_DMA
zybo z7 합성하여 업로드 및 동작 확인을 할 수 있는 AXI4 기반의 DMA 모듈을 설계하는 것을 목표로 하는 프로젝트
완성된 DMA IP를 다른 프로젝트에서도 범용적으로 사용 가능하도록 할 예정
(별 다른 언급이 없으면 AI없이 작성한 글임, 단 작성 문서 및 코드에 대한 피드백을 진행 하는 과정에서는 많이 사용함을 밝힘)

# 현재 계획 (예상 기한: 8주)
1. AXI4 구조 스터디 : 1주일
2. DMA 스펙 정의 (레지스터 레벨에서 입출력 정의)
3. verilog 구현 : 2주
4. system verilog 검증 환경 구성 : 2주
5. 검증 및 합성, FPGA업로드 및 동작 확인 : 1주
7. 최종 설계 IP 사용 방법에 대한 문서화 (datasheet 작성) : 1주

# 프로젝트 구조
- zynq_AXI4_DMA
  - study
  - design_define
  - implement_verilog
  - verification_verilog
  - result
  - docx

# AXI4 프로토콜 구조
- 참고 자료:
  - [ARM Developer 문서_Introduction to AMBA AXI4](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://developer.arm.com/-/media/Arm%2520Developer%2520Community/PDF/Learn%2520the%2520Architecture/102202_0100_01_Introduction_to_AMBA_AXI.pdf&ved=2ahUKEwiKm_bcg6CVAxX7k1YBHbcMAeYQFnoECA4QAQ&usg=AOvVaw3lLsK7bfS5V2h2w8R4slM_)
  - [설계독학맛비](https://www.inflearn.com/course/설계독학맛비-실전-verilog-hdl-part2?cid=329933)
- 자세한 내용은 study 폴더 참고

# 참고사항
본 프로젝트는 공부 목적으로 작성된 것으로 오류 사항이 있을 수 있습니다. 오류 사항이 있는 경우 알려 주시면 감사하겠습니다.