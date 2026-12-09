# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Mọi mốc "ngày N" tính từ ngày bắt đầu thử nghiệm với 3 phòng khám. Mọi số là ước lượng của nhóm (chưa có CS9, chưa có báo cáo đánh giá).

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 300 câu hỏi hành chính + 100 ca triệu chứng nguy hiểm, cho đội sản phẩm và điều dưỡng trưởng | Đo được tỷ lệ đúng và tỷ lệ bỏ sót ca nguy hiểm trước khi bật AI cho bệnh nhân | Ta tin rằng bộ đề 400 ca có đáp án do điều dưỡng duyệt sẽ cho phép đo chất lượng AI trước khi bệnh nhân thật dùng | 2 người chấm khớp ≥ 90% trên 400 ca, trước ngày 30 |
| 2 | Phân loại rủi ro và quy trình xin đồng ý xử lý dữ liệu sức khỏe, cho phòng khám và bệnh nhân | Đủ điều kiện pháp lý để AI xử lý tin nhắn có dữ liệu sức khỏe và lên Mức 2 | Ta tin rằng làm phân loại rủi ro và màn hình xin đồng ý ngay từ tin đầu tiên sẽ cho phép triển khai mà không vi phạm quy định về dữ liệu cá nhân nhạy cảm | 100% hội thoại có bước báo "đang trò chuyện với AI" và xin đồng ý; bản phân loại rủi ro được giám đốc chuyên môn ký, trước ngày 45 |
| 3 | AI soạn sẵn câu trả lời để lễ tân duyệt rồi gửi, cho lễ tân phòng khám | Giảm thời gian lễ tân trả lời tin nhắn | Ta tin rằng lễ tân chỉ cần đọc và sửa bản AI soạn sẽ trả lời nhanh hơn tự gõ | Thời gian phản hồi trung vị giảm từ ước lượng 30 phút xuống < 10 phút, lễ tân sửa < 30% bản nháp, trước ngày 30 |
| 4 | AI tự trả lời câu hỏi hành chính (giờ khám, giá dịch vụ, bác sĩ, chuẩn bị trước xét nghiệm), cho bệnh nhân | Giảm 50% tin nhắn lễ tân phải tự xử lý | Ta tin rằng câu hỏi hành chính chiếm hơn nửa tin nhắn; AI trả lời đúng sẽ giải phóng thời gian lễ tân mà bệnh nhân vẫn được trả lời đúng | AI tự xử lý ≥ 50% tin nhắn, sai giá hoặc giờ = 0 trên ≥ 500 hội thoại, trước ngày 90 |
| 5 | AI tự đặt, đổi, hủy lịch khám nối với lịch bác sĩ, cho bệnh nhân | Tăng số lịch khám đặt được ngoài giờ hành chính | Ta tin rằng cho bệnh nhân đặt lịch ngay trong hội thoại, kể cả buổi tối, sẽ tăng số lịch đặt thành công | Số lịch đặt qua AI ngoài giờ hành chính ≥ 20% tổng lịch, đặt trùng lịch = 0, trước ngày 150 |
| 6 | AI nhận diện triệu chứng nguy hiểm (đau ngực, khó thở, chảy máu nhiều…) và chuyển ngay cho nhân viên y tế, cho bệnh nhân | Không bỏ sót ca cấp cứu khi AI trả lời | Ta tin rằng bộ luật nhận diện + mô hình phân loại sẽ chuyển đúng ca nguy hiểm cho người trước khi AI được tự trả lời | 0 ca bỏ sót trên 100 ca nguy hiểm của bộ đề, chuyển người trong < 2 phút, trước ngày 60 |
| 7 | Nhắn tin nhắc lịch khám và tái khám, cho bệnh nhân đã đặt lịch | Giảm tỷ lệ bệnh nhân đặt lịch rồi không đến | Ta tin rằng nhắc lịch trước 24 giờ sẽ giảm tỷ lệ không đến | Tỷ lệ không đến giảm từ ước lượng 15% xuống < 10% ở phòng khám thử, trước ngày 120 |
| 8 | Tóm tắt triệu chứng bệnh nhân kể trong hội thoại thành phiếu cho bác sĩ đọc trước khám, cho bác sĩ | Bác sĩ đỡ hỏi lại thông tin cơ bản | Ta tin rằng phiếu tóm tắt trước khám sẽ rút ngắn thời gian hỏi bệnh | Bác sĩ đánh giá phiếu đúng ≥ 90% trên 200 phiếu, tiết kiệm ≥ 2 phút mỗi ca, trước ngày 180 |
| 9 | AI tư vấn chẩn đoán sơ bộ từ triệu chứng, cho bệnh nhân | Bệnh nhân biết nên khám chuyên khoa nào | Ta tin rằng gợi ý chuyên khoa từ triệu chứng sẽ giúp bệnh nhân chọn đúng nơi khám | Gợi ý đúng chuyên khoa ≥ 95% trên 500 ca có bác sĩ chấm, trước ngày 270 |
| 10 | Nhật ký từng lượt AI và bảng giám sát (bộ bằng chứng), cho đội sản phẩm và phòng khám | Có số liệu thật để qua cổng và rà soát 30/60/90 | Ta tin rằng ghi lại từng lượt AI kèm kết quả lễ tân sửa hay không sẽ cho số đo đủ tin cậy để quyết định lên mức | 100% lượt AI có nhật ký, bảng giám sát cập nhật hằng ngày, trước ngày 30 |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,5 | 0,2 | 0,1 | 5,13 | 3 | Tự làm | Bộ đề chưa có (NV0 dòng 4) nên mọi cổng chưa đo được; đáp án dựa trên bảng giá, quy trình riêng của phòng khám nên rủi ro bị nuốt 0,1 |
| 2 | 5 | 5 | 0,8 | 2 | 0,4 | 0,3 | 0,1 | 6,41 | 1 | Tự làm | Dữ liệu sức khỏe là dữ liệu nhạy cảm: không có đồng ý và phân loại rủi ro thì không được chạy với bệnh nhân thật (hạn cứng). Tác động 5 vì chặn mọi việc khác |
| 3 | 4 | 3 | 0,8 | 1 | 0,6 | 0,3 | 0,4 | 5,57 | 2 | Tự làm | Công sức 1 (dùng lại mô hình có sẵn, chỉ thêm hàng chờ duyệt); là Mức 0 bắt buộc để thu dữ liệu cho cổng Mức 1 |
| 4 | 5 | 4 | 0,8 | 2 | 0,6 | 0,3 | 0,3 | 4,93 | 4 | Tự làm | Việc AI làm chính của sản phẩm; dữ liệu giá, giờ, bác sĩ riêng của từng phòng khám nên rủi ro bị nuốt 0,3. Sẵn sàng đánh giá 0,3 vì bộ đề chưa có |
| 5 | 4 | 5 | 0,5 | 3 | 0,4 | 0,2 | 0,3 | 1,84 | 6 | Tự làm | Để tầng Tiếp theo: cần tích hợp phần mềm quản lý lịch của phòng khám (sẵn sàng dữ liệu 0,4) và cần Mức 2 của việc 4 trước |
| 6 | 2 | 5 | 0,5 | 2 | 0,3 | 0,1 | 0,3 | 1,28 | 7 | Tự làm | Đổi thứ hạng: hạng thấp vì độ phủ 2 (ít ca) nhưng đưa vào tầng Bây giờ trước việc 5, vì bỏ sót ca cấp cứu là lỗi nghiêm trọng nhất; là điều kiện cần của cổng Mức 1 |
| 7 | 3 | 3 | 0,5 | 2 | 0,5 | 0,2 | 0,5 | 1,14 | 8 | Mua | Tin nhắn nhắc lịch là tính năng chung, phần mềm quản lý phòng khám và dịch vụ tin nhắn Zalo đã có sẵn; rủi ro bị nuốt 0,5 |
| 8 | 3 | 2 | 0,5 | 2 | 0,3 | 0,1 | 0,8 | 0,54 | 9 | Chờ | Rủi ro bị nuốt 0,8: tóm tắt hội thoại là việc mô hình nền làm sẵn; chưa có bộ đề cho phiếu tóm tắt. Xem lại ngày 120 |
| 9 | 5 | 3 | 0,5 | 5 | 0,2 | 0 | 0,9 | 0,45 | 10 | Không làm | Chẩn đoán là hoạt động chuyên môn y tế, rủi ro pháp lý cao; công sức 5, sẵn sàng đánh giá 0, rủi ro bị nuốt 0,9 vì mô hình nền miễn phí đã trả lời câu hỏi sức khỏe chung |
| 10 | 5 | 3 | 0,8 | 2 | 0,7 | 0,5 | 0,2 | 4,32 | 5 | Tự làm | Bộ bằng chứng chưa có (NV0 dòng 3); không có nhật ký thì không đo được cổng và rà soát 30/60/90 |

- Vì sao việc hạng 1 đứng đầu: việc 2 (phân loại rủi ro, đồng ý xử lý dữ liệu sức khỏe) có tác động 5 vì không có nó thì mọi việc AI khác không được chạy với bệnh nhân thật, và rủi ro bị nuốt chỉ 0,1 vì quy trình tuân thủ là riêng của từng phòng khám; điểm cơ bản 10 cao nhất bảng nên dù sẵn sàng trung bình chỉ 0,35 vẫn đứng đầu (6,41).
- Đổi thứ hạng: việc 6 (hạng 7) được đưa vào tầng Bây giờ trước việc 5 (hạng 6), vì bỏ sót ca cấp cứu là lỗi nghiêm trọng nhất và 0 ca bỏ sót là một phần của cổng Mức 1. Việc 10 (hạng 5) cũng vào tầng Bây giờ vì là nguồn số đo cho mọi cổng.
