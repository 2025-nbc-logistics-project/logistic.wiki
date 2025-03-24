**[목차]** 

## 📦 물류 관리 및 배송 시스템을 위한 MSA 기반 플랫폼 개발
### 프로젝트 간단 소개
본 프로젝트는 Spring Cloud와 MSA를 활용해 백엔드 시스템을 구축하는 것을 목표로 하며, 특히 물류서비스의 비즈니스 특성을 고려하여 각 서비스의 역할과 경계를 명확히 설정하였습니다. 이를 통해 독립적이고 확장 가능한 아키텍처를 설계하였습니다.

## 📋 시스템 설계 문서 (System Design Document)
* [[ERD 설계](https://github.com/2025-nbc-logistics-project/logistic/wiki/ERD-%EB%AA%85%EC%84%B8%EC%84%9C)
* [[API 명세서]](https://github.com/2025-nbc-logistics-project/logistic/wiki/API--%EB%AA%85%EC%84%B8%EC%84%9C)
* [[테이블 명세서]](https://github.com/2025-nbc-logistics-project/logistic/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
* [[인프라 명세서]](https://github.com/2025-nbc-logistics-project/logistic/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%A4%EA%B3%84%EB%8F%84)

## 🎯 트러블 슈팅 
### 설계 부문 
 - 모듈 분리
 - 
### 개발 부문
 - 허브 간 이동 구현 시 Hub to Hub relay에 대한 아쉬운 점 (feat.Hub and Spoke 방식) 
 - 상품 업데이트 시 충돌 발생 (비관락 적용)



## 💬 협업 간 발생한 문제와 해결방안
- 인증 인가에 대한 고려사항  
- Company Context에 Product를 포함한 이유 
- Order 애그리거트와 배송 상태 변화 
- 정규화 전략 ?



## 🌱 팀 프로젝트를 진행하며 느낀 점
최호진 : 
이종원 : 
이채연 : 
손세라 : 
