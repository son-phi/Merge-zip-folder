# Phân tích & thiết kế chương trình hợp nhất folder sau khi extract từ Google Drive

## 1. Bối cảnh bài toán

Khi tải một thư mục lớn từ Google Drive, Google thường chia dữ liệu thành nhiều file `.zip`. Sau khi extract, dữ liệu có thể bị tách thành nhiều folder khác nhau, ví dụ:

```text
Download/
├── part1/
│   └── Project/
│       ├── images/
│       ├── docs/
│       └── report.docx
├── part2/
│   └── Project/
│       ├── images/
│       ├── videos/
│       └── report.docx
└── part3/
    └── Project/
        ├── docs/
        └── source-code/
```

Mục tiêu là tạo một chương trình giúp **gộp các folder bị tách rời này thành một folder hoàn chỉnh**, giữ đúng cấu trúc thư mục con, tránh mất file, phát hiện file trùng, và xử lý xung đột an toàn.

---

## 2. Mục tiêu của chương trình

Chương trình cần giải quyết các mục tiêu chính:

1. Cho phép người dùng chọn nhiều folder nguồn.
2. Cho phép chọn một folder đích để chứa kết quả hợp nhất.
3. Tự động duyệt toàn bộ folder con và file bên trong.
4. Giữ nguyên cấu trúc thư mục ban đầu.
5. Nếu folder trùng tên thì gộp nội dung vào cùng một folder.
6. Nếu file trùng đường dẫn:

   * Nếu nội dung giống nhau thì chỉ giữ một bản.
   * Nếu nội dung khác nhau thì không ghi đè ngay, mà tạo file conflict hoặc báo cho người dùng.
7. Có chế độ xem trước trước khi chạy thật.
8. Có log hoặc report sau khi hoàn thành.

---

## 3. Phạm vi chức năng

### 3.1. Chức năng chính

| Mã | Chức năng            | Mô tả                                                      |
| -- | -------------------- | ---------------------------------------------------------- |
| F1 | Chọn folder nguồn    | Người dùng chọn nhiều folder đã extract                    |
| F2 | Chọn folder đích     | Chọn nơi lưu folder sau khi hợp nhất                       |
| F3 | Quét dữ liệu         | Duyệt toàn bộ file/folder trong các nguồn                  |
| F4 | Tạo kế hoạch merge   | Xác định file nào copy, file nào bỏ qua, file nào conflict |
| F5 | Hợp nhất folder      | Copy dữ liệu vào folder đích theo đúng cấu trúc            |
| F6 | Phát hiện trùng file | So sánh file theo đường dẫn, kích thước và hash            |
| F7 | Xử lý conflict       | Đổi tên file hoặc đưa vào thư mục conflict                 |
| F8 | Xuất báo cáo         | Tạo file log ghi lại kết quả merge                         |

---

## 4. Yêu cầu chức năng chi tiết

### 4.1. Nhập folder nguồn

Người dùng có thể nhập nhiều folder nguồn, ví dụ:

```text
D:/GoogleDriveExtract/part1
D:/GoogleDriveExtract/part2
D:/GoogleDriveExtract/part3
```

Chương trình kiểm tra:

* Folder có tồn tại không.
* Folder có quyền đọc không.
* Folder có bị trùng với folder đích không.
* Folder có rỗng không.

---

### 4.2. Nhập folder đích

Người dùng chọn folder đích, ví dụ:

```text
D:/MergedProject
```

Chương trình nên khuyến nghị folder đích là folder mới, không nằm bên trong folder nguồn, để tránh lỗi lặp vô hạn hoặc ghi đè nhầm.

---

### 4.3. Quét cấu trúc folder

Chương trình sẽ duyệt đệ quy toàn bộ file trong từng folder nguồn.

Ví dụ:

```text
part1/Project/docs/a.docx
part2/Project/docs/b.docx
part3/Project/images/logo.png
```

