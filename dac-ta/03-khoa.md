# Quản lý khoa

Người dùng đã đăng nhập có thể tra cứu danh mục. Quản trị viên có quyền tạo, sửa, đổi trạng thái hoặc nhập khoa từ tệp.

[Use Case Quản lý khoa](../xem-truoc/03-khoa.svg) · [Nguồn PlantUML](../usecase/03-khoa.puml)

## UC_KH01 – Xem khoa

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_KH01 |
| Name | Xem khoa |
| Goal | Tra cứu danh mục khoa, trạng thái hoạt động và số tài khoản có vai trò quản lý của từng khoa. |
| Actors | Người dùng đã đăng nhập. |
| Pre-conditions | Người dùng có phiên hợp lệ và mở mục Khoa. Khi giao diện khác tra cứu chi tiết, khoa phải có định danh hợp lệ. |
| Post-conditions | Giao diện hiển thị danh sách theo trang, mã, tên, mô tả, trạng thái và số người quản lý từng khoa. Thao tác chỉ đọc. |
| Main Flow | 1. Người dùng mở mục Khoa.<br>2. Giao diện yêu cầu trang đầu, mỗi trang mặc định 10 bản ghi.<br>3. Máy chủ kiểm tra tham số phân trang, đọc danh mục theo thứ tự mã khoa và đếm tài khoản có vai trò quản lý trong từng khoa của trang.<br>4. Giao diện hiển thị dữ liệu trang hiện tại, gồm cả khoa đang hoạt động và khoa đã vô hiệu hóa.<br>5. Người dùng có thể chuyển trang hoặc đổi số dòng để tải phần danh sách tiếp theo. |
| Alternative Flows | **AF1. Lọc danh sách đang xem** (rẽ nhánh từ bước 4).<br>1. Người dùng nhập từ khóa theo mã, tên hoặc mô tả khoa.<br>2. Giao diện so khớp từ khóa trên dữ liệu của trang hiện tại, bỏ qua chữ hoa chữ thường.<br>3. Kết thúc use case.<br>**AF2. Tra cứu bổ sung thông tin khoa** (tương tác riêng từ trang hồ sơ).<br>1. Nếu hồ sơ có thông tin khoa liên kết nhưng thiếu mã và tên khoa hiển thị, hệ thống đọc khoa theo định danh.<br>2. Giao diện bổ sung thông tin khoa nếu đọc thành công.<br>3. Kết thúc use case. |
| Exception | **E1. Không tải được danh mục** (bước 3 hoặc 5). Giao diện hiển thị lỗi và cho phép tải lại.<br>**E2. Khoa không có hoặc không đọc được** (AF2, bước 1). Giao diện hồ sơ tiếp tục hiển thị dữ liệu đã tải và bỏ qua thông tin bổ sung của khoa. |
| Open Issues | Máy chủ hỗ trợ lọc danh mục theo từ khóa và trạng thái, nhưng màn hình danh mục Khoa chỉ gửi phân trang. Danh mục hiển thị số tài khoản có vai trò quản lý. Phân công người dùng vào khoa thuộc phân hệ Quản lý người dùng. |

- [Bổ sung thông tin khoa trong hồ sơ](../sequence-day-du/03-khoa/UC_KH01-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH01-day-du.svg)
- [Tải danh mục theo trang](../sequence-day-du/03-khoa/UC_KH01-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH01-day-du.svg)

