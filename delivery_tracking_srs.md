# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## HỆ THỐNG QUẢN LÝ GIAO NHẬN & LOGISTICS (DELIVERY TRACKING SYSTEM)

---

## CHƯƠNG 1: GIỚI THIỆU CHUNG (INTRODUCTION)

### 1.1. Mục tiêu dự án (Project Objective)
Dự án nhằm xây dựng một hệ thống quản lý giao nhận và logistics đồng bộ, tự động hóa toàn bộ quy trình từ khâu tiếp nhận đơn hàng, nhập/xuất kho trung chuyển, phân phối chặng cuối (Last-Mile Delivery), đối soát tài chính (COD) đến tích hợp các bên vận chuyển thứ 3 (3PLs). Hệ thống giúp tối ưu hóa chi phí vận hành, giảm thiểu sai sót thủ công và nâng cao trải nghiệm khách hàng thông qua tính năng theo dõi thời gian thực (Real-time tracking).

### 1.2. Phạm vi hệ thống (System Scope)
*   **Thị trường:** Phục vụ thị trường nội địa (bao gồm cả luồng hàng nhập khẩu từ cửa khẩu/cảng về kho trung chuyển và phân phối nội địa). Chưa áp dụng cho giao hàng xuyên biên giới.
*   **Kiến trúc:** Thiết kế theo kiến trúc Microservices để đảm bảo tính sẵn sàng cao (High Availability), khả năng mở rộng độc lập (Scalability) và tối ưu hóa hiệu năng cho từng nghiệp vụ.
*   **Đặc điểm cốt lõi:**
    *   Thuật toán tối ưu hóa định tuyến (VRP) và tự động phân đơn.
    *   Hệ thống hóa quy trình kho trung chuyển (Sorting/Inbound/Outbound) bằng Barcode/QR.
    *   Ví điện tử nội bộ cho tài xế và hệ thống đối soát COD tự động cho Merchant.
    *   Cổng Broker đa kết nối tích hợp linh hoạt các 3PLs nội địa (GHN, GHTK, Viettel Post...).

### 1.3. Thuật ngữ & Từ viết tắt (Glossary)

| Thuật ngữ | Tên đầy đủ | Ý nghĩa |
| :--- | :--- | :--- |
| **OMS** | Order Management System | Hệ thống Quản lý Đơn hàng |
| **WMS/HMS** | Warehouse/Hub Management System | Hệ thống Quản lý Kho & Hub trung chuyển |
| **TMS** | Transportation Management System | Hệ thống Quản lý Vận tải & Điều phối |
| **3PL** | Third-Party Logistics | Đơn vị cung cấp dịch vụ logistics thứ ba (GHN, GHTK,...) |
| **POD** | Proof of Delivery | Bằng chứng giao hàng (chữ ký, hình ảnh, OTP) |
| **COD** | Cash on Delivery | Hình thức thanh toán thu hộ tiền mặt khi giao hàng |
| **Linehaul** | Linehaul Transportation | Vận chuyển trung chuyển đường trục giữa các Hub chính |
| **Last-Mile** | Last-Mile Delivery | Giao hàng chặng cuối từ Hub đích đến tay người nhận |
| **Merchant** | Consignor / Seller | Người gửi hàng / Chủ cửa hàng |
| **Consignee** | Receiver | Người nhận hàng cuối cùng |

---

## CHƯƠNG 2: KIẾN TRÚC TỔNG THỂ (SYSTEM ARCHITECTURE)

### 2.1. Sơ đồ Kiến trúc Microservices
Hệ thống sử dụng mô hình **Database-per-service** để đảm bảo tính độc lập dữ liệu. API Gateway đóng vai trò làm điểm tiếp nhận duy nhất từ các ứng dụng Client, chịu trách nhiệm xác thực (Authentication) và định tuyến (Routing). Hệ thống sử dụng Message Broker (Kafka) để giao tiếp bất đồng bộ qua các Event (Event-Driven Architecture).

