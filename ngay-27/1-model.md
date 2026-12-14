# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách hàng cá nhân tự bấm đăng ký và thanh toán gói tháng 99.000đ trực tiếp qua App Store / Google Play / cổng thanh toán (không qua doanh nghiệp hay đối tác trung gian).
- Ai dùng: Chính khách hàng cá nhân đó tự cài app và mở ghi biên bản cuộc họp hằng tuần; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian vì Keeply phân phối trực tiếp tới người dùng cuối qua app, sở hữu trực tiếp tài khoản, lịch sử ghi biên bản, sự kiện hành vi và dòng tiền thanh toán của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ từng cá nhân trả 99.000đ/tháng, người dùng app hằng tuần chính là người trả tiền, và không có bên trung gian nào đứng giữa Keeply với người dùng cuối.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt tuần đầu (W1 Activation) | Đo được hôm nay | Bảng sự kiện (event log) của app: so sánh sự kiện `account_created` và `summary_completed` trong 7 ngày |
| Giữ chân ngày 30 (D30 Retention) | Đo được hôm nay | Bảng sự kiện của app theo cohort cài đặt sau 30 ngày |
| Tỷ lệ chuyển đổi Free → Paid | Đo được hôm nay | Cổng thanh toán (Stripe / App Store / Google Play) đối chiếu với tổng tài khoản mới |
| Tỷ lệ rời bỏ hằng tháng (Monthly Paid Churn) | Đo được hôm nay | Cổng thanh toán: số thuê bao huỷ hoặc không gia hạn trong tháng chia tổng thuê bao đầu tháng |
| Chi phí AI trung bình / người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và hoá đơn nhà cung cấp mô hình AI (STT + LLM) chia số thuê bao trả tiền |
| Chi phí AI nhóm 10% dùng nặng nhất (P90 AI Cost) | Đo được hôm nay | Khối 1 (85.000đ/tháng) và log token/phút xử lý AI nhóm theo từng `user_id` trả tiền |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng) và log xử lý AI của tài khoản gói Free chia tổng user Free |
| CAC (Chi phí thu hút 1 người trả tiền) | Đo được hôm nay | Khối 1 (420.000đ) và báo cáo chi tiêu quảng cáo chia số người trả tiền mới |
| Thời gian hoàn vốn CAC (CAC Payback) | Đo được hôm nay | Tính từ Khối 1: CAC ÷ lãi gộp mỗi người trả tiền mỗi tháng |
| Tỷ lệ LTV / CAC | Đo được hôm nay | Tính từ Khối 1 kết hợp tỷ lệ rời bỏ hằng tháng ở cổng thanh toán |
| Lãi gộp (Gross Margin %) | Đo được hôm nay | Báo cáo doanh thu cổng thanh toán trừ tổng hoá đơn AI (bao gồm cả chi phí AI của user Free) |
| Tỷ lệ người dùng có biên bản đạt chất lượng (không phải sửa tay nhiều) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `summary_edited` và đo tỷ lệ ký tự bị sửa hoặc nút phản hồi chất lượng sau mỗi biên bản |
| Tỷ lệ giới thiệu tự nhiên (Organic Referral Rate) | Chưa biết cách đo | Chưa có mã giới thiệu (referral code) hay luồng chia sẻ biên bản có gắn tracking nguồn nên chưa tách được người dùng đến từ truyền miệng với tìm kiếm tự nhiên |
