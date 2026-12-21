# Quản lý sinh viên

[Use Case phân hệ](../usecase/08-sinh-vien.puml) · [Xem sơ đồ](../xem-truoc/08-sinh-vien.svg)

## UC_SV01 – Xem danh sách sinh viên

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_SV01 |
| Name | Xem danh sách sinh viên |
| Goal | Tra cứu hồ sơ sinh viên theo mã, họ tên, khóa, trạng thái hoặc khoa trong phạm vi được phép xem. |
| Actors | Quản trị viên xem toàn trường và có thể lọc theo khoa. Trưởng khoa, Phó khoa xem sinh viên thuộc khoa mình. Giảng viên xem sinh viên có ghi danh đang hiệu lực trong lớp mình phụ trách. |
| Pre-conditions | Người dùng đã đăng nhập. Phạm vi của lãnh đạo khoa lấy từ khoa trên tài khoản. Phạm vi của giảng viên lấy từ các lớp được phân công và ghi danh còn hiệu lực. |
| Post-conditions | Giao diện hiện danh sách đúng phạm vi, điều kiện lọc và trang, cùng tổng số bản ghi phù hợp. Dữ liệu sinh viên không bị thay đổi. |
| Main Flow | 1. Người dùng mở trang Sinh viên. Với Quản trị viên, giao diện tải danh mục khoa để điền bộ lọc và đối chiếu tên khoa.<br>2. Người dùng có thể nhập một phần mã sinh viên hoặc họ tên, nhập khóa, chọn trạng thái và, nếu là Quản trị viên, chọn khoa. Khi áp dụng bộ lọc, giao diện trở về trang đầu và bỏ lựa chọn của trang trước.<br>3. Máy chủ kiểm tra phân trang và định danh khoa được gửi. Máy chủ giới hạn theo khoa tài khoản cho lãnh đạo khoa. Với giảng viên, máy chủ lấy các lớp phụ trách, tìm ghi danh còn hiệu lực và xác định tập mã sinh viên được phép xem.<br>4. Máy chủ kết hợp phạm vi và bộ lọc, đếm bản ghi phù hợp rồi đọc trang theo mã sinh viên tăng dần, dùng định danh để ổn định thứ tự khi mã bằng nhau. Tìm kiếm theo mã hoặc tên là tìm một phần không phân biệt chữ hoa và chữ thường; khóa phải khớp toàn bộ giá trị sau chuẩn hóa.<br>5. Giao diện hiển thị hồ sơ và tổng số kết quả. Khi đổi trang hoặc kích thước trang, giao diện tải lại và bỏ lựa chọn trước đó. |
| Alternative Flows | **AF1. Lãnh đạo khoa chưa được gán khoa** (rẽ nhánh từ bước 3).<br>1. Máy chủ trả trang rỗng với tổng số bằng không trước khi truy vấn danh mục sinh viên. Quay lại bước 5 của Main Flow.<br>**AF2. Giảng viên không có sinh viên trong phạm vi** (rẽ nhánh từ bước 3).<br>1. Nếu không có lớp phụ trách hoặc không có ghi danh còn hiệu lực trong các lớp đó, hệ thống trả trang rỗng. Quay lại bước 5 của Main Flow.<br>**AF3. Không có hồ sơ phù hợp** (rẽ nhánh từ bước 4).<br>1. Máy chủ trả trang rỗng. Giao diện hiển thị trạng thái không có dữ liệu. Kết thúc use case. |
| Exception | **E1. Chưa xác thực hoặc vai trò không được phép đọc** (bước 1 hoặc 3). Máy chủ từ chối yêu cầu.<br>**E2. Lãnh đạo khoa gửi điều kiện khoa khác** (bước 3). Máy chủ từ chối truy cập.<br>**E3. Định danh khoa hoặc phân trang không hợp lệ** (bước 3). Máy chủ trả lỗi yêu cầu.<br>**E4. Không tải được danh sách** (bước 4). Giao diện hiển thị trạng thái lỗi và cho phép thử lại. |
| Open Issues | Ghi danh đã rút hoặc không còn hiệu lực không làm phát sinh quyền xem hồ sơ sinh viên. Dữ liệu khoa trả trong hồ sơ là định danh; giao diện Quản trị viên đối chiếu tên từ danh mục khoa đã tải. |

