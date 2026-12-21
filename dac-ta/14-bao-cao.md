# Báo cáo và phân tích

## UC_BC01 – Sinh báo cáo chuẩn đầu ra

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_BC01 |
| Name | Sinh báo cáo chuẩn đầu ra |
| Goal | Tạo và lưu một bản chụp kết quả chuẩn đầu ra từ lượt đo đã thành công, kèm phạm vi, số liệu và các giới hạn cần đọc cùng báo cáo. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên. Giảng viên chỉ lập báo cáo CLO của lớp phụ trách. |
| Pre-conditions | Người dùng đã đăng nhập và có lượt đo thành công thuộc quyền xem. Báo cáo CLO cần xác định lớp. Khi lập báo cáo PI hoặc PLO, lãnh đạo khoa cần được xem phiên bản chương trình của lượt đo. |
| Post-conditions | Hệ thống lưu tiêu đề, loại báo cáo, phạm vi, lượt đo, phiên bản chương trình, số liệu tại thời điểm lập, các giới hạn, người lập và thời điểm lập. Báo cáo mới được chọn ở đầu danh sách và ô nhập tiêu đề được xóa. |
| Main Flow | 1. Người dùng chọn loại báo cáo và lượt đo, chọn lớp nếu lập báo cáo CLO, có thể chọn học phần khi lập báo cáo PI và nhập tiêu đề.<br>2. Hệ thống kiểm tra lượt đo đã thành công. Quản trị viên được lập báo cáo toàn hệ thống. Các vai trò khác cần quyền xem lượt và quyền xem lớp đối với báo cáo CLO hoặc quyền xem phiên bản đối với báo cáo PI, PLO. Giảng viên chỉ được lập báo cáo CLO.<br>3. Hệ thống ghi nhận lớp, học phần và khóa tuyển sinh nếu có. Báo cáo CLO sử dụng kết quả tổng hợp của lớp trong lượt đã chọn. Báo cáo PI và PLO sử dụng kết quả tương ứng với cấp đo trong lượt.<br>4. Hệ thống sắp xếp theo mã chuẩn, ghi nhận lớp, bài đánh giá nếu có, số ghi danh, số đạt, chưa đạt, điểm trung bình, ngưỡng và độ đầy đủ. Số đã đánh giá bằng số đạt cộng số chưa đạt. Số thiếu bằng số ghi danh trừ số đã đánh giá và không nhỏ hơn 0. Hệ thống tính riêng tỷ lệ đạt trên số đã đánh giá và trên số ghi danh khi mẫu số dương.<br>5. Hệ thống ghi rõ giới hạn nếu lượt đo là thử nghiệm, điểm đã thay đổi, có chuẩn chưa đủ dữ liệu hoặc báo cáo PLO được lập từ lượt đo theo lớp. Hệ thống loại khoảng trắng ở hai đầu tiêu đề và lưu báo cáo.<br>6. Hệ thống hiển thị báo cáo vừa tạo cùng các số liệu và giới hạn để người dùng kiểm tra. |
| Alternative Flows | **AF1: Không nhập tiêu đề** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Hệ thống đặt tiêu đề theo loại báo cáo CLO theo lớp, PI theo học phần hoặc khóa tuyển sinh, hay PLO theo chương trình.<br>2. Quay lại bước 5 của Main Flow.<br>**AF2: Không có số liệu tổng hợp phù hợp** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống giữ thông tin lượt đo và để trống danh sách kết quả.<br>2. Quay lại bước 5 của Main Flow.<br>**AF3: Thiếu mã chuẩn trong danh mục** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Hệ thống dùng mã định danh còn lưu để nhận diện chuẩn và giữ nguyên dòng kết quả.<br>2. Quay lại bước 4 của Main Flow. |
| Exception | **E1. Thiếu thông tin bắt buộc** (bước 1 hoặc 2). Nếu chưa chọn loại báo cáo, lượt đo hoặc lớp bắt buộc, hay mã lượt không hợp lệ, hệ thống không lập báo cáo và yêu cầu kiểm tra thông tin.<br>**E2. Lượt đo không dùng được** (bước 2). Nếu lượt đo không tồn tại hoặc chưa thành công, hệ thống từ chối lập báo cáo.<br>**E3. Không đủ quyền** (bước 2). Nếu loại báo cáo, lượt, lớp hoặc phiên bản nằm ngoài phạm vi cho phép, hệ thống từ chối yêu cầu. |
| Open Issues | Học phần và khóa tuyển sinh được ghi nhận trên báo cáo PI nhưng chưa giới hạn các dòng kết quả theo hai điều kiện này. Tệp xuất sử dụng số liệu tại thời điểm lập. |

