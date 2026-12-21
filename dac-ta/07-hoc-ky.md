# Quản lý học kỳ

[Use Case phân hệ](../usecase/07-hoc-ky.puml) · [Xem sơ đồ](../xem-truoc/07-hoc-ky.svg)

## UC_HK01 – Xem học kỳ

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HK01 |
| Name | Xem học kỳ |
| Goal | Tra cứu danh mục năm học và học kỳ để xem mã, thứ tự kỳ và trạng thái, hoặc chọn kỳ cho một nghiệp vụ khác. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên đã xác thực. |
| Pre-conditions | Người dùng đã đăng nhập. Màn hình có thể tải danh mục nhóm theo năm hoặc yêu cầu danh sách phân trang tùy điểm sử dụng. |
| Post-conditions | Trả các học kỳ khớp điều kiện và trạng thái hiện tại. Danh mục nhóm chỉ có các năm còn học kỳ phù hợp. Thao tác chỉ đọc. |
| Main Flow | 1. Người dùng mở tab Học kỳ. Giao diện tải các nhóm năm học cùng các kỳ hiện có.<br>2. Người dùng có thể nhập một phần mã học kỳ hoặc năm học, chọn trạng thái đang mở hoặc đã đóng. Giao diện yêu cầu tải lại khi điều kiện thay đổi.<br>3. Hệ thống đọc các học kỳ theo thứ tự sắp xếp giảm dần và lọc theo từ khóa, trạng thái. Từ khóa khớp một phần trong mã hoặc năm học, không phân biệt chữ hoa chữ thường.<br>4. Hệ thống gom các bản ghi còn lại theo năm học. Trong từng nhóm, kỳ được sắp theo số thứ tự tăng dần, rồi theo mã nếu bằng nhau. Bản ghi thiếu năm học bị bỏ khỏi kết quả dạng nhóm.<br>5. Giao diện hiển thị mã, thứ tự kỳ và trạng thái. Người dùng có thể thu gọn hoặc mở từng nhóm trên dữ liệu đã tải. |
| Alternative Flows | **AF1. Đọc danh sách phân trang** (rẽ nhánh từ bước 2).<br>1. Thành phần gọi có thể gửi thêm năm học cần khớp, số trang và kích thước trang. Bộ chọn năm học có đường dự phòng này khi service nhóm không khả dụng.<br>2. Máy chủ lọc danh sách trước khi cắt trang, trả nội dung trang cùng tổng số phần tử sau lọc. Kết thúc use case.<br>**AF2. Đọc một học kỳ theo định danh** (rẽ nhánh từ bước 5).<br>1. Thành phần gọi gửi định danh học kỳ. Máy chủ kiểm tra định danh, lấy đúng bản ghi và trả thông tin. Kết thúc use case.<br>**AF3. Không có bản ghi khớp** (rẽ nhánh từ bước 4).<br>1. Hệ thống trả danh sách rỗng. Giao diện hiển thị trạng thái không có dữ liệu. Kết thúc use case. |
| Exception | **E1. Chưa xác thực** (bước 1 hoặc khi gọi một luồng thay thế). Máy chủ từ chối yêu cầu đọc.<br>**E2. Không tải được dữ liệu** (bước 3 hoặc 4). Tab Học kỳ hiển thị trạng thái lỗi và cho phép tải lại.<br>**E3. Phân trang không hợp lệ** (AF1, bước 1). Máy chủ trả lỗi khi chỉ số trang âm hoặc kích thước trang ngoài khoảng 1–100.<br>**E4. Định danh sai hoặc học kỳ không tồn tại** (AF2, bước 1). Máy chủ từ chối yêu cầu sai định dạng hoặc trả lỗi không tìm thấy. |
| Open Issues | Điểm đọc một học kỳ đã có trong service Angular. Chưa tìm thấy màn hình gọi trực tiếp điểm đọc này. |

**AC-HK01-1.** Với bộ lọc đã đóng và một từ khóa, cả danh sách nhóm và danh sách phân trang chỉ chứa học kỳ khớp hai điều kiện; tổng phân trang tính trên kết quả đã lọc.

Sequence và mã nguồn

