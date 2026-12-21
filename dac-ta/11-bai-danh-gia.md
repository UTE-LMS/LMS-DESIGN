# Quản lý ma trận bài đánh giá

Tài liệu bao gồm khung bài đánh giá của đề cương, bài đánh giá của lớp, thông tin và ma trận, bảng điểm và kết quả chuẩn đầu ra. Mỗi chức năng có liên kết đến sequence và mã nguồn. Các đường dẫn tải dữ liệu theo lớp được trình bày riêng nếu mã có API tương ứng.

![Hình 1. Các chức năng của phân hệ bài đánh giá](../xem-truoc/11-bai-danh-gia.svg)

*Hình 1. Các chức năng quản lý ma trận bài đánh giá của lớp học phần.* [Xem nguồn PlantUML](../usecase/11-bai-danh-gia.puml)

## UC_BDG01 – Xem bài đánh giá lớp

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG01 |
| Name | Xem bài đánh giá lớp |
| Goal | Tra cứu bài đánh giá của một lớp, đối chiếu bài mẫu từ đề cương và mở bài cụ thể để xem cấu trúc hiện tại. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa xem lớp của học phần thuộc khoa mình. Giảng viên xem lớp được phân công. Quyền đọc ở máy chủ còn xét người dùng vẫn có tên trong phân công của lớp. |
| Pre-conditions | Lớp học phần tồn tại và người dùng có quyền đọc lớp. Với đường dẫn chi tiết, bài đánh giá phải thuộc phạm vi người dùng được xem. |
| Post-conditions | Danh sách bài của lớp, bài mẫu của đề cương cùng thông tin học phần, chương và chuẩn đầu ra được hiển thị. Chi tiết cho biết bài đang là bản nháp, đã khóa hay đã nhập điểm. Dữ liệu đã lưu không thay đổi. |
| Main Flow | 1. Người dùng mở mục Bài đánh giá từ lớp học phần.<br>2. Hệ thống xác định lớp, học phần và đề cương đang áp dụng, rồi kiểm tra quyền đọc lớp.<br>3. Hệ thống lấy danh sách bài của lớp và thông tin chương, chuẩn đầu ra. Danh sách mẫu chỉ được lấy nếu người dùng có quyền đọc đề cương.<br>4. Giao diện hiển thị danh sách, mã bài và trạng thái ma trận.<br>5. Người dùng chọn một bài để mở chi tiết.<br>6. Hệ thống kiểm tra quyền trên bài, đọc thông tin chung, câu hỏi, điểm tối đa, các liên kết chuẩn đầu ra và thông tin độ phủ, sau đó hiển thị chi tiết. |
| Alternative Flows | **AF1. Lớp chưa có bài đánh giá** (rẽ nhánh từ bước 4 của luồng chính).<br>1. Giao diện hiển thị danh sách trống.<br>2. Kết thúc use case. |
| Exception | **E1. Không có quyền đọc lớp** (bước 2). Hệ thống từ chối yêu cầu nếu lớp ở ngoài phạm vi.<br>**E2. Không đọc được dữ liệu lớp** (bước 3). Giao diện báo lỗi tải danh sách và cho phép thử lại.<br>**E3. Bài đã bị xóa hoặc nằm ngoài phạm vi** (bước 6). Giao diện báo lỗi khi tải chi tiết. |
| Open Issues | Không có. |

Phạm vi tham chiếu kỹ thuật. Sequence getSectionAssessments bắt đầu tại service Angular.

