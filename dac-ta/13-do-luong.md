# Đo lường chuẩn đầu ra và truy vết

## UC_DL01 – Khởi chạy đo lường

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DL01 |
| Name | Khởi chạy đo lường |
| Goal | Đo mức đạt chuẩn đầu ra học phần (CLO), chỉ số đánh giá (PI) và chuẩn đầu ra chương trình đào tạo (PLO) trong phạm vi đã chọn. Người dùng có thể theo dõi tiến độ khi phép đo chưa hoàn tất. |
| Actors | Quản trị viên được đo trên toàn hệ thống. Trưởng khoa và Phó khoa được đo theo lớp hoặc phiên bản chương trình đào tạo thuộc phạm vi quản lý. Giảng viên chỉ được đo theo lớp mình phụ trách. |
| Pre-conditions | Người dùng đã đăng nhập. Khi đo theo lớp, người dùng phải chọn ít nhất một lớp. Khi đo theo chương trình, lãnh đạo khoa phải chọn phiên bản được phép xem. Mỗi lớp cần có đề cương và các chuẩn cần có ngưỡng đạt, trọng số hợp lệ để hoàn tất phép đo. |
| Post-conditions | Hệ thống ghi nhận người thực hiện, phạm vi, thời điểm bắt đầu và trạng thái của lượt đo. Khi thành công, hệ thống lưu kết quả cá nhân, kết quả tổng hợp, thông tin đối chiếu dữ liệu nguồn và nhật ký đo lường. Khi thất bại, hệ thống ghi nhận lý do và thời điểm kết thúc nếu còn khả năng lưu dữ liệu. |
| Main Flow | 1. Người dùng chọn phạm vi, lớp, phiên bản chương trình và học kỳ phù hợp, xác định đây có phải lượt đo chính thức hay không rồi yêu cầu đo. Giảng viên chỉ được chọn lớp và không chọn phiên bản chương trình.<br>2. Khi đo theo lớp, hệ thống kiểm tra đủ các lớp đã chọn. Khi đo theo chương trình, hệ thống ưu tiên danh sách lớp chỉ định, sau đó đến các lớp thuộc phiên bản đã chọn. Nếu không có cả hai điều kiện, hệ thống xét toàn bộ lớp. Hệ thống tiếp tục lọc theo học kỳ và học phần nếu có yêu cầu.<br>3. Hệ thống kiểm tra quyền trên từng lớp và phiên bản. Giảng viên phải có quyền xem hoặc cập nhật từng lớp. Lãnh đạo khoa phải được xem các lớp khi đo theo lớp và được xem phiên bản nếu có chọn. Khi đo theo chương trình, hệ thống kiểm tra quyền trên phiên bản bắt buộc.<br>4. Hệ thống đối chiếu phạm vi, phiên bản, tập lớp và học kỳ với các lượt đang chờ hoặc đang thực hiện. Nếu không trùng, hệ thống ghi nhận lượt đo, các học phần, đề cương liên quan và bắt đầu tính toán.<br>5. Với từng lớp, hệ thống xét sinh viên còn ghi danh và các bài đã khóa hoặc đã nhập điểm. Với mỗi CLO, hệ thống lấy các bài có trọng số dương, kiểm tra tổng trọng số bằng 1 với sai số tối đa 0,0001 rồi tính mức đạt theo trọng số khi đủ kết quả. Hệ thống kết luận đạt nếu giá trị bằng hoặc lớn hơn ngưỡng, hoặc thấp hơn ngưỡng không quá 0,000000000001 trên thang từ 0 đến 1. Quy tắc này áp dụng cho CLO của bài đánh giá, CLO của học phần, PI và PLO khi có đủ dữ liệu để tính. Hệ thống ghi nhận nguồn đóng góp.<br>6. Hệ thống nhóm sinh viên theo phiên bản chương trình trên hồ sơ. Nếu người dùng chọn phiên bản, chỉ nhóm tương ứng được xét khi tính PI và PLO. Với mỗi sinh viên và học phần, hệ thống dùng lần học mới nhất trong phạm vi đo và liên kết CLO–PI của đúng đề cương. Hệ thống tính PI từ các CLO và PLO từ các PI theo trung bình có trọng số, chỉ xét nguồn có giá trị và trọng số dương. Hệ thống kiểm tra tổng trọng số các PI của từng PLO trước khi tính.<br>7. Hệ thống lưu kết quả từng sinh viên rồi tổng hợp theo chuẩn. Hệ thống ghi nhận số điểm đầu vào của các kết quả CLO đã tính và thời điểm tính bài đánh giá gần nhất để đối chiếu về sau, ghi thời điểm hoàn tất và nhật ký thực hiện.<br>8. Hệ thống chọn lượt vừa tạo trong danh sách, hiển thị trạng thái thành công và số kết quả cá nhân, tổng hợp. Người dùng xem kết quả của lượt đo. |
| Alternative Flows | **AF1: Lượt đo chưa hoàn tất** (Rẽ nhánh từ bước 8 của Main Flow)<br>1. Sau 5 giây chưa có kết quả, hệ thống thông báo phép đo vẫn tiếp tục. Khi nhận trạng thái đang xử lý, hai bộ đếm kết quả ban đầu bằng 0.<br>2. Hệ thống cập nhật trạng thái mỗi 3 giây và dừng khi lượt đo kết thúc.<br>3. Nếu lượt đo thành công và vẫn được chọn, hệ thống hiển thị kết quả. Nếu thất bại, hệ thống thông báo lý do. Kết thúc use case.<br>**AF2: Bài đã nhập điểm nhưng chưa có kết quả CLO** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống xác định điểm từng câu và tổng điểm tối đa của các câu gắn với từng CLO.<br>2. Với tổng điểm tối đa dương, hệ thống chia tổng điểm thực tế cho tổng điểm tối đa và giới hạn kết quả từ 0 đến 1.<br>3. Hệ thống lưu kết quả và mức đạt của bài. Quay lại bước 5 của Main Flow.<br>**AF3: Không đủ điểm để tính CLO** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống bỏ qua CLO không có bài đóng góp. Với CLO đã có cấu hình nhưng thiếu kết quả của một bài đóng góp, hệ thống ghi nhận thiếu dữ liệu và để trống cả giá trị và kết luận đạt.<br>2. Quay lại bước 6 của Main Flow.<br>**AF4: Thiếu dữ liệu cấp chương trình** (Rẽ nhánh từ bước 6 của Main Flow)<br>1. Sinh viên chưa có phiên bản chương trình chỉ nhận kết quả CLO. Học phần thiếu kết quả hoặc liên kết đúng đề cương ở lần học mới nhất không đóng góp cho PI.<br>2. Nếu không còn nguồn hợp lệ cho PI hoặc PLO đã cấu hình, hệ thống ghi nhận thiếu dữ liệu. Quay lại bước 7 của Main Flow. |
| Exception | **E1. Thiếu phạm vi đo** (bước 1). Nếu chưa chọn phạm vi hoặc chưa chọn lớp khi đo theo lớp, hệ thống yêu cầu bổ sung trước khi chạy.<br>**E2. Lớp không tồn tại** (bước 2). Nếu không tìm thấy đủ lớp được chỉ định khi đo theo lớp, hệ thống báo không tìm thấy lớp và không tạo lượt.<br>**E3. Phạm vi không được phép** (bước 3). Nếu thiếu phiên bản bắt buộc, giảng viên yêu cầu đo theo chương trình hoặc chọn phiên bản, hay có lớp hoặc phiên bản ngoài quyền, hệ thống từ chối toàn bộ yêu cầu.<br>**E4. Trùng lượt đo** (bước 4). Nếu đã có lượt đang chờ hoặc đang tính với cùng phạm vi, hệ thống không tạo lượt mới dù thứ tự chọn lớp khác nhau.<br>**E5. Không thể hoàn tất phép đo** (bước 5 đến 7). Nếu thiếu đề cương, ngưỡng đạt không lớn hơn 0 hoặc vượt quá 1, tổng trọng số không hợp lệ hay xảy ra lỗi tính toán hoặc lưu kết quả, hệ thống ghi nhận thất bại nếu có thể và thông báo nguyên nhân nghiệp vụ hoặc thông báo lỗi chung. |
| Open Issues | Một lượt thất bại có thể đã lưu một phần kết quả trước khi xảy ra lỗi. |

