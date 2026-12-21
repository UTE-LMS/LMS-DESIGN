# Quản lý chương trình đào tạo

[Use Case phân hệ](../usecase/04-ctdt.puml) · [Xem sơ đồ](../xem-truoc/04-ctdt.svg)

## UC_CT01 – Tra cứu chương trình đào tạo

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT01 |
| Name | Tra cứu chương trình đào tạo |
| Goal | Tìm chương trình đào tạo để xem thông tin danh mục hoặc chọn chương trình trước khi làm việc với phiên bản. |
| Actors | Quản trị viên, Trưởng khoa và Phó khoa dùng trang quản lý chương trình. Người dùng đã đăng nhập có thể tra cứu danh mục qua màn hình khung chương trình theo quyền vào màn hình. |
| Pre-conditions | Người dùng có phiên hợp lệ. Để xem mục quản lý chương trình, người dùng có một trong các vai trò quản trị hoặc lãnh đạo khoa. |
| Post-conditions | Giao diện hiển thị mã, tên, trình độ, văn bằng và khoa quản lý của các chương trình trong trang đã tải. Thao tác chỉ đọc dữ liệu. |
| Main Flow | 1. Người dùng mở trang chương trình đào tạo hoặc mở danh mục để chọn chương trình trong màn hình khung.<br>2. Giao diện yêu cầu danh sách theo trang. Nếu người dùng chỉ có vai trò lãnh đạo khoa và tài khoản có khoa, giao diện truyền khoa đó làm điều kiện tra cứu.<br>3. Máy chủ kiểm tra phân trang. Nếu có điều kiện lọc, hệ thống đếm các bản ghi phù hợp rồi lấy dữ liệu cho trang. Nếu không có điều kiện, máy chủ đọc trang từ danh mục.<br>4. Máy chủ sắp kết quả theo mã chương trình và trả dữ liệu cùng thông tin phân trang.<br>5. Giao diện hiển thị danh sách để người dùng tra cứu hoặc chọn chương trình. |
| Alternative Flows | **AF1. Đọc theo định danh** (tương tác riêng sau bước 5).<br>1. Một màn hình cần thông tin của chương trình đã chọn gửi yêu cầu tra cứu chi tiết.<br>2. Hệ thống kiểm tra định danh, đọc chương trình và trả thông tin. Kết thúc use case. |
| Exception | **E1. Phân trang hoặc định danh khoa sai** (bước 3). Hệ thống từ chối yêu cầu không hợp lệ.<br>**E2. Không đọc được danh mục** (bước 3 hoặc 4). Giao diện báo lỗi tải dữ liệu.<br>**E3. Chương trình không tồn tại** (AF1, bước 2). Hệ thống báo không tìm thấy. |
| Open Issues | Việc giới hạn vai trò vào trang quản lý và việc lọc theo khoa trên danh mục là hai cơ chế riêng. Hai API đọc của chương trình không áp một ràng buộc khoa bắt buộc ở điểm tiếp nhận yêu cầu. |

Sequence và mã nguồn

