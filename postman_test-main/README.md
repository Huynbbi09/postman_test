# postman_test
# BÁO CÁO THỰC HÀNH: KIỂM THỬ TỰ ĐỘNG API VỚI POSTMAN
1. Mục đích thực hiện
Nắm vững quy trình thao tác với API thông qua công cụ chuyên dụng Postman. Trọng tâm bài thực hành là phân tích cơ chế phản hồi HTTP, đánh giá dữ liệu JSON và ứng dụng JavaScript để thiết lập các kịch bản kiểm thử tự động, nhằm đảm bảo tính toàn vẹn của dịch vụ.

2. Môi trường triển khai

Công cụ: Postman Desktop (Phiên bản mới nhất).

Endpoint: [https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users) (Dùng để kiểm thử REST API).

3. Quy trình thực hiện và Kết quả minh họa

3.1. Thiết lập Request:
Tiến hành khởi tạo request theo phương thức GET. Để tối ưu hóa quy trình làm việc, toàn bộ cấu hình đã được đóng gói trong một Collection, giúp quản lý cấu trúc tập trung và tăng tính tái sử dụng.
<img width="535" height="39" alt="Ảnh chụp màn hình 2026-06-02 145345" src="https://github.com/user-attachments/assets/83a5e9af-c68e-4edd-865e-7b3f50693920" />

3.2. Đánh giá dữ liệu phản hồi (Response Analysis):
Server phản hồi mã trạng thái 200 OK, xác nhận phiên kết nối ổn định. Dữ liệu trả về (payload) dưới định dạng JSON được phân tích để kiểm tra sự đồng nhất giữa tài liệu yêu cầu và thực tế triển khai.
<img width="960" height="540" alt="Ảnh chụp màn hình 2026-06-02 145320" src="https://github.com/user-attachments/assets/6e90effa-9b3a-49d6-a75d-4f97facaa9ec" />

3.3. Thiết lập Automation Test:
Tại tab Tests, em đã tích hợp các đoạn script JavaScript để kiểm định (assert) trạng thái API. Việc sử dụng các phương thức kiểm tra tự động này thay thế cho việc quan sát thủ công, giúp phát hiện lỗi tức thì khi cấu trúc phản hồi bị thay đổi. Kết quả tại tab Test Results đã trả về thông báo PASS cho toàn bộ các case test.
<img width="531" height="302" alt="Ảnh chụp màn hình 2026-06-02 145500" src="https://github.com/user-attachments/assets/299bb00b-f90f-4975-9135-3056bd01ceb7" />

3.4. Kiểm thử hàng loạt (Collection Runner):
Sử dụng tính năng Collection Runner để thực thi đồng bộ luồng kiểm thử. Kết quả tổng hợp khẳng định toàn bộ các kịch bản đều đạt trạng thái thành công, minh chứng cho sự ổn định của API.
<img width="536" height="428" alt="Ảnh chụp màn hình 2026-06-02 145654" src="https://github.com/user-attachments/assets/957feb02-b20a-428e-80dc-0779ed7cb121" />

4. Đánh giá kết quả
Quá trình thực hành đã giúp củng cố kiến thức về giao thức HTTP và tư duy trong kiểm thử phần mềm. Việc nắm vững cách viết assert bằng JavaScript trong Postman không chỉ giúp tối ưu hóa công việc hiện tại mà còn tạo nền tảng tư duy cốt lõi cho các môn học liên quan đến Kiểm thử tự động (Automation Testing) sau này.