- [getTerms()](../sequence-day-du/07-hoc-ky/UC_HK01-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK01-day-du.svg) · [academic-year-term-select.component.ts](../../LMS-UI/src/app/shared/widget/academic-year-term-select/academic-year-term-select.component.ts#L130) → [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L27) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L41)
- [getGroupedTerms()](../sequence-day-du/07-hoc-ky/UC_HK01-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK01-day-du.svg) · [list-courses.component.ts](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L331) → [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L51) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L52)
- [getTermById() · từ TermService](../sequence-day-du/07-hoc-ky/UC_HK01-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK01-day-du.svg) · [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L66) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L60)

## UC_HK02 – Tạo năm học

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HK02 |
| Name | Tạo năm học |
| Goal | Khởi tạo đầy đủ ba học kỳ của một năm học để có thể dùng trong đề cương và lớp học phần. |
| Actors | Quản trị viên. |
| Pre-conditions | Người dùng đã đăng nhập với quyền quản trị. Năm học gồm hai năm bốn chữ số liên tiếp, ngăn cách bằng dấu gạch ngang. Năm hoặc các mã kỳ tương ứng chưa tồn tại. |
| Post-conditions | Ba học kỳ được lưu cùng năm học, có mã kết thúc lần lượt bằng HK1, HK2, HK3 và đều ở trạng thái đang mở. Mỗi kỳ được ghi nhật ký tạo. Danh sách năm học được tải lại. |
| Main Flow | 1. Quản trị viên mở biểu mẫu tạo năm học và nhập năm học, ví dụ năm bắt đầu và năm kết thúc sát nhau.<br>2. Giao diện kiểm tra định dạng và quan hệ giữa hai năm, rồi hiện trước ba mã học kỳ sẽ tạo. Quản trị viên bấm lưu.<br>3. Máy chủ kiểm tra quyền và dữ liệu, trích năm bắt đầu, sinh ba mã và đối chiếu với dữ liệu hiện có để phát hiện trùng năm hoặc trùng mã kỳ.<br>4. Hệ thống tạo ba bản ghi học kỳ với số thứ tự, giá trị sắp xếp và trạng thái mở, rồi lưu cùng lô trong một giao dịch.<br>5. Hệ thống ghi nhật ký cho từng kỳ, sắp ba kỳ theo thứ tự rồi trả nhóm năm học vừa tạo. Giao diện báo kết quả, đóng biểu mẫu và tải lại danh mục. |
| Alternative Flows | Không có. |
| Exception | **E1. Năm học trống, sai định dạng hoặc hai năm không liên tiếp** (bước 2 hoặc 3). Giao diện chỉ ra lỗi, máy chủ kiểm tra lại dữ liệu trước khi lưu.<br>**E2. Thiếu quyền quản trị** (bước 3). Máy chủ từ chối yêu cầu.<br>**E3. Trùng năm học hoặc mã kỳ** (bước 3 hoặc 4). Máy chủ báo xung đột, kể cả khi trùng được phát hiện lúc ghi.<br>**E4. Lưu dữ liệu thất bại** (bước 4 hoặc 5). Yêu cầu không hoàn tất, giao diện giữ biểu mẫu và hiển thị lỗi. |
| Open Issues | Không có. |

**AC-HK02-1.** Với một năm chưa có, tạo thành công trả đúng ba kỳ đang mở và ghi ba mục nhật ký. Gửi lại cùng năm trả lỗi xung đột.

Sequence và mã nguồn

