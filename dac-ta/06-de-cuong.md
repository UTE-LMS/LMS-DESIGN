# Quản lý đề cương và liên kết CLO–PI

[Use Case phân hệ](../usecase/06-de-cuong.puml) · [Xem sơ đồ](../xem-truoc/06-de-cuong.svg)

## UC_DC01 – Xem đề cương và CLO

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DC01 |
| Name | Xem đề cương và CLO |
| Goal | Tra cứu đề cương của học phần hoặc phiên bản CTĐT, đọc thông tin hiệu lực, chuẩn đầu ra học phần và các chương tương ứng. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa, Giảng viên có quyền truy cập khu quản lý. |
| Pre-conditions | Người dùng đã đăng nhập. Đã chọn học phần, phiên bản CTĐT hoặc đề cương tùy điểm tra cứu. |
| Post-conditions | Giao diện hiển thị đúng đề cương, mã học phần, thông tin hiệu lực, CLO và chương. Nếu có liên kết với các phiên bản CTĐT, người dùng có thể xem khối thông tin tương ứng. Thao tác chỉ đọc. |
| Main Flow | 1. Người dùng mở màn hình Đề cương và chọn học phần. Danh mục có thể mở rộng sang toàn trường theo tùy chọn trên giao diện.<br>2. Máy chủ kiểm tra học phần tồn tại, đọc các đề cương theo mã phiên bản rồi bổ sung thông tin học phần và học kỳ. Giao diện hiển thị danh sách và trạng thái từng đề cương.<br>3. Người dùng mở chi tiết một phiên bản. Máy chủ đọc đề cương, danh sách CLO, chương và liên kết với các phiên bản CTĐT.<br>4. Hệ thống ghép từng chương với mã, mô tả và mức Bloom của CLO được gán. Với mỗi phiên bản CTĐT liên quan, hệ thống ghép thông tin phiên bản, PLO, PI và các liên kết CLO–PI.<br>5. Giao diện hiển thị chi tiết. Người dùng có thể đổi bộ lọc phiên bản CTĐT trên dữ liệu đã tải. |
| Alternative Flows | **AF1. Tra cứu theo phiên bản CTĐT** (rẽ nhánh từ bước 1).<br>1. Hệ thống kiểm tra phiên bản, đọc những học phần thuộc khung rồi lấy đề cương tương ứng.<br>2. Nếu có, áp bộ lọc học phần, trạng thái, học kỳ bắt đầu hiệu lực và từ khóa trong mã phiên bản. Nếu khung không có học phần, trả danh sách rỗng. Quay lại bước 2 của Main Flow tại phần hiển thị.<br>**AF2. Đọc dữ liệu riêng lẻ** (rẽ nhánh từ bước 3).<br>1. Màn hình sử dụng dữ liệu có thể đọc riêng thông tin đề cương, danh sách chương, danh sách CLO hoặc một CLO đã biết định danh.<br>2. Hệ thống trả phạm vi dữ liệu được yêu cầu. Kết thúc use case.<br>**AF3. Chọn các phiên bản CTĐT cụ thể** (rẽ nhánh từ bước 4).<br>1. Khi yêu cầu có danh sách phiên bản, hệ thống dựng khối theo danh sách đã chọn. Khi không có, hệ thống suy danh sách từ các liên kết hiện có. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Không tìm thấy học phần, đề cương, CLO hoặc phiên bản CTĐT** (bước 2, 3, AF1 hoặc AF2). Máy chủ báo không tìm thấy đối tượng được tra cứu.<br>**E2. Định danh không hợp lệ** (bước 2–4). Máy chủ từ chối yêu cầu.<br>**E3. Không tải được chi tiết** (bước 3 hoặc 4). Giao diện hiện trạng thái lỗi và cho tải lại. |
| Open Issues | Tra cứu riêng một CLO và tra cứu danh sách theo phiên bản CTĐT đã có điểm gọi trong service Angular. Chưa thấy màn hình gọi trực tiếp hai thao tác này. |

**AC-DC01-1.** Mở chi tiết một đề cương có hai chương và liên kết tới một phiên bản CTĐT thì phần dữ liệu tổng hợp có cả hai chương, CLO của từng chương và đúng khối CTĐT liên quan.