- [getSectionAssessments()](../sequence-day-du/11-bai-danh-gia/UC_BDG01-day-du.puml) · [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L46) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L97) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG01-day-du.svg)
- [getAssessmentsWorkspace()](../sequence-day-du/11-bai-danh-gia/UC_BDG01-day-du.puml) · [`list-assessments.component.ts`](../../LMS-UI/src/app/mng/assessments/list-assessments/list-assessments.component.ts#L132) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L119) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L88) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG01-day-du.svg)
- [getAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG01-day-du.puml) · [`detail-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L395) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L59) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L276) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG01-day-du.svg)

## UC_BDG02 – Xem khung bài đánh giá đề cương

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG02 |
| Name | Xem khung bài đánh giá đề cương |
| Goal | Tra cứu các bài đánh giá mẫu của một đề cương để đối chiếu cấu trúc có thể sao chép cho lớp. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa đối với học phần thuộc khoa mình. Giảng viên được phân công soạn đề cương hoặc phụ trách một lớp của học phần. |
| Pre-conditions | Người dùng đã mở một đề cương tồn tại hoặc truy cập danh sách bài mẫu qua đường dẫn và có quyền đọc đề cương. |
| Post-conditions | Giao diện hiển thị các bài mẫu của đúng đề cương theo mã bài. Không tạo bản sao vào lớp khi chỉ xem. |
| Main Flow | 1. Người dùng mở mục Bài đánh giá mẫu từ đề cương.<br>2. Hệ thống xác định học phần của đề cương và kiểm tra phạm vi đọc.<br>3. Hệ thống lấy các bài mẫu của đề cương theo thứ tự mã.<br>4. Hệ thống bổ sung thông tin về câu hỏi, liên kết chuẩn đầu ra và độ phủ chương theo dữ liệu từng bài.<br>5. Giao diện hiển thị danh sách và cho phép chọn bài để xem chi tiết. |
| Alternative Flows | **AF1. Đề cương chưa có mẫu** (rẽ nhánh từ bước 5 của luồng chính).<br>1. Giao diện hiển thị danh sách trống.<br>2. Kết thúc use case. |
| Exception | **E1. Không có quyền đọc đề cương** (bước 2). Hệ thống từ chối truy cập.<br>**E2. Đề cương không tồn tại hoặc không tải được danh sách mẫu** (bước 3). Giao diện hiển thị lỗi. |
| Open Issues | Không có. |

- [getTemplates()](../sequence-day-du/11-bai-danh-gia/UC_BDG02-day-du.puml) · [`list-assessments.component.ts`](../../LMS-UI/src/app/mng/assessments/list-assessments/list-assessments.component.ts#L184) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L34) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L66) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG02-day-du.svg)

## UC_BDG03 – Tạo khung bài đánh giá đề cương

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG03 |
| Name | Tạo khung bài đánh giá đề cương |
| Goal | Tạo một bài mẫu trong đề cương để tái sử dụng cấu trúc khi tạo bài đánh giá lớp học phần. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Giảng viên được phân công soạn đề cương. |
| Pre-conditions | Đề cương tồn tại. Người dùng được sửa đề cương và mở chức năng tạo bài mẫu. |
| Post-conditions | Bài mẫu mới được lưu dưới dạng bản nháp, gắn với đề cương và có nhật ký tạo. Bài chưa thuộc lớp học phần và chưa có điểm. |
| Main Flow | 1. Người dùng chọn tạo bài đánh giá mẫu trong đề cương.<br>2. Người dùng nhập mã, tên và chọn các thông tin áp dụng như loại bài, đợt đánh giá, ngày dự kiến hoặc chương.<br>3. Giao diện kiểm tra biểu mẫu trước khi gửi.<br>4. Hệ thống kiểm tra quyền sửa đề cương, xác nhận mã bài chưa có trong nhóm bài mẫu của đề cương và kiểm tra các chương được chọn.<br>5. Hệ thống tạo bản nháp, lưu và ghi nhật ký.<br>6. Giao diện đóng biểu mẫu, báo tạo thành công và tải lại danh sách mẫu. |
| Alternative Flows | Không có. |
| Exception | **E1. Mã hoặc tên không hợp lệ** (bước 3). Mã chỉ nhận chữ, số, dấu chấm, gạch dưới hoặc gạch ngang, tối đa 40 ký tự. Tên bắt buộc và tối đa 200 ký tự.<br>**E2. Mã đã được dùng trong đề cương hoặc trùng khi lưu** (bước 4). Hệ thống từ chối tạo.<br>**E3. Chương không thuộc đề cương hoặc yêu cầu dẫn chiếu một bài mẫu nguồn** (bước 4). Hệ thống từ chối tạo bài mẫu. |
| Open Issues | Không có. |

- [createTemplate()](../sequence-day-du/11-bai-danh-gia/UC_BDG03-day-du.puml) · [`assessment-create-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-create-modal/assessment-create-modal.component.ts#L111) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L40) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L77) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG03-day-du.svg)

## UC_BDG04 – Nhập khung bài đánh giá đề cương

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG04 |
| Name | Nhập khung bài đánh giá đề cương |
| Goal | Tạo một bài đánh giá mẫu có thông tin chung và ma trận câu hỏi từ một tệp đã kiểm tra. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Giảng viên được phân công soạn đề cương. |
| Pre-conditions | Người dùng có quyền sửa đề cương, đã chuẩn bị tệp ma trận và thông tin mã, tên bài mẫu. Có thể dùng tệp bảng tính hoặc tệp CSV, kèm tệp trọng số riêng khi dùng CSV. |
| Post-conditions | Bài mẫu mới được lưu ở trạng thái bản nháp. Các câu hỏi, điểm tối đa, chương, trọng số được cung cấp và thông tin độ phủ được lưu hoặc tính tương ứng. Xem trước chưa ghi dữ liệu. |
| Main Flow | 1. Người dùng mở chức năng nhập trong danh sách bài mẫu của đề cương.<br>2. Người dùng nhập mã, tên, chọn thông tin đánh giá và đính kèm tệp ma trận cùng tệp trọng số nếu có.<br>3. Người dùng chọn xem trước. Hệ thống kiểm tra đề cương, mã trùng, cấu trúc tệp, câu hỏi, điểm tối đa, chuẩn đầu ra và chương.<br>4. Hệ thống hiển thị ma trận, trọng số đọc được, độ phủ và các cảnh báo của bản xem trước.<br>5. Người dùng xác nhận nhập.<br>6. Hệ thống kiểm tra lại dữ liệu gửi lên, tạo bản nháp và ghi nhật ký nhập.<br>7. Giao diện báo kết quả và cập nhật danh sách bài mẫu. |
| Alternative Flows | **AF1. Quay lại chỉnh thông tin hoặc tệp** (rẽ nhánh từ bước 4 của luồng chính).<br>1. Người dùng chọn quay lại bước nhập liệu.<br>2. Giao diện hiển thị lại biểu mẫu để thay đổi dữ liệu.<br>3. Quay lại bước 2 của Main Flow. |
| Exception | **E1. Tệp trống, cấu trúc sai hoặc không có câu hỏi hợp lệ** (bước 3). Hệ thống báo lỗi và giữ biểu mẫu.<br>**E2. Chuẩn đầu ra, điểm tối đa, chương hoặc trọng số không hợp lệ** (bước 3). Hệ thống từ chối tạo bản xem trước.<br>**E3. Mã đã bị dùng sau lần xem trước hoặc dữ liệu kiểm tra lại không đạt** (bước 6). Hệ thống từ chối lưu. |
| Open Issues | Không có. |

- [previewTemplateAssessmentImport()](../sequence-day-du/11-bai-danh-gia/UC_BDG04-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L355) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L139) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L203) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG04-day-du.svg)
- [importTemplateAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG04-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L378) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L152) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L220) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG04-day-du.svg)