Sau khi quét, chương trình lưu thông tin từng file dưới dạng bản ghi:

```text
FileRecord:
- source_path: đường dẫn thật của file
- relative_path: đường dẫn tương đối dùng để merge
- file_name: tên file
- size: dung lượng
- modified_time: thời gian sửa đổi
- hash: mã kiểm tra nội dung file, ví dụ SHA-256
```

---

## 5. Vấn đề quan trọng: xác định relative path

Đây là phần rất quan trọng.

Giả sử có cấu trúc:

```text
part1/Project/docs/a.docx
part2/Project/docs/b.docx
```

Khi merge, chương trình không nên tạo:

```text
Merged/
├── part1/
└── part2/
```

Mà nên tạo:

```text
Merged/
└── Project/
    └── docs/
        ├── a.docx
        └── b.docx
```

Vì vậy chương trình cần xác định đường dẫn tương đối từ từng folder nguồn.

Ví dụ:

```text
source root: part1
file thật: part1/Project/docs/a.docx
relative path: Project/docs/a.docx
```

Khi copy sang folder đích:

```text
Merged/Project/docs/a.docx
```

---

## 6. Quy tắc xử lý file trùng

Đây là phần quan trọng nhất để tránh mất dữ liệu.

### Trường hợp 1: File chưa tồn tại ở folder đích

Copy bình thường.

Ví dụ:

```text
Project/docs/a.docx
```

Nếu folder đích chưa có file này, chương trình copy vào:

```text
Merged/Project/docs/a.docx
```

---

### Trường hợp 2: File trùng đường dẫn và giống nội dung

Ví dụ:

```text
part1/Project/docs/report.docx
part2/Project/docs/report.docx
```

Nếu hai file có cùng nội dung, chương trình chỉ giữ một bản.

Cách kiểm tra:

1. So sánh dung lượng.
2. Nếu dung lượng giống nhau, tính hash.
3. Nếu hash giống nhau, coi là file trùng hoàn toàn.
4. Ghi vào report là file duplicate và đã skip.

---

### Trường hợp 3: File trùng đường dẫn nhưng khác nội dung

Ví dụ:

```text
part1/Project/docs/report.docx
part2/Project/docs/report.docx
```

Nhưng nội dung khác nhau.

Không được ghi đè trực tiếp, vì có thể mất dữ liệu.

Cách xử lý an toàn:

```text
Merged/Project/docs/report.docx
Merged/Project/docs/report_conflict_001.docx
```

Hoặc đưa vào folder riêng:

```text
Merged/_conflicts/Project/docs/report_from_part2.docx
```

Khuyến nghị mặc định: **không overwrite**, luôn rename file conflict.

---

## 7. Các chế độ hoạt động

### 7.1. Chế độ an toàn

Đây nên là chế độ mặc định.

Đặc điểm:

* Không xóa file nguồn.
* Không ghi đè file đích.
* File conflict sẽ được đổi tên.
* Có report sau khi chạy.

Ví dụ:

```text
report.docx
report_conflict_001.docx
report_conflict_002.docx
```

---

### 7.2. Chế độ dry-run

Chế độ này chỉ quét và tạo kế hoạch, chưa copy file thật.

Ví dụ report:

```text
Tổng file tìm thấy: 3,250
File sẽ copy: 3,100
File duplicate sẽ bỏ qua: 120
File conflict: 30
Dung lượng cần copy: 8.4 GB
```

Chế độ này giúp người dùng kiểm tra trước khi chạy thật.

---

### 7.3. Chế độ overwrite

Chỉ dùng khi người dùng chủ động chọn.

Ví dụ:

```text
Nếu file trùng đường dẫn, lấy file mới hơn ghi đè file cũ.
```

Chế độ này rủi ro hơn, không nên đặt làm mặc định.

---

## 8. Thiết kế luồng xử lý tổng quát

Quy trình xử lý có thể chia thành 7 bước:

```text
Bước 1: Người dùng chọn nhiều folder nguồn
Bước 2: Người dùng chọn folder đích
Bước 3: Chương trình kiểm tra đầu vào
Bước 4: Chương trình quét toàn bộ file/folder
Bước 5: Chương trình tạo kế hoạch merge
Bước 6: Người dùng xem trước kết quả
Bước 7: Chương trình thực hiện copy và xuất report
```

Luồng chi tiết:

```text
Start
  ↓
Nhập danh sách folder nguồn
  ↓
Nhập folder đích
  ↓
Validate input
  ↓
Scan files recursively
  ↓
Group files by relative path
  ↓
Compare duplicate/conflict
  ↓
Generate merge plan
  ↓
Dry-run?
  ├── Yes → Export preview report → End
  └── No
       ↓
     Execute merge
       ↓
     Export final report
       ↓
     End
```

---

## 9. Thiết kế kiến trúc chương trình

Chương trình có thể chia thành các module sau:

```text
FolderMergeApp
├── InputHandler
├── FolderScanner
├── PathNormalizer
├── DuplicateDetector
├── ConflictResolver
├── MergePlanner
├── MergeExecutor
└── ReportGenerator
```

### 9.1. InputHandler

Nhiệm vụ:

* Nhận folder nguồn.
* Nhận folder đích.
* Nhận cấu hình merge.
* Kiểm tra đường dẫn hợp lệ.

---

### 9.2. FolderScanner

Nhiệm vụ:

* Duyệt toàn bộ file trong các folder nguồn.
* Bỏ qua file hệ thống không cần thiết nếu cần, ví dụ:

  * `.DS_Store`
  * `Thumbs.db`
  * desktop.ini

---

### 9.3. PathNormalizer

Nhiệm vụ:

* Chuẩn hóa đường dẫn.
* Xử lý dấu `/` và `\` giữa Windows, macOS, Linux.
* Tính relative path.
* Tránh lỗi do tên folder giống nhau.

---

### 9.4. DuplicateDetector

Nhiệm vụ:

* Kiểm tra file trùng.
* So sánh theo:

  * relative path
  * size
  * hash

Không nên tính hash ngay từ đầu cho tất cả file nếu folder rất lớn, vì sẽ chậm. Có thể tối ưu:

1. So sánh relative path trước.
2. Nếu trùng relative path thì mới so sánh size.
3. Nếu size giống nhau thì mới tính hash.
4. Nếu hash giống nhau thì duplicate.
5. Nếu hash khác nhau thì conflict.

---

### 9.5. ConflictResolver

Nhiệm vụ:

* Quyết định cách xử lý file conflict.
* Mặc định đổi tên file conflict.
* Có thể hỗ trợ các policy:

  * rename
  * skip
  * overwrite newer
  * overwrite larger
  * move to `_conflicts`

Khuyến nghị mặc định:

```text
rename conflict file
```

Ví dụ:

```text
image.png
image_conflict_001.png
image_conflict_002.png
```

---

### 9.6. MergePlanner

Nhiệm vụ:

Tạo danh sách hành động trước khi copy thật.

Ví dụ:

```text
MergeAction:
- action_type: COPY
- source_path: part1/Project/docs/a.docx
- target_path: Merged/Project/docs/a.docx
```

Các loại action:

```text
COPY
SKIP_DUPLICATE
RENAME_CONFLICT
SKIP_ERROR
```

---

### 9.7. MergeExecutor

Nhiệm vụ:

* Tạo folder đích nếu chưa có.
* Copy file theo kế hoạch.
* Không ghi đè nếu chưa được phép.
* Hiển thị tiến trình.
* Ghi lỗi nếu có file không copy được.

---

### 9.8. ReportGenerator

Nhiệm vụ:

Tạo báo cáo sau khi chạy.

Ví dụ:

```text
merge_report.txt
merge_report.csv
```

Nội dung report:

```text
Tổng số file đã quét
Tổng số file đã copy
Tổng số file duplicate
Tổng số file conflict
Tổng số lỗi
Danh sách file conflict
Danh sách file bị lỗi quyền truy cập
Thời gian bắt đầu
Thời gian kết thúc
```

---

## 10. Thiết kế dữ liệu

### 10.1. FileRecord

```text
FileRecord
- id
- source_root
- source_path
- relative_path
- file_name
- extension
- size
- modified_time
- hash
```

### 10.2. MergeAction

```text
MergeAction
- action_type
- source_path
- target_path
- reason
- status
```

Ví dụ:

```text
action_type: RENAME_CONFLICT
source_path: part2/Project/report.docx
target_path: Merged/Project/report_conflict_001.docx
reason: Same relative path but different content
status: pending
```

### 10.3. MergeReport

```text
MergeReport
- total_files
- copied_files
- skipped_duplicates
- conflicts
- errors
- total_size
- start_time
- end_time
```

---

## 11. Thuật toán xử lý chính

### 11.1. Thuật toán tổng quát

```text
Input:
- source_folders[]
- destination_folder
- merge_policy

