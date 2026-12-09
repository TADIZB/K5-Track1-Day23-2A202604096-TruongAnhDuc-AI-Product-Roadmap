# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

Quy mô thử nghiệm: 3 phòng khám, khoảng 1.000 hội thoại mỗi phòng khám mỗi tháng (ước lượng), tức khoảng 9.000 hội thoại trong 3 tháng. "Ngày N" tính từ ngày bắt đầu thử nghiệm.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Việc nền: bộ đề 400 ca (việc 1), phân loại rủi ro và đồng ý dữ liệu (việc 2), nhật ký và bảng giám sát (việc 10), nhận diện triệu chứng nguy hiểm (việc 6). Việc AI: soạn sẵn cho lễ tân duyệt (việc 3) rồi tự trả lời câu hỏi hành chính (việc 4) | AI tự trả lời mọi câu hỏi hành chính, tự chuyển người khi không chắc (việc 4 ở Mức 2); AI tự đặt, đổi, hủy lịch khám (việc 5) | Mở rộng thêm phòng khám; thử Mức 3 cho hội thoại hành chính; xem lại phiếu tóm tắt cho bác sĩ (việc 8) |
| 2. Giả thuyết | Câu hỏi hành chính chiếm hơn nửa tin nhắn; AI trả lời đúng sẽ giải phóng thời gian lễ tân mà không bỏ sót ca nguy hiểm, và phòng khám sẵn sàng trả 2,5 triệu/tháng | Cho bệnh nhân tự đặt lịch trong hội thoại, cả ngoài giờ, sẽ tăng số lịch đặt được và giữ biên ≥ 80% | Sản phẩm giữ được khi mở rộng sang phòng khám mới mà không phải duyệt nhiều hơn |
| 3. Chỉ số và ngưỡng | AI tự xử lý ≥ 50% tin nhắn; lễ tân sửa < 15%; 0 ca bỏ sót triệu chứng nguy hiểm; phản hồi trung vị < 5 phút | Đúng ≥ 97% trên bộ đề; lịch đặt qua AI ngoài giờ ≥ 20% tổng lịch; đặt trùng lịch = 0; khiếu nại < 1% | Khiếu nại < 0,5%; biên ≥ 80% ở phòng khám mới sau 1 tháng |
| 4. Mức tự động | Mức 0 → Mức 1 | Mức 1 → Mức 2 | Mức 2, thử Mức 3 với 1 phòng khám |
| 5. Cổng đánh giá | Lên Mức 1: lễ tân sửa < 15% trên ≥ 500 hội thoại; 0 lỗi nghiêm trọng trên ≥ 500 ca; 0 ca bỏ sót trên 100 ca nguy hiểm của bộ đề. Xác nhận: trưởng nhóm sản phẩm và điều dưỡng trưởng | Lên Mức 2: đúng ≥ 97% trên ≥ 500 ca của bộ đề; 0 ca bỏ sót trên ≥ 1.000 hội thoại thật. Xác nhận: giám đốc chuyên môn | Lên Mức 3: 0 lỗi nghiêm trọng trên ≥ 3.000 hội thoại; khiếu nại < 0,5% |
| 6. Điều kiện cần | Dữ liệu: bảng giá, giờ khám, lịch bác sĩ của 3 phòng khám. Hạ tầng: kết nối Zalo OA, hàng chờ duyệt, nhật ký. Tuân thủ: báo "đang trò chuyện với AI", xin đồng ý xử lý dữ liệu sức khỏe. Con người: 2 lễ tân duyệt, 1 điều dưỡng trực ca nguy hiểm | Tích hợp phần mềm quản lý lịch của phòng khám; phân loại rủi ro đã ký; người có quyền tắt AI | Nhật ký ≥ 3 tháng ở Mức 2; quy trình đưa phòng khám mới vào trong 1 tuần |
| 7. Căn cứ kinh tế | Ước lượng (chưa có CS9): biên Mức 0 37%, Mức 1 69% (bảng C). Doanh thu thử nghiệm 3 × 2,5 triệu = 7,5 triệu/tháng. Ngân sách thử nghiệm tối đa 50 triệu (ước lượng) nên chỉ thử 3 phòng khám, không mở rộng trước khi qua cổng Mức 1 | Mở rộng khi lên Mức 2 (biên 82%, chi phí 450 đồng/hội thoại) | Chỉ làm nếu giữ biên ≥ 80%; Mức 3 chỉ thêm 5 điểm biên (87%) |
| 8. Điều kiện dừng | NẾU có ≥ 1 ca bỏ sót triệu chứng nguy hiểm trên hội thoại thật THÌ lùi ngay về Mức 0. NẾU VÀO ngày 90 AI tự xử lý dưới 30% tin nhắn hoặc lễ tân sửa > 30% THÌ dừng mở rộng, lùi về Mức 0 và thiết kế lại phạm vi câu hỏi | NẾU khiếu nại > 1% trong 7 ngày hoặc đặt trùng lịch > 0 THÌ lùi về Mức 1 | Nền tảng lớn ra tính năng đặt lịch AI miễn phí cho phòng khám THÌ chuyển sang Mua phần đặt lịch, giữ phần dữ liệu riêng |

- Ngày giao của tầng Bây giờ: ngày 90 (Mức 0 chạy từ ngày 1, đích qua cổng Mức 1 trước ngày 60, báo cáo ngày 90)
- Ngày ra quyết định của tầng Tiếp theo: ngày 180 (quyết định có lên Mức 2 và mở rộng thêm phòng khám hay không)
