# Nhập điểm theo lô

[Use Case phân hệ](../usecase/12-nhap-diem-lo.puml) · [Xem sơ đồ](../xem-truoc/12-nhap-diem-lo.svg)

## UC_NDI01 – Tải tệp mẫu nhập điểm

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_NDI01 |
| Name | Tải tệp mẫu nhập điểm |
| Goal | Tải tệp có sẵn danh sách sinh viên và cột điểm theo ma trận câu hỏi–CLO của một bài đánh giá thuộc lớp. |
| Actors | Quản trị viên, Trưởng khoa hoặc Phó khoa theo khoa quản lý học phần, Giảng viên theo lớp phụ trách. Máy chủ xét quyền đọc bài đánh giá. |
| Pre-conditions | Bài đánh giá thuộc lớp, đã khóa cấu trúc hoặc đã nhập điểm, có câu hỏi và có ít nhất một ánh xạ câu hỏi–CLO. |
| Post-conditions | Người dùng nhận CSV hoặc Excel có mã, tên sinh viên đang ghi danh, các cột điểm theo câu hỏi và CLO cùng điểm tối đa. Các ô điểm trong mẫu để trống. |
| Main Flow | 1. Người dùng mở trang nhập điểm của bài và chọn CSV hoặc Excel.<br>2. Máy chủ kiểm tra quyền đọc và tải bài đánh giá. Hệ thống kiểm tra phạm vi lớp, trạng thái và ma trận để xác định các cột điểm.<br>3. Hệ thống lấy danh sách đang ghi danh, đọc hồ sơ sinh viên và sắp theo mã. Tiêu đề cột điểm được dựng từ mã câu hỏi, mã CLO và điểm tối đa.<br>4. Hệ thống trả tệp theo định dạng được chọn. Giao diện tải tệp về để người dùng chuẩn bị dữ liệu. |
| Alternative Flows | **AF1. Tải dưới dạng Excel** (rẽ nhánh từ bước 4).<br>1. Máy chủ dùng nội dung CSV đã dựng để tạo tệp Excel. Kết thúc use case.<br>**AF2. Lớp chưa có sinh viên đang ghi danh** (rẽ nhánh từ bước 3).<br>1. Mẫu có tiêu đề và các cột điểm, chưa có dòng sinh viên. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Ngoài phạm vi quyền đọc hoặc không tìm thấy bài** (bước 2). Máy chủ từ chối.<br>**E2. Bài không thuộc lớp, chưa khóa cấu trúc, chưa có câu hỏi hoặc chưa có ánh xạ** (bước 2). Máy chủ không sinh tệp.<br>**E3. Định dạng yêu cầu sai hoặc không tải được** (bước 4). Hệ thống báo lỗi. |
| Open Issues | Mẫu được sinh theo quyền đọc. Quyền tải mẫu có phạm vi khác quyền tạo và xác nhận lô. |

**AC-NDI01-1.** Với một câu hỏi ánh xạ hai CLO, mẫu có hai cột điểm riêng và chỉ có dòng của sinh viên đang ghi danh.

Sequence và mã nguồn

