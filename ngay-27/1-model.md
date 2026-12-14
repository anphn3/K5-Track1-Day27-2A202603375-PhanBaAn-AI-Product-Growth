# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Cá nhân người dùng tự đăng ký và tự thanh toán gói tháng 99.000đ/tháng trực tiếp trên ứng dụng (qua cổng thanh toán / App Store / Google Play), không có công ty hay đối tác đứng ra ký hợp đồng.
- Ai dùng: Chính cá nhân người trả tiền (và người dùng gói miễn phí 3 cuộc họp/tháng) tự cài app, ghi âm cuộc họp và đọc/chia sẻ biên bản AI hằng tuần; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian (không bán qua doanh nghiệp hay nền tảng phân phối); Keeply chạm trực tiếp người dùng cuối qua giao diện ứng dụng, thông báo, email và nắm trực tiếp dữ liệu hành vi cũng như thanh toán của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ cá nhân người dùng tự trả gói 99.000đ/tháng, người dùng app hằng tuần cũng chính là người trả tiền, và không có bên trung gian nên Keeply chạm trực tiếp người dùng cuối qua ứng dụng và dữ liệu sử dụng của họ.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép các chỉ số thuộc bộ B2C (app AI đăng ký theo tháng có gói miễn phí) theo thực tế vận hành hôm nay của Keeply:

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt tuần đầu (Week-1 Activation) | Đo được hôm nay | Bảng sự kiện ứng dụng (`summary_completed`, `summary_exported`) gắn với `user_id` và ngày đăng ký |
| Tỷ lệ quay lại sử dụng tuần 2 (W2 Repeat Usage) | Chưa đo được, làm được trong 2 tuần | Cần gắn đủ sự kiện tạo biên bản thật theo cohort đăng ký và theo dõi qua 2 tuần liên tiếp |
| Tỷ lệ giữ chân tuần 4 / ngày 30 (W4 / D30 Retention) | Chưa đo được, làm được trong 2 tuần | Cần xuất báo cáo cohort 30 ngày theo hành động tạo biên bản thật trên Amplitude/Mixpanel |
| Tỷ lệ chuyển đổi Miễn phí → Trả tiền (30 ngày) | Đo được hôm nay | Đối chiếu bảng tài khoản đăng ký mới với log thanh toán thành công từ cổng thanh toán / App Store / Google Play |
| Chi phí AI nhóm 10% trả tiền dùng nặng nhất (P90) | Đo được hôm nay | Khối 1 (85.000đ/tháng) và log gọi API ASR + LLM tổng hợp theo `user_id` hằng tuần |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và hoá đơn API suy luận chia cho số thuê bao trả tiền đang hoạt động |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng) và log API lọc theo tài khoản gói miễn phí có lượt gọi trong kỳ |
| Chi phí thu hút mỗi người trả tiền (CAC quảng cáo) | Đo được hôm nay | Khối 1 (420.000đ/khách) và báo cáo chi tiêu Meta/Google Ads chia cho số người trả tiền mới từ UTM |
| Tỷ lệ rời bỏ thuê bao trả tiền hằng tháng (Monthly Paid Churn) | Chưa đo được, làm được trong 2 tuần | Cần hoàn tất ít nhất 1 chu kỳ gia hạn 30 ngày trên cổng thanh toán để đếm tỷ lệ huỷ/thất bại gia hạn |
| Thời gian hoàn vốn CAC (CAC Payback) | Đo được hôm nay | Tính từ Khối 1: CAC ÷ (giá gói 99.000đ − chi phí AI trung bình 28.000đ) và cập nhật từ sổ thu chi |
| Tỷ lệ LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần tỷ lệ rời bỏ thực tế sau 1–2 chu kỳ gia hạn để tính LTV thật thay vì giả định |
| Hệ số lan truyền tự nhiên khi chia sẻ biên bản (Viral K-factor) | Chưa biết cách đo | Người dùng chủ yếu sao chép văn bản biên bản dán vào Zalo/Slack nên không gắn được mã quy nguồn ai mời ai |
