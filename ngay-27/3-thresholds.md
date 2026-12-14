# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

**Khối 1 của bài A · Keeply (số của đề, dùng cho mọi phép tính TỰ TÍNH):** giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · 10% người trả tiền dùng nặng nhất 85.000đ/tháng mỗi người · chi phí AI mỗi người dùng miễn phí 2.500đ/tháng · CAC (quảng cáo) 420.000đ mỗi người trả tiền · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

**Phát hiện chính khi suy ngưỡng:** theo Khối 1, hoàn vốn = 420.000 ÷ 71.000 ≈ 5,92 tháng, chỉ dư 0,08 tháng so với mục tiêu 6 tháng. Chi phí AI chỉ cần tăng thêm 1.000đ/người, hoặc CAC tăng thêm 6.000đ, là trượt mục tiêu. Vì vậy dải vàng của O2, O3 rất hẹp: đó là số thật của mô hình, không phải ngưỡng đặt chặt cho đẹp.

**Không dùng nhãn NGÀNH:** tôi không có số benchmark (RevenueCat, ICONIQ) khớp đúng định nghĩa chỉ số của Keeply, nên không bịa số; các ngưỡng dùng TỰ TÍNH hoặc TỰ ĐO.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ (2 nhóm tuần đăng ký) từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Khối 1 không có số nào nối được tỷ lệ kích hoạt với tiền, và tôi không có benchmark đúng định nghĩa "biên bản thật được mở", nên đặt số lúc này là đoán. |
| L2 | Giữ chân tuần 4 của người trả tiền mới | ≥ 67% | 50% – 67% | < 50% | TỰ TÍNH: xem phép tính L2 · giả định churn ổn định sau tuần 4 (3%/tháng) là TỰ ĐO: đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Dưới 50% người trả tiền mới còn dùng ở tuần 4 thì vòng đời trung bình không đạt 17,7 tháng mà LTV/CAC ≥ 3 đòi hỏi; 67% là mức vẫn đạt nếu churn ổn định xấu hơn giả định (4%/tháng). |
| L3 | Tỷ lệ người trả tiền dùng nặng | ≤ 10% | > 10% – 11,6% | > 11,6% | TỰ TÍNH: xem phép tính L3 | Mỗi điểm % người dùng nặng tăng thêm kéo chi phí AI trung bình lên ≈ 633đ; vượt 11,6% thì chi phí AI trung bình vượt 29.000đ và hoàn vốn trượt quá 6 tháng. |
| O1 | Chuyển đổi miễn phí → trả tiền trong 30 ngày | ≥ 5,6% | 5,4% – < 5,6% | < 5,4% | TỰ TÍNH: xem phép tính O1 · giả định mỗi tài khoản miễn phí không chuyển đổi tốn 1 tháng chi phí AI (TỰ ĐO lại từ 14/12/2026, có mốc 14/02/2027) | Chi phí AI của gói miễn phí là một phần chi phí để có một người trả tiền: dưới 5,4% thì CAC tính đủ vượt LTV/3 ngay cả khi churn ở mức xanh. |
| O2 | CAC quảng cáo mỗi người trả tiền | ≤ 420.000đ | 420.001đ – 426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O2 | Với lãi gộp 71.000đ/người/tháng, CAC trên 426.000đ là hoàn vốn quá 6 tháng; 420.000đ là mức của Khối 1. |
| O3 | Chi phí AI mỗi người trả tiền | ≤ 28.000đ | 28.001đ – 29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O3 | Với CAC 420.000đ, chi phí AI trên 29.000đ làm lãi gộp dưới 70.000đ/tháng và hoàn vốn quá 6 tháng; 28.000đ là mức của Khối 1. |
| G1 | Tỷ lệ rời bỏ tháng của người trả tiền | ≤ 5,1% | > 5,1% – 5,6% | > 5,6% | TỰ TÍNH: xem phép tính G1 | Trên 5,6%/tháng thì LTV (lãi gộp, không phải doanh thu) không đủ 3 lần CAC; 5,1% giữ được LTV/CAC ≥ 3 ngay cả khi CAC tăng 10%. |
| G2 | Thời gian hoàn vốn CAC | ≤ 5,45 tháng | > 5,45 – 6 tháng | > 6 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty; 5,45 tháng là mức mà CAC tăng 10% vẫn chưa làm trượt mục tiêu. |

## Phép tính TỰ TÍNH

Mỗi bước một dòng, số lấy từ Khối 1. Đã bấm lại bằng máy tính (Python) từng dòng.

### L2

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV tối thiểu để LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ
- Số tháng trả tiền trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Mô hình vòng đời đơn giản: ai đã trả tiền thì trả tháng 1; người không còn dùng ở tuần 4 coi như huỷ ở kỳ gia hạn đầu; người còn dùng ở tuần 4 (tỷ lệ r) ở lại thêm trung bình 1 ÷ c tháng, với c là churn ổn định mỗi tháng sau đó.
- Vòng đời = 1 + r ÷ c ≥ 17,75 → r ≥ (17,75 − 1) × c = 16,75 × c
- Với c = 3%/tháng (giả định, TỰ ĐO lại): r ≥ 16,75 × 0,03 ≈ 50,2% → **Đỏ < 50%**
- Với c = 4%/tháng (kịch bản xấu hơn): r ≥ 16,75 × 0,04 ≈ 67,0% → **Xanh ≥ 67%** (vẫn đạt LTV/CAC 3 dù churn ổn định xấu hơn giả định)
- Độ nhạy: với c = 2%, r ≥ 16,75 × 0,02 ≈ 33,5%. Ngưỡng phụ thuộc mạnh vào c, nên c phải được đo thật sau 2 chu kỳ.