- [getScoreTemplateCsv()](../sequence-day-du/12-nhap-diem-lo/UC_NDI01-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI01-day-du.svg) · [`score-import.component.ts`](../../LMS-UI/src/app/mng/assessments/score-import/score-import.component.ts#L164) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L93) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L374)

[Sinh cột theo ma trận](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/AssessmentScoreQueryHelper.java)

## UC_NDI02 – Tạo lô nhập điểm

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_NDI02 |
| Name | Tạo lô nhập điểm |
| Goal | Tiếp nhận tệp điểm, chính sách nhập lại và ánh xạ cột, lưu tệp gốc để kiểm tra và xác nhận ở các bước sau. |
| Actors | Quản trị viên hoặc Giảng viên đang được phân công lớp. |
| Pre-conditions | Có bài đánh giá thuộc đúng lớp, đã khóa cấu trúc hoặc đã nhập điểm. Lớp chưa khóa sổ điểm. Tệp có tiêu đề và ít nhất một dòng dữ liệu, tối đa 5.000 dòng không rỗng. |
| Post-conditions | Máy chủ lưu bản gốc và tạo lô ở trạng thái đã tải lên, kèm nguồn tệp, dấu kiểm tra toàn vẹn, chính sách và ánh xạ cột. Giao diện hiện tại tự gọi bước kiểm tra lô sau khi tạo. |
| Main Flow | 1. Người dùng chọn tệp CSV hoặc Excel và chọn chính sách từ chối xung đột hoặc ghi đè. Khi ghi đè, người dùng nhập lý do không quá 500 ký tự.<br>2. Máy chủ kiểm tra quyền, lớp, bài đánh giá, trạng thái nhập điểm và chính sách. Với chính sách từ chối xung đột, máy chủ kiểm tra tệp có nội dung giống hệt lô đã xác nhận trên cùng bài hay không.<br>3. Máy chủ đọc bảng, xác định cột mã sinh viên và cột điểm theo từng câu hỏi–CLO. Máy chủ ưu tiên ánh xạ được yêu cầu; nếu không có thì thử tự nhận diện, rồi dùng lại ánh xạ gần nhất nếu không nhận diện được.<br>4. Hệ thống kiểm tra các cột được ánh xạ đều tồn tại. Máy chủ lưu tệp nguyên trạng, tạo bản ghi lô và trả kết quả.<br>5. Khi tạo thành công, màn hình nhập điểm gọi kiểm tra lô theo UC_NDI04. |
| Alternative Flows | **AF1. Chỉ đọc trước cấu trúc tệp** (rẽ nhánh từ bước 1).<br>1. Thành phần gọi gửi tệp để lấy tên cột không rỗng và số dòng dữ liệu.<br>2. Hệ thống trả cấu trúc tệp, chưa tạo lô và chưa lưu điểm. Kết thúc use case.<br>**AF2. Dùng ánh xạ của lô trước** (rẽ nhánh từ bước 3).<br>1. Nếu không tự nhận diện được, máy chủ lấy ánh xạ từ lô có ánh xạ mới nhất của cùng lớp và bài.<br>2. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Không đủ quyền, bài không thuộc lớp, cấu trúc bài chưa khóa hoặc lớp đã khóa sổ** (bước 2). Yêu cầu bị từ chối.<br>**E2. Chính sách không hợp lệ hoặc thiếu lý do ghi đè** (bước 2). Hệ thống báo lỗi dữ liệu.<br>**E3. Tệp đã được xác nhận với cùng bài và chính sách từ chối xung đột** (bước 2). Hệ thống trả lỗi trùng tệp.<br>**E4. Tệp lỗi, tiêu đề lặp, không suy ra ánh xạ hoặc thiếu cột ánh xạ** (bước 3 hoặc 4). Máy chủ từ chối trước khi tạo lô.<br>**E5. Lưu bản ghi lô thất bại sau khi lưu tệp** (bước 4). Máy chủ thử dọn tệp đã lưu và trả lỗi. |
| Open Issues | Xem trước cấu trúc tệp có điểm gọi ở service Angular, chưa thấy màn hình gọi trực tiếp. Màn hình hiện gửi tệp để tự nhận diện ánh xạ rồi tự gọi kiểm tra lô. |

**AC-NDI02-1.** Tạo lô ở chế độ ghi đè thiếu lý do bị từ chối. Tạo thành công trả trạng thái đã tải lên, trước khi bước tự động kiểm tra hoàn tất.

Sequence và mã nguồn

- [previewFile()](../sequence-day-du/12-nhap-diem-lo/UC_NDI02-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI02-day-du.svg) · [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L57) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L102)
- [createBatch()](../sequence-day-du/12-nhap-diem-lo/UC_NDI02-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI02-day-du.svg) · [`score-import.component.ts`](../../LMS-UI/src/app/mng/assessments/score-import/score-import.component.ts#L246) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L22) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L59)

[Ánh xạ cột](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ImportColumnMappingResolver.java) · [Lưu tệp nguồn](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/LocalImportFileStorage.java)

## UC_NDI03 – Tra cứu lô nhập điểm

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_NDI03 |
| Name | Tra cứu lô nhập điểm |
| Goal | Xem lịch sử, thông tin một lô và lỗi theo dòng để theo dõi quá trình nhập và xác định tệp cần sửa. |
| Actors | Người có quyền đọc lớp gồm Quản trị viên, Trưởng khoa hoặc Phó khoa theo khoa và Giảng viên theo lớp phụ trách. |
| Pre-conditions | Đã chọn bài thuộc lớp có quyền đọc hoặc có định danh lô. Khi xem lỗi cần chỉ số trang hợp lệ. |
| Post-conditions | Danh sách lô theo thứ tự mới nhất trước. Chi tiết trả nguồn, chính sách, trạng thái, thống kê và tên người tải/xác nhận nếu tra được. Danh sách lỗi trả theo trang có số dòng, cột, loại lỗi, dữ liệu và thông báo. |
| Main Flow | 1. Người dùng mở lịch sử của bài đánh giá trong lớp.<br>2. Máy chủ kiểm tra quyền đọc lớp, đối chiếu bài thuộc lớp và đọc các lô theo thời điểm tạo giảm dần.<br>3. Hệ thống bổ sung tên người tải/xác nhận từ hồ sơ tài khoản, dùng tên đăng nhập khi họ tên không có, rồi trả danh sách.<br>4. Người dùng chọn xem lỗi của lô cần đối chiếu. Máy chủ kiểm tra quyền lại theo lớp của lô và đọc trang lỗi theo số dòng, rồi theo định danh lỗi khi số dòng bằng nhau.<br>5. Giao diện hiển thị danh sách lỗi và cho chuyển trang. |
| Alternative Flows | **AF1. Đọc trực tiếp một lô theo định danh** (rẽ nhánh từ bước 3).<br>1. Hệ thống xác minh quyền đọc qua lớp của lô, đọc lô và bổ sung tên người thực hiện. Kết thúc use case.<br>**AF2. Không có lô hoặc lỗi phù hợp** (rẽ nhánh từ bước 2 hoặc 4).<br>1. Hệ thống trả danh sách hoặc trang rỗng. Kết thúc use case. |
| Exception | **E1. Không có quyền đọc hoặc không xác định được lớp của lô** (bước 2 hoặc 4). Máy chủ từ chối.<br>**E2. Bài không thuộc lớp, lô không tồn tại hoặc phân trang sai** (bước 2 hoặc 4). Hệ thống trả lỗi theo nguyên nhân.<br>**E3. Không tải được dữ liệu** (bước 3–5). Giao diện báo lỗi tải. |
| Open Issues | Chưa thấy màn hình gọi riêng phương thức đọc một lô; lịch sử dùng danh sách lô và điểm đọc lỗi phân trang. |

**AC-NDI03-1.** Hai lỗi cùng dòng xuất hiện theo thứ tự định danh ổn định. Người dùng của lớp khác không đọc được lô và lỗi của lớp này.

Sequence và mã nguồn

- [listBatches()](../sequence-day-du/12-nhap-diem-lo/UC_NDI03-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI03-day-du.svg) · [`import-batches.component.ts`](../../LMS-UI/src/app/mng/assessments/import-batches/import-batches.component.ts#L145) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L63) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L120)
- [getBatch()](../sequence-day-du/12-nhap-diem-lo/UC_NDI03-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI03-day-du.svg) · [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L69) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L135)
- [getErrors()](../sequence-day-du/12-nhap-diem-lo/UC_NDI03-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI03-day-du.svg) · [`import-batches.component.ts`](../../LMS-UI/src/app/mng/assessments/import-batches/import-batches.component.ts#L178) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L73) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L147)

[Tra cứu lô và lỗi](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ImportBatchServiceImpl.java)

## UC_NDI04 – Kiểm tra lô nhập điểm

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_NDI04 |
| Name | Kiểm tra lô nhập điểm |
| Goal | Kiểm tra hồ sơ ghi danh, điểm theo từng cột và xung đột với dữ liệu hiện có trước khi cho xác nhận. |
| Actors | Quản trị viên hoặc Giảng viên phụ trách lớp của lô. |
| Pre-conditions | Lô ở trạng thái đã tải lên, đã kiểm tra hợp lệ hoặc có lỗi. Lớp chưa khóa sổ điểm và bài đã khóa cấu trúc hoặc đã nhập điểm. |
| Post-conditions | Hệ thống lưu lỗi theo dòng và thống kê mới. Lô chuyển sang hợp lệ nếu không lỗi, hoặc sang có lỗi nếu phát hiện vi phạm. Chưa ghi điểm. |
| Main Flow | 1. Sau khi tải tệp thành công, giao diện yêu cầu kiểm tra lô vừa tạo.<br>2. Máy chủ kiểm tra quyền, trạng thái lô, lớp và bài. Hệ thống đọc lại tệp gốc, đối chiếu dấu kiểm tra toàn vẹn và lấy điểm tối đa theo ma trận hiện hành.<br>3. Máy chủ lấy sinh viên đang ghi danh và điểm đã lưu. Mỗi dòng được kiểm tra mã sinh viên, mã trùng, số ô, định dạng điểm, khoảng từ 0 đến điểm tối đa và xung đột theo chính sách.<br>4. Hệ thống thay danh sách lỗi cũ bằng lỗi của lần kiểm tra này, tính số dòng hợp lệ, dòng lỗi và số điểm nháp; lưu trạng thái tương ứng.<br>5. Giao diện hiển thị kết quả. Nếu lô có lỗi, giao diện tải trang lỗi để người dùng sửa tệp. |
| Alternative Flows | **AF1. Ô điểm có mặt nhưng để trống** (rẽ nhánh từ bước 3).<br>1. Hệ thống dùng giá trị 0 cho ô này. Ô bị thiếu vì dòng quá ngắn vẫn là lỗi. Quay lại bước 3 của Main Flow.<br>**AF2. Chính sách ghi đè** (rẽ nhánh từ bước 3).<br>1. Điểm đã tồn tại không tự gây lỗi xung đột; mọi điều kiện sinh viên và giới hạn điểm vẫn được kiểm tra. Quay lại bước 4 của Main Flow.<br>**AF3. Kiểm tra lại lô chưa xác nhận** (rẽ nhánh từ bước 2).<br>1. Máy chủ kiểm tra bằng dữ liệu hiện tại rồi thay bộ lỗi và thống kê. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Sai quyền, lô sai trạng thái hoặc lớp/bài không cho nhập** (bước 2). Hệ thống từ chối.<br>**E2. Không đọc được tệp gốc, tệp đã thay đổi hoặc cấu trúc chấm điểm không còn khớp** (bước 2). Kiểm tra thất bại.<br>**E3. Dòng dữ liệu sai** (bước 3). Hệ thống lưu lỗi kèm dòng/cột và đặt lô ở trạng thái có lỗi. |
| Open Issues | Màn hình nhập hiện kích hoạt kiểm tra từ phản hồi tạo lô. Người dùng sửa nội dung tệp bằng cách chọn lại và tạo lô mới. |

**AC-NDI04-1.** Ô trống phải sinh điểm nháp bằng 0, dòng có ô điểm bị thiếu phải sinh lỗi. Lô có lỗi không thể được xác nhận.

Sequence và mã nguồn

- [validateBatch()](../sequence-day-du/12-nhap-diem-lo/UC_NDI04-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI04-day-du.svg) · [`score-import.component.ts`](../../LMS-UI/src/app/mng/assessments/score-import/score-import.component.ts#L259) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L81) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L161)

[Đọc dữ liệu và cập nhật lô](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ImportBatchServiceImpl.java) · [Kiểm tra dòng và ô điểm](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ScoreRowValidator.java)

## UC_NDI05 – Xác nhận lô nhập điểm

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_NDI05 |
| Name | Xác nhận lô nhập điểm |
| Goal | Ghi điểm của lô hợp lệ, lưu dấu vết nhập, tính lại mức đạt CLO của bài và đánh dấu kết quả tổng hợp liên quan cần tính lại. |
| Actors | Quản trị viên hoặc Giảng viên phụ trách lớp của lô. |
| Pre-conditions | Lô đã kiểm tra hợp lệ. Lớp chưa khóa sổ điểm, bài đã khóa cấu trúc hoặc đã nhập điểm và tệp còn khớp dấu kiểm tra. Có lý do nếu ghi đè. |
| Post-conditions | Lô được xác nhận. Điểm mới và điểm ghi đè được lưu cùng tham chiếu lô và dòng nguồn. Mức đạt CLO bài đánh giá được cập nhật khi có bản ghi điểm ghi mới hoặc ghi đè. Hệ thống ghi nhật ký và đánh dấu lượt tính tổng hợp liên quan cần tính lại. |
| Main Flow | 1. Người dùng xác nhận lô hợp lệ. Máy chủ kiểm tra quyền, trạng thái và điều kiện cho nhập điểm.<br>2. Hệ thống kiểm tra lại tệp cùng ma trận, ghi danh và điểm đang có. Nếu dữ liệu hiện tại không còn hợp lệ, yêu cầu dừng trước khi ghi.<br>3. Trong cùng giao dịch, máy chủ đặt lô đã xác nhận, lưu người và thời điểm xác nhận, ghi điểm mới hoặc cập nhật điểm theo chính sách.<br>4. Nếu bài đang khóa cấu trúc, hệ thống chuyển sang đã nhập điểm. Khi có bản ghi điểm mới hoặc ghi đè, hệ thống tính lại mức đạt CLO của bài theo danh sách đang ghi danh và điểm đã lưu, ghi kết quả từng sinh viên và tóm tắt của bài. Hệ thống kết luận đạt nếu giá trị bằng hoặc lớn hơn ngưỡng, hoặc thấp hơn ngưỡng không quá 0,000000000001 trên thang từ 0 đến 1. Sinh viên thiếu dữ liệu không được xét đạt.<br>5. Hệ thống ghi nhật ký xác nhận; nếu có ghi đè, ghi thêm nhật ký sửa điểm với lý do và mẫu dữ liệu trước/sau. Khi có ghi điểm, hệ thống đánh dấu các lần tính tổng hợp đã thành công có lớp trong phạm vi là cần tính lại.<br>6. Máy chủ trả lô đã xác nhận. Giao diện báo thành công và chuyển về tab mức đạt của bài đánh giá. |
| Alternative Flows | **AF1. Ghi đè điểm** (rẽ nhánh từ bước 3).<br>1. Hệ thống ghép theo sinh viên, câu hỏi và CLO, cập nhật bản ghi có sẵn hoặc thêm nếu chưa có.<br>2. Nhật ký ghi tổng số ghi đè, số giá trị thực sự đổi và tối đa 200 thay đổi được lấy mẫu. Quay lại bước 4 của Main Flow.<br>**AF2. Sinh viên chưa có bản ghi điểm cho CLO** (rẽ nhánh từ bước 4).<br>1. Kết quả bài đánh giá ghi thiếu dữ liệu cho CLO của sinh viên đó. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Lô chưa hợp lệ, đã xác nhận hoặc đã hủy** (bước 1). Hệ thống từ chối.<br>**E2. Lớp bị khóa, cấu trúc bài không hợp lệ hoặc thiếu lý do ghi đè** (bước 1 hoặc 2). Hệ thống từ chối.<br>**E3. Dữ liệu thay đổi kể từ lần kiểm tra** (bước 2). Máy chủ yêu cầu kiểm tra lại.<br>**E4. Ghi dữ liệu thất bại** (bước 3–5). Giao dịch không hoàn tất, giao diện báo lỗi. |
| Open Issues | Xác nhận tính lại CLO của bài đánh giá. Kết quả tổng hợp cấp lớp và CTĐT cần một lần tính toán tiếp theo. |

**AC-NDI05-1.** Ghi đè một điểm cập nhật đúng bản ghi, giữ tham chiếu lô mới, tính lại kết quả bài và ghi thêm nhật ký sửa điểm. Nếu ma trận hoặc ghi danh thay đổi làm lô lỗi, xác nhận phải bị từ chối.

**AC-NDI05-2.** Nếu ngưỡng là 0,6 thì kết quả 0,5999999999999 được tính đạt. Khi không có điểm để tính, hệ thống ghi nhận thiếu dữ liệu.

Sequence và mã nguồn

- [confirmBatch()](../sequence-day-du/12-nhap-diem-lo/UC_NDI05-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI05-day-du.svg) · [`score-import.component.ts`](../../LMS-UI/src/app/mng/assessments/score-import/score-import.component.ts#L303) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L85) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L174)

[Ghi điểm, nhật ký và đánh dấu dữ liệu tổng hợp](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ImportBatchConfirmProcessor.java) · [Tính và lưu kết quả CLO của bài](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/AssessmentAttainmentProcessor.java)

## UC_NDI06 – Hoàn tác lô nhập điểm

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_NDI06 |
| Name | Hoàn tác lô nhập điểm |
| Goal | Hủy một lô chưa xác nhận để lô đó không tiếp tục được kiểm tra hoặc ghi điểm. |
| Actors | Quản trị viên hoặc Giảng viên phụ trách lớp của lô. |
| Pre-conditions | Lô còn ở trạng thái đã tải lên, đã kiểm tra hợp lệ hoặc có lỗi. Người dùng có quyền thao tác trên lớp của lô. |
| Post-conditions | Lô chuyển sang đã hủy và có nhật ký thay đổi trạng thái. Màn hình nhập có thể quay lại bước chọn tệp mới. |
| Main Flow | 1. Người dùng chọn hủy lô từ lịch sử và xác nhận, hoặc chọn hủy lô ở màn hình nhập điểm.<br>2. Máy chủ xác minh quyền qua lớp của lô và đọc trạng thái hiện tại.<br>3. Nếu được hủy, hệ thống lưu trạng thái đã hủy, ghi nhật ký và trả thông tin lô.<br>4. Giao diện cập nhật dòng và lô đang chọn trong lịch sử hoặc quay về màn hình chọn tệp tùy điểm thao tác. |
| Alternative Flows | **AF1. Hủy từ màn hình nhập điểm** (rẽ nhánh từ bước 1).<br>1. Giao diện gọi thao tác hủy cho lô hiện tại.<br>2. Khi thành công, giao diện bỏ lựa chọn tệp và lô hiện tại, rồi quay lại bước chọn tệp. Kết thúc use case. |
| Exception | **E1. Thiếu quyền hoặc không tìm thấy lô** (bước 2). Hệ thống từ chối.<br>**E2. Lô đã xác nhận hoặc đã bị hủy** (bước 3). Máy chủ từ chối thao tác.<br>**E3. Lỗi lưu trạng thái** (bước 3). Không hoàn tất thay đổi. |
| Open Issues | Tên điểm gọi là hoàn tác, nhưng phạm vi xử lý hiện tại là hủy lô chưa xác nhận. Luồng giữ tệp gốc và lỗi đã lưu, không xóa điểm của lô đã xác nhận. |

**AC-NDI06-1.** Hủy lô có lỗi chuyển lô sang đã hủy và giữ tệp gốc. Thử hủy lô đã xác nhận bị từ chối, các điểm đã ghi giữ nguyên.

Sequence và mã nguồn

- [rollbackBatch()](../sequence-day-du/12-nhap-diem-lo/UC_NDI06-day-du.puml) · [SVG](../xem-truoc/12-nhap-diem-lo/UC_NDI06-day-du.svg) · [`import-batches.component.ts`](../../LMS-UI/src/app/mng/assessments/import-batches/import-batches.component.ts#L223) → [`score-import.service.ts`](../../LMS-UI/src/app/core/services/assessment/score-import.service.ts#L89) → [`ImportBatchController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ImportBatchController.java#L187)

[Kiểm tra trạng thái khi hủy](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ImportBatchServiceImpl.java)

[Đối chiếu quy tắc xét đạt](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ThresholdComparison.java)