## UC_BDG05 – Tạo bài đánh giá lớp

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG05 |
| Name | Tạo bài đánh giá lớp |
| Goal | Tạo bài đánh giá riêng của lớp, từ biểu mẫu mới hoặc bằng cách sao chép cấu trúc của bài mẫu cùng đề cương. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Giảng viên được phân công phụ trách lớp. |
| Pre-conditions | Lớp tồn tại và có đề cương áp dụng. Người dùng có quyền ghi trên lớp. Nếu chọn bài mẫu, mẫu phải thuộc đề cương của lớp. |
| Post-conditions | Bài được tạo ở trạng thái bản nháp và gắn với lớp. Nếu tạo từ mẫu, bài lưu tham chiếu mẫu và sao chép cấu trúc câu hỏi. Hệ thống ghi nhật ký tạo bài. |
| Main Flow | 1. Người dùng mở khu vực bài đánh giá của lớp và chọn tạo bài.<br>2. Người dùng khai báo mã, tên cùng loại, đợt, ngày dự kiến và chương nếu cần.<br>3. Giao diện kiểm tra mã và tên rồi gửi yêu cầu tạo.<br>4. Hệ thống xác nhận lớp và đề cương, kiểm tra mã duy nhất trong lớp và xác thực dữ liệu khai báo.<br>5. Hệ thống tạo bản nháp riêng của lớp, lưu dữ liệu và ghi nhật ký.<br>6. Giao diện báo kết quả và tải lại danh sách bài của lớp. |
| Alternative Flows | **AF1. Tạo từ bài mẫu** (rẽ nhánh từ bước 2 của luồng chính).<br>1. Người dùng chọn một mẫu của đề cương hoặc mở biểu mẫu bằng thao tác tạo từ mẫu.<br>2. Người dùng điền mã và tên cho bài mới, sau đó tiếp tục kiểm tra biểu mẫu. Khi xử lý bước 4, máy chủ kiểm tra mẫu và sao chép câu hỏi cùng cấu hình tương ứng.<br>3. Quay lại bước 3 của Main Flow. |
| Exception | **E1. Mã không đúng quy tắc hoặc thiếu tên** (bước 3). Giao diện không gửi yêu cầu khi biểu mẫu không hợp lệ.<br>**E2. Mã đã tồn tại trong lớp hoặc bị trùng khi lưu** (bước 4). Hệ thống từ chối tạo.<br>**E3. Bài mẫu không tồn tại, không thuộc đề cương của lớp hoặc yêu cầu gửi cả mẫu lẫn danh sách câu hỏi tự khai báo** (bước 4). Hệ thống từ chối tạo. |
| Open Issues | Không có. |

- [createSectionAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG05-day-du.puml) · [`assessment-create-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-create-modal/assessment-create-modal.component.ts#L110) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L53) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L110) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG05-day-du.svg)

## UC_BDG06 – Cập nhật bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG06 |
| Name | Cập nhật bài đánh giá |
| Goal | Thay đổi thông tin chung, chương áp dụng và trọng số đóng góp của các chuẩn đầu ra cho một bài đánh giá. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Với bài của lớp, giảng viên phải phụ trách lớp. Với bài mẫu, giảng viên phải được phân công soạn đề cương. |
| Pre-conditions | Người dùng có quyền ghi trên bài. Bài của lớp phải ở dạng bản nháp. Các trọng số khai báo phải tương ứng với các chuẩn đầu ra đang có trong ma trận. |
| Post-conditions | Tên, loại, đợt, ngày dự kiến, chương và trọng số được lưu theo yêu cầu. Hệ thống ghi nhật ký và trả độ phủ đã cập nhật. Danh sách câu hỏi không được thay thế trong chức năng này. |
| Main Flow | 1. Người dùng mở chi tiết bài và chọn phần thông tin chung.<br>2. Người dùng sửa tên, loại, đợt, ngày, chương hoặc trọng số rồi chọn lưu.<br>3. Giao diện kiểm tra biểu mẫu và gửi thông tin.<br>4. Hệ thống đọc lại bài, kiểm tra quyền sửa và trạng thái hiện tại.<br>5. Hệ thống kiểm tra các chương thuộc đề cương. Nếu có trọng số, hệ thống đối chiếu với chuẩn đầu ra trong ma trận và đối với bài lớp còn cộng phần đóng góp từ các bài đã khóa hoặc đã nhập điểm của lớp.<br>6. Hệ thống lưu, ghi nhật ký và tính lại thông tin hiển thị.<br>7. Giao diện giữ người dùng ở chi tiết và báo đã lưu. Nếu thiếu độ phủ chương, giao diện báo cảnh báo kèm danh sách chuẩn đầu ra bị thiếu. |
| Alternative Flows | Không có. |
| Exception | **E1. Bài đã đổi sang trạng thái khóa hoặc đã nhập điểm** (bước 4). Hệ thống từ chối cập nhật cấu trúc bài lớp.<br>**E2. Chương không thuộc đề cương** (bước 5). Hệ thống từ chối lưu.<br>**E3. Trọng số bị trùng, ngoài khoảng cho phép, không khớp ma trận hoặc làm tổng của một chuẩn đầu ra vượt mức cho phép** (bước 5). Hệ thống từ chối lưu. |
| Open Issues | Không có. |

- [updateAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG06-day-du.puml) · [`detail-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L515) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L63) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L289) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG06-day-du.svg)

## UC_BDG07 – Xóa bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG07 |
| Name | Xóa bài đánh giá |
| Goal | Xóa bài đánh giá bản nháp không còn cần sử dụng khỏi lớp hoặc khỏi khung đề cương. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Với bài của lớp, giảng viên phải phụ trách lớp. Với bài mẫu, giảng viên phải được phân công soạn đề cương. |
| Pre-conditions | Người dùng có quyền ghi trên bài và đang mở chi tiết. Bài ở trạng thái bản nháp, chưa có điểm. |
| Post-conditions | Bài đánh giá và các bản ghi kết quả chuẩn đầu ra cấp bài liên quan được xóa. Hệ thống ghi nhật ký xóa và đưa người dùng về danh sách đúng phạm vi. |
| Main Flow | 1. Người dùng chọn xóa bài trong trang chi tiết.<br>2. Giao diện hiển thị mã bài và cảnh báo thao tác không thể hoàn tác.<br>3. Người dùng xác nhận xóa.<br>4. Hệ thống tìm bài, kiểm tra quyền, xác nhận bài còn là bản nháp và chưa có bản ghi điểm.<br>5. Hệ thống xóa kết quả cấp bài liên quan, xóa bài và ghi nhật ký.<br>6. Giao diện báo thành công và quay về danh sách bài của lớp hoặc danh sách mẫu của đề cương. |
| Alternative Flows | Không có. |
| Exception | **E1. Bài đã bị xóa hoặc vượt quyền truy cập** (bước 4). Hệ thống báo lỗi.<br>**E2. Bài không còn là bản nháp hoặc đã phát sinh điểm** (bước 4). Hệ thống từ chối xóa và giữ dữ liệu. |
| Open Issues | Không có. |

- [deleteAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG07-day-du.puml) · [`detail-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L634) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L86) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L357) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG07-day-du.svg)

## UC_BDG08 – Nhập bài đánh giá lớp

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG08 |
| Name | Nhập bài đánh giá lớp |
| Goal | Tạo một bài đánh giá bản nháp cho lớp từ tệp ma trận, kèm thông tin bài và trọng số nếu đã chuẩn bị. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Giảng viên được phân công phụ trách lớp. |
| Pre-conditions | Người dùng có quyền ghi trên lớp. Lớp có đề cương đang áp dụng. Tệp ma trận và dữ liệu thông tin chung đã được chuẩn bị. |
| Post-conditions | Bài mới thuộc lớp và được lưu ở trạng thái bản nháp, có cấu trúc câu hỏi, chương và trọng số hợp lệ nếu đã khai báo. Thao tác nhập được ghi nhật ký. |
| Main Flow | 1. Người dùng chọn nhập bài đánh giá trong khu vực của lớp.<br>2. Người dùng nhập mã, tên, chọn chương nếu cần và đính kèm tệp ma trận. Với CSV, người dùng có thể đính kèm tệp trọng số riêng.<br>3. Người dùng chọn xem trước. Hệ thống đọc lớp và đề cương, kiểm tra mã trong lớp, kiểm tra tệp và đối chiếu dữ liệu câu hỏi với chuẩn đầu ra.<br>4. Hệ thống hiển thị ma trận, trọng số, độ phủ chương và cảnh báo. Chưa có bài mới ở bước này.<br>5. Người dùng xác nhận nhập.<br>6. Hệ thống kiểm tra lại tệp và thông tin bài, kiểm tra trọng số nếu có và lưu một bài dạng bản nháp.<br>7. Giao diện thông báo kết quả, gồm cảnh báo độ phủ nếu có, rồi cập nhật danh sách. |
| Alternative Flows | **AF1. Quay lại sửa trước khi lưu** (rẽ nhánh từ bước 4 của luồng chính).<br>1. Người dùng chọn quay lại biểu mẫu.<br>2. Giao diện cho phép sửa thông tin hoặc thay tệp.<br>3. Quay lại bước 2 của Main Flow. |
| Exception | **E1. Mã trùng trong lớp, tệp sai cấu trúc, chương hoặc chuẩn đầu ra không hợp lệ** (bước 3). Hệ thống trả lỗi xem trước.<br>**E2. Trọng số gây vượt mức của chuẩn đầu ra trong lớp** (bước 3). Hệ thống từ chối xử lý dữ liệu đó.<br>**E3. Dữ liệu hoặc phạm vi thay đổi giữa lúc xem trước và xác nhận** (bước 6). Hệ thống từ chối nhập nếu kiểm tra lại thất bại. |
| Open Issues | Không có. |

- [previewSectionAssessmentImport()](../sequence-day-du/11-bai-danh-gia/UC_BDG08-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L352) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L113) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L165) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG08-day-du.svg)
- [importSectionAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG08-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L375) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L126) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L184) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG08-day-du.svg)

## UC_BDG09 – Thiết lập ma trận câu hỏi và CLO

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG09 |
| Name | Thiết lập ma trận câu hỏi và CLO |
| Goal | Khai báo câu hỏi hoặc tiêu chí và phân bổ điểm tối đa của từng câu cho một hay nhiều chuẩn đầu ra học phần. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Với bài của lớp, giảng viên phải phụ trách lớp. Với bài mẫu, giảng viên phải được phân công soạn đề cương. |
| Pre-conditions | Người dùng có quyền chỉnh sửa bài. Bài của lớp phải ở dạng bản nháp. Chuẩn đầu ra được chọn phải thuộc đề cương áp dụng. |
| Post-conditions | Toàn bộ ma trận mới thay cho ma trận trước. Hệ thống cập nhật độ phủ và ghi nhật ký. Điểm sinh viên không được nhập ở bước này. |
| Main Flow | 1. Người dùng mở phần cấu trúc câu hỏi của bài đánh giá.<br>2. Người dùng thêm câu hỏi, đặt mã và chọn các chuẩn đầu ra được đo bởi câu hỏi.<br>3. Người dùng nhập điểm tối đa cho từng liên kết và chọn mức Bloom nếu cần.<br>4. Người dùng đưa câu hỏi vào ma trận rồi lưu cấu trúc.<br>5. Hệ thống đọc bài và xác nhận người dùng được sửa. Hệ thống kiểm tra mã câu hỏi, các liên kết và điểm tối đa.<br>6. Nếu bài đã có trọng số, hệ thống đối chiếu trọng số hiện tại với tập chuẩn đầu ra của ma trận mới trước khi lưu.<br>7. Hệ thống thay ma trận, tính lại độ phủ, ghi nhật ký và trả cấu trúc đã lưu.<br>8. Giao diện cập nhật danh sách câu hỏi và báo thành công hoặc cảnh báo độ phủ chương. |
| Alternative Flows | **AF1. Chỉnh câu hỏi hiện có** (rẽ nhánh từ bước 2 của luồng chính).<br>1. Người dùng mở câu hỏi đã có trong ma trận.<br>2. Người dùng sửa cấu hình câu hỏi.<br>3. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Bài đã khóa, đã nhập điểm hoặc ngoài phạm vi ghi** (bước 5). Hệ thống từ chối thay ma trận.<br>**E2. Mã câu bị trùng, thiếu liên kết hoặc điểm tối đa không dương** (bước 5). Hệ thống báo lỗi và giữ bản đã lưu.<br>**E3. Ma trận mới làm trọng số đã khai báo không còn khớp tập chuẩn đầu ra** (bước 6). Hệ thống từ chối lưu ma trận. |
| Open Issues | Không có. |

- [replaceItems()](../sequence-day-du/11-bai-danh-gia/UC_BDG09-day-du.puml) · [`detail-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L547) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L68) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L304) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG09-day-du.svg)

