# Quản lý học phần

[Use Case phân hệ](../usecase/05-hoc-phan.puml) · [Xem sơ đồ](../xem-truoc/05-hoc-phan.svg)

## UC_HP01 – Xem học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP01 |
| Name | Xem học phần |
| Goal | Tra cứu học phần trong danh mục cấp trường, xem mã, tên, tín chỉ, khoa quản lý và trạng thái để chọn đúng học phần cho công việc tiếp theo. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa, Giảng viên. |
| Pre-conditions | Người dùng đã đăng nhập và có quyền vào khu quản lý. Nếu lọc theo khoa của mình, hồ sơ phải có khoa. |
| Post-conditions | Danh sách phù hợp hoặc trạng thái không có kết quả được hiển thị. Khi đọc chi tiết thành công, màn hình gọi nhận được thông tin của đúng học phần. |
| Main Flow | 1. Người dùng mở danh mục Học phần. Giao diện tải trang đầu theo chế độ toàn trường.<br>2. Người dùng có thể nhập từ khóa tra theo mã hoặc tên, đổi trang hoặc bật bộ lọc “Chỉ khoa của tôi” nếu có khoa.<br>3. Hệ thống kiểm tra trang và kích thước trang, kết hợp từ khóa và khoa nếu được gửi, rồi sắp học phần theo mã tăng dần.<br>4. Giao diện hiển thị kết quả và thông tin phân trang. Người dùng có thể đổi bộ lọc để tra cứu tiếp. |
| Alternative Flows | **AF1. Xem một học phần đã được tham chiếu** (rẽ nhánh từ bước 4).<br>1. Màn hình có định danh học phần yêu cầu lấy riêng dữ liệu của học phần đó.<br>2. Hệ thống kiểm tra định danh, tìm bản ghi và trả thông tin của học phần. Kết thúc use case.<br>**AF2. Tra cứu theo trạng thái hoạt động** (rẽ nhánh từ bước 3).<br>1. Màn hình gửi thêm trạng thái cần tra cứu.<br>2. Hệ thống áp điều kiện trạng thái cùng điều kiện khoa và từ khóa, đếm kết quả rồi lấy trang. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Phân trang hoặc định danh khoa sai** (bước 3). Máy chủ từ chối yêu cầu.<br>**E2. Lỗi tải dữ liệu** (bước 3). Danh mục hiển thị trạng thái lỗi và có thể tải lại.<br>**E3. Học phần không còn tồn tại** (AF1, bước 2). Máy chủ trả lỗi không tìm thấy. |
| Open Issues | Giới hạn thao tác quản trị theo khoa khác với bộ lọc danh mục. Bộ lọc “Chỉ khoa của tôi” mặc định tắt và máy chủ lọc theo khoa được gửi trong yêu cầu đọc. |

**AC-HP01-1.** Với cùng từ khóa và trang, bật bộ lọc khoa chỉ trả các học phần của khoa tài khoản.

Sequence và mã nguồn

- [getCourses()](../sequence-day-du/05-hoc-phan/UC_HP01-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP01-day-du.svg) · [list-courses.component.ts](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L102) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L30) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L47)
- [getCourseById()](../sequence-day-du/05-hoc-phan/UC_HP01-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP01-day-du.svg) · [detail-assessment.component.ts](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L452) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L58) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L69)