```mermaid
graph TD
    %% Clients
    subgraph Clients ["Ứng dụng Client"]
        MerchantPortal["Merchant Web Portal"]
        AdminPortal["Admin/Dispatcher Portal"]
        DriverApp["Driver Mobile App (React Native/Flutter)"]
        TrackingWeb["Public Tracking Web (Customer)"]
    end

    %% API Gateway
    APIGateway["Kong API Gateway / Spring Cloud Gateway"]
    
    %% Interconnections Clients to Gateway
    MerchantPortal --> APIGateway
    AdminPortal --> APIGateway
    DriverApp --> APIGateway
    TrackingWeb --> APIGateway

    %% Security & Auth
    IAM["IAM Service (Keycloak/OAuth2)"]
    APIGateway --> IAM

    %% Microservices
    subgraph Services ["Microservices Domain"]
        OrderService["Order Service (OMS)"]
        HubService["Inventory & Hub Service (WMS)"]
        RoutingService["Routing & Dispatch Service (TMS)"]
        TrackingService["Tracking & Notification Service"]
        BillingService["Billing & COD Service"]
        Broker3PL["3PL Broker Service (Adapter)"]
    end

    %% Gateway to Services
    APIGateway --> OrderService
    APIGateway --> HubService
    APIGateway --> RoutingService
    APIGateway --> TrackingService
    APIGateway --> BillingService
    APIGateway --> Broker3PL

    %% Message Broker
    MessageBroker{{"Kafka Message Broker (Event Bus)"}}

    %% Event-Driven Connections
    OrderService -.->|OrderEvents| MessageBroker
    HubService -.->|HubEvents| MessageBroker
    RoutingService -.->|DispatchEvents| MessageBroker
    TrackingService -.->|NotificationEvents| MessageBroker
    BillingService -.->|TransactionEvents| MessageBroker
    Broker3PL -.->|PartnerEvents| MessageBroker

    %% Database Layer
    subgraph Databases ["Database Layer (Database-per-Service)"]
        DB_Order[(PostgreSQL: Orders)]
        DB_Hub[(PostgreSQL: Inventory)]
        DB_Routing[(PostgreSQL + PostGIS: Routes)]
        Cache_Tracking[(Redis: Live Location)]
        DB_Billing[(PostgreSQL: Transactions)]
        DB_3PL[(MongoDB: Partner Logs)]
    end

    OrderService ---> DB_Order
    HubService ---> DB_Hub
    RoutingService ---> DB_Routing
    TrackingService ---> Cache_Tracking
    BillingService ---> DB_Billing
    Broker3PL ---> DB_3PL
```

### 2.2. Chiến lược Giao tiếp giữa các Service
1. **Giao tiếp Đồng bộ (Synchronous):** Sử dụng **gRPC** cho các truy vấn nội bộ cần tốc độ cao và phản hồi ngay lập tức (ví dụ: Routing Service kiểm tra thông tin Hub khả dụng từ Hub Service).
2. **Giao tiếp Bất đồng bộ (Asynchronous):** Sử dụng **Kafka** cho các luồng nghiệp vụ không chặn (Non-blocking). Ví dụ: Khi một đơn hàng chuyển sang trạng thái `DELIVERED`, Order Service phát event `OrderDeliveredEvent` lên Kafka. Billing Service sẽ tiêu thụ (consume) event này để thực hiện cộng tiền COD vào ví Merchant và tính phí ship.

---

## CHƯƠNG 3: SƠ ĐỒ THIẾT KẾ HỆ THỐNG (SYSTEM DIAGRAMS)

### 3.1. Sơ đồ Ca sử dụng (Use Case Diagram)
Do Mermaid không hỗ trợ trực quan hóa chuẩn UML Use Case thông thường, sơ đồ dưới đây mô phỏng mối quan hệ giữa các Actor và các ca sử dụng cốt lõi dưới dạng sơ đồ luồng phân nhóm chức năng.

