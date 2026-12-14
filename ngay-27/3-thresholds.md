# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt tuần đầu (W1 Activation) | ≥ 40% | 25% – 39% | < 25% | NGÀNH: Amplitude / Mixpanel B2C Productivity Benchmark (deck Day 27) · kiểm tra 14/12/2026 | App năng suất B2C cần tối thiểu 40% người mới hoàn thành việc lõi trong tuần đầu; dưới 25% cho thấy luồng onboarding hoặc chất lượng biên bản đầu tiên đang gãy. |
| L2 | Giữ chân ngày 30 (D30 Retention) | ≥ 25% | 15% – 24% | < 15% | NGÀNH: RevenueCat B2C Productivity Benchmark (deck Day 27) · kiểm tra 14/12/2026 | Nhóm top quartile app năng suất B2C đạt D30 từ 25% trở lên; dưới 15% nghĩa là sản phẩm chưa tạo được thói quen họp hằng tuần và sẽ kéo churn tăng mạnh. |
| O1 | Tỷ lệ chuyển đổi Free → Paid (30 ngày) | ≥ 5,0% | 2,5% – 4,9% | < 2,5% | NGÀNH: RevenueCat Freemium B2C Benchmark (deck Day 27) · kiểm tra 14/12/2026 · TỰ TÍNH: xem phép tính O1 | Dưới 2,5% nghĩa là cần hơn 40 người dùng miễn phí (tốn > 100.000đ chi phí AI/tháng) mới có 1 người trả 99.000đ, khiến chi phí gói Free ăn sạch doanh thu. |
| O2 | Tỷ lệ rời bỏ thuê bao hằng tháng (Monthly Paid Churn) | ≤ 5,6% | 5,7% – 8,4% | > 8,4% | TỰ TÍNH: xem phép tính O2 | Suy ngược từ Khối 1 để đạt mục tiêu LTV/CAC ≥ 3 thì churn tối đa là 5,6%/tháng; vượt 8,4% kéo LTV/CAC xuống dưới 2,0. |
| O3 | Chi phí AI nhóm 10% dùng nặng nhất (P90 AI Cost) | ≤ 69.000đ/tháng | 69.001đ – 85.000đ/tháng | > 85.000đ/tháng | TỰ TÍNH: xem phép tính O3 | Giá gói là 99.000đ/tháng nên mức > 85.000đ đẩy lãi gộp nhóm dùng nặng xuống dưới 14.000đ/tháng (cần > 30 tháng hoàn vốn CAC) và sát ngưỡng lỗ trực tiếp. |
| G1 | Tỷ lệ LTV / CAC | ≥ 3,0 | 2,0 – 2,9 | < 2,0 | TỰ TÍNH: xem phép tính G1 | Bám sát mục tiêu công ty trong Khối 1 (LTV/CAC ≥ 3); dưới 2,0 không đủ biên an toàn để chi quảng cáo B2C bền vững. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | 6,1 – 8,0 tháng | > 8,0 tháng | TỰ TÍNH: xem phép tính G2 | Bám sát mục tiêu hoàn vốn CAC ≤ 6 tháng trong Khối 1; hiện Khối 1 đã ở mức 5,92 tháng nên vượt 8 tháng sẽ gây áp lực dòng tiền nặng. |

## Phép tính TỰ TÍNH

### O1

- Dữ liệu Khối 1: Giá gói tháng = 99.000đ · Chi phí AI mỗi người dùng miễn phí = 2.500đ/tháng.
- Điểm hoà vốn chi phí AI của nhóm Free so với doanh thu 1 người trả tiền = 99.000 ÷ 2.500 = 39,6 người dùng miễn phí trên 1 người trả tiền.
- Tỷ lệ chuyển đổi tối thiểu để chi phí AI nhóm Free không vượt doanh thu gói Paid = 1 ÷ 39,6 ≈ 2,53% (chốt ngưỡng Đỏ < 2,5%).

### O2

- Dữ liệu Khối 1: Giá gói tháng = 99.000đ · Chi phí AI trung bình mỗi người trả tiền = 28.000đ/tháng · CAC = 420.000đ · Mục tiêu LTV/CAC ≥ 3.
- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ/tháng.
- LTV tối thiểu để đạt LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ.
- Số tháng ở lại trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Tỷ lệ rời bỏ hằng tháng tối đa (ngưỡng Xanh) = 1 ÷ 17,75 ≈ 5,63% (chốt Xanh ≤ 5,6%).
- Tại ngưỡng LTV/CAC = 2,0: LTV = 2 × 420.000 = 840.000đ → số tháng ở lại = 840.000 ÷ 71.000 ≈ 11,83 tháng → Churn tối đa = 1 ÷ 11,83 ≈ 8,45% (chốt Đỏ > 8,4%).

### O3

- Dữ liệu Khối 1: Giá gói tháng = 99.000đ · Chi phí AI nhóm 10% dùng nặng = 85.000đ/tháng · CAC = 420.000đ.
- Muốn nhóm 10% dùng nặng vẫn giữ biên lãi gộp tối thiểu 30% (không gây lỗ đơn vị): Chi phí AI tối đa = 99.000 × (1 − 0,30) = 69.300đ/tháng (chốt Xanh ≤ 69.000đ/tháng).
- Tại mức 85.000đ/tháng (Khối 1): Lãi gộp còn lại = 99.000 − 85.000 = 14.000đ/tháng → Thời gian hoàn vốn CAC của nhóm này = 420.000 ÷ 14.000 = 30 tháng (gấp 5 lần mục tiêu 6 tháng) → chốt Đỏ > 85.000đ/tháng.

### G1

- Dữ liệu Khối 1: Mục tiêu công ty LTV/CAC ≥ 3 · CAC = 420.000đ · Lãi gộp/tháng = 99.000 − 28.000 = 71.000đ.
- Tại mức churn Xanh 5,6%: LTV = 71.000 ÷ 0,056 ≈ 1.267.857đ → LTV/CAC = 1.267.857 ÷ 420.000 ≈ 3,02 (đạt mục tiêu ≥ 3,0).
- Chốt Xanh ≥ 3,0 (đạt mục tiêu Khối 1), Vàng 2,0–2,9, Đỏ < 2,0.

### G2

- Dữ liệu Khối 1: CAC = 420.000đ · Lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng · Mục tiêu hoàn vốn ≤ 6 tháng.
- Thời gian hoàn vốn theo Khối 1 = 420.000 ÷ 71.000 ≈ 5,92 tháng (sát ngưỡng mục tiêu).
- Chốt Xanh ≤ 6,0 tháng, Vàng 6,1–8,0 tháng, Đỏ > 8,0 tháng.
