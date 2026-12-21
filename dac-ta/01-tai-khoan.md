# Tài khoản và xác thực

Phân hệ phục vụ khách đăng nhập và người dùng tự quản lý phiên, hồ sơ và mật khẩu. Luồng đổi mật khẩu bắt buộc áp dụng cho cả đăng nhập bằng tài khoản và đăng nhập bằng Google.

[Use Case Tài khoản](../xem-truoc/01-tai-khoan.svg) · [Nguồn PlantUML](../usecase/01-tai-khoan.puml)

## UC_TK01 – Đăng nhập bằng tài khoản

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_TK01 |
| Name | Đăng nhập bằng tài khoản |
| Goal | Thiết lập phiên của hệ thống để người dùng truy cập các chức năng được cấp quyền. |
| Actors | Khách. |
| Pre-conditions | Khách đang ở trang đăng nhập và có tài khoản do quản trị viên cấp. Tài khoản phải đang hoạt động để đăng nhập thành công. |
| Post-conditions | Trình duyệt lưu phiên mới cùng thông tin tài khoản, vai trò và thời điểm hết hạn. Hệ thống ghi nhật ký lần đăng nhập thành công. Quyền truy cập các màn hình tiếp tục được kiểm tra theo vai trò. |
| Main Flow | 1. Khách nhập tên đăng nhập và mật khẩu rồi chọn “Đăng nhập”.<br>2. Giao diện kiểm tra các trường bắt buộc. Tên đăng nhập phải có ít nhất 3 ký tự sau khi bỏ khoảng trắng ở hai đầu. Giao diện chuẩn hóa tên đăng nhập rồi gửi yêu cầu.<br>3. Máy chủ tra cứu theo tên đăng nhập, kiểm tra mật khẩu và xác nhận tài khoản vẫn hoạt động.<br>4. Máy chủ ghi nhật ký, cấp phiên và trả thông tin người dùng, gồm cả yêu cầu đổi mật khẩu nếu có.<br>5. Giao diện lưu phiên. Nếu có đường dẫn đích nội bộ hợp lệ, giao diện điều hướng đến đó. Nếu không có, giao diện mở trang tổng quan.<br>6. Khu quản lý kiểm tra phiên và vai trò trước khi hiển thị trang đích. |
| Alternative Flows | **AF1. Bắt buộc đổi mật khẩu** (rẽ nhánh từ bước 6).<br>1. Giao diện chuyển đến trang đổi mật khẩu bắt buộc.<br>2. Người dùng hoàn tất UC_TK05 để mở trang tổng quan.<br>3. Kết thúc use case. |
| Exception | **E1. Biểu mẫu chưa hợp lệ** (bước 2). Giao diện chỉ ra ô thiếu hoặc chưa đủ độ dài và giữ biểu mẫu để sửa.<br>**E2. Không đăng nhập được** (bước 3). Nếu tài khoản không tồn tại, mật khẩu sai hoặc tài khoản bị khóa, máy chủ trả cùng thông báo sai tên đăng nhập hoặc mật khẩu. Giao diện hiển thị lỗi và không tạo phiên mới.<br>**E3. Thiếu vai trò của trang đích** (bước 6). Giao diện chuyển đến trang “Không có quyền”. Phiên đăng nhập vẫn còn hiệu lực. |
| Open Issues | Không có. |