## UC_BDG10 – Nhập ma trận câu hỏi và CLO từ tệp

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG10 |
| Name | Nhập ma trận câu hỏi và CLO từ tệp |
| Goal | Thay cấu trúc câu hỏi của bài hiện có bằng ma trận đọc từ tệp, đồng thời cập nhật chương và trọng số theo dữ liệu nhập. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Với bài của lớp, giảng viên phải phụ trách lớp. Với bài mẫu, giảng viên phải được phân công soạn đề cương. |
| Pre-conditions | Người dùng có quyền sửa bài. Bài của lớp phải ở dạng bản nháp. Tệp ma trận phù hợp với đề cương của bài. |
| Post-conditions | Ma trận mới thay ma trận cũ và độ phủ được tính lại. Nếu tệp có trọng số hợp lệ, trọng số mới được lưu. Nếu không có, hệ thống giữ trọng số cũ khi còn khớp hoặc xóa bảng trọng số cũ khi không còn khớp. |
| Main Flow | 1. Người dùng mở chức năng nhập tệp trong trang chi tiết bài.<br>2. Người dùng chọn chương áp dụng và đính kèm tệp ma trận. Với CSV, có thể đính kèm tệp trọng số riêng.<br>3. Người dùng xem trước. Hệ thống đọc bài, kiểm tra khả năng chỉnh sửa, phân tích tệp và xác thực các liên kết chuẩn đầu ra, mã câu, điểm tối đa và chương.<br>4. Giao diện hiển thị ma trận, trọng số nếu có, độ phủ và cảnh báo.<br>5. Người dùng xác nhận thay ma trận.<br>6. Hệ thống đọc lại bài và kiểm tra lại tệp. Hệ thống cập nhật chương, câu hỏi và xử lý bảng trọng số theo dữ liệu mới.<br>7. Hệ thống tính lại độ phủ, lưu và ghi nhật ký. Giao diện cập nhật chi tiết bài từ dữ liệu trả về. |
| Alternative Flows | **AF1. Tải mẫu ma trận** (rẽ nhánh từ bước 2 của luồng chính).<br>1. Người dùng chọn định dạng và phần cần tải nếu dùng CSV.<br>2. Hệ thống tạo tệp mẫu dựa trên chuẩn đầu ra của đề cương hoặc các chương đã chọn.<br>3. Quay lại bước 2 của Main Flow. |
| Exception | **E1. Tệp rỗng, thiếu cấu trúc cần thiết, chuẩn đầu ra không thuộc đề cương hoặc dữ liệu câu hỏi không hợp lệ** (bước 3). Hệ thống báo lỗi xem trước.<br>**E2. Bài đã khóa hoặc không còn được phép sửa** (bước 6). Hệ thống từ chối thay ma trận.<br>**E3. Tệp tải lên không còn khả dụng** (bước 5). Giao diện đưa người dùng về bước chọn tệp. |
| Open Issues | Không có. |

