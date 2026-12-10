# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Không dùng mô hình AI phân tích khuôn mặt, giọng nói hay dữ liệu sinh trắc từ bản ghi âm tổng đài hoặc camera cabin để suy luận cảm xúc, mức bực bội hay thái độ của tài xế và nhân viên nhằm xếp ưu tiên cuốc, thưởng hoặc kỷ luật (ngoại lệ duy nhất là phát hiện buồn ngủ, mất tập trung vì an toàn đã được Ủy ban Quản trị AI duyệt riêng).
- Vì sao: Suy luận cảm xúc tại nơi làm việc bị cấm theo EU AI Act Điều 5(1)(f) khi mở rộng sang Ba Lan, thiếu độ tin cậy khoa học trước tiếng ồn giao thông và giọng vùng miền, đồng thời trực tiếp tạo phân biệt đối xử lên thu nhập tài xế.
- Kiểm bằng cách: Phòng Rủi ro AI sàng lọc ở phiếu tiếp nhận (EV-HS) trước khi xây hoặc mua; Nhóm Kiểm định mô hình rà soát danh sách biến và đầu ra khi kiểm định (EV-KD); Kiểm toán nội bộ đối chiếu nhật ký kết nối API nhà cung cấp với sổ đăng ký AI hằng năm.

## Cấm 2

- Không được: Không đưa dân tộc, tôn giáo, quốc tịch hoặc các biến thay thế cho chúng (như quê quán, họ, nơi sinh trên CCCD) vào đặc trưng huấn luyện hay quyết định của mọi mô hình về tài xế và khách hàng như DriverFast, SafeScore, BonusFit hay PayLater.
- Vì sao: Ngăn tái diễn phân biệt đối xử hệ thống như vụ trợ cấp chăm sóc trẻ ở Hà Lan (bị phạt 2,75 triệu EUR), đi xa hơn sàn luật để giữ thuộc tính nhạy cảm tách riêng chỉ phục vụ kiểm định công bằng (EV-CB) theo quy tắc Ngày 7.
- Kiểm bằng cách: Nhóm Kiểm định mô hình kiểm tra danh sách biến trong Datasheet (EV-DS), Model Card (EV-MC) và mã nguồn tiền xử lý trước khi ký báo cáo kiểm định độc lập (EV-KD), và kiểm tra lại mỗi khi nâng cấp phiên bản mô hình.

## Cấm 3

- Không được: Không dùng điểm của hệ thống AI (như SafeScore, FaceCheck, DriverFast) để tự động khóa tài khoản tài xế, tự động từ chối hồ sơ khi chưa có người xem lại trong 24 giờ, và không thu thập dữ liệu mạng xã hội hay danh bạ ngoài nền tảng CaseCo để chấm điểm quyết định quyền làm việc hay dùng dịch vụ.
- Vì sao: Quyết định tự động hoàn toàn không có con người xem lại gây thiệt hại sinh kế khó đảo ngược khi mô hình sai, còn chấm điểm xã hội từ hành vi ngoài nền tảng vi phạm mục đích thu thập dữ liệu (Luật 91/2025 Điều 3) và bị cấm theo EU AI Act Điều 5(1)(c).
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra phiếu tiếp nhận (EV-HS) và tài liệu thiết kế giám sát của con người (EV-CN) trước khi trình phê duyệt; Kiểm toán nội bộ rà soát mẫu nhật ký khóa tài khoản, thời gian xử lý khiếu nại 24 giờ và danh sách nguồn dữ liệu trên production hằng quý.
