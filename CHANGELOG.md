# Changelog

Mọi thay đổi đáng kể của skill ghi ở đây. Định dạng theo [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/), phiên bản theo [SemVer](https://semver.org/lang/vi/).

## [Unreleased]

## [1.7.0] - 2026-12-01

### Changed

- Quy trình mục tiêu phải có căn cứ và đã kiểm chứng: cổng rẽ nhánh theo giá trị phần mềm chạy thử từng nhánh bằng tài khoản vai trò thật; thực thể, bước quy trình cần căn cứ REQ/AS; chuỗi duyệt đọc nguồn pháp lý, ca kiểm thử, prototype trước khi chọn mặc định
- AG-06: bảng bàn giao giữa vai trò trước khi chọn danh sách quy trình (HG-11)

## [1.5.0] - 2026-11-26

### Changed

- Thêm mục «Quy tắc viết cho người đọc»: viết cho 11 nhóm người đọc, câu dẫn không nói quy trình nội bộ, mọi viết tắt và tiền tố mã có trong glossary/id_legend, trạng thái in nhãn thường, một ký hiệu một nghĩa; ký hiệu bước chưa có nguồn đổi từ «(GĐ)» sang «(suy luận)».

## [1.4.2] - 2026-11-25

### Added

- Tách thành repo độc lập (microservice skill): `skill.json` khai báo hợp đồng giao tiếp và skill phụ thuộc, CI kiểm tính nhất quán, Release tự đóng zip.
- Ẩn danh hoá: bỏ tham chiếu tới dự án áp dụng cụ thể; skill dùng được cho mọi dự án.

### Lịch sử trước khi tách repo

- Cập nhật 25/11/2026 (1.4.2): Mermaid của quy trình PROC theo luật ký pháp để AG-BP (B9a) sinh BPMN 2.0: mỗi bước nằm trong làn của tác nhân, điểm quyết định ghi điều kiện từng nhánh, mọi đường đều tới một điểm cuối. Lỗi ngữ nghĩa mà AG-BP phát hiện được trả về B9.
- Cập nhật 21/11/2026 (1.4.1): kịch bản đối chiếu B16 không còn là tài liệu agent sinh; quyết định `ASK_IN_DEMO` do BA đưa vào kịch bản demo.
- Cập nhật 20/11/2026 (phương án C): B9 bỏ cột Loại (ACT), Tác nhân và Thay đổi (UC); §3 tách 3.2 UC sửa, 3.3 UC đề xuất loại.
- Phiên bản: 1.3 (20/11/2026: tài liệu B9 chỉ giữ định nghĩa — liên kết REQ, JOB, nguồn, vấn đề mở theo REQ và độ phủ Q1, Q6 thuộc RTM TL-04; §2, §3, §5 ghi rõ RTM D05/D06/D08 là bản sao, giá trị trùng bản sao; JSON giữ nguyên) · 1.2 (18/11/2026: tài liệu B9 riêng trong bộ sáu tài liệu Pha B, §1 «Phạm vi tài liệu», UC mới/sửa/đề xuất loại, thứ tự chọn D/REQ → GD → hiện trạng, câu hỏi mới → GAP Pha A) · Đầu vào: REQ kèm công việc JOB (AG-02, Code Node B5) + đề xuất AG-05 (Bước 8) + danh mục chức năng hiện có (AG-MT, B5a, nếu đã có phần mềm) + giả định GD (TL-01) + GAP (AG-03); từ vòng 2: delta nghiệp vụ từ AG-09 (Bước 15) · Đầu ra bàn giao cho AG-07 (Bước 10 · Thiết kế luồng & danh mục màn hình); sau này làm nền cho AG-10 (Bước 16 · Đặc tả chức năng).