**Tiêu chí nghiệm thu**

- **AC-BC01-1.** Giảng viên cần được xem cả lượt đo và lớp. Lãnh đạo khoa lập báo cáo PI hoặc PLO cần được xem phiên bản của lượt.
- **AC-BC01-2.** Chỉ lượt thành công được dùng để lập báo cáo. Số liệu khớp với lượt và cấp đo đã chọn.
- **AC-BC01-3.** Báo cáo ghi rõ giới hạn khi điểm thay đổi, lượt đo là thử nghiệm hoặc kết quả PLO chỉ dựa trên lượt đo theo lớp.
- **AC-BC01-4.** Số đã đánh giá bằng số đạt cộng số chưa đạt. Số thiếu không âm và tỷ lệ trên số ghi danh để trống nếu không có người ghi danh.

**Sơ đồ và điểm vào mã nguồn**

- [generateReport()](../sequence-day-du/14-bao-cao/UC_BC01-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC01-day-du.svg) · [`reports-page.component.ts`](../../LMS-UI/src/app/mng/reports/reports-page.component.ts#L574) → [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L20) → [`ReportController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ReportController.java#L46)

## UC_BC02 – Xem báo cáo chuẩn đầu ra

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_BC02 |
| Name | Xem báo cáo chuẩn đầu ra |
| Goal | Tra cứu danh sách có phân trang và xem đầy đủ bản chụp, giới hạn và lịch sử xuất của một báo cáo đã lưu. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa, Giảng viên đã đăng nhập. Danh sách của giảng viên không kiêm quản lý khoa giới hạn vào báo cáo CLO có lớp nằm trong phân công. |
| Pre-conditions | Người dùng đã đăng nhập. Mỗi trang hiển thị từ 1 đến 100 báo cáo, mặc định là 20 báo cáo. |
| Post-conditions | Người dùng xem được tổng số báo cáo sau lọc, thông tin trang và số liệu, giới hạn, lịch sử xuất của báo cáo được phép xem. |
| Main Flow | 1. Người dùng mở danh sách, chọn trang, số dòng mỗi trang, loại báo cáo và phiên bản chương trình nếu được phép.<br>2. Hệ thống kiểm tra điều kiện lọc. Giảng viên chỉ được xem báo cáo CLO theo lớp và không được lọc theo phiên bản. Lãnh đạo khoa chỉ được chọn phiên bản thuộc quyền xem.<br>3. Hệ thống giới hạn báo cáo theo quyền, loại và phiên bản trước khi phân trang. Khi tra cứu theo lượt, hệ thống lấy báo cáo của lượt đó trước khi áp dụng các bộ lọc còn lại. Danh sách chung xếp báo cáo mới lập trước. Nếu chưa có báo cáo đang mở và không có lỗi chi tiết, hệ thống chọn báo cáo đầu tiên.<br>4. Người dùng chọn một báo cáo trên trang. Hệ thống mở ngay nội dung đã có trong danh sách.<br>5. Hệ thống hiển thị tiêu đề, loại, phạm vi, lượt nguồn, số liệu, mẫu số của từng tỷ lệ, giới hạn và lịch sử xuất gồm định dạng, tên tệp và thời điểm xuất. |
| Alternative Flows | **AF1: Không có báo cáo phù hợp** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống hiển thị danh sách trống cùng thông tin phân trang.<br>2. Kết thúc use case.<br>**AF2: Mở trực tiếp từ liên kết** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Hệ thống tìm báo cáo theo mã và kiểm tra lại quyền tại thời điểm mở. Quản trị viên được xem mọi báo cáo. Với lãnh đạo khoa, hệ thống lần lượt xét phiên bản, lớp, học phần và lượt đo cho đến khi xác định được quyền.<br>2. Giảng viên chỉ được xem báo cáo CLO của lớp có quyền xem. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Bộ lọc không hợp lệ** (bước 1). Nếu loại báo cáo hoặc thông tin phân trang không hợp lệ, hệ thống từ chối tra cứu và thông báo lỗi danh sách.<br>**E2. Lọc ngoài quyền** (bước 2). Nếu người dùng chọn loại hoặc phiên bản ngoài phạm vi cho phép, hệ thống từ chối bộ lọc và thông báo lỗi.<br>**E3. Không mở được báo cáo** (bước 1 của AF2). Nếu mã sai, báo cáo không còn tồn tại hoặc người dùng không có quyền xem, hệ thống xóa nội dung đang mở và hiển thị thông báo tương ứng. |
| Open Issues | Danh sách của giảng viên dựa vào phân công lớp, còn khi mở trực tiếp hệ thống kiểm tra quyền xem lớp tại thời điểm truy cập. Màn hình danh sách chưa có bộ lọc theo lượt đo. |

**Tiêu chí nghiệm thu**

- **AC-BC02-1.** Khi tra cứu theo lượt, các điều kiện loại và phiên bản vẫn được áp dụng trước khi phân trang.
- **AC-BC02-2.** Giảng viên chỉ thấy báo cáo CLO của lớp phụ trách. Liên kết trực tiếp không cho phép xem báo cáo ngoài quyền.
- **AC-BC02-3.** Chọn dòng hiển thị nội dung đã tải. Mở liên kết trực tiếp kiểm tra lại sự tồn tại của báo cáo.

**Sơ đồ và điểm vào mã nguồn**

- [listReports()](../sequence-day-du/14-bao-cao/UC_BC02-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC02-day-du.svg) · [`reports-page.component.ts`](../../LMS-UI/src/app/mng/reports/reports-page.component.ts#L510) → [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L36) → [`ReportController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ReportController.java#L60)
- [getReport()](../sequence-day-du/14-bao-cao/UC_BC02-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC02-day-du.svg) · [`reports-page.component.ts`](../../LMS-UI/src/app/mng/reports/reports-page.component.ts#L381) → [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L54) → [`ReportController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ReportController.java#L76)

## UC_BC03 – Xuất báo cáo chuẩn đầu ra

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_BC03 |
| Name | Xuất báo cáo chuẩn đầu ra |
| Goal | Tạo tệp CSV hoặc XLSX từ bản chụp của báo cáo đã lưu và ghi lại thông tin lần xuất ngay trên báo cáo. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên có quyền đọc báo cáo theo phạm vi tương ứng. |
| Pre-conditions | Người dùng đã đăng nhập và có quyền xem báo cáo đã lưu. Hệ thống hỗ trợ tệp CSV và Excel. |
| Post-conditions | Người dùng tải được tệp theo mã báo cáo và định dạng đã chọn. Lịch sử xuất ghi nhận tên tệp, định dạng và thời điểm xuất. |
| Main Flow | 1. Người dùng chọn báo cáo và định dạng cần xuất. Hệ thống bỏ qua yêu cầu lặp khi đang xuất cùng báo cáo ở cùng định dạng.<br>2. Hệ thống kiểm tra mã, định dạng, sự tồn tại và quyền xem báo cáo. Lãnh đạo khoa được xét quyền theo phiên bản, lớp, học phần hoặc lượt nguồn. Giảng viên chỉ được xuất báo cáo CLO của lớp được phép xem.<br>3. Hệ thống lấy số liệu đã lưu khi lập báo cáo, gồm mã, loại, tiêu đề, lượt đo, các giới hạn và kết quả theo chuẩn.<br>4. Với tệp CSV, hệ thống ghi phần thông tin chung và các dòng gồm cấp đo, mã chuẩn, số ghi danh, số đã đánh giá, đạt, chưa đạt, các tỷ lệ và độ đầy đủ. Với tệp Excel, hệ thống ghi thêm phiên bản, tính chính thức, tình trạng cập nhật và bảng 12 cột có số thiếu dữ liệu, điểm trung bình và ngưỡng.<br>5. Hệ thống ghi lịch sử xuất, chuyển tệp cho người dùng tải về, thông báo kết quả và cho phép xuất lại. |
| Alternative Flows | **AF1: Không chọn định dạng** (Rẽ nhánh từ bước 2 của Main Flow)<br>1. Hệ thống sử dụng định dạng CSV.<br>2. Quay lại bước 3 của Main Flow.<br>**AF2: Báo cáo chưa có dòng tổng hợp** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Tệp CSV vẫn có thông tin chung. Tệp Excel giữ thông tin chung, tiêu đề bảng và thông báo chưa có số liệu tổng hợp.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Thông tin xuất không hợp lệ** (bước 2). Nếu mã báo cáo sai hoặc định dạng không được hỗ trợ, hệ thống từ chối xuất.<br>**E2. Không thể truy cập báo cáo** (bước 2). Nếu báo cáo không tồn tại hoặc ngoài quyền xem, hệ thống không tạo tệp và không ghi lịch sử xuất.<br>**E3. Xuất không thành công** (bước 4 hoặc 5). Nếu không thể tạo tệp hoặc lưu lịch sử, hệ thống thông báo lỗi theo định dạng đã chọn và không chuyển tệp thành công. |
| Open Issues | Lịch sử chỉ lưu thông tin tham chiếu đến tên tệp. Hệ thống tạo tệp theo từng yêu cầu xuất. |

**Tiêu chí nghiệm thu**

- **AC-BC03-1.** Tệp CSV hiển thị đúng tiếng Việt. Tệp Excel có trang báo cáo. Cả hai lấy đúng số liệu đã lưu và có tên phù hợp với định dạng.
- **AC-BC03-2.** Mỗi lần xuất thành công thêm một mục lịch sử. Báo cáo không tồn tại hoặc ngoài quyền không phát sinh mục mới.
- **AC-BC03-3.** Hệ thống chấp nhận tên định dạng có khoảng trắng ở hai đầu hoặc khác chữ hoa, chữ thường và từ chối định dạng ngoài CSV và Excel.

**Sơ đồ và điểm vào mã nguồn**

- [exportReport()](../sequence-day-du/14-bao-cao/UC_BC03-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC03-day-du.svg) · [`report.service.ts`](../../LMS-UI/src/app/core/services/measurement/report.service.ts#L58) → [`ReportController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/ReportController.java#L85) · [`reports-page.component.ts`](../../LMS-UI/src/app/mng/reports/reports-page.component.ts#L595)

## UC_BC04 – Phân tích đa chiều

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_BC04 |
| Name | Phân tích đa chiều |
| Goal | So sánh các chuẩn đầu ra theo lớp, giảng viên, học kỳ hoặc sinh viên trên cùng một lượt kết quả, có đủ mẫu số và trạng thái dữ liệu để diễn giải. |
| Actors | Quản trị viên có quyền toàn hệ thống. Trưởng khoa và Phó khoa phân tích theo phạm vi học phần hoặc phiên bản được phép. Giảng viên không kiêm quản lý khoa làm việc với học phần/lớp được đọc, và ở chiều giảng viên chỉ xem chính mình. |
| Pre-conditions | Người dùng đã đăng nhập và chọn chiều phân tích cùng phạm vi cần thiết. Nếu chọn đích danh lượt đo, lượt phải tồn tại, đã thành công và thuộc quyền xem. |
| Post-conditions | Hệ thống trình bày ma trận gồm các chuẩn, đối tượng so sánh, chỉ số từng ô, thông tin lượt đo, tính chính thức, tình trạng cập nhật và thông tin trang khi có. |
| Main Flow | 1. Người dùng chọn chiều phân tích, cấp chuẩn và các điều kiện phù hợp như phiên bản, học phần, lớp, học kỳ, lượt đo, khóa tuyển sinh, giảng viên, sinh viên, chuẩn và kết luận đạt hoặc chưa đạt.<br>2. Hệ thống kiểm tra quyền trên từng lớp, học phần và phiên bản. Lãnh đạo khoa cần chọn phiên bản hoặc học phần. Quyền xem học phần có thể được xác định qua lớp được xem. Khi phân tích theo học kỳ, giảng viên hoặc sinh viên, giảng viên cần chọn học phần hoặc lớp. Khi so sánh theo giảng viên, giảng viên chỉ được chọn chính mình.<br>3. Hệ thống kiểm tra lượt chỉ định đã thành công. Lãnh đạo khoa được xét quyền theo phiên bản hoặc học phần của lượt. Giảng viên được xét theo lớp, học phần hoặc mối liên hệ giữa học phần được xem và phiên bản của lượt.<br>4. Khi so sánh lớp, hệ thống xác định học phần đã chọn hoặc học phần của lớp đầu tiên, lấy các lớp chỉ định hoặc các lớp của học phần theo học kỳ, giữ lớp được xem và xếp theo mã. Mỗi hàng là một CLO, mỗi cột là một lớp. Hệ thống ghép kết quả tổng hợp theo từng cặp chuẩn và lớp.<br>5. Hệ thống trình bày số ghi danh, đã đánh giá, đạt, chưa đạt, thiếu dữ liệu, điểm trung bình, tỷ lệ đạt trên số đã đánh giá và trên số ghi danh. Khi gộp nhiều nhóm, điểm trung bình được tính theo số người đã đánh giá của từng nhóm có điểm trung bình. Nếu chưa ai được đánh giá, điểm và tỷ lệ để trống.<br>6. Hệ thống lọc theo chuẩn và giữ hàng, cột có ít nhất một ô đáp ứng điều kiện đạt hoặc chưa đạt. Các ô còn lại giữ nguyên số đếm và mẫu số. Hệ thống phân trang theo cột, mặc định 20 và tối đa 100 cột mỗi trang. Chiều học kỳ chỉ phân trang khi có yêu cầu.<br>7. Người dùng xem ma trận, đối chiếu chỉ số, số thiếu dữ liệu và chuyển trang. Nếu có quyền tra cứu giảng viên, hệ thống có thể bổ sung tên còn thiếu từ danh mục. |
| Alternative Flows | **AF1: Không chọn lượt cụ thể** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống ưu tiên lượt thành công gần nhất được xem của phiên bản đã chọn. Nếu không có hoặc không chọn phiên bản, hệ thống tìm lượt thành công gần nhất được xem trong danh sách chung.<br>2. Nếu vẫn không có lượt, hệ thống có thể hiển thị hàng và cột theo danh mục, để trống thông tin lượt và dữ liệu đo. Quay lại bước 4 của Main Flow.<br>**AF2: So sánh theo giảng viên** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Hệ thống xác định giảng viên của các lớp thuộc phạm vi, sắp xếp theo tên đăng nhập. Quản trị viên và lãnh đạo khoa có thể lọc giảng viên. Giảng viên chỉ thấy cột của mình.<br>2. Hệ thống gộp các lớp của từng giảng viên theo từng CLO. Quay lại bước 5 của Main Flow.<br>**AF3: So sánh theo học kỳ** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Hệ thống dùng các học kỳ đã chọn hoặc toàn bộ học kỳ theo thứ tự quy định làm cột, dùng CLO của học phần hoặc PI, PLO của phiên bản làm hàng.<br>2. Hệ thống xác định học kỳ từ kết quả hoặc lớp và gộp dữ liệu thuộc quyền xem theo từng cặp chuẩn và học kỳ. Quay lại bước 5 của Main Flow.<br>**AF4: So sánh theo sinh viên** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Hệ thống chọn sinh viên còn ghi danh trong lớp được xem hoặc dùng kết quả của lượt khi không có lớp phù hợp. Hệ thống xét danh sách sinh viên, khóa tuyển sinh khi áp dụng và từ khóa theo mã hoặc tên.<br>2. Mỗi cột thể hiện mã và tên sinh viên, mỗi hàng là CLO của học phần hoặc PI, PLO của phiên bản. Hệ thống ghép từng sinh viên với từng chuẩn. Quay lại bước 5 của Main Flow.<br>**AF5: Không có kết quả trong ô** (Rẽ nhánh từ bước 5 của Main Flow)<br>1. Nếu chưa có kết quả tương ứng, các số đếm bằng 0, điểm và tỷ lệ để trống. Nếu đã ghi nhận sinh viên nhưng chưa tính được kết quả, hệ thống tính một người ghi danh và một trường hợp thiếu dữ liệu.<br>2. Quay lại bước 6 của Main Flow.<br>**AF6: Không có cột phù hợp** (Rẽ nhánh từ bước 6 của Main Flow)<br>1. Hệ thống hiển thị kết quả sau lọc. Trang vượt phạm vi không có cột nhưng vẫn thể hiện tổng số cột.<br>2. Quay lại bước 7 của Main Flow. |
| Exception | **E1. Điều kiện phân tích không hợp lệ** (bước 1 hoặc 2). Nếu thiếu chiều, học phần hoặc phạm vi bắt buộc hay thông tin phân trang sai, hệ thống yêu cầu kiểm tra lại lựa chọn.<br>**E2. Phân tích ngoài quyền** (bước 2 hoặc 3). Nếu phiên bản, học phần, lớp, giảng viên hoặc lượt nằm ngoài phạm vi được phép, hệ thống từ chối phân tích.<br>**E3. Không thể dùng lượt đã chọn** (bước 3). Nếu lượt chỉ định không tồn tại hoặc chưa thành công, hệ thống từ chối yêu cầu thay vì tự chọn lượt khác.<br>**E4. Không tải được dữ liệu** (bước 7). Nếu quá trình tra cứu thất bại, hệ thống xóa ma trận đang hiển thị và thông báo lỗi. |
| Open Issues | Phân tích theo học kỳ chỉ nhóm kết quả của một lượt đo. Khi phiên bản không có lượt thành công phù hợp, hệ thống có thể chọn lượt trong danh sách chung rồi áp dụng bộ lọc của chiều phân tích. |

**Tiêu chí nghiệm thu**

- **AC-BC04-1.** Lượt chỉ định phải tồn tại và thành công. Khi chọn tự động, hệ thống chỉ dùng lượt thành công được phép xem.
- **AC-BC04-2.** Giảng viên chỉ thấy cột của bản thân và không thể chọn giảng viên khác.
- **AC-BC04-3.** Bốn chiều dùng đúng đối tượng làm cột. Ô chưa có dữ liệu phân biệt với trường hợp sinh viên đã ghi danh nhưng thiếu kết quả.
- **AC-BC04-4.** Bộ lọc chuẩn và kết luận được áp dụng trước khi phân trang. Các ô còn lại giữ nguyên số đếm và tỷ lệ.

**Sơ đồ và điểm vào mã nguồn**

- [getAnalytics()](../sequence-day-du/14-bao-cao/UC_BC04-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC04-day-du.svg) · [`analytics-page.component.ts`](../../LMS-UI/src/app/mng/analytics/analytics-page.component.ts#L1247) → [`analytics.service.ts`](../../LMS-UI/src/app/core/services/measurement/analytics.service.ts#L15) → [`AnalyticsController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AnalyticsController.java#L54)
- [Dựng ma trận và chọn lượt nguồn](../sequence-day-du/14-bao-cao/UC_BC04-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC04-day-du.svg) · [`AnalyticsServiceImpl.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/AnalyticsServiceImpl.java)
- [CLO × lớp học phần](../sequence-day-du/14-bao-cao/UC_BC04-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC04-day-du.svg) · [`CourseSectionsAnalyticsBuilder.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CourseSectionsAnalyticsBuilder.java)
- [CLO × giảng viên](../sequence-day-du/14-bao-cao/UC_BC04-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC04-day-du.svg) · [`CourseLecturerAnalyticsBuilder.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/CourseLecturerAnalyticsBuilder.java)
- [Chuẩn đầu ra × học kỳ](../sequence-day-du/14-bao-cao/UC_BC04-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC04-day-du.svg) · [`TimeTermAnalyticsBuilder.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/TimeTermAnalyticsBuilder.java)
- [Chuẩn đầu ra × sinh viên](../sequence-day-du/14-bao-cao/UC_BC04-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC04-day-du.svg) · [`StudentAnalyticsBuilder.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/service/impl/StudentAnalyticsBuilder.java)

## UC_BC05 – Xuất dữ liệu phân tích

| Trường | Nội dung |
|:--|:--|
| Use Case ID | UC_BC05 |
| Name | Xuất dữ liệu phân tích |
| Goal | Tải toàn bộ ma trận còn lại sau khi áp dụng bộ lọc, dưới định dạng CSV hoặc XLSX. |
| Actors | Quản trị viên, Trưởng khoa, Phó khoa và Giảng viên trong phạm vi được phân tích như UC_BC04. |
| Pre-conditions | Người dùng đã đăng nhập và có quyền phân tích theo chiều, phạm vi đã chọn. Hệ thống hỗ trợ CSV và Excel. |
| Post-conditions | Người dùng nhận tệp chứa thông tin lượt đo và toàn bộ kết quả sau lọc. Thao tác này không tạo báo cáo mới hoặc ghi lịch sử xuất báo cáo chuẩn đầu ra. |
| Main Flow | 1. Người dùng chọn xuất CSV hoặc Excel. Hệ thống kiểm tra quyền, chiều phân tích, phạm vi và tình trạng xuất hiện tại, giữ các bộ lọc đang áp dụng nhưng bỏ giới hạn trang.<br>2. Hệ thống xác định định dạng, kiểm tra lại phạm vi và chọn lượt đo theo quy tắc phân tích đa chiều. Nếu không chọn lượt cụ thể, hệ thống xác định lượt tại thời điểm xuất. Hệ thống lập lại ma trận và áp dụng bộ lọc chuẩn, kết luận cho toàn bộ cột.<br>3. Hệ thống ghi chiều, cấp chuẩn, lượt đo, tính chính thức, tình trạng cập nhật và thời điểm xuất. Ma trận thể hiện tỷ lệ đạt theo hai mẫu số, điểm trung bình, số đã đánh giá và số ghi danh. Mỗi cặp chuẩn và đối tượng có một dòng chi tiết. Điểm và tỷ lệ còn thiếu được để trống.<br>4. Với CSV, hệ thống ghi ma trận và bảng chi tiết trong cùng tệp. Với Excel, hệ thống tách thành ba trang gồm ma trận phân tích, dữ liệu chi tiết và biểu đồ. Khi có dữ liệu, hệ thống lập ba biểu đồ mặc định, mỗi biểu đồ thể hiện tối đa tám dòng chuẩn. Hai trang dữ liệu vẫn giữ đủ các dòng sau lọc.<br>5. Hệ thống đặt tên tệp theo chiều phân tích, thời điểm và định dạng. Nếu thiếu tên tệp, hệ thống dùng tên theo chiều và định dạng. Người dùng tải tệp và nhận thông báo kết quả. |
| Alternative Flows | **AF1: Không có dữ liệu phù hợp** (Rẽ nhánh từ bước 3 của Main Flow)<br>1. Hệ thống tạo tệp có thông tin chung và thông báo chưa có dữ liệu theo định dạng đã chọn.<br>2. Quay lại bước 5 của Main Flow.<br>**AF2: Chỉ xuất một chỉ số biểu đồ** (Rẽ nhánh từ bước 4 của Main Flow)<br>1. Nếu yêu cầu xuất Excel chỉ định một chỉ số, hệ thống lập biểu đồ điểm trung bình, tỷ lệ đạt trên số đã đánh giá hoặc tỷ lệ đạt trên số ghi danh tương ứng.<br>2. Quay lại bước 5 của Main Flow. |
| Exception | **E1. Lựa chọn không hợp lệ** (bước 2). Nếu định dạng hoặc chỉ số không được hỗ trợ, hệ thống từ chối xuất.<br>**E2. Phạm vi hoặc lượt không phù hợp** (bước 2). Nếu người dùng không đủ quyền hoặc lượt được chỉ định không tồn tại hay chưa thành công, hệ thống từ chối xuất và thông báo nguyên nhân.<br>**E3. Không xuất được tệp** (bước 3 đến 5). Nếu việc tạo hoặc tải tệp thất bại, hệ thống báo lỗi và cho phép thực hiện lại.<br>**E4. Thiếu nội dung tệp** (bước 5). Nếu không nhận được nội dung, hệ thống kết thúc thao tác mà không lưu tệp. |
| Open Issues | Nếu không chỉ định lượt, ma trận trên màn hình và tệp xuất có thể khác nhau khi xuất hiện lượt thành công mới. Màn hình hiện sử dụng ba chỉ số biểu đồ mặc định. |

**Tiêu chí nghiệm thu**

- **AC-BC05-1.** Cùng lượt và bộ lọc cho ra toàn bộ cột phù hợp, gồm cả cột ngoài trang đang xem.
- **AC-BC05-2.** CSV có ma trận và bảng chi tiết. Excel có đủ ba trang. Ô thiếu điểm hoặc tỷ lệ được để trống.
- **AC-BC05-3.** Quyền xuất tuân theo phạm vi phân tích. Cả hai định dạng đều không tạo báo cáo hay lịch sử xuất báo cáo.

**Sơ đồ và điểm vào mã nguồn**

- [exportAnalytics()](../sequence-day-du/14-bao-cao/UC_BC05-day-du.puml) · [SVG](../xem-truoc/14-bao-cao/UC_BC05-day-du.svg) · [`analytics.service.ts`](../../LMS-UI/src/app/core/services/measurement/analytics.service.ts#L17) → [`AnalyticsController.java`](../../LMS-API/src/main/java/com/hcmute/lms/lmsapi/controller/AnalyticsController.java#L75) · [`analytics-page.component.ts`](../../LMS-UI/src/app/mng/analytics/analytics-page.component.ts#L1280)