**AC-SV01-1.** Với giảng viên, sinh viên chỉ ghi danh vào lớp người khác phụ trách không xuất hiện. Lãnh đạo khoa gửi bộ lọc khoa khác bị từ chối.

Sequence và mã nguồn

- [getStudents()](../sequence-day-du/08-sinh-vien/UC_SV01-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV01-day-du.svg) · [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L170) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L26) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L52)
- [getFaculties() · nạp bộ lọc khoa](../sequence-day-du/08-sinh-vien/UC_SV01-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV01-day-du.svg) · [ListStudentsComponent](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L146) → [FacultyService](../../LMS-UI/src/app/core/services/faculty/faculty.service.ts#L22) → [FacultyController](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/FacultyController.java#L52)

[Giới hạn phạm vi xem · StudentServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/StudentServiceImpl.java) · [Truy vấn và phân trang · StudentRepositoryCustomImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/repository/impl/StudentRepositoryCustomImpl.java)

## UC_SV02 – Đổi trạng thái sinh viên

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_SV02 |
| Name | Đổi trạng thái sinh viên |
| Goal | Đổi trạng thái học tập cho một hoặc nhiều sinh viên đã có hồ sơ, theo phạm vi quản lý. |
| Actors | Quản trị viên toàn trường. Trưởng khoa, Phó khoa thực hiện với sinh viên thuộc khoa mình. |
| Pre-conditions | Người dùng có quyền ghi và đã chọn sinh viên cùng trạng thái đích. Chọn hàng loạt từ 1 đến 500 định danh. Các trạng thái được hỗ trợ là đang học, tạm dừng hoặc bảo lưu, đã tốt nghiệp và thôi học. |
| Post-conditions | Sinh viên có trạng thái thay đổi được lưu cùng thời điểm sửa. Thao tác trên một sinh viên ghi nhật ký trước và sau. Thao tác hàng loạt ghi nhật ký tóm tắt cho nhóm thực sự đổi trạng thái. |
| Main Flow | 1. Trong danh sách sinh viên, người quản trị chọn một trạng thái đích khác trạng thái đang hiển thị.<br>2. Máy chủ kiểm tra vai trò, định danh và trạng thái đích, đọc hồ sơ rồi xác minh quyền ghi theo khoa.<br>3. Máy chủ so sánh trạng thái hiện tại với trạng thái đích. Nếu khác, hệ thống cập nhật trạng thái và thời điểm sửa, lưu bản ghi rồi ghi nhật ký.<br>4. Máy chủ trả hồ sơ đã cập nhật. Giao diện thay dữ liệu của dòng tương ứng trên trang hiện tại và báo thành công. |
| Alternative Flows | **AF1. Đổi trạng thái hàng loạt** (rẽ nhánh từ bước 1).<br>1. Người dùng đánh dấu các dòng, chọn trạng thái đích và xác nhận yêu cầu.<br>2. Máy chủ loại trùng định danh, đọc danh sách hồ sơ, kiểm tra tất cả tồn tại và thuộc phạm vi ghi trước khi cập nhật bất kỳ hồ sơ nào.<br>3. Hệ thống chỉ lưu các hồ sơ thật sự đổi trạng thái, ghi một nhật ký tổng hợp nếu có thay đổi, rồi trả số yêu cầu sau loại trùng, số đã cập nhật và danh sách hồ sơ theo mã tăng dần.<br>4. Giao diện báo kết quả, bỏ lựa chọn và tải lại danh sách. Kết thúc use case.<br>**AF2. Trạng thái đích đã trùng trạng thái hiện tại** (rẽ nhánh từ bước 3 hoặc AF1, bước 3).<br>1. Hồ sơ đã cùng trạng thái được trả trong kết quả, không lưu lại và không tăng số thay đổi. Nếu cả lô không đổi, không ghi nhật ký thay đổi.<br>2. Kết thúc use case. |
| Exception | **E1. Trạng thái hoặc định danh không hợp lệ, danh sách rỗng hoặc vượt 500 mục** (bước 2 hoặc AF1, bước 2). Máy chủ từ chối yêu cầu.<br>**E2. Thiếu hồ sơ hoặc ngoài phạm vi ghi** (bước 2 hoặc AF1, bước 2). Máy chủ báo lỗi và dừng trước khi lưu, kể cả chỉ một hồ sơ trong lô vi phạm.<br>**E3. Lỗi ghi** (bước 3 hoặc AF1, bước 3). Giao diện báo lỗi. Quy tắc kiểm tra trước khi lưu không đồng nghĩa với một giao dịch hoàn tác toàn bộ khi ghi hàng loạt gặp sự cố. |
| Open Issues | Đổi một sinh viên cập nhật dòng tại chỗ, còn đổi hàng loạt tải lại kết quả phân trang. Trạng thái khác đang học được kiểm tra khi thêm ghi danh mới, không phải lệnh xóa các ghi danh đã có. |

**AC-SV02-1.** Gửi lô có một sinh viên ngoài khoa phải bị từ chối trước khi lưu. Lô hợp lệ có một dòng đã cùng trạng thái chỉ tăng số cập nhật cho các dòng thật sự thay đổi.

Sequence và mã nguồn

- [updateStatus() · một sinh viên](../sequence-day-du/08-sinh-vien/UC_SV02-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV02-day-du.svg) · [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L250) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L69) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L75)
- [batchUpdateStatus() · hàng loạt](../sequence-day-du/08-sinh-vien/UC_SV02-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV02-day-du.svg) · [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L299) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L76) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L89)

