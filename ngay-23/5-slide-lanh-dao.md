# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Xin duyệt 3 tháng thử nghiệm với 3 nhà xe khách nhỏ, bắt đầu 28/12/2026: AI soạn sẵn trả lời đặt vé trên Zalo. Đạt khi nhân viên sửa dưới 15% trên 500 tin thật và ít nhất 2/3 nhà xe chịu giá 1.500 đ/tin; chốt lên Mức 1 hay dừng vào 12/02/2027. |
| 2. Ba việc chính | Đến 14/03/2027 (giao): nhân viên duyệt nháp AI, đủ cổng thì chuyển Mức 1; xong bộ đề 200 ca và câu báo khách đang chat với AI. Ngày 12/06/2027 (quyết định): cho AI tự gửi mọi trả lời, Mức 2, biên 74%. Khi nhà xe có API sơ đồ ghế: thử AI tự giữ chỗ. |
| 3. Cần gì | Ngân sách trần 60 triệu đ cho 3 tháng. Nhân sự: 1 kỹ sư, 1 người lo tuân thủ, mỗi ca 2 nhân viên trực tin. Dữ liệu: lịch chạy của 3 nhà xe và tin nhắn thật đã xóa số điện thoại. Giờ chuyên gia: trưởng ca bỏ khoảng 20 giờ chấm bộ đề 200 ca (ước lượng). |
| 4. Rủi ro lớn nhất | Đáng lo nhất: nhân viên bấm gửi nháp không đọc, để AI nhận một chuyến không tồn tại. Phát hiện sớm: nhật ký mọi lượt AI; ở Mức 1, một lỗi như vậy tới khách là quay về Mức 0 trong ngày; muốn lên Mức 2, người duyệt phải bắt ≥ 18/20 ca lỗi cài sẵn. |
| 5. Khi nào xem lại | Lịch cố định: 13/01/2027 (ngày 30) xem tỷ lệ sửa nháp và bộ đề; 12/02/2027 (ngày 60) xét cổng Mức 1 và giá; 14/03/2027 (ngày 90) chọn đi tiếp, sửa, đổi hướng hay dừng. Theo sự kiện: có mô hình mới thì chạy lại bộ đề, tính lại chi phí mỗi tin rồi mới đổi. |

## B · Slide

- Link hoặc file slide: [Slide](slide-lanh-dao.pdf) (trang 1: năm ô; trang 2: bảng lộ trình ba tầng)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Em cam kết ba mốc giao: 28/12/2026 bật Mức 0 ở 3 nhà xe, 13/01/2027 có bộ đề 200 ca, và chậm nhất 14/03/2027 bật Mức 1 nếu ngày 60 qua cổng (sửa dưới 15% trên 500 tin, 0 lỗi nghiêm trọng trên 1.000 tin). Mức 2 em chỉ hứa ngày ra quyết định là 12/06/2027, chưa hứa ngày giao. AI tự giữ chỗ không có ngày: chỉ xem xét khi nhà xe có API sơ đồ ghế và Mức 2 vẫn giữ biên ≥ 60%. |
| Nếu sai thì sao? | Em đặt sẵn hai điểm dừng. Ngày 12/02/2027, nếu nhân viên còn sửa từ 25% bản nháp trở lên hoặc chưa tới 2/3 nhà xe chấp nhận 1.500 đ/tin, em ngừng mở rộng, giữ Mức 0 và làm lại prompt hoặc gói giá; thấy dấu hiệu trượt ở buổi rà soát ngày 30 thì em báo trước. Ở Mức 1, chỉ một lỗi nhận chuyến không có tới khách là lùi Mức 0 trong ngày. Lỗ tối đa 60 triệu đ cho 3 tháng. |