```mermaid
graph LR
    %% Actors
    Admin((System Admin))
    Dispatcher((Dispatcher))
    WhStaff((Warehouse Staff))
    Driver((Driver))
    Merchant((Merchant))
    Consignee((Consignee))

    %% Use Cases Grouped
    subgraph UC_OMS ["OMS & Merchant Features"]
        UC_CreateOrder["Tạo & Quản lý Đơn hàng"]
        UC_ImportOrder["Import đơn hàng loạt (Excel)"]
        UC_ViewCOD["Đối soát COD & Phí"]
    end

    subgraph UC_WMS ["Hub & Warehouse Operations"]
        UC_Inbound["Quét Nhập kho (Inbound)"]
        UC_Outbound["Quét Xuất kho (Outbound)"]
        UC_Sorting["Phân loại theo tuyến (Sorting)"]
    end

    subgraph UC_TMS ["Routing & Dispatching"]
        UC_AutoRoute["Tối ưu hóa Tuyến đường"]
        UC_AssignDriver["Điều phối & Gán Tài xế"]
        UC_TrackDriver["Giám sát vị trí Tài xế"]
    end

    subgraph UC_DriverApp ["Driver App Features"]
        UC_PickupDelivery["Xác nhận Lấy/Giao hàng"]
        UC_UpdatePOD["Cập nhật POD (Ảnh/Chữ ký/OTP)"]
        UC_ManageWallet["Quản lý Ví thu hộ"]
    end

    subgraph UC_Customer ["Consignee Features"]
        UC_TrackLive["Tra cứu Hành trình Real-time"]
        UC_VerifyOTP["Xác thực nhận hàng qua OTP"]
    end

    %% Actor to Use Cases
    Merchant --> UC_CreateOrder
    Merchant --> UC_ImportOrder
    Merchant --> UC_ViewCOD
    Merchant --> UC_TrackLive

    Admin --> UC_ViewCOD
    Admin --> UC_TrackDriver

    Dispatcher --> UC_AssignDriver
    Dispatcher --> UC_TrackDriver
    Dispatcher --> UC_AutoRoute

    WhStaff --> UC_Inbound
    WhStaff --> UC_Outbound
    WhStaff --> UC_Sorting

    Driver --> UC_PickupDelivery
    Driver --> UC_UpdatePOD
    Driver --> UC_ManageWallet

    Consignee --> UC_TrackLive
    Consignee --> UC_VerifyOTP
```

### 3.2. Sơ đồ Thực thể Quan hệ (Logical ERD - Unified View)
Mặc dù cơ sở dữ liệu được chia nhỏ theo từng service, dưới đây là sơ đồ ERD logic mô tả mối quan hệ nghiệp vụ giữa các thực thể cốt lõi.

```mermaid
erDiagram
    MERCHANT ||--o{ ORDER : creates
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER ||--o| ORDER_TRACKING_LOG : generates
    ORDER ||--o| SHIPMENT_3PL : "delegates to"
    
    HUB ||--o{ ORDER : "stores at"
    HUB ||--o{ ROUTE_STOP : "belongs to"
    
    DRIVER ||--o{ ROUTE : "is assigned to"
    DRIVER ||--|| DRIVER_WALLET : has
    
    ROUTE ||--|{ ROUTE_STOP : "consists of"
    ORDER ||--o| ROUTE_STOP : "delivered via"
    
    DRIVER_WALLET ||--o{ WALLET_TRANSACTION : records

    MERCHANT {
        string merchant_id PK
        string company_name
        string phone
        string email
        string api_key
    }

    ORDER {
        string order_id PK
        string merchant_id FK
        string tracking_code UK
        string status
        string sender_address
        string receiver_name
        string receiver_phone
        string receiver_address
        decimal weight
        decimal cod_amount
        decimal shipping_fee
        string current_hub_id FK
        string service_type "STANDARD/EXPRESS/3PL"
    }

    ORDER_ITEM {
        string item_id PK
        string order_id FK
        string product_name
        int quantity
        decimal value
    }

    ORDER_TRACKING_LOG {
        string log_id PK
        string order_id FK
        string status
        string description
        string location
        datetime created_at
    }

    HUB {
        string hub_id PK
        string name
        string address
        string city
        string latitude
        string longitude
    }

    DRIVER {
        string driver_id PK
        string full_name
        string phone
        string vehicle_type
        string license_plate
        string status "ACTIVE/OFFLINE/DELIVERING"
        string current_lat
        string current_lng
    }

    DRIVER_WALLET {
        string wallet_id PK
        string driver_id FK UK
        decimal balance "Current cash held"
        decimal limit_amount "Max COD limit"
    }

    WALLET_TRANSACTION {
        string transaction_id PK
        string wallet_id FK
        string order_id FK
        decimal amount
        string type "DEPOSIT/WITHDRAW/COD_COLLECTED/FEE_DEDUCTED"
        datetime created_at
    }

    ROUTE {
        string route_id PK
        string driver_id FK
        string status "DRAFT/ACTIVE/COMPLETED"
        decimal total_distance
        datetime scheduled_date
    }

    ROUTE_STOP {
        string stop_id PK
        string route_id FK
        string order_id FK
        int sequence_number
        string stop_type "PICKUP/DELIVERY"
        string status "PENDING/ARRIVED/COMPLETED/FAILED"
        datetime eta
        datetime actual_arrival
    }

    SHIPMENT_3PL {
        string shipment_3pl_id PK
        string order_id FK
        string partner_name "GHN/GHTK/VIETTEL"
        string partner_tracking_code
        string status
        decimal partner_fee
        datetime last_sync_at
    }
```

