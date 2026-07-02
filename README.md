# Merge Zip Folder

Cong cu ho tro hop nhat cac thu muc bi tach ra sau khi tai folder lon tu Google Drive va giai nen nhieu file `.zip`.

Khi Google Drive chia mot thu muc lon thanh nhieu file zip, sau khi extract ban co the nhan duoc nhieu folder rieng le co cung cau truc con. Du an nay huong toi viec quet cac folder do, gop chung noi dung ve mot folder dich, giu nguyen cau truc, phat hien file trung va xu ly xung dot an toan.

## Muc tieu

- Chon nhieu folder nguon da extract.
- Chon mot folder dich de luu ket qua hop nhat.
- Quet de quy toan bo file va folder con.
- Giu nguyen duong dan tuong doi khi merge.
- Gop cac folder trung ten vao cung mot cau truc.
- Phat hien file trung noi dung va bo qua ban sao trung lap.
- Phat hien file trung duong dan nhung khac noi dung va xu ly theo chinh sach an toan.
- Ho tro dry-run de xem ke hoach truoc khi copy that.
- Tao report sau khi hoan thanh.

## Bai toan can giai quyet

Vi du du lieu sau khi extract:

```text
Download/
|-- part1/
|   `-- Project/
|       |-- images/
|       |-- docs/
|       `-- report.docx
|-- part2/
|   `-- Project/
|       |-- images/
|       |-- videos/
|       `-- report.docx
`-- part3/
    `-- Project/
        |-- docs/
        `-- source-code/
```

Ket qua mong muon:

```text
Merged/
`-- Project/
    |-- images/
    |-- docs/
    |-- videos/
    |-- source-code/
    |-- report.docx
    `-- report_conflict_001.docx
```

Chuong trinh khong nen tao lai cac folder `part1`, `part2`, `part3` trong output, ma can lay duong dan tuong doi tu ben trong tung source root.

## Quy tac merge

### File chua ton tai o folder dich

Copy binh thuong sang folder dich theo dung duong dan tuong doi.

### File trung duong dan va giong noi dung

Neu hai file co cung relative path, cung kich thuoc va cung hash noi dung, chi giu mot ban va ghi nhan cac ban con lai la duplicate.

### File trung duong dan nhung khac noi dung

Khong overwrite mac dinh. File xung dot nen duoc doi ten:

```text
report.docx
report_conflict_001.docx
report_conflict_002.docx
```

Hoac co the dua vao folder rieng:

```text
_conflicts/Project/docs/report_from_part2.docx
```

Mac dinh nen dung che do an toan: khong xoa source, khong overwrite, duplicate thi skip, conflict thi rename.

## Cac che do hoat dong

### Safe mode

Che do mac dinh.

- Khong xoa file nguon.
- Khong ghi de file dich.
- File conflict duoc doi ten.
- Luon tao report.

### Dry-run

Chi quet va tao ke hoach merge, chua copy file that.

Report dry-run nen co:

```text
Tong file tim thay: 3,250
File se copy: 3,100
File duplicate se bo qua: 120
File conflict: 30
Dung luong can copy: 8.4 GB
```

### Overwrite

Chi nen bat khi nguoi dung chu dong chon. Day la che do rui ro vi co the ghi de file cu.

## Luong xu ly de xuat

```text
Start
  |
  v
Nhap danh sach folder nguon
  |
  v
Nhap folder dich
  |
  v
Validate input
  |
  v
Scan files recursively
  |
  v
Group files by relative path
  |
  v
Compare duplicate/conflict
  |
  v
Generate merge plan
  |
  v
Dry-run?
  |-- Yes -> Export preview report -> End
  `-- No
       |
       v
     Execute merge
       |
       v
     Export final report
       |
       v
     End
```

## Kien truc module de xuat