- [getPrograms()](../sequence-day-du/04-ctdt/UC_CT01-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT01-day-du.svg) · [`list-curriculum-versions.component.ts`](../../LMS-UI/src/app/mng/curriculum/list-curriculum-versions/list-curriculum-versions.component.ts#L133) → [`program.service.ts`](../../LMS-UI/src/app/core/services/program/program.service.ts#L22) → [`ProgramController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramController.java#L39)
- [getPrograms() · danh mục phân trang](../sequence-day-du/04-ctdt/UC_CT01-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT01-day-du.svg) · [list-programs.component.ts](../../LMS-UI/src/app/mng/programs/list-programs/list-programs.component.ts#L70) → [ProgramServiceImpl.java](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ProgramServiceImpl.java)
- [getProgramById()](../sequence-day-du/04-ctdt/UC_CT01-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT01-day-du.svg) · [`program.service.ts`](../../LMS-UI/src/app/core/services/program/program.service.ts#L49) → [`ProgramController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramController.java#L63)

## UC_CT02 – Tạo chương trình đào tạo

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT02 |
| Name | Tạo chương trình đào tạo |
| Goal | Thêm chương trình vào danh mục và xác định khoa chủ quản trước khi nhập phiên bản. |
| Actors | Quản trị viên, Trưởng khoa hoặc Phó khoa. Lãnh đạo khoa chỉ tạo trong khoa của mình. |
| Pre-conditions | Người dùng đã đăng nhập, có quyền tạo và khoa chủ quản tồn tại, đang hoạt động. |
| Post-conditions | Chương trình mới được lưu với mã duy nhất và có nhật ký tạo. Phiên bản chương trình chỉ có sau khi thực hiện thao tác riêng. |
| Main Flow | 1. Người dùng chọn thêm chương trình đào tạo.<br>2. Người dùng nhập mã, tên, trình độ và văn bằng nếu có. Quản trị viên chọn khoa chủ quản.<br>3. Giao diện kiểm tra biểu mẫu và gửi thông tin.<br>4. Máy chủ xác định quyền và khoa đích, chuẩn hóa mã rồi kiểm tra mã chưa được sử dụng.<br>5. Máy chủ kiểm tra khoa đang hoạt động, tạo bản ghi chương trình và ghi nhật ký.<br>6. Giao diện báo thành công, đóng biểu mẫu và tải lại danh sách. |
| Alternative Flows | **AF1. Lãnh đạo khoa không gửi khoa chủ quản** (rẽ nhánh từ bước 4).<br>1. Máy chủ dùng khoa đã gán cho tài khoản làm khoa chủ quản.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Không có quyền trên khoa** (bước 4). Hệ thống từ chối khi lãnh đạo khoa yêu cầu tạo cho khoa khác hoặc chưa được gán khoa.<br>**E2. Mã đã được dùng** (bước 4 hoặc 5). Hệ thống từ chối tạo, kể cả khi trùng lúc lưu.<br>**E3. Thiếu khoa, khoa không tồn tại hoặc đã bị khóa** (bước 4 hoặc 5). Hệ thống báo lỗi và giữ biểu mẫu. |
| Open Issues | Không có. |

Sequence và mã nguồn

- [createProgram()](../sequence-day-du/04-ctdt/UC_CT02-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT02-day-du.svg) · [`list-programs.component.ts`](../../LMS-UI/src/app/mng/programs/list-programs/list-programs.component.ts#L229) → [`program.service.ts`](../../LMS-UI/src/app/core/services/program/program.service.ts#L53) → [`ProgramController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramController.java#L75)

## UC_CT03 – Cập nhật chương trình đào tạo

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT03 |
| Name | Cập nhật chương trình đào tạo |
| Goal | Sửa thông tin chương trình trong phạm vi được phép và bảo toàn nội dung gốc đã gắn với phiên bản ban hành. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa được sửa chương trình của khoa mình và không có quyền chuyển khoa chủ quản. |
| Pre-conditions | Chương trình đã tồn tại và người dùng có quyền quản lý chương trình đó. |
| Post-conditions | Thay đổi hợp lệ được lưu và ghi nhật ký. Mã, tên, trình độ và văn bằng được bảo toàn nếu chương trình đã có phiên bản đang áp dụng hoặc đã lưu trữ. |
| Main Flow | 1. Người dùng chọn sửa chương trình trên danh sách.<br>2. Giao diện điền thông tin của dòng đang chọn. Người dùng cập nhật các trường có quyền sửa và chọn lưu.<br>3. Máy chủ xác định chương trình và kiểm tra quyền, gồm quyền thay đổi khoa chủ quản nếu yêu cầu có gửi khoa.<br>4. Nếu mã, tên, trình độ hoặc văn bằng thay đổi, máy chủ kiểm tra tình trạng ban hành của các phiên bản. Nếu mã thay đổi, máy chủ kiểm tra trùng mã.<br>5. Máy chủ kiểm tra khoa mới nếu có, lưu dữ liệu và ghi nhật ký.<br>6. Giao diện thông báo kết quả và làm mới danh sách. |
| Alternative Flows | **AF1. Giữ nguyên nội dung gốc** (rẽ nhánh từ bước 4).<br>1. Máy chủ bỏ qua kiểm tra chặn sửa bốn trường gốc vì các giá trị đó không đổi.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Chương trình không tồn tại hoặc không được phép quản lý** (bước 3). Hệ thống từ chối cập nhật.<br>**E2. Thay đổi thông tin gốc sau khi ban hành** (bước 4). Máy chủ từ chối nếu đã có phiên bản đang áp dụng hoặc đã lưu trữ.<br>**E3. Mã trùng hoặc khoa không hợp lệ** (bước 4 hoặc 5). Hệ thống báo lỗi và giữ dữ liệu cũ. |
| Open Issues | Không có. |

Sequence và mã nguồn

- [updateProgram()](../sequence-day-du/04-ctdt/UC_CT03-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT03-day-du.svg) · [`list-programs.component.ts`](../../LMS-UI/src/app/mng/programs/list-programs/list-programs.component.ts#L228) → [`program.service.ts`](../../LMS-UI/src/app/core/services/program/program.service.ts#L57) → [`ProgramController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramController.java#L86)

## UC_CT04 – Tra cứu phiên bản chương trình

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT04 |
| Name | Tra cứu phiên bản chương trình |
| Goal | Xem các phiên bản của chương trình, khóa áp dụng, trạng thái và số chuẩn đầu ra, chỉ báo có trong phiên bản. |
| Actors | Người dùng đã đăng nhập và được vào màn hình khung chương trình. |
| Pre-conditions | Người dùng đã mở danh mục phiên bản. Chương trình được chọn phải có định danh hợp lệ. |
| Post-conditions | Danh sách phiên bản được hiển thị theo trang. Chi tiết cho biết chương trình chủ quản, số tín chỉ, thời gian đào tạo, khóa áp dụng, trạng thái và số PLO, PI. |
| Main Flow | 1. Người dùng mở màn hình khung chương trình.<br>2. Giao diện tải danh mục chương trình và chọn chương trình theo đường dẫn nếu nằm trong danh sách. Nếu không, giao diện chọn mục đầu tiên khi có dữ liệu.<br>3. Người dùng xem hoặc đổi chương trình đang chọn. Giao diện yêu cầu danh sách phiên bản theo chương trình và trang.<br>4. Máy chủ lấy các phiên bản, đọc thông tin chương trình chủ quản và đếm số PLO, PI cho những phiên bản trong trang.<br>5. Giao diện hiển thị danh sách. Khi người dùng mở một phiên bản, hệ thống đọc chi tiết cùng số PLO, PI tương ứng. |
| Alternative Flows | **AF1. Chưa chọn được chương trình** (rẽ nhánh từ bước 2 hoặc 3).<br>1. Giao diện hiển thị danh sách phiên bản trống.<br>2. Kết thúc use case. |
| Exception | **E1. Yêu cầu phân trang hoặc bộ lọc không hợp lệ** (bước 3 hoặc 4). Máy chủ từ chối yêu cầu.<br>**E2. Không tải được danh sách** (bước 4). Giao diện báo lỗi.<br>**E3. Phiên bản đã chọn không tồn tại** (bước 5). Hệ thống báo không tìm thấy. |
| Open Issues | API danh sách còn nhận bộ lọc khoa, khóa áp dụng, trạng thái hoặc từ khóa. Màn hình danh sách phiên bản gửi chương trình đã chọn và thông tin phân trang. |

Sequence và mã nguồn

- [getProgramVersions()](../sequence-day-du/04-ctdt/UC_CT04-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT04-day-du.svg) · [`list-curriculum-versions.component.ts`](../../LMS-UI/src/app/mng/curriculum/list-curriculum-versions/list-curriculum-versions.component.ts#L159) → [`program-version.service.ts`](../../LMS-UI/src/app/core/services/program/program-version.service.ts#L34) → [`ProgramVersionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramVersionController.java#L56)
- [getProgramVersionById()](../sequence-day-du/04-ctdt/UC_CT04-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT04-day-du.svg) · [`detail-curriculum-version.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/detail-curriculum-version.component.ts#L201) → [`program-version.service.ts`](../../LMS-UI/src/app/core/services/program/program-version.service.ts#L65) → [`ProgramVersionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramVersionController.java#L82)

## UC_CT05 – Nhập phiên bản chương trình

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT05 |
| Name | Nhập phiên bản chương trình |
| Goal | Tạo hoặc nhập lại nội dung một phiên bản từ tệp chuẩn đầu ra chương trình, chỉ báo thực hiện và mã học phần liên quan. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa thực hiện trên chương trình do khoa mình quản lý. |
| Pre-conditions | Đã chọn chương trình, mã phiên bản và tệp đúng mẫu. Số tín chỉ, số năm đào tạo và khóa áp dụng là thông tin bổ sung nếu có. |
| Post-conditions | Xem trước chỉ trả dữ liệu đối chiếu. Khi xác nhận, hệ thống lưu phiên bản, PLO, PI và các liên kết học phần tìm được, lưu trữ các phiên bản đang áp dụng khác và ghi nhật ký nhập. Phiên bản tạo mới ở trạng thái đang áp dụng. |
| Main Flow | 1. Người dùng mở chức năng nhập, nhập mã phiên bản và thông tin áp dụng rồi chọn tệp.<br>2. Người dùng yêu cầu xem trước. Hệ thống kiểm tra chương trình, mã phiên bản và cấu trúc tệp, kiểm tra PLO, PI, ngưỡng đạt và tổng trọng số PI của từng PLO.<br>3. Giao diện hiển thị PLO, PI và cảnh báo về mã học phần không tìm thấy. Bước xem trước chưa ghi dữ liệu.<br>4. Người dùng chọn xác nhận. Máy chủ đọc lại tệp, xác thực dữ liệu, tạo phiên bản hoặc nạp lại phiên bản cùng mã còn được phép nhập.<br>5. Máy chủ lưu trữ các phiên bản đang áp dụng khác, lưu PLO trước để xác định PLO cha của PI, rồi lưu PI và liên kết học phần hợp lệ trong cùng giao dịch.<br>6. Hệ thống ghi nhật ký và trả số lượng cùng nội dung đã nhập. Giao diện làm mới danh sách và hiển thị bước nhập khung học phần nếu người dùng muốn tiếp tục. |
| Alternative Flows | **AF1. Tải mẫu** (rẽ nhánh từ bước 1).<br>1. Người dùng chọn CSV hoặc Excel. Mẫu Excel có trang PLO và PI riêng.<br>2. Người dùng tải mẫu và chuẩn bị dữ liệu. Quay lại bước 1 của Main Flow.<br>**AF2. Nhập lại cùng mã phiên bản chưa lưu trữ** (rẽ nhánh từ bước 4).<br>1. Máy chủ xóa PLO, PI và liên kết học phần cũ của phiên bản đó.<br>2. Hệ thống cập nhật các thông tin bổ sung được gửi và giữ trạng thái hiện tại của phiên bản.<br>3. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Tệp hoặc dữ liệu không hợp lệ** (bước 2 hoặc 4). Máy chủ từ chối khi tệp trống, thiếu cột, PLO hoặc PI không hợp lệ, ngưỡng hoặc trọng số sai, hoặc tổng trọng số PI của một PLO không bằng 100% trong sai số cho phép.<br>**E2. Phiên bản đã lưu trữ** (bước 2 hoặc 4). Hệ thống yêu cầu dùng mã phiên bản khác.<br>**E3. Chương trình không còn tồn tại hoặc người dùng mất quyền** (bước 2 hoặc 4). Máy chủ từ chối yêu cầu.<br>**E4. Ghi dữ liệu thất bại** (bước 5). Giao dịch nhập không hoàn tất và giao diện báo lỗi. |
| Open Issues | Thông báo sau nhập trên giao diện luôn ghi “Đang áp dụng”. Máy chủ giữ nguyên trạng thái khi nhập lại một bản nháp cùng mã. |

Sequence và mã nguồn

- [getImportTemplateCsv()](../sequence-day-du/04-ctdt/UC_CT05-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT05-day-du.svg) · [`program-version.service.ts`](../../LMS-UI/src/app/core/services/program/program-version.service.ts#L71) → [`ProgramVersionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramVersionController.java#L95)
- [previewImportProgramCsv() · xem trước](../sequence-day-du/04-ctdt/UC_CT05-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT05-day-du.svg) · [`program-version.service.ts`](../../LMS-UI/src/app/core/services/program/program-version.service.ts#L91) → [`ProgramVersionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramVersionController.java#L121)
- [importProgramCsv() · xác nhận nhập](../sequence-day-du/04-ctdt/UC_CT05-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT05-day-du.svg) · [`program-version.service.ts`](../../LMS-UI/src/app/core/services/program/program-version.service.ts#L79) → [`ProgramVersionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramVersionController.java#L121)

[Điều phối nhập trên Angular](../../LMS-UI/src/app/mng/curriculum/curriculum-version-import-modal/curriculum-import.controller.ts#L173) · [Xử lý nhập trên backend](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ProgramImportServiceImpl.java#L65)

## UC_CT06 – Khóa phiên bản chương trình

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT06 |
| Name | Khóa phiên bản chương trình |
| Goal | Đưa một phiên bản đang áp dụng sang trạng thái lưu trữ để ngừng dùng làm phiên bản đang áp dụng. |
| Actors | Quản trị viên. Trưởng khoa và Phó khoa thực hiện trên phiên bản của chương trình do khoa mình quản lý. |
| Pre-conditions | Phiên bản đã tồn tại và đang áp dụng trên giao diện. |
| Post-conditions | Phiên bản được lưu ở trạng thái đã lưu trữ. Hệ thống ghi nhật ký thay đổi trạng thái. Người dùng vẫn có thể tra cứu phiên bản. |
| Main Flow | 1. Người dùng chọn khóa phiên bản tại danh sách hoặc trang chi tiết.<br>2. Giao diện kiểm tra quyền, trạng thái và yêu cầu xác nhận.<br>3. Người dùng xác nhận khóa.<br>4. Máy chủ kiểm tra quyền trên phiên bản, chuyển yêu cầu khóa thành yêu cầu lưu trữ và kiểm tra trạng thái hiện tại.<br>5. Máy chủ lưu trạng thái mới, ghi nhật ký và dựng thông tin phiên bản sau thay đổi.<br>6. Giao diện báo đã khóa và tải lại dữ liệu. |
| Alternative Flows | Không có. |
| Exception | **E1. Phiên bản không còn tồn tại hoặc vượt phạm vi quyền** (bước 4). Máy chủ từ chối khóa.<br>**E2. Phiên bản đang là bản nháp** (bước 4). Máy chủ từ chối chuyển thẳng từ bản nháp sang lưu trữ. |
| Open Issues | Giao diện chỉ cho xác nhận từ trạng thái đang áp dụng. Máy chủ chấp nhận cập nhật nếu trạng thái đích đã trùng trạng thái hiện tại. |

Sequence và mã nguồn

- [lockProgramVersion()](../sequence-day-du/04-ctdt/UC_CT06-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT06-day-du.svg) · [`detail-curriculum-version.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/detail-curriculum-version.component.ts#L180) → [`program-version.service.ts`](../../LMS-UI/src/app/core/services/program/program-version.service.ts#L126) → [`ProgramVersionController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ProgramVersionController.java#L163)

## UC_CT08 – Tra cứu PLO và PI

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_CT08 |
| Name | Tra cứu PLO và PI |
| Goal | Đọc chuẩn đầu ra chương trình và các chỉ báo thực hiện của phiên bản để đối chiếu nội dung và liên kết giữa chúng. |
| Actors | Người dùng đã đăng nhập và được mở chi tiết phiên bản chương trình. |
| Pre-conditions | Phiên bản tồn tại. Khi yêu cầu chi tiết, PLO hoặc PI phải thuộc đúng phiên bản được chỉ định. |
| Post-conditions | Giao diện hiển thị các PLO và PI đã lưu, gồm nội dung và cấu hình đo lường hiện có. Thao tác chỉ đọc. |
| Main Flow | 1. Người dùng mở chi tiết phiên bản.<br>2. Giao diện tải danh sách PLO và PI của phiên bản.<br>3. Máy chủ kiểm tra định danh và sự tồn tại của phiên bản, truy vấn từng danh sách theo thứ tự mã.<br>4. Máy chủ chuyển đổi từng bản ghi thành dữ liệu phản hồi. Giao diện trình bày PLO, PI và mối liên hệ của chúng trong cấu trúc phiên bản. |
| Alternative Flows | **AF1. Tra cứu chi tiết một mục** (tương tác riêng sau bước 4).<br>1. Bên gọi yêu cầu một PLO hoặc PI theo định danh phiên bản và định danh mục.<br>2. Máy chủ tìm mục trong đúng phiên bản và trả dữ liệu chi tiết. Kết thúc use case. |
| Exception | **E1. Phiên bản hoặc mục không tồn tại** (bước 3 hoặc AF1, bước 2). Máy chủ báo không tìm thấy, kể cả khi mục được yêu cầu thuộc phiên bản khác.<br>**E2. Định danh không hợp lệ** (bước 3 hoặc AF1, bước 2). Máy chủ từ chối yêu cầu. |
| Open Issues | Màn hình chi tiết gọi các API danh sách. Sequence đọc từng PLO hoặc PI bắt đầu tại service Angular nếu chưa có màn hình gọi riêng. |

Sequence và mã nguồn

- [getPlos()](../sequence-day-du/04-ctdt/UC_CT08-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT08-day-du.svg) · [`detail-curriculum-version.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/detail-curriculum-version.component.ts#L214) → [`plo-pi.service.ts`](../../LMS-UI/src/app/core/services/program/plo-pi.service.ts#L19) → [`PloController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/PloController.java#L24)
- [getPlo()](../sequence-day-du/04-ctdt/UC_CT08-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT08-day-du.svg) · [`plo-pi.service.ts`](../../LMS-UI/src/app/core/services/program/plo-pi.service.ts#L23) → [`PloController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/PloController.java#L34)
- [getPis()](../sequence-day-du/04-ctdt/UC_CT08-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT08-day-du.svg) · [`detail-curriculum-version.component.ts`](../../LMS-UI/src/app/mng/curriculum/detail-curriculum-version/detail-curriculum-version.component.ts#L215) → [`plo-pi.service.ts`](../../LMS-UI/src/app/core/services/program/plo-pi.service.ts#L29) → [`PiController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/PiController.java#L24)
- [getPi()](../sequence-day-du/04-ctdt/UC_CT08-day-du.puml) · [SVG](../xem-truoc/04-ctdt/UC_CT08-day-du.svg) · [`plo-pi.service.ts`](../../LMS-UI/src/app/core/services/program/plo-pi.service.ts#L33) → [`PiController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/PiController.java#L34)
