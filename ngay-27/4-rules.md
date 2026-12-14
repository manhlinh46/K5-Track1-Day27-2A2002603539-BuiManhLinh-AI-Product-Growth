# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Ngưỡng trong vế NẾU lấy nguyên từ `3-thresholds.md` (đã commit). Phản xạ sai hay gặp của B2C là **đổ thêm quảng cáo**; ở Keeply còn thêm hai phản xạ nữa: **mở rộng gói miễn phí** và **tăng giá cho tất cả**.

## Luật 1 · L2 ⏹
- NẾU: L2 (giữ chân tuần 4 của người trả tiền mới) < 50%
- TRONG: 2 đợt tuần liên tiếp
- VÀ: mỗi đợt ≥ 100 người (dưới mức này một vài người bỏ đã làm số dao động hơn 5 điểm %)
- THÌ: Đóng băng ngân sách quảng cáo ở mức tuần trước (dừng mọi chiến dịch mới, không tăng ngân sách) từ sáng thứ Hai, và PM gọi cho 15 người của đợt mới nhất đã ngừng ghi biên bản ở tuần 4 để hỏi vì sao bỏ, xong trong 5 ngày làm việc.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù số người trả tiền mới bằng số lượng; không giảm giá gói 99.000đ để "giữ chân" khi chưa biết lý do họ bỏ.

## Luật 2 · L3
- NẾU: L3 (tỷ lệ người trả tiền dùng nặng) > 11,6%
- TRONG: 2 lần chốt sáng thứ Hai liên tiếp
- VÀ: ≥ 300 người đang trả tiền (ít hơn thì vài tài khoản dùng nặng đã làm lệch tỷ lệ)
- THÌ: Giới hạn gói 99.000đ ở hạn mức dùng tương đương 60.000đ chi phí AI mỗi 28 ngày (quy ra giờ ghi) cho người đăng ký mới từ thứ Hai, tách gói dùng nặng giá cao hơn cho người vượt hạn mức, và gửi thông báo trước 14 ngày cho người đang trả tiền.
- KHÔNG THÌ: Không tăng giá cho toàn bộ người trả tiền (phạt 90% người dùng nhẹ đang có lãi); không hạ chất lượng biên bản của mọi người để bù chi phí cho nhóm 10%.

## Luật 3 · O1 ⏹
- NẾU: O1 (chuyển đổi miễn phí → trả tiền trong 30 ngày) < 5,4%
- TRONG: 2 đợt tuần liên tiếp, đọc ở ngày 30 của mỗi đợt
- VÀ: mỗi đợt ≥ 2.000 đăng ký mới (ở mức 5%, sai số chuẩn ≈ √(0,05 × 0,95 ÷ 2.000) ≈ 0,5 điểm %)
- THÌ: Dừng các chiến dịch quảng cáo tối ưu theo lượt cài, lượt đăng ký; chỉ giữ chiến dịch tối ưu theo người trả tiền; giới hạn gói miễn phí từ 3 xuống 2 cuộc họp/tháng cho tài khoản đăng ký mới.
- KHÔNG THÌ: Không mở rộng gói miễn phí (thêm cuộc họp, kéo dài dùng thử) để kéo người dùng, vì mỗi tài khoản miễn phí tốn 2.500đ chi phí AI; không đổ thêm quảng cáo để bù số người trả tiền bằng số đăng ký.

## Luật 4 · O2 ⏹
- NẾU: O2 (CAC quảng cáo mỗi người trả tiền) > 426.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần ≥ 50 người trả tiền mới gắn với quảng cáo
- THÌ: Tạm dừng 2 nhóm quảng cáo có CAC cao nhất, không chuyển phần ngân sách đó sang kênh khác, cho tới khi CAC 2 tuần quay về ≤ 420.000đ.
- KHÔNG THÌ: Không tăng ngân sách với lý do "lên quy mô thì CAC sẽ giảm"; không đổi cách đếm (cộng người trả tiền tự nhiên vào mẫu số) để CAC trông thấp hơn.

## Luật 5 · O3 ⏹
- NẾU: O3 (chi phí AI mỗi người trả tiền, cuộn 28 ngày) > 29.000đ
- TRONG: 2 lần đo tuần liên tiếp
- THÌ: Đóng băng phát hành tính năng AI mới làm tăng token cho tới khi O3 ≤ 28.000đ, và chạy thử 1 tuần trên 10% người dùng việc chuyển bước tóm tắt cho cuộc họp > 60 phút sang mô hình rẻ hơn.
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho người đang trả tiền để bù chi phí AI; không chặn người dùng nặng mà không báo trước.

## Guardrail

- Khi đẩy O1 (chuyển đổi) hoặc L2 (giữ chân) lên bằng tính năng hay ưu đãi mới, O3 (chi phí AI mỗi người trả tiền) không được vượt 29.000đ và L3 (tỷ lệ dùng nặng) không được vượt 11,6%; vượt thì thay đổi đó không tính là thắng.
- Khi cắt chi phí AI (Luật 2, Luật 5), L2 của 2 đợt sau thay đổi không được giảm quá 3 điểm % so với trung bình 2 đợt trước thay đổi; giảm hơn thì quay lại cấu hình cũ.
