**[목차]** 

## 📦 물류 관리 및 배송 시스템을 위한 MSA 기반 플랫폼 개발
### 프로젝트 간단 소개
본 프로젝트는 Spring Cloud와 MSA를 활용해 백엔드 시스템을 구축하는 것을 목표로 하며, 특히 물류서비스의 비즈니스 특성을 고려하여 각 서비스의 역할과 경계를 명확히 설정하였습니다. 이를 통해 독립적이고 확장 가능한 아키텍처를 설계하였습니다.

## 📋 시스템 설계 문서 (System Design Document)
* [[ERD 설계]](https://github.com/2025-nbc-logistics-project/logistic/wiki/ERD-%EB%AA%85%EC%84%B8%EC%84%9C)
* [[API 명세서]](https://github.com/2025-nbc-logistics-project/logistic/wiki/API--%EB%AA%85%EC%84%B8%EC%84%9C)
* [[테이블 명세서]](https://github.com/2025-nbc-logistics-project/logistic/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
* [[인프라 명세서]](https://github.com/2025-nbc-logistics-project/logistic/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%A4%EA%B3%84%EB%8F%84)

## 🎯 트러블 슈팅   
1️⃣ [허브 이동 간 Hub to Hub Relay 방식 구현 ](https://github.com/2025-nbc-logistics-project/logistic/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#%ED%97%88%EB%B8%8C-%EA%B0%84-%EC%9D%B4%EB%8F%99-%EA%B5%AC%ED%98%84-%EB%A1%9C%EC%A7%81)           
2️⃣ [동시성문제](https://github.com/2025-nbc-logistics-project/logistic/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#%EC%A3%BC%EB%AC%B8%EC%8B%9C-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%AC%B8%EC%A0%9C)       
3️⃣ [DDD 설계와 모듈 분리](https://github.com/2025-nbc-logistics-project/logistic/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#ddd-%EC%84%A4%EA%B3%84%EC%99%80-%EB%AA%A8%EB%93%88-%EB%B6%84%EB%A6%AC)  
4️⃣ [Redis 캐시 역직렬화 오류: Builder 패턴 객체와 Java 8 날짜 타입 처리 방법](https://github.com/2025-nbc-logistics-project/logistic/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85#redis-%EC%BA%90%EC%8B%9C-%EC%97%AD%EC%A7%81%EB%A0%AC%ED%99%94-%EC%98%A4%EB%A5%98-builder-%ED%8C%A8%ED%84%B4-%EA%B0%9D%EC%B2%B4%EC%99%80-java-8-%EB%82%A0%EC%A7%9C-%ED%83%80%EC%9E%85-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EB%B2%95)


## 🌱 팀 프로젝트를 진행하며 느낀 점
최호진 : 처음엔 MSA 구조가 낯설고 어렵게만 느껴졌지만, 직접 서비스를 나눠보고 연결해보면서 자연스럽게 개념이 익혀졌고, 구조에 대한 이해도 많이 깊어졌습니다.  
이종원 : 기존의 모놀리틱 아키텍처에서 벗어나, DDD와 MSA로 서비스를 구현해보면서 그 과정에 어려움도 많았지만그만큼 많이 배울 수 있었고, 다양한 인사이트를 얻을 수 있어서 좋았습니다.   
이채연 : 모놀리식으로만 개발해오다가 MSA로 개발해보는 것은 처음이라 헤메는 부분이 많았던 것 같습니다. 많이 촉박하긴 했지만, 배울 점과 도전이 많았던 프로젝트였다고 생각합니다!      
손세라 : MSA, DDD로 설계된 프로젝트를 처음으로 진행하면서 헷갈리는 부분도 많았지만 직접 구현하고 문제를 해결해 나가면서 많은 것들을 배울 수 있었습니다.   
 