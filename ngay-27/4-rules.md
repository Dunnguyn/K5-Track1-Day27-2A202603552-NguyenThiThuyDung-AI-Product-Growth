# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 < 25%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 200 tài khoản đăng ký mới
- THÌ: Dừng toàn bộ chiến dịch quảng cáo trả phí mới, rút 100% thời gian PM và kỹ sư trong tuần tới để mổ xẻ 20 phiên ghi âm thất bại đầu tiên và sửa luồng onboarding.
- KHÔNG THÌ: Không được đổ thêm tiền quảng cáo để bù lượng người dùng kích hoạt thiếu hụt.

## Luật 2 · L2 ⏹
- NẾU: L2 < 15%
- TRONG: 2 đợt đăng ký (cohort) liên tiếp
- VÀ: mỗi đợt có ≥ 150 tài khoản đã kích hoạt tuần đầu
- THÌ: Đóng băng toàn bộ backlog tính năng mới trong 2 tuần, gọi phỏng vấn 15 người dùng ngừng sử dụng sau tuần đầu để tìm nguyên nhân bỏ app và sửa lỗi chất lượng biên bản.
- KHÔNG THÌ: Không được xây thêm tính năng phụ hoặc gửi spam thông báo đẩy hằng ngày để ép người dùng mở app.

## Luật 3 · O1 ⏹
- NẾU: O1 < 2,5%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi cohort có ≥ 300 người dùng gói miễn phí
- THÌ: Cắt hạn mức gói miễn phí từ 3 cuộc họp/tháng xuống 2 cuộc họp tối đa 30 phút/cuộc và đặt màn hình nâng cấp ngay sau khi hoàn tất biên bản thứ 2.
- KHÔNG THÌ: Không được nới thêm hạn mức miễn phí hay kéo dài thời gian dùng thử với hy vọng người dùng sẽ tự trả tiền.

## Luật 4 · O2
- NẾU: O2 > 8,4%
- TRONG: 2 tháng liên tiếp
- VÀ: có ≥ 100 thuê bao trả tiền hoạt động đầu tháng
- THÌ: Gọi trực tiếp cho 10 thuê bao vừa huỷ gần nhất vào sáng thứ Hai, bật khảo sát 1 câu bắt buộc tại nút huỷ gói và triển khai gói năm chiết khấu 20% cho người đã dùng ≥ 2 tháng.
- KHÔNG THÌ: Không được giảm giá gói tháng đại trà để kéo người dùng mới bù vào tỷ lệ rời bỏ.

## Luật 5 · O3
- NẾU: O3 > 85.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm top 10% có ≥ 20 thuê bao trả tiền
- THÌ: Tách gói Pro giới hạn 30 giờ ghi âm/tháng (99.000đ) và gói Power không giới hạn (249.000đ), đồng thời chuyển cuộc họp > 60 phút sang mô hình tóm tắt nhẹ hơn để giảm chi phí token.
- KHÔNG THÌ: Không được giữ gói không giới hạn 99.000đ rồi âm thầm bóp chất lượng biên bản của toàn bộ người dùng thường.

## Guardrail

- Khi đẩy O1 (siết gói miễn phí) hoặc giảm O3 (đổi sang mô hình AI nhẹ hơn), L1 (Kích hoạt tuần đầu) không được giảm xuống dưới 35% và O2 (Monthly Paid Churn) không được tăng vượt 5,6%; nếu vi phạm thì thay đổi đó không tính là thắng và phải hoàn tác ngay.