## UC_SV03 – Nhập danh sách sinh viên

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_SV03 |
| Name | Nhập danh sách sinh viên |
| Goal | Tạo hồ sơ sinh viên mới hàng loạt từ CSV hoặc Excel, có thể gán khoa và phiên bản CTĐT cho từng dòng. |
| Actors | Quản trị viên toàn trường. Trưởng khoa, Phó khoa nhập cho khoa của mình. |
| Pre-conditions | Người dùng có quyền nhập. Lãnh đạo khoa đã được gán khoa. Tệp có tiêu đề, tối thiểu một dòng dữ liệu và đủ các cột mã sinh viên, họ tên, khóa. |
| Post-conditions | Dòng hợp lệ tạo hồ sơ ở trạng thái đang học. Kết quả trả tổng dòng, số thành công, số lỗi và tối đa 100 lỗi chi tiết. Hệ thống ghi nhật ký tổng hợp sau khi xử lý lô. |
| Main Flow | 1. Người dùng mở chức năng nhập sinh viên mới, chọn tệp CSV hoặc Excel rồi gửi nhập.<br>2. Máy chủ kiểm tra quyền và khoa tài khoản, đọc tệp, xác minh các cột bắt buộc. Với Excel, hệ thống chuyển nội dung sang CSV để phân tích.<br>3. Với mỗi dòng, hệ thống kiểm tra mã từ 1 đến 50 ký tự thuộc tập chữ cái, chữ số, dấu chấm, gạch ngang và gạch dưới. Họ tên và khóa bắt buộc, tối đa lần lượt 150 và 50 ký tự.<br>4. Hệ thống xác định khoa. Mã khoa ghi trong tệp phải trỏ đến khoa đang hoạt động. Với lãnh đạo khoa, mã đó phải khớp khoa được quản lý; nếu để trống, dùng khoa tài khoản. Quản trị viên có thể bỏ trống khoa.<br>5. Hệ thống xác định phiên bản CTĐT. Khi khai báo mã chương trình và phiên bản, máy chủ tra theo cặp mã. Khi bỏ trống cả hai, máy chủ chỉ tự gán nếu có đúng một phiên bản đang áp dụng khớp khóa.<br>6. Hệ thống kiểm tra trùng mã trong lô và trong danh mục, lưu từng hồ sơ hợp lệ và ghi lại các lỗi dòng.<br>7. Máy chủ tổng hợp kết quả và ghi nhật ký cả lô. Giao diện hiển thị kết quả, bỏ lựa chọn và làm mới danh sách nếu có hồ sơ được thêm. |
| Alternative Flows | **AF1. Tải mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng chọn CSV hoặc Excel. Hệ thống trả mẫu có các cột bắt buộc và cột khoa, chương trình, phiên bản tùy chọn.<br>2. Người dùng điền dữ liệu. Quay lại bước 1 của Main Flow.<br>**AF2. Không tìm thấy phiên bản đang áp dụng khớp khóa** (rẽ nhánh từ bước 5).<br>1. Nếu không khai cặp mã, hệ thống giữ hồ sơ chưa gán phiên bản. Quay lại bước 6 của Main Flow.<br>**AF3. Lô hoàn tất với lỗi theo dòng** (rẽ nhánh từ bước 6).<br>1. Các lỗi hợp lệ để ghi theo dòng không chặn các dòng sau. Giao diện hiện lỗi kèm số dòng và mã sinh viên; nếu không dòng nào được lưu, giao diện cảnh báo. Kết thúc use case. |
| Exception | **E1. Thiếu quyền hoặc lãnh đạo khoa chưa có khoa** (bước 2). Hệ thống từ chối cả tệp.<br>**E2. Tệp không đọc được, tệp trống hoặc thiếu cột bắt buộc** (bước 2). Hệ thống từ chối trước khi lưu dòng nào.<br>**E3. Mã, họ tên, khóa hoặc khoa không hợp lệ** (bước 3 hoặc 4). Hệ thống ghi lỗi dòng và bỏ qua dòng đó.<br>**E4. Thiếu một trong hai mã chương trình và phiên bản, không tìm thấy cặp mã, hoặc có nhiều phiên bản đang áp dụng khớp khóa** (bước 5). Hệ thống ghi lỗi dòng và yêu cầu xác định rõ phiên bản.<br>**E5. Mã trùng** (bước 6). Hệ thống ghi lỗi dòng, kể cả khi phát hiện trùng lúc lưu. |
| Open Issues | Khi nhập cặp mã chương trình và phiên bản tường minh, luồng hiện kiểm tra cặp mã tồn tại. Điều kiện phiên bản đang áp dụng thuộc nhánh tự suy theo khóa. |