Output:
- merged folder
- report file

Algorithm:
1. Validate source_folders and destination_folder
2. Initialize empty file index
3. For each source folder:
     Scan recursively all files
     Calculate relative path
     Add file record to index
4. Group files by relative path
5. For each group:
     If group has 1 file:
         Add COPY action
     Else:
         Compare files
         If files are identical:
             Add COPY first file
             Add SKIP_DUPLICATE for others
         Else:
             Add COPY first file
             Add RENAME_CONFLICT for others
6. If dry-run:
     Export preview report
     Stop
7. Execute merge actions
8. Export final report
```

---

## 12. Ví dụ xử lý thực tế

### Input

```text
part1/
└── Project/
    ├── docs/
    │   └── report.docx
    └── images/
        └── logo.png

part2/
└── Project/
    ├── docs/
    │   └── report.docx
    └── videos/
        └── intro.mp4
```

### Trường hợp report.docx giống nhau

Output:

```text
Merged/
└── Project/
    ├── docs/
    │   └── report.docx
    ├── images/
    │   └── logo.png
    └── videos/
        └── intro.mp4
```

Report:

```text
Copied: logo.png
Copied: intro.mp4
Copied: report.docx
Skipped duplicate: part2/Project/docs/report.docx
```

---

### Trường hợp report.docx khác nhau

Output:

```text
Merged/
└── Project/
    ├── docs/
    │   ├── report.docx
    │   └── report_conflict_001.docx
    ├── images/
    │   └── logo.png
    └── videos/
        └── intro.mp4
```

Report:

```text
Conflict detected:
- part1/Project/docs/report.docx
- part2/Project/docs/report.docx

Resolution:
- Kept as report.docx
- Renamed second file to report_conflict_001.docx
```

---

## 13. Giao diện chương trình

Có thể làm theo 2 hướng.

### 13.1. Phiên bản CLI

Phù hợp để làm nhanh, dễ test, dễ chạy trên Windows/macOS/Linux.

Ví dụ lệnh:

```bash
folder-merge --sources "D:/part1" "D:/part2" "D:/part3" --output "D:/MergedProject" --mode safe
```

Dry-run:

```bash
folder-merge --sources "D:/part1" "D:/part2" --output "D:/MergedProject" --dry-run
```

Ưu điểm:

* Dễ xây dựng.
* Phù hợp cho folder lớn.
* Dễ log.
* Dễ chạy lại nhiều lần.

---

### 13.2. Phiên bản GUI

Phù hợp với người dùng phổ thông.

Giao diện có thể gồm:

```text
[Add Source Folder]
[Remove Source Folder]
[Select Destination Folder]

Merge Mode:
(o) Safe rename conflict
( ) Skip conflict
( ) Overwrite newer file

[ ] Dry-run only
[ ] Ignore system files
[ ] Preserve modified time