## UC_HP02 – Tạo học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP02 |
| Name | Tạo học phần |
| Goal | Thêm một học phần có mã duy nhất vào danh mục dùng chung để có thể sử dụng cho CTĐT và đề cương. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa tạo trong khoa của mình. |
| Pre-conditions | Người dùng có quyền tạo. Lãnh đạo khoa đã được gán khoa. Khoa được chỉ định, nếu có, phải tồn tại và đang hoạt động. |
| Post-conditions | Học phần mới được lưu ở trạng thái hoạt động. Hệ thống ghi nhật ký tạo và làm mới danh mục sau khi biểu mẫu lưu thành công. |
| Main Flow | 1. Người dùng mở biểu mẫu thêm học phần.<br>2. Người dùng nhập mã, tên, tín chỉ nếu có và xác định khoa theo quyền. Biểu mẫu giới hạn mã 64 ký tự, tên 255 ký tự, tín chỉ không âm và chuẩn hóa mã thành chữ hoa khi gửi.<br>3. Máy chủ kiểm tra quyền trên khoa, kiểm tra mã chưa được sử dụng rồi kiểm tra khoa chỉ định.<br>4. Hệ thống tạo học phần đang hoạt động, lưu và ghi nhật ký.<br>5. Giao diện báo thành công, đóng biểu mẫu và tải lại danh mục. |
| Alternative Flows | **AF1. Quản trị viên tạo học phần chưa có khoa** (rẽ nhánh từ bước 2).<br>1. Quản trị viên để trống khoa. Hệ thống lưu học phần chưa có khoa quản lý. Quay lại bước 4 của Main Flow.<br>**AF2. Lãnh đạo khoa không gửi khoa** (rẽ nhánh từ bước 3).<br>1. Máy chủ gán khoa trên tài khoản làm khoa quản lý. Quay lại bước 3 của Main Flow tại phần kiểm tra mã và khoa. |
| Exception | **E1. Biểu mẫu chưa hợp lệ** (bước 2). Giao diện đánh dấu các trường lỗi và giữ biểu mẫu.<br>**E2. Khoa không hợp lệ hoặc ngoài quyền** (bước 3). Máy chủ từ chối nếu quản lý chưa có khoa, gửi khoa khác, hoặc khoa được chọn không tồn tại hay đã bị khóa.<br>**E3. Mã đã tồn tại** (bước 3 hoặc 4). Hệ thống từ chối mã trùng, kể cả xung đột phát sinh trong lúc lưu. |
| Open Issues | Không có. |

**AC-HP02-1.** Tạo với mã mới thành công và bản ghi hoạt động. Tạo với cùng mã trả lỗi và không có bản ghi thứ hai.

Sequence và mã nguồn

