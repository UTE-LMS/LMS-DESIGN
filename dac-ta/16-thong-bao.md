# Thông báo thiếu liên kết CLO–PI

[Use Case phân hệ](../usecase/16-thong-bao.puml) · [SVG](../xem-truoc/16-thong-bao.svg) · [Sơ đồ đối chiếu theo lớp](../sequence-day-du/16-thong-bao/doi-chieu-theo-lop.puml) · [SVG](../xem-truoc/16-thong-bao/doi-chieu-theo-lop.svg)

## Khi nào hệ thống gửi thông báo?

1. Sau khi [nhập ghi danh hoặc thay đổi trạng thái ghi danh](10-ghi-danh.md), hệ thống xét lại lớp vừa thay đổi. Với tệp nhiều lớp, hệ thống chỉ xét mỗi lớp có dòng thành công một lần sau khi đã đếm lại sĩ số. Yêu cầu giữ nguyên trạng thái, xem trước tệp hoặc lô một lớp bị từ chối không kích hoạt đối chiếu.
2. Khi [nhập liên kết CLO–PI](06-de-cuong.md) thành công, hệ thống xét tất cả lớp dùng đề cương. Việc thêm hoặc xóa từng liên kết trong xử lý nghiệp vụ cũng có bước đối chiếu theo đề cương. Quản trị viên có thể chủ động đối chiếu dữ liệu cũ theo từng trang lớp. Việc tạo đề cương mới tự nó chưa phát thông báo.
3. Hệ thống bỏ qua lớp chưa gắn đề cương. Trong mỗi lớp còn lại, hệ thống chỉ đếm sinh viên đang ghi danh, chia theo phiên bản chương trình trên hồ sơ sinh viên. Hồ sơ không có phiên bản không được tính. Cùng một lớp có thể phát sinh cảnh báo cho nhiều phiên bản.
4. Với mỗi phiên bản, hệ thống kiểm tra liên kết giữa CLO của **đề cương đang gắn với lớp** và PI của **phiên bản chương trình của sinh viên**. Chỉ cần có một liên kết cho cặp này thì hệ thống không mở cảnh báo, kể cả khi một số CLO chưa được liên kết. Liên kết của đề cương cũ không thay thế liên kết của đề cương đang dùng.
5. Khi chưa có liên kết nào và xác định được khoa quản lý chương trình, hệ thống chọn mọi Quản trị viên đang hoạt động và Trưởng khoa, Phó khoa đang hoạt động của khoa đó. Một người giữ nhiều vai trò chỉ nhận một lần. Nếu không xác định được phiên bản, chương trình hoặc khoa, hệ thống bỏ qua việc tạo và cập nhật cho nhóm này.
6. Mỗi người nhận có tối đa một thông báo đang mở cho cùng lớp, đề cương và phiên bản. Khi đối chiếu lại, hệ thống cập nhật khoa, số sinh viên và thời điểm cập nhật, giữ nguyên thời điểm tạo và thời điểm đọc. Nếu chưa có thông báo mở, hệ thống tạo thông báo chưa đọc.
7. Hệ thống đánh dấu đã xử lý khi lớp chuyển sang đề cương khác, không còn sinh viên đang ghi danh thuộc phiên bản đó hoặc đã có liên kết. Việc người nhận mất quyền không tự đóng cảnh báo còn đúng. Nếu thiếu liên kết tái diễn sau khi đã đóng, hệ thống tạo thông báo mới.

**Ví dụ kiểm tra.** Lớp dùng đề cương mới có hai sinh viên học phiên bản A và một sinh viên học phiên bản B. Nếu chỉ B có liên kết, mỗi người nhận hợp lệ của A thấy một thông báo với số lượng hai. Một sinh viên A rút thì số lượng giảm còn một. Khi sinh viên A cuối cùng rút, thông báo chuyển sang đã xử lý. Người chưa đọc vẫn thấy thông báo này trong số chưa đọc.

