# Quản lý ghi danh

[Use Case phân hệ](../usecase/10-ghi-danh.puml) · [Xem sơ đồ](../xem-truoc/10-ghi-danh.svg)

Sau khi thay đổi ghi danh, hệ thống kiểm tra từng phiên bản chương trình của sinh viên còn học trong lớp. Nếu đề cương của lớp chưa có liên kết CLO–PI nào với phiên bản đó, hệ thống thông báo cho Quản trị viên và lãnh đạo khoa quản lý chương trình đang có tài khoản hoạt động. Thiếu liên kết không ngăn ghi danh. Giảng viên có thể thực hiện ghi danh theo quyền nhưng không nhận cảnh báo chỉ vì phụ trách lớp. Xem [quy tắc tạo, cập nhật và đóng thông báo](16-thong-bao.md) và [luồng đối chiếu](../sequence-day-du/16-thong-bao/doi-chieu-theo-lop.puml).

## UC_GD01 – Xem ghi danh

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_GD01 |
| Name | Xem ghi danh |
| Goal | Xem danh sách sinh viên đang hoặc từng ghi danh vào một lớp, hoặc lấy danh sách sinh viên đã loại trùng theo nhiều lớp trong phạm vi được đọc. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa theo khoa quản lý học phần. Giảng viên theo lớp phụ trách. |
| Pre-conditions | Người dùng đã đăng nhập. Đã chọn lớp có quyền đọc. Khi xem theo nhiều lớp, danh sách lớp phải có ít nhất một lớp và tối đa 100 lớp khác nhau. |
| Post-conditions | Danh sách của một lớp trả danh sách theo trang cùng tổng số đang ghi danh và đã rút của cả lớp. Danh sách nhiều lớp trả mỗi sinh viên một lần kèm các lớp liên quan. Thao tác chỉ đọc. |
| Main Flow | 1. Người dùng mở chi tiết lớp. Giao diện tải ghi danh và cho lọc theo trạng thái hoặc tìm theo một phần mã, họ tên sinh viên.<br>2. Máy chủ kiểm tra quyền đọc lớp, kiểm tra phân trang và lấy các ghi danh tương ứng với trạng thái được gửi.<br>3. Hệ thống đọc theo lô các hồ sơ sinh viên liên quan, áp từ khóa không phân biệt hoa thường, rồi sắp theo mã sinh viên tăng dần và lấy nội dung trang.<br>4. Hệ thống đếm riêng số đang ghi danh và đã rút trên toàn lớp. Hai số này phản ánh toàn lớp, còn tổng số dòng phân trang phản ánh kết quả khớp bộ lọc.<br>5. Giao diện hiển thị mã sinh viên, họ tên, khóa, trạng thái, thời điểm ghi danh và các số đếm tương ứng. |
| Alternative Flows | **AF1. Đọc ghi danh của nhiều lớp** (rẽ nhánh từ bước 1).<br>1. Thành phần gọi gửi danh sách lớp, trạng thái, từ khóa và phân trang nếu có. Máy chủ kiểm tra và loại trùng định danh lớp.<br>2. Máy chủ kiểm tra quyền đọc trên từng lớp trước khi truy vấn ghi danh.<br>3. Hệ thống gom theo sinh viên, giữ các định danh lớp tương ứng, lọc theo mã hoặc tên, sắp theo mã sinh viên rồi phân trang. Kết thúc use case.<br>**AF2. Không có kết quả phù hợp** (rẽ nhánh từ bước 3 hoặc AF1, bước 3).<br>1. Hệ thống trả trang rỗng. Khi xem một lớp, số đếm toàn lớp vẫn được trả. Quay lại bước 5 của Main Flow đối với màn hình chi tiết. |
| Exception | **E1. Không có quyền đọc** (bước 2 hoặc AF1, bước 2). Máy chủ từ chối yêu cầu. Với nhiều lớp, chỉ một lớp ngoài quyền cũng làm cả yêu cầu bị từ chối.<br>**E2. Phân trang, định danh hoặc tập lớp sai** (bước 2 hoặc AF1, bước 1). Hệ thống trả lỗi đối với định danh không hợp lệ, trang âm, kích thước ngoài 1–100, hoặc danh sách nhiều lớp rỗng/vượt giới hạn.<br>**E3. Lớp không tồn tại hoặc lỗi tải** (bước 2–4). Giao diện hiển thị lỗi tải dữ liệu. |
| Open Issues | Bộ chọn sinh viên cho giảng viên trong trang Phân tích chỉ gửi trạng thái đang ghi danh và tối đa 100 lớp đã xác định. Quyền đọc lịch sử cũng có thể áp dụng cho tài khoản còn trong danh sách phân công và còn vai trò hệ thống. |

