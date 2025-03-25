## API 명세서

### 서비스 엔드포인트

| 도메인           | 포트   | 기본 URL                                   |
|------------------|--------|--------------------------------------------|
| API Gateway      | 18081  | http://localhost:18081                     |
| Eureka           | 8761   | http://localhost:8761                      |
| Auth             | 18082  | http://localhost:18082/api/v1/auth           |
| User             | 18082  | http://localhost:18082/api/v1/users          |
| DeliveryManager  | 18082  | http://localhost:18082/api/v1/users/delivery-managers |
| Hub              | 18083  | http://localhost:18083/api/v1/hubs           |
| Order            | 18084  | http://localhost:18084/api/v1/orders         |
| Product          | 18085  | http://localhost:18085/api/v1/products       |
| Company          | 18085  | http://localhost:18085/api/v1/companies      |
| AI               | 18086  | http://localhost:18086/api/v1/ai             |
| Slack            | 18087  | http://localhost:18087/api/v1/slack          |
| Delivery         | 18088  | http://localhost:18088/api/v1/deliveries      |

### 데이터베이스 정보

| 도메인           | DB 명         | DB 사용자  | DB 포트 |
|------------------|---------------|------------|---------|
| User             | /db_user      | postgres   | 5432    |
| DeliveryManager  | /db_deliverymgr | postgres | 5432    |
| Hub              | /db_hub       | postgres   | 5432    |
| Order            | /db_order     | postgres   | 5432    |
| Product          | /db_product   | postgres   | 5432    |
| Company          | /db_company   | postgres   | 5432    |
| AI               | /db_ai        | postgres   | 5432    |
| Slack            | /db_slack     | postgres   | 5432    |
| Delivery         | /db_delivery  | postgres   | 5432    |


# 1. API Gateway / Eureka

| HTTP Method | URL                         | Description                                 |
|-------------|-----------------------------|---------------------------------------------|
| GET         | http://localhost:18081      | API Gateway                                 |
| GET         | http://localhost:8761       | Eureka Dashboard (서비스 등록/발견)          |
  
  
  
# 2. Auth (User 서비스 내)

| HTTP Method | URL                                           | Description                                           |
|-------------|-----------------------------------------------|-------------------------------------------------------|
| POST        | http://localhost:18082/api/v1/auth/validate     | 토큰 유효성 검사 (헤더에서 토큰 추출 후 검증)            |

# 3. User & DeliveryManager (Port: 18082)

## User 엔드포인트

| HTTP Method | URL                                                             | Description                                     |
|-------------|-----------------------------------------------------------------|-------------------------------------------------|
| POST        | http://localhost:18082/api/v1/users/signup                        | 회원가입 (Sign Up)                              |
| POST        | http://localhost:18082/api/v1/users/signin                        | 로그인 (Sign In)                                |
| GET         | http://localhost:18082/api/v1/users/{username}                    | 유저 단일 조회 (username 기준)                  |
| GET         | http://localhost:18082/api/v1/users/feign/{username}              | 유저 단일 조회 (Feign 호출용)                   |
| GET         | http://localhost:18082/api/v1/users/feign/hub/{hubId}             | 허브 담당자 조회 (Feign 호출용)                 |
| GET         | http://localhost:18082/api/v1/users                             | 유저 목록 조회 (페이징, 정렬 옵션 포함)           |
| PATCH       | http://localhost:18082/api/v1/users/update/{username}             | 유저 정보 수정                                  |
| PATCH       | http://localhost:18082/api/v1/users/updateRole/{username}         | 유저 권한 수정                                  |
| PATCH       | http://localhost:18082/api/v1/users/delete/{username}             | 유저 삭제 (소프트 삭제)                          |

## DeliveryManager 엔드포인트

| HTTP Method | URL                                                                                  | Description                           |
|-------------|--------------------------------------------------------------------------------------|---------------------------------------|
| POST        | http://localhost:18082/api/v1/users/delivery-managers                                  | 배송 담당자 등록                      |
| GET         | http://localhost:18082/api/v1/users/delivery-managers/{deliveryManagerId}              | 배송 담당자 단일 조회                 |
| GET         | http://localhost:18082/api/v1/users/delivery-managers/hub/{hubId}                      | 허브 ID로 배송 담당자 조회            |
| PATCH       | http://localhost:18082/api/v1/users/delivery-managers/update/{deliveryManagerId}       | 배송 담당자 정보 수정                 |
| PATCH       | http://localhost:18082/api/v1/users/delivery-managers/delete/{deliveryManagerId}       | 배송 담당자 삭제 (논리적 삭제)         |

# 4. Hub (Port: 18083)

| HTTP Method | URL                                                               | Description                                        |
|-------------|-------------------------------------------------------------------|----------------------------------------------------|
| GET         | http://localhost:18083/api/v1/hubs                                  | 허브 목록 조회                                     |
| POST        | http://localhost:18083/api/v1/hubs                                  | 허브 생성                                          |
| POST        | http://localhost:18083/api/v1/hubs/feign/names                      | 허브 이름 조회 (Feign 호출용)                      |
| GET         | http://localhost:18083/api/v1/hubs/{hubId}                          | 허브 단일 조회 (내부 호출용)                        |
| GET         | http://localhost:18083/api/v1/hubs/feign/{hubId}                    | 허브 단일 조회 (Feign 호출용)                       |
| PATCH       | http://localhost:18083/api/v1/hubs/{hubId}                          | 허브 수정                                          |
| PATCH       | http://localhost:18083/api/v1/hubs/{hubId}/delete                   | 허브 삭제 (논리적 삭제)                             |
| GET         | http://localhost:18083/api/v1/hubs/search                           | 허브 검색                                          |
| GET         | http://localhost:18083/api/v1/hubs/feign/routes                     | 허브 경로 조회 (Feign 호출용)                       |

