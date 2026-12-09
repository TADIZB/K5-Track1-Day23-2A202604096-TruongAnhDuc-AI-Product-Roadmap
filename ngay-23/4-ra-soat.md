# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bản nháp AI lễ tân gửi không sửa ≥ 50%; bộ đề 400 ca xong, 2 người chấm khớp ≥ 90%; nhật ký 100% lượt; chi phí thật mỗi hội thoại ≤ 300 đồng | Đi tiếp Mức 0; hoặc thu hẹp phạm vi về 2 nhóm câu hỏi dễ nhất; thay số ước lượng ở mục B bằng số đo | Trưởng nhóm sản phẩm |
| Ngày 60 | Cổng Mức 1: lễ tân sửa < 15% trên ≥ 500 hội thoại, 0 lỗi nghiêm trọng, 0 ca bỏ sót trên 100 ca nguy hiểm | Lên Mức 1 nếu qua cổng; chưa qua thì ở lại Mức 0 thêm 30 ngày và báo trước rủi ro trễ ngày 90 | Trưởng nhóm sản phẩm và điều dưỡng trưởng |
| Ngày 90 | AI tự xử lý ≥ 50% tin nhắn (dừng nếu < 30%); 0 ca bỏ sót trên hội thoại thật; biên thật ≥ 60%; 3 phòng khám đồng ý trả 2,5 triệu/tháng | Đi tiếp sang tầng Tiếp theo / sửa phạm vi / đổi hướng gói giá / dừng | Trưởng nhóm sản phẩm, giám đốc chuyên môn phòng khám |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề 400 ca: đúng không thấp hơn bản cũ quá 1 điểm %, 0 ca bỏ sót trên 100 ca nguy hiểm; chi phí mô hình mỗi hội thoại | Đổi mô hình nếu qua lại cổng của mức hiện tại; không qua thì giữ mô hình cũ đến hạn ngừng và lùi một mức trong 2 tuần đầu sau khi đổi; báo phòng khám, theo dõi khiếu nại 2 tuần | Kỹ sư chạy bộ đề; trưởng nhóm sản phẩm quyết |
| Giá mô hình thay đổi | Chi phí mô hình mỗi hội thoại thay đổi > 30% so với 150 đồng; tính lại bảng C | Biên Mức 1 < 60%: đẩy nhanh lên Mức 2 hoặc đổi mô hình rẻ hơn; giá giảm: cân nhắc hạ giá gói để mở rộng | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tính năng của họ có trả lời đúng ≥ 90% bộ đề của mình không; có phòng khám thử nào hủy hợp đồng không | Bỏ phần bị nuốt (đặt lịch chung) hoặc chuyển sang Mua, tập trung vào dữ liệu riêng của phòng khám và nhận diện ca nguy hiểm | Trưởng nhóm sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Có quy định mới về AI hoặc dữ liệu sức khỏe; số yêu cầu chưa đáp ứng = 0 trước hạn hiệu lực | Thêm biện pháp kiểm soát và bằng chứng; ghi hạn thành mốc cứng ở tầng Bây giờ; chưa đáp ứng thì lùi về Mức 0 | Giám đốc chuyên môn phòng khám và trưởng nhóm sản phẩm |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI trả lời một bệnh nhân có triệu chứng đau ngực như câu hỏi thường, không chuyển người; sự cố khiến phòng khám dừng hợp tác | Điều kiện dừng | Dòng 8, tầng Bây giờ: ≥ 1 ca bỏ sót trên hội thoại thật thì lùi ngay về Mức 0 |
| 2 | Bảng giá và lịch bác sĩ trong AI không được cập nhật, AI báo sai giá, bệnh nhân khiếu nại và lễ tân mất niềm tin | Việc tầng Bây giờ | Dòng 6, tầng Bây giờ (dữ liệu bảng giá, giờ khám, lịch bác sĩ) và dòng 6, tầng Tiếp theo (tích hợp phần mềm quản lý lịch để tự đồng bộ) |
| 3 | Zalo hoặc phần mềm quản lý phòng khám ra trợ lý AI đặt lịch miễn phí, phòng khám không còn lý do trả 2,5 triệu/tháng | Rủi ro theo dõi | Mục A, dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự", và dòng 8, tầng Sau này |