**AC-GD01-1.** Tìm theo một mã sinh viên chỉ ảnh hưởng tổng kết quả theo bộ lọc. Số đang ghi danh và đã rút toàn lớp giữ theo dữ liệu đầy đủ. Gửi danh sách có một lớp ngoài quyền bị từ chối toàn bộ.

Sequence và mã nguồn

- [getEnrollments()](../sequence-day-du/10-ghi-danh/UC_GD01-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD01-day-du.svg) · [`detail-section.component.ts`](../../LMS-UI/src/app/mng/sections/detail-section/detail-section.component.ts#L275) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L27) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L53)
- [getEnrollmentsBySections()](../sequence-day-du/10-ghi-danh/UC_GD01-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD01-day-du.svg) · [`analytics-page.component.ts`](../../LMS-UI/src/app/mng/analytics/analytics-page.component.ts#L705) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L56) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L69)

[Tra cứu ghi danh](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/EnrollmentServiceImpl.java) · [Ánh xạ hồ sơ và ghi danh](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/mapper/impl/EnrollmentMapperImpl.java)

## UC_GD02 – Đổi trạng thái ghi danh

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_GD02 |
| Name | Đổi trạng thái ghi danh |
| Goal | Rút một sinh viên khỏi lớp hoặc ghi danh lại trên bản ghi hiện có, đồng thời đồng bộ sĩ số. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa theo khoa chủ quản học phần. Giảng viên có vai trò giảng viên và phụ trách lớp. |
| Pre-conditions | Có bản ghi ghi danh và người thực hiện có quyền ghi trên lớp. Khi trạng thái đổi thực sự, lớp và học kỳ phải đang mở. Sinh viên có hồ sơ hiện hữu phải đang học để được ghi danh lại. |
| Post-conditions | Trạng thái mới được lưu trên bản ghi hiện có, sĩ số được đếm lại theo số đang ghi danh và hệ thống ghi nhật ký trạng thái trước/sau. Khi ghi danh lại, thời điểm ghi danh phản ánh lần hiện tại. |
| Main Flow | 1. Trong chi tiết lớp, người dùng chọn rút sinh viên đang ghi danh hoặc ghi danh lại sinh viên đã rút.<br>2. Máy chủ kiểm tra quyền ghi trên lớp của bản ghi, rồi lấy ghi danh, lớp và thông tin sinh viên.<br>3. Hệ thống so sánh trạng thái hiện tại với trạng thái đích. Nếu thay đổi, máy chủ kiểm tra lớp và học kỳ đều đang mở. Khi ghi danh lại, máy chủ kiểm tra trạng thái đang học nếu còn hồ sơ sinh viên.<br>4. Hệ thống cập nhật trạng thái, đổi thời điểm ghi danh khi ghi danh lại, lưu bản ghi, đếm lại số đang ghi danh và lưu sĩ số lớp trong cùng giao dịch. Hệ thống đối chiếu liên kết CLO–PI của lớp sau thay đổi và cập nhật thông báo cho từng người nhận. Nhật ký ghi trạng thái trước và sau.<br>5. Giao diện báo kết quả rồi tải lại danh sách ghi danh và chi tiết lớp để dùng số liệu mới từ máy chủ. |
| Alternative Flows | **AF1. Trạng thái đích đã trùng hiện tại** (rẽ nhánh từ bước 3).<br>1. Máy chủ trả dữ liệu hiện tại ngay khi so sánh ra cùng trạng thái. Không ghi lại bản ghi, không tính lại sĩ số, không đối chiếu thông báo và không ghi nhật ký. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Không có quyền, dữ liệu yêu cầu sai hoặc ghi danh không tồn tại** (bước 2). Máy chủ từ chối yêu cầu.<br>**E2. Lớp hoặc học kỳ không còn mở, hoặc không tìm thấy học kỳ của lớp** (bước 3). Máy chủ chặn thay đổi.<br>**E3. Sinh viên không ở trạng thái đang học khi ghi danh lại** (bước 3). Máy chủ từ chối. Điều kiện này không áp dụng cho thao tác rút khỏi lớp.<br>**E4. Lỗi ghi** (bước 4). Giao dịch không hoàn tất và giao diện báo lỗi. |
| Open Issues | Nhánh trả lại cùng trạng thái chạy trước kiểm tra khóa lớp và học kỳ. Khi bản ghi ghi danh cũ mất tham chiếu hồ sơ sinh viên, bước kiểm tra trạng thái sinh viên chỉ chạy nếu hồ sơ còn tìm được. |

**AC-GD02-1.** Rút một sinh viên làm giảm số đang ghi danh sau khi đếm lại. Ghi danh lại khi học kỳ đã đóng bị từ chối và bản ghi giữ nguyên.

**AC-GD02-2.** Khi sinh viên cuối cùng của một phiên bản rút, cảnh báo tương ứng được đóng. Nếu sinh viên ghi danh lại khi vẫn chưa có liên kết, hệ thống tạo cảnh báo mới.

Sequence và mã nguồn

- [updateStatus()](../sequence-day-du/10-ghi-danh/UC_GD02-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD02-day-du.svg) · [`detail-section.component.ts`](../../LMS-UI/src/app/mng/sections/detail-section/detail-section.component.ts#L332) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L97) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L110)

[Xử lý trạng thái và sĩ số](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/EnrollmentServiceImpl.java) · [Kiểm tra quyền từ ghi danh đến lớp](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/TeachingScopeChecker.java)

[Sequence đọc chi tiết lớp và trạng thái học kỳ](../sequence-day-du/09-lop-hoc-phan/UC_LHP01-day-du.puml)

## UC_GD03 – Nhập ghi danh một lớp

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_GD03 |
| Name | Nhập ghi danh một lớp |
| Goal | Ghi danh đồng thời nhóm sinh viên đã có hồ sơ vào một lớp từ CSV hoặc Excel. Người dùng có thể sửa tệp theo lỗi của từng dòng trước khi gửi lại. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa theo khoa quản lý học phần. Giảng viên phụ trách có quyền ghi trên lớp. |
| Pre-conditions | Đã chọn lớp tồn tại. Khi ghi, lớp và học kỳ đều phải đang mở. Tệp có cột mã sinh viên và từ 1 đến 5.000 dòng dữ liệu không rỗng. Khóa là cột tùy chọn. |
| Post-conditions | Nếu tất cả dòng hợp lệ, hệ thống tạo ghi danh mới cho cả lô, đếm lại sĩ số, ghi nhật ký và trả số dòng đã dùng hồ sơ có sẵn. Nếu có lỗi kiểm tra dòng, không ghi bất kỳ dòng nào. |
| Main Flow | 1. Người dùng mở trang nhập của lớp, chọn CSV hoặc Excel, kiểm tra tệp đã chọn và bấm ghi danh.<br>2. Máy chủ xác minh quyền ghi lớp. Với Excel, máy chủ chuyển nội dung sang CSV. Hệ thống kiểm tra lớp và học kỳ đang mở trước khi kiểm tra danh sách sinh viên.<br>3. Hệ thống đọc tiêu đề và dòng dữ liệu, giữ mã sinh viên và khóa, thống kê cột ngoài mẫu bị bỏ qua. CSV đọc theo UTF-8, có thể dùng dấu phẩy hoặc chấm phẩy theo tiêu đề.<br>4. Máy chủ tra theo lô các hồ sơ sinh viên theo mã và ghi danh đã có trong lớp. Với từng dòng, hệ thống kiểm tra cú pháp mã, độ dài khóa, trùng trong tệp, hồ sơ đang học và việc sinh viên đã có bản ghi ghi danh.<br>5. Nếu tất cả hợp lệ, hệ thống tạo các bản ghi đang ghi danh, lưu cùng lô trong một giao dịch, đếm lại sĩ số, đối chiếu liên kết CLO–PI theo phiên bản chương trình của sinh viên, cập nhật thông báo rồi ghi nhật ký.<br>6. Giao diện hiển thị số dòng, số sinh viên có sẵn được dùng lại, sĩ số sau nhập và các cột bỏ qua. |
| Alternative Flows | **AF1. Tải mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng tải mẫu CSV hoặc Excel. Nếu yêu cầu mẫu CSV thất bại, giao diện có bản mẫu CSV cục bộ.<br>2. Người dùng điền dữ liệu. Quay lại bước 1 của Main Flow.<br>**AF2. Sửa tệp có lỗi** (rẽ nhánh từ bước 4).<br>1. Giao diện hiện mã, dòng và thông báo lỗi. Người dùng có thể tải tệp lỗi chứa các mục đang hiển thị.<br>2. Sửa tệp rồi chọn lại. Quay lại bước 1 của Main Flow. |
| Exception | **E1. Thiếu quyền ghi hoặc lớp/học kỳ không đáp ứng điều kiện** (bước 2). Máy chủ từ chối trước khi lưu.<br>**E2. Tệp rỗng, thiếu cột mã, lặp cột được hỗ trợ, quá giới hạn hoặc Excel không đọc được** (bước 2 hoặc 3). Hệ thống báo lỗi tệp.<br>**E3. Lỗi nghiệp vụ theo dòng** (bước 4). Mã sai hoặc lặp, khóa quá dài, sinh viên không tồn tại hoặc không đang học, đã ghi danh hoặc từng rút khỏi lớp đều bị báo lỗi. Máy chủ trả tổng lỗi cùng tối đa 100 chi tiết; toàn bộ lô không được lưu.<br>**E4. Lỗi ghi dữ liệu** (bước 5). Giao dịch không hoàn tất; giao diện báo lỗi chung. |
| Open Issues | Cột khóa chỉ được kiểm tra độ dài, không dùng để đối chiếu hoặc sửa hồ sơ. Lô không tạo hồ sơ sinh viên mới. Sinh viên đã rút cần dùng thao tác ghi danh lại của UC_GD02. |

**AC-GD03-1.** Một tệp có một dòng hợp lệ và một dòng đã rút khỏi lớp bị từ chối toàn bộ; số ghi danh của lớp không đổi.

**AC-GD03-2.** Hai sinh viên cùng phiên bản chưa liên kết tạo một thông báo cho mỗi người nhận hợp lệ với số lượng hai. Khi nhập bị từ chối, không tạo thông báo.

Sequence và mã nguồn

- [downloadSectionImportTemplate()](../sequence-day-du/10-ghi-danh/UC_GD03-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD03-day-du.svg) · [`roster-import.component.ts`](../../LMS-UI/src/app/mng/sections/roster-import/roster-import.component.ts#L171) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L104) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L133)
- [importEnrollments()](../sequence-day-du/10-ghi-danh/UC_GD03-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD03-day-du.svg) · [`roster-import.component.ts`](../../LMS-UI/src/app/mng/sections/roster-import/roster-import.component.ts#L146) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L88) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L86)

[Đọc CSV danh sách một lớp](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/util/EnrollmentCsvParser.java) · [Kiểm tra và ghi dữ liệu](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/EnrollmentImportHelper.java)

[Sequence đọc chi tiết lớp và trạng thái học kỳ](../sequence-day-du/09-lop-hoc-phan/UC_LHP01-day-du.puml)

## UC_GD04 – Nhập ghi danh nhiều lớp

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_GD04 |
| Name | Nhập ghi danh nhiều lớp |
| Goal | Ghi danh sinh viên vào nhiều lớp trong một tệp, kiểm tra quyền và điều kiện của từng lớp rồi trả kết quả theo dòng. |
| Actors | Quản trị viên toàn trường. Trưởng khoa và Phó khoa theo khoa quản lý học phần. Giảng viên có vai trò giảng viên theo lớp được phân công. |
| Pre-conditions | Người dùng có một trong các vai trò được phép nhập. Tệp CSV hoặc Excel có cột mã lớp và mã sinh viên. Mỗi dòng cần trỏ đến lớp và học kỳ đang mở, sinh viên có hồ sơ đang học và lớp thuộc phạm vi được ghi. |
| Post-conditions | Mỗi dòng hợp lệ tạo một ghi danh mới. Sau khi xử lý các dòng, hệ thống đếm lại sĩ số của từng lớp có ghi danh thành công, trả số dòng/số thành công/số lỗi và ghi một nhật ký tổng hợp. |
| Main Flow | 1. Người dùng mở chức năng nhập nhiều lớp ở trang Lớp học phần, chọn tệp CSV hoặc Excel và gửi nhập.<br>2. Máy chủ kiểm tra vai trò, đọc tệp và kiểm tra tiêu đề. Từng dòng yêu cầu mã lớp và mã sinh viên; khóa nếu có chỉ kiểm tra độ dài tối đa 50 ký tự.<br>3. Với từng dòng, hệ thống tìm lớp theo mã, kiểm tra quyền ghi hoặc quyền quản lý học phần của lớp, rồi kiểm tra lớp và học kỳ đều đang mở.<br>4. Hệ thống tìm sinh viên theo mã, kiểm tra đang học và loại cặp lớp–sinh viên lặp trong tệp. Hệ thống lưu từng ghi danh mới hợp lệ.<br>5. Hệ thống đếm lại sĩ số cho từng lớp có lượt lưu thành công, sau đó đối chiếu và cập nhật thông báo thiếu liên kết CLO–PI một lần cho mỗi lớp này. Hệ thống dựng kết quả với tối đa 100 lỗi chi tiết và ghi nhật ký.<br>6. Giao diện hiện kết quả. Khi có ít nhất một dòng thành công, giao diện tải lại danh sách lớp. |
| Alternative Flows | **AF1. Tải mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng tải CSV hoặc Excel có mã lớp, mã sinh viên và khóa; điền dữ liệu rồi quay lại bước 1 của Main Flow.<br>**AF2. Có dòng không đạt** (rẽ nhánh từ bước 2–4).<br>1. Hệ thống bổ sung lỗi theo số dòng và tiếp tục xử lý các dòng khác. Quay lại bước 5 của Main Flow sau khi đọc hết tệp.<br>**AF3. Tất cả dòng đều lỗi** (rẽ nhánh từ bước 6).<br>1. Giao diện cảnh báo không có lượt ghi danh thành công và giữ kết quả để đối chiếu. Kết thúc use case. |
| Exception | **E1. Tệp không đọc được, thiếu tiêu đề hoặc thiếu cột bắt buộc** (bước 2). Máy chủ từ chối cả yêu cầu.<br>**E2. Lớp không tồn tại, ngoài quyền hoặc lớp/học kỳ không mở** (bước 3). Dòng tương ứng bị bỏ qua và ghi lỗi.<br>**E3. Sinh viên không tồn tại, không đang học, cặp bị trùng hoặc đã có bản ghi ghi danh của lớp** (bước 4). Hệ thống ghi lỗi theo dòng. Trùng khóa khi lưu không tạo bản ghi thứ hai.<br>**E4. Lỗi ghi ngoài lỗi trùng khóa** (bước 4 hoặc 5). Yêu cầu có thể dừng sau khi một số dòng đã được lưu. |
| Open Issues | Ghi từng dòng không có bảo đảm hoàn tác toàn bộ khi gặp lỗi hệ thống giữa lô. Khóa trong tệp không cập nhật hồ sơ sinh viên; dòng đã từng rút cần thao tác ghi danh lại riêng. |

**AC-GD04-1.** Tệp có một dòng thuộc lớp được phép và một dòng ngoài quyền chỉ tạo lượt ghi danh ở lớp hợp lệ. Sĩ số được đếm lại cho lớp đã ghi thành công.

**AC-GD04-2.** Một lớp có nhiều dòng hợp lệ chỉ được đối chiếu một lần. Lớp chỉ có dòng lỗi không phát sinh cập nhật thông báo.

Sequence và mã nguồn

- [downloadBulkImportTemplate()](../sequence-day-du/10-ghi-danh/UC_GD04-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD04-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L125) → [`list-sections.component.ts`](../../LMS-UI/src/app/mng/sections/list-sections/list-sections.component.ts#L155) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L112) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L148)
- [importEnrollmentsBulk()](../sequence-day-du/10-ghi-danh/UC_GD04-day-du.puml) · [SVG](../xem-truoc/10-ghi-danh/UC_GD04-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L134) → [`list-sections.component.ts`](../../LMS-UI/src/app/mng/sections/list-sections/list-sections.component.ts#L156) → [`enrollment.service.ts`](../../LMS-UI/src/app/core/services/course/enrollment.service.ts#L120) → [`EnrollmentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/EnrollmentController.java#L156)

[Kiểm tra và lưu theo dòng](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/EnrollmentImportHelper.java)
