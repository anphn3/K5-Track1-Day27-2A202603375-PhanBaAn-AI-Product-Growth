# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Tô màu sau khi đã commit `3-thresholds.md` (commit `49332c3`)**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) theo đúng ngưỡng đã commit, không sửa ngưỡng.

- Sản phẩm: Keeply (App AI nghe cuộc họp và viết biên bản)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt tuần đầu · hiện 34,0% (4.080/12.000 ngày đầu) · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu (Week-1 Activation) | 34,0% (4.080 ÷ 12.000 ghi xong ngày đầu; cận dưới W1) | ≥ 40% / 25%–39% / < 25% | NGÀNH | O1, G1 · trễ 3–6 tuần | VÀNG |
| BÁO SỚM | L2 | Tỷ lệ quay lại tạo biên bản tuần 2 (W2 Repeat) | Đợt 3: 33% W2 (Đợt 1: 46%, Đợt 2: 43%; chưa có mốc đã commit) | chưa có mốc | TỰ ĐO | G1 · trễ 4–6 tuần | XÁM |
| BÁO SỚM | L3 | Chi phí AI nhóm 10% trả tiền dùng nặng nhất (P90) | Chưa có log P90 tháng đầu (nền Khối 1: 85.000đ) | ≤ 85.000đ / 85.001đ–99.000đ / > 99.000đ | TỰ TÍNH | O3, G2 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi Miễn phí → Trả tiền (30 ngày) | 5,1% (610 ÷ 12.000 ≈ 5,08%; kéo theo 9.000 free = 14,8 free/paid) | ≥ 7,0% / 3,5%–6,9% / < 3,5% | TỰ TÍNH + NGÀNH | O2, G2 · trễ 2–4 tuần | VÀNG |
| VẬN HÀNH | O2 | Chi phí thu hút mỗi người trả tiền (CAC quảng cáo) | Chưa có tổng chi quảng cáo tháng đầu (nền Khối 1: 420.000đ) | ≤ 426.000đ / 426.001đ–497.000đ / > 497.000đ | TỰ TÍNH | G2 · trễ 4–8 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí AI trung bình mỗi người trả tiền (quy đổi tháng) | Chưa có hoá đơn API riêng cho 610 paid (lưu ý: 9.000 free × 2.500đ = 22,5trđ/tháng) | ≤ 29.000đ / 29.001đ–39.000đ / > 39.000đ | TỰ TÍNH | G2 · trễ 2–4 tuần | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ thuê bao trả tiền hằng tháng (Monthly Paid Churn) | Chưa qua kỳ gia hạn đầu của 610 paid (cảnh báo: W6 Đợt 3 chỉ còn 13%) | ≤ 5,6% / 5,7%–8,5% / > 8,5% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (CAC Payback) | Chưa đủ số thực O2, O3 tháng đầu (nếu gộp trợ cấp 9.000 free ≈ 12,3 tháng) | ≤ 6,0 tháng / 6,1–7,5 tháng / > 7,5 tháng | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 40% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 500 đăng ký mới THÌ đóng băng tăng ngân sách quảng cáo, phỏng vấn 15 người chưa kích hoạt và rút gọn luồng ghi biên bản đầu ≤ 3 bước sáng thứ Hai tới KHÔNG THÌ không đổ thêm tiền quảng cáo vào phễu thủng và không làm thêm tính năng phụ.
2. ⏹ NẾU O1 < 7,0% TRONG 4 tuần liên tiếp VÀ cohort ≥ 1.000 đăng ký mới với tỷ lệ free/paid > 12 : 1 THÌ ngừng gói miễn phí vô thời hạn, giới hạn còn 2 cuộc họp trong 14 ngày đầu và đặt tường trả phí sau biên bản thứ 2 KHÔNG THÌ không giảm giá gói 99.000đ và không tặng thêm lượt họp miễn phí.
3. ⏹ NẾU L3 > 99.000đ/tháng TRONG 2 tuần liên tiếp VÀ ≥ 20 thuê bao trả tiền vượt 99.000đ/tháng THÌ cắt cơ chế dùng không giới hạn (áp trần 40 giờ họp/tháng) và chuyển nhóm nặng sang gói Pro 249.000đ/tháng KHÔNG THÌ không bù lỗ âm thầm và không tăng giá đồng loạt với 90% người dùng phổ thông.
4. ⏹ NẾU O2 > 497.000đ/khách TRONG 2 tuần liên tiếp VÀ chi tiêu quảng cáo ≥ 20 triệu đồng THÌ tắt toàn bộ nhóm quảng cáo có CAC > 497.000đ vào sáng thứ Hai và chuyển ≥ 50% ngân sách sang từ khoá ý định cao KHÔNG THÌ không bơm thêm ngân sách chờ thuật toán tự tối ưu.
5. NẾU G1 > 8,5%/tháng TRONG 2 chu kỳ 30 ngày liên tiếp VÀ ≥ 200 thuê bao đến hạn gia hạn THÌ gọi điện phỏng vấn 20 khách vừa huỷ gói và dồn 100% sprint kế tiếp sửa nguyên nhân số 1 KHÔNG THÌ không đổ thêm quảng cáo lấp chỗ trống và không tung mã giảm giá giữ chân hàng loạt.