- [createAcademicYear()](../sequence-day-du/07-hoc-ky/UC_HK02-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK02-day-du.svg) · [term-modal.component.ts](../../LMS-UI/src/app/mng/courses/term-modal/term-modal.component.ts#L147) → [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L72) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L71)

[Kiểm tra năm học · TermOrderingUtils.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/util/TermOrderingUtils.java#L30)

## UC_HK03 – Đổi trạng thái học kỳ

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HK03 |
| Name | Đổi trạng thái học kỳ |
| Goal | Đóng một kỳ đang mở hoặc mở lại kỳ đã đóng theo quyết định của Quản trị viên. |
| Actors | Quản trị viên. |
| Pre-conditions | Học kỳ tồn tại. Người dùng có quyền quản trị và biết trạng thái muốn chuyển tới. |
| Post-conditions | Trạng thái học kỳ được cập nhật khi khác trạng thái hiện tại; hệ thống ghi trạng thái trước và sau. Giao diện tải lại danh mục với bộ lọc hiện có. |
| Main Flow | 1. Quản trị viên mở danh mục Học kỳ và chọn kỳ cần thay đổi.<br>2. Nếu kỳ đang mở, Quản trị viên chọn Đóng học kỳ. Nếu kỳ đã đóng, Quản trị viên chọn Mở lại. Giao diện gửi trạng thái đích.<br>3. Máy chủ kiểm tra quyền, định danh, trạng thái đích và đọc bản ghi hiện có.<br>4. Nếu trạng thái thay đổi, hệ thống lưu trạng thái đích, ghi nhật ký kèm lý do nếu yêu cầu có gửi và trả dữ liệu học kỳ.<br>5. Giao diện báo cập nhật thành công và tải lại danh sách theo bộ lọc đang áp dụng. |
| Alternative Flows | **AF1. Trạng thái đích đã trùng với trạng thái hiện tại** (rẽ nhánh từ bước 4).<br>1. Hệ thống trả học kỳ hiện tại và bỏ qua thao tác lưu cùng nhật ký thay đổi.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Thiếu quyền, định danh sai hoặc trạng thái đích không hợp lệ** (bước 3). Hệ thống từ chối yêu cầu.<br>**E2. Học kỳ đã bị xóa** (bước 3). Hệ thống báo không tìm thấy.<br>**E3. Không cập nhật được** (bước 4). Giao diện báo lỗi và giữ dữ liệu đang hiển thị. |
| Open Issues | Giao diện hiện chỉ gửi trạng thái đích. Máy chủ nhận lý do tùy chọn và không kiểm tra tham chiếu đề cương hay lớp học phần khi đóng hoặc mở lại. |

**AC-HK03-1.** Đóng rồi mở lại cùng một học kỳ tạo hai thay đổi có nhật ký. Gửi lại cùng trạng thái hiện tại không tạo thêm nhật ký.

Sequence và mã nguồn

- [updateTermStatus()](../sequence-day-du/07-hoc-ky/UC_HK03-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK03-day-du.svg) · [list-courses.component.ts](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L356) → [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L78) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L81)

## UC_HK04 – Xóa học kỳ

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HK04 |
| Name | Xóa học kỳ |
| Goal | Gỡ một học kỳ khỏi danh mục khi không có đề cương hoặc lớp học phần tham chiếu. |
| Actors | Quản trị viên. |
| Pre-conditions | Người dùng có quyền quản trị. Học kỳ đã được chọn và còn tồn tại. |
| Post-conditions | Học kỳ đã chọn bị xóa, có nhật ký ghi dữ liệu trước khi xóa. Các học kỳ khác trong cùng năm được giữ lại. |
| Main Flow | 1. Quản trị viên chọn xóa tại dòng học kỳ và xác nhận.<br>2. Máy chủ kiểm tra quyền, định danh và lấy bản ghi học kỳ.<br>3. Hệ thống kiểm tra học kỳ có được dùng làm mốc bắt đầu hoặc kết thúc hiệu lực của một đề cương hay không. Nếu không, hệ thống kiểm tra có lớp học phần của kỳ đó hay không.<br>4. Khi cả hai kiểm tra đều đạt, hệ thống xóa bản ghi học kỳ và ghi nhật ký.<br>5. Giao diện báo xóa thành công và tải lại nhóm năm học. Nếu năm không còn kỳ nào khớp bộ lọc, nhóm đó không còn hiển thị. |
| Alternative Flows | Không có. |
| Exception | **E1. Thiếu quyền, định danh sai hoặc học kỳ không còn tồn tại** (bước 2). Hệ thống từ chối xóa.<br>**E2. Học kỳ là mốc hiệu lực của đề cương** (bước 3). Hệ thống báo mã học kỳ còn được đề cương sử dụng.<br>**E3. Học kỳ còn lớp học phần** (bước 3). Hệ thống báo còn lớp tham chiếu và dừng trước khi xóa.<br>**E4. Lỗi xóa** (bước 4). Giao diện hiển thị thông báo lỗi. |
| Open Issues | Máy chủ kiểm tra hai loại tham chiếu hiện có khi xóa. Trạng thái đang mở hay đã đóng không phải điều kiện riêng của thao tác xóa. |

**AC-HK04-1.** Với kỳ làm mốc kết thúc hiệu lực của đề cương hoặc có lớp, xóa bị từ chối. Khi không có hai loại tham chiếu này, chỉ kỳ đã chọn được xóa.

Sequence và mã nguồn

- [deleteTerm()](../sequence-day-du/07-hoc-ky/UC_HK04-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK04-day-du.svg) · [list-courses.component.ts](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L367) → [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L84) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L97)