### 3.3. Sơ đồ Lớp (Class Diagram - Core Dispatch & Routing Domain)
Sơ đồ lớp tập trung vào nghiệp vụ điều phối hành trình (TMS Domain).

```mermaid
classDiagram
    class Route {
        +String routeId
        +String driverId
        +RouteStatus status
        +double totalDistance
        +Date scheduledDate
        +List~RouteStop~ stops
        +createRoute()
        +optimizeRoute(algorithm: VRP)
        +startRoute()
        +completeRoute()
    }

    class RouteStop {
        +String stopId
        +String orderId
        +int sequenceNumber
        +StopType type
        +StopStatus status
        +Date eta
        +Date actualArrival
        +arrive()
        +completeStop()
        +failStop(reason: String)
    }

    class Driver {
        +String driverId
        +String fullName
        +String phone
        +VehicleInfo vehicle
        +DriverStatus status
        +GPSCoordinate currentPosition
        +updateLocation(lat: double, lng: double)
        +changeStatus(newStatus: DriverStatus)
        +isEligible(orderWeight: double): boolean
    }

    class Order {
        +String orderId
        +String trackingCode
        +OrderStatus status
        +Address senderAddress
        +Address receiverAddress
        +double weight
        +decimal codAmount
        +assignToRoute(routeId: String)
        +updateStatus(newStatus: OrderStatus)
    }

    class ProofOfDelivery {
        +String podId
        +String orderId
        +String signatureUrl
        +String imageUrl
        +String otpCode
        +PODMethod method
        +datetime verifiedAt
        +savePOD()
        +verifyOTP(code: String): boolean
    }

    class RouteStatus {
        <<enumeration>>
        DRAFT
        ACTIVE
        COMPLETED
        CANCELLED
    }

    class StopStatus {
        <<enumeration>>
        PENDING
        ARRIVED
        COMPLETED
        FAILED
    }

    Route "1" *-- "many" RouteStop : contains
    Driver "1" -- "many" Route : drives
    Order "1" -- "0..1" RouteStop : scheduled_in
    Order "1" -- "0..1" ProofOfDelivery : verified_by
```

### 3.4. Sơ đồ Máy trạng thái Đơn hàng (Order State Machine)
Đơn hàng trong hệ thống logistics chuyển đổi trạng thái nghiêm ngặt theo vòng đời giao nhận.

