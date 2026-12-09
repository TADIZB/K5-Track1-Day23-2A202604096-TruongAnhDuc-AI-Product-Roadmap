# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

Công cụ: Claude (Claude Code trong VS Code).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn sản phẩm (NV0) | Gợi ý 3 hướng sản phẩm, trong đó có chatbot tư vấn và đặt lịch cho phòng khám | Chọn hướng y tế vì buổi trước tôi đã làm sản phẩm y tế | Giữ hướng y tế; thu hẹp phạm vi AI về câu hỏi hành chính, không chẩn đoán |
| Đầu vào và chỉ số (NV0) | Soạn bảng 6 đầu vào và chỉ số Sao Bắc Đẩu | Xác nhận chưa có CS9, bộ đề, kế hoạch tuân thủ nên cả 6 dòng là `Chưa` | Kiểm mỗi dòng `Chưa` đều có việc tương ứng ở bảng 1 (việc 1, 2, 10) |
| Giả thuyết và chấm điểm (NV1–2) | Viết 10 giả thuyết, chấm 7 yếu tố; nhận xét việc 8 (tóm tắt) và việc 9 (chẩn đoán) có rủi ro bị nuốt cao vì mô hình nền miễn phí đã làm được | Đọc lại từng hệ số; bộ đề `Chưa` nên giữ Sẵn sàng đánh giá ≤ 0,3; không việc nào tự tin 1 vì chưa có số đo | Đồng ý rủi ro bị nuốt 0,8 và 0,9; việc 8 chọn Chờ, việc 9 Không làm. Điểm và Hạng do `tinh_diem.py` tính |
| Mức tự động và chi phí (NV3) | Soạn 4 mức, cổng theo quy tắc ba, và các số ước lượng ở mục B | Kiểm cỡ mẫu với bảng ở docs/06: 500 ca cho lỗi < 0,6%, 1.000 ca cho < 0,3%, 3.000 ca cho < 0,1% | Mọi số ở mục B ghi là ước lượng, tự tin 0,5. Kết luận ban đầu ghi biên Mức 1 tụt dưới 60% khi duyệt > 50%; tính lại ra ngưỡng khoảng 56% và đã sửa |
| Lộ trình và rà soát (NV4) | Soạn bảng ba tầng, 7 dòng rà soát, 3 lý do khám nghiệm trước | Kiểm tầng Sau này không có ngày; điều kiện dừng đo được với khoảng 9.000 hội thoại trong 3 tháng | Điều kiện dừng dùng tỷ lệ AI tự xử lý và số ca bỏ sót, không dùng tỷ lệ rời bỏ của phòng khám vì với 3 phòng khám thì tỷ lệ rời bỏ không có ý nghĩa |
| Slide (NV5) | Rút gọn 5 ô dưới 60 chữ, dựng slide và xuất PDF | Đối chiếu từng số trên slide với bảng ba tầng: 3 phòng khám, ≥ 50%, ngày 90, ngày 180, 50 triệu | <!-- Bạn điền: đã đọc lại slide chưa, có sửa câu nào bằng lời của mình không --> |
