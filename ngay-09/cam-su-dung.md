# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: dùng điểm của DriverFast (hay bất kỳ mô hình chấm hồ sơ nào) để tự động từ chối hồ sơ ứng tuyển tài xế khi chưa có nhân viên tuyển dụng xem lại và ký quyết định cuối.
- Vì sao: quyết định từ chối chạm tới việc làm và thu nhập của ứng viên (R3b, EU AI Act Phụ lục III điểm 4(a)); nếu mô hình sai, ứng viên không biết và không có ai để khiếu nại, như vụ trợ cấp chăm sóc trẻ ở Hà Lan.
- Kiểm bằng cách: ở phiếu tiếp nhận, Phòng Rủi ro AI xem trường "Ai dùng kết quả, dùng thế nào" có ghi người quyết định cuối không; khi kiểm toán, đối chiếu nhật ký quyết định của DriverFast: mỗi hồ sơ bị từ chối phải có mã nhân viên tuyển dụng đã duyệt.

## Cấm 2

- Không được: đưa ảnh khuôn mặt, vector khuôn mặt của tài xế thu từ FaceCheck vào bất kỳ mô hình hay công cụ AI nào khác ngoài việc xác thực tài xế trước ca, kể cả để thử nghiệm hay để nhà cung cấp huấn luyện lại mô hình.
- Vì sao: đây là dữ liệu sinh trắc, chỉ được thu cho một mục đích là xác thực; dùng lại cho mục đích khác (chấm thái độ, nhận dạng ngoài ca) vượt phạm vi tài xế đã đồng ý và có thể chạm vào CM1, CM4.
- Kiểm bằng cách: ở phiếu tiếp nhận, mọi đề xuất có cột sinh trắc là Có phải ghi rõ nguồn ảnh; khi kiểm định, xem danh sách biến và nguồn dữ liệu huấn luyện; khi kiểm toán, rà nhật ký truy cập kho ảnh FaceCheck và hợp đồng với nhà cung cấp.

## Cấm 3

- Không được: dùng giờ trực tuyến, số giờ lái liên tục hay dấu hiệu mệt mỏi của từng tài xế làm biến để đặt mục tiêu số chuyến hoặc mức thưởng (BonusFit, SafeScore) theo cách khiến tài xế phải lái quá giờ lái an toàn mới đạt thưởng.
- Vì sao: thưởng cá nhân hóa dựa trên mức "nhạy với tiền" có thể đẩy tài xế lái khi đã mệt mà họ không nhận ra, gây nguy hiểm cho chính tài xế và hành khách; đây là dạng thao túng CM5 gắn với hệ thống thưởng của CaseCo.
- Kiểm bằng cách: ở bước kiểm định, Nhóm Kiểm định đối chiếu danh sách biến của mô hình thưởng và kiểm tra mục tiêu đề xuất không vượt trần số chuyến tính theo giờ lái an toàn; sau khi chạy, báo cáo giám sát theo dõi tỷ lệ tài xế lái quá giờ trong tuần có mục tiêu cá nhân.