- [createCourse()](../sequence-day-du/05-hoc-phan/UC_HP02-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP02-day-du.svg) · [`course-modal.component.ts`](../../LMS-UI/src/app/mng/courses/course-modal/course-modal.component.ts#L177) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L66) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L81)

## UC_HP03 – Cập nhật học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP03 |
| Name | Cập nhật học phần |
| Goal | Sửa thông tin học phần trong phạm vi quản lý và tuân thủ ràng buộc của các phiên bản CTĐT đã dùng học phần. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa sửa học phần thuộc khoa của mình. |
| Pre-conditions | Đã chọn học phần còn tồn tại. Người thực hiện có quyền ghi trên học phần. |
| Post-conditions | Thông tin hợp lệ được lưu, mã giữ nguyên, hệ thống ghi nhật ký và làm mới danh mục. |
| Main Flow | 1. Người dùng mở biểu mẫu sửa. Giao diện nạp dữ liệu hiện tại và khóa trường mã.<br>2. Người dùng sửa tên, số tín chỉ hoặc chọn khoa đang hoạt động nếu có quyền và bấm lưu.<br>3. Máy chủ kiểm tra quyền trên học phần rồi đọc bản ghi. Nếu tên hoặc số tín chỉ thay đổi, hệ thống truy các phiên bản CTĐT có liên kết tới học phần.<br>4. Máy chủ kiểm tra khoa được gửi, cập nhật các trường được hỗ trợ rồi lưu và ghi nhật ký.<br>5. Giao diện báo hoàn tất, đóng biểu mẫu và tải lại danh mục. |
| Alternative Flows | **AF1. Yêu cầu cập nhật trạng thái hoạt động** (rẽ nhánh từ bước 4).<br>1. Nếu yêu cầu vô hiệu hóa một học phần đang hoạt động, máy chủ kiểm tra các liên kết tới phiên bản đang áp dụng trước khi đổi trạng thái.<br>2. Nếu yêu cầu bật hoạt động, máy chủ đặt trạng thái hoạt động. Quay lại bước 4 của Main Flow tại bước lưu.<br>**AF2. Bỏ trống khoa khi lưu biểu mẫu sửa** (rẽ nhánh từ bước 2).<br>1. Giao diện bỏ qua trường khoa trong yêu cầu nên máy chủ giữ khoa hiện có. Quay lại bước 3 của Main Flow. |
| Exception | **E1. Thiếu quyền hoặc không tìm thấy học phần** (bước 3). Máy chủ từ chối lưu.<br>**E2. Tên hoặc tín chỉ bị khóa** (bước 3). Nếu học phần thuộc phiên bản đang áp dụng hoặc đã lưu trữ, máy chủ báo lỗi nghiệp vụ khi nội dung đó thay đổi.<br>**E3. Không được đổi khoa hoặc khoa không hợp lệ** (bước 3 hoặc 4). Máy chủ từ chối yêu cầu, kể cả khi lãnh đạo khoa gửi yêu cầu chuyển khoa chủ quản.<br>**E4. Học phần đang dùng trong bản đang áp dụng** (AF1, bước 1). Máy chủ từ chối vô hiệu hóa. |
| Open Issues | Biểu mẫu sửa hiện tại gửi tên, tín chỉ và khoa nếu có. Nhánh trạng thái thuộc hợp đồng cập nhật phía máy chủ. |

**AC-HP03-1.** Sửa tên của học phần đã có trong phiên bản lưu trữ trả lỗi, còn lưu với tên và tín chỉ giữ nguyên không bị quy tắc này chặn.

Sequence và mã nguồn

- [updateCourse()](../sequence-day-du/05-hoc-phan/UC_HP03-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP03-day-du.svg) · [`course-modal.component.ts`](../../LMS-UI/src/app/mng/courses/course-modal/course-modal.component.ts#L155) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L74) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L115)

## UC_HP04 – Xóa học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP04 |
| Name | Xóa học phần |
| Goal | Xóa một học phần khỏi danh mục khi các ràng buộc liên kết cho phép. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa thực hiện đối với học phần của khoa mình. |
| Pre-conditions | Người dùng có quyền xóa học phần đã chọn. |
| Post-conditions | Bản ghi học phần được xóa, hệ thống ghi nhật ký, giao diện tải lại danh sách. |
| Main Flow | 1. Người dùng chọn xóa học phần và xác nhận trong hộp thoại.<br>2. Máy chủ xác minh phạm vi quản lý và kiểm tra học phần còn tồn tại.<br>3. Hệ thống tìm liên kết tới các phiên bản CTĐT và kiểm tra học phần có đang được dùng trong phiên bản đang áp dụng hay không.<br>4. Hệ thống tiếp tục kiểm tra liên kết khung còn lại. Khi không còn liên kết, hệ thống xóa học phần và ghi nhật ký.<br>5. Giao diện báo xóa thành công và tải lại danh mục. |
| Alternative Flows | Không có. |
| Exception | **E1. Học phần đã bị xóa hoặc không thuộc quyền quản lý** (bước 2). Hệ thống trả lỗi và không xóa.<br>**E2. Học phần nằm trong phiên bản đang áp dụng** (bước 3). Hệ thống báo đang được dùng trong phiên bản đang áp dụng.<br>**E3. Học phần vẫn có liên kết khung** (bước 4). Hệ thống từ chối xóa dù liên kết còn lại chỉ thuộc bản nháp hoặc bản đã lưu trữ.<br>**E4. Không xóa được** (bước 4). Giao diện báo lỗi và giữ danh mục hiện tại. |
| Open Issues | Hộp thoại còn nhắc đến đề cương. Luồng xóa trong service hiện kiểm tra liên kết khung và trạng thái phiên bản, chưa có bước tra cứu kho đề cương. |

**AC-HP04-1.** Xóa học phần còn liên kết với bất kỳ phiên bản nào bị từ chối. Học phần hợp lệ được xóa và có bản ghi nhật ký.

Sequence và mã nguồn

- [deleteCourse()](../sequence-day-du/05-hoc-phan/UC_HP04-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP04-day-du.svg) · [`list-courses.component.ts`](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L293) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L91) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L144)

