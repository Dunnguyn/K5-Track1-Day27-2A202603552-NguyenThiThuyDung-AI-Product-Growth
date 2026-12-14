# Nhật ký hỗ trợ AI

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Phản biện bộ 7 chỉ số và định nghĩa chặt (`2-metrics.csv`) | Bạn chọn và viết trước, AI phản biện | AI gợi ý thêm chỉ số NPS và DAU/MAU; từ chối vì Keeply có nhịp họp theo tuần (không phải hằng ngày) và NPS không viết được cột `predicts` rõ ràng. |
| Suy ngược ngưỡng TỰ TÍNH cho O1, O2, O3, G1, G2 (`3-thresholds.md`) | Bạn tính từ Khối 1, AI kiểm tra lại công thức | Tự bấm máy tính kiểm tra lại: lãi gộp = 99.000 − 28.000 = 71.000đ/tháng; LTV tối thiểu = 3 × 420.000 = 1.260.000đ → churn tối đa = 1 ÷ (1.260.000 ÷ 71.000) ≈ 5,63%. Từ chối gợi ý làm tròn churn thành 6% vì sẽ làm LTV/CAC tụt xuống dưới 3,0. |
| Red-team 5 luật xử lý và vế KHÔNG THÌ (`4-rules.md`) | Bạn viết 5 luật, AI red-team tìm false positive | Nhận góp ý của AI về nhiễu mẫu nhỏ khi chạy quảng cáo nên bổ sung vế `VÀ` (cỡ mẫu tối thiểu ≥ 200 đăng ký/tuần ở Luật 1 và ≥ 150 người kích hoạt ở Luật 2); giữ nguyên vế cấm không đổ thêm ads và không giảm giá đại trà. |
| Đối chiếu số Khối 2 và rà soát cổng 90 ngày (`5-dashboard.md`) | Bạn tính và tô màu, AI soát tính nhất quán với ngưỡng đã commit | Tự kiểm lại toàn bộ phép tính từ Khối 2 (4.080 ÷ 12.000 = 34%, W4 Đợt 3 = 20%, W6 = 13%, 420.000 ÷ 71.000 = 5,92 tháng) và chạy `scripts/kiem_nop_bai.py` để xác nhận thứ tự commit ngưỡng trước khi tô màu. |
