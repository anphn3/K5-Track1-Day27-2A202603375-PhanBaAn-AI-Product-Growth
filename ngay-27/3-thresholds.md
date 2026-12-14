# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Nguồn kinh tế đơn vị dùng để suy ngưỡng: **Khối 1 · Bài A (Keeply)** — giá gói tháng 99.000đ; chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng; chi phí AI nhóm 10% dùng nặng nhất 85.000đ/tháng; chi phí AI mỗi người miễn phí 2.500đ/tháng; CAC quảng cáo 420.000đ/khách trả tiền; mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu (Week-1 Activation) | ≥ 40% | 25% – 39% | < 25% | NGÀNH: Lenny's Newsletter Consumer SaaS Activation Benchmark (trung bình 34–36%, tốt ≥ 40%) · kiểm tra 14/12/2026 | Mức ≥ 40% tạo đủ phễu người trải nghiệm giá trị thật để nuôi chuyển đổi trả tiền, còn < 25% cho thấy trải nghiệm ghi biên bản đầu tiên đang gãy nặng. |
| L2 | Tỷ lệ quay lại tạo biên bản tuần 2 (W2 Repeat) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Chưa có dữ liệu lịch sử 2 cohort về tỷ lệ quay lại tạo biên bản tuần 2 trên nhóm đã kích hoạt nên không đoán mò ngưỡng mà đo thật 2 tuần để lập mốc cơ sở. |
| L3 | Chi phí AI nhóm 10% trả tiền dùng nặng nhất (P90) | ≤ 85.000đ/tháng | 85.001đ – 99.000đ/tháng | > 99.000đ/tháng | TỰ TÍNH: xem phép tính L3 | Trên 85.000đ kéo chi phí AI bình quân sát trần hoàn vốn 6 tháng (95.000đ), còn vượt 99.000đ nghĩa là mỗi khách dùng nặng gây lỗ trực tiếp trên giá gói tháng. |
| O1 | Tỷ lệ chuyển đổi Miễn phí → Trả tiền (30 ngày) | ≥ 7,0% | 3,5% – 6,9% | < 3,5% | TỰ TÍNH: xem phép tính O1; NGÀNH: RevenueCat State of Subscription Apps 2026 (trung vị freemium 2,1%) · kiểm tra 14/12/2026 | Dưới 3,5% khiến chi phí AI nuôi gói miễn phí ngốn gần trọn 1 tháng lãi gộp (68.929đ/khách trả tiền), còn ≥ 7,0% giữ trợ cấp free dưới nửa tháng lãi gộp và vượt xa trung vị ngành 2,1%. |
| O2 | Chi phí thu hút mỗi người trả tiền (CAC quảng cáo) | ≤ 426.000đ/khách | 426.001đ – 497.000đ/khách | > 497.000đ/khách | TỰ TÍNH: xem phép tính O2 | Với lãi gộp 71.000đ/tháng, trần CAC để hoàn vốn ≤ 6 tháng là 426.000đ; vượt 497.000đ đẩy hoàn vốn quá 7 tháng và làm vỡ bài toán LTV/CAC. |
| O3 | Chi phí AI trung bình mỗi người trả tiền (quy đổi tháng) | ≤ 29.000đ/tháng | 29.001đ – 39.000đ/tháng | > 39.000đ/tháng | TỰ TÍNH: xem phép tính O3 | Giá 99.000đ và CAC 420.000đ buộc chi phí AI trung bình ≤ 29.000đ/tháng để hoàn vốn ≤ 6 tháng; vượt 39.000đ đẩy hoàn vốn lên trên 7 tháng. |
| G1 | Tỷ lệ rời bỏ thuê bao trả tiền hằng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng | 5,7% – 8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính G1 | Với lãi gộp 71.000đ/tháng và CAC 420.000đ, churn phải ≤ 5,6%/tháng mới đạt LTV/CAC ≥ 3; vượt 8,5%/tháng làm LTV/CAC rơi xuống dưới 2. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | 6,1 – 7,5 tháng | > 7,5 tháng | TỰ TÍNH: xem phép tính G2 | Khối 1 đặt trần mục tiêu hoàn vốn ≤ 6 tháng (nền hiện tại 5,92 tháng); vượt 7,5 tháng làm chôn vốn quảng cáo quá lâu đối với mô hình B2C thu theo tháng. |

## Phép tính TỰ TÍNH

### L3

- Khối 1: giá gói = 99.000đ/tháng; chi phí AI trung bình toàn bộ người trả tiền = 28.000đ/tháng; nhóm 10% dùng nặng nhất = 85.000đ/tháng.
- Chi phí AI bình quân của 90% người trả tiền còn lại = (28.000 − 0,10 × 85.000) ÷ 0,90 = 19.500 ÷ 0,90 ≈ 21.667đ/tháng.
- Để tổng chi phí AI trung bình không vượt trần hoàn vốn 6 tháng là 29.000đ/tháng (từ phép tính O3): 19.500 + 0,10 × P90 ≤ 29.000 → P90 ≤ 95.000đ/tháng.
- Chọn mức Xanh ≤ 85.000đ/tháng để giữ nguyên biên đệm của Khối 1 (lãi gộp nhóm dùng nặng ≥ 14.000đ/tháng).
- Khi P90 > 99.000đ/tháng (vượt giá gói 99.000đ): công ty lỗ trực tiếp trên từng khách dùng nặng (99.000 − 99.000 = 0đ) và kéo chi phí AI bình quân lên 19.500 + 0,10 × 99.000 = 29.400đ/tháng, làm hoàn vốn CAC vượt 6 tháng (420.000 ÷ 69.600 ≈ 6,03 tháng) → đặt Đỏ > 99.000đ/tháng.

