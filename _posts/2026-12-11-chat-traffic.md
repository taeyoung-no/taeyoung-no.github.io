---
title: "채팅 시스템 트래픽 제어하기"
date: 2026-12-11 10:00:00 +0900
categories: [Chat System]
---

## 서론
[Chat System](https://github.com/taeyoung-no/chat-system) 프로젝트에서 트래픽을 제어하기 위해 사용한 방법들을 정리했습니다.

---

## 본론
동시 시청자 15000명인 인기 라이브 방송에 30초 동안 초당 30개의 메시지가 올라오는 상황을 가정했습니다. 부하 테스트에서 메시지가 5초 안에 도착하지 않으면 실패한 것으로 판단, `timeout`으로 기록합니다. 아무 방법도 적용하지 않았을 때 3회 측정 결과 p95는 모두 `timeout`이었으며 수신률, 즉 5초 안에 메시지가 도착한 비율은 평균 15.24%입니다.

### Batching
메시지를 바로 전송하지 않고 100ms마다 한 번에 전송하는 Batching을 구현했습니다. Batching은 메시지마다 최대 100ms, 평균 50ms의 지연을 더하지만 소켓 쓰기 횟수를 1/3로 줄입니다. 

> 0.1 second is about the limit for having the user feel that the system is reacting instantaneously [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/)

그런데 100ms의 지연은 사용자가 느끼기 어렵기 때문에 감수할 만한 트레이드오프이며 소켓 쓰기 횟수 감소로 인한 지연 감소가 더 클 것으로 판단했습니다. 부하 테스트 결과 수신률은 100%를 달성했고 p95는 460ms입니다.

### Sampling
초당 30개가 넘는 메시지가 올라오면 서버가 버틸 수 있을까요? 채팅 시스템 특성상 메시지가 매우 빠른 속도로 올라올 때 일부 메시지는 누락돼도 사용자는 체감하지 못합니다. 따라서 샘플링을 통해 시청자에게 전달되는 메시지를 초당 30개로 제한했습니다. 

초당 100개의 메시지가 올라오는 시나리오의 부하 테스트 결과 3000번의 전송 중 실제로 전달된 건 897.34개, 즉 초당 29.91개입니다. 의도한 것과 같습니다. p95는 457ms입니다.

### Redis
수평 확장하면 두 가지 요구사항이 추가됩니다.

1. 인스턴스 간 메시지 전달
2. Batching과 Sampling을 위한 공유 버퍼

Redis를 도입하여 해결했습니다. pub/sub로 인스턴스 간 메시지를 전달할 수 있고 원자적 연산을 통해 공유 버퍼를 관리할 수 있기 때문입니다

---

## 결론
채팅 시스템의 특성을 고려하여 Batching과 Sampling으로 수신률과 지연을 개선하고 Redis를 사용하여 수평 확장 시에도 요구사항을 충족할 수 있도록 했습니다.
