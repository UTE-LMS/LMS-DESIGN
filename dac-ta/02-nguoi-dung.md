# Quản lý người dùng

Các chức năng của phân hệ dành cho Quản trị viên. Tự thay đổi mật khẩu hoặc xem hồ sơ cá nhân thuộc phân hệ Tài khoản.

[Use Case Quản lý người dùng](../xem-truoc/02-nguoi-dung.svg) · [Nguồn PlantUML](../usecase/02-nguoi-dung.puml)

## UC_ND01 – Tạo người dùng

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_ND01 |
| Name | Tạo người dùng |
| Goal | Cấp tài khoản hoạt động cho một người dùng, xác định vai trò và phạm vi khoa trước lần đăng nhập đầu tiên. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên có phiên hợp lệ và đã mở biểu mẫu thêm người dùng. Nếu chọn vai trò yêu cầu khoa, danh mục phải có khoa đang hoạt động phù hợp. |
| Post-conditions | Tài khoản mới ở trạng thái hoạt động và được yêu cầu đổi mật khẩu khi đăng nhập. Hệ thống lưu thông tin, vai trò và khoa đã chọn, đồng thời ghi nhật ký tạo tài khoản. |
| Main Flow | 1. Quản trị viên chọn “Thêm người dùng” từ danh sách.<br>2. Giao diện mở biểu mẫu và tải danh sách khoa đang hoạt động để chọn.<br>3. Quản trị viên nhập tên đăng nhập, họ tên, email, mật khẩu ban đầu và chọn ít nhất một vai trò.<br>4. Nếu có vai trò Trưởng khoa, Phó khoa hoặc Giảng viên, quản trị viên chọn khoa trực thuộc.<br>5. Quản trị viên lưu. Giao diện loại vai trò bị lặp, kiểm tra các trường bắt buộc và chuẩn hóa tên đăng nhập, email.<br>6. Máy chủ kiểm tra quyền quản trị, chính sách mật khẩu, tên đăng nhập và email chưa được dùng, cùng điều kiện của khoa đã chọn.<br>7. Máy chủ tạo tài khoản, bật yêu cầu đổi mật khẩu lần đầu và ghi nhật ký. Giao diện báo thành công và trở về danh sách. |
| Alternative Flows | **AF1. Chỉ chọn vai trò Quản trị viên** (rẽ nhánh từ bước 4).<br>1. Giao diện bỏ yêu cầu chọn khoa và xóa giá trị khoa đang có.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Biểu mẫu không hợp lệ** (bước 5). Giao diện giữ dữ liệu đã nhập và đánh dấu ô lỗi. Máy chủ yêu cầu tên đăng nhập từ 3 đến 50 ký tự hợp lệ và mật khẩu từ 8 đến 72 byte khi mã hóa UTF-8.<br>**E2. Trùng tên đăng nhập hoặc email** (bước 6 hoặc 7). Máy chủ từ chối tạo kể cả khi trùng phát sinh trong lúc lưu. Giao diện giữ biểu mẫu để người dùng sửa.<br>**E3. Khoa không hợp lệ** (bước 6). Máy chủ từ chối nếu thiếu khoa bắt buộc, khoa không tồn tại hoặc đã bị khóa. |
| Open Issues | Không có. |

- [Gửi biểu mẫu tạo tài khoản](../sequence-day-du/02-nguoi-dung/UC_ND01-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND01-day-du.svg)