- [getAssessmentImportTemplate()](../sequence-day-du/11-bai-danh-gia/UC_BDG10-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L150) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L90) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L129) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG10-day-du.svg)
- [previewItemsImport()](../sequence-day-du/11-bai-danh-gia/UC_BDG10-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L342) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L165) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L241) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG10-day-du.svg)
- [importItemsIntoAssessment()](../sequence-day-du/11-bai-danh-gia/UC_BDG10-day-du.puml) · [`assessment-import-modal.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-import-modal/assessment-import-modal.component.ts#L365) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L178) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L260) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG10-day-du.svg)

## UC_BDG11 – Xem độ phủ chuẩn đầu ra của bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG11 |
| Name | Xem độ phủ chuẩn đầu ra của bài đánh giá |
| Goal | Đối chiếu chuẩn đầu ra được đo bởi bộ câu hỏi với chuẩn đầu ra yêu cầu trong các chương được chọn. |
| Actors | Quản trị viên. Trưởng khoa hoặc Phó khoa trong phạm vi học phần thuộc khoa mình. Với bài của lớp, quyền đọc dựa trên phân công lớp. Với bài mẫu, giảng viên có quyền đọc nếu được phân công soạn đề cương hoặc phụ trách một lớp của học phần. |
| Pre-conditions | Người dùng có quyền đọc bài đánh giá hoặc bài mẫu đã chọn. |
| Post-conditions | Giao diện hiển thị độ phủ theo dữ liệu ma trận, các chuẩn đầu ra còn thiếu so với chương dự kiến và cảnh báo liên quan. Thao tác không thay đổi bài. |
| Main Flow | 1. Người dùng mở khu vực độ phủ trong chi tiết hoặc trang rà soát của bài.<br>2. Hệ thống kiểm tra quyền đọc bài và tải ma trận đã lưu.<br>3. Hệ thống lấy dữ liệu chuẩn đầu ra của các liên kết câu hỏi và các chương được chọn.<br>4. Hệ thống tính phần chuẩn đầu ra đã được đo và đối chiếu các chuẩn đầu ra mong đợi theo chương.<br>5. Giao diện hiển thị kết quả và danh sách thiếu nếu có để người dùng rà soát. |
| Alternative Flows | Không có. |
| Exception | **E1. Không tìm thấy bài hoặc người dùng không có quyền xem** (bước 2). Hệ thống báo lỗi khi tải. |
| Open Issues | Không có. |

- [getCoverage()](../sequence-day-du/11-bai-danh-gia/UC_BDG11-day-du.puml) · [`review-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/review-assessment/review-assessment.component.ts#L175) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L72) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L316) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG11-day-du.svg)

## UC_BDG12 – Khóa ma trận bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG12 |
| Name | Khóa ma trận bài đánh giá |
| Goal | Cố định cấu trúc câu hỏi, điểm tối đa và trọng số của từng chuẩn đầu ra học phần (CLO) trước khi nhập điểm. |
| Actors | Giảng viên phụ trách lớp học phần hoặc Quản trị viên. |
| Pre-conditions | Người dùng đã đăng nhập, mở bản nháp của bài đánh giá lớp học phần và lưu mọi thay đổi. Ma trận có ít nhất một câu hỏi. Mỗi câu hỏi gắn với ít nhất một CLO và có điểm tối đa dương cho từng CLO. Các CLO trong bảng trọng số khớp với các CLO trong ma trận. |
| Post-conditions | Khi khóa thành công, hệ thống lưu trạng thái đã khóa và ghi nhật ký. Người dùng có thể nhập điểm. Muốn sửa cấu trúc, người dùng phải mở khóa trước khi có điểm. Nếu yêu cầu không qua bước kiểm tra, hệ thống giữ nguyên ma trận. |
| Main Flow | 1. Người dùng chọn “Khóa ma trận đánh giá”.<br>2. Hệ thống yêu cầu xác nhận và cảnh báo rằng khi ma trận bị khóa, người dùng không thể sửa câu hỏi hoặc trọng số CLO.<br>3. Người dùng xác nhận khóa ma trận.<br>4. Hệ thống kiểm tra quyền của người dùng, phạm vi bài đánh giá, trạng thái bản nháp và danh sách câu hỏi đã lưu.<br>5. Hệ thống đối chiếu trọng số với các CLO của đề cương và các câu hỏi. Với mỗi CLO, hệ thống cộng trọng số của bài này với trọng số của các bài khác đã khóa hoặc đã nhập điểm trong cùng lớp.<br>6. Hệ thống chuyển bài đánh giá sang trạng thái đã khóa, lưu thay đổi và ghi nhật ký.<br>7. Hệ thống hiển thị ma trận đã khóa và thông báo thành công. |
| Alternative Flows | Không có. |
| Exception | **E1. Không đủ quyền** (bước 4). Nếu người dùng không còn quyền khóa bài đánh giá của lớp, hệ thống từ chối yêu cầu.<br>**E2. Bài đánh giá không còn hợp lệ** (bước 4). Nếu bài không còn tồn tại, không phải bản của lớp, không còn là bản nháp hoặc không có câu hỏi, hệ thống báo lỗi và dừng xử lý.<br>**E3. Trọng số không hợp lệ** (bước 5). Hệ thống từ chối khóa nếu bảng trọng số có CLO trùng, có CLO ngoài đề cương hoặc không khớp với ma trận. Mỗi trọng số phải lớn hơn 0% và không vượt quá 100%.<br>**E4. Tổng trọng số vượt giới hạn** (bước 5). Nếu tổng trọng số của một CLO vượt giới hạn cho phép, hệ thống báo lỗi và không lưu trạng thái đã khóa.<br>**E5. Xung đột cập nhật** (bước 6). Nếu một phiên khác thay đổi bài đánh giá sau khi hệ thống đọc dữ liệu và trước khi lưu, hệ thống yêu cầu tải lại dữ liệu. |
| Open Issues | Khi câu hỏi đã gắn CLO nhưng bảng trọng số rỗng, giao diện vô hiệu hóa nút khóa. Máy chủ bỏ qua bước kiểm tra trọng số trong trường hợp này. Cần thống nhất quy tắc kiểm tra giữa hai bên. |

## Lược đồ tuần tự

[![Hình 2. Các lời gọi hàm khi khóa ma trận bài đánh giá](../xem-truoc/11-bai-danh-gia/UC_BDG12-day-du.svg)](../xem-truoc/11-bai-danh-gia/UC_BDG12-day-du.svg)

*Hình 2. Trình tự khóa ma trận bài đánh giá từ Angular đến Spring Boot.* [Mở hình ở kích thước đầy đủ](../xem-truoc/11-bai-danh-gia/UC_BDG12-day-du.svg) · [Xem nguồn PlantUML](../sequence-day-du/11-bai-danh-gia/UC_BDG12-day-du.puml)

## UC_BDG13 – Mở khóa ma trận bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG13 |
| Name | Mở khóa ma trận bài đánh giá |
| Goal | Đưa bài đánh giá lớp đã khóa về trạng thái bản nháp để sửa ma trận trước khi có điểm. |
| Actors | Quản trị viên hoặc Giảng viên đang được phân công phụ trách lớp học phần. |
| Pre-conditions | Bài thuộc lớp học phần và đang ở trạng thái đã khóa. Người dùng là quản trị viên hoặc giảng viên phụ trách lớp. |
| Post-conditions | Bài trở về bản nháp nếu chưa có điểm. Hệ thống ghi nhật ký trạng thái trước và sau khi mở khóa. Giao diện cho phép chỉnh lại cấu trúc và trọng số. |
| Main Flow | 1. Người dùng mở chi tiết bài đã khóa và chọn mở khóa.<br>2. Giao diện giải thích bài sẽ trở về bản nháp để chỉnh sửa ma trận và yêu cầu xác nhận.<br>3. Người dùng xác nhận.<br>4. Hệ thống đọc bài, kiểm tra quyền thao tác và xác nhận trạng thái hiện tại vẫn là đã khóa.<br>5. Hệ thống kiểm tra xem có bản ghi điểm nào của bài hay chưa.<br>6. Nếu không có điểm, hệ thống chuyển bài về bản nháp, lưu và ghi nhật ký.<br>7. Giao diện nạp thông tin vừa lưu và báo mở khóa thành công. |
| Alternative Flows | Không có. |
| Exception | **E1. Bài không tồn tại, nằm ngoài quyền hoặc không còn ở trạng thái đã khóa** (bước 4). Hệ thống báo lỗi và giữ nguyên bài.<br>**E2. Bài có điểm đã nhập** (bước 5). Hệ thống báo xung đột và giữ nguyên trạng thái khóa. |
| Open Issues | Màn hình chỉ mở khóa bài thuộc lớp. Kiểm tra trạng thái và điểm ở máy chủ không kiểm tra lại phạm vi loại bài theo cùng cách với màn hình. |

- [unlock()](../sequence-day-du/11-bai-danh-gia/UC_BDG13-day-du.puml) · [`detail-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L608) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L82) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L342) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG13-day-du.svg)

## UC_BDG14 – Xem bảng điểm bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG14 |
| Name | Xem bảng điểm bài đánh giá |
| Goal | Tra cứu điểm đã nhập theo sinh viên, từng cột câu hỏi gắn chuẩn đầu ra và kết quả đo chuẩn đầu ra liên quan. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa xem lớp của học phần thuộc khoa mình. Giảng viên xem lớp được phân công. Quyền đọc ở máy chủ còn xét người dùng vẫn có tên trong phân công của lớp. |
| Pre-conditions | Người dùng có quyền xem bài đánh giá và dữ liệu của lớp. Có thể mở bảng điểm khi chưa có dòng điểm để kiểm tra cấu trúc cột. |
| Post-conditions | Bảng hiển thị dữ liệu trang hiện tại cùng các cột câu hỏi, điểm và thông tin đạt chuẩn đầu ra đã lưu. Đây là thao tác đọc. |
| Main Flow | 1. Người dùng mở trang bảng điểm của bài đánh giá.<br>2. Hệ thống kiểm tra quyền đọc bài hoặc quyền đọc lớp đối với cách tra cứu theo lớp.<br>3. Hệ thống tải dữ liệu điểm, áp dụng từ khóa theo mã hoặc tên sinh viên khi có và gom các dòng điểm theo sinh viên.<br>4. Hệ thống phân trang theo nhóm sinh viên, chuẩn bị các cột câu hỏi và lấy kết quả chuẩn đầu ra cho những sinh viên trên trang.<br>5. Giao diện hiển thị bảng. Người dùng có thể tìm theo mã, tên hoặc đổi trang để tra cứu tiếp. |
| Alternative Flows | **AF1. Không có điểm khớp điều kiện** (rẽ nhánh từ bước 4 của luồng chính).<br>1. Hệ thống trả trang trống kèm thông tin cấu trúc cột.<br>2. Giao diện hiển thị trạng thái không có kết quả.<br>3. Kết thúc use case. |
| Exception | **E1. Thiếu quyền hoặc bài không thuộc lớp chỉ định** (bước 2). Hệ thống từ chối trả dữ liệu.<br>**E2. Phân trang không hợp lệ hoặc truy vấn lỗi** (bước 3). Giao diện hiển thị lỗi tải bảng điểm. |
| Open Issues | Không có. |

Phạm vi tham chiếu kỹ thuật. Sequence getSectionAssessmentScores bắt đầu tại service Angular.

- [getAssessmentScores()](../sequence-day-du/11-bai-danh-gia/UC_BDG14-day-du.puml) · [`assessment-scores.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-scores/assessment-scores.component.ts#L234) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L234) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L390) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG14-day-du.svg)
- [getSectionAssessmentScores()](../sequence-day-du/11-bai-danh-gia/UC_BDG14-day-du.puml) · [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L241) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L409) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG14-day-du.svg)