## UC_HK05 – Xóa năm học

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_HK05 |
| Name | Xóa năm học |
| Goal | Xóa toàn bộ học kỳ của một năm bằng một thao tác, sau khi tất cả học kỳ đã qua kiểm tra tham chiếu. |
| Actors | Quản trị viên. |
| Pre-conditions | Người dùng có quyền quản trị. Năm học hợp lệ và có ít nhất một kỳ còn tồn tại; từng kỳ phải đáp ứng điều kiện xóa. |
| Post-conditions | Mọi học kỳ thuộc năm được xóa trong cùng giao dịch và ghi nhật ký theo từng kỳ. Nếu phát hiện bất kỳ kỳ nào còn tham chiếu trong bước kiểm tra, không kỳ nào bị xóa. |
| Main Flow | 1. Quản trị viên chọn xóa năm học tại tiêu đề nhóm và xác nhận.<br>2. Máy chủ kiểm tra quyền, định dạng và tính liên tiếp của năm. Hệ thống tải toàn bộ kỳ của năm đó theo thứ tự học kỳ, kể cả kỳ đang bị bộ lọc trên màn hình ẩn đi.<br>3. Hệ thống lần lượt kiểm tra từng kỳ xem có được đề cương dùng làm mốc hiệu lực hoặc còn lớp học phần hay không. Mọi kiểm tra phải hoàn tất trước khi gọi xóa.<br>4. Hệ thống xóa danh sách kỳ trong một giao dịch và ghi nhật ký cho từng kỳ đã xóa.<br>5. Giao diện báo hoàn tất, tải lại danh mục và nhóm của năm đã xóa không còn xuất hiện. |
| Alternative Flows | Không có. |
| Exception | **E1. Thiếu quyền hoặc năm học sai định dạng/không liên tiếp** (bước 2). Máy chủ từ chối yêu cầu.<br>**E2. Không còn kỳ nào thuộc năm học** (bước 2). Máy chủ báo không tìm thấy năm học.<br>**E3. Có ít nhất một kỳ đang được đề cương hoặc lớp học phần tham chiếu** (bước 3). Máy chủ báo kỳ gây lỗi và không xóa bất kỳ kỳ nào.<br>**E4. Lỗi trong khi ghi thay đổi** (bước 4). Giao dịch không hoàn tất và giao diện báo lỗi. |
| Open Issues | Hộp xác nhận lấy số kỳ từ nhóm đang hiển thị. Khi đang lọc, số này có thể ít hơn số kỳ mà máy chủ kiểm tra và xóa. |

**AC-HK05-1.** Nếu một kỳ bị ẩn bởi bộ lọc nhưng còn lớp tham chiếu, xóa năm học vẫn bị từ chối và tất cả kỳ còn nguyên.

Sequence và mã nguồn

- [deleteAcademicYear()](../sequence-day-du/07-hoc-ky/UC_HK05-day-du.puml) · [SVG](../xem-truoc/07-hoc-ky/UC_HK05-day-du.svg) · [list-courses.component.ts](../../LMS-UI/src/app/mng/courses/list-courses/list-courses.component.ts#L388) → [`term.service.ts`](../../LMS-UI/src/app/core/services/course/term.service.ts#L90) → [`TermController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TermController.java#L110)

[Kiểm tra năm học · TermOrderingUtils.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/util/TermOrderingUtils.java#L30)
