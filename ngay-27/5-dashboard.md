# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Giữ chân tuần 4 của người trả tiền mới · hiện 25% ở đợt 3 (đợt 1 40%, đợt 2 37%; số tạm từ đợt đăng ký) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt 7 ngày | Chưa có mốc. Khối 2 chỉ có "ghi xong biên bản ngày đầu" 4.080 ÷ 12.000 = 34%: không phải cửa sổ 7 ngày, không biết có mở biên bản; ghi lại làm dữ liệu cho mốc | chưa có mốc | TỰ ĐO | O1 | XÁM |
| BÁO SỚM | L2 | Giữ chân tuần 4 của người trả tiền mới | Số tạm từ đợt đăng ký, tuần thứ 4 (W3, ngày 22–28): đợt 1 40% · đợt 2 37% · đợt 3 25%; đọc cột W4 thì 37 · 34 · 20%. Cả 3 đợt < 50% | ≥ 67% / 50–67% / < 50% | TỰ TÍNH | G1 | ĐỎ |
| BÁO SỚM | L3 | Tỷ lệ người trả tiền dùng nặng | Khối 2 không có chi phí AI theo người | ≤ 10% / 10–11,6% / > 11,6% | TỰ TÍNH | O3, G2 | XÁM |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền 30 ngày | 610 ÷ 12.000 ≈ 5,1% (Khối 2: dùng thử → trả tiền 5,1%) < 5,4%. Chi phí gói miễn phí mỗi người trả tiền ≈ 0,949 ÷ 0,051 × 2.500 ≈ 46.500đ > 44.052đ | ≥ 5,6% / 5,4–5,6% / < 5,4% | TỰ TÍNH | O2 | ĐỎ |
| VẬN HÀNH | O2 | CAC quảng cáo mỗi người trả tiền | Khối 2 không có chi tiêu quảng cáo | ≤ 420.000đ / 420.001–426.000đ / > 426.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI mỗi người trả tiền | Khối 2 không có hoá đơn AI | ≤ 28.000đ / 28.001–29.000đ / > 29.000đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ tháng | Tháng đầu chưa có "người trả tiền đầu tháng" để làm mẫu số | ≤ 5,1% / 5,1–5,6% / > 5,6% | TỰ TÍNH | (kết quả) | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | Cần O2 và O3 của tháng | ≤ 5,45 / 5,45–6 / > 6 tháng | TỰ TÍNH | (kết quả) | XÁM |

Đọc thêm từ Khối 2: 9.000 người dùng miễn phí × 2.500đ = 22.500.000đ chi phí AI/tháng, so với lãi gộp ước của 610 người trả tiền = 610 × 71.000 = 43.310.000đ: gói miễn phí đang ăn ≈ 52% lãi gộp. Đợt 3 (sau chiến dịch quảng cáo lớn) không phẳng: W5 16% → W6 13% vẫn rơi, trong khi đợt 1, 2 đã phẳng ở 35% và 32%.

Đọc thêm theo tiêu chí của deck (chỉ để đối chiếu, màu vẫn theo ngưỡng đã commit): ★ "sau 30 ngày đã ngừng rơi chưa": đợt 1 (36 → 35 → 35%) và đợt 2 (33 → 32 → 32%) phẳng từ khoảng W5, đạt "ngừng rơi từ D30"; đợt 3 vẫn rơi ở W6 (≈ D42), chưa đủ D60 để kết luận nhưng đang đi về phía "tới D60 vẫn rơi". Chuyển đổi 5,1% là VÀNG theo NGÀNH RevenueCat 03/2026 (5–8,5%) nhưng ĐỎ theo ngưỡng TỰ TÍNH của tôi (< 5,4%), vì ngành không tính 2.500đ chi phí AI cho mỗi tài khoản miễn phí. Việc có ích ngày đầu 34% cao hơn mốc ví dụ 30% của deck, nhưng L1 của tôi đo cửa sổ 7 ngày nên vẫn XÁM.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 < 50% TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 100 người THÌ đóng băng ngân sách quảng cáo ở mức tuần trước, gọi cho 15 người bỏ ở tuần 4 KHÔNG THÌ cấm đổ thêm quảng cáo, cấm giảm giá để giữ chân.
2. NẾU L3 > 11,6% TRONG 2 lần chốt thứ Hai liên tiếp VÀ ≥ 300 người trả tiền THÌ giới hạn gói 99.000đ ở hạn mức 60.000đ chi phí AI/28 ngày, tách gói dùng nặng KHÔNG THÌ cấm tăng giá cho toàn bộ người trả tiền.
3. ⏹ NẾU O1 < 5,4% TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 2.000 đăng ký THÌ dừng chiến dịch tối ưu theo lượt cài, giới hạn gói miễn phí còn 2 cuộc họp/tháng KHÔNG THÌ cấm mở rộng gói miễn phí.
4. ⏹ NẾU O2 > 426.000đ TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 50 người trả tiền mới THÌ tạm dừng 2 nhóm quảng cáo CAC cao nhất KHÔNG THÌ cấm tăng ngân sách "để lên quy mô", cấm đổi cách đếm CAC.
5. ⏹ NẾU O3 > 29.000đ TRONG 2 lần đo tuần liên tiếp THÌ đóng băng tính năng AI mới tốn token, thử mô hình rẻ hơn cho cuộc họp > 60 phút KHÔNG THÌ cấm tăng giá gói 99.000đ cho người đang trả tiền.