## UC_TB01 – Theo dõi thông báo

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_TB01 |
| Name | Theo dõi thông báo |
| Goal | Nhận biết lớp cần bổ sung liên kết và phân biệt tình trạng đọc với tình trạng xử lý. |
| Actors | Quản trị viên, Trưởng khoa và Phó khoa. Mỗi người chỉ được truy cập thông báo gửi cho mình. Trưởng khoa và Phó khoa còn phải thuộc đúng khoa ghi trên thông báo. |
| Pre-conditions | Người dùng đã đăng nhập. Lãnh đạo khoa phải có khoa quản lý. |
| Post-conditions | Hệ thống hiển thị danh sách theo bộ lọc và số chưa đọc của người nhận. Mở trang không làm thay đổi trạng thái đọc. |
| Main Flow | 1. Người dùng vào khu vực quản lý. Hệ thống hiển thị mục Thông báo kèm tổng số chưa đọc, tính cả thông báo đã xử lý.<br>2. Người dùng mở mục Thông báo. Hệ thống xác định người nhận và phạm vi khoa, lấy trang đầu gồm tối đa 20 thông báo theo thời điểm tạo mới nhất trước.<br>3. Hệ thống tra cứu mã lớp, mã học phần và phiên bản đề cương, mã hoặc tên chương trình và phiên bản tương ứng.<br>4. Hệ thống hiển thị tiêu đề, nội dung, lớp, đề cương, phiên bản chương trình, số sinh viên ảnh hưởng, ngày giờ tạo và tình trạng đọc, xử lý.<br>5. Người dùng chọn lọc theo đã đọc hoặc chưa đọc và đang xử lý hoặc đã xử lý. Hệ thống kết hợp các điều kiện, trở về trang đầu và cho chuyển trang trong kết quả. |
| Alternative Flows | **AF1: Không có kết quả** (Rẽ nhánh từ bước 2 của Main Flow)<br>1. Hệ thống hiển thị danh sách trống và gợi ý đổi bộ lọc.<br>2. Quay lại bước 5 của Main Flow.<br>**AF2: Thiếu thông tin mô tả** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Thông tin nào không tra cứu được sẽ được thay bằng mã định danh tương ứng.<br>2. Quay lại bước 4 của Main Flow.<br>**AF3: Quay lại cửa sổ làm việc** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Nếu phiên không đổi, hệ thống tải lại danh sách và số chưa đọc. Nếu đổi phiên, hệ thống xóa nội dung cũ và đưa người dùng về trang tổng quan. Kết thúc use case. |
| Exception | **E1. Không còn quyền truy cập** (bước 2). Nếu phiên đăng nhập hết hạn hoặc người dùng không còn quyền, giao diện xóa danh sách và chi tiết đang hiển thị, báo lỗi và yêu cầu cập nhật số chưa đọc.<br>**E2. Không đếm được thông báo** (bước 1). Nếu yêu cầu đếm thất bại, giao diện ẩn số đếm và vẫn cho người có quyền mở danh sách.<br>**E3. Không tải được danh sách** (bước 2). Nếu không lấy được dữ liệu, hệ thống hiện lỗi và cho phép thử lại. |
| Open Issues | Không có. |

**Tiêu chí nghiệm thu**

- **AC-TB01-1.** Giảng viên chỉ có quyền giảng dạy không thấy mục Thông báo. Quản trị viên không thấy bản thông báo gửi riêng cho người khác.
- **AC-TB01-2.** Bộ lọc chưa đọc và đã xử lý chỉ trả về thông báo thỏa đồng thời hai điều kiện. Bộ đếm vẫn tính tất cả thông báo chưa đọc của người nhận.

[Sequence – Theo dõi thông báo](../sequence-day-du/16-thong-bao/UC_TB01-day-du.puml) · [SVG](../xem-truoc/16-thong-bao/UC_TB01-day-du.svg) · [Số thông báo chưa đọc](../sequence-day-du/16-thong-bao/so-chua-doc.puml) · [SVG](../xem-truoc/16-thong-bao/so-chua-doc.svg)