## UC_BDG15 – Xuất bảng điểm bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG15 |
| Name | Xuất bảng điểm bài đánh giá |
| Goal | Tải bảng điểm của bài đánh giá theo từ khóa đang áp dụng, dưới dạng CSV hoặc bảng tính Excel. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa xem lớp của học phần thuộc khoa mình. Giảng viên xem lớp được phân công. Quyền đọc ở máy chủ còn xét người dùng vẫn có tên trong phân công của lớp. |
| Pre-conditions | Người dùng được xem dữ liệu bài đánh giá và đang ở trang điểm. Khi xuất theo lớp, bài phải thuộc lớp yêu cầu. |
| Post-conditions | Tệp chứa dữ liệu điểm tương ứng với điều kiện tìm kiếm. Tệp xuất không giới hạn bởi trang đang hiển thị. Dữ liệu nguồn không thay đổi. |
| Main Flow | 1. Người dùng đặt từ khóa tìm sinh viên nếu cần rồi chọn xuất điểm.<br>2. Người dùng chọn CSV hoặc Excel.<br>3. Hệ thống kiểm tra quyền, xác định bài và lấy dữ liệu điểm theo bộ lọc.<br>4. Hệ thống gom dữ liệu theo sinh viên, xây dựng các cột điểm và kết quả chuẩn đầu ra, sau đó tạo nội dung tệp.<br>5. Hệ thống trả tệp theo định dạng yêu cầu. Giao diện dùng tên tệp từ phản hồi khi có và bắt đầu tải xuống. |
| Alternative Flows | Không có. |
| Exception | **E1. Bài không tồn tại, không thuộc lớp hoặc người dùng thiếu quyền** (bước 3). Hệ thống từ chối xuất.<br>**E2. Không tạo được tệp hoặc yêu cầu thất bại** (bước 5). Giao diện báo không xuất được dữ liệu. |
| Open Issues | Không có. |

