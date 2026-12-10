# TEAM · Track 5 · Day 09

- **Tên nhóm:** Bananas
- **Lớp:** K5 · L3A
- **Nhóm đọc chéo sổ đăng ký AI của chúng tôi:** Chưa được phân

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 9 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | dpduc313 | Đậu Phúc Đức | 2A202603580 | Nhóm trưởng, fork và quản lý repo `Bananas`; Chu trình 2 (`ngay-09/cam-su-dung.md`); Lab 9 Phần A Bước 1–4 (`ngay-09/tiep-nhan.csv`, xuất `ket-qua/so-dang-ky-lab.md`); Lab 9 Phần B Câu 1–2 (`kt1_dong_thuan.py`, `kt2_hang_doi.py`) |
| 2 | thangdktd | Nguyễn Hồng Thắng | 2A202603829 | Chu trình 1 (`ngay-09/ba-tuyen.csv`, đã hoàn thiện và đẩy `a680e91`); Capstone sổ đăng ký AI và bản phác thảo chính sách AI (`capstone/khung-ai/so-dang-ky-ai.csv`, `capstone/khung-ai/chinh-sach-ai.md`, chạy `kiem_so_dang_ky.py`); Lab 9 Phần B Câu 3 (`kt3_thach_thuc.py`) |
| 3 | VOX304 | Võ Công Minh | 2A202603520 | Capstone đánh giá tác động Checkpoint 2 cho `A08` SafeScore (`capstone/khung-ai/danh-gia-tac-dong.md`) và mục "Bộ máy quản trị AI" cùng các mục chép lại trong `capstone/van-hanh/charter-v0.md`; Lab 9 Phần B Câu 4 (`kt4_so_dang_ky.py`) |
| 4 | vinhnk2753-blip | Nguyễn Khánh Vinh | 2A202603390 | Chu trình 3 (`ngay-09/hoi-dong.md`); Lab 9 Phần A Bước 5–6 (`ngay-09/danh-gia-tac-dong.md` cho BonusFit, `ngay-09/lab-9.md`); Lab 9 Phần B Câu 5 Governance theatre và tổng hợp `ngay-09/lab-9-kiem-toan/tra-loi.md`; chạy `labkit` và `labkit --capstone` |

## Vai trong ba chu trình và Lab 9

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to phiếu, hồ sơ, đối chiếu quy tắc phân cấp, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-09/lab-9.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba tuyến | @thangdktd | @dpduc313 | @VOX304 |
| Chu trình 2 · Chính sách và tiếp nhận | @dpduc313 | @VOX304 | @thangdktd |
| Chu trình 3 · Ủy ban quyết định | @vinhnk2753-blip | @thangdktd | @dpduc313 |
| Lab 9 | @dpduc313, @vinhnk2753-blip | @VOX304, @thangdktd | @vinhnk2753-blip, @thangdktd |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @dpduc313

- Việc đã làm: Fork và dựng repo nhóm `Bananas`, viết ba sử dụng bị cấm kiểm được (`ngay-09/cam-su-dung.md`), chạy quy trình tiếp nhận và phân cấp 4 đề xuất `T1–T4` (`ngay-09/tiep-nhan.csv`, xuất `ket-qua/so-dang-ky-lab.md`), đồng thời chạy kiểm toán đồng thuận phân cấp và mô phỏng hàng chờ Ủy ban (`kt1`, `kt2`).
- Điều học được: Đưa mọi hồ sơ qua một cửa Ủy ban làm quá SLA tới 96,67% và tồn 48 hồ sơ cuối năm dù tăng sức chứa vì chu kỳ họp 30 ngày không thể kịp SLA 7 ngày của cấp 1; phân tầng phê duyệt và làm rõ câu chữ quy tắc `R3b`, `R2a`, `R2b` mới giúp bộ máy chạy thật.

### @thangdktd

- Việc đã làm: Đặt 7 vai vào mô hình Ba tuyến và cơ chế báo cáo độc lập (`ngay-09/ba-tuyen.csv`), hoàn thiện sổ đăng ký 7 hệ thống AI (`capstone/khung-ai/so-dang-ky-ai.csv`, chuyển chủ sở hữu `A05` về tuyến 1 `Giám đốc Vận hành`), phác thảo Chính sách AI 9 mục (`capstone/khung-ai/chinh-sach-ai.md`) và chạy kiểm toán thách thức thực chất (`kt3`).
- Điều học được: Nhóm Kiểm định mô hình ở tuyến 2 phải báo cáo Giám đốc Rủi ro thay vì CTO để giữ độc lập, chủ hệ thống phải thuộc tuyến 1 nghiệp vụ và không thể tự chấp nhận rủi ro mức Cao thay Ủy ban Quản trị AI.

### @VOX304

- Việc đã làm: Hoàn thiện bản đánh giá tác động Checkpoint 2 cho `A08` SafeScore kế thừa DPIA Ngày 6 (`capstone/khung-ai/danh-gia-tac-dong.md`), cập nhật mục "Bộ máy quản trị AI" cùng các mục Ngày 2–8 trong `capstone/van-hanh/charter-v0.md`, và chạy đối chiếu sổ đăng ký với production (`kt4`).
- Điều học được: Sổ đăng ký AI phải là tài liệu sống được đối chiếu định kỳ với nhật ký triển khai production; nếu bỏ qua đối chiếu thì phần sổ còn đúng tụt xuống 33,33% với 2 hệ thống chạy ngoài sổ (`A14`, `A15`) và nhiều hệ thống lệch phiên bản, đổi mục đích chưa thẩm định lại.

### @vinhnk2753-blip

- Việc đã làm: Đóng vai Ủy ban soạn quyết định trả lại hồ sơ DriverFast v2 (`ngay-09/hoi-dong.md`), viết đánh giá tác động cho `T1 BonusFit` (`ngay-09/danh-gia-tac-dong.md`), hoàn thiện `ngay-09/lab-9.md`, đối chiếu dữ liệu `kt1–kt4` để bắt 9 đoạn lỗi governance theatre trong báo cáo thường niên (`ngay-09/lab-9-kiem-toan/tra-loi.md`) và chạy kiểm tra `python -m labkit --capstone` đạt 0 lỗi.
- Điều học được: Báo cáo kiểm định do chính nhóm phát triển tự viết không bảo đảm tính độc lập, và kiểm toán dựa trên số liệu thực (`kt1–kt4`) giúp bóc tách ngay sự khác biệt giữa "thách thức thực chất" với "đóng dấu" và "governance theatre" đẹp trên giấy.
