# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5) chạy trong VS Code, có quyền đọc và sửa các file của repo. Phần lớn bản nháp do AI soạn; tôi đọc lại, kiểm số và quyết định giữ hay sửa.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply, chốt B2C | AI đề xuất, tôi duyệt | Đối chiếu ba câu hỏi ở docs/03: người trả tiền và người dùng là một, không có trung gian. Không chọn D vì repo không có file Day 24 |
| Bảng bộ chỉ số B2C (Trạm 1) | AI soạn khi chưa có slide deck | Đánh dấu thật 3 chỉ số "chưa biết cách đo" (LTV, nhịp dùng tự nhiên, giới thiệu); cần đối chiếu lại với slide "Bộ chỉ số B2C" trong deck Day 27 |
| Chọn 8 chỉ số, viết thẻ đèn | AI soạn, tôi duyệt | Từ chối thêm NPS: không viết được cột `predicts` có chỉ số đích và độ trễ. Từ chối thêm giữ chân D1: trùng ý với L1 và nhiễu theo ngày trong tuần |
| Suy 7 ngưỡng TỰ TÍNH (L2, L3, O1, O2, O3, G1, G2) | AI tính, chạy lại từng phép bằng Python | Bắt lỗi hay gặp: LTV phải tính trên lãi gộp 71.000đ, không phải doanh thu 99.000đ (tính trên doanh thu ra trần churn ≈ 7,9% thay vì 5,6%). Kiểm L3: 21.667 + 63.333 × 0,1 = 28.000 khớp Khối 1 |
| Ngưỡng O1 (chuyển đổi) | AI | Phương án đầu neo O1 vào mục tiêu hoàn vốn 6 tháng (tính chi phí gói miễn phí vào CAC), ra p ≥ 29,4%: loại bỏ vì phi thực tế với freemium, chuyển sang neo vào LTV/CAC ≥ 3 với đệm 10% CAC |
| Tìm benchmark NGÀNH (RevenueCat) | AI tra web | Không thấy số công khai khớp định nghĩa chỉ số của Keeply (bản đầy đủ phải đăng nhập): từ chối gắn nhãn NGÀNH, không bịa số; dùng TỰ TÍNH và TỰ ĐO |
| Commit ngưỡng trước khi mở Khối 2 | AI thực hiện | `git log`: commit ngưỡng 1ae3bae có trước commit tô màu; `kiem_nop_bai.py` mục "Thứ tự commit" in ✓ |
| Viết 5 luật, guardrail, 3 cổng | AI soạn sau khi ngưỡng đã khoá | Vế NẾU dùng nguyên ngưỡng đã commit, không sửa ngưỡng nào sau khi thấy Khối 2; vế THÌ không dùng "xem xét / theo dõi thêm" |
| Tô màu L2 bằng số tạm | AI đề xuất, tôi duyệt | Khối 2 chỉ có giữ chân theo đợt đăng ký, chưa tách người trả tiền: ghi rõ là số tạm, đưa định nghĩa đúng vào mục "Chưa đo được" và cổng ngày 30 |
| Chọn luật chạy đầu tiên | AI đề xuất, tôi duyệt | Luật 3 (O1 5,1% < 5,4%) bị loại vì Khối 2 chỉ có số gộp cả tháng, chưa đủ vế TRONG "2 đợt tuần liên tiếp" |
| Đối chiếu với slide "Bộ chỉ số B2C" (tôi đưa slide sau khi đã commit ngưỡng và tô màu) | Tôi cung cấp slide, AI chép bảng Trạm 1 và viết phần đối chiếu | Không sửa ngưỡng hay màu đã commit: thêm mục "Đối chiếu với benchmark" ở cuối 3-thresholds.md, có ghi rõ là thêm sau commit 1ae3bae. Từ chối thay O1 bằng mức NGÀNH (< 5% đỏ) vì ngành không tính chi phí AI gói miễn phí. Tính lại: 0,944^12 ≈ 50%; 1 − 0,3^(1/12) ≈ 9,5%; 85.000 ÷ 99.000 ≈ 0,86 |