# 5. Order (Port: 18084)

| HTTP Method | URL                                                                  | Description                                                  |
|-------------|----------------------------------------------------------------------|--------------------------------------------------------------|
| POST        | http://localhost:18084/api/v1/orders                                 | 주문 생성                                                    |
| GET         | http://localhost:18084/api/v1/orders/{orderId}                         | 주문 단일 조회                                               |
| GET         | http://localhost:18084/api/v1/orders                                 | 주문 목록 조회                                               |
| PUT         | http://localhost:18084/api/v1/orders/{orderId}                         | 주문 정보 수정                                               |
| PATCH       | http://localhost:18084/api/v1/orders/status/{orderId}?newStatus={newStatus} | 주문 상태 업데이트 (쿼리 파라미터 newStatus 사용)    |
| PATCH       | http://localhost:18084/api/v1/orders/{orderId}                         | 주문 삭제 (논리적 삭제)                                       |

# 6. Product & Company (Port: 18085)

## Product 엔드포인트

| HTTP Method | URL                                                                   | Description                                   |
|-------------|-----------------------------------------------------------------------|-----------------------------------------------|
| GET         | http://localhost:18085/api/v1/products                                | 상품 목록 조회                                |
| POST        | http://localhost:18085/api/v1/products                                | 상품 등록                                     |
| POST        | http://localhost:18085/api/v1/products/restore-stock                    | 주문 취소 시 상품 수량 복구                    |
| POST        | http://localhost:18085/api/v1/products/deduct-stock                     | 주문 시 상품 수량 차감                         |
| GET         | http://localhost:18085/api/v1/products/{productId}                    | 상품 단일 조회                                |
| PATCH       | http://localhost:18085/api/v1/products/{productId}                    | 상품 수정                                     |
| PATCH       | http://localhost:18085/api/v1/products/{productId}/delete               | 상품 삭제 (논리적 삭제)                        |
| GET         | http://localhost:18085/api/v1/products/search                         | 상품 검색 조회                                |

## Company 엔드포인트

| HTTP Method | URL                                                                    | Description                                  |
|-------------|------------------------------------------------------------------------|----------------------------------------------|
| GET         | http://localhost:18085/api/v1/companies                                 | 업체 목록 조회                               |
| POST        | http://localhost:18085/api/v1/companies                                 | 업체 등록                                    |
| GET         | http://localhost:18085/api/v1/companies/{companyId}                     | 업체 단일 조회                               |
| PATCH       | http://localhost:18085/api/v1/companies/{companyId}                     | 업체 수정                                    |
| PATCH       | http://localhost:18085/api/v1/companies/{companyId}/delete                | 업체 삭제 (논리적 삭제)                        |
| GET         | http://localhost:18085/api/v1/companies/search                          | 업체 검색 조회                               |

# 7. AI (Port: 18086)

| HTTP Method | URL                              | Description                                      |
|-------------|----------------------------------|--------------------------------------------------|
| POST        | http://localhost:18086/api/v1/ai   | AI 메시지 생성                                   |
| GET         | http://localhost:18086/api/v1/ai   | AI 메시지 목록 조회 (페이징, 정렬 옵션 포함)       |

# 8. Slack (Alarm) (Port: 18087)

| HTTP Method | URL                                                  | Description                                      |
|-------------|------------------------------------------------------|--------------------------------------------------|
| POST        | http://localhost:18087/api/v1/slack/order              | 주문 관련 Slack 알림 전송                        |
| POST        | http://localhost:18087/api/v1/slack                    | Slack 알림 생성 및 전송                           |
| GET         | http://localhost:18087/api/v1/slack/{slackId}          | Slack 알림 단일 조회                              |
| GET         | http://localhost:18087/api/v1/slack/search             | Slack 알림 검색 조회                              |
| PATCH       | http://localhost:18087/api/v1/slack/{slackId}          | Slack 알림 삭제                                  |

# 9. Delivery (Port: 18088 가정)

| HTTP Method | URL                                                                                      | Description                                           |
|-------------|------------------------------------------------------------------------------------------|-------------------------------------------------------|
| POST        | http://localhost:18088/api/v1/deliveries/feign                                          | Feign 호출용 배송 생성                                |
| GET         | http://localhost:18088/api/v1/deliveries/{deliveryId}                                   | 배송 단일 조회                                       |
| GET         | http://localhost:18088/api/v1/deliveries/search                                          | 배송 검색 (페이징/필터 옵션 포함)                      |
| PUT         | http://localhost:18088/api/v1/deliveries/{deliveryId}                                   | 배송 정보 수정                                       |
| PATCH       | http://localhost:18088/api/v1/deliveries/status/{deliveryId}?newStatus={newStatus}        | 배송 상태 업데이트 (쿼리 파라미터 newStatus 사용)      |
| PATCH       | http://localhost:18088/api/v1/deliveries/{deliveryId}/routes/next?newStatus={newStatus}   | 다음 경로 상태 업데이트 (쿼리 파라미터 newStatus 사용) |
| PATCH       | http://localhost:18088/api/v1/deliveries/{deliveryId}/routes/{routeId}                    | 실제 거리 및 시간 업데이트 (경로별)                   |
| PATCH       | http://localhost:18088/api/v1/deliveries/{deliveryId}                                   | 배송 삭제 (논리적 삭제)                               |