## UC_TB02 – Đánh dấu đã đọc

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_TB02 |
| Name | Đánh dấu đã đọc |
| Goal | Ghi nhận người nhận đã đọc cảnh báo mà vẫn theo dõi được việc bổ sung liên kết. |
| Actors | Quản trị viên, Trưởng khoa và Phó khoa. Mỗi người chỉ được truy cập thông báo gửi cho mình. Trưởng khoa và Phó khoa còn phải thuộc đúng khoa ghi trên thông báo. |
| Pre-conditions | Người dùng đã mở danh sách và có thông báo chưa đọc. |
| Post-conditions | Chỉ bản thông báo của người thao tác có thời điểm đọc. Trạng thái xử lý và số sinh viên không thay đổi. |
| Main Flow | 1. Người dùng chọn Đánh dấu đã đọc trên thông báo chưa đọc. Giao diện tạm ngăn gửi yêu cầu đánh dấu tiếp theo.<br>2. Hệ thống kiểm tra quyền, tính hợp lệ của mã thông báo, người nhận và phạm vi khoa.<br>3. Hệ thống kiểm tra thời điểm đọc. Khi thông báo chưa được đọc, hệ thống ghi thời điểm hiện tại và lưu thay đổi.<br>4. Giao diện cập nhật số chưa đọc và tải lại danh sách theo trang và bộ lọc hiện tại. |
| Alternative Flows | **AF1: Thông báo đã được đọc ở cửa sổ khác** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống giữ nguyên thời điểm đọc đầu tiên và không ghi lại.<br>2. Quay lại bước 4 của Main Flow.<br>**AF2: Đang lọc chưa đọc** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Thông báo vừa đọc không còn trong kết quả lọc. Kết thúc use case. |
| Exception | **E1. Không còn quyền truy cập** (bước 2). Nếu phiên đăng nhập hết hạn hoặc người dùng không còn quyền, giao diện xóa danh sách và chi tiết đang hiển thị, báo lỗi và yêu cầu cập nhật số chưa đọc.<br>**E2. Không tìm thấy thông báo** (bước 2). Nếu thông báo không tồn tại hoặc thuộc người nhận khác, hệ thống báo không tìm thấy và không cung cấp thông tin người nhận.<br>**E3. Không ghi được thay đổi** (bước 3). Nếu lưu thất bại, giao diện báo lỗi và cho phép thao tác lại. |
| Open Issues | Không có. |

**Tiêu chí nghiệm thu**

- **AC-TB02-1.** Đọc một thông báo đang xử lý không đóng thông báo và không giảm số chưa đọc của người nhận khác.
- **AC-TB02-2.** Đọc lại không thay đổi thời điểm đọc đầu tiên.

[Sequence – Đánh dấu đã đọc](../sequence-day-du/16-thong-bao/UC_TB02-day-du.puml) · [SVG](../xem-truoc/16-thong-bao/UC_TB02-day-du.svg)

## UC_TB03 – Xem sinh viên ảnh hưởng

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_TB03 |
| Name | Xem sinh viên ảnh hưởng |
| Goal | Xác định sinh viên hiện còn ghi danh trong lớp thuộc phiên bản chương trình ghi trên thông báo. |
| Actors | Quản trị viên, Trưởng khoa và Phó khoa. Mỗi người chỉ được truy cập thông báo gửi cho mình. Trưởng khoa và Phó khoa còn phải thuộc đúng khoa ghi trên thông báo. |
| Pre-conditions | Người dùng mở được thông báo đang xử lý hoặc đã xử lý. |
| Post-conditions | Hệ thống chỉ hiển thị danh sách hiện tại. Việc xem không đánh dấu đã đọc hoặc đã xử lý. |
| Main Flow | 1. Người dùng chọn Xem sinh viên ảnh hưởng. Hệ thống mở phần chi tiết từ trang đầu.<br>2. Hệ thống kiểm tra mã thông báo, người nhận và phạm vi khoa.<br>3. Hệ thống lấy các lượt đang ghi danh của lớp, đọc hồ sơ sinh viên và giữ lại hồ sơ có đúng phiên bản chương trình trên thông báo.<br>4. Hệ thống sắp xếp tăng dần theo mã sinh viên, trả tổng số phù hợp và tối đa 20 sinh viên trên trang. Giao diện hiển thị mã sinh viên và họ tên.<br>5. Người dùng xem các trang tiếp theo nếu có rồi đóng danh sách. |
| Alternative Flows | **AF1: Không còn sinh viên phù hợp** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống thông báo danh sách hiện tại trống. Người dùng đóng phần chi tiết. Kết thúc use case.<br>**AF2: Chọn thông báo khác** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Hệ thống ngừng tải danh sách cũ, xóa nội dung trước đó và đặt lại trang đầu.<br>2. Quay lại bước 2 của Main Flow với thông báo mới. |
| Exception | **E1. Không còn quyền truy cập** (bước 2). Nếu phiên đăng nhập hết hạn hoặc người dùng không còn quyền, giao diện xóa danh sách và chi tiết đang hiển thị, báo lỗi và yêu cầu cập nhật số chưa đọc.<br>**E2. Không tìm thấy thông báo** (bước 2). Nếu thông báo không tồn tại hoặc thuộc người nhận khác, hệ thống báo không tìm thấy và không cung cấp thông tin người nhận.<br>**E3. Lỗi tải chi tiết** (bước 4). Nếu không lấy được danh sách, hệ thống hiển thị lỗi tại phần chi tiết và cho phép thử lại. |
| Open Issues | Không có. |