[Màn hình danh mục](../../LMS-UI/src/app/mng/faculties/list-faculties/list-faculties.component.ts#L61) · [Xử lý phía máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/FacultyServiceImpl.java#L94) · [Tra cứu khoa từ hồ sơ](../../LMS-UI/src/app/mng/profile/profile-page.component.ts#L54)

## UC_KH02 – Tạo khoa

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_KH02 |
| Name | Tạo khoa |
| Goal | Bổ sung khoa mới vào danh mục để sử dụng khi phân công người dùng và quản lý chương trình đào tạo. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên đã đăng nhập và mở danh mục Khoa. |
| Post-conditions | Khoa mới ở trạng thái hoạt động, có mã và tên duy nhất. Hệ thống lưu thời điểm tạo, ghi nhật ký và làm mới danh mục. |
| Main Flow | 1. Quản trị viên chọn thêm khoa.<br>2. Giao diện mở biểu mẫu trống và cho phép nhập mã khoa.<br>3. Quản trị viên nhập mã, tên và mô tả nếu có, rồi chọn lưu.<br>4. Giao diện kiểm tra biểu mẫu, bỏ khoảng trắng hai đầu và chuyển mã sang chữ hoa.<br>5. Máy chủ kiểm tra quyền, dữ liệu hợp lệ và xác nhận mã, tên chưa tồn tại.<br>6. Máy chủ lưu khoa ở trạng thái hoạt động và ghi nhật ký tạo.<br>7. Giao diện thông báo thành công, đóng biểu mẫu và tải lại danh mục. |
| Alternative Flows | Không có. |
| Exception | **E1. Dữ liệu biểu mẫu không hợp lệ** (bước 4 hoặc 5). Mã khoa gồm 2 đến 20 ký tự chữ, số, dấu gạch dưới hoặc gạch ngang. Máy chủ yêu cầu tên từ 3 đến 255 ký tự. Giao diện giữ biểu mẫu để người dùng sửa.<br>**E2. Mã hoặc tên khoa đã tồn tại** (bước 5 hoặc 6). Máy chủ từ chối tạo, kể cả khi trùng chỉ phát sinh tại thời điểm lưu. Giao diện hiển thị lỗi. |
| Open Issues | Giao diện giới hạn tên ở 200 ký tự và mô tả ở 500 ký tự. Máy chủ giới hạn tên ở 255 ký tự và mô tả ở 1.000 ký tự, đồng thời yêu cầu tên dài ít nhất 3 ký tự. |

- [Lưu khoa mới](../sequence-day-du/03-khoa/UC_KH02-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH02-day-du.svg)

[Màn hình danh mục](../../LMS-UI/src/app/mng/faculties/list-faculties/list-faculties.component.ts#L128) · [Xử lý phía máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/FacultyServiceImpl.java#L59)

## UC_KH03 – Cập nhật khoa

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_KH03 |
| Name | Cập nhật khoa |
| Goal | Sửa tên hoặc mô tả của khoa trong phạm vi các ràng buộc của chương trình đào tạo đã ban hành. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên đã đăng nhập và chọn một khoa trong danh mục. |
| Post-conditions | Thông tin hợp lệ được lưu, thời điểm cập nhật thay đổi và hệ thống ghi nhật ký. Mã khoa tiếp tục được dùng như trước. |
| Main Flow | 1. Quản trị viên chọn sửa một khoa từ danh mục.<br>2. Giao diện lấy thông tin hiện có của dòng, điền tên và mô tả và khóa ô mã khoa.<br>3. Quản trị viên sửa thông tin rồi chọn lưu.<br>4. Giao diện kiểm tra biểu mẫu và gửi tên, mô tả mới.<br>5. Máy chủ đọc lại khoa. Nếu tên thay đổi, hệ thống xác nhận khoa chưa có phiên bản chương trình đào tạo đang hoạt động hoặc đã lưu trữ, rồi kiểm tra tên chưa được khoa khác dùng.<br>6. Máy chủ lưu và ghi nhật ký cập nhật.<br>7. Giao diện thông báo thành công, đóng biểu mẫu và tải lại danh mục. |
| Alternative Flows | **AF1. Chỉ sửa mô tả** (rẽ nhánh từ bước 5).<br>1. Máy chủ xác định tên sau chuẩn hóa vẫn giống tên đã lưu.<br>2. Máy chủ bỏ qua kiểm tra phiên bản chương trình và trùng tên dành riêng cho thao tác đổi tên.<br>3. Quay lại bước 6 của Main Flow. |
| Exception | **E1. Khoa không tồn tại hoặc dữ liệu sai** (bước 4 hoặc 5). Hệ thống từ chối cập nhật và hiển thị lỗi.<br>**E2. Khoa đã có phiên bản chương trình ban hành** (bước 5). Nếu đã có phiên bản đang hoạt động hoặc đã lưu trữ, máy chủ từ chối đổi tên.<br>**E3. Tên đã được sử dụng** (bước 5 hoặc 6). Nếu tên thuộc khoa khác hoặc trùng lúc lưu, hệ thống từ chối cập nhật. |
| Open Issues | Biểu mẫu chỉ gửi tên và mô tả. Máy chủ cũng chấp nhận thay đổi trạng thái trong cùng yêu cầu cập nhật và áp dụng quy tắc chặn vô hiệu hóa khi còn phiên bản chương trình đang hoạt động. Màn hình thực hiện đổi trạng thái bằng UC_KH04. |

- [Lưu tên và mô tả](../sequence-day-du/03-khoa/UC_KH03-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH03-day-du.svg)

[Màn hình danh mục](../../LMS-UI/src/app/mng/faculties/list-faculties/list-faculties.component.ts#L139) · [Xử lý phía máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/FacultyServiceImpl.java#L127)

## UC_KH04 – Đổi trạng thái khoa

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_KH04 |
| Name | Đổi trạng thái khoa |
| Goal | Vô hiệu hóa khoa khi không còn phiên bản chương trình đang hoạt động, hoặc kích hoạt lại khoa đã vô hiệu hóa. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên đã đăng nhập và chọn khoa hiện có trong danh mục. |
| Post-conditions | Trạng thái và thời điểm cập nhật của khoa được lưu khi yêu cầu hợp lệ. Giao diện tải lại danh mục để hiển thị trạng thái máy chủ. |
| Main Flow | 1. Quản trị viên chọn công tắc của khoa đang hoạt động.<br>2. Giao diện hiển thị cảnh báo về chương trình đào tạo đang hoạt động và yêu cầu xác nhận.<br>3. Quản trị viên xác nhận vô hiệu hóa.<br>4. Máy chủ đọc lại khoa, lấy các chương trình của khoa và kiểm tra còn phiên bản nào đang hoạt động hay không.<br>5. Nếu đủ điều kiện, máy chủ lưu trạng thái vô hiệu hóa.<br>6. Giao diện thông báo kết quả và tải lại danh mục. |
| Alternative Flows | **AF1. Kích hoạt lại khoa** (rẽ nhánh từ bước 1).<br>1. Quản trị viên chọn công tắc của khoa đã vô hiệu hóa và xác nhận kích hoạt.<br>2. Máy chủ lưu trạng thái hoạt động. Không kiểm tra điều kiện chặn dành riêng cho việc vô hiệu hóa.<br>3. Quay lại bước 6 của Main Flow. |
| Exception | **E1. Còn phiên bản chương trình đang hoạt động** (bước 4). Máy chủ từ chối vô hiệu hóa. Giao diện hiển thị hộp cảnh báo và tải lại danh mục.<br>**E2. Khoa không tồn tại hoặc yêu cầu thất bại** (bước 4 hoặc 5). Giao diện báo lỗi, rồi tải lại dữ liệu để khôi phục trạng thái công tắc theo máy chủ. |
| Open Issues | Không có. |

- [Vô hiệu hóa hoặc kích hoạt](../sequence-day-du/03-khoa/UC_KH04-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH04-day-du.svg)

[Màn hình danh mục](../../LMS-UI/src/app/mng/faculties/list-faculties/list-faculties.component.ts#L210) · [Xử lý phía máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/FacultyServiceImpl.java#L167)

## UC_KH05 – Nhập danh sách khoa

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_KH05 |
| Name | Nhập danh sách khoa |
| Goal | Tạo nhiều khoa từ tệp CSV hoặc Excel và báo kết quả theo từng dòng. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên đã đăng nhập, có tệp theo mẫu với cột mã và tên khoa. Mô tả có thể để trống. |
| Post-conditions | Các dòng được chấp nhận tạo khoa đang hoạt động. Máy chủ trả tổng số dòng, số thành công và lỗi kèm số dòng, đồng thời ghi nhật ký lô nhập. |
| Main Flow | 1. Quản trị viên chọn nhập danh sách khoa và đính kèm tệp.<br>2. Giao diện kiểm tra tệp được chọn trước khi gửi yêu cầu.<br>3. Máy chủ đọc tệp, kiểm tra có cột mã và tên khoa.<br>4. Máy chủ đọc từng dòng, chuẩn hóa mã thành chữ hoa và kiểm tra mã, tên không rỗng hoặc trùng trong tệp và danh mục.<br>5. Máy chủ lưu từng dòng hợp lệ. Dòng lỗi được ghi vào kết quả và không dừng việc xử lý các dòng sau.<br>6. Hệ thống trả kết quả nhập. Nếu có dòng thành công, giao diện làm mới danh mục.<br>7. Quản trị viên xem lỗi theo số dòng để điều chỉnh tệp nếu cần. |
| Alternative Flows | **AF1. Tải mẫu trước khi nhập** (rẽ nhánh từ bước 1).<br>1. Quản trị viên chọn tải mẫu CSV hoặc Excel.<br>2. Hệ thống trả tệp mẫu để chuẩn bị dữ liệu.<br>3. Quay lại bước 1 của Main Flow.<br>**AF2. Không có dòng thành công** (rẽ nhánh từ bước 6).<br>1. Giao diện cảnh báo không nhập được khoa nào và hiển thị thông tin lỗi.<br>2. Quay lại bước 7 của Main Flow. |
| Exception | **E1. Tệp không hợp lệ** (bước 2 hoặc 3). Nếu chưa chọn tệp, tệp không đọc được hoặc thiếu cột mã, tên, hệ thống không nhập dữ liệu và báo lỗi.<br>**E2. Dòng thiếu hoặc trùng dữ liệu** (bước 4 hoặc 5). Hệ thống ghi lỗi cho dòng và xử lý tiếp, kể cả trường hợp trùng phát sinh lúc lưu. |
| Open Issues | Kiểm tra trong luồng nhập tập trung vào cột bắt buộc, giá trị rỗng và trùng dữ liệu. Các giới hạn định dạng và độ dài của biểu mẫu tạo khoa không được kiểm tra lại theo cùng bộ quy tắc ở bước đọc từng dòng. |

- [Tải tệp mẫu](../sequence-day-du/03-khoa/UC_KH05-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH05-day-du.svg)
- [Kiểm tra và nhập danh sách](../sequence-day-du/03-khoa/UC_KH05-day-du.puml) · [Xem SVG](../xem-truoc/03-khoa/UC_KH05-day-du.svg)

[Màn hình danh mục](../../LMS-UI/src/app/mng/faculties/list-faculties/list-faculties.component.ts#L75) · [Xử lý phía máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/FacultyServiceImpl.java#L234) · [Hộp thoại nhập tệp](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L125)