```mermaid
stateDiagram-v2
    [*] --> Created : Merchant tạo đơn
    
    Created --> PickupAssigned : Dispatcher/System phân tài xế lấy hàng
    Created --> Delegated3PL : Điều phối sang 3PL (GHN/GHTK...)
    
    PickupAssigned --> PickupFailed : Tài xế không lấy được hàng
    PickupFailed --> PickupAssigned : Re-assign tài xế
    PickupFailed --> Cancelled : Hủy đơn hàng
    
    PickupAssigned --> PickedUp : Tài xế đã lấy hàng thành công
    
    PickedUp --> HubInbound : Nhập kho xuất phát (Origin Hub)
    
    HubInbound --> Transiting : Xuất kho trung chuyển (Linehaul)
    
    Transiting --> HubInbound : Nhập kho đích (Destination Hub)
    
    HubInbound --> OutForDelivery : Giao hàng chặng cuối (Last-Mile)
    
    OutForDelivery --> Delivered : Giao thành công (POD verified)
    OutForDelivery --> DeliveryFailed : Giao thất bại (Khách hẹn lại, bom hàng...)
    
    DeliveryFailed --> OutForDelivery : Thử giao lại (Tối đa 3 lần)
    DeliveryFailed --> Returning : Chuyển trạng thái trả hàng (sau 3 lần thất bại)
    
    Returning --> Returned : Đã hoàn hàng về cho Merchant
    
    Delivered --> [*]
    Returned --> [*]
    Cancelled --> [*]
    
    Delegated3PL --> Delivered3PL : Đối tác 3PL giao thành công
    Delegated3PL --> Returned3PL : Đối tác 3PL hoàn hàng thành công
    
    Delivered3PL --> [*]
    Returned3PL --> [*]
```

### 3.5. Sơ đồ Tuần tự (Sequence Diagram)
Dưới đây mô tả luồng nghiệp vụ cốt lõi: **Từ khi tạo đơn -> Tự động điều phối -> Nhập xuất kho trung chuyển -> Giao hàng thành công & Đối soát COD**.

```mermaid
sequenceDiagram
    autonumber
    actor Merchant
    actor Driver
    actor Staff as Warehouse Staff
    participant GW as API Gateway
    participant OMS as Order Service
    participant TMS as Routing Service
    participant WMS as Hub Service
    participant Billing as Billing/COD Service

    %% Step 1: Order Creation
    Merchant->>GW: POST /api/v1/orders (Tạo đơn hàng)
    GW->>OMS: Xử lý tạo đơn & Tính phí
    OMS-->>Merchant: Trả về Tracking Code (Ví dụ: VN123456789)
    OMS-)Kafka: Phát event: OrderCreatedEvent

    %% Step 2: Auto Routing & Driver Assign
    TMS-)Kafka: Consume: OrderCreatedEvent
    Note over TMS: Chạy thuật toán tìm tài xế lấy hàng phù hợp nhất
    TMS->>GW: Đẩy Notification tới Driver App
    GW->>Driver: Thông báo yêu cầu lấy hàng
    Driver->>GW: POST /api/v1/routes/accept (Nhận đơn)
    GW->>TMS: Cập nhật tài xế cho tuyến lấy hàng
    TMS-)Kafka: Phát event: PickupAssignedEvent

    %% Step 3: Pickup & Inbound to Hub
    Driver->>Merchant: Đến kho lấy hàng
    Driver->>GW: POST /api/v1/delivery/pickup-confirm (Xác nhận đã lấy)
    GW->>OMS: Cập nhật trạng thái: PickedUp
    Driver->>Staff: Bàn giao hàng tại Origin Hub
    Staff->>GW: POST /api/v1/warehouse/inbound (Quét barcode nhập kho)
    GW->>WMS: Cập nhật tồn kho Hub
    WMS-)Kafka: Phát event: HubInboundEvent
    OMS-)Kafka: Consume: HubInboundEvent -> Trạng thái: In Hub

    %% Step 4: Last-Mile Delivery Outbound
    Note over WMS, TMS: Điều phối xuất kho cho tài xế giao chặng cuối
    Staff->>GW: POST /api/v1/warehouse/outbound (Quét xuất kho giao hàng)
    GW->>WMS: Cập nhật xuất kho
    WMS->>TMS: Đăng ký danh sách đơn cho tài xế giao
    WMS-)Kafka: Phát event: OutForDeliveryEvent
    OMS-)Kafka: Consume: OutForDeliveryEvent -> Trạng thái: Out for Delivery

    %% Step 5: Deliver & COD Settlement
    Driver->>GW: POST /api/v1/delivery/complete (Hoàn thành giao hàng + POD/OTP)
    GW->>TMS: Xác thực POD & Đóng trạng thái Route Stop
    TMS-)Kafka: Phát event: OrderDeliveredEvent
    
    OMS-)Kafka: Consume: OrderDeliveredEvent -> Trạng thái: Delivered
    Billing-)Kafka: Consume: OrderDeliveredEvent
    Note over Billing: 1. Cộng tiền COD thu hộ vào ví tài xế<br/>2. Ghi nhận công nợ đối soát của Merchant<br/>3. Khấu trừ phí giao hàng
    Billing-->>Merchant: Thông báo đối soát trực quan qua Dashboard
```

