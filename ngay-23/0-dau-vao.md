# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: trợ lý AI nhắn tin qua Zalo OA và website của phòng khám đa khoa tư nhân, trả lời câu hỏi hành chính (giờ khám, giá dịch vụ, bác sĩ, chuẩn bị trước xét nghiệm) và đặt lịch khám cho bệnh nhân. AI **không** chẩn đoán, không kê đơn; gặp triệu chứng nguy hiểm thì chuyển ngay cho nhân viên y tế.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Không có | Ước lượng nhanh chi phí mỗi hội thoại và giá gói ở NV3 mục B, ghi rõ "ước lượng", tự tin 0,5. Sau 30 ngày thử nghiệm thay bằng số đo thật |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Chưa | Không có | Liệt kê việc từ mô tả sản phẩm và quy trình lễ tân hiện tại của phòng khám (bảng 1). Phỏng vấn 5 lễ tân trong 2 tuần đầu để kiểm giả thuyết "câu hỏi hành chính chiếm hơn nửa tin nhắn" |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Không có | Việc 10 (nhật ký từng lượt AI và bảng giám sát) tạo bộ bằng chứng; việc 1 tạo báo cáo đánh giá. Cả hai ở tầng Bây giờ |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Không có | Việc 1: xây bộ đề chuẩn 300 câu hỏi hành chính + 100 ca triệu chứng nguy hiểm, có đáp án, ở tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Không có | Việc 2: phân loại rủi ro và quy trình xin đồng ý xử lý dữ liệu sức khỏe (dữ liệu cá nhân nhạy cảm), ở tầng Bây giờ, phải xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Không có | Dùng lịch rà soát mẫu ở Nhiệm vụ 4 (`4-ra-soat.md`); bảng giám sát lấy từ việc 10 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số bệnh nhân mỗi tuần được trả lời đúng và đặt được lịch khám trong vòng 5 phút kể từ khi nhắn tin
- Chỉ số đầu vào 1: tỷ lệ tin nhắn AI tự xử lý đúng mà lễ tân không phải sửa (%, đo hằng tuần)
- Chỉ số đầu vào 2: thời gian phản hồi trung vị của tin nhắn đầu tiên (phút, đo hằng tuần)
- Chỉ số đầu vào 3: tỷ lệ ca có triệu chứng nguy hiểm được chuyển cho nhân viên y tế trong 2 phút (%, đo hằng tuần)