## UC_HP05 – Nhập danh sách học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP05 |
| Name | Nhập danh sách học phần |
| Goal | Tạo nhiều học phần từ CSV hoặc Excel và nhận kết quả đủ để sửa các dòng bị lỗi. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa nhập cho khoa của mình. |
| Pre-conditions | Người dùng có quyền nhập. Tệp có dòng tiêu đề và ít nhất một dòng dữ liệu. Cột mã, tên và tín chỉ là bắt buộc. |
| Post-conditions | Mỗi dòng hợp lệ tạo một học phần đang hoạt động. Hệ thống trả tổng số dòng, số thành công, số lỗi và chi tiết lỗi theo giới hạn hiển thị, đồng thời ghi nhật ký cho cả lô đã xử lý. |
| Main Flow | 1. Người dùng mở chức năng nhập và chọn tệp CSV hoặc Excel. Quản trị viên có thể chọn khoa mặc định cho lô.<br>2. Hệ thống kiểm tra quyền, khoa mặc định và tệp. Với Excel, hệ thống chuyển nội dung sang CSV trước khi đọc. Hệ thống nhận các tên cột theo mẫu hoặc tên tiếng Việt tương ứng.<br>3. Hệ thống kiểm tra từng dòng về đủ cột, mã hợp lệ dài tối đa 64 ký tự, tên tối đa 255 ký tự và tín chỉ là số nguyên không âm. Hệ thống kiểm tra mã đã gặp và mã đã có trong danh mục.<br>4. Hệ thống xác định khoa của từng dòng theo quyền và lưu từng học phần hợp lệ. Mỗi lỗi dòng được thu thập để người nhập sửa tiếp.<br>5. Hệ thống tổng hợp số liệu, ghi nhật ký và trả kết quả. Nếu có học phần mới, giao diện báo thành công và làm mới danh mục. |
| Alternative Flows | **AF1. Tải tệp mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng chọn mẫu CSV hoặc Excel và tải về.<br>2. Người dùng điền dữ liệu theo các cột mẫu. Quay lại bước 1 của Main Flow.<br>**AF2. Quản trị viên khai mã khoa trên dòng** (rẽ nhánh từ bước 4).<br>1. Hệ thống dùng khoa đang hoạt động tương ứng với mã đó. Nếu dòng bỏ trống mã khoa, dùng khoa mặc định nếu có. Quay lại bước 4 của Main Flow tại bước lưu.<br>**AF3. Lãnh đạo khoa nhập tệp có mã khoa** (rẽ nhánh từ bước 4).<br>1. Hệ thống gán khoa tài khoản cho lô và bỏ qua mã khoa trên từng dòng. Quay lại bước 4 của Main Flow tại bước lưu.<br>**AF4. Không có dòng nào được lưu** (rẽ nhánh từ bước 5).<br>1. Giao diện cảnh báo và hiển thị kết quả lỗi. Kết thúc use case. |
| Exception | **E1. Tệp không đọc được hoặc thiếu cấu trúc bắt buộc** (bước 2). Yêu cầu bị từ chối trước khi xử lý dòng.<br>**E2. Khoa mặc định không hợp lệ hoặc ngoài quyền** (bước 2). Hệ thống từ chối cả lô.<br>**E3. Mã trùng, dòng thiếu dữ liệu, sai tín chỉ hoặc khoa theo dòng không hợp lệ** (bước 3 hoặc 4). Hệ thống ghi số dòng, mã và thông báo, rồi tiếp tục với dòng tiếp theo. Mã trùng khi ghi cũng được ghi nhận theo dòng. |
| Open Issues | Biểu mẫu tạo tay chuẩn hóa mã thành chữ hoa. Luồng nhập giữ nội dung mã sau khi cắt khoảng trắng. |

**AC-HP05-1.** Với một dòng hợp lệ và một dòng có tín chỉ âm, hệ thống lưu đúng một học phần và trả lỗi của dòng có tín chỉ âm.

Sequence và mã nguồn