### L3

- Nhóm 10% dùng nặng tốn 85.000đ; trung bình chung 28.000đ → 90% còn lại trung bình = (28.000 − 0,1 × 85.000) ÷ 0,9 = 19.500 ÷ 0,9 ≈ 21.667đ
- Chi phí AI trung bình theo tỷ lệ dùng nặng h = 21.667 × (1 − h) + 85.000 × h = 21.667 + 63.333 × h
- Kiểm lại ở h = 10%: 21.667 + 63.333 × 0,1 = 21.667 + 6.333 = 28.000đ (khớp Khối 1) → **Xanh ≤ 10%**
- Trần chi phí AI trung bình (xem O3) = 29.000đ → h ≤ (29.000 − 21.667) ÷ 63.333 = 7.333 ÷ 63.333 ≈ 11,6% → **Đỏ > 11,6%**
- Vì sao định nghĩa dùng nặng là ≥ 60.000đ/28 ngày: một người tốn 60.000đ còn lãi gộp 99.000 − 60.000 = 39.000đ, hoàn vốn riêng người đó = 420.000 ÷ 39.000 ≈ 10,8 tháng; ở mức 85.000đ thì 420.000 ÷ 14.000 = 30 tháng. Mốc 60.000đ bắt người dùng trước khi họ chạm mức 85.000đ của nhóm nặng nhất.

### O1

- Giả định: mỗi tài khoản miễn phí không chuyển đổi tốn 2.500đ chi phí AI (1 tháng dùng gói miễn phí), TỰ ĐO lại thời gian dùng miễn phí thật.
- Với tỷ lệ chuyển đổi p, chi phí gói miễn phí cho mỗi người trả tiền = (1 − p) ÷ p × 2.500
- Đặt mức đệm giống G1 và G2: CAC tính đủ ≤ 420.000 × 1,1 = 462.000đ → chi phí gói miễn phí ≤ 42.000đ
- (1 − p) ÷ p × 2.500 ≤ 42.000 → p ≥ 2.500 ÷ (42.000 + 2.500) = 2.500 ÷ 44.500 ≈ 5,6% → **Xanh ≥ 5,6%**
- LTV khi churn ở mức xanh 5,1% = 71.000 ÷ 0,051 ≈ 1.392.157đ → CAC tính đủ tối đa = 1.392.157 ÷ 3 ≈ 464.052đ → chi phí gói miễn phí tối đa = 464.052 − 420.000 = 44.052đ
- p ≥ 2.500 ÷ (44.052 + 2.500) = 2.500 ÷ 46.552 ≈ 5,4% → **Đỏ < 5,4%**
- Kiểm lại ở p = 5,6%: (0,944 ÷ 0,056) × 2.500 ≈ 42.143đ; CAC tính đủ ≈ 462.143đ; 1.392.157 ÷ 462.143 ≈ 3,01 ≥ 3.

### O2

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- Hoàn vốn ≤ 6 tháng → CAC ≤ 6 × 71.000 = 426.000đ → **Đỏ > 426.000đ**
- Khối 1: CAC = 420.000đ → hoàn vốn = 420.000 ÷ 71.000 ≈ 5,92 tháng → **Xanh ≤ 420.000đ**

### O3

- Hoàn vốn ≤ 6 tháng → lãi gộp mỗi tháng ≥ 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ → **Đỏ > 29.000đ**
- Khối 1: 28.000đ → lãi gộp 71.000đ, hoàn vốn ≈ 5,92 tháng → **Xanh ≤ 28.000đ**

### G1

- LTV tính trên lãi gộp = 71.000 ÷ churn tháng (không dùng doanh thu 99.000đ: dùng doanh thu sẽ ra trần ≈ 7,9%, sai vì quên trừ chi phí AI)
- LTV/CAC ≥ 3 → 71.000 ÷ churn ≥ 3 × 420.000 = 1.260.000 → churn ≤ 71.000 ÷ 1.260.000 ≈ 5,6% → **Đỏ > 5,6%**
- Đệm cho CAC tăng 10%: 3 × 462.000 = 1.386.000 → churn ≤ 71.000 ÷ 1.386.000 ≈ 5,1% → **Xanh ≤ 5,1%**

### G2

- Hoàn vốn = CAC ÷ (99.000 − chi phí AI mỗi người trả tiền)
- Khối 1: 420.000 ÷ 71.000 ≈ 5,92 tháng (đang ở dải vàng)
- Mục tiêu công ty: ≤ 6 tháng → **Đỏ > 6 tháng**
- Muốn CAC tăng 10% vẫn ≤ 6 tháng: hoàn vốn hiện tại ≤ 6 ÷ 1,1 ≈ 5,45 tháng → **Xanh ≤ 5,45 tháng**
