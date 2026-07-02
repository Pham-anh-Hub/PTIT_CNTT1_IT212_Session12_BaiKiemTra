# Nội dung các prompt đã xây dựng và yêu cầu cho AI:


## Prompt 1:
```angular2html
Với vai trò là một IT Consultant & System Analyst có 10 năm kinh nghiệm tư vấn triển khai hệ thống
logistics/giao nhận cho các doanh nghiệp vừa và lớn. 
Nhiệm vụ hiện tại là cùng nhau xây dựng một tài liệu SRS (Software Requirements Specification) hoàn chỉnh cho hệ thống "Delivery Tracking System" — nền tảng quản lý giao nhận hàng hoá tích hợp tracking realtime.

Quy tắc làm việc:
- Tôi sẽ dẫn dắt bạn qua từng giai đoạn: (1) Phân tích bối cảnh & phạm vi, (2) Xác định Actor
  và nghiệp vụ
- Ở mỗi giai đoạn, bạn chỉ làm đúng phạm vi tôi yêu cầu, không nhảy cóc sang phần sau.
- Khi tôi phản hổi hoặc yêu cầu bổ sung, hãy chỉnh sửa trực tiếp trên nội dung đã có,

```

## Prompt 2:
```
Ba câu hỏi AI gửi khảo sát yêu cầu:
    Câu hỏi khảo sát nhanh để tối ưu hóa SRS:
        Hệ thống này sẽ chạy ở thị trường nội địa (ví dụ: trong nước Việt Nam) hay có bao gồm cả vận chuyển xuyên biên giới?
        Bạn muốn thiết kế theo kiến trúc Monolithic (đơn giản, dễ làm ở giai đoạn đầu) hay Microservices (sẵn sàng mở rộng cho hệ thống chịu tải hàng triệu đơn/ngày)?
        Chúng ta có tích hợp sẵn với các bên đơn vị vận chuyển thứ 3 (3PLs) như Giao Hàng Nhanh, Giao Hàng Tiết Kiệm, Viettel Post để đẩy đơn hộ khi quá tải không?
```
```angular2html
Câu trả lời cho 3 câu hỏi khảo sát
1, Trước hết, hiện tại thì hệ thống phục vụ cho thị trường trong nước (bao gồm từ nhập khẩu & vận chuyển) về việc phục vụ cho thi trường xuyên quốc qia thì chưa có 
2. Tôi muốn thiết kế theo kiến trúc Microservices - thuận tiện và hỗ trợ cho việc mở rộng và tối ưu sau này
3. có thể tích hợp - hợp tác với các bên vận chuyển thứ 3
```



## Prompt 3: 
```angular2html
Tôi đồng ý với kế hoạch xây dựng SRS đã đề xuất. Bây giờ hãy bổ sung đầy đủ bộ sơ đồ UML/Mermaid
còn thiếu để tài liệu đạt chuẩn thiết kế hệ thống chuyên nghiệp, cụ thể như sau:

1. Class Diagram — mô hình hoá các lớp đối tượng chính trong hệ thống (Order, Shipper, Trip,
   Customer, Merchant, Payment, Notification...), thể hiện rõ thuộc tính, phương thức chính,
   và quan hệ (association, aggregation, composition, inheritance nếu có). Vẽ bằng Mermaid
   (classDiagram).

2. Sequence Diagram — vẽ tối thiểu 3 luồng nghiệp vụ quan trọng nhất:
   a. Luồng tạo đơn hàng và gán Shipper (Customer → Order Service → Dispatch Service → Shipper)
   b. Luồng cập nhật vị trí GPS realtime (Shipper App → Tracking Service → Message Queue →
      Customer App)
   c. Luồng đối soát COD cuối ca (Shipper → Payment Service → Admin)
   Vẽ bằng Mermaid (sequenceDiagram), thể hiện rõ thứ tự message và actor/service tham gia.

3. State Diagram — mô tả vòng đời trạng thái của thực thể "Order", từ khi khởi tạo (pending)
   đến khi kết thúc (delivered/failed/cancelled), thể hiện rõ điều kiện chuyển trạng thái
   (transition condition) giữa các state. Vẽ bằng Mermaid (stateDiagram-v2).

Yêu cầu chung:
- Mỗi sơ đồ đặt trong đúng section tương ứng của tài liệu SRS (Class Diagram vào phần Data/
  Design Model, Sequence vào phần Functional Requirements của module liên quan, State Diagram
  vào phần đặc tả module Order Management).
- Đảm bảo nhất quán tên thực thể/actor với các sơ đồ Use Case và ERD đã có trước đó, không
  đặt tên khác đi.
- Sau mỗi sơ đồ, viết 2-3 câu giải thích ngắn gọn ý nghĩa nghiệp vụ của sơ đồ đó.
```