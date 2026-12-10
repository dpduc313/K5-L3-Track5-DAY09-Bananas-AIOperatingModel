# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: Bananas

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Cần sửa ba điểm: (1) Sửa `R3b` để định nghĩa rõ "hỗ trợ quyết định về việc làm, thu nhập" bao gồm cả tác động gián tiếp qua cơ chế ưu tiên nhận cuốc (`P05 XepCa`, `P_i = 0.32`) hay đẩy hồ sơ xuống cuối hàng chờ duyệt (`P19 GiayPhep`, `P_i = 0.47`), kèm ví dụ ranh giới cụ thể; (2) Sửa `R2a` và `R2b` (xử lý cặp hay nhầm nhất `CAP_2–CAP_1` với 171 cặp lệch ở `P11`, `P14`, `P16`, `P18`) bằng cách liệt kê rõ dữ liệu cá nhân gián tiếp như biển số xe, tên trong biên bản họp, lịch sử tip đều kích hoạt `R2a`, và nội dung AI tạo hiển thị cho khách như ảnh quảng cáo luôn kích hoạt `R2b` kể cả khi không dùng dữ liệu cá nhân; (3) Tách ngoại lệ an toàn của `CM1` (phát hiện buồn ngủ `P07 BuonNgu`, không chấm điểm) thành tiêu chí kiểm riêng rõ ràng để tránh nhầm giữa `CAM` và `CAP_3`.

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Ủy ban chỉ họp định kỳ 30 ngày một lần trong khi SLA của hồ sơ cấp 1 là 7 ngày (50/120 hồ sơ) và hồ sơ cấm (`CAM`) là 14 ngày (7/120 hồ sơ). Dù tăng sức chứa phiên từ 6 lên 14 hồ sơ/phiên để xóa hết hàng tồn, hồ sơ nộp giữa hai kỳ họp vẫn phải chờ tới ngày họp kế tiếp nên tỷ lệ quá SLA chung bị chặn sàn ở mức 42.50% và không thể xuống dưới 10%; chỉ mô hình phân tầng giao cấp 1, cấp 2 và sàng lọc cấm cho `CHU_HT`/`RR_AI` xử lý trong 2–3 ngày mới đưa tỷ lệ quá SLA về 0.00%.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00, 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Đóng dấu (rubber-stamping) ở nửa cuối năm và thiếu thách thức thực chất theo chuẩn SR 11-7 / SR 26-2. Dựa trên số liệu `kt3`: tỷ lệ duyệt tăng từ 72.00% lên 100.00% (74/74 hồ sơ nửa sau, 0 trả lại) khi thời gian xem xét tụt từ 17.40 xuống 4.05 phút/hồ sơ và số câu hỏi/hồ sơ giảm 10.93 lần (từ 3.28 xuống 0.30); trong 40 phát hiện kiểm định chỉ có 15.00% (6/40) dẫn tới sửa hoặc dừng mô hình; 57.14% phát hiện mức CAO đóng bằng chấp nhận rủi ro (còn 1 phát hiện CAO `F13` chưa xử lý) và xảy ra 11 lần chấp nhận rủi ro sai thẩm quyền (`CHU_HT` 8 lần, `RR_AI` 3 lần cho hệ thống cấp 3).

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn: [2] Sai sự thật về "đầy đủ 100% (9/9)" và "không có hệ thống ngoài tầm kiểm soát" vì `kt4` cho thấy có 2 hệ thống chạy production ngoài sổ (`A14`, `A15`), 6/9 hệ thống trong sổ sai lệch (quá hạn, lệch phiên bản, đổi mục đích) và chỉ 33.33% sổ còn đúng; [4] Đánh tráo dấu hiệu đóng dấu thành cải thiện chất lượng vì tỷ lệ duyệt 100% và 4.05 phút/hồ sơ ở nửa sau đi kèm số câu hỏi giảm 10.93 lần xuống 0.30 câu/hồ sơ (`kt3`); [5] Đếm hoạt động (40 phát hiện) thay cho kết quả thực chất vì chỉ 15.00% dẫn tới đổi mô hình và có 11 lần chấp nhận rủi ro sai thẩm quyền (`kt3`); [6] Sai sự thật và che giấu bản chất vì vẫn còn 1 phát hiện mức CAO chưa xử lý (`F13` trên `A05`) và 57.14% đóng bằng chấp nhận rủi ro (nhiều lần sai thẩm quyền); [7] Gộp tự đánh giá rủi ro (`EV-TDG`) với đánh giá tác động tới con người và xã hội (`EV-AIIA`) và để chủ hệ thống tự điền là lỗi không phù hợp ISO/IEC 42001/42005 và mất sự thách thức của tuyến 2; [8] Chuyển Nhóm Kiểm định mô hình sang báo cáo trực tiếp cho Giám đốc Công nghệ (`CTO` — người quản lý nhóm xây mô hình) phá vỡ hoàn toàn tính độc lập theo mô hình Ba tuyến và SR 11-7 / SR 26-2; [9] Tuyên bố "0 sự cố năm 2026" nhưng kênh tiếp nhận báo cáo sự cố tới Q2/2027 mới triển khai là ngụy biện thiếu dữ liệu đầu vào và vi phạm yêu cầu báo cáo sự cố nghiêm trọng (NĐ 142/2026 Điều 19); [12] Ethics washing điển hình khi lập Hội đồng Đạo đức AI từ tháng 3/2026 để chứng minh cam kết nhưng suốt năm không họp phiên nào và không có quyền vận hành; [13] Sai sự thật về quyền sở hữu tuyến 1 vì theo `so-dang-ky-hien-hanh.csv`, hệ thống cấp 3 `A05` (Phát hiện cuốc xe gian lận) đang do `Trưởng phòng Quản lý rủi ro` (đơn vị tuyến 2 dưới quyền `CRO`) làm chủ sở hữu.