---

## CHƯƠNG 4: YÊU CẦU CHỨC NĂNG CHI TIẾT (FUNCTIONAL REQUIREMENTS)

### 4.1. Order Service (OMS)

#### Chức năng 1: Tiếp nhận và tạo đơn hàng
*   **Mô tả:** Tiếp nhận yêu cầu tạo đơn từ Merchant qua Web Portal, Excel Import hoặc OpenAPI.
*   **Business Rules:**
    *   Trọng lượng đơn hàng mặc định tính theo gram (g). Nếu kích thước hàng hóa lớn, áp dụng công thức quy đổi thể tích: `Khối lượng quy đổi (kg) = (Dài x Rộng x Cao) / 5000` (đơn vị cm). Hệ thống sẽ lấy giá trị lớn hơn giữa khối lượng thực và khối lượng quy đổi để tính phí.
    *   Nếu đơn hàng có khai giá (> 1,000,000 VND), hệ thống bắt buộc Merchant chọn mua bảo hiểm hàng hóa (phí bảo hiểm mặc định = 0.5% giá trị khai giá).
*   **API Specification:**
    *   **Endpoint:** `POST /api/v1/orders`
    *   **Payload mẫu (Request):**
        ```json
        {
          "merchant_id": "mer_99201991",
          "cod_amount": 550000.00,
          "service_type": "EXPRESS",
          "sender_info": {
            "name": "Kho hàng HN01",
            "phone": "0987654321",
            "address": "123 Đường Cầu Giấy, Phường Dịch Vọng, Quận Cầu Giấy, Hà Nội"
          },
          "receiver_info": {
            "name": "Nguyễn Văn A",
            "phone": "0912345678",
            "address": "456 Đường Lê Lợi, Quận 1, TP. Hồ Chí Minh"
          },
          "package_info": {
            "weight": 1200,
            "length": 20,
            "width": 15,
            "height": 10,
            "is_fragile": true,
            "items": [
              {
                "product_name": "Giày Sneaker Nam Size 42",
                "quantity": 1,
                "value": 500000.00
              }
            ]
          }
        }
        ```
    *   **Response mẫu (Success - 201 Created):**
        ```json
        {
          "order_id": "ord_88192011",
          "tracking_code": "VN88192011HN",
          "status": "CREATED",
          "shipping_fee": 35000.00,
          "insurance_fee": 2500.00,
          "total_fee": 37500.00,
          "created_at": "2026-07-02T14:40:00Z"
        }
        ```

---

### 4.2. Routing & Dispatch Service (TMS)

#### Chức năng 1: Gom đơn & Phân tuyến tự động (Auto-Routing)
*   **Mô tả:** Gom các đơn hàng có địa chỉ giao gần nhau (cùng phường/quận) và gán vào một Tuyến (Route) tối ưu cho tài xế.
*   **Business Rules:**
    *   Hệ thống tự động gom đơn vào lúc 08:00 và 13:00 hàng ngày.
    *   Mỗi tuyến giao Last-Mile không vượt quá 40 đơn hàng hoặc tổng trọng lượng không vượt quá 50kg đối với tài xế xe máy.
    *   Sử dụng thuật toán Clustering (ví dụ: K-Means dựa trên tọa độ Lat/Lng) kết hợp bài toán người đưa thư (TSP) để sắp xếp thứ tự giao hàng (Sequence) ngắn nhất.