### O1

- Khối 1: chi phí AI mỗi người dùng miễn phí = 2.500đ/tháng; lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng; CAC quảng cáo = 420.000đ.
- Với tỷ lệ chuyển đổi free → paid là c, cứ 1 người trả tiền có (1 ÷ c − 1) người dùng miễn phí phát sinh chi phí AI trong tháng đầu.
- Ở trung vị ngành freemium (RevenueCat 2026: c = 2,1%): chi phí AI miễn phí phân bổ = (1 ÷ 0,021 − 1) × 2.500 ≈ 46,62 × 2.500 ≈ 116.548đ/khách trả tiền → hoàn vốn thực tế = (420.000 + 116.548) ÷ 71.000 ≈ 7,56 tháng (phá vỡ mục tiêu).
- Ở c = 3,5%: chi phí AI miễn phí phân bổ = (1 ÷ 0,035 − 1) × 2.500 ≈ 27,57 × 2.500 ≈ 68.929đ (xấp xỉ mất trắng 1 tháng lãi gộp 71.000đ), đẩy hoàn vốn thực tế lên (420.000 + 68.929) ÷ 71.000 ≈ 6,89 tháng → đặt Đỏ < 3,5%.
- Ở c = 7,0%: chi phí AI miễn phí phân bổ = (1 ÷ 0,070 − 1) × 2.500 ≈ 13,29 × 2.500 ≈ 33.214đ (dưới nửa tháng lãi gộp 35.500đ), hoàn vốn thực tế = (420.000 + 33.214) ÷ 71.000 ≈ 6,38 tháng → đặt Xanh ≥ 7,0%.

### O2

- Khối 1: giá gói = 99.000đ/tháng; chi phí AI trung bình = 28.000đ/tháng; mục tiêu hoàn vốn CAC ≤ 6 tháng.
- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ/tháng.
- Trần CAC tối đa để hoàn vốn ≤ 6 tháng = 6 × 71.000 = 426.000đ/khách → đặt Xanh ≤ 426.000đ/khách (nền Khối 1 là 420.000đ, chỉ còn dư địa 6.000đ).
- Mốc hoàn vốn vượt 7 tháng: 7 × 71.000 = 497.000đ/khách → đặt Đỏ > 497.000đ/khách.

### O3

- Khối 1: giá gói = 99.000đ/tháng; CAC = 420.000đ; mục tiêu hoàn vốn CAC ≤ 6 tháng.
- Lãi gộp tối thiểu mỗi tháng để hoàn vốn ≤ 6 tháng = 420.000 ÷ 6 = 70.000đ/tháng.
- Trần chi phí AI trung bình tối đa = 99.000 − 70.000 = 29.000đ/tháng → đặt Xanh ≤ 29.000đ/tháng.
- Nếu chi phí AI trung bình đạt 39.000đ/tháng: lãi gộp giảm còn 99.000 − 39.000 = 60.000đ/tháng → hoàn vốn = 420.000 ÷ 60.000 = 7,00 tháng (trễ 1 tháng so với trần 6 tháng) → đặt Đỏ > 39.000đ/tháng.

### G1

- Khối 1: giá gói = 99.000đ/tháng; chi phí AI trung bình = 28.000đ/tháng; CAC = 420.000đ; mục tiêu LTV/CAC ≥ 3.
- Lãi gộp mỗi khách trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ/tháng.
- Để LTV/CAC ≥ 3: LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
- Thời gian giữ chân trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Tỷ lệ rời bỏ hằng tháng tối đa để đạt Xanh = 1 ÷ 17,75 ≈ 5,63% → đặt Xanh ≤ 5,6%/tháng.
- Ngưỡng nguy hiểm LTV/CAC = 2 (LTV = 2 × 420.000 = 840.000đ): thời gian giữ chân = 840.000 ÷ 71.000 ≈ 11,83 tháng → churn = 1 ÷ 11,83 ≈ 8,45% → đặt Đỏ > 8,5%/tháng.

### G2

- Khối 1: CAC = 420.000đ; giá gói = 99.000đ/tháng; chi phí AI trung bình = 28.000đ/tháng; mục tiêu hoàn vốn ≤ 6 tháng.
- Nền Khối 1: 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → đặt Xanh ≤ 6,0 tháng.
- Nếu vượt 7,5 tháng (tương ứng lãi gộp tụt xuống 420.000 ÷ 7,5 = 56.000đ/tháng hoặc CAC vọt lên 7,5 × 71.000 = 532.500đ): chôn vốn quảng cáo quá lâu với gói thu theo tháng → đặt Đỏ > 7,5 tháng.
