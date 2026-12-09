# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính được thiết kế mức tự động: **trả lời tin nhắn hành chính của bệnh nhân** (việc 3 → việc 4 ở bảng 1). Lỗi nghiêm trọng gồm: sai giá, sai giờ khám, và bỏ sót ca có triệu chứng nguy hiểm.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn sẵn câu trả lời cho mọi tin nhắn, gắn cờ tin có triệu chứng nguy hiểm | Lễ tân đọc, sửa và tự bấm gửi mọi tin; điều dưỡng xử lý mọi tin bị gắn cờ | Không cần: điểm xuất phát | Dữ liệu: bảng giá, giờ khám, lịch bác sĩ dạng file. Hạ tầng: hàng chờ duyệt, nhật ký từng lượt. Tuân thủ: báo bệnh nhân đang trò chuyện với AI, xin đồng ý xử lý dữ liệu. Con người: 2 lễ tân được hướng dẫn duyệt | 100% | Lễ tân |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi câu trả lời cho 3 nhóm câu hỏi đã qua cổng: giờ khám, giá dịch vụ, chuẩn bị trước xét nghiệm | Lễ tân duyệt mẫu ngẫu nhiên 30% tin AI đã gửi và mọi ca AI không chắc; điều dưỡng xử lý ca nguy hiểm | Lễ tân phải sửa < 15% trên ≥ 500 hội thoại; 0 lỗi nghiêm trọng trên ≥ 500 ca (lỗi thật < 0,6%); 0 ca bỏ sót trên 100 ca nguy hiểm của bộ đề. Người xác nhận: trưởng nhóm sản phẩm và điều dưỡng trưởng phòng khám, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề 400 ca (việc 1). Hạ tầng: bảng giám sát hằng ngày (việc 10), nút "chuyển người". Tuân thủ: đồng ý xử lý dữ liệu đã bật 100%. Con người: điều dưỡng trực ca nguy hiểm trong giờ mở cửa | 40% | Lễ tân (mẫu 30% + ca AI không chắc); điều dưỡng (ca nguy hiểm) |
| Mức 2 · Tự động một phần | Tự trả lời mọi câu hỏi hành chính và tự đặt lịch đơn giản, tự chuyển người khi không chắc hoặc gặp triệu chứng | Lễ tân chỉ xử lý ca AI chuyển lên và kiểm tra ngẫu nhiên 5%; điều dưỡng xử lý ca nguy hiểm | Trả lời đúng ≥ 97% trên ≥ 500 ca của bộ đề; 0 ca bỏ sót triệu chứng nguy hiểm trên ≥ 1.000 hội thoại thật (lỗi thật < 0,3%); khiếu nại < 1%. Người xác nhận: giám đốc chuyên môn phòng khám ký biên bản | Dữ liệu: bộ đề mở rộng 500 ca, bảng giá tự đồng bộ từ phần mềm phòng khám. Hạ tầng: tích hợp lịch bác sĩ, cảnh báo tự động khi tỷ lệ chuyển người tăng. Tuân thủ: phân loại rủi ro đã ký (việc 2). Con người: người có quyền tắt AI 24 giờ, cài 5 ca sai mỗi tuần để đo lễ tân còn bắt lỗi | 15% | Lễ tân (ca chuyển lên + kiểm tra 5%) |
| Mức 3 · Tự động có giám sát | Làm trọn hội thoại hành chính và đặt, đổi, hủy lịch trong phạm vi; chỉ chuyển người ca ngoại lệ và ca nguy hiểm | Quản lý phòng khám theo dõi bảng số liệu hằng ngày, xử lý ngoại lệ; điều dưỡng xử lý ca nguy hiểm | 0 lỗi nghiêm trọng trên ≥ 3.000 hội thoại thật (lỗi thật < 0,1%); khiếu nại < 0,5% trên ≥ 3.000 hội thoại; tỷ lệ bệnh nhân không đến không cao hơn nhóm phòng khám không dùng. Người xác nhận: giám đốc phòng khám và trưởng nhóm sản phẩm | Dữ liệu: nhật ký ≥ 3 tháng ở Mức 2. Hạ tầng: tự lùi về Mức 2 khi khiếu nại > 1% trong 7 ngày. Tuân thủ: rà soát lại phân loại rủi ro, lưu vết đủ để giải trình. Con người: kế hoạch giữ kỹ năng cho lễ tân (mỗi tuần tự xử lý 1 ca) | 5% | Quản lý phòng khám (ngoại lệ); điều dưỡng (ca nguy hiểm) |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 150
- Chi phí hạ tầng, công cụ khác mỗi việc: 100
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 40.000
- Doanh thu hoặc giá trị mỗi việc: 2.500
- Nguồn các số trên: ước lượng của nhóm, chưa có CS9. Mô hình: một hội thoại khoảng 4.000 token vào và 500 token ra với mô hình tầm trung, khoảng 150 đồng. Hạ tầng: máy chủ, lưu nhật ký, phí tin nhắn Zalo OA chia theo hội thoại, khoảng 100 đồng. Duyệt: lễ tân đọc và sửa một hội thoại khoảng 2 phút; lương lễ tân khoảng 7 triệu/tháng cộng chi phí khác, làm tròn 40.000 đồng/giờ. Doanh thu: gói 2.500.000 đồng/tháng cho một phòng khám nhận khoảng 1.000 hội thoại/tháng, tức 2.500 đồng/hội thoại. Tự tin 0,5; thay bằng số đo thật ở rà soát ngày 30

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.583 | 37% |
| Mức 1 | 40% | 783 | 69% |
| Mức 2 | 15% | 450 | 82% |
| Mức 3 | 5% | 317 | 87% |

- Kết luận từ bảng C: nhóm cần biên ≥ 60%. Mức 0 (duyệt 100%) chỉ đạt 37% nên phải ngắn, tối đa 30 ngày, chỉ để thu dữ liệu cho cổng Mức 1. Biên đạt 69% từ Mức 1, nhưng sát ngưỡng: nếu tỷ lệ duyệt thật vượt khoảng 56% (ca AI không chắc nhiều hơn dự kiến) thì biên tụt dưới 60%. Đích là Mức 2 (biên 82%); Mức 3 chỉ thêm 5 điểm biên (87%) nên không đáng đánh đổi rủi ro an toàn bệnh nhân nếu chưa qua cổng 3.000 hội thoại.