Sequence và mã nguồn

- [getSyllabiByCourse()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [list-syllabi.component.ts](../../LMS-UI/src/app/mng/syllabi/list-syllabi/list-syllabi.component.ts#L416) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L29) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L49)
- [getSyllabiByProgramVersion()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L49) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L63)
- [getSyllabusById()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [detail-assessment.component.ts](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L429) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L73) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L165)
- [getSyllabusDetail()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [detail-syllabus.component.ts](../../LMS-UI/src/app/mng/syllabi/detail-syllabus/detail-syllabus.component.ts#L164) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L84) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L175)
- [getChapters()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [`detail-syllabus.component.ts`](../../LMS-UI/src/app/mng/syllabi/detail-syllabus/detail-syllabus.component.ts#L249) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L175) → [`SyllabusChapterController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusChapterController.java#L30)
- [getClos()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [`detail-assessment.component.ts`](../../LMS-UI/src/app/mng/assessments/detail-assessment/detail-assessment.component.ts#L403) → [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L18) → [`CloController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloController.java#L26)
- [getClo()](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L22) → [`CloController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloController.java#L36)
- [getCourseById() · xác định khoa để hiển thị nút khóa](../sequence-day-du/06-de-cuong/UC_DC01-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC01-day-du.svg) · [detail-syllabus.component.ts](../../LMS-UI/src/app/mng/syllabi/detail-syllabus/detail-syllabus.component.ts#L195)

[Xử lý nghiệp vụ · SyllabusDetailAssembler.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SyllabusDetailAssembler.java)

## UC_DC02 – Nhập đề cương

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DC02 |
| Name | Nhập đề cương |
| Goal | Tạo hoặc nhập lại đề cương của một học phần từ dữ liệu CLO và chương học, có thể đối chiếu trước khi ghi. |
| Actors | Quản trị viên, Trưởng khoa hoặc Phó khoa trong khoa quản lý học phần, Giảng viên được phân công soạn đề cương cho học phần. |
| Pre-conditions | Đã chọn học phần, mã phiên bản và tệp. Chế độ Excel dùng một tệp có hai trang CLO và chương. Chế độ CSV dùng đủ hai tệp tương ứng. Học kỳ bắt đầu hiệu lực là tùy chọn. |
| Post-conditions | Xem trước trả kết quả kiểm tra và các liên kết cũ liên quan, chưa ghi dữ liệu. Khi xác nhận, hệ thống lưu đề cương, CLO, chương và cập nhật định danh CLO trên liên kết cũ theo mã. Đề cương mới ở trạng thái đã xác nhận, các đề cương đã xác nhận khác của cùng học phần chuyển sang lưu trữ. Hệ thống ghi nhật ký nhập. |
| Main Flow | 1. Người dùng chọn học phần, mở chức năng nhập, điền mã phiên bản, chọn học kỳ hiệu lực nếu cần và chọn tệp theo chế độ.<br>2. Người dùng yêu cầu xem trước. Hệ thống kiểm tra quyền trên học phần, đọc dữ liệu và kiểm tra từng dòng CLO và chương. Mã CLO và mã chương không được trùng khi so không phân biệt hoa thường. Mức Bloom từ 1 đến 6, ngưỡng đạt lớn hơn 0 và không quá 1.<br>3. Hệ thống đối chiếu quan hệ chương–CLO, kiểm tra tất cả CLO được gán ít nhất một chương và rà các tham chiếu của đề cương cùng mã nếu có. Giao diện hiện CLO, chương, số lượng và thông tin liên quan.<br>4. Người dùng kiểm tra kết quả và xác nhận. Máy chủ đọc lại tệp và áp lại các bước kiểm tra trước khi ghi.<br>5. Máy chủ lưu đề cương, xử lý các đề cương đã xác nhận khác, lưu CLO mới rồi đồng bộ chương và cập nhật các liên kết CLO–PI hiện có theo mã CLO.<br>6. Hệ thống ghi nhật ký, trả đề cương và dữ liệu vừa lưu kèm số lượng CLO, chương, liên kết. Giao diện báo thành công và tải lại danh sách đề cương của học phần. |
| Alternative Flows | **AF1. Tải mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng tải một mẫu Excel gộp hai trang hoặc tải riêng mẫu CSV cho CLO và chương.<br>2. Người dùng điền dữ liệu theo mẫu. Quay lại bước 1 của Main Flow.<br>**AF2. Sửa dữ liệu sau khi xem trước** (rẽ nhánh từ bước 3).<br>1. Người dùng quay lại bước chuẩn bị tệp, thay tệp hoặc sửa thông tin phiên bản.<br>2. Quay lại bước 2 của Main Flow.<br>**AF3. Nhập lại phiên bản cùng mã chưa lưu trữ** (rẽ nhánh từ bước 5).<br>1. Hệ thống giữ bản ghi đề cương và thay CLO. Nếu gửi học kỳ bắt đầu hiệu lực thì cập nhật giá trị đó.<br>2. Chương cùng mã giữ định danh, chương mới được tạo, chương bị bỏ được xóa sau khi qua kiểm tra tham chiếu. Các liên kết cũ được cập nhật sang định danh CLO mới theo mã.<br>3. Quay lại bước 6 của Main Flow. |
| Exception | **E1. Sai quyền hoặc học phần không tồn tại** (bước 2 hoặc 4). Máy chủ từ chối yêu cầu.<br>**E2. Tệp sai chế độ, thiếu cột, thiếu trang tính hoặc không đọc được** (bước 2 hoặc 4). Giao diện báo lỗi và cho chọn lại tệp.<br>**E3. Dữ liệu CLO hoặc chương không hợp lệ** (bước 2–4). Máy chủ chỉ ra dữ liệu sai như Bloom ngoài khoảng, ngưỡng sai, tên chương trống/quá dài, mã trùng hoặc CLO không được gán.<br>**E4. Phiên bản đã lưu trữ** (bước 3 hoặc 4). Máy chủ yêu cầu dùng mã mới.<br>**E5. Bỏ CLO đang có liên kết hoặc chương đang được bài đánh giá dùng** (bước 3 hoặc 4). Máy chủ từ chối trước khi thay dữ liệu.<br>**E6. Lỗi ghi dữ liệu** (bước 5). Giao dịch nhập thất bại và giao diện giữ kết quả lỗi. |
| Open Issues | Luồng nhập nhận định danh học kỳ bắt đầu hiệu lực nhưng không có bước tra kho học kỳ ở backend nhập. Xem trước có thể hiện trạng thái dự kiến đã xác nhận; trạng thái này chưa làm thay đổi dữ liệu lưu trữ. |

**AC-DC02-1.** Cùng một tệp hợp lệ, xem trước không thay bản ghi. Xác nhận tạo đề cương đã xác nhận. Nhập lại mà bỏ chương có bài đánh giá thì bị từ chối trước lúc ghi.

Sequence và mã nguồn

- [downloadImportTemplate()](../sequence-day-du/06-de-cuong/UC_DC02-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC02-day-du.svg) · [syllabus-import.controller.ts](../../LMS-UI/src/app/mng/syllabi/syllabus-import-modal/syllabus-import.controller.ts#L225) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L98) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L83)
- [previewImportSyllabusCsv()](../sequence-day-du/06-de-cuong/UC_DC02-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC02-day-du.svg) · [syllabus-import.controller.ts](../../LMS-UI/src/app/mng/syllabi/syllabus-import-modal/syllabus-import.controller.ts#L276) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L129) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L120)
- [importSyllabusCsv()](../sequence-day-du/06-de-cuong/UC_DC02-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC02-day-du.svg) · [syllabus-import.controller.ts](../../LMS-UI/src/app/mng/syllabi/syllabus-import-modal/syllabus-import.controller.ts#L340) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L114) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L145)

[Xử lý nghiệp vụ · SyllabusImportServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SyllabusImportServiceImpl.java)

## UC_DC03 – Khóa đề cương

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DC03 |
| Name | Khóa đề cương |
| Goal | Chuyển đề cương đã xác nhận sang lưu trữ để ngừng cập nhật nội dung và liên kết của phiên bản đó. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa quản lý học phần thuộc khoa mình. |
| Pre-conditions | Người dùng đã mở chi tiết đề cương và có quyền quản lý trạng thái. Giao diện chỉ hiện thao tác khóa phù hợp với trạng thái hiện tại. |
| Post-conditions | Đề cương chuyển sang lưu trữ và có nhật ký đổi trạng thái khi phát sinh thay đổi. Giao diện hiển thị trạng thái mới. Các liên kết đã có vẫn đọc được. |
| Main Flow | 1. Người dùng chọn khóa đề cương trong màn hình chi tiết và xác nhận.<br>2. Máy chủ kiểm tra quyền trên đề cương qua học phần chủ quản.<br>3. Hệ thống đọc đề cương, đối chiếu trạng thái hiện tại và xác định chuyển sang lưu trữ là hợp lệ.<br>4. Hệ thống ghi trạng thái lưu trữ, ghi nhật ký thay đổi và trả thông tin đề cương kèm dữ liệu học phần và hiệu lực.<br>5. Giao diện cập nhật trạng thái rồi báo hoàn tất. |
| Alternative Flows | **AF1. Đề cương đã ở trạng thái lưu trữ khi yêu cầu đến** (rẽ nhánh từ bước 3).<br>1. Máy chủ trả trạng thái hiện tại mà không lưu lại và không ghi thêm nhật ký.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Thiếu quyền trên đề cương hoặc đề cương đã không còn** (bước 2 hoặc 3). Hệ thống từ chối.<br>**E2. Chuyển trạng thái không hợp lệ** (bước 3). Hệ thống từ chối thay đổi.<br>**E3. Lỗi khi ghi** (bước 4). Giao diện báo lỗi thay vì đổi trạng thái hiển thị. |
| Open Issues | Khóa đề cương điều khiển việc cập nhật đề cương và ánh xạ. Việc nhập hoặc sửa điểm của lớp tiếp tục theo quy tắc của lớp và học kỳ. |

**AC-DC03-1.** Khóa bản đã xác nhận làm trạng thái đổi sang lưu trữ. Gửi lại yêu cầu khi đã lưu trữ không tạo thêm nhật ký thay đổi.

Sequence và mã nguồn

- [lockSyllabus()](../sequence-day-du/06-de-cuong/UC_DC03-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC03-day-du.svg) · [`detail-syllabus.component.ts`](../../LMS-UI/src/app/mng/syllabi/detail-syllabus/detail-syllabus.component.ts#L336) → [`syllabus.service.ts`](../../LMS-UI/src/app/core/services/course/syllabus.service.ts#L162) → [`SyllabusController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SyllabusController.java#L189)

[Xử lý nghiệp vụ · SyllabusServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SyllabusServiceImpl.java)

## UC_DC05 – Xem liên kết CLO–PI

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DC05 |
| Name | Xem liên kết CLO–PI |
| Goal | Tra cứu liên kết giữa CLO của một đề cương và PI của một phiên bản CTĐT dưới dạng ma trận đối chiếu. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa, Giảng viên có quyền truy cập màn hình khung CTĐT. |
| Pre-conditions | Người dùng đã mở phiên bản chương trình, chọn học phần và chọn đề cương cần đối chiếu. |
| Post-conditions | Ma trận có danh sách CLO, PI và các ô liên kết đã lưu cùng trọng số. Có thể xem dữ liệu đã lưu của phiên bản lưu trữ. |
| Main Flow | 1. Người dùng mở phần ma trận ở chi tiết CTĐT và chọn học phần cần xem.<br>2. Giao diện tải danh sách đề cương của học phần. Người dùng chọn một phiên bản đề cương.<br>3. Máy chủ kiểm tra đề cương và phiên bản CTĐT tồn tại, rồi đọc CLO của đề cương, PI của phiên bản và liên kết đúng cặp đề cương–phiên bản.<br>4. Hệ thống trả dữ liệu hàng, cột và ô liên kết. Giao diện hiển thị mã, nội dung và trọng số tại các ô có liên kết.<br>5. Người dùng đối chiếu nội dung hoặc đổi học phần, đề cương để tải ma trận khác. |
| Alternative Flows | **AF1. Đọc danh sách liên kết** (rẽ nhánh từ bước 3).<br>1. Máy chủ đọc các liên kết của đề cương; nếu có phiên bản CTĐT trong yêu cầu thì chỉ đọc liên kết của phiên bản đó.<br>2. Hệ thống bổ sung mã PI tìm được theo các định danh và trả danh sách liên kết. Kết thúc use case.<br>**AF2. Chưa có liên kết** (rẽ nhánh từ bước 4).<br>1. Hệ thống vẫn trả CLO và PI tìm được, còn tập ô liên kết rỗng. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Đề cương hoặc phiên bản CTĐT không tồn tại** (bước 3). Máy chủ từ chối yêu cầu.<br>**E2. Định danh không hợp lệ** (bước 3 hoặc AF1). Máy chủ báo lỗi.<br>**E3. Không tải được ma trận** (bước 3 hoặc 4). Giao diện hiển thị lỗi và cho thử lại. |
| Open Issues | Màn hình ma trận gọi dữ liệu tổng hợp của một cặp đề cương–phiên bản. Chưa thấy màn hình gọi riêng danh sách liên kết. |

**AC-DC05-1.** Chọn hai phiên bản CTĐT lần lượt phải trả PI và các ô liên kết đúng theo từng phiên bản, dù cùng dùng một đề cương.

Sequence và mã nguồn

- [getCloPiLinks()](../sequence-day-du/06-de-cuong/UC_DC05-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC05-day-du.svg) · [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L28) → [`CloPiLinkController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloPiLinkController.java#L40)
- [getCloPiMatrix()](../sequence-day-du/06-de-cuong/UC_DC05-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC05-day-du.svg) · [`clo-pi-matrix-table.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/clo-pi-matrix-table/clo-pi-matrix-table.component.ts#L222) → [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L37) → [`CloPiLinkController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloPiLinkController.java#L49)

[Xử lý nghiệp vụ · CloPiLinkServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CloPiLinkServiceImpl.java)

## UC_DC06 – Nhập liên kết CLO–PI

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DC06 |
| Name | Nhập liên kết CLO–PI |
| Goal | Thiết lập liên kết có trọng số cho từng cặp CLO và PI của đề cương trong một phiên bản CTĐT. |
| Actors | Quản trị viên. Trưởng khoa, Phó khoa thực hiện với phiên bản CTĐT do khoa mình quản lý, kể cả học phần liên khoa có trong khung. |
| Pre-conditions | Đã chọn đề cương và phiên bản CTĐT còn tồn tại, không bị lưu trữ. Học phần nằm trong khung của phiên bản nếu đề cương có học phần. Có tệp CSV hoặc Excel theo mẫu. |
| Post-conditions | Xem trước trả tập liên kết và cảnh báo mà không ghi. Khi xác nhận thành công, hệ thống thay tập liên kết của đúng một cặp đề cương–phiên bản, ghi nhật ký rồi tải lại ma trận. |
| Main Flow | 1. Người dùng chọn học phần và đề cương trong ma trận của phiên bản CTĐT rồi mở chức năng nhập.<br>2. Người dùng chọn tệp và yêu cầu xem trước. Hệ thống kiểm tra quyền ghi theo phiên bản, tình trạng đề cương và CTĐT, liên kết đã khóa và việc học phần có thuộc khung.<br>3. Máy chủ đọc CLO và PI theo đúng phạm vi, kiểm tra mã, trọng số, cặp trùng và dựng danh sách xem trước. Trọng số của từng liên kết phải lớn hơn 0 và không quá 1.<br>4. Giao diện hiển thị danh sách và cảnh báo. Người dùng xác nhận để máy chủ đọc và kiểm tra lại tệp.<br>5. Máy chủ xóa tập liên kết cũ của đúng cặp đề cương–phiên bản, ghi tập liên kết mới nếu có rồi đối chiếu lại từng lớp sử dụng đề cương. Hệ thống cập nhật thông báo thiếu liên kết của các phiên bản có sinh viên đang ghi danh trước khi ghi nhật ký nhập.<br>6. Giao diện báo số liên kết đã cập nhật, đóng biểu mẫu và tải lại ma trận hiện tại. |
| Alternative Flows | **AF1. Tải mẫu theo CLO** (rẽ nhánh từ bước 1).<br>1. Hệ thống tạo mẫu CSV hoặc Excel có sẵn một dòng cho từng CLO và để trống PI, trọng số.<br>2. Người dùng điền dữ liệu và quay lại bước 2 của Main Flow.<br>**AF2. Một CLO chưa cần ánh xạ** (rẽ nhánh từ bước 3).<br>1. Nếu cả PI và trọng số đều trống, hệ thống ghi cảnh báo, bỏ qua dòng và tiếp tục các dòng khác.<br>2. Quay lại bước 4 của Main Flow sau khi đọc hết tệp.<br>**AF3. Sửa tệp sau khi xem trước** (rẽ nhánh từ bước 4).<br>1. Người dùng quay lại chọn tệp, sửa dữ liệu rồi xem trước lại. Quay lại bước 2 của Main Flow. |
| Exception | **E1. Thiếu quyền, đề cương hoặc phiên bản CTĐT không tồn tại/đã lưu trữ** (bước 2 hoặc 4). Hệ thống từ chối.<br>**E2. Không được ghi đè liên kết** (bước 2 hoặc 4). Nếu đề cương đã xác nhận hoặc CTĐT đang áp dụng và đúng cặp đã có liên kết, hệ thống chặn cập nhật.<br>**E3. Học phần không thuộc khung hoặc đề cương chưa có CLO** (bước 2 hoặc 3, hoặc AF1 khi chưa có CLO). Hệ thống báo lý do và dừng.<br>**E4. Dữ liệu tệp sai** (bước 3 hoặc 4). Máy chủ từ chối khi thiếu cột bắt buộc, mã không hợp lệ, chỉ điền một trong hai ô PI và trọng số, trọng số sai hoặc cặp bị trùng.<br>**E5. Lỗi ghi** (bước 5). Giao dịch không hoàn tất, giao diện hiển thị lỗi và giữ biểu mẫu. |
| Open Issues | Kiểm tra phạm vi ghi dựa trên khoa quản lý CTĐT. Dòng bỏ trống cả PI và trọng số là cảnh báo; nếu mọi dòng được bỏ qua, kết quả hợp lệ có thể có 0 liên kết. |

**AC-DC06-1.** Gửi lần đầu một tệp hợp lệ cho cặp chưa có liên kết thì lưu thành công. Gửi lại cùng cặp đã có liên kết trong phiên bản đang áp dụng phải bị chặn.

**AC-DC06-2.** Xem trước không thay đổi thông báo. Khi lưu liên kết đầu tiên của một cặp đề cương và phiên bản chương trình, hệ thống đánh dấu đã xử lý cho các thông báo đang mở tương ứng ở mọi lớp dùng đề cương. Nếu thay thế bằng tập rỗng hợp lệ và vẫn còn sinh viên thuộc phiên bản đó, hệ thống [đối chiếu lại thông báo](16-thong-bao.md).

Sequence và mã nguồn

- [getImportTemplate()](../sequence-day-du/06-de-cuong/UC_DC06-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC06-day-du.svg) · [`clo-pi-links-import-modal.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/clo-pi-links-import-modal/clo-pi-links-import-modal.component.ts#L106) → [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L45) → [`CloPiLinkController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloPiLinkController.java#L63)
- [previewImportLinks()](../sequence-day-du/06-de-cuong/UC_DC06-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC06-day-du.svg) · [`clo-pi-links-import-modal.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/clo-pi-links-import-modal/clo-pi-links-import-modal.component.ts#L169) → [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L56) → [`CloPiLinkController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloPiLinkController.java#L81)
- [importLinks()](../sequence-day-du/06-de-cuong/UC_DC06-day-du.puml) · [SVG](../xem-truoc/06-de-cuong/UC_DC06-day-du.svg) · [`clo-pi-links-import-modal.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/clo-pi-links-import-modal/clo-pi-links-import-modal.component.ts#L202) → [`clo.service.ts`](../../LMS-UI/src/app/core/services/course/clo.service.ts#L71) → [`CloPiLinkController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CloPiLinkController.java#L102)

[Xử lý nghiệp vụ · CloPiLinkServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CloPiLinkServiceImpl.java)
