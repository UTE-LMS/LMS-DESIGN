# Quản lý lớp học phần

[Use Case phân hệ](../usecase/09-lop-hoc-phan.puml) · [Xem sơ đồ](../xem-truoc/09-lop-hoc-phan.svg)

## UC_LHP01 – Xem lớp học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_LHP01 |
| Name | Xem lớp học phần |
| Goal | Tra cứu danh sách và chi tiết lớp, gồm học phần, đề cương, học kỳ, giảng viên phụ trách, số sinh viên và trạng thái, trong phạm vi được phép xem. |
| Actors | Quản trị viên toàn trường. Trưởng khoa, Phó khoa theo khoa chủ quản học phần. Giảng viên xem lớp được phân công. |
| Pre-conditions | Người dùng đã đăng nhập và có quyền vào khu quản lý. Để mở chi tiết, lớp phải thuộc phạm vi đọc hoặc quản lý của người dùng. |
| Post-conditions | Danh sách có đúng điều kiện lọc, phạm vi quyền và trang. Chi tiết cung cấp bản ghi lớp cùng thông tin tham chiếu tìm được. Các thao tác này chỉ đọc. |
| Main Flow | 1. Người dùng mở trang Lớp học phần và chọn các điều kiện cần tra cứu, gồm năm học hoặc học kỳ, học phần và từ khóa trong mã lớp. Quản trị viên và lãnh đạo khoa có thể chọn giảng viên hoặc lọc lớp mình phụ trách.<br>2. Giao diện tải danh sách theo trang. Nếu chọn học kỳ cụ thể, yêu cầu ưu tiên kỳ đó. Nếu chỉ chọn năm học, máy chủ lấy các học kỳ thuộc năm để tìm lớp.<br>3. Máy chủ lấy các lớp ứng viên, giữ lớp mà người dùng được đọc hoặc được quản lý, rồi áp điều kiện giảng viên và từ khóa theo mã lớp. Kết quả được sắp theo mã lớp tăng dần trước khi phân trang.<br>4. Hệ thống bổ sung tên và tài khoản giảng viên, mã học kỳ, mã/tên học phần và phiên bản đề cương khi còn dữ liệu tham chiếu. Giao diện hiển thị kết quả và tổng số lớp phù hợp.<br>5. Người dùng mở chi tiết một lớp. Máy chủ kiểm tra quyền trên lớp cụ thể, đọc bản ghi rồi trả các thông tin liên quan. Giao diện hiển thị thông tin lớp và nạp danh sách ghi danh theo luồng Ghi danh. |
| Alternative Flows | **AF1. Năm học không có học kỳ hoặc bộ lọc không khớp lớp nào** (rẽ nhánh từ bước 2 hoặc 3).<br>1. Hệ thống trả trang rỗng và tổng phù hợp bằng không. Quay lại bước 4 của Main Flow.<br>**AF2. Tải khoa để xác định thao tác trên chi tiết lớp** (rẽ nhánh từ bước 5).<br>1. Sau khi có chi tiết, giao diện của lãnh đạo khoa không kiêm Quản trị viên đọc thêm học phần để biết khoa quản lý và xác định nút thao tác có thể hiển thị.<br>2. Máy chủ vẫn kiểm tra quyền khi có yêu cầu ghi. Kết thúc use case. |
| Exception | **E1. Định danh bộ lọc hoặc phân trang không hợp lệ** (bước 2 hoặc 3). Máy chủ từ chối yêu cầu.<br>**E2. Giảng viên gửi bộ lọc mang định danh người khác** (bước 3). Máy chủ từ chối yêu cầu.<br>**E3. Lớp ngoài phạm vi hoặc không còn tồn tại** (bước 5). Yêu cầu bị từ chối ở bước phân quyền nếu không tìm thấy lớp để xác minh quyền; nếu lớp biến mất sau kiểm tra quyền, bước đọc có thể báo không tìm thấy.<br>**E4. Không tải được dữ liệu** (bước 3–5). Giao diện hiển thị trạng thái lỗi. |
| Open Issues | Quyền đọc lịch sử vẫn có thể áp dụng khi tài khoản còn nằm trong danh sách phân công của lớp và còn vai trò trong hệ thống, kể cả đã bỏ vai trò giảng viên. Điểm đọc danh sách lớp hiện nhận các bộ lọc nêu trên và không thực thi bộ lọc phiên bản CTĐT. |