**Tiêu chí nghiệm thu**

- **AC-DL01-1.** Giảng viên không thể chọn phiên bản, đo theo chương trình hoặc đưa lớp ngoài phân công vào lượt đo.
- **AC-DL01-2.** Đổi thứ tự chọn lớp không cho phép tạo lượt trùng đang chờ hoặc đang tính.
- **AC-DL01-3.** Sau thời gian chờ, người dùng tiếp tục theo dõi chính lượt đã tạo đến khi thành công hoặc thất bại.
- **AC-DL01-4.** CLO thiếu điểm được phân biệt với CLO chưa đạt. Khi học lại, chỉ lần học mới nhất và đề cương tương ứng được xét để tính PI.
- **AC-DL01-5.** Lượt thành công có kết quả cá nhân, kết quả tổng hợp và nhật ký xác định được lượt đo.
- **AC-DL01-6.** Với ngưỡng 0,6, giá trị 0,5999999999999 được tính đạt, còn 0,59999999999 không đạt. Dung sai khi so sánh mức đạt độc lập với sai số kiểm tra tổng trọng số.

**Sơ đồ và điểm vào mã nguồn**

- [triggerCalculation()](../sequence-day-du/13-do-luong/UC_DL01-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL01-day-du.svg) · [`calculations-page.component.ts`](../../LMS-UI/src/app/mng/calculations/calculations-page.component.ts#L580) → [`calculation.service.ts`](../../LMS-UI/src/app/core/services/measurement/calculation.service.ts#L21) → [`CalculationController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CalculationController.java#L45)
- [Tác vụ nền tính và lưu kết quả](../sequence-day-du/13-do-luong/UC_DL01-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL01-day-du.svg) · [`CalculationServiceImpl.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CalculationServiceImpl.java)

## UC_DL02 – Xem lượt đo lường

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DL02 |
| Name | Xem lượt đo lường |
| Goal | Xem danh sách lượt theo phân trang, theo dõi trạng thái một lượt và xem tổng quan đo lường theo phạm vi phụ trách. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên trong phạm vi được phép xem. |
| Pre-conditions | Người dùng đã đăng nhập. Mỗi trang có từ 1 đến 100 lượt, mặc định là 20 lượt. |
| Post-conditions | Danh sách hiển thị phạm vi, phiên bản, người khởi chạy, thời gian, trạng thái và số kết quả của từng lượt. Bảng điều khiển hiển thị số lớp, số lượt theo trạng thái và kết quả của lượt thành công gần nhất trong phạm vi được xem. |
| Main Flow | 1. Người dùng mở danh sách, chọn trang và lọc theo phiên bản nếu được phép. Giảng viên không sử dụng bộ lọc phiên bản.<br>2. Quản trị viên xem toàn hệ thống. Lãnh đạo khoa được lọc theo phiên bản thuộc quyền xem. Nếu không lọc, hệ thống chọn lượt có phiên bản thuộc khoa hoặc lượt đo theo lớp có ít nhất một lớp của học phần thuộc khoa. Giảng viên chỉ thấy lượt đo theo lớp có ít nhất một lớp phụ trách.<br>3. Hệ thống hiển thị từng lượt cùng số kết quả cá nhân và tổng hợp. Khi chưa chọn lượt nào trên trang danh sách, hệ thống mở lượt đầu tiên và theo dõi các lượt chưa hoàn tất.<br>4. Người dùng mở hoặc làm mới chi tiết. Hệ thống kiểm tra quyền xem phiên bản hoặc ít nhất một lớp hay học phần của lượt đối với lãnh đạo khoa. Giảng viên cần được xem ít nhất một lớp của lượt đo theo lớp. Hệ thống hiển thị trạng thái hiện tại và hai số lượng kết quả.<br>5. Khi người dùng mở bảng điều khiển, hệ thống đếm số lớp và số lượt thành công, thất bại, đang chờ hoặc đang xử lý. Hệ thống chọn lượt thành công có thời điểm bắt đầu gần nhất và trình bày tổng hợp CLO, PI, PLO. Giảng viên chỉ thấy CLO của lớp phụ trách. |
| Alternative Flows | **AF1: Không có lượt thuộc phạm vi được xem** (Rẽ nhánh từ bước 2 của Main Flow)<br>1. Nếu giảng viên chưa được phân công lớp hoặc lãnh đạo khoa chưa được gán khoa hay khoa không có dữ liệu phù hợp, hệ thống hiển thị danh sách trống.<br>2. Kết thúc use case.<br>**AF2: Chưa có lượt thành công** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống vẫn hiển thị các số lượng thống kê, để trống lượt thành công gần nhất và các nhóm kết quả.<br>2. Kết thúc use case.<br>**AF3: Theo dõi lượt chưa hoàn tất** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống định kỳ cập nhật chi tiết. Nếu một lần cập nhật không thành công, hệ thống tiếp tục ở lần kế tiếp.<br>2. Khi lượt kết thúc, hệ thống dừng cập nhật tự động và hiển thị kết quả hoặc thông báo thất bại. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Thông tin tra cứu không hợp lệ** (bước 1 hoặc 4). Nếu số trang, số lượt trên trang hoặc mã lượt không hợp lệ, hệ thống từ chối tra cứu.<br>**E2. Ngoài phạm vi được xem** (bước 2 hoặc 4). Nếu giảng viên lọc theo phiên bản hoặc người dùng yêu cầu phiên bản hay lượt ngoài quyền, hệ thống từ chối truy cập.<br>**E3. Không tìm thấy lượt** (bước 4). Nếu lượt được chọn không tồn tại, hệ thống hiển thị thông báo thay cho chi tiết. |
| Open Issues | Số lượng trên chi tiết tính cho toàn bộ lượt, trong khi số kết quả được xem còn phụ thuộc cấp đo và lớp. Danh sách lọc theo phạm vi phụ trách chưa bảo đảm luôn xếp lượt mới nhất trước. |

**Tiêu chí nghiệm thu**

- **AC-DL02-1.** Giảng viên chỉ thấy lượt đo theo lớp có lớp mình phụ trách và không được lọc theo phiên bản.
- **AC-DL02-2.** Lãnh đạo khoa xem được các lượt phù hợp với phiên bản hoặc lớp thuộc khoa. Chi tiết có đủ hai số lượng kết quả.
- **AC-DL02-3.** Bảng điều khiển chọn lượt thành công gần nhất trong phạm vi được xem. Giảng viên chỉ thấy CLO của lớp mình.

**Sơ đồ và điểm vào mã nguồn**

- [listCalculationRuns()](../sequence-day-du/13-do-luong/UC_DL02-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL02-day-du.svg) · [`calculations-page.component.ts`](../../LMS-UI/src/app/mng/calculations/calculations-page.component.ts#L487) → [`calculation.service.ts`](../../LMS-UI/src/app/core/services/measurement/calculation.service.ts#L49) → [`CalculationController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CalculationController.java#L60)
- [getCalculationRun()](../sequence-day-du/13-do-luong/UC_DL02-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL02-day-du.svg) · [`calculations-page.component.ts`](../../LMS-UI/src/app/mng/calculations/calculations-page.component.ts#L399) → [`calculation.service.ts`](../../LMS-UI/src/app/core/services/measurement/calculation.service.ts#L69) → [`CalculationController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CalculationController.java#L81)
- [getDashboardSummary()](../sequence-day-du/13-do-luong/UC_DL02-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL02-day-du.svg) · [`dashboard.component.ts`](../../LMS-UI/src/app/mng/dashboard/dashboard.component.ts#L108) → [`calculation.service.ts`](../../LMS-UI/src/app/core/services/measurement/calculation.service.ts#L65) → [`CalculationController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CalculationController.java#L74)

## UC_DL03 – Xem kết quả đo lường

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DL03 |
| Name | Xem kết quả đo lường |
| Goal | Đọc kết quả tổng hợp theo chuẩn và kết quả theo sinh viên của một lượt đo để phân biệt mức đạt với mức độ đầy đủ dữ liệu. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên. Giảng viên chỉ xem CLO của các lớp phụ trách trong lượt đo theo lớp. |
| Pre-conditions | Người dùng đã đăng nhập và chọn một lượt đo thành công thuộc phạm vi được xem. |
| Post-conditions | Hệ thống hiển thị kết quả tổng hợp hoặc kết quả của từng sinh viên, tổng số kết quả sau lọc và thông tin trang. Mức đạt được phân biệt với tình trạng thiếu dữ liệu. |
| Main Flow | 1. Người dùng chọn lượt thành công. Hệ thống đặt lại trang, bộ lọc lớp và chuẩn, hiển thị bảng tổng hợp và nạp kết quả cá nhân khi người dùng mở thẻ sinh viên. Người dùng chọn cấp đo, lớp và số dòng mỗi trang.<br>2. Hệ thống kiểm tra quyền xem lượt, cấp đo và lớp. Giảng viên chỉ được xem CLO của lớp được phân công, kể cả khi không chọn lớp cụ thể. Lãnh đạo khoa phải được phép xem lớp chỉ định.<br>3. Ở bảng tổng hợp, hệ thống chọn các kết quả thuộc lượt theo cấp đo và lớp đã chọn. Nếu không lọc, hệ thống hiển thị toàn bộ kết quả thuộc quyền xem của lượt.<br>4. Ở bảng sinh viên, người dùng có thể lọc thêm theo sinh viên, chuẩn và kết luận đạt hoặc chưa đạt. Hệ thống kết hợp các điều kiện này với cấp đo, lớp và bài đánh giá nếu có.<br>5. Hệ thống phân trang và hiển thị thông tin sinh viên, chuẩn, lớp, học kỳ, học phần, bài đánh giá và phiên bản chương trình khi có. Bảng cá nhân thể hiện giá trị, ngưỡng, kết luận, độ đầy đủ và nguồn đóng góp. Bảng tổng hợp thể hiện số ghi danh, đủ và thiếu dữ liệu, đạt và chưa đạt.<br>6. Người dùng đối chiếu tỷ lệ đạt trên số sinh viên đã đánh giá với tỷ lệ đạt trên tổng số ghi danh và có thể mở truy vết một kết quả cá nhân được phép xem. |
| Alternative Flows | **AF1: Trang không có kết quả** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống hiển thị bảng trống. Nếu trang vượt quá phạm vi kết quả, tổng số vẫn bằng số kết quả sau lọc.<br>2. Kết thúc use case.<br>**AF2: Chưa đủ dữ liệu để kết luận** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống để trống giá trị và kết luận, loại kết quả này khỏi cả hai bộ lọc đạt và chưa đạt.<br>2. Số thiếu dữ liệu bằng số ghi danh trừ số đã đánh giá. Nếu chưa ai được đánh giá, hệ thống để trống tỷ lệ đạt trên số đã đánh giá. Quay lại bước 6 của Main Flow. |
| Exception | **E1. Không thể tra cứu** (bước 2). Nếu lượt không tồn tại hoặc mã lượt, cấp đo hay thông tin phân trang không hợp lệ, hệ thống từ chối tra cứu và thông báo lỗi.<br>**E2. Không đủ quyền** (bước 2). Nếu người dùng không được xem lượt, cấp đo hoặc lớp, hệ thống làm trống bảng tương ứng và hiển thị lỗi tại bảng đó. |
| Open Issues | Màn hình chỉ mở kết quả sau khi lượt thành công. Điều kiện này chưa được kiểm tra riêng khi tra cứu trực tiếp kết quả của một lượt. Kết quả CLO của từng bài đánh giá được xem qua chức năng truy vết. |

**Tiêu chí nghiệm thu**

- **AC-DL03-1.** Giảng viên không xem được PI, PLO hoặc lớp ngoài phân công.
- **AC-DL03-2.** Hai bảng hiển thị tổng số sau lọc. Lọc chưa đạt không bao gồm sinh viên thiếu dữ liệu.
- **AC-DL03-3.** Các tỷ lệ sử dụng đúng mẫu số và từng kết quả sinh viên có thể đối chiếu với nguồn đã lưu.

**Sơ đồ và điểm vào mã nguồn**

- [getStudentResults()](../sequence-day-du/13-do-luong/UC_DL03-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL03-day-du.svg) · [`calculations-page.component.ts`](../../LMS-UI/src/app/mng/calculations/calculations-page.component.ts#L866) → [`calculation.service.ts`](../../LMS-UI/src/app/core/services/measurement/calculation.service.ts#L77) → [`CalculationController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CalculationController.java#L90)
- [getAggregateResults()](../sequence-day-du/13-do-luong/UC_DL03-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL03-day-du.svg) · [`calculations-page.component.ts`](../../LMS-UI/src/app/mng/calculations/calculations-page.component.ts#L809) → [`calculation.service.ts`](../../LMS-UI/src/app/core/services/measurement/calculation.service.ts#L100) → [`CalculationController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/CalculationController.java#L114)

## UC_DL04 – Truy vết kết quả và điểm nguồn

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_DL04 |
| Name | Truy vết kết quả và điểm nguồn |
| Goal | Xác định nguồn, giá trị và trọng số đóng góp cho từng kết quả đo, đối chiếu với điểm gốc, tệp và dòng nhập nếu còn thông tin. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên trong phạm vi được xem. Giảng viên không được truy vết kết quả cấp chương trình. |
| Pre-conditions | Người dùng đã đăng nhập, chọn kết quả sinh viên hoặc kết quả CLO của bài đánh giá và có quyền xem đối tượng đã chọn. |
| Post-conditions | Người dùng xem được giá trị, ngưỡng, trạng thái, các nguồn đóng góp và thông tin điểm gốc được phép truy cập. Dữ liệu đo lường và điểm không thay đổi. |
| Main Flow | 1. Người dùng mở truy vết từ một kết quả sinh viên. Hệ thống xóa đường truy vết trước đó và bắt đầu từ kết quả vừa chọn.<br>2. Với kết quả thuộc lớp, hệ thống kiểm tra quyền xem lớp. Với kết quả không gắn lớp, Quản trị viên được xem, lãnh đạo khoa cần có phiên bản chương trình tương ứng và quyền xem phiên bản đó.<br>3. Hệ thống hiển thị mã sinh viên, mã chuẩn, tên nguồn, giá trị đã chuẩn hóa và trọng số của từng nguồn. Người dùng lần theo kết quả PLO, PI và CLO tương ứng. Khi chọn lại một kết quả đã mở, hệ thống quay về vị trí đó.<br>4. Người dùng mở kết quả CLO của bài đánh giá. Hệ thống kiểm tra quyền xem lớp, hiển thị sinh viên, bài đánh giá, CLO, trạng thái, giá trị, ngưỡng và các câu hỏi kèm điểm và trọng số.<br>5. Người dùng chọn điểm nguồn. Sau khi kiểm tra quyền xem lớp, hệ thống hiển thị điểm gốc, điểm tối đa, lớp, bài, câu hỏi, sinh viên, CLO, lô và dòng nhập nếu có. Khi còn lô, hệ thống bổ sung tên tệp, hệ thống nguồn, người và thời điểm xác nhận. Nếu thiếu thông tin xác nhận, hệ thống dùng người tải tệp và thời điểm tạo lô tương ứng. |
| Alternative Flows | **AF1: Mở từ bài đánh giá** (Rẽ nhánh từ bước 1 của Main Flow)<br>1. Người dùng chọn truy vết tại chi tiết mức đạt CLO của bài đánh giá.<br>2. Quay lại bước 4 của Main Flow.<br>**AF2: Nguồn là điểm trực tiếp** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Người dùng chọn điểm trong danh sách nguồn đóng góp.<br>2. Quay lại bước 5 của Main Flow.<br>**AF3: Không xác định được tên nguồn** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống giữ mã tham chiếu và dùng mã hoặc loại nguồn kèm mã để người dùng nhận biết nguồn còn được ghi nhận.<br>2. Người dùng tiếp tục chọn nguồn cần xem. Quay lại bước 3 của Main Flow.<br>**AF4: Không có thông tin lô nhập** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống hiển thị thông tin còn lưu cùng điểm, để trống các chi tiết chỉ có trong lô nhập.<br>2. Kết thúc use case. |
| Exception | **E1. Không tìm thấy nguồn** (bước 2, 4 hoặc 5). Nếu mã không hợp lệ hoặc nguồn không còn tồn tại, hệ thống thông báo không thể mở đối tượng tương ứng.<br>**E2. Nguồn ngoài phạm vi được xem** (bước 2, 4 hoặc 5). Nếu người dùng không có quyền xem đối tượng tiếp theo, hệ thống dừng tại bước đó và thông báo không đủ quyền. |
| Open Issues | Tên nguồn phụ thuộc dữ liệu tại thời điểm truy vết. Mã tham chiếu có thể vẫn xuất hiện dù nguồn đã bị xóa và không thể mở. |

**Tiêu chí nghiệm thu**

- **AC-DL04-1.** Người có quyền lần được từ PLO qua PI, CLO, bài đánh giá đến điểm khi các nguồn còn tồn tại.
- **AC-DL04-2.** Hệ thống kiểm tra quyền ở từng nguồn và từ chối giảng viên truy vết kết quả cấp chương trình.
- **AC-DL04-3.** Điểm có lô hiển thị tệp, dòng và thông tin xác nhận hoặc tải lên. Điểm mất lô vẫn hiển thị thông tin còn lưu.

**Sơ đồ và điểm vào mã nguồn**

- [traceStudentResult()](../sequence-day-du/13-do-luong/UC_DL04-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL04-day-du.svg) · [`trace-modal.component.ts`](../../LMS-UI/src/app/shared/component-shared/trace-modal/trace-modal.component.ts#L170) → [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L74) → [`TraceController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TraceController.java#L30)
- [traceAssessmentCloResult()](../sequence-day-du/13-do-luong/UC_DL04-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL04-day-du.svg) · [`trace-modal.component.ts`](../../LMS-UI/src/app/shared/component-shared/trace-modal/trace-modal.component.ts#L194) → [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L80) → [`TraceController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TraceController.java#L39)
- [traceScore()](../sequence-day-du/13-do-luong/UC_DL04-day-du.puml) · [SVG](../xem-truoc/13-do-luong/UC_DL04-day-du.svg) · [`trace-modal.component.ts`](../../LMS-UI/src/app/shared/component-shared/trace-modal/trace-modal.component.ts#L214) → [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L86) → [`TraceController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/TraceController.java#L50)

[Đối chiếu quy tắc xét đạt](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/ThresholdComparison.java)
