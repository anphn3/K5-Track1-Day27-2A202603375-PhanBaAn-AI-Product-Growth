# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (Kích hoạt tuần đầu) < 40% (vùng Vàng hoặc Đỏ theo `3-thresholds.md`)
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 500 tài khoản đăng ký mới
- THÌ: Đóng băng việc tăng ngân sách quảng cáo (chỉ giữ mức tối thiểu để thử nghiệm), phỏng vấn 15 người đăng ký mới chưa ghi biên bản đầu tiên và rút gọn luồng từ lúc mở app đến biên bản thật đầu tiên xuống còn ≤ 3 bước ngay sáng thứ Hai tới.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để kéo thêm đăng ký mới vào phễu đang thủng và không phát triển thêm tính năng phụ khi người mới chưa ghi xong biên bản đầu tiên.

## Luật 2 · O1 ⏹
- NẾU: O1 (Tỷ lệ chuyển đổi Miễn phí → Trả tiền 30 ngày) < 7,0% (vùng Vàng hoặc Đỏ theo `3-thresholds.md`)
- TRONG: 4 tuần liên tiếp (trọn 1 chu kỳ cohort 30 ngày)
- VÀ: cohort có ≥ 1.000 tài khoản mới và tỷ lệ người dùng miễn phí trên người trả tiền > 12 : 1
- THÌ: Ngừng mô hình gói miễn phí vô thời hạn; giới hạn gói miễn phí còn tối đa 2 cuộc họp trong 14 ngày đầu và đặt tường trả phí ngay sau biên bản thứ 2 để chặn chi phí AI miễn phí phình to.
- KHÔNG THÌ: Không giảm giá gói 99.000đ xuống thấp hơn và không tặng thêm lượt họp miễn phí để kích thích chuyển đổi vì mỗi người dùng miễn phí cộng thêm 2.500đ/tháng chi phí AI.

## Luật 3 · L3 ⏹
- NẾU: L3 (Chi phí AI nhóm 10% trả tiền dùng nặng nhất P90) > 99.000đ/tháng (ngưỡng Đỏ theo `3-thresholds.md`)
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 20 thuê bao trả tiền phát sinh chi phí AI vượt 99.000đ/tháng
- THÌ: Cắt cơ chế dùng không giới hạn ở gói 99.000đ bằng cách áp trần công bằng 40 giờ họp/tháng, tách nhóm dùng nặng sang gói Pro 249.000đ/tháng và chuyển cuộc họp ngắn sang mô hình suy luận rẻ hơn.
- KHÔNG THÌ: Không tiếp tục bù lỗ âm thầm cho nhóm dùng nặng và không tăng giá đồng loạt gói 99.000đ đối với 90% người dùng phổ thông đang có biên lãi gộp dương.

## Luật 4 · O2 ⏹
- NẾU: O2 (Chi phí thu hút mỗi người trả tiền — CAC quảng cáo) > 497.000đ/khách (ngưỡng Đỏ theo `3-thresholds.md`)
- TRONG: 2 tuần liên tiếp
- VÀ: tổng chi tiêu quảng cáo trả phí trong kỳ ≥ 20 triệu đồng
- THÌ: Tắt toàn bộ nhóm quảng cáo có CAC > 497.000đ vào sáng thứ Hai và chuyển tối thiểu 50% ngân sách còn lại sang nhóm từ khoá tìm kiếm có ý định họp cao hoặc chiến dịch giới thiệu từ nhóm người dùng Đợt 1–2 đang giữ chân tốt.
- KHÔNG THÌ: Không giữ nguyên hay bơm thêm ngân sách quảng cáo với kỳ vọng thuật toán phân phối sẽ tự tối ưu khi mỗi khách mới đang đẩy thời gian hoàn vốn vượt 7 tháng.

## Luật 5 · G1
- NẾU: G1 (Tỷ lệ rời bỏ thuê bao trả tiền hằng tháng — Monthly Paid Churn) > 8,5%/tháng (ngưỡng Đỏ theo `3-thresholds.md`)
- TRONG: 2 chu kỳ thanh toán 30 ngày liên tiếp
- VÀ: có ≥ 200 thuê bao trả tiền đến hạn gia hạn ở đầu mỗi kỳ
- THÌ: Gọi điện trực tiếp phỏng vấn ít nhất 20 khách vừa huỷ gói trong tuần đầu sau kỳ gia hạn để phân loại nguyên nhân gốc (độ chính xác tiếng Việt, quên bật ghi âm hay thiếu tích hợp lịch) và dồn 100% sprint kỹ thuật tiếp theo sửa nguyên nhân số 1.
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để lấp số thuê bao rời bỏ và không phát mã giảm giá giữ chân hàng loạt trước khi khắc phục nguyên nhân cốt lõi khiến khách rời đi.

## Guardrail

- Khi đẩy O1 (chuyển đổi miễn phí → trả tiền) lên ≥ 7,0% bằng cách siết giới hạn gói miễn phí hoặc kéo L3 (≤ 85.000đ) và O3 (≤ 29.000đ) xuống bằng cách đổi sang mô hình suy luận nhẹ hơn, tỷ lệ kích hoạt tuần đầu L1 không được tụt quá 3 điểm phần trăm (không rơi xuống dưới 31%) và tỷ lệ biên bản bị người dùng sửa nặng hoặc xoá trong 24 giờ không được vượt 20%; nếu vượt thì thay đổi đó không tính là thắng và phải hoàn tác ngay.