**AC-LHP01-1.** Giảng viên chỉ đọc được lớp trong phạm vi phân công. Bộ lọc năm học và kỳ cụ thể cùng xuất hiện thì kỳ cụ thể quyết định tập lớp được tìm.

Sequence và mã nguồn

- [getSections()](../sequence-day-du/09-lop-hoc-phan/UC_LHP01-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP01-day-du.svg) · [list-sections.component.ts](../../LMS-UI/src/app/mng/sections/list-sections/list-sections.component.ts#L201) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L28) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L50)
- [getSection()](../sequence-day-du/09-lop-hoc-phan/UC_LHP01-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP01-day-du.svg) · [detail-section.component.ts](../../LMS-UI/src/app/mng/sections/detail-section/detail-section.component.ts#L240) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L73) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L76)
- [getCourseById() · đọc khoa trên chi tiết lớp](../sequence-day-du/09-lop-hoc-phan/UC_LHP01-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP01-day-du.svg) · [DetailSectionComponent](../../LMS-UI/src/app/mng/sections/detail-section/detail-section.component.ts#L244)

[Lắp ráp danh sách và chi tiết](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SectionQueryAssembler.java) · [Phạm vi đọc và quản lý lớp](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/TeachingScopeChecker.java)

[Luồng nạp danh sách ghi danh](10-ghi-danh.md)

## UC_LHP02 – Tạo lớp học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_LHP02 |
| Name | Tạo lớp học phần |
| Goal | Mở lớp cho một học phần trong học kỳ đang mở, gắn đề cương đã xác nhận và ít nhất một giảng viên phụ trách. |
| Actors | Quản trị viên toàn trường. Trưởng khoa, Phó khoa mở lớp cho học phần thuộc khoa mình. |
| Pre-conditions | Đã chọn học phần còn tồn tại, đề cương đã xác nhận của học phần đó, học kỳ đang mở và giảng viên có tài khoản hoạt động với vai trò giảng viên. |
| Post-conditions | Một lớp có mã duy nhất được lưu ở trạng thái đang mở, chưa có sinh viên ghi danh. Hệ thống ghi nhật ký tạo và giao diện tải lại danh sách. |
| Main Flow | 1. Người dùng mở biểu mẫu, nhập mã lớp gồm 2–40 ký tự hợp lệ, chọn học kỳ, học phần và một đề cương thuộc học phần. Khi đổi học phần, giao diện làm mới lựa chọn đề cương.<br>2. Người dùng chọn ít nhất một giảng viên và gửi biểu mẫu. Giao diện kiểm tra các trường bắt buộc và định danh giảng viên.<br>3. Máy chủ xác minh quyền mở lớp trên học phần và kiểm tra mã lớp chưa được dùng. Máy chủ kiểm tra học phần tồn tại, đề cương đúng học phần và đã xác nhận, học kỳ còn mở.<br>4. Hệ thống loại ID giảng viên trùng, kiểm tra từng tài khoản còn hoạt động và có vai trò giảng viên. Hệ thống dựng lớp ở trạng thái đang mở, đặt số ghi danh ban đầu bằng không rồi lưu.<br>5. Hệ thống ghi nhật ký và trả thông tin lớp vừa mở. Giao diện đóng biểu mẫu, báo thành công và tải lại danh sách. |
| Alternative Flows | **AF1. Không tải được danh sách lựa chọn giảng viên** (rẽ nhánh từ bước 2).<br>1. Giao diện cho nhập định danh giảng viên thủ công trong chế độ dự phòng.<br>2. Hệ thống vẫn kiểm tra định danh và tài khoản. Quay lại bước 3 của Main Flow. |
| Exception | **E1. Biểu mẫu sai hoặc thiếu quyền mở lớp** (bước 2 hoặc 3). Hệ thống giữ biểu mẫu hoặc từ chối yêu cầu.<br>**E2. Mã lớp bị trùng** (bước 3 hoặc 4). Máy chủ trả lỗi xung đột kể cả khi mã bị trùng lúc ghi.<br>**E3. Học phần không tồn tại, đề cương không đúng học phần/chưa xác nhận hoặc học kỳ đã đóng** (bước 3). Máy chủ từ chối tạo lớp.<br>**E4. Giảng viên không tồn tại, không hoạt động hoặc thiếu vai trò** (bước 4). Máy chủ từ chối ghi lớp. |
| Open Issues | Quyền mở lớp dựa trên khoa của học phần. Việc kiểm tra giảng viên dùng trạng thái tài khoản và vai trò, không yêu cầu tất cả giảng viên phải cùng khoa với học phần. |

**AC-LHP02-1.** Mở lớp với đề cương đã xác nhận và kỳ đang mở thành công. Dùng đề cương của học phần khác hoặc kỳ đã đóng bị từ chối trước lúc lưu.

Sequence và mã nguồn

- [createSection()](../sequence-day-du/09-lop-hoc-phan/UC_LHP02-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP02-day-du.svg) · [`section-modal.component.ts`](../../LMS-UI/src/app/mng/sections/section-modal/section-modal.component.ts#L191) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L89) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L102)

[Kiểm tra điều kiện mở lớp](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SectionServiceImpl.java)

[Tra cứu học phần](05-hoc-phan.md) · [Tra cứu đề cương](06-de-cuong.md) · [Chọn năm học và học kỳ](07-hoc-ky.md)

## UC_LHP03 – Cập nhật lớp học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_LHP03 |
| Name | Cập nhật lớp học phần |
| Goal | Thay danh sách giảng viên phụ trách của một lớp đã mở. |
| Actors | Quản trị viên. Trưởng khoa, Phó khoa quản lý lớp của học phần thuộc khoa mình. |
| Pre-conditions | Lớp tồn tại. Người dùng có quyền quản lý lớp. Danh sách mới phải có ít nhất một tài khoản đang hoạt động với vai trò giảng viên. |
| Post-conditions | Danh sách giảng viên được thay bằng danh sách hợp lệ đã loại trùng; thông tin học phần, đề cương và học kỳ của lớp giữ nguyên. Hệ thống ghi nhật ký cập nhật. |
| Main Flow | 1. Người dùng mở chi tiết lớp và chọn sửa giảng viên. Giao diện điền danh sách đã phân công và dùng danh mục tài khoản giảng viên để hiện lựa chọn.<br>2. Hệ thống cung cấp danh sách giảng viên đang hoạt động, sắp theo họ tên rồi tên đăng nhập. Người dùng sửa lựa chọn và bấm lưu.<br>3. Máy chủ xác minh quyền quản lý, lấy lớp và kiểm tra toàn bộ danh sách mới. Hệ thống loại trùng định danh và từ chối nếu có tài khoản không tồn tại, đã khóa hoặc thiếu vai trò.<br>4. Hệ thống thay danh sách, lưu và ghi nhật ký. Máy chủ bổ sung thông tin học kỳ, học phần, đề cương và tên giảng viên vào dữ liệu trả về.<br>5. Giao diện cập nhật chi tiết lớp bằng phản hồi mới, báo thành công và đóng biểu mẫu. |
| Alternative Flows | **AF1. Nhà quản lý tra cứu giảng viên theo mã khoa** (rẽ nhánh từ bước 2).<br>1. Khi yêu cầu đọc có định danh khoa, hệ thống lọc giảng viên theo khoa đó trước khi trả danh sách. Quay lại bước 2 của Main Flow tại phần chọn giảng viên.<br>**AF2. Danh mục giảng viên không khả dụng** (rẽ nhánh từ bước 2).<br>1. Giao diện cho nhập định danh thủ công; máy chủ vẫn kiểm tra từng tài khoản. Quay lại bước 3 của Main Flow. |
| Exception | **E1. Thiếu quyền hoặc lớp không tồn tại** (bước 3). Máy chủ từ chối yêu cầu.<br>**E2. Danh sách rỗng hoặc định danh không hợp lệ** (bước 2 hoặc 3). Hệ thống báo lỗi dữ liệu.<br>**E3. Tài khoản không đủ điều kiện** (bước 3). Hệ thống từ chối lưu tất cả lựa chọn mới.<br>**E4. Lỗi khi lưu** (bước 4). Giao diện giữ biểu mẫu và thông báo lỗi. |
| Open Issues | Màn hình danh sách và chi tiết tải danh mục giảng viên mà không truyền khoa. Bộ lọc khoa là tùy chọn của điểm đọc danh mục; phạm vi sửa lớp được kiểm tra theo khoa học phần. |

**AC-LHP03-1.** Gửi danh sách hợp lệ có cùng một giảng viên hai lần chỉ lưu giảng viên đó một lần. Thay đổi không được phép sửa học phần, đề cương hoặc kỳ của lớp.

Sequence và mã nguồn

- [getLecturers() · nạp danh sách giảng viên](../sequence-day-du/09-lop-hoc-phan/UC_LHP03-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP03-day-du.svg) · [ListSectionsComponent](../../LMS-UI/src/app/mng/sections/list-sections/list-sections.component.ts#L191) → [SectionService](../../LMS-UI/src/app/core/services/course/section.service.ts#L78) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L66)
- [updateLecturers()](../sequence-day-du/09-lop-hoc-phan/UC_LHP03-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP03-day-du.svg) · [`section-modal.component.ts`](../../LMS-UI/src/app/mng/sections/section-modal/section-modal.component.ts#L190) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L94) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L109)

[Ánh xạ dữ liệu lớp và giảng viên](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/mapper/impl/SectionMapperImpl.java)

## UC_LHP04 – Đổi trạng thái lớp học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_LHP04 |
| Name | Đổi trạng thái lớp học phần |
| Goal | Mở, đóng hoặc khóa sổ điểm của một lớp, đồng thời quản lý việc chuyển ra khỏi trạng thái đã khóa. |
| Actors | Quản trị viên. Trưởng khoa, Phó khoa quản lý lớp theo khoa. Giảng viên có vai trò giảng viên và được phân công trên lớp được đổi trạng thái khi lớp chưa khóa, trong phạm vi quyền ghi. |
| Pre-conditions | Người dùng có quyền quản lý hoặc quyền ghi trên lớp. Đã chọn một trạng thái đích hợp lệ. Khi chuyển lớp ra khỏi trạng thái khóa sổ điểm, người dùng phải có quyền quản lý lớp và lý do giải trình. |
| Post-conditions | Khi trạng thái thay đổi, máy chủ lưu trạng thái đích và ghi nhật ký với giá trị trước, sau và lý do nếu có. Giao diện cập nhật chi tiết lớp. |
| Main Flow | 1. Người dùng mở hộp thoại trạng thái trên chi tiết lớp, chọn đang mở, đã đóng hoặc khóa sổ điểm rồi gửi yêu cầu.<br>2. Máy chủ kiểm tra quyền quản lý hoặc ghi. Sau khi tiếp nhận, máy chủ xác định riêng quyền chuyển ra khỏi trạng thái khóa, đọc lớp và so sánh với trạng thái hiện tại.<br>3. Nếu lớp đang khóa và trạng thái đích khác trạng thái hiện tại, máy chủ kiểm tra quyền quản lý lớp và lý do giải trình không được để trống.<br>4. Hệ thống lưu trạng thái, ghi nhật ký và trả thông tin lớp kèm dữ liệu tham chiếu.<br>5. Giao diện đóng hộp thoại và cập nhật trạng thái lớp. Quyền ghi danh và sửa điểm tiếp theo được xét theo quy tắc của từng thao tác. |
| Alternative Flows | **AF1. Trạng thái đích đã trùng trạng thái hiện tại** (rẽ nhánh từ bước 2).<br>1. Máy chủ trả dữ liệu lớp hiện tại mà không gọi lưu, không tạo nhật ký đổi trạng thái. Quay lại bước 5 của Main Flow.<br>**AF2. Chuyển lớp đã khóa sang đang mở hoặc đã đóng** (rẽ nhánh từ bước 3).<br>1. Quản trị viên hoặc lãnh đạo khoa có quyền quản lý nhập lý do giải trình.<br>2. Hệ thống kiểm tra và tiếp tục lưu. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Thiếu quyền, dữ liệu trạng thái sai hoặc không tìm thấy lớp** (bước 2). Máy chủ từ chối yêu cầu.<br>**E2. Giảng viên yêu cầu mở lại lớp đã khóa** (bước 3). Hệ thống từ chối chuyển trạng thái và báo cần liên hệ người quản lý.<br>**E3. Thiếu lý do giải trình khi rời trạng thái khóa** (bước 3). Giao diện hoặc máy chủ trả lỗi; không lưu thay đổi.<br>**E4. Lỗi ghi** (bước 4). Giao diện giữ hộp thoại và hiển thị thông báo lỗi. |
| Open Issues | Lớp đã đóng hoặc đã khóa không cho sửa ghi danh theo quy tắc của phân hệ Ghi danh. Khóa sổ điểm còn ngăn nhập hoặc sửa điểm của lớp. Thao tác đổi trạng thái ở đây không tự đổi trạng thái học kỳ. |

**AC-LHP04-1.** Giảng viên đang phụ trách có thể khóa lớp chưa khóa nhưng không mở lại được sau đó. Người quản lý gửi lý do hợp lệ có thể chuyển ra khỏi trạng thái khóa.

Sequence và mã nguồn

- [updateStatus()](../sequence-day-du/09-lop-hoc-phan/UC_LHP04-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP04-day-du.svg) · [`detail-section.component.ts`](../../LMS-UI/src/app/mng/sections/detail-section/detail-section.component.ts#L378) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L98) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L125)

[Kiểm tra quyền và yêu cầu mở lại lớp](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L125) · [Cập nhật trạng thái](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SectionServiceImpl.java)

## UC_LHP05 – Nhập lớp học phần

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_LHP05 |
| Name | Nhập lớp học phần |
| Goal | Mở nhiều lớp học phần từ CSV hoặc Excel và nhận kết quả theo từng dòng để sửa dữ liệu lỗi. |
| Actors | Quản trị viên toàn trường. Trưởng khoa, Phó khoa nhập lớp cho học phần thuộc khoa mình. |
| Pre-conditions | Người dùng có quyền nhập. Tệp có dòng tiêu đề và ít nhất một dòng dữ liệu, gồm mã lớp, mã học phần, phiên bản đề cương, mã học kỳ và danh sách tên đăng nhập giảng viên. |
| Post-conditions | Mỗi dòng hợp lệ tạo một lớp đang mở với số ghi danh bằng không. Kết quả trả số dòng, số thành công, số lỗi và tối đa 100 lỗi chi tiết. Hệ thống ghi một nhật ký tổng hợp cho lô đã xử lý. |
| Main Flow | 1. Người dùng mở chức năng nhập lớp, chọn tệp CSV hoặc Excel theo mẫu và xác nhận nhập.<br>2. Máy chủ kiểm tra vai trò, đọc dữ liệu và kiểm tra đủ năm cột. Tệp Excel được chuyển sang CSV trước khi phân tích.<br>3. Từng dòng được kiểm tra mã lớp và trùng lặp. Máy chủ tra học phần theo mã và kiểm tra quyền mở lớp trên học phần của dòng đó.<br>4. Hệ thống tra đề cương đã xác nhận theo học phần và phiên bản, tra học kỳ theo mã và chỉ chấp nhận kỳ đang mở.<br>5. Hệ thống tách tên đăng nhập giảng viên bằng dấu chấm phẩy hoặc dấu gạch dọc, chuẩn hóa tên, dò tài khoản đang hoạt động có vai trò giảng viên và loại trùng. Dòng hợp lệ được lưu với ít nhất một giảng viên.<br>6. Máy chủ tổng hợp kết quả và ghi nhật ký. Giao diện hiện kết quả từng dòng và tải lại danh sách nếu có lớp được tạo. |
| Alternative Flows | **AF1. Tải mẫu nhập lớp** (rẽ nhánh từ bước 1).<br>1. Người dùng chọn mẫu CSV hoặc Excel. Hệ thống trả mẫu có năm cột để chuẩn bị dữ liệu.<br>2. Quay lại bước 1 của Main Flow.<br>**AF2. Có dòng không đạt** (rẽ nhánh từ bước 3–5).<br>1. Hệ thống ghi số dòng, mã lớp và lý do lỗi rồi tiếp tục xử lý các dòng còn lại.<br>2. Kết quả cuối phản ánh cả số thành công lẫn số lỗi. Quay lại bước 6 của Main Flow.<br>**AF3. Không tạo được lớp nào trong lô đã xử lý** (rẽ nhánh từ bước 6).<br>1. Giao diện cảnh báo và giữ kết quả lỗi để người dùng sửa tệp. Kết thúc use case. |
| Exception | **E1. Không có quyền hoặc tệp trống, không đọc được, thiếu cột bắt buộc** (bước 2). Máy chủ từ chối cả yêu cầu.<br>**E2. Mã lớp thiếu/trùng, học phần không tồn tại hoặc ngoài khoa quản lý** (bước 3). Hệ thống ghi lỗi theo dòng.<br>**E3. Thiếu hoặc sai đề cương, học kỳ không tồn tại hoặc chưa mở** (bước 4). Hệ thống ghi lỗi theo dòng.<br>**E4. Danh sách giảng viên sai hoặc trùng mã khi ghi lớp** (bước 5). Hệ thống ghi lỗi dòng. Với lỗi ghi ngoài xung đột mã, yêu cầu có thể dừng sau khi đã lưu một số dòng. |
| Open Issues | Dữ liệu nhập được lưu theo từng dòng. Các kiểm tra và kết quả lỗi theo dòng không bảo đảm hoàn tác những lớp đã lưu nếu phát sinh lỗi ghi khác giữa lô. |

**AC-LHP05-1.** Tệp chứa một lớp hợp lệ và một lớp ngoài khoa của người nhập trả một thành công và một lỗi, chỉ lớp hợp lệ xuất hiện trong danh mục.

Sequence và mã nguồn

- [downloadImportTemplate()](../sequence-day-du/09-lop-hoc-phan/UC_LHP05-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP05-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L125) → [`list-sections.component.ts`](../../LMS-UI/src/app/mng/sections/list-sections/list-sections.component.ts#L153) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L102) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L147)
- [importSections()](../sequence-day-du/09-lop-hoc-phan/UC_LHP05-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP05-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L134) → [`list-sections.component.ts`](../../LMS-UI/src/app/mng/sections/list-sections/list-sections.component.ts#L154) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L110) → [`SectionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionController.java#L156)

[Kiểm tra và lưu từng dòng](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/SectionImportHelper.java)

## UC_LHP06 – Xem độ bám sát chuẩn đầu ra

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_LHP06 |
| Name | Xem độ bám sát chuẩn đầu ra |
| Goal | Đối chiếu chuẩn đầu ra học phần trong đề cương với ma trận của các bài đánh giá của lớp, để xem phân bố điểm tối đa, trọng số, mức Bloom, PI/PLO liên quan và các chương chưa bao phủ. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên có quyền đọc lớp tương ứng. |
| Pre-conditions | Đã chọn lớp học phần còn tồn tại và được phép đọc. Dữ liệu báo cáo lấy từ đề cương và các bài đánh giá đã lưu trên lớp. |
| Post-conditions | Giao diện hiển thị tổng quan và từng CLO cùng các cảnh báo phát hiện được. Luồng đọc không thay đổi đề cương, ma trận hoặc điểm. |
| Main Flow | 1. Người dùng mở báo cáo độ bám sát hoặc chọn một lớp khác trong bộ chọn lớp.<br>2. Máy chủ xác minh quyền đọc lớp, tải CLO của đề cương, các bài đánh giá của lớp và các liên kết CLO–PI của đề cương. Từ những liên kết đó, hệ thống lấy mã PI và PLO cha nếu tìm được.<br>3. Với mỗi CLO, hệ thống đếm ánh xạ câu hỏi có điểm tối đa, cộng điểm tối đa tương ứng và cộng tỷ lệ đóng góp của những bài có sử dụng CLO. Hệ thống thống kê số câu và điểm tối đa theo mức Bloom, đồng thời lấy mức Bloom câu hỏi cao nhất đã khai báo.<br>4. Hệ thống cảnh báo CLO chưa được đánh giá. Với CLO đã được đánh giá, hệ thống cảnh báo khi tổng đóng góp khác 100% ngoài sai số, khi thiếu mức Bloom để so sánh hoặc khi Bloom cao nhất của câu hỏi thấp hơn mức yêu cầu của CLO.<br>5. Hệ thống tìm chương đã gắn CLO mà chưa được bài đánh giá nào của lớp tham chiếu, hiển thị những chương này ở tổng quan và chỉ gắn cảnh báo chương cho CLO liên quan.<br>6. Giao diện hiển thị điểm tối đa, phần trăm trên tổng điểm tối đa nếu tổng lớn hơn không, các bài liên quan, Bloom và danh sách cảnh báo. |
| Alternative Flows | **AF1. Chỉ xem CLO có cảnh báo** (rẽ nhánh từ bước 6).<br>1. Người dùng bật bộ lọc cảnh báo. Giao diện lọc trên kết quả đã tải. Kết thúc use case.<br>**AF2. Đề cương chưa có CLO/chương hoặc không có điểm tối đa** (rẽ nhánh từ bước 3 hoặc 5).<br>1. Nếu chưa có CLO/chương liên quan, hệ thống không tạo cảnh báo chương. Nếu tổng điểm tối đa bằng không, hệ thống để trống tỷ lệ điểm.<br>2. Quay lại bước 6 của Main Flow. |
| Exception | **E1. Không có quyền đọc hoặc không tìm thấy lớp** (bước 2). Hệ thống từ chối yêu cầu.<br>**E2. Không tải được báo cáo** (bước 2–5). Giao diện báo lỗi, cho phép thử lại. |
| Open Issues | Báo cáo dùng điểm tối đa trong ma trận và mức Bloom để đối chiếu thiết kế đánh giá. Các liên kết PI/PLO được lấy theo đề cương, không lọc riêng theo phiên bản CTĐT trên điểm đọc này. |

**AC-LHP06-1.** Nếu một chương đã gắn hai CLO nhưng chưa có bài đánh giá nào tham chiếu, chương được báo chưa bao phủ và chỉ hai CLO liên quan nhận cảnh báo chương.

Sequence và mã nguồn

- [getAssessmentAlignment()](../sequence-day-du/09-lop-hoc-phan/UC_LHP06-day-du.puml) · [SVG](../xem-truoc/09-lop-hoc-phan/UC_LHP06-day-du.svg) · [`assessment-alignment.component.ts`](../../LMS-UI/src/app/mng/sections/assessment-alignment/assessment-alignment.component.ts#L184) → [`section.service.ts`](../../LMS-UI/src/app/core/services/course/section.service.ts#L126) → [`SectionAlignmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/SectionAlignmentController.java#L34)

[Tổng hợp độ bám sát](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/AssessmentAlignmentServiceImpl.java)