**AC-SV03-1.** Tệp có một dòng hợp lệ và một dòng khác khoa của lãnh đạo khoa chỉ tạo một sinh viên. Dòng chưa gán chương trình được chấp nhận khi không có phiên bản đang áp dụng khớp khóa.

Sequence và mã nguồn

- [downloadImportTemplate()](../sequence-day-du/08-sinh-vien/UC_SV03-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV03-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L125) → [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L103) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L53) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L103)
- [importStudents()](../sequence-day-du/08-sinh-vien/UC_SV03-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV03-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L134) → [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L104) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L61) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L112)

[Kiểm tra dữ liệu và xử lý từng dòng · StudentImportHelper.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/StudentImportHelper.java)

## UC_SV04 – Nhập trạng thái sinh viên

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_SV04 |
| Name | Nhập trạng thái sinh viên |
| Goal | Cập nhật trạng thái học tập của nhiều sinh viên đã có bằng tệp chứa mã sinh viên và trạng thái đích. |
| Actors | Quản trị viên toàn trường. Trưởng khoa, Phó khoa cập nhật cho sinh viên thuộc khoa mình. |
| Pre-conditions | Người dùng có quyền ghi. Lãnh đạo khoa đã được gán khoa. Đã chọn CSV hoặc Excel có tiêu đề và chứa tối thiểu một dòng mã sinh viên cùng trạng thái đích. |
| Post-conditions | Dòng hợp lệ cập nhật trạng thái và thời điểm sửa của hồ sơ. Kết quả thống kê tổng dòng, số thành công, số lỗi và tối đa 100 lỗi chi tiết. Hệ thống ghi nhật ký tổng hợp, giao diện tải lại nếu có dòng thành công. |
| Main Flow | 1. Người dùng mở chức năng nhập trạng thái, chọn tệp và gửi yêu cầu.<br>2. Máy chủ xác minh quyền theo tài khoản, đọc tệp và kiểm tra đủ cột mã sinh viên, trạng thái.<br>3. Với từng dòng, hệ thống kiểm tra cú pháp mã, chuẩn hóa trạng thái không phân biệt chữ hoa và chữ thường, loại lỗi mã lặp rồi tra hồ sơ theo mã.<br>4. Hệ thống kiểm tra hồ sơ có thuộc phạm vi khoa được ghi hay không. Nếu hợp lệ, hệ thống đặt trạng thái đích, cập nhật thời điểm sửa và lưu hồ sơ.<br>5. Sau khi xử lý các dòng, hệ thống dựng kết quả, ghi nhật ký tổng hợp và trả số dòng thành công, lỗi. Giao diện hiển thị kết quả và làm mới danh sách nếu có cập nhật. |
| Alternative Flows | **AF1. Tải mẫu nhập trạng thái** (rẽ nhánh từ bước 1).<br>1. Người dùng tải CSV hoặc Excel với hai cột mã sinh viên và trạng thái.<br>2. Người dùng điền tệp rồi quay lại bước 1 của Main Flow.<br>**AF2. Trạng thái dòng trùng trạng thái hiện tại** (rẽ nhánh từ bước 4).<br>1. Hệ thống vẫn đặt trạng thái đích, cập nhật thời điểm sửa và tính một dòng thành công nếu lưu được. Quay lại bước 5 của Main Flow sau khi xử lý các dòng còn lại.<br>**AF3. Có dòng sai dữ liệu hoặc ngoài quyền** (rẽ nhánh từ bước 3 hoặc 4).<br>1. Hệ thống trả lỗi theo dòng và tiếp tục đọc các dòng khác. Giao diện cảnh báo nếu không có dòng nào thành công. Kết thúc use case. |
| Exception | **E1. Thiếu quyền, chưa có khoa hoặc tệp sai cấu trúc** (bước 2). Hệ thống từ chối trước khi xử lý dòng.<br>**E2. Mã không hợp lệ hoặc lặp, trạng thái sai, không tìm thấy hồ sơ hoặc khác khoa** (bước 3 hoặc 4). Hệ thống bỏ qua dòng và đưa lỗi vào kết quả lô.<br>**E3. Lỗi ghi dữ liệu phát sinh trong khi nhập** (bước 4). Yêu cầu có thể dừng và báo lỗi, các dòng đã ghi trước đó không có bảo đảm được hoàn tác. |
| Open Issues | Luồng này cập nhật hồ sơ đã có. Việc đếm thành công dựa trên dòng được lưu, khác với số hồ sơ thật sự đổi trạng thái ở thao tác hàng loạt trên danh sách. |

**AC-SV04-1.** Tệp có hai dòng, một dòng hợp lệ cùng trạng thái hiện tại và một dòng mã không tồn tại, trả một thành công và một lỗi; hồ sơ hợp lệ có thời điểm sửa mới.

Sequence và mã nguồn

- [downloadStatusImportTemplate()](../sequence-day-du/08-sinh-vien/UC_SV04-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV04-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L125) → [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L105) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L83) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L124)
- [importStudentStatuses()](../sequence-day-du/08-sinh-vien/UC_SV04-day-du.puml) · [SVG](../xem-truoc/08-sinh-vien/UC_SV04-day-du.svg) · [CsvImportModalComponent](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L134) → [`list-students.component.ts`](../../LMS-UI/src/app/mng/students/list-students/list-students.component.ts#L106) → [`student.service.ts`](../../LMS-UI/src/app/core/services/student/student.service.ts#L91) → [`StudentController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/StudentController.java#L133)

[Kiểm tra dữ liệu và xử lý từng dòng · StudentImportHelper.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/StudentImportHelper.java)
