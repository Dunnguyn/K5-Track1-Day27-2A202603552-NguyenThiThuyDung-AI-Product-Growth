# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply (App AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt tuần đầu (W1 Activation) · hiện 34% (4.080/12.000 ghi xong biên bản ngày đầu) · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt tuần đầu (W1 Activation) | 34% (4.080 ÷ 12.000 ngày đầu) | ≥ 40% / 25%–39% / < 25% | NGÀNH | O1 | VÀNG |
| BÁO SỚM | L2 | Giữ chân ngày 30 (D30 / W4 Retention) | 20% Đợt 3 (W6 rơi xuống 13%; Đợt 1: 37%, Đợt 2: 34%) | ≥ 25% / 15%–24% / < 15% | NGÀNH | O2 | VÀNG |
| VẬN HÀNH | O1 | Chuyển đổi Free → Paid (30 ngày) | 5,1% (610 ÷ 12.000) | ≥ 5,0% / 2,5%–4,9% / < 2,5% | NGÀNH · TỰ TÍNH | G2 | XANH |
| VẬN HÀNH | O2 | Rời bỏ thuê bao hằng tháng (Monthly Paid Churn) | Chưa có số (mới hết tháng đầu) | ≤ 5,6% / 5,7%–8,4% / > 8,4% | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Chi phí AI nhóm 10% dùng nặng (P90 AI Cost) | 85.000đ/tháng (Khối 1, sát trần Đỏ) | ≤ 69.000đ / 69.001đ–85.000đ / > 85.000đ | TỰ TÍNH | G2 | VÀNG |
| KẾT QUẢ | G1 | Tỷ lệ LTV / CAC | Chưa tính được (thiếu O2) | ≥ 3,0 / 2,0–2,9 / < 2,0 | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (CAC Payback) | 5,92 tháng (420.000 ÷ 71.000) | ≤ 6,0 / 6,1–8,0 / > 8,0 tháng | TỰ TÍNH | — | XANH |

## 5 luật (⏹ = luật ngừng)

1. Luật 1 · L1 ⏹: NẾU L1 < 25% TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 200 đăng ký mới THÌ dừng quảng cáo trả phí mới và sửa luồng onboarding KHÔNG THÌ không đổ thêm tiền quảng cáo bù lượng kích hoạt thiếu.
2. Luật 2 · L2 ⏹: NẾU L2 < 15% TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 150 người kích hoạt tuần đầu THÌ đóng băng backlog tính năng mới 2 tuần và phỏng vấn 15 người bỏ app KHÔNG THÌ không xây thêm tính năng phụ hay spam push notification.
3. Luật 3 · O1 ⏹: NẾU O1 < 2,5% TRONG 2 tuần liên tiếp VÀ mỗi cohort ≥ 300 user Free THÌ cắt gói Free xuống 2 cuộc họp tối đa 30 phút và hiện màn hình nâng cấp sau biên bản thứ 2 KHÔNG THÌ không nới hạn mức miễn phí.
4. Luật 4 · O2: NẾU O2 > 8,4% TRONG 2 tháng liên tiếp VÀ có ≥ 100 thuê bao đầu tháng THÌ gọi 10 thuê bao vừa huỷ, gắn khảo sát 1 câu tại nút huỷ và tung gói năm giảm 20% KHÔNG THÌ không giảm giá gói tháng đại trà.
5. Luật 5 · O3: NẾU O3 > 85.000đ/tháng TRONG 2 tuần liên tiếp VÀ nhóm top 10% ≥ 20 thuê bao THÌ tách gói Pro 30 giờ (99.000đ) và gói Power (249.000đ), tối ưu mô hình cho họp > 60 phút KHÔNG THÌ không âm thầm bóp chất lượng biên bản của người dùng thường.

- GUARDRAIL: Khi đẩy O1 (siết gói miễn phí) hoặc giảm O3 (đổi mô hình nhẹ hơn), L1 không được giảm dưới 35% và O2 không được vượt 5,6%; vi phạm thì hoàn tác ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 ⏹ (dự kiến chạy đầu tiên, hiện chưa đủ 2 đợt liên tiếp nhưng Đợt 3 sau chiến dịch quảng cáo lớn đã tụt mạnh xuống 20% ở W4 và rơi xuống 13% ở W6, thấp hơn ngưỡng Đỏ < 15% — nếu Đợt 4 lặp lại sẽ kích hoạt ngay).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Kích hoạt tuần đầu (cổng học) | ≥ 40% tài khoản mới ghi xong ≥ 1 biên bản thật trong 7 ngày | Báo cáo cohort event log (`account_created` → `summary_completed`) và bản ghi phỏng vấn 15 người dùng bỏ app ngày 13/01/2027 | FIX: Dừng mở rộng quảng cáo, sửa luồng onboarding và chất lượng nhận giọng nói tiếng Việt (chỉ FIX 1 lần) |
| Ngày 60 | L2 · Giữ chân ngày 30 (D30 Retention) | ≥ 25% trên cohort mới sau khi sửa onboarding và lọc kênh quảng cáo | Biểu đồ cohort retention W0–W4 xuất từ hệ thống analytics ngày 12/02/2027 | PIVOT: Thu hẹp tệp khách hàng từ cá nhân đại trà sang nhóm chuyên họp (PM/Sales) hoặc chuyển sang gói B2B cho đội nhóm |
| Ngày 90 | O2 · Rời bỏ thuê bao hằng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng (để đảm bảo LTV/CAC ≥ 3) | Báo cáo gia hạn thuê bao từ cổng thanh toán Stripe / App Store tháng 3/2027 (ngày 14/03/2027) | KILL: Ngừng đốt ngân sách quảng cáo B2C, dừng đầu tư mở rộng mô hình thuê bao cá nhân 99.000đ/tháng |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 (Ngày 90), tỷ lệ giữ chân tuần 4 (L2) của 2 đợt mới nhất vẫn < 15% hoặc tỷ lệ rời bỏ thuê bao hằng tháng (O2) > 8,4% sau khi đã FIX onboarding ở Ngày 30, dừng toàn bộ mô hình B2C cá nhân 99.000đ/tháng.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O2 · Tỷ lệ rời bỏ thuê bao hằng tháng | Chờ đủ 1 chu kỳ gia hạn đầu tiên của 610 thuê bao trả tiền và xuất log huỷ/lỗi thẻ từ cổng thanh toán | 14/01/2027 |
| G1 · Tỷ lệ LTV / CAC | Phụ thuộc số O2 thực tế sau chu kỳ gia hạn tháng đầu để tính LTV trên lãi gộp | 14/01/2027 |