- GUARDRAIL: Khi đẩy O1 ≥ 7,0% bằng siết gói miễn phí hoặc kéo L3 ≤ 85.000đ và O3 ≤ 29.000đ bằng đổi mô hình nhẹ hơn, L1 không được tụt quá 3 điểm phần trăm (không dưới 31%) và tỷ lệ biên bản bị người dùng sửa nặng/xoá trong 24 giờ không vượt 20%; vượt thì hoàn tác ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹ chạy đầu tiên ngay sáng thứ Hai, vì L1 hiện ở 34,0% (< 40%) suốt tháng đầu trên mẫu 12.000 đăng ký mới (vượt khung 2 tuần và cỡ mẫu ≥ 500/tuần), đồng thời đường giữ chân Đợt 3 sau chiến dịch quảng cáo lớn tụt sâu (W2 chỉ còn 33%, W6 còn 13%) chứng tỏ đang đốt tiền quảng cáo vào tệp sai; ngay sau đó Luật 2 ⏹ cũng đủ điều kiện kích hoạt (O1 = 5,1% < 7,0% trong 4 tuần trên 12.000 đăng ký và tỷ lệ free/paid = 9.000 ÷ 610 ≈ 14,8 : 1 > 12 : 1) để chặn gánh nặng 22,5 triệu đồng/tháng chi phí AI miễn phí.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt tuần đầu | ≥ 40% | Báo cáo cohort Amplitude/Mixpanel xuất ngày 13/01/2027 và file ghi chép phỏng vấn 15 người chưa kích hoạt | FIX · Thiết kế lại luồng ghi âm đến biên bản đầu ≤ 3 bước và thử nghiệm A/B trên 1.000 người dùng mới trong 2 tuần |
| Ngày 60 | O1 · Tỷ lệ chuyển đổi Miễn phí → Trả tiền (30 ngày) | ≥ 7,0% | Báo cáo đối chiếu bảng tài khoản mới và log thanh toán thành công trên Stripe / App Store / Google Play xuất ngày 12/02/2027 | PIVOT · Bỏ gói miễn phí vô thời hạn sang hard paywall dùng thử 7 ngày hoặc chuyển hướng bán gói nhóm B2B cho công ty |
| Ngày 90 | G1 · Tỷ lệ rời bỏ thuê bao trả tiền hằng tháng | ≤ 5,6%/tháng | Báo cáo gia hạn cohort 30 ngày xuất từ cổng thanh toán Stripe / App Store / Google Play và sổ đối chiếu ngày 14/03/2027 | KILL · Dừng đầu tư sản phẩm Keeply B2C cá nhân, chuyển toàn bộ đội ngũ sang giải pháp biên bản họp doanh nghiệp B2B |

- KILL CRITERIA: Nếu tới ngày 14/03/2027 (Ngày 90) tỷ lệ rời bỏ thuê bao trả tiền hằng tháng (G1) vẫn > 8,5%/tháng (tức LTV/CAC < 2) hoặc thời gian hoàn vốn CAC (G2) vẫn > 7,5 tháng sau 1 vòng FIX kích hoạt và siết gói miễn phí, công ty sẽ dừng sản phẩm Keeply B2C và ngưng toàn bộ ngân sách quảng cáo cá nhân.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ quay lại tạo biên bản tuần 2 (W2 Repeat) | Khối 2 đã có đường giữ chân thô 3 đợt (Đợt 3 tụt còn 33%), nhưng ngưỡng TỰ ĐO chưa có mốc; cần tách đúng mẫu đã kích hoạt tuần 1 và chốt mốc sau 2 chu kỳ đo | 29/12/2026 |
| L3 · Chi phí AI nhóm 10% trả tiền dùng nặng nhất (P90) | Gắn log chi phí API ASR + LLM theo từng `user_id` thuê bao trả tiền và xuất phân vị P90 hằng tuần (Khối 2 chưa có log chi phí AI tháng đầu) | 21/12/2026 |
| O2 · Chi phí thu hút mỗi người trả tiền (CAC quảng cáo) | Ghép báo cáo chi tiêu Meta/Google/TikTok Ads với UTM quy nguồn người trả tiền mới (Khối 2 chưa có tổng chi quảng cáo của chiến dịch Đợt 3) | 21/12/2026 |
| O3 · Chi phí AI trung bình mỗi người trả tiền (quy đổi tháng) | Đối chiếu hoá đơn API ASR + LLM tháng đầu, tách riêng 610 tài khoản trả tiền khỏi 9.000 tài khoản miễn phí | 21/12/2026 |
| G1 · Tỷ lệ rời bỏ thuê bao trả tiền hằng tháng (Monthly Paid Churn) | Chờ 610 thuê bao trả tiền của tháng đầu hoàn tất chu kỳ gia hạn đầu tiên trên cổng thanh toán (cộng 7 ngày ân hạn lỗi thẻ) | 14/01/2027 |
| G2 · Thời gian hoàn vốn CAC (CAC Payback) | Cần số thực tế của O2 (CAC tháng đầu) và O3 (chi phí AI thực tế mỗi người trả tiền) để thay thế số nền Khối 1 | 14/01/2027 |