*   **API Specification:**
    *   **Endpoint:** `POST /api/v1/routes/optimize`
    *   **Payload mẫu (Request):**
        ```json
        {
          "hub_id": "hub_hn_01",
          "driver_ids": ["drv_001", "drv_002", "drv_003"],
          "max_stops_per_route": 40
        }
        ```
    *   **Response mẫu (Success - 200 OK):**
        ```json
        {
          "status": "SUCCESS",
          "optimized_routes_count": 3,
          "routes": [
            {
              "route_id": "rot_990112",
              "driver_id": "drv_001",
              "total_distance_km": 14.5,
              "stops": [
                { "sequence": 1, "order_id": "ord_88192011", "stop_type": "DELIVERY", "eta": "2026-07-02T15:30:00Z" },
                { "sequence": 2, "order_id": "ord_88192022", "stop_type": "DELIVERY", "eta": "2026-07-02T15:45:00Z" }
              ]
            }
          ]
        }
        ```

---

### 4.3. 3PL Broker Service (Adapter)

#### Chức năng 1: Định tuyến & Đẩy đơn sang Đối tác Vận chuyển thứ 3
*   **Mô tả:** Khi hệ thống bị quá tải hoặc khu vực giao hàng nằm ngoài vùng phục vụ tự vận hành, hệ thống sẽ tự động chuyển đơn sang đối tác 3PL (GHN, GHTK...).
*   **Business Rules:**
    *   Quyết định đẩy đơn 3PL dựa trên bảng cấu hình phân vùng (Routing Rules): Nếu địa chỉ đích thuộc vùng sâu vùng xa (Island/Highland) -> Đẩy Viettel Post; Nếu là nội thành nội tỉnh ngoài vùng phủ -> Đẩy GHTK.
    *   Broker Service phải chuẩn hóa toàn bộ dữ liệu trạng thái từ 3PL về máy trạng thái nội bộ của hệ thống (State Normalization).
*   **API Specification:**
    *   **Endpoint:** `POST /api/v1/3pl/delegate`
    *   **Payload mẫu (Request):**
        ```json
        {
          "order_id": "ord_88192011",
          "preferred_partner": "GHTK"
        }
        ```
    *   **Response mẫu (Success - 200 OK):**
        ```json
        {
          "order_id": "ord_88192011",
          "delegated_status": "DELEGATED",
          "partner": "GHTK",
          "partner_tracking_code": "GHTK.1102.AA991",
          "estimated_partner_fee": 32000.00,
          "synchronized_at": "2026-07-02T14:42:00Z"
        }
        ```

---

### 4.4. Billing & COD Service

#### Chức năng 1: Quản lý Ví tài xế & Khống chế hạn mức (COD Limit)
*   **Mô tả:** Cập nhật số dư tiền mặt thu hộ thực tế tài xế đang giữ. Khống chế không cho tài xế nhận thêm đơn giao nếu ví COD vượt hạn mức an toàn.
*   **Business Rules:**
    *   Mỗi tài xế mặc định có Hạn mức giữ tiền mặt (COD Limit) là **5,000,000 VND**.
    *   Khi tài xế cập nhật trạng thái `DELIVERED` kèm theo số tiền COD nhận từ khách hàng, Billing Service lập tức cộng số tiền đó vào trường `balance` của `DriverWallet`.
    *   Nếu `balance` >= `limit_amount`: Hệ thống tự động chuyển trạng thái tài xế sang `LIMIT_EXCEEDED` trên Routing Service, ngăn không cho gán thêm đơn hàng mới cho đến khi tài xế nộp tiền mặt về quỹ tại Hub hoặc chuyển khoản đối soát vào tài khoản công ty.