```text
FolderMergeApp
|-- InputHandler
|-- FolderScanner
|-- PathNormalizer
|-- DuplicateDetector
|-- ConflictResolver
|-- MergePlanner
|-- MergeExecutor
`-- ReportGenerator
```

Vai tro chinh:

- `InputHandler`: nhan source folders, destination folder va cau hinh merge.
- `FolderScanner`: quet file de quy, co the bo qua file he thong nhu `.DS_Store`, `Thumbs.db`, `desktop.ini`.
- `PathNormalizer`: chuan hoa path, tinh relative path, xu ly khac biet Windows/macOS/Linux.
- `DuplicateDetector`: so sanh relative path, size va hash.
- `ConflictResolver`: quyet dinh cach xu ly conflict.
- `MergePlanner`: tao danh sach action truoc khi copy.
- `MergeExecutor`: thuc thi copy theo plan.
- `ReportGenerator`: xuat report `.txt`, `.csv` hoac `.json`.

## Cau truc project neu dung Python

```text
folder-merge-tool/
|-- main.py
|-- config.py
|-- scanner.py
|-- merger.py
|-- duplicate_detector.py
|-- conflict_resolver.py
|-- report_generator.py
|-- models.py
|-- tests/
|   |-- test_scanner.py
|   |-- test_merger.py
|   `-- test_conflict.py
`-- README.md
```

## Lenh CLI mong muon

Merge that:

```bash
folder-merge --sources "D:/part1" "D:/part2" "D:/part3" --output "D:/MergedProject" --mode safe
```

Dry-run:

```bash
folder-merge --sources "D:/part1" "D:/part2" --output "D:/MergedProject" --dry-run
```

## Cong nghe khuyen nghi

### Khuyen nghi chinh: Python CLI truoc, GUI sau

Python phu hop nhat cho MVP vi:

- Xu ly file/folder tot voi thu vien chuan: `pathlib`, `shutil`, `hashlib`, `csv`, `json`.
- De viet CLI, de test, de debug.
- Chay duoc tren Windows, macOS va Linux.
- Co the dong goi thanh file `.exe` bang PyInstaller cho nguoi dung Windows.
- Co the mo rong len GUI bang Tkinter, PySide6 hoac PyQt sau khi logic da on dinh.

Huong nen lam:

1. Xay core merge bang Python, co unit test.
2. Tao CLI de dung that voi folder lon.
3. Them dry-run va report.
4. Khi logic on dinh, lam GUI desktop.

### Lua chon GUI tot tren Windows

Neu muc tieu la nguoi dung pho thong tren Windows, co the dung:

- `Tkinter`: don gian, co san trong Python, phu hop ban dau.
- `PySide6`: giao dien dep va chuyen nghiep hon, phu hop ban desktop nghiem tuc.
- `.NET / WPF`: rat tot neu chi tap trung Windows, xu ly quyen va tich hop he dieu hanh tot.

### Node.js/Electron

Phu hop neu muon app desktop co UI hien dai bang web technology. Tuy nhien app se nang hon va viec xu ly file lon can thiet ke can than.

### Rust

Phu hop neu can hieu nang cao, binary nho, an toan bo nho va copy folder rat lon. Nhung thoi gian phat trien se lau hon Python.

## Ve cap quyen truy cap folder

Chuong trinh co the copy va merge cac folder chi dinh neu he dieu hanh cho phep tien trinh doc folder nguon va ghi folder dich.

Tren Windows:

- Neu folder nam trong thu muc nguoi dung binh thuong nhu `Downloads`, `Documents`, o `D:` thi app co the truy cap khi nguoi dung chon duong dan hop le.
- Neu folder can quyen admin, app phai duoc chay voi quyen Administrator hoac nguoi dung phai cap lai permission cho folder.
- Neu file dang bi khoa boi chuong trinh khac, app nen bo qua file do, ghi loi vao report va tiep tuc.
- Neu lam GUI, nen dung dialog chon folder cua he dieu hanh de nguoi dung chu dong cap duong dan can xu ly.

Nen tranh yeu cau quyen admin mac dinh. Cach an toan hon la chi yeu cau quyen tren nhung folder nguoi dung da chon, va thong bao ro file/folder nao khong doc hoac ghi duoc.

## Rui ro can xu ly

- File rat lon: tinh hash theo chunk, khong doc ca file vao RAM.
- Folder dich nam trong folder nguon: phai tu choi chay de tranh quet lap vo han.
- Duong dan qua dai tren Windows: can canh bao va ghi report.
- File bi khoa hoac khong co quyen: ghi loi va tiep tuc cac file khac.
- File trung ten nhung khac noi dung: khong overwrite mac dinh.

## Lo trinh phat trien

### Giai doan 1: MVP

- Nhap source folders va destination folder.
- Scan file.
- Copy giu cau truc.
- Rename conflict.
- Xuat report `.txt`.

### Giai doan 2: Duplicate detection

- So sanh size.
- Tinh hash SHA-256 theo chunk.
- Skip duplicate.
- Report duplicate.

### Giai doan 3: Dry-run

- Tao merge plan.
- Hien thi thong ke.
- Xuat preview report.

### Giai doan 4: UX va dong goi

- Progress bar.
- Report `.csv`/`.json`.
- Cau hinh conflict policy.
- Dong goi `.exe`.

### Giai doan 5: GUI

- Chon source folders.
- Chon destination folder.
- Scan preview.
- Bang conflict.
- Nut start merge.
- Export report.

## Nguyen tac an toan mac dinh

```text
Safe mode:
- Khong xoa source
- Khong overwrite
- Duplicate thi skip
- Conflict thi rename
- Luon tao report
```

Trong bai toan nay, phan quan trong nhat khong phai copy file, ma la xac dinh dung relative path, phan biet duplicate voi conflict, va dam bao khong lam mat du lieu cua nguoi dung.
