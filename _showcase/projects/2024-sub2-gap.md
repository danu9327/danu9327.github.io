---
title: "SUB2 ASS'Y GAP검사 양불 판별능력 개선연구"
show: true
selected: true
selected_order: 1
date: 2024-11-01 00:01:00 +0900
group: "연구과제"
cover: /assets/images/projects/2024-sub2-gap.jpg
---
<div class="card-body">
  <h5 class="card-title">SUB2 ASS'Y GAP검사 양불 판별능력 개선연구</h5>
  <p class="card-text small text-muted mb-2">2024.11 ~ 2025.03</p>
  <p class="card-text mb-1">스마트폰 카메라 액추에이터의 부품 조립 간격(GAP)을 영상으로 측정해 양불을 판별하는 AI 검사 알고리즘 개발</p>
  <ul class="small mb-0 pl-3">
    <li>담당: 알고리즘 설계 및 구현 (연구보조원)</li>
    <li>전처리: 밝기 보정, Median·Guided 필터, 업스케일링, 이진화로 노이즈를 줄이고 부품 윤곽을 검출</li>
    <li>동적 ROI: 마그넷 위치를 기준으로 상단·중단·하단 검사 영역을 자동 추출</li>
    <li>융합 판별: GAP 길이를 재는 GAP Line 알고리즘과 정상 이미지만 학습한 AutoEncoder를 결합해, 하나라도 불량이면 불량으로 판정</li>
    <li>판별 성능
      <ul class="pl-3">
        <li>Hook1: 정상 92.6%, 불량 98.7% (장당 평균 0.18초)</li>
        <li>Hook2: 정상 92.9%, 불량 98.2% (장당 평균 0.20초)</li>
      </ul>
    </li>
  </ul>
</div>
