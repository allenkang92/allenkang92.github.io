---
layout: default
title: 운동 에너지 계산기 - 질량과 속도로 J 계산
description: 운동 에너지 계산 공식 K = 1/2mv², 질량 kg과 속도 m/s 입력 예시, 단위 주의사항과 FAQ를 한국어로 정리했습니다.
permalink: /tools/kinetic-energy-calculator/
search_index_body: true
---

<div class="tool-landing" markdown="1">

<p class="tool-landing__eyebrow">물리 계산기</p>

# 운동 에너지 계산기

운동 에너지 공식과 입력 방법을 살펴보고, 아래 버튼으로 운동 에너지 계산기를 바로 열 수 있습니다.

<p class="tool-landing__cta-row"><a class="tool-landing__cta" href="{{ '/tools/?tab=physics&formula=kinetic#tool-workspace-title' | relative_url | escape }}">운동 에너지 계산기 열기</a></p>

## 운동 에너지란?

운동 에너지는 물체가 움직이고 있기 때문에 갖는 에너지입니다. 같은 질량이라도 속도가 두 배가 되면 운동 에너지는 네 배가 됩니다. 속도가 제곱으로 들어가기 때문입니다.

## 공식

```text
K = 1/2 * m * v²
```

| 기호 | 의미 | 단위 |
| --- | --- | --- |
| K | 운동 에너지 | J |
| m | 질량 | kg |
| v | 속도 | m/s |

## 예시

질량이 2 kg인 물체가 3 m/s로 움직인다고 가정합니다.

```text
K = 1/2 * 2 * 3²
K = 9 J
```

즉 이 물체의 운동 에너지는 9 J입니다.

## 주의사항

- 질량은 kg, 속도는 m/s로 입력해야 결과가 J로 나옵니다.
- 속도는 제곱되므로 작은 입력 오차도 결과에 크게 반영될 수 있습니다.
- 이 공식은 고전역학의 저속 상황에서 쓰는 기본식입니다. 빛의 속도에 가까운 운동은 상대론적 에너지 공식을 고려해야 합니다.
- 속도의 방향까지 다루는 벡터 해석과 달리, 이 계산은 속력의 크기만 사용합니다.

## FAQ

### 속도를 km/h로 알고 있으면 어떻게 하나요?

먼저 [일반 계산]({{ '/tools/#tool-workspace-title' | relative_url }})에서 km/h로 표시된 값을 3.6으로 나누세요. 예를 들어 72 km/h는 72 ÷ 3.6 = 20 m/s입니다.

### 운동 에너지의 단위 J는 무엇인가요?

J는 줄입니다. SI 단위로는 kg·m²/s²와 같습니다.

### 질량이 두 배가 되면 운동 에너지도 두 배인가요?

속도가 같다면 그렇습니다. 공식에서 질량은 1차로 들어가므로 질량이 두 배가 되면 운동 에너지도 두 배가 됩니다.

### 속도가 두 배가 되면 어떻게 되나요?

운동 에너지는 네 배가 됩니다. 공식에서 속도는 제곱으로 들어갑니다.

</div>
