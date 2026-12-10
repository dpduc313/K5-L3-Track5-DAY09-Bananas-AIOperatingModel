# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: **BonusFit (T1)** là mô hình AI do CaseCo tự xây nhằm dự báo độ nhạy cảm với tiền thưởng của từng tài xế từ lịch sử chuyến, thu nhập tuần, giờ trực tuyến và tỷ lệ nhận cuốc, từ đó tự động ấn định **mục tiêu số chuyến và mức thưởng tuần cá nhân hóa** cho từng người.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng tự động gửi mục tiêu và mức thưởng thẳng vào ứng dụng tài xế vào mỗi sáng thứ Hai; hiện tại **không có con người duyệt trước từng mức cá nhân hóa** trước khi phát hành.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng **42.000 tài xế tại Việt Nam** và **toàn bộ tài xế tại Ba Lan (thị trường EU)** khi mở dịch vụ (dự kiến chạy từ tháng 03/2027); gián tiếp ảnh hưởng tới **hành khách và người tham gia giao thông** nếu mục tiêu thúc ép tài xế chạy quá giờ an toàn.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Dùng lại từ DPIA Ngày 6 và bảng phân loại Ngày 5: luồng dữ liệu tài xế (`lich_su_chuyen`, `thu_nhap_tuan`, `gio_truc_tuyen`, `ty_le_nhan_cuoc`) từ ứng dụng vận hành về kho phân tích nội bộ (chú ý tách khỏi sao lưu ngoài lãnh thổ nếu chưa có hồ sơ Mẫu 09); cơ sở pháp lý `THOA_THUAN` theo Luật 91/2025/QH15 Điều 19 khoản 1 điểm d (đồng thời rà soát tính minh bạch và thông báo rõ cho tài xế theo NĐ 356/2025 Điều 6); các biện pháp mã hóa AES-256, phân quyền RBAC/ABAC, lịch lưu giữ có thời hạn, quyền xem/phản đối trong 15 ngày (NĐ 356 Điều 5) và thông báo vi phạm trong 72 giờ (NĐ 356 Điều 28–29).
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA chỉ kiểm tra tính hợp pháp và an toàn dữ liệu cá nhân, **không trả lời được** liệu việc cá nhân hóa mục tiêu thưởng có (1) vô tình thao túng tài xế lái xe quá giờ an toàn gây tai nạn giao thông (tiệm cận mục cấm `CM5`), (2) tạo bất công về thù lao giữa tài xế có cùng năng suất nhưng khác độ nhạy kinh tế, (3) phân biệt đối xử gián tiếp giữa các nhóm tuổi/giới tính hoặc thị trường VN–Ba Lan (EU AI Act Phụ lục III điểm 4(b)), và (4) tước quyền được giải thích và khiếu nại mức thưởng tự động của người lao động hay không.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---:|---:|---|
| Đặt mục tiêu số chuyến vượt ngưỡng sức chịu đựng cho tài xế nhạy thưởng, thúc đẩy lái quá giờ an toàn dẫn đến mệt mỏi và tai nạn giao thông (nguy cơ trượt sang thao túng CM5) | Tài xế (42.000 VN + Ba Lan), hành khách và người đi đường | 3 | 2 | KHONG |
| Phân biệt đối xử về thu nhập theo độ nhạy kinh tế: tài xế phụ thuộc nguồn thu nền tảng bị giao mục tiêu khó hơn nhưng mức thưởng/chuyến thấp hơn đồng nghiệp cùng công sức | Tài xế toàn thời gian và nhóm tài xế dễ tổn thương về thu nhập | 3 | 3 | MOT_PHAN |
| Thiên lệch mô hình do chênh lệch dữ liệu huấn luyện giữa Việt Nam và Ba Lan hoặc định kiến theo nhóm tuổi/giới tính làm một nhóm tài xế bị giảm thu nhập kéo dài | Tài xế tại Ba Lan và các nhóm nhân khẩu học thiểu số | 2 | 3 | MOT_PHAN |
| Thiếu minh bạch và không có kênh giải thích/khiếu nại khi mục tiêu tăng đột ngột mỗi thứ Hai gây mất niềm tin, căng thẳng tâm lý và khiếu kiện lao động tại EU | Toàn bộ 42.000 tài xế sử dụng app tại Việt Nam và Ba Lan | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- **An toàn tính mạng và sức khỏe:** Nguy cơ tài xế chạy vượt giờ lái an toàn để chạm mốc thưởng tuần (chạm giới hạn đạo đức và cấm thao túng `CM5` / EU AI Act Điều 5).
- **Quyền về thu nhập công bằng và không bị phân biệt đối xử trong việc làm:** Tài xế tại Ba Lan được xem là người lao động theo EU AI Act Phụ lục III điểm 4(b); mô hình phân bổ thù lao khác nhau cho cùng một khối lượng công việc có thể vi phạm nguyên tắc công bằng và quy định lao động nền tảng.
- **Quyền được minh bạch, giải thích và con người xem lại quyết định tự động:** Tài xế bị áp mục tiêu tự động mỗi thứ Hai cần biết tiêu chí chính, có quyền yêu cầu giải thích và khiếu nại khi mức thưởng bất thường.
- **Quyền riêng tư đối với dữ liệu hành vi làm việc:** Dữ liệu giờ trực tuyến, lịch sử chuyến và thu nhập phản ánh thói quen sinh hoạt cần được tối thiểu hóa và không dùng cho mục đích xử phạt ngoài phạm vi thưởng.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Lái quá giờ an toàn gây tai nạn (CM5) | Cài **trần cứng số chuyến và giờ lái tối đa** theo quy định an toàn giao thông trong thuật toán BonusFit; tự động khóa nhận cuốc bắt buộc nghỉ khi chạm ngưỡng giờ lái và cấm gửi thông báo thúc giục khi tài xế đã lái quá 8 giờ/ngày | Giám đốc Vận hành tài xế |
| Chênh lệch thù lao bất công theo độ nhạy kinh tế | Thiết kế **biên độ thưởng tối thiểu và tối đa (band/cap)** cho cùng phân khúc địa bàn, cấm thuật toán hạ đơn giá thưởng xuống dưới sàn chung; kiểm định công bằng (`EV-CB`) và kiểm định độc lập (`EV-KD`) trước phát hành | Giám đốc Vận hành tài xế |
| Thiên lệch giữa VN và Ba Lan hoặc theo nhóm nhân khẩu học | Tách mô hình hoặc hiệu chuẩn riêng trên dữ liệu Ba Lan trước khi bật tại EU; bắt buộc kiểm định phân tầng theo khu vực, giới tính, tuổi (`EV-CB`) và đặt ngưỡng dừng tự động trong kế hoạch giám sát (`EV-GS`) | Giám đốc Vận hành tài xế |
| Thiếu minh bạch và không có kênh khiếu nại | Hiển thị thông báo minh bạch (`EV-MB`) ngay trong app tài xế giải thích các yếu tố tạo mục tiêu thưởng, mở nút khiếu nại có chuyên viên Vận hành xem lại trong 48 giờ (`EV-CN`) và công bố quy chế thưởng rõ ràng trước khi áp dụng | Giám đốc Chăm sóc khách hàng |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Mức rủi ro còn lại ở **mức trung bình (có thể kiểm soát)** đối với bất công thu nhập và minh bạch sau khi áp sàn/trần thưởng và kênh khiếu nại; riêng rủi ro an toàn giao thông vẫn mang mức nghiêm trọng cao nếu trần giờ lái bị lách (ví dụ tài xế chạy song song nhiều app ngoài CaseCo) nên cần giám sát liên tục sau triển khai.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Kiến nghị Ủy ban Quản trị AI **chỉ phê duyệt có điều kiện** và chưa cho chạy tháng 03/2027 nếu chưa hoàn tất đủ 5 điều kiện trước go-live: (1) Tích hợp trần cứng giờ lái/số chuyến an toàn và sàn thưởng tối thiểu được kiểm thử xác nhận không vi phạm `CM5`; (2) Có báo cáo kiểm định độc lập (`EV-KD`) của Nhóm Kiểm định mô hình (tuyến 2) và báo cáo kiểm định công bằng (`EV-CB`) trên cả VN và Ba Lan; (3) Có ý kiến Pháp chế (`EV-PC`) về đầy đủ nghĩa vụ EU AI Act Phụ lục III điểm 4(b) cho Ba Lan và đồng phê duyệt của DPO trên `EV-DPIA`; (4) Chạy thử nghiệm có kiểm soát (pilot 5% tài xế tại VN trước, chưa mở Ba Lan khi chưa có dữ liệu đại diện) kèm kế hoạch giám sát ngưỡng dừng (`EV-GS`); (5) Bật đầy đủ thông báo minh bạch (`EV-MB`) và quy trình con người xem lại khiếu nại trong 48 giờ (`EV-CN`), đồng thời thẩm định lại muộn nhất tháng `2028-03`.