**Tiêu chí nghiệm thu**

- **AC-TB03-1.** Sinh viên đã rút hoặc thuộc phiên bản khác không xuất hiện.
- **AC-TB03-2.** Thông báo đã xử lý vẫn mở được danh sách theo ghi danh hiện tại. Số dòng có thể khác số ghi trên thông báo.

[Sequence – Xem sinh viên ảnh hưởng](../sequence-day-du/16-thong-bao/UC_TB03-day-du.puml) · [SVG](../xem-truoc/16-thong-bao/UC_TB03-day-du.svg)

## UC_TB04 – Đồng bộ thông báo theo trang lớp

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_TB04 |
| Name | Đồng bộ thông báo theo trang lớp |
| Goal | Kiểm tra dữ liệu lớp đã tồn tại để bổ sung hoặc đóng các cảnh báo theo tình hình hiện tại. |
| Actors | Quản trị viên. |
| Pre-conditions | Quản trị viên đã đăng nhập và có quyền gửi yêu cầu đồng bộ. |
| Post-conditions | Hệ thống đối chiếu các lớp trên trang được yêu cầu và trả tiến độ theo số lớp. |
| Main Flow | 1. Quản trị viên yêu cầu đồng bộ một trang lớp. Nếu không chỉ định, hệ thống bắt đầu từ trang đầu với 20 lớp.<br>2. Hệ thống kiểm tra quyền và giới hạn phân trang. Số thứ tự trang bắt đầu từ 0, mỗi trang từ 1 đến 100 lớp.<br>3. Hệ thống lấy các lớp theo thứ tự mã định danh tăng dần, lần lượt đối chiếu từng lớp theo quy tắc ở đầu đặc tả.<br>4. Hệ thống trả số trang đang xét, số lớp đã duyệt trên trang, tổng số lớp, tổng số trang và cho biết đã đến trang cuối hay chưa. |
| Alternative Flows | **AF1: Còn trang tiếp theo** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Quản trị viên gửi yêu cầu mới cho trang kế tiếp.<br>2. Quay lại bước 2 của Main Flow.<br>**AF2: Trang không có lớp** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống không thay đổi thông báo và ghi nhận số lớp đã duyệt bằng 0.<br>2. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Thiếu quyền** (bước 2). Nếu người yêu cầu không phải Quản trị viên, hệ thống từ chối trước khi đọc danh sách lớp.<br>**E2. Phân trang không hợp lệ** (bước 2). Nếu số trang âm hoặc số lớp mỗi trang ngoài giới hạn, hệ thống từ chối yêu cầu. |
| Open Issues | Chức năng hiện chỉ tiếp nhận yêu cầu trực tiếp ở máy chủ. Màn hình thông báo chưa có nút đồng bộ. |

**Tiêu chí nghiệm thu**

- **AC-TB04-1.** Đồng bộ hai lần cùng một trang khi dữ liệu không đổi không tạo thêm cảnh báo mở cho cùng người nhận.
- **AC-TB04-2.** Số lớp đã duyệt tính cả lớp không cần tạo thông báo. Trưởng khoa và Phó khoa không được đồng bộ.

[Sequence – Đồng bộ thông báo theo trang lớp](../sequence-day-du/16-thong-bao/UC_TB04-day-du.puml) · [SVG](../xem-truoc/16-thong-bao/UC_TB04-day-du.svg)

## Đối chiếu mã nguồn

- [Thanh quản lý](../../LMS-UI/src/app/layout/mng/management-header/management-header.component.ts) · [Danh sách và chi tiết](../../LMS-UI/src/app/mng/notifications/notifications.component.ts) · [Dịch vụ giao diện](../../LMS-UI/src/app/core/services/notification/notification.service.ts)
- [Tiếp nhận yêu cầu](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CoverageNotificationController.java) · [Phân quyền và xử lý](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CoverageNotificationServiceImpl.java) · [Truy vấn theo bộ lọc](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/repository/impl/CoverageNotificationRepositoryCustomImpl.java)
- [Đối chiếu thông báo](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CoverageNotificationReconciler.java) · [Nhập ghi danh](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/EnrollmentImportHelper.java) · [Rút và ghi danh lại](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/EnrollmentServiceImpl.java) · [Liên kết CLO–PI](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CloPiLinkServiceImpl.java)