- [login()](../sequence-day-du/01-tai-khoan/UC_TK01-day-du.puml) · [`login.component.ts`](../../LMS-UI/src/app/auth/login/login.component.ts#L102) → [`auth.service.ts`](../../LMS-UI/src/app/core/services/auth/auth.service.ts#L93) → [`AuthController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L39) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK01-day-du.svg)

[Điểm vào Angular](../../LMS-UI/src/app/auth/login/login.component.ts#L83) · [Xử lý máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L39) · [Điều hướng khi bắt buộc đổi mật khẩu](../../LMS-UI/src/app/core/guards/can-active.guard.ts#L27)

[Sequence kiểm tra trang đích](../sequence-day-du/01-tai-khoan/UC_TK01-day-du.puml) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK01-day-du.svg)

## UC_TK02 – Đăng nhập bằng Google

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_TK02 |
| Name | Đăng nhập bằng Google |
| Goal | Dùng danh tính Google đã xác minh để đăng nhập vào tài khoản nội bộ đã được cấp. |
| Actors | Khách và Google với vai trò hệ thống cung cấp danh tính. |
| Pre-conditions | Hệ thống đã cấu hình đăng nhập Google để hiển thị nút tương ứng. Khách có tài khoản Google với email đã xác minh, trùng email của một tài khoản nội bộ đang hoạt động. |
| Post-conditions | Hệ thống ghi nhật ký đăng nhập bằng Google và cấp phiên theo hồ sơ, vai trò, phạm vi của tài khoản nội bộ đã liên kết qua email. |
| Main Flow | 1. Khách chọn “Đăng nhập bằng Google” và chọn danh tính Google phù hợp.<br>2. Giao diện nhận thông tin đăng nhập do Google cấp và gửi cho máy chủ LMS.<br>3. Máy chủ xác minh thông tin nhận được dành cho đúng ứng dụng và kèm email đã xác minh.<br>4. Máy chủ tra cứu tài khoản nội bộ bằng email, rồi kiểm tra trạng thái hoạt động của tài khoản.<br>5. Máy chủ ghi nhật ký, cấp phiên và trả hồ sơ của tài khoản nội bộ.<br>6. Giao diện lưu phiên rồi điều hướng đến đường dẫn nội bộ hợp lệ hoặc trang tổng quan. Khu quản lý kiểm tra yêu cầu đổi mật khẩu và quyền vào trang đích. |
| Alternative Flows | **AF1. Tài khoản nội bộ cần đổi mật khẩu** (rẽ nhánh từ bước 6).<br>1. Giao diện chuyển đến trang đổi mật khẩu bắt buộc.<br>2. Người dùng thực hiện UC_TK05 trước khi vào khu quản lý.<br>3. Kết thúc use case. |
| Exception | **E1. Thông tin Google không hợp lệ** (bước 3). Nếu thông tin không xác minh được, thiếu email hoặc email chưa xác minh, hệ thống từ chối cấp phiên.<br>**E2. Email chưa được cấp tài khoản** (bước 4). Hệ thống thông báo email chưa có tài khoản nội bộ và hướng dẫn liên hệ quản trị viên.<br>**E3. Tài khoản nội bộ bị khóa** (bước 4). Hệ thống từ chối đăng nhập và thông báo tình trạng tài khoản.<br>**E4. Máy chủ chưa cấu hình Google** (bước 3). Nếu yêu cầu vẫn được gửi, máy chủ báo lỗi cấu hình và không cấp phiên. |
| Open Issues | Không có. |

- [loginWithGoogle()](../sequence-day-du/01-tai-khoan/UC_TK02-day-du.puml) · [`login.component.ts`](../../LMS-UI/src/app/auth/login/login.component.ts#L127) → [`auth.service.ts`](../../LMS-UI/src/app/core/services/auth/auth.service.ts#L106) → [`AuthController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L51) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK02-day-du.svg)

[Điểm vào Angular](../../LMS-UI/src/app/auth/login/login.component.ts#L119) · [Xử lý máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L51) · [Điều hướng khi bắt buộc đổi mật khẩu](../../LMS-UI/src/app/core/guards/can-active.guard.ts#L27)

[Sequence kiểm tra trang đích](../sequence-day-du/01-tai-khoan/UC_TK01-day-du.puml) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK01-day-du.svg)

## UC_TK03 – Đăng xuất

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_TK03 |
| Name | Đăng xuất |
| Goal | Thoát khỏi tài khoản trên trình duyệt hiện tại và yêu cầu máy chủ kết thúc hiệu lực các phiên đã cấp trước đó cho tài khoản. |
| Actors | Người dùng đã đăng nhập, kể cả người dùng đang ở trang đổi mật khẩu bắt buộc. |
| Pre-conditions | Người dùng đang ở khu quản lý, trang hồ sơ hoặc trang đổi mật khẩu bắt buộc và chọn đăng xuất. |
| Post-conditions | Trình duyệt xóa phiên cục bộ và mở trang đăng nhập. Nếu yêu cầu thành công tại máy chủ, phiên bản đăng nhập tăng và các phiên đã cấp theo phiên bản cũ hết hiệu lực, kể cả trên thiết bị khác. |
| Main Flow | 1. Người dùng chọn “Đăng xuất” tại một màn hình có thao tác này.<br>2. Giao diện kiểm tra trình duyệt còn giữ thông tin phiên, rồi gửi yêu cầu đăng xuất nếu còn.<br>3. Máy chủ xác thực phiên và xác định tài khoản từ phiên đang dùng. Hệ thống tăng phiên bản đăng nhập của tài khoản.<br>4. Máy chủ trả xác nhận. Giao diện xóa thông tin phiên cục bộ.<br>5. Giao diện chuyển đến trang đăng nhập. |
| Alternative Flows | **AF1. Trình duyệt đã mất thông tin phiên** (rẽ nhánh từ bước 2).<br>1. Giao diện bỏ qua yêu cầu đến máy chủ và vẫn xóa dữ liệu phiên cục bộ.<br>2. Quay lại bước 5 của Main Flow.<br>**AF2. Yêu cầu đăng xuất thất bại** (rẽ nhánh từ bước 3 hoặc 4).<br>1. Giao diện tiếp tục xóa phiên cục bộ khi phiên đã hết hạn, mất mạng hoặc yêu cầu thất bại.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | Một yêu cầu thất bại được xử lý theo AF2. Việc xóa thông tin trong trình duyệt vẫn hoàn tất. |
| Open Issues | Khi máy chủ chưa nhận hoặc chưa xử lý thành công yêu cầu đăng xuất, giao diện không xác nhận được việc thu hồi phiên trên các thiết bị khác. |

- [logout()](../sequence-day-du/01-tai-khoan/UC_TK03-day-du.puml) · [`management-header.component.ts`](../../LMS-UI/src/app/layout/mng/management-header/management-header.component.ts#L168) → [`auth.service.ts`](../../LMS-UI/src/app/core/services/auth/auth.service.ts#L119) → [`AuthController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L59) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK03-day-du.svg)

[Điểm vào Angular](../../LMS-UI/src/app/layout/mng/management-header/management-header.component.ts#L167) · [Xử lý máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L59) · [Đăng xuất từ trang hồ sơ](../../LMS-UI/src/app/mng/profile/profile-page.component.ts#L69) · [Đăng xuất khi đang đổi mật khẩu](../../LMS-UI/src/app/auth/change-password/change-password.component.ts#L45)

## UC_TK04 – Xem và cập nhật hồ sơ

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_TK04 |
| Name | Xem và cập nhật hồ sơ |
| Goal | Xem hồ sơ và phạm vi được phân công. Trong phạm vi chức năng máy chủ, người dùng có thể tự sửa họ tên của mình. |
| Actors | Người dùng đã đăng nhập. |
| Pre-conditions | Người dùng có phiên hợp lệ. Trang hồ sơ nằm trong khu quản lý. Yêu cầu tự sửa họ tên chỉ được thực hiện sau khi đã hoàn tất đổi mật khẩu bắt buộc, nếu tài khoản có yêu cầu này. |
| Post-conditions | Giao diện hiển thị hồ sơ hiện tại và phạm vi theo vai trò. Nếu cập nhật qua giao diện lập trình thành công, máy chủ lưu họ tên mới và ghi nhật ký, giữ nguyên email, vai trò, khoa và trạng thái. |
| Main Flow | 1. Người dùng mở trang “Tài khoản của tôi”.<br>2. Giao diện yêu cầu hồ sơ của người đang đăng nhập. Máy chủ lấy thông tin từ danh tính đã xác thực của yêu cầu.<br>3. Giao diện nhận và hiển thị tên đăng nhập, họ tên, email, trạng thái và phạm vi theo vai trò.<br>4. Người dùng đối chiếu các vai trò và phạm vi được cấp. |
| Alternative Flows | **AF1. Thiếu thông tin khoa hiển thị** (rẽ nhánh từ bước 3).<br>1. Nếu hồ sơ có khoa nhưng thiếu cả mã và tên khoa, giao diện yêu cầu thông tin khoa để bổ sung.<br>2. Khi tìm được thông tin khoa, giao diện cập nhật phần hiển thị.<br>3. Kết thúc use case. |
| Exception | **E1. Không đọc được hồ sơ** (bước 2). Giao diện hiển thị lỗi và cho phép tải lại.<br>**E2. Không đọc được thông tin khoa bổ sung** (AF1, bước 1). Trang vẫn trình bày hồ sơ đã tải và không bổ sung dữ liệu khoa. |
| Open Issues | Trang “Tài khoản của tôi” hiện chỉ hiển thị hồ sơ. Máy chủ có xử lý sửa họ tên, nhưng giao diện Angular hiện không có biểu mẫu gọi chức năng này. |

### Cập nhật họ tên qua API

Người dùng cần có phiên hợp lệ và đã hoàn tất đổi mật khẩu bắt buộc nếu có. Máy chủ xác định tài khoản từ phiên, kiểm tra họ tên không rỗng và tối đa 100 ký tự, sau đó bỏ khoảng trắng hai đầu, lưu họ tên cùng thời điểm cập nhật và ghi nhật ký. Hồ sơ mới được trả về cho bên gọi. Nếu tài khoản không còn tồn tại hoặc dữ liệu không hợp lệ, hệ thống từ chối yêu cầu. Khi còn yêu cầu đổi mật khẩu bắt buộc, máy chủ chặn cập nhật hồ sơ.

- [me()](../sequence-day-du/01-tai-khoan/UC_TK04-day-du.puml) · [`profile-page.component.ts`](../../LMS-UI/src/app/mng/profile/profile-page.component.ts#L45) → [`auth.service.ts`](../../LMS-UI/src/app/core/services/auth/auth.service.ts#L132) → [`AuthController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L84) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK04-day-du.svg)
- [updateMe()](../sequence-day-du/01-tai-khoan/UC_TK04-day-du.puml) · [`AuthController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L92) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK04-day-du.svg)

[Điểm vào Angular](../../LMS-UI/src/app/mng/profile/profile-page.component.ts#L45) · [Xử lý máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L84)

## UC_TK05 – Đổi mật khẩu

| Mục | Nội dung |
|:--|:--|
| Use Case ID | UC_TK05 |
| Name | Đổi mật khẩu |
| Goal | Hoàn tất việc đặt mật khẩu mới khi tài khoản được yêu cầu đổi mật khẩu trước khi dùng khu quản lý. |
| Actors | Người dùng đã đăng nhập, đang được yêu cầu đổi mật khẩu. |
| Pre-conditions | Người dùng có phiên hợp lệ và biết mật khẩu hiện tại. Giao diện mở biểu mẫu bắt buộc khi tài khoản cần đổi mật khẩu. |
| Post-conditions | Máy chủ lưu mật khẩu mới, bỏ yêu cầu đổi mật khẩu và thu hồi các phiên theo phiên bản cũ. Trình duyệt lưu phiên mới do máy chủ trả về và mở trang tổng quan. |
| Main Flow | 1. Người dùng nhập mật khẩu hiện tại, mật khẩu mới và nhập lại mật khẩu mới.<br>2. Giao diện kiểm tra đủ trường, độ dài tối thiểu và sự trùng khớp của hai ô mật khẩu mới.<br>3. Máy chủ xác định tài khoản từ phiên, kiểm tra mật khẩu mới theo chính sách độ dài từ 8 đến 72 byte khi mã hóa UTF-8.<br>4. Máy chủ xác minh mật khẩu hiện tại và kiểm tra mật khẩu mới khác mật khẩu đang dùng.<br>5. Máy chủ lưu mật khẩu mới, bỏ trạng thái bắt buộc đổi mật khẩu, vô hiệu các phiên đã cấp trước đó và ghi nhật ký.<br>6. Máy chủ cấp phiên mới. Giao diện lưu phiên, đặt lại biểu mẫu, thông báo thành công và mở trang tổng quan. |
| Alternative Flows | **AF1. Chọn đăng xuất để đổi sau** (rẽ nhánh từ bước 1).<br>1. Người dùng chọn thoát trên trang đổi mật khẩu.<br>2. Giao diện thực hiện UC_TK03. Yêu cầu đổi mật khẩu vẫn áp dụng cho lần đăng nhập tiếp theo.<br>3. Kết thúc use case. |
| Exception | **E1. Biểu mẫu chưa hợp lệ** (bước 2). Giao diện đánh dấu trường lỗi và chưa gửi yêu cầu.<br>**E2. Phiên hoặc mật khẩu mới không hợp lệ** (bước 3). Máy chủ từ chối yêu cầu nếu phiên hết hiệu lực hoặc mật khẩu mới ngoài chính sách.<br>**E3. Sai mật khẩu hiện tại hoặc mật khẩu mới trùng mật khẩu cũ** (bước 4). Máy chủ trả lỗi nghiệp vụ và giữ nguyên mật khẩu. Giao diện hiển thị lý do để người dùng sửa. |
| Open Issues | Máy chủ có xử lý tự đổi mật khẩu cho người dùng đã đăng nhập. Biểu mẫu hiện chỉ được gắn ở trang đổi mật khẩu bắt buộc. |

- [changePassword()](../sequence-day-du/01-tai-khoan/UC_TK05-day-du.puml) · [`change-password-form.component.ts`](../../LMS-UI/src/app/shared/component-shared/change-password-form/change-password-form.component.ts#L88) → [`auth.service.ts`](../../LMS-UI/src/app/core/services/auth/auth.service.ts#L143) → [`AuthController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L71) · [Xem SVG](../xem-truoc/01-tai-khoan/UC_TK05-day-du.svg)

[Điểm vào Angular](../../LMS-UI/src/app/shared/component-shared/change-password-form/change-password-form.component.ts#L71) · [Xử lý máy chủ](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AuthController.java#L71) · [Tiếp tục đến tổng quan sau đổi mật khẩu](../../LMS-UI/src/app/auth/change-password/change-password.component.ts#L40)
