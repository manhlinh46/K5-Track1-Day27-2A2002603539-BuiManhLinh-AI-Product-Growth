# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

Bài đã chọn: **A · Keeply**, app AI nghe cuộc họp và viết biên bản cho cá nhân.

## Ba câu hỏi

- Ai trả tiền: Chính người dùng cá nhân, tự bấm thanh toán gói tháng 99.000đ trong app. Không có doanh nghiệp hay đối tác nào trả thay hay chia doanh thu.
- Ai dùng: Cũng là người đó: họ tự cài app, tự bật ghi âm cuộc họp và tự đọc biên bản. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian. Keeply chạm người dùng trực tiếp qua app của mình: tài khoản, dữ liệu dùng (cuộc họp, biên bản), email/thông báo đẩy và thương hiệu Keeply đều nằm trong tay Keeply.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính người dùng cá nhân (gói 99.000đ/tháng tự thanh toán), người mở app hằng tuần cũng là người đó, và chúng tôi chạm họ trực tiếp qua app, tài khoản và thông báo của mình, không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ chỉ số B2C theo slide "Bộ chỉ số B2C" của deck Day 27 (6 dòng đầu, chép đúng slide; ★ = đèn bật trước của mô hình), cộng các chỉ số Keeply cần thêm (đánh dấu "bổ sung"). Đóng vai người vận hành Keeply, hỏi "số này nằm ở hệ thống nào". Chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| ★ Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa (deck · SỚM) | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện có cuộc họp đã xử lý theo user id; cần dựng bảng đường giữ chân theo đợt tuần (đợt đăng ký và đợt người trả tiền). Muốn trả lời "ngừng rơi từ D30 hay tới D60 vẫn rơi" phải chờ đợt đủ 60 ngày. Trên dashboard: L2 |
| % người mới làm được một việc có ích ngay ngày đầu (deck · SỚM) | Chưa đo được, làm được trong 2 tuần | "Việc có ích" của Keeply = một biên bản thật được tạo và được mở. Cần gắn sự kiện `transcript_created`, `transcript_opened` kèm độ dài bản ghi; mốc là TỰ ĐO. Trên dashboard: L1 (cửa sổ 7 ngày) |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người (deck · SỚM) | Đo được hôm nay | Khối 1: 85.000 ÷ 99.000 ≈ 0,86. Đo hằng tuần theo từng người thì chưa có: cần gắn user id vào log gọi API AI. Trên dashboard: L3 (tỷ lệ người vượt mốc 60.000đ ≈ 0,61 doanh thu) |
| % người dùng thử chuyển sang trả tiền (deck · VẬN HÀNH) | Đo được hôm nay | Bảng đăng ký tài khoản (CSDL app) ghép với giao dịch ở cổng thanh toán (App Store / Google Play / cổng thẻ). Trên dashboard: O1 |
| Sau 12 tháng còn bao nhiêu người trả tiền (deck · VẬN HÀNH) | Chưa biết cách đo | App chưa có đợt người trả tiền nào đủ 12 tháng; chỉ suy ngược được từ churn tháng (G1), mà suy như vậy giả định churn không đổi theo tuổi khách |
| LTV / CAC · thời gian hoàn vốn (deck · KẾT QUẢ) | Đo được hôm nay | Hoàn vốn tính từ Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,92 tháng (G2). LTV chỉ ước được bằng lãi gộp ÷ churn (G1), chưa có vòng đời khách thật |
| Bổ sung · Tỷ lệ rời bỏ tháng (churn) của người trả tiền | Đo được hôm nay | Cổng thanh toán: báo cáo gia hạn / huỷ gói tháng. Trên dashboard: G1 |
| Bổ sung · CAC (quảng cáo) mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ. Hằng tuần: chi tiêu nền tảng quảng cáo ÷ người trả tiền mới gắn với quảng cáo (attribution). Trên dashboard: O2 |
| Bổ sung · Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/tháng; hằng tháng: hoá đơn nhà cung cấp nhận giọng nói + mô hình ngôn ngữ ÷ số người trả tiền. Trên dashboard: O3 |
| Bổ sung · Chi phí AI của người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/tháng mỗi người; tách từ hoá đơn nhà cung cấp theo loại tài khoản |
| Bổ sung · Nhịp dùng tự nhiên (bao lâu khách tự cần ghi một cuộc họp) | Chưa biết cách đo | App chỉ thấy cuộc họp người dùng chủ động ghi, không thấy cuộc họp họ bỏ qua; muốn biết phải hỏi trực tiếp hoặc xin quyền đọc lịch, chưa có |