*   **API Specification:**
    *   **Endpoint:** `GET /api/v1/billing/wallets/drivers/{driver_id}`
    *   **Response mẫu (Success - 200 OK):**
        ```json
        {
          "wallet_id": "wal_drv_001",
          "driver_id": "drv_001",
          "balance": 4850000.00,
          "limit_amount": 5000000.00,
          "currency": "VND",
          "status": "WARNING_LIMIT",
          "last_transaction_at": "2026-07-02T14:30:00Z"
        }
        ```

---

## CHƯƠNG 5: YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 5.1. Hiệu năng & Khả năng chịu tải (Performance & Scalability)
*   **Thông lượng tối đa (Throughput):** Hệ thống có khả năng xử lý tối thiểu **100,000 đơn hàng tạo mới/ngày**. API Gateway phải chịu được tối thiểu **2,000 Requests Per Second (RPS)** tại thời điểm cao điểm.
*   **Thời gian phản hồi (Response Time):** 
    *   Các API truy xuất thông tin đơn hàng, quét barcode nhập/xuất kho phải phản hồi `< 200ms` ở mức phân vị 95th (p95).
    *   API tính toán tối ưu tuyến đường (Auto-Routing) chạy dưới dạng background job, trả kết quả về trong vòng `< 30 giây` cho một tệp 500 đơn hàng.
*   **Bộ nhớ đệm (Caching):** Vị trí GPS thời gian thực của tài xế được gửi lên mỗi **10 giây/lần** từ Driver App. Dữ liệu này chỉ được lưu trữ trên **Redis Cache** với thời gian sống (TTL) là 15 phút để phục vụ việc hiển thị trên bản đồ theo dõi của khách hàng và Dispatcher. Sau khi hoàn thành hành trình, dữ liệu tọa độ lịch sử được nén và đẩy xuống MongoDB/Hadoop để tối ưu tài nguyên của PostgreSQL.

### 5.2. Bảo mật & An toàn thông tin (Security & Compliance)
*   **Xác thực và Phân quyền:** Sử dụng giao thức **OAuth 2.0 / OpenID Connect (OIDC)** thông qua Keycloak làm Identity Provider. Token JWT cấp cho Client phải có thời hạn sử dụng tối đa là 15 phút (Access Token) và hỗ trợ Refresh Token (thời hạn tối đa 7 ngày).
*   **An toàn dữ liệu:** 
    *   Toàn bộ kết nối API phải đi qua giao thức bảo mật **HTTPS / TLS 1.3**.
    *   Mã hóa các trường thông tin nhạy cảm của khách hàng (số điện thoại, địa chỉ chi tiết, họ tên) trong Cơ sở dữ liệu sử dụng thuật toán mã hóa đối xứng **AES-256**.
*   **Audit Logging:** Tất cả các hành động nhạy cảm như *Thay đổi trạng thái đơn hàng thủ công, Sửa đổi ví tiền tài xế, Đối soát chuyển tiền cho Merchant* phải được ghi lại lịch sử chỉnh sửa (Audit Logs) vĩnh viễn, không thể xóa hoặc sửa (Immutable Logs), lưu trữ tại MongoDB.

### 5.3. Độ tin cậy & Tính sẵn sàng (Availability & Reliability)
*   **Tính sẵn sàng (SLA):** Hệ thống cam kết thời gian hoạt động liên tục tối thiểu đạt **99.9%** (tương đương tối đa khoảng 8.76 giờ ngừng hoạt động/năm).
*   **Khả năng chống chịu lỗi (Fault Tolerance):**
    *   Sử dụng cơ chế **Circuit Breaker** (như Resilience4j) trên API Gateway đối với kết nối ngoại vi sang các đối tác 3PL. Nếu API của GHN/GHTK bị lỗi liên tục quá 5 lần, Circuit Breaker sẽ chuyển sang trạng thái *OPEN* và hệ thống tự động định tuyến các đơn tiếp theo sang đối tác dự phòng (ví dụ: Viettel Post).
    *   Triển khai giải pháp **Database Replication** (1 Primary - 2 Read Replicas) để đảm bảo không mất mát dữ liệu và cân bằng tải truy vấn đọc (Read heavy).