- GUARDRAIL: Khi đẩy O1 hoặc L2 bằng tính năng/ưu đãi mới, O3 không vượt 29.000đ và L3 không vượt 11,6%; khi cắt chi phí AI (Luật 2, 5), L2 không giảm quá 3 điểm % so với 2 đợt trước.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì đợt 2 (37%) và đợt 3 (25%) là 2 đợt tuần liên tiếp có giữ chân tuần 4 dưới ngưỡng đỏ 50%, mỗi đợt hàng nghìn tài khoản (12.000 đăng ký/tháng), nên đủ cả vế TRONG và VÀ. Luật 3 cũng có O1 đỏ (5,1% < 5,4%) nhưng **chưa chạy**: Khối 2 chỉ có số gộp cả tháng, chưa có 2 đợt tuần riêng đọc ở ngày 30.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L2 đo đúng định nghĩa (chỉ người trả tiền) | Có số L2 của ít nhất 2 đợt tuần người trả tiền, mỗi đợt ≥ 100 người, và biết đường giữ chân của người trả tiền có phẳng sau tuần 4 hay không | File `cohort_L2.csv` xuất từ bảng sự kiện nối cổng thanh toán theo user id, kèm truy vấn SQL lưu trong repo | FIX: gắn lại sự kiện, nối user id trong 1 tuần; FIX chỉ dùng một lần cho việc đo |
| Ngày 60 (12/02/2027) | L2 | ≥ 50% ở 2 đợt tuần liên tiếp sau khi đóng băng quảng cáo (Luật 1) | Báo cáo đợt `cohort_L2.csv` tuần 06/02/2027 + 15 ghi chú phỏng vấn người bỏ | PIVOT: đã cắt nguồn khách kém (quảng cáo) mà người trả tiền vẫn bỏ thì sai phân khúc; chuyển toàn bộ ngân sách sang đúng nhóm có giữ chân tuần 4 cao nhất trong số liệu đợt (ví dụ người có ≥ 3 cuộc họp/tuần), đổi thông điệp và onboarding cho nhóm đó |
| Ngày 90 (14/03/2027) | G1 | Churn tháng 02/2027 ≤ 5,6% trên ≥ 300 người trả tiền đầu tháng | Báo cáo gia hạn / huỷ tháng 02/2027 xuất từ cổng thanh toán | PIVOT: bỏ gói tháng không giới hạn, chuyển sang gói trả trước theo giờ ghi để lãi gộp không phụ thuộc vào việc khách ở lại 17,7 tháng |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 L2 vẫn dưới 40% ở 4 đợt tuần liên tiếp và churn tháng 02/2027 trên 8%, dừng hẳn chi quảng cáo trả phí cho gói cá nhân và dừng bán gói B2C tháng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt 7 ngày | Gắn sự kiện "biên bản được mở" và độ dài bản ghi ≥ 10 phút; đo 2 đợt tuần đăng ký (mốc TỰ ĐO) | 04/01/2027 |
| L2 · Giữ chân tuần 4, đúng định nghĩa (chỉ người trả tiền) | Nối bảng sự kiện với cổng thanh toán theo user id để tách đợt người trả tiền; Khối 2 chỉ có đợt đăng ký nên màu ĐỎ hiện là số tạm | 13/01/2027 |
| L3 · Tỷ lệ người trả tiền dùng nặng | Gắn user id vào mọi log gọi API nhận giọng nói và mô hình ngôn ngữ từ 28/12/2026, cộng đủ 28 ngày | 25/01/2027 |
| O2 · CAC quảng cáo mỗi người trả tiền | Xuất báo cáo chi tiêu nền tảng quảng cáo theo tuần và bật attribution 7 ngày sau nhấp | 21/12/2026 |
| O3 · Chi phí AI mỗi người trả tiền | Hoá đơn tháng 12 của nhà cung cấp AI, tách theo loại tài khoản (trả tiền / miễn phí) | 05/01/2027 |
| G1 · Tỷ lệ rời bỏ tháng | Số người trả tiền ngày 01/01/2027 và số huỷ / không gia hạn trong tháng 1 từ cổng thanh toán | 31/01/2027 |
| G2 · Thời gian hoàn vốn CAC | Có O2 và O3 của cùng một tháng | 05/01/2027 |
