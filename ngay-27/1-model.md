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

Bộ chỉ số B2C (theo slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27). Đóng vai người vận hành Keeply, hỏi "số này nằm ở hệ thống nào". Chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt (activation): làm xong biên bản thật đầu tiên | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `transcript_created` và `transcript_opened` kèm user id và độ dài bản ghi vào bảng sự kiện của app; rồi chờ 2 nhóm tuần đăng ký |
| Giữ chân theo nhóm (D7 / tuần 4 / D30) | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện có cuộc họp đã xử lý nhưng chưa ghép với ngày thanh toán đầu; cần nối bảng sự kiện với cổng thanh toán theo user id để dựng bảng nhóm |
| Chuyển đổi miễn phí → trả tiền | Đo được hôm nay | Bảng đăng ký tài khoản (CSDL app) ghép với giao dịch ở cổng thanh toán (App Store / Google Play / cổng thẻ) |
| Tỷ lệ rời bỏ tháng (churn) của người trả tiền | Đo được hôm nay | Cổng thanh toán: báo cáo gia hạn / huỷ gói tháng |
| Doanh thu định kỳ tháng (MRR) / ARPU | Đo được hôm nay | Cổng thanh toán; giá 99.000đ/tháng ở Khối 1 |
| CAC (quảng cáo) mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ. Hằng tuần: báo cáo chi tiêu của nền tảng quảng cáo ÷ người trả tiền mới gắn với quảng cáo (attribution) |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ Khối 1: 420.000 ÷ (99.000 − 28.000) ≈ 5,92 tháng |
| LTV | Chưa biết cách đo | Chỉ ước được bằng lãi gộp ÷ churn; app chưa đủ tuổi để có một vòng đời khách thật, và chưa biết churn của nhóm cũ có phẳng xuống hay không |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/tháng; hằng tháng: hoá đơn nhà cung cấp nhận giọng nói + mô hình ngôn ngữ ÷ số người trả tiền |
| Chi phí AI theo từng người, nhóm dùng nặng (10% nặng nhất) | Chưa đo được, làm được trong 2 tuần | Khối 1 có số trung bình 85.000đ nhưng hằng ngày chưa có: cần gắn user id vào mọi log gọi API AI để cộng chi phí theo người |
| Chi phí AI của người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/tháng mỗi người; tách từ hoá đơn nhà cung cấp theo loại tài khoản |
| Lãi gộp | Đo được hôm nay | Doanh thu (cổng thanh toán) − chi phí AI (hoá đơn nhà cung cấp); phí cửa hàng ứng dụng chưa có trong Khối 1 |
| Nhịp dùng tự nhiên (bao lâu khách tự cần ghi một cuộc họp) | Chưa biết cách đo | App chỉ thấy cuộc họp người dùng chủ động ghi, không thấy những cuộc họp họ bỏ qua; muốn biết cần hỏi trực tiếp hoặc xin quyền đọc lịch, chưa có |
| Giới thiệu / lan truyền (người được mời đăng ký) | Chưa biết cách đo | Chưa có link mời hay mã giới thiệu; biên bản chia sẻ ra ngoài không mang dấu vết người gửi |

Ghi chú trung thực: bảng trên là bộ B2C tôi dựng theo hiểu biết về slide; cần đối chiếu lại slide trong deck Day 27 và bổ sung chỉ số nào còn thiếu.