- [getImportTemplateCsv()](../sequence-day-du/05-hoc-phan/UC_HP05-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP05-day-du.svg) · [`course-import-modal.component.ts`](../../LMS-UI/src/app/mng/courses/course-import-modal/course-import-modal.component.ts#L166) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L97) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L92)
- [importCourses()](../sequence-day-du/05-hoc-phan/UC_HP05-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP05-day-du.svg) · [`course-import-modal.component.ts`](../../LMS-UI/src/app/mng/courses/course-import-modal/course-import-modal.component.ts#L186) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L105) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L102)

[Xử lý nghiệp vụ · CourseImportHelper.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CourseImportHelper.java)

## UC_HP06 – Xem khung học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP06 |
| Name | Xem khung học phần |
| Goal | Tra cứu các học phần đã gắn với một phiên bản CTĐT theo học kỳ, loại, nhóm và các quan hệ học trước hoặc tiên quyết. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa, Giảng viên có quyền xem khung CTĐT. |
| Pre-conditions | Người dùng đã mở một phiên bản chương trình còn tồn tại. |
| Post-conditions | Giao diện hiển thị trang học phần của phiên bản, kèm thông tin danh mục và mã các học phần liên quan tìm được. |
| Main Flow | 1. Người dùng mở tab khung học phần của phiên bản.<br>2. Người dùng có thể chọn học kỳ, loại, nhóm hoặc tìm theo mã và tên. Khi thay điều kiện lọc, giao diện về trang đầu.<br>3. Máy chủ kiểm tra phiên bản và phân trang. Hệ thống đọc các liên kết của phiên bản theo thứ tự học kỳ rồi định danh học phần.<br>4. Hệ thống nạp thông tin danh mục của các học phần chính và học phần liên quan theo lô, áp bộ lọc và cắt đúng trang.<br>5. Giao diện hiển thị kết quả với số tín chỉ của liên kết, loại, nhóm, học phần học trước, tiên quyết và tổng số kết quả. |
| Alternative Flows | **AF1. Tải một học phần đã chọn** (rẽ nhánh từ bước 5).<br>1. Khi ô chọn cần đồng bộ một mục chưa có trong danh sách, giao diện yêu cầu đúng học phần trong phiên bản đó.<br>2. Hệ thống đọc liên kết và bổ sung thông tin học phần cùng mã liên quan. Kết thúc use case.<br>**AF2. Không có kết quả phù hợp** (rẽ nhánh từ bước 4).<br>1. Máy chủ trả trang rỗng và tổng số tương ứng. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Phiên bản không tồn tại hoặc định danh/phân trang không hợp lệ** (bước 3). Máy chủ trả lỗi.<br>**E2. Học phần không có trong phiên bản** (AF1, bước 2). Máy chủ báo không tìm thấy liên kết. |
| Open Issues | Khung học phần hiển thị theo liên kết của từng phiên bản. Việc tra cứu vẫn thực hiện được đối với phiên bản đã lưu trữ. |

**AC-HP06-1.** Với bộ lọc theo học kỳ và từ khóa, trang chỉ chứa học phần phù hợp trong phiên bản đã chọn và có tổng số sau khi lọc.

Sequence và mã nguồn

- [getCourses()](../sequence-day-du/05-hoc-phan/UC_HP06-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP06-day-du.svg) · [program-courses-table.component.ts](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/program-courses-table/program-courses-table.component.ts#L126) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L118) → [`ProgramCourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramCourseController.java#L37)
- [getCourse()](../sequence-day-du/05-hoc-phan/UC_HP06-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP06-day-du.svg) · [clo-pi-matrix-table.component.ts](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/clo-pi-matrix-table/clo-pi-matrix-table.component.ts#L75) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L146) → [`ProgramCourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramCourseController.java#L55)

## UC_HP07 – Nhập khung học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP07 |
| Name | Nhập khung học phần |
| Goal | Thêm hoặc cập nhật liên kết học phần trong một phiên bản CTĐT, gồm học kỳ, tín chỉ, phân loại và học phần học trước hoặc tiên quyết. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa thực hiện trong phạm vi khoa quản lý chương trình. |
| Pre-conditions | Đã chọn phiên bản còn tồn tại và người dùng có quyền ghi. Trong màn hình chi tiết, chỉ phiên bản đang áp dụng hiển thị nút nhập. Tệp có cột mã học phần. |
| Post-conditions | Hệ thống lưu lô liên kết hợp lệ, trả số liên kết thêm mới và cập nhật, danh sách kết quả cùng cảnh báo, rồi ghi nhật ký nhập. |
| Main Flow | 1. Người dùng mở chức năng nhập khung và chọn tệp CSV hoặc Excel.<br>2. Hệ thống xác minh quyền theo chương trình của phiên bản, kiểm tra phiên bản chưa lưu trữ và đọc dữ liệu tệp.<br>3. Hệ thống đọc danh sách liên kết hiện có. Với mỗi mã học phần tìm thấy, hệ thống xác định học kỳ, tín chỉ, loại, nhóm, học phần trước và học phần tiên quyết. Học kỳ hoặc tín chỉ nhập vào phải là số nguyên dương. Nếu để trống tín chỉ, hệ thống lấy tín chỉ từ danh mục.<br>4. Nếu học phần đã có trong khung, hệ thống cập nhật liên kết. Nếu chưa có, hệ thống chuẩn bị liên kết mới. Sau khi xử lý hết dòng, hệ thống lưu lô và dựng dữ liệu trả về.<br>5. Giao diện công bố số thêm mới và cập nhật, hiển thị cảnh báo nếu có và tải lại khung học phần. |
| Alternative Flows | **AF1. Tải tệp mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng chọn mẫu CSV hoặc Excel, tải về và điền dữ liệu. Quay lại bước 1 của Main Flow.<br>**AF2. Không tìm thấy mã học phần** (rẽ nhánh từ bước 3).<br>1. Nếu thiếu mã học phần chính trong danh mục, bỏ qua cả dòng và ghi cảnh báo. Nếu thiếu một mã học phần học trước hoặc tiên quyết, chỉ bỏ qua mã liên quan đó.<br>2. Hệ thống xử lý phần dữ liệu còn lại. Quay lại bước 3 của Main Flow.<br>**AF3. Nhập từ trình nhập phiên bản CTĐT** (rẽ nhánh từ bước 1).<br>1. Sau khi nhập thành công chuẩn đầu ra của phiên bản, người dùng tiếp tục bước nhập khung trên phiên bản vừa nhận.<br>2. Giao diện dùng cùng luồng xử lý nhập khung và hiển thị kết quả ngay trong trình nhập. Kết thúc use case. |
| Exception | **E1. Thiếu quyền, phiên bản không tồn tại hoặc đã lưu trữ** (bước 2). Máy chủ từ chối nhập.<br>**E2. Tệp trống, thiếu tiêu đề/dữ liệu hoặc thiếu cột mã học phần** (bước 2). Máy chủ trả lỗi cấu trúc tệp.<br>**E3. Dữ liệu không hợp lệ** (bước 3). Mã chính trống, học kỳ/tín chỉ sai, phân loại sai, tự tham chiếu hoặc trùng một mã giữa hai loại quan hệ làm yêu cầu dừng trước lúc lưu lô.<br>**E4. Ghi dữ liệu thất bại** (bước 4). Giao diện báo lỗi thay vì hiển thị kết quả nhập thành công. |
| Open Issues | Máy chủ chặn phiên bản đã lưu trữ. Nút nhập trên màn hình chi tiết dùng điều kiện hẹp hơn là phiên bản đang áp dụng. Các liên kết không xuất hiện trong tệp được giữ lại. |

**AC-HP07-1.** Một dòng có mã chính chưa tồn tại tạo cảnh báo và bỏ qua. Một dòng tự tham chiếu làm yêu cầu dừng trước lúc lưu lô.

Sequence và mã nguồn

- [getImportTemplateCsv()](../sequence-day-du/05-hoc-phan/UC_HP07-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP07-day-du.svg) · [`program-courses-table.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/program-courses-table/program-courses-table.component.ts#L253) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L153) → [`ProgramCourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramCourseController.java#L73)
- [importProgramCoursesCsv()](../sequence-day-du/05-hoc-phan/UC_HP07-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP07-day-du.svg) · [`program-courses-table.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/program-courses-table/program-courses-table.component.ts#L270) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L161) → [`ProgramCourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramCourseController.java#L83)
- [submitCoursesImport() · từ trình nhập CTĐT](../sequence-day-du/05-hoc-phan/UC_HP07-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP07-day-du.svg) · [Điểm gọi trên Angular](../../LMS-UI/src/app/mng/curriculum/curriculum-version-import-modal/curriculum-import.controller.ts#L284)

[Xử lý nghiệp vụ · ProgramCourseImportHelper.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ProgramCourseImportHelper.java)

## UC_HP08 – Phân công soạn đề cương

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HP08 |
| Name | Phân công soạn đề cương |
| Goal | Chọn danh sách giảng viên phụ trách biên soạn đề cương cho một học phần. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa thực hiện với học phần do khoa mình quản lý. |
| Pre-conditions | Học phần còn tồn tại và người dùng có quyền quản lý. Giảng viên được chọn còn hoạt động và thuộc khoa quản lý học phần nếu học phần có khoa. |
| Post-conditions | Danh sách phân công được thay bằng danh sách gửi hợp lệ. Nhật ký ghi danh sách trước và sau, sau đó giao diện tải lại danh mục. |
| Main Flow | 1. Người dùng mở chức năng phân công ở dòng học phần. Giao diện điền sẵn danh sách được phân công và lấy danh sách ứng viên.<br>2. Hệ thống tra các tài khoản giảng viên đang hoạt động, lọc theo khoa nếu được yêu cầu, sắp theo họ tên rồi tên đăng nhập, và trả thông tin ứng viên.<br>3. Người dùng chọn một hoặc nhiều ứng viên rồi lưu.<br>4. Máy chủ xác minh quyền, đọc học phần, bỏ định danh rỗng và trùng rồi kiểm tra tài khoản, vai trò, trạng thái và khoa.<br>5. Hệ thống thay danh sách phân công, lưu, ghi nhật ký và trả học phần đã cập nhật. Giao diện báo thành công, đóng biểu mẫu và tải lại danh mục. |
| Alternative Flows | **AF1. Gỡ toàn bộ phân công** (rẽ nhánh từ bước 3).<br>1. Người dùng bỏ chọn tất cả và lưu.<br>2. Hệ thống lưu danh sách trống và ghi lại sự thay đổi. Quay lại bước 5 của Main Flow tại phần trả kết quả.<br>**AF2. Học phần chưa có khoa** (rẽ nhánh từ bước 2).<br>1. Khi quản trị viên mở biểu mẫu cho học phần chưa có khoa, giao diện lấy ứng viên đang hoạt động toàn trường. Quay lại bước 3 của Main Flow. |
| Exception | **E1. Lỗi tải ứng viên** (bước 2). Giao diện dùng danh sách ứng viên rỗng.<br>**E2. Học phần không tồn tại hoặc thiếu quyền quản lý** (bước 4). Máy chủ từ chối thay đổi.<br>**E3. Ứng viên không hợp lệ** (bước 4). Máy chủ từ chối khi định danh sai, tài khoản không tồn tại, bị khóa, thiếu vai trò giảng viên hoặc khác khoa với học phần.<br>**E4. Không lưu được** (bước 5). Giao diện hiển thị lỗi trong biểu mẫu. |
| Open Issues | Giao diện có thể hiện thao tác quản lý cho lãnh đạo khoa trên học phần chưa có khoa. Máy chủ kiểm tra khoa chủ quản và từ chối ghi với trường hợp này. |

**AC-HP08-1.** Lưu danh sách rỗng gỡ các phân công cũ. Lưu danh sách chứa một giảng viên khác khoa bị từ chối và giữ phân công cũ.

Sequence và mã nguồn

- [updateSyllabusLecturers()](../sequence-day-du/05-hoc-phan/UC_HP08-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP08-day-du.svg) · [`list-courses.component.ts`](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L260) → [`course.service.ts`](../../LMS-UI/src/app/core/services/course/course.service.ts#L82) → [`CourseController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CourseController.java#L130)
- [getActiveLecturers() · tải ứng viên](../sequence-day-du/05-hoc-phan/UC_HP08-day-du.puml) · [SVG](../xem-truoc/05-hoc-phan/UC_HP08-day-du.svg) · [Điểm gọi trên Angular](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L214)

[Xử lý nghiệp vụ · CourseServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CourseServiceImpl.java)