[Mã giao diện](../../LMS-UI/src/app/mng/users/form-users/form-users.component.ts#L223) · [Xử lý backend](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/UserServiceImpl.java#L79)

[Tải danh sách khoa cho biểu mẫu](../sequence-day-du/02-nguoi-dung/UC_ND01-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND01-day-du.svg)

## UC_ND02 – Cập nhật người dùng

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_ND02 |
| Name | Cập nhật người dùng |
| Goal | Thay đổi họ tên, email, vai trò hoặc khoa của tài khoản đã có, trong khi bảo đảm hệ thống vẫn còn quản trị viên hoạt động. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên có phiên hợp lệ và chọn một tài khoản trong danh sách. |
| Post-conditions | Thông tin được lưu và ghi nhật ký. Tên đăng nhập và mật khẩu giữ nguyên. Nếu khoa thay đổi, máy chủ thu hồi các phiên đã cấp trước đó của tài khoản. |
| Main Flow | 1. Quản trị viên chọn “Sửa” trên dòng tài khoản.<br>2. Hệ thống đọc tài khoản theo định danh và giao diện điền dữ liệu hiện có, khóa ô tên đăng nhập và mật khẩu, tải danh sách khoa đang hoạt động.<br>3. Quản trị viên chỉnh email, họ tên hoặc các dòng vai trò và cập nhật khoa nếu vai trò yêu cầu.<br>4. Quản trị viên lưu. Giao diện loại vai trò trùng, kiểm tra biểu mẫu rồi gửi thông tin.<br>5. Máy chủ đọc lại tài khoản. Nếu email thay đổi, máy chủ kiểm tra email chưa thuộc tài khoản khác. Nếu gỡ quyền quản trị, máy chủ kiểm tra người thao tác và số quản trị viên còn hoạt động.<br>6. Máy chủ kiểm tra khoa tương ứng với vai trò mới, lưu thay đổi và ghi nhật ký.<br>7. Giao diện báo cập nhật thành công và trở về danh sách. |
| Alternative Flows | **AF1. Thay đổi khoa trực thuộc** (rẽ nhánh từ bước 6).<br>1. Sau khi lưu, máy chủ tăng phiên bản đăng nhập của tài khoản và đọc lại bản ghi.<br>2. Các phiên đã cấp theo phạm vi khoa cũ hết hiệu lực.<br>3. Quay lại bước 7 của Main Flow. |
| Exception | **E1. Tài khoản không tồn tại hoặc định danh không hợp lệ** (bước 2). Giao diện báo không tìm thấy dữ liệu. Với lỗi tải khác, giao diện cho phép thử lại.<br>**E2. Email đã được sử dụng** (bước 5 hoặc 6). Máy chủ từ chối lưu và giao diện giữ dữ liệu để sửa.<br>**E3. Gỡ quyền quản trị không được phép** (bước 5). Máy chủ từ chối khi quản trị viên tự gỡ quyền hoặc thao tác sẽ gỡ quyền của quản trị viên hoạt động duy nhất.<br>**E4. Khoa thiếu, không tồn tại hoặc đã khóa** (bước 6). Máy chủ từ chối lưu thay đổi. |
| Open Issues | Không có. |

- [Tải hồ sơ cần sửa](../sequence-day-du/02-nguoi-dung/UC_ND02-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND02-day-du.svg)
- [Gửi thay đổi hồ sơ](../sequence-day-du/02-nguoi-dung/UC_ND02-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND02-day-du.svg)

[Mã giao diện](../../LMS-UI/src/app/mng/users/form-users/form-users.component.ts#L249) · [Xử lý backend](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/UserServiceImpl.java#L183)

[Tải danh sách khoa cho biểu mẫu](../sequence-day-du/02-nguoi-dung/UC_ND01-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND01-day-du.svg)

## UC_ND03 – Đổi trạng thái người dùng

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_ND03 |
| Name | Đổi trạng thái người dùng |
| Goal | Kiểm soát khả năng đăng nhập của một tài khoản và bảo đảm luôn có quản trị viên hoạt động. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên có phiên hợp lệ và đang xem danh sách người dùng. Tài khoản cần đổi trạng thái phải tồn tại. |
| Post-conditions | Trạng thái mới được lưu và ghi nhật ký. Việc khóa thu hồi các phiên cũ. Khi mở khóa, tài khoản có thể đăng nhập lại, nhưng phiên đã thu hồi không được khôi phục. |
| Main Flow | 1. Quản trị viên chọn công tắc “Cho phép đăng nhập” của một tài khoản đang hoạt động.<br>2. Giao diện xác định thao tác khóa, kiểm tra người dùng không tự khóa tài khoản hiện tại, rồi yêu cầu xác nhận.<br>3. Quản trị viên xác nhận.<br>4. Máy chủ đọc tài khoản, kiểm tra lại quy tắc tự khóa. Nếu tài khoản đích đang hoạt động và có quyền quản trị, máy chủ kiểm tra số quản trị viên còn hoạt động.<br>5. Máy chủ lưu trạng thái khóa, tăng phiên bản đăng nhập để thu hồi phiên và đọc lại tài khoản.<br>6. Máy chủ ghi nhật ký. Giao diện báo đã khóa và tải lại danh sách. |
| Alternative Flows | **AF1. Mở khóa** (rẽ nhánh từ bước 1).<br>1. Quản trị viên chọn công tắc của một tài khoản đang bị khóa và xác nhận mở khóa.<br>2. Máy chủ lưu trạng thái hoạt động và giữ nguyên phiên bản đăng nhập đã tăng lúc khóa.<br>3. Quay lại bước 6 của Main Flow. |
| Exception | **E1. Tự khóa tài khoản** (bước 2 hoặc 4). Giao diện chặn thao tác. Máy chủ cũng từ chối nếu vẫn nhận yêu cầu.<br>**E2. Khóa quản trị viên hoạt động duy nhất** (bước 4). Máy chủ từ chối thay đổi và giữ nguyên trạng thái.<br>**E3. Tài khoản đã bị xóa hoặc cập nhật thất bại** (bước 4 hoặc 5). Giao diện xử lý thông báo lỗi và yêu cầu tải lại danh sách để công tắc phản ánh dữ liệu máy chủ. |
| Open Issues | Không có. |

- [Khóa và mở khóa](../sequence-day-du/02-nguoi-dung/UC_ND03-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND03-day-du.svg)

[Mã giao diện](../../LMS-UI/src/app/mng/users/list-users/list-users.component.ts#L110) · [Xử lý backend](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/UserServiceImpl.java#L273)

## UC_ND04 – Nhập danh sách người dùng

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_ND04 |
| Name | Nhập danh sách người dùng |
| Goal | Tạo nhiều tài khoản từ một tệp CSV hoặc Excel, đồng thời biết dòng nào thành công và dòng nào cần sửa. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên có phiên hợp lệ và chuẩn bị tệp theo mẫu, gồm tên đăng nhập, email, mật khẩu ban đầu, họ tên, vai trò và mã khoa nếu vai trò yêu cầu. |
| Post-conditions | Các tài khoản hợp lệ được tạo ở trạng thái hoạt động và phải đổi mật khẩu lần đầu. Máy chủ tổng hợp số dòng thành công, số dòng lỗi và ghi nhật ký lô. Dòng lỗi không làm hủy các tài khoản đã tạo từ những dòng hợp lệ. |
| Main Flow | 1. Quản trị viên mở hộp thoại “Import Người dùng” và chọn tệp đã chuẩn bị.<br>2. Giao diện kiểm tra tệp được chọn rồi gửi yêu cầu khi quản trị viên chọn nhập.<br>3. Máy chủ đọc bảng và xác nhận có đủ các cột bắt buộc.<br>4. Với từng dòng, máy chủ chuẩn hóa tên đăng nhập và email, kiểm tra họ tên, mật khẩu, danh sách vai trò và khoa đang hoạt động nếu có.<br>5. Máy chủ kiểm tra trùng tên đăng nhập và email trong tệp cũng như dữ liệu hiện có, sau đó tạo tài khoản cho dòng hợp lệ.<br>6. Máy chủ trả tổng số dòng, số thành công và lỗi kèm số dòng. Nếu có tài khoản được tạo, giao diện báo kết quả và tải lại danh sách.<br>7. Quản trị viên đối chiếu kết quả và sửa các dòng lỗi trước khi nhập lại. |
| Alternative Flows | **AF1. Tải tệp mẫu** (rẽ nhánh từ bước 1).<br>1. Quản trị viên chọn mẫu CSV hoặc Excel.<br>2. Hệ thống tạo và tải tệp mẫu. Quản trị viên chuẩn bị dữ liệu theo mẫu.<br>3. Quay lại bước 1 của Main Flow.<br>**AF2. Không có dòng nào được nhập** (rẽ nhánh từ bước 6).<br>1. Giao diện cảnh báo không có tài khoản được tạo và giữ kết quả lỗi để đối chiếu.<br>2. Quay lại bước 7 của Main Flow. |
| Exception | **E1. Không có tệp hoặc tệp sai cấu trúc** (bước 2 hoặc 3). Giao diện yêu cầu chọn lại nếu thiếu tệp. Máy chủ từ chối tệp không đọc được hoặc thiếu cột bắt buộc.<br>**E2. Dòng sai dữ liệu hoặc thiếu khoa bắt buộc** (bước 4). Máy chủ ghi số dòng và lý do, sau đó tiếp tục dòng khác.<br>**E3. Trùng tên đăng nhập hoặc email** (bước 5). Dòng bị trùng không được tạo, kể cả khi phát sinh xung đột trong lúc lưu.<br>**E4. Yêu cầu nhập thất bại** (bước 2 hoặc 3). Giao diện hiển thị lỗi để người dùng kiểm tra lại tệp hoặc kết nối. |
| Open Issues | Không có. |

- [Tải tệp mẫu](../sequence-day-du/02-nguoi-dung/UC_ND04-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND04-day-du.svg)
- [Nhập tệp và xử lý từng dòng](../sequence-day-du/02-nguoi-dung/UC_ND04-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND04-day-du.svg)

[Mã giao diện](../../LMS-UI/src/app/shared/widget/csv-import-modal/csv-import-modal.component.ts#L125) · [Xử lý backend](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/UserServiceImpl.java#L383) · [Kiểm tra từng dòng](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/UserImportHelper.java#L52)

## UC_ND05 – Xem danh sách người dùng

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_ND05 |
| Name | Xem danh sách người dùng |
| Goal | Tra cứu thông tin tài khoản, vai trò, khoa và trạng thái đăng nhập theo trang để chọn thao tác quản trị thích hợp. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên có phiên hợp lệ và mở mục “Người dùng”. |
| Post-conditions | Danh sách hiển thị dữ liệu của trang được yêu cầu cùng số trang và tổng số bản ghi. Thao tác chỉ đọc dữ liệu. |
| Main Flow | 1. Quản trị viên mở danh sách người dùng.<br>2. Giao diện yêu cầu trang đầu với 10 bản ghi và chuyển chỉ số trang sang quy ước của máy chủ.<br>3. Máy chủ kiểm tra quyền quản trị và tham số phân trang, truy vấn tài khoản rồi lấy thông tin khoa của các tài khoản trong trang.<br>4. Giao diện hiển thị tên đăng nhập, họ tên, email, vai trò, phạm vi và trạng thái của mỗi dòng.<br>5. Khi quản trị viên đổi trang hoặc kích thước trang, giao diện tải trang theo lựa chọn.<br>6. Quản trị viên có thể chọn một dòng để mở biểu mẫu sửa hoặc thao tác đổi trạng thái. |
| Alternative Flows | **AF1. Lọc theo từ khóa** (rẽ nhánh từ bước 4).<br>1. Quản trị viên nhập tên đăng nhập, họ tên hoặc email.<br>2. Giao diện đối chiếu từ khóa với các tài khoản trong trang đã tải, bỏ qua khác biệt chữ hoa và chữ thường.<br>3. Giao diện hiển thị các dòng phù hợp trong trang đó. Kết thúc use case.<br>**AF2. Trang chưa có dữ liệu** (rẽ nhánh từ bước 4).<br>1. Giao diện hiển thị trạng thái danh sách trống.<br>2. Kết thúc use case. |
| Exception | **E1. Thiếu quyền quản trị** (bước 3). Hệ thống từ chối truy cập.<br>**E2. Phân trang không hợp lệ hoặc lỗi tải** (bước 3 hoặc 5). Giao diện hiển thị trạng thái lỗi và cung cấp thao tác tải lại. |
| Open Issues | Tìm kiếm hiện chỉ áp dụng cho dữ liệu trang đang xem. Máy chủ nhận phân trang và chưa hỗ trợ tìm theo từ khóa trong toàn bộ danh sách. |

- [Tải danh sách theo trang](../sequence-day-du/02-nguoi-dung/UC_ND05-day-du.puml) · [Xem SVG](../xem-truoc/02-nguoi-dung/UC_ND05-day-du.svg)

[Mã giao diện](../../LMS-UI/src/app/mng/users/list-users/list-users.component.ts#L69) · [Xử lý backend](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/UserServiceImpl.java#L146) · [Tải và phân trang](../../LMS-UI/src/app/core/builder/list-mng-no-filter.builder.ts#L27)