[Scan]
[Start Merge]
[Export Report]
```

Ưu điểm:

* Dễ dùng.
* Không cần nhớ lệnh.
* Phù hợp cho người không quen terminal.

Nhược điểm:

* Mất thời gian xây dựng hơn CLI.
* Cần xử lý giao diện, progress bar, lỗi UI.

---

## 14. Công nghệ đề xuất

### Lựa chọn 1: Python

Phù hợp nhất cho bài toán này.

Lý do:

* Xử lý file/folder rất tốt.
* Có sẵn thư viện chuẩn:

  * `os`
  * `pathlib`
  * `shutil`
  * `hashlib`
  * `csv`
  * `json`
* Dễ làm CLI.
* Có thể mở rộng GUI bằng Tkinter hoặc PyQt.

Khuyến nghị:

```text
MVP nên làm bằng Python CLI trước.
Sau đó mới phát triển GUI nếu cần.
```

---

### Lựa chọn 2: Node.js

Phù hợp nếu muốn tích hợp với app desktop bằng Electron.

Ưu điểm:

* Dễ làm giao diện desktop.
* Phù hợp nếu sau này muốn app đẹp.

Nhược điểm:

* Xử lý file lớn cần cẩn thận hơn.
* Setup app desktop phức tạp hơn Python CLI.

---

### Lựa chọn 3: Java

Phù hợp nếu muốn làm bài theo hướng OOP rõ ràng.

Ưu điểm:

* Cấu trúc class rõ.
* Phù hợp để trình bày môn học phần mềm.

Nhược điểm:

* Code dài hơn Python.
* Làm CLI được nhưng thao tác file không ngắn gọn bằng Python.

---

## 15. Yêu cầu phi chức năng

| Nhóm yêu cầu      | Nội dung                                          |
| ----------------- | ------------------------------------------------- |
| An toàn dữ liệu   | Không xóa source folder, không overwrite mặc định |
| Hiệu năng         | Duyệt folder lớn, không load toàn bộ file vào RAM |
| Độ tin cậy        | Có report, có log lỗi                             |
| Dễ dùng           | Có CLI đơn giản, sau này có thể có GUI            |
| Mở rộng           | Hỗ trợ thêm policy conflict khác                  |
| Đa nền tảng       | Chạy trên Windows/macOS/Linux                     |
| Khả năng kiểm thử | Có dry-run và unit test                           |

---

## 16. Các rủi ro cần xử lý

### 16.1. File quá lớn

Không nên đọc toàn bộ file vào RAM để tính hash.

Cách xử lý:

```text
Đọc file theo từng chunk nhỏ, ví dụ 4MB/lần.
```

---

### 16.2. File bị khóa hoặc không có quyền đọc

Ví dụ file đang mở trong Word hoặc bị Windows khóa.

Cách xử lý:

* Bỏ qua file đó.
* Ghi vào report.
* Không dừng toàn bộ chương trình.

---

### 16.3. Đường dẫn quá dài

Trên Windows có thể gặp lỗi đường dẫn quá dài.

Cách xử lý:

* Cảnh báo người dùng.
* Ghi vào report.
* Có thể hỗ trợ chuẩn hóa path sau.

---

### 16.4. Tên file không hợp lệ

Một số file khi tải từ hệ thống khác có thể có ký tự đặc biệt.

Cách xử lý:

* Giữ nguyên nếu hệ điều hành cho phép.
* Nếu không copy được, ghi lỗi vào report.

---

### 16.5. Folder đích nằm trong folder nguồn

Đây là lỗi nguy hiểm vì chương trình có thể quét cả file vừa copy ra.

Cách xử lý:

```text
Nếu destination nằm trong source thì từ chối chạy.
```

---

## 17. Kế hoạch kiểm thử

### 17.1. Test case cơ bản

| Mã   | Tình huống                           | Kết quả mong muốn               |
| ---- | ------------------------------------ | ------------------------------- |
| TC01 | Một folder nguồn, folder đích rỗng   | Copy toàn bộ file               |
| TC02 | Nhiều folder nguồn, không trùng file | Merge đầy đủ                    |
| TC03 | Nhiều folder có folder con trùng tên | Gộp đúng cấu trúc               |
| TC04 | File trùng tên, cùng nội dung        | Giữ một bản, skip duplicate     |
| TC05 | File trùng tên, khác nội dung        | Rename conflict                 |
| TC06 | Folder nguồn không tồn tại           | Báo lỗi                         |
| TC07 | Folder đích nằm trong folder nguồn   | Từ chối chạy                    |
| TC08 | Dry-run mode                         | Chỉ xuất report, không copy     |
| TC09 | File bị khóa                         | Bỏ qua file, ghi report         |
| TC10 | Folder rất lớn                       | Chạy ổn định, không quá tốn RAM |

---

## 18. Lộ trình phát triển

### Giai đoạn 1: MVP

Mục tiêu: chạy được chức năng chính bằng CLI.

Bao gồm:

* Nhập source folders.
* Nhập destination folder.
* Scan file.
* Copy giữ cấu trúc.
* Rename conflict.
* Xuất report `.txt`.

---

### Giai đoạn 2: Bổ sung phát hiện duplicate

Bao gồm:

* So sánh size.
* Tính hash.
* Skip file giống hệt nhau.
* Report duplicate.

---

### Giai đoạn 3: Bổ sung dry-run

Bao gồm:

* Quét dữ liệu trước.
* Hiển thị kế hoạch merge.
* Không copy file thật.
* Xuất preview report.

---

### Giai đoạn 4: Nâng cấp UX

Bao gồm:

* Progress bar.
* Log đẹp hơn.
* File report dạng CSV/JSON.
* Cấu hình merge mode.

---

### Giai đoạn 5: Làm GUI

Bao gồm:

* Chọn folder bằng giao diện.
* Nút Scan.
* Nút Merge.
* Bảng hiển thị conflict.
* Progress bar.
* Export report.

---

## 19. Thiết kế thư mục project

Nếu làm bằng Python, có thể tổ chức như sau:

```text
folder-merge-tool/
├── main.py
├── config.py
├── scanner.py
├── merger.py
├── duplicate_detector.py
├── conflict_resolver.py
├── report_generator.py
├── models.py
├── tests/
│   ├── test_scanner.py
│   ├── test_merger.py
│   └── test_conflict.py
└── README.md
```

Vai trò từng file:

```text
main.py                 Điểm bắt đầu chương trình
config.py               Lưu cấu hình mặc định
scanner.py              Quét folder
merger.py               Thực hiện copy/merge
duplicate_detector.py   Kiểm tra file trùng
conflict_resolver.py    Xử lý file conflict
report_generator.py     Xuất báo cáo
models.py               Định nghĩa FileRecord, MergeAction
tests/                  Chứa test case
README.md               Hướng dẫn sử dụng
```

---

## 20. Kết luận thiết kế

Chương trình nên được xây dựng theo hướng **an toàn dữ liệu trước, tối ưu sau**.

Phiên bản đầu tiên nên là CLI bằng Python vì dễ làm, dễ kiểm thử, dễ chạy với folder lớn. Logic quan trọng nhất không phải là copy file, mà là:

```text
1. Xác định đúng relative path
2. Merge folder con đúng cấu trúc
3. Không ghi đè file trùng một cách nguy hiểm
4. Phân biệt duplicate và conflict
5. Có dry-run và report
```

Chế độ mặc định nên là:

```text
Safe mode:
- Không xóa source
- Không overwrite
- Duplicate thì skip
- Conflict thì rename
- Luôn tạo report
```

Đây là hướng phù hợp để xử lý tình huống thực tế khi Google Drive chia folder lớn thành nhiều file zip, khiến dữ liệu sau khi extract bị phân tách thành nhiều folder nhỏ.