Phạm vi tham chiếu kỹ thuật. Sequence exportSectionAssessmentScores bắt đầu tại service Angular.

- [exportAssessmentScores()](../sequence-day-du/11-bai-danh-gia/UC_BDG15-day-du.puml) · [`assessment-scores.component.ts`](../../LMS-UI/src/app/mng/assessments/assessment-scores/assessment-scores.component.ts#L309) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L257) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L434) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG15-day-du.svg)
- [exportSectionAssessmentScores()](../sequence-day-du/11-bai-danh-gia/UC_BDG15-day-du.puml) · [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L266) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L452) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG15-day-du.svg)

## UC_BDG16 – Xem kết quả đo của bài đánh giá

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_BDG16 |
| Name | Xem kết quả đo của bài đánh giá |
| Goal | Theo dõi kết quả đạt chuẩn đầu ra ở cấp bài đánh giá, xem tổng hợp và lọc các dòng kết quả từng sinh viên. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa xem lớp của học phần thuộc khoa mình. Giảng viên xem lớp được phân công. Quyền đọc ở máy chủ còn xét người dùng vẫn có tên trong phân công của lớp. |
| Pre-conditions | Bài đánh giá thuộc lớp và người dùng có quyền xem bài hoặc lớp. Số liệu hiển thị dựa trên kết quả đã tính và lưu. |
| Post-conditions | Giao diện hiển thị tổng hợp theo chuẩn đầu ra và các dòng kết quả theo bộ lọc. Tra cứu không chạy lại phép đo. |
| Main Flow | 1. Người dùng mở phần kết quả chuẩn đầu ra của bài đánh giá.<br>2. Hệ thống kiểm tra quyền và xác nhận bài thuộc lớp nếu yêu cầu đi từ ngữ cảnh lớp.<br>3. Hệ thống đọc kết quả đã lưu, kèm mã chuẩn đầu ra và thông tin sinh viên liên quan.<br>4. Người dùng có thể chọn chuẩn đầu ra, tình trạng đạt hoặc không đạt, nhập mã hay tên sinh viên và chọn trang.<br>5. Hệ thống lọc, sắp xếp theo mã sinh viên và mã chuẩn đầu ra, phân trang kết quả rồi hiển thị cùng số liệu tổng hợp của bài. |
| Alternative Flows | **AF1. Không có kết quả phù hợp** (rẽ nhánh từ bước 5 của luồng chính).<br>1. Giao diện hiển thị danh sách kết quả trống theo bộ lọc đang chọn.<br>2. Kết thúc use case. |
| Exception | **E1. Bài mẫu không có kết quả đo cấp lớp, bài không tồn tại hoặc bài không thuộc lớp chỉ định** (bước 2). Hệ thống không trả kết quả đo.<br>**E2. Điều kiện phân trang không hợp lệ hoặc truy vấn lỗi** (bước 5). Giao diện báo lỗi tải dữ liệu. |
| Open Issues | Không có. |

Phạm vi tham chiếu kỹ thuật. Sequence getAssessmentAttainment bắt đầu tại service Angular.

- [getAssessmentAttainment()](../sequence-day-du/11-bai-danh-gia/UC_BDG16-day-du.puml) · [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L280) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L476) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG16-day-du.svg)
- [getSectionAssessmentAttainment()](../sequence-day-du/11-bai-danh-gia/UC_BDG16-day-du.puml) · [`assessment-attainment-section.component.ts`](../../LMS-UI/src/app/mng/assessments/shared/assessment-attainment-section/assessment-attainment-section.component.ts#L157) → [`assessment.service.ts`](../../LMS-UI/src/app/core/services/assessment/assessment.service.ts#L287) → [`AssessmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AssessmentController.java#L495) · [Xem SVG](../xem-truoc/11-bai-danh-gia/UC_BDG16-day-du.svg)
