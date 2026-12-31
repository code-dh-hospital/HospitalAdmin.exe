<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1231.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612313-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612313-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612313-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tab **Cấu hình CTS Viettel**: chỉnh cỡ từng phần của khung chữ ký (ảnh, người ký, chức danh, ngày ký, dấu tích) từ 50% đến 200%, độ đậm nét ký, chữ đậm từng dòng, độ dày viền; ô mẫu đổi ngay và báo khi khung không đủ chỗ. Thêm công tắc lấy chức danh theo loại nhân viên khi phiếu không ghi (mặc định tắt).
- 🐛: Chữ ký trên khung Viettel nhỏ và nhạt khi in: nay phóng to và làm đậm được, không sửa ảnh gốc.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột. Đơn vị chưa chỉnh thì khung ký giữ như cũ.
- 📕: Cần `DH.ChuKySo.dll` 24.26.1231.1 và dịch vụ ký số Go 1.26.1231.3 trở lên. Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md)). Mô tả: [Mo-ta-tolaptrinh-316-khung-chu-ky-viettel-anh-chu-ky.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-316-khung-chu-ky-viettel-anh-chu-ky.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-tolaptrinh-316-khung-chu-ky-viettel-anh-chu-ky.md))
  - ![Ảnh 150%, nét đậm vừa](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-co-anh-150-dam-vua.png)
  - ![Cỡ và kiểu riêng từng phần](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-co-rieng-tung-phan.png)
  - ![Phiếu đã ký trước và sau - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-co-tung-phan-pdf-truoc-sau.png)

## [v.3.26.1231.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612312-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin | `TOLAPTRINH#306` · `#75384`] Tích hợp `OTH.XForms.v.1.0.v.1.26.1231.1` & `OTH.Adapter.v.1.26.1231.3`: phân tab con **"Giường bệnh"** (`tabNoiTruSub` → `tabPageGiuongBenh`) bên trong thẻ **Nội trú** của `XFrmOptionAdmin` (`UcOptionNoiTru`) và bổ sung `HyperlinkLabelControl` (`lnkHuongDanGiuongBenh`) mở trang Wiki hướng dẫn cấu hình giường bệnh nội trú.
- 🐛: Đảm bảo link Wiki bấm mở được ở cả chế độ Xem và Chỉnh (`SetReadOnly`), giữ nguyên cấu hình Zero-DDL `current.coderun` (`noitru_option`); đồng bộ script SQL admin `fn_check_sudung` (`proargnames` guard + `RETURN;` chống `42P13`) và mục `4.1` tài liệu rollout.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/306
- 📗: Zero-DDL ở tầng UI (`current.coderun`, `code = 'noitru_option'`); cập nhật hàm `current.fn_check_sudung` an toàn `lock_timeout = '5s'` & `proargnames` guard (tương thích PG `9.4+`).
- 📕: [Huong-dan-cau-hinh-va-su-dung-giuong-benh-noi-tru.md](../../Mo-ta-he-thong/NOITRU/Huong-dan-cau-hinh-va-su-dung-giuong-benh-noi-tru.md)
- ![XFrmOptionAdmin - Thẻ Nội trú - Tab Giường bệnh](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612310919-968_capture_e2e-306-v4-admin_1798708765964.png)

## [v.3.26.1231.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612311-NasDHSolutions.json)</sup></sup></sub>
- ✨: HospitalAdmin → Công cụ hỗ trợ → Cấu hình dịch vụ ký số: thêm tab **Cấu hình CTS Viettel** - bật/tắt ảnh chữ ký, người ký, chức danh, ngày ký, viền, dấu tích; chọn ảnh bên trái, bên phải hoặc phía trên; ô chữ ký mẫu thay đổi ngay theo lựa chọn. Danh mục chứng thư số: thêm nút **Ảnh chữ ký** (xem, đổi `current.dmnhanvien.chuky`) và nút **Cấu hình CTS Viettel** (chỉ hiện khi chọn loại Viettel).
- 🐛: Ký PDF 1 người bằng Viettel MySign không kèm metadata: dịch vụ ký ghi tài khoản chứng thư làm người ký; nay gửi `manv` nên ghi đúng mã nhân viên.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/316
- 📗: Không thêm bảng, cột. Cấu hình lưu khóa `VIETTEL_KHUNG_KY` (JSON) trong dòng `dhchukyso_cauhinh` của `current.coderun`; thay đổi cấu hình và ảnh ghi `current.nhatky`.
- 📕: Cần cập nhật cả dịch vụ ký số Go và `DH.ChuKySo.dll`. Chưa cấu hình thì khung ký giữ như cũ. Mô tả: [Mo-ta-tolaptrinh-316-khung-chu-ky-viettel-anh-chu-ky.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-316-khung-chu-ky-viettel-anh-chu-ky.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-tolaptrinh-316-khung-chu-ky-viettel-anh-chu-ky.md)). Hướng dẫn: [Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Huong-dan-cau-hinh-khung-chu-ky-viettel-tolaptrinh-316.md))
  - ![Tab Cấu hình CTS Viettel trong HospitalAdmin](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-hosadmin-frmcauhinhdichvukyso-tab-viettel-trong-his.png)
  - ![Ô chữ ký mẫu theo 4 lựa chọn](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-khungkyviettel-o-chu-ky-mau.png)
  - ![Danh mục chứng thư số có 2 nút mới](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-frmthongtincts-nut-moi.png)
  - ![Đổi ảnh chữ ký nhân viên](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukyso-frmanhchuky-chon-anh.png)
  - ![Chữ ký trên PDF - máy chủ Viettel giả lập](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-316/debug-image-dhchukysogo-khungkyviettel-pdf-da-ky.png)

## [v.3.26.1231.0]()

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Khám bệnh (`Prescription.exe`):** `FrmKhamBenh` → Tab **Đăng ký** → radio **BANT** / **Tất cả** (danh sách chờ khám & khám 2 phòng) và tab **Bệnh án ngày (Hồ sơ EMR)**.
  - **Ngoại trú PHCN (`Prescription.exe`):** `FrmBANTPHCN` (nhận viện) & `FrmTKBANTPHCN` (tổng kết): nút **`In không ký ▼`** (`btnInTK`, `btnTomTatBA`), nút **`Bệnh án mẫu`**.
  - **Quản trị (`HospitalAdmin.exe`):** `XFrmOptionAdmin` → Tab **Khám bệnh** → nhóm **Bệnh án mẫu (PA 2)**.
  - **Phiếu nghỉ ốm (`CT07` — `HosReg.Code.dll`):** `FrmNghiOm` → nút **`In & ký số DH EMR ▼`** (`btnArr.btnInan`) và màn hình cấu hình **`XFrmPrintSignConfig`** (dùng chung toàn hệ thống qua `OTH.XForms.dll`).
- **Tầng UI — Trước vs Sau:**
  - **Danh sách BANT:** *Trước:* trùng 2 dòng BN khi chuyển phòng hoặc có nhiều bản ghi xử trí (`1×2` fan-out). *Sau:* hiển thị đúng 1 dòng/lượt khám, giữ nguyên cờ `chuyen` (`1/0`) cho ca khám 2 phòng.
  - **Popup menu In & Ký số (42 form / 46+ nút):** *Trước:* bấm `In & ký số DH EMR` để lại popup menu treo đè lên hộp thoại xem trước. *Sau:* popup menu đóng hoàn toàn trước khi mở hộp thoại in/ký số.
  - **Tóm tắt & Tổng kết BANT PHCN (`FrmTKBANTPHCN`):** *Trước:* `inTongKetBANT` hardcode `pSoHoa = false` (bấm ký số vẫn mở in thường) và nút `Tóm tắt` chưa có menu hợp nhất DH-EMR. *Sau:* cả 2 tờ hành chính/tổng kết PHCN đều đi đúng luồng ký số DH-EMR; nút `Tóm tắt` (`btnTomTatBA`) có menu hợp nhất (`In & ký số DH EMR`, `In không ký`, `Xem lại các file đã ký số...`, `Cấu hình In & Ký số`).
  - **Bệnh án mẫu (PA 2) cho PHCN:** *Trước:* chưa hỗ trợ PHCN; mô tả trong `HospitalAdmin` chưa ghi PHCN. *Sau:* `FrmBANTPHCN` (12/20 trường) & `FrmTKBANTPHCN` (20/20 trường) hiện nút **`Bệnh án mẫu`** tương thích song song cả mã danh mục cũ `mahsba = 9` và mới `mahsba = 29`; `XFrmOptionAdmin` hiển thị rõ **`Chung 20, RHM 21, YHCT 26/28, PHCN 9/29`**.
  - **Phiếu nghỉ ốm (`FrmNghiOm` — `CT07`):** *Trước:* chưa có nút hợp nhất `Xem lại` / `Hủy ký số DH EMR`; ký 2 chữ ký (`046`, `044`) gửi lưu trùng cả 2 lượt và trùng `MaPhieu` Liên 1/Liên 2. *Sau:* gắn menu hợp nhất (mặc định **TẮT**, `0%` đổi hành vi KH cũ); Liên 1 giữ `MaPhieu = makb`, Liên 2 tách `MaPhieu = {makb}_Lien2`; hỗ trợ xem lại, hủy ký gộp 2 liên (`state = 5`), và bổ sung liên kết **`Xem hướng dẫn triển khai & sử dụng (Wiki) ↗`** trên `XFrmPrintSignConfig` (bấm được cả ở chế độ Xem).
- **Cách bật / tắt & mặc định an toàn:**
  - `Zero-DDL 100%` (tương thích PostgreSQL `9.4+`, không tạo/sửa bảng, cột, index hay hàm SQL).
  - `0%` bắt buộc sửa file `.repx` đơn vị (giữ tương thích ngược `100%` với dữ liệu cũ và KH chưa bật DH-EMR / chưa bật `Bệnh án mẫu`).
  - Mặc định `PrintSignUnified` cho `HosReg.Code.FrmNghiOm` và `Prescription.FrmTKBANTPHCN.TomTatBA` đang **TẮT** (`Enabled = false`); Quản trị bật riêng trong `XFrmPrintSignConfig` khi đơn vị sẵn sàng.
  - **Lưu ý vận hành dịch vụ ký số:** khuyến nghị nâng cấp dịch vụ **`dh-chukyso-go >= 1.26.1229.0`** (nhánh QT10 `EMR_KY_THEO_QUY_TRINH=true`) trên server triển khai; bản vá C# này KHÔNG nâng cấp live service trên máy chủ khách hàng và giữ nguyên tương thích fallback cho server cũ.
  - **Lưu ý mẫu in `Prescription_TomTatBANTPHCN`:** Quản trị đơn vị lưu mẫu `.repx` có marker chữ ký lần đầu trước khi ký số độc lập (đồng nhất hành vi với `Prescription_TomTatBANTChung` và `Prescription_TomTatBANTYHCT`).

- **Bảng phiên bản đồng bộ DAG (13 repo — `TOLAPTRINH#314` / `PR #917`):**

| Tầng | Repo / Module | Phiên bản trước | Phiên bản mới |
| :---: | :--- | :---: | :---: |
| DLL | `OTH` | `1.26.1230.0` | `1.26.1231.0` |
| DLL | `OTH.XForms` | `1.26.1230.3` | `1.26.1231.0` |
| DLL | `OTH.XForms.v.1.0` | `1.26.1230.5` | `1.26.1231.0` |
| DLL | `XtraRPT` | `3.26.1231.0` | `3.26.1231.1` |
| DLL | `HosPre.DataAccess` | `1.26.1231.0` | `1.26.1231.1` |
| DLL | `HosReg.Code` | `3.26.1230.2` | `3.26.1231.0` |
| EXE | `Prescription` | `3.26.1231.1` | `3.26.1231.2` |
| EXE | `Register` | `3.26.1230.2` | `3.26.1231.0` |
| EXE | `Treatment` | `4.26.1231.1` | `4.26.1231.2` |
| EXE | `Printer` | `3.26.1231.2` | `3.26.1231.3` |
| EXE | `Diagnose` | `3.26.1231.0` | `3.26.1231.1` |
| EXE | `Laboratory` | `3.26.1231.0` | `3.26.1231.1` |
| EXE | `HospitalAdmin` | `3.26.1230.5` | `3.26.1231.0` |
- **Tài liệu hướng dẫn (Wiki):** https://i.dh-his.com/dh-assets/dh-huong-dan

---

### Phần 2 — Chi tiết thay đổi (Tầng Code, Phạm vi ảnh hưởng / Blast Radius & Kiểm chứng)

- **Tầng Code & phạm vi ảnh hưởng (blast radius):**
  - `[A]` **`HosPre.DataAccess`** (`DmBenhNhanAdapter.GetDSBenhNhan`, `GetDSBenhNhanCC`, `BNNoiTruAdapter.InsBANgoaiTru`): bỏ join `NV × TT` gây fan-out `1×2`, thay cờ `chuyen` bằng `EXISTS` 1:1 trên `current.chuyenphong`, đổi lọc ngày sang khoảng SARGable `>= :ngay_tu AND < :ngay_den` kèm neo index `KB.thangkt`/`KB.namkt` (nhánh không phải `p48h`), gỡ 2 `LEFT JOIN` chết; bổ sung kiểm tra idempotency `bnnoitru` và cập nhật `current.khambenh.maxt = '07'` trong cùng transaction có phạm vi `WHERE madv = :madv AND maphong = :maphong AND COALESCE(maba, '') = '' AND xoa = 0` (bảo toàn 100% quy tắc `TOLAPTRINH#299` / `PR #879`). Đồng bộ state `maxt` tại `Prescription/Forms/FrmKhamBenh.EmrBantTab.cs` & `UcEmrBantWorkspace.CoBenhAnHienTai`. **Blast radius:** chỉ ảnh hưởng truy vấn danh sách BN khám bệnh / cấp cứu và thao tác lập BANT.
  - `[B]` **`XtraRPT`** (`UnifiedPrintSignButtonHelper.DispatchMenuActionDeferred`), **`OTH`** (`ReportSignPresetCatalog.cs`), **`Prescription`** (`FrmTKBANTPHCN.cs`): trì hoãn callback popup menu qua `BeginInvoke` (có kiểm `IsDisposed`/`IsHandleCreated`, cờ chống re-entrancy `_isDispatchingMenuAction`, không dùng `Application.DoEvents()`) cho cả 3 nhánh menu (`UIContextMenu`, `DXPopupMenu`, `ContextMenuStrip`) — **blast radius:** khắc phục triệt để treo popup cho `42` form / `46+` nút toàn hệ thống. Sửa `inTongKetBANT(bool pSoHoa)` truyền đúng `pSoHoa` cho cả 2 tờ PHCN; bổ sung `InitUnifiedPrintSignTomTatBA`, `manv_bacsi` fallback, `ApDungCheckboxTomTatBenhAn`, `DHEmrContext` (`BA_NGOAITRU_PHCN`, `MaPhieu = "TOM_TAT"`) và preset `Prescription_TomTatBANTPHCN`.
  - `[C]` **`Prescription`** (`FrmBANTPHCN.cs`, `FrmBANTPHCN.BantMau.cs`, `FrmTKBANTPHCN.cs`, `FrmTKBANTPHCN.BantMau.cs`, `BantMauFieldRegistry.cs`, `BantMauRepository.cs`, `BantMauReportPreviewHelper.cs`, `FrmBantMauPicker.cs`, `FrmBantMauDesigner.cs`, `Prescription.csproj`) & **`OTH.XForms.v.1.0`** (`XFrmOptionAdmin.cs`): mở rộng 20 trường mẫu PHCN, xem trước 2 tờ `xtraPHCN_PhanChung` & `xtraPHCN_TongKetBA` (`0% PII` placeholder), dùng `DmHsbaResolver.IsBantMaHsbaPHCN` / `GetBantEquivalentMaHsba` (không hardcode `"29"`), cập nhật mô tả `grpBantMau`. **Blast radius:** chỉ kích hoạt khi Admin bật `khambenh_option.BantMauEnable = true`.
  - `[D]` **`XtraRPT`** (`ClsXtraRPT.chukyso.cs`, `ClsXtraRPT.void.baseCreateRptIn.cs`), **`HosReg.Code`** (`FrmNghiOm.cs`), **`OTH.XForms`** (`XFrmPrintSignConfig.cs`):
    - **Kiểm định nguyên tắc 3 tầng DH-EMR:** tuân thủ 100% — form C# truyền đủ `DHEmrContext` / `MaNvTrinhKy` / `NguoiThaoTac`; `XtraRPT` không tự khóa tài khoản/người ký theo thứ tự, không lọc `dmcts` mới, không gửi `manv_dang_nhap=""`, không chạm `kyso/api.go`; quyền ký do Go/NodeJS quyết định qua `EMR_KY_THEO_QUY_TRINH`.
    - **Blast radius `[D.1]` (`GoiKySoPdf` + nhánh fallback `ClsXtraRPT.chukyso.cs`):** tính `remainingSteps` thực tế sau probe và bổ sung tham số `autoSkipIntermediateSave` để gửi `isSaveFile = false` cho bước trung gian `0..N-2` và `isSaveFile = true` cho bước cuối `N-1` (vá lỗi trước đây `GoiKySoPdf` bỏ qua `laBuocCuoi` khi `KyTrungGianKhongLuuFile = false`). Giữ nguyên `100%` JSON payload cho phiếu 1 chữ ký, phiếu không có `EmrContext.IdHoSo` (BAĐT), trường hợp caller chủ động truyền `KySoOption.IsSaveFile`, và nhánh QT10 trên server mới. Nếu bước giữa lỗi (`step 1` throw), bước 0 không để lại file mồ côi trên server.
    - **`FrmNghiOm` (`CT07`):** tách helper `BuildNghiOmEmrContext(bool isLien2)` (Liên 1 = `makb`, Liên 2 = `{makb}_Lien2`, đúng `LoaiHoSoKcb`/`MaBa`), gắn `UnifiedPrintSignButtonHelper` (`FunctionKey = "HosReg.Code.FrmNghiOm"`), Preview Liên 1 rồi Liên 2 (`SkipAdminDesignPrompt = true`), `HuyKySoDhEmrNghiOm` idempotent qua `XMsgBox.Ques` + `MarkCancelledState` (`state = 5`), và bỏ các lệnh `CreateXtrRpt` thừa với `htPara` rỗng. Sửa null-check `option` trước `option.SkipAdminDesignPrompt` trong `ClsXtraRPT.void.baseCreateRptIn.cs`.
    - **`XFrmPrintSignConfig`:** gắn hyperlink `lnkHuongDanPrintSignWiki` trỏ tới `https://i.dh-his.com/dh-assets/dh-huong-dan` (`UseMnemonic = false`, `try/catch` + `XMsgBox.Warn`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/314
- 📗: `Zero-DDL 100%` (PostgreSQL `9.4+`) · `0%` bắt buộc sửa `.repx` · dùng `XMsg` / `XMsgBox` chuẩn hệ thống · không chạm `FrmCauHinhMay.cs` · không thêm biến môi trường ngoài `EMR_KY_THEO_QUY_TRINH`.
- 📕: Đã review độc lập chỉ-đọc (vá sạch 2 P0 + 8 P1 + 1 P0 bổ sung tại `GoiKySoPdf` và 1 lỗi z-order kiểm định E2E) · MSBuild Release `0` lỗi toàn DAG · Unit tests `15/15 PASS` · Benchmark đa DB (`77154`, `96148`, `96152`, `92007`) `EXACT MATCH`, nhanh hơn `1.8×–7.8×`, giảm buffers `3×–27×` (ca fan-out `1×2` giảm từ `2 → 1` dòng) · Test giao dịch khám 2 phòng `PASS` · 10 ảnh E2E WinForms `0% PII` (`HTTP 200`):

![Radio BANT trên FrmKhamBenh hết trùng 2 dòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-779_capture_agent-frmmain-9aud_1798664350067.png)

![Danh sách Tất cả trên FrmKhamBenh sạch 0 PII](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-780_capture_agent-frmmain-9aud_1798664356861.png)

![Kịch bản khám 2 phòng giữ chính xác cờ chuyển phòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-781_capture_agent-frmmain-9aud_1798664480013.png)

![FrmTKBANTPHCN mở từ mã danh mục 9 hiện đủ nút ký số và Bệnh án mẫu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-783_capture_agent-frmmain-9aud_1798664616360.png)

![Menu hợp nhất DH-EMR trên nút Tóm tắt FrmTKBANTPHCN](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-784_capture_agent-frmmain-9aud_1798664654880.png)

![Popup menu đóng hoàn toàn sau khi bấm In và ký số DH EMR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-785_capture_agent-frmmain-9aud_1798664676231.png)

![FrmBantMauPicker cho PHCN mã 9 xem trước 2 tờ không chứa PII](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-787_capture_agent-frmmain-kqh7_1798664838873.png)

![FrmNghiOm CT07 tích hợp nút hợp nhất In và ký số DH EMR](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-788_capture_agent-frmmain-kqh7_1798664866106.png)

![HospitalAdmin Tab Khám bệnh liệt kê phạm vi Chung 20 RHM 21 YHCT 26 28 PHCN 9 29](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-790_capture_agent-frmmain-pm8t_1798665055396.png)

![XFrmPrintSignConfig hiển thị liên kết Wiki hướng dẫn triển khai](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/tolaptrinh-314/202612302113-791_capture_agent-frmmain-qtjh_1798665176550.png)

#

## [v.3.26.1230.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612305-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612305-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612305-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Vị trí trên phần mềm (UI HIS):**
  - **Cấu hình PACS Việt Tiến:** `HospitalAdmin.exe` → **Cấu hình tích hợp hệ thống PACS** (`XFrmOptionPACS`) → Tab **2. Cấu hình Chi tiết Đối tác** → **Việt Tiến**.
  - **Chẩn đoán hình ảnh:** `Diagnose.exe` → **Danh sách bệnh nhân** (`FrmDanhSach`) → nút **Kết quả** (`btnKetQua`), **Xem ảnh PACS**, và thao tác tay **Lấy kết quả / Hủy Việt Tiến**.
- **Mục đích nghiệp vụ (YEUCAU#1138 · bình luận #74779 · PA 1):**
  1. **Ưu tiên `pacsUrl` động từ API `GET_RESULT` cho PACS Việt Tiến (chế độ `Auto`):** Khắc phục lỗi mở nhầm HTTP 404 khi bệnh viện còn điền `Mẫu link xem film` chứa `{orderNumber}` (ví dụ `https://.../view/{orderNumber}`). Ở chế độ `Auto`, hệ thống luôn ưu tiên `pacsUrl` động do API/log Việt Tiến trả về (ví dụ `UAT1-273026.jpg`) và chỉ dùng mẫu dự phòng khi API không có `pacsUrl`. Chế độ `PatternOnly` và `QrUrlPattern` riêng vẫn tôn trọng mẫu; `ApiOnly` tuyệt đối không fallback sang mẫu.
  2. **Chống kẹt `pacsUrl` cũ khi ca còn `IN_PROGRESS`:** Bản ghi log chưa `COMPLETED`/`FINAL` quá 60 giây sẽ tự gọi lại `GET_RESULT` (fail-open về URL hợp lệ cũ trong 15 giây nếu mất mạng/timeout); thao tác tay **Lấy kết quả** / **Hủy Việt Tiến** xóa cache RAM ngay lập tức (`InvalidateOrder`).
  3. **Cảnh báo & nút 1-click trên Tab 2 Việt Tiến:** Hiển thị nhãn xanh khuyến nghị để trống `Mẫu link xem film`, hiện **cảnh báo màu cam** khi có nhập mẫu, kèm nút **`[Xóa mẫu — Dùng pacsUrl API]`** (1 click xóa sạch mẫu & cập nhật xem trước).
  4. **Tăng tốc nút `Kết quả` gấp ~45,8× khi ca chưa có ảnh cục bộ:** Bổ sung kiểm tra `Count > 0 && !IsNullOrWhiteSpace(folderImageServer)` trước `Directory.Exists(folderImageServer)` tại 4 hàm in trong `ClsHinhAnh.cs` (`printXquang_DN_LHN`, `printHinhAnhSieuAm`, `printSieuAmTim`, `printSieuAmTim2`), giúp `CH131` (0 ảnh `pshinhanh`, `folderimage` UNC không phản hồi) mở trang in từ **25.447 ms** xuống **556 ms** (warm) / **3.978 ms** (cold kèm `GET_RESULT`).
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (PostgreSQL `9.4+`, 4 truy vấn chính đều `Index Scan < 0,5 ms`, `0 Seq Scan`).
- **Khuyến nghị vận hành:** Với các bệnh viện dùng PACS Việt Tiến, Tổ Triển Khai có thể vào **Tab 2 → Việt Tiến** bấm **`[Xóa mẫu — Dùng pacsUrl API]`** rồi bấm **Lưu** để cấu hình sạch hoàn toàn.
- **Tương thích ngược:** Giữ nguyên 100% hành vi `Pattern > API` (`0` HTTP thừa) cho `SAVINA_MODERN`, `ECO_HL7`, `VIETRAD_JSON/FHIR` và `EngineMode = Legacy`.
- **Bảng phiên bản tương thích (DAG 6 repo):**

| Tầng | Module | Phiên bản |
| :---: | :--- | :--- |
| DLL (Tầng 1) | `DH.PublicCLS.dll` | `3.26.1230.2` |
| DLL (Tầng 2) | `OTH.XForms.v.1.0.dll` | `1.26.1230.5` |
| DLL (Tầng 2) | `DH.ReportCLS.dll` | `3.26.1230.2` |
| DLL (Tầng 2) | `Utilities.Executable.dll` | `1.26.1230.1` |
| EXE (Tầng 3) | `HospitalAdmin.exe` | `3.26.1230.5` |
| EXE (Tầng 3) | `Diagnose.exe` | `3.26.1230.5` |

- **Tài liệu kỹ thuật DH-02:** https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md

---

### Phần 2 — Chi tiết thay đổi

- ✨: `DH.PublicCLS/Pacs/Services/PacsViewerUrlResolver.cs` — bổ sung `IsVietTienApiFirst`, `IsFinalStudyStatus`, `InvalidateOrder(provider, orderNumber)`, TTL cache tách riêng theo từng slot (`600s` final, `60s` non-final `IN_PROGRESS`, `15s` cooldown fallback/chặn URL nguy hiểm `_unsafeCooldown`), kiểm tra độ tươi bản ghi `pacs_message_log` bằng `EXTRACT(EPOCH FROM (now()::timestamp - created_at))` (bám index `idx_pacs_log_order`).
- 🐛: `DH.PublicCLS/Pacs/Services/PacsViewerUrlResolver.cs` — đảm bảo `VIETTIEN_REST` ở chế độ `Auto` ưu tiên `pacsUrl` từ API/log trước `VietTien.ViewerUrlPattern`, chặn tuyệt đối fallback sang mẫu ở chế độ `ApiOnly` và trong cửa sổ cooldown 15s sau khi API trả URL nguy hiểm (`javascript:`, `file:///`, `user:pass@`).
- ✨: `OTH.XForms.v.1.0/HosAdmin/Inputs/XFrmOptionPACS.cs` — cập nhật Tab 2 **Việt Tiến** với nhãn gợi ý để trống, cảnh báo màu cam khi nhập mẫu chứa `{orderNumber}`/`{studyInstanceUid}`, nút **`[Xóa mẫu — Dùng pacsUrl API]`** (1 click xóa mẫu, bật/tắt theo chế độ Sửa), bảo toàn `ReadVietTien` giữ `ViewerUrlPattern`.
- 🐛: `DH.ReportCLS/KetQua/HA/ClsHinhAnh.cs` — thêm điều kiện `dtPsHinhAnh.Rows.Count > 0 && !string.IsNullOrWhiteSpace(folderImageServer)` (hoặc `arr.GetLength(0) > 0`) trước `Path.GetFullPath` & `Directory.Exists(folderImageServer)` tại 4 hàm `printHinhAnhSieuAm`, `printSieuAmTim`, `printSieuAmTim2`, `printXquang_DN_LHN`.
- 🐛: `Utilities.Executable/Forms/Diagnose/FrmDanhSach.cs` — kiểm tra `RowState`/`Table` an toàn trước khi đọc `idpacs`, gọi `PacsViewerUrlResolver.InvalidateOrder` sau thao tác tay `GET_RESULT` / `CANCEL` thành công, bọc `Cursors.WaitCursor` trong `try/finally` tại `case "btnKetQua":`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Zero-DDL 100% (PostgreSQL `9.4+`) · `EXPLAIN (ANALYZE, BUFFERS)`: `idx_pacs_log_order` `0.048 ms`, `chidinhcls_idx_report` `0.048 ms`, `idx_pskhamha_mabn_makb_macls` `0.036 ms`, `pshinhanh_idx` `0.425 ms` (`0 Seq Scan`) · `0%` sửa `OTH`/`XtraRPT`/`OTH.Entity`.
- 📕: Unit tests `Yc1138Pa1Tests.exe`: **33/33 PASS** · MSBuild Release 6/6 repo: **0 lỗi** · E2E WinForms MCP loopback (`0% PII`, `0` secret, 5/5 ảnh S3 `HTTP 200`):

![So sánh Trước / Sau btnKetQua & VietTien ApiFirst (#74779)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1534_debug-image-diagnose-yc1138-74779-compare-before-after.png)

![Cấu hình PACS Việt Tiến Tab 2 (1366x768 & 1024x768)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1535_debug-image-admin-xfrmoptionpacs-yc1138-74779-compare-tab2.png)

![Kiểm chứng sau sửa PA 1 — btnKetQua 556ms (CH131, 0 ảnh, UNC chết)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1530_debug-image-diagnose-yc1138-74779-case2-after-clean.png)

![Tab 2 Việt Tiến 1366x768 — Cảnh báo cam khi nhập {orderNumber}](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1532_debug-image-admin-xfrmoptionpacs-yc1138-74779-viettien-warning-1366.png)

![Tab 2 Việt Tiến 1024x768 — Sau khi bấm Xóa mẫu dùng pacsUrl API](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612301948-1533_debug-image-admin-xfrmoptionpacs-yc1138-74779-viettien-cleared-1024.png)

---

## HospitalAdmin.v.3.26.1230.4 - 30/12/2026

- ✨: Phát hành HospitalAdmin.exe v.3.26.1230.4 — BANT YHCT trọn bộ 4 phần (Zero-DDL 100%, PG 9.4+), đồng bộ chuỗi 6 DLL mới.
- 🐛: Khử lặp A00.0, bảo toàn bnnoitru.mayhct/tenyhct, nạp đúng txtGhiChu, Tờ 1 pMaYHCTPhuVv/Rv (kéo-thả DataBindings) + CanGrow, Tờ 3 kethophd/phapdt + hết literal {?pNgayGioIn}, Giấy ra viện giữ nguyên ppdieutri cũ + 10 additive params, nhận diện mahsba='26' kế thừa trên 77154.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/311
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/909

## [v.3.26.1230.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612303-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612303-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612303-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin | `TOLAPTRINH#306` · `GIUONG-BENH-V2.7`] Phát hành `HospitalAdmin.exe` đồng bộ các DLL nền `OTH.Entity` (`1.26.1230.2`), `OTH.Adapter` (`1.26.1230.1`), `OTH.XForms` (`1.26.1230.3`) cho đợt sửa lỗi `GIUONG-BENH-V2.7` (**0 đổi mã nguồn C# của `HospitalAdmin`**, bảo toàn nguyên vẹn `v.3.26.1230.2` `YEUCAU#1138`).
- 🐛: Đóng gói đồng bộ luồng quản trị danh mục giường bệnh / import CSV (`P1-14`), xuất XML 130/4750 & đối soát Pre-XML130 (`P0-01`, `P0-02`, `P0-08`..`P0-11`, `P1-05`, `P1-25`, `P1-27`, `P1-31`) lên `HospitalAdmin.exe`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/306
- 📗: Zero-DDL 100% ở tầng EXE; script `Cap-nhat-cau-truc-CSDL-Admin-tolaptrinh-271-dmgiuongbenh-3556.sql` tương thích PG `9.4+` (`idempotent_clean`).
- 📕: Tài liệu hướng dẫn & nghiệm thu E2E: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-nghiem-thu-E2E-va-huong-dan-rollout-giuong-benh-v27-tolaptrinh-275.md
- ![E2E Grid 4 Modules](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-306/202612300826-930_debug-image-giuongbenhv27-tolaptrinh306-e2e-after.png)

## [v.3.26.1230.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612302-NasDHSolutions.json)</sup></sup></sub>

### HospitalAdmin.v.3.26.1230.2 — Thống nhất View URL & QR PACS đa hãng, sửa log #73869 & tồn đọng #67482 (YEUCAU#1138 · PR #898)

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Ghi chú bản patch:** Bổ sung đầy đủ nhật ký phát hành trong git commit message & kích hoạt bot `@dhgitea` tự đăng link tải (`0` đổi mã nguồn C#, `0` rebuild 5 DLL tầng dưới đã xanh trên `dhlibraries`).
- **Mục đích:** Xử lý dứt điểm lỗi ghi log `pacs_message_log` (`#73869`), tồn đọng `GET_RESULT` / retry Việt Tiến (`#67482`), gỡ popup giả `UNSUPPORTED_BY_PARTNER`, và thống nhất 1 luồng View URL & mã QR (`Parameters.qrcode`) cho mọi hãng PACS (`VIETTIEN_REST`, `SAVINA_MODERN`, `ECO_HL7`, `VIETRAD`).
- **Phạm vi ảnh hưởng:** `HospitalAdmin` (`XFrmOptionPACS` Tab 2/3) và `Diagnose` (`FrmDanhSach`, `FrmPACSView`, in phiếu kết quả `DH.ReportCLS`, 5 form CĐHA). Giữ nguyên 100% nhánh Legacy & 5 BV QR cũ.
- **Mặc định an toàn:** **`Zero-DDL 100%`** (PostgreSQL `9.4+`, JSON `current.coderun['EOptionPACS']`); `VIETTIEN_REST` hết popup giả ngay khi cập nhật; **tự mở link film & in QR mặc định tắt opt-in** cho tới khi KTV tick trên Tab 3 `3. Mapping Nhóm Máy (dmloaicls)`; `LogDetailedPayload` mặc định bật `true` và che 100% secret/`X-Api-Key` (`false` chỉ ghi tóm tắt 0% PII).
- **Thiết kế mẫu in QR:** Dùng lại nút **`Chèn mã QR → QR PACS / Kết quả (Parameters.qrcode)`** đã có sẵn trên 5/5 Report Designer (không cần sửa `OTH`/`XtraRPT`).
- **Tài liệu đặc tả DH-02:** [Mo-ta-yeucau-1138-viettien-modern-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md)
- **Bảng phiên bản tương thích (DAG 7 repo code):**

| Tầng | Module | Tập tin | Phiên bản trước | Phiên bản mới |
| :---: | :--- | :--- | :---: | :---: |
| 1 | `OTH.Entity` | `OTH.Entity.dll` | `1.26.1230.0` | `1.26.1230.1` |
| 1 | `DH.PublicCLS` | `DH.PublicCLS.dll` | `3.26.1228.0` | `3.26.1230.1` |
| 2 | `OTH.XForms.v.1.0` | `OTH.XForms.v.1.0.dll` | `1.26.1230.0` | `1.26.1230.1` |
| 2 | `DH.ReportCLS` | `DH.ReportCLS.dll` | `3.26.1229.0` | `3.26.1230.0` |
| 2 | `Utilities.Executable` | `Utilities.Executable.dll` | `1.26.1229.1` | `1.26.1230.0` |
| 3 | `HospitalAdmin` | `HospitalAdmin.exe` | `3.26.1230.1` | `3.26.1230.2` |
| 3 | `Diagnose` | `Diagnose.exe` | `3.26.1230.0` | `3.26.1230.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [HospitalAdmin | `PR #898` · patch phát hành] Phát hành `HospitalAdmin.exe v.3.26.1230.2` — bản patch bổ sung đầy đủ nhật ký phát hành trong git commit message & xoay `docs/README.md` để kích hoạt `@dhgitea` tự đăng link tải + ảnh E2E lên `YEUCAU#1138` (**0 đổi mã nguồn C#**, 0 rebuild 5 DLL tầng dưới đã xanh trên `dhlibraries`, bảo toàn thay đổi `v.3.26.1230.0` `TOLAPTRINH#295`).
- 🐛: Khắc phục thiếu thân nhật ký & dòng bare URL issue trong commit message bản `v.3.26.1230.1` (`efeec4b84c`) khiến `@dhgitea` không đăng thông báo phát hành; đóng gói đồng bộ cấu hình Unified View URL, `LogDetailedPayload`, cảnh báo vàng IP LAN / cảnh báo đỏ bảo mật và cột `In mã QR PACS` trên `XFrmOptionPACS`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`). `EXPLAIN (ANALYZE, BUFFERS)` trên `tuan_pkba2_102026:5433`: `Index Scan using idx_pacs_log_order on pacs_message_log`, `Execution Time: 0.113 ms`, `Buffers: shared hit=2`, `0 Seq Scan`. 0 query/HTTP khi `maloai` tắt trên Tab 3.
- 📕: Unit test `59/59 PASS`, MSBuild Release 0 lỗi (7/7 project), review độc lập chỉ-đọc đã xử lý dứt điểm `P0 #1`, `P1 #2` và các mục `P2`, DevExpress v17.1 QR proof (`VIETTIEN` cache `10->11->11`, `SA` tắt `11->11`, `Legacy` `11->11`, timeout fail-open `3513 ms`). Đầy đủ **9/9 ảnh E2E S3 (`HTTP 200`, `0% PII`, `0` video)**:

  1. ![So sánh Trước / Sau](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1430_debug-image-diagnose-yc1138-compare-before-after.png)
  2. ![Trước sửa — UNSUPPORTED_BY_PARTNER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1420_debug-image-diagnose-yc1138-case1-before-unsupported.png)
  3. ![Tab 3 XFrmOptionPACS — Tự mở link film + In mã QR PACS](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1422_debug-image-admin-xfrmoptionpacs-yc1138-tab3-qr-col.png)
  4. ![Tab 2 Việt Tiến — Mẫu link xem film + nút chèn nhanh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1423_debug-image-admin-xfrmoptionpacs-yc1138-tab2-viettien.png)
  5. ![Tab 3 — Cảnh báo vàng IP nội bộ LAN](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1424_debug-image-admin-xfrmoptionpacs-yc1138-tab3-lan-warn.png)
  6. ![Sau sửa — CH131 GET_RESULT OK, RAM cache 0 HTTP lần 2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1427_debug-image-diagnose-yc1138-case2-after-viewer.png)
  7. ![Sau sửa — CREATE CH103 đủ JSON id=50 (0 lộ API key)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1428_debug-image-diagnose-yc1138-case2-create-log.png)
  8. ![Sau sửa — HTTP 400 error body id=51](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-1429_debug-image-diagnose-yc1138-case3-http400-body.png)
  9. ![2x2 DevExpress v17.1 XRBarCode QR đa hãng](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1138/202612300351-debug-image-report-yc1138-qr-multiprovider.png)

---

## [v.3.26.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612300-NasDHSolutions.json)</sup></sup></sub>
### [TOLAPTRINH#295] Phát hành B4 `HospitalAdmin.exe` đồng bộ ký số EMR 3 tầng (`XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1`)
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Rebuild phát hành **`HospitalAdmin.exe`** đồng bộ trọn bộ DLL ký số EMR 3 tầng Phần 1/2 (`XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1`): bỏ hẳn `vai_tro` và fallback `"Cấp N"` (`#73504`), gỡ chặn cục bộ CTS ở client, zero-password `Action="XEM"`, tương thích `dh-chukyso-go >= fcdaf621`.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** (tương thích PostgreSQL `9.4+`).
---
### Phần 2 — Chi tiết thay đổi
- ✨: Đồng bộ B4 `HospitalAdmin.exe` liên kết `XtraRPT v.3.26.1230.1`, `DH.ChuKySo v.24.26.1230.0`, `OTH.XForms v.1.26.1230.1` (`PR #891`, không sửa mã nguồn C# của `HospitalAdmin`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/295
- 📗: Zero-DDL 100%.
- 📕: Đã kiểm chứng build Release 10/10 DAG và E2E 2 chế độ (`0% PII`, `0% QR`):
  - ![E2E EMR_KY_THEO_QUY_TRINH=true (DA_TRINH_KY)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612290809-367_capture_e2e-295-pkpn-r2_1798531725841.png)
  - ![E2E EMR_KY_THEO_QUY_TRINH=false (DA_KY_DU EasyCA sandbox)](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/bridge-debug/202612290813-369_capture_e2e-295-pkpn-r2_1798532011261.png)

## [v.3.26.1229.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612291-NasDHSolutions.json)</sup></sup></sub>
### TOLAPTRINH#273 (Epic 4/6 · GIUONG-BENH-V2.7) — Vá 8 Bug XML 130 / QĐ 3556 & Cổng Kiểm toán Pre-XML130 Giường bệnh
### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng
- **Mục đích:** Tích hợp bộ DLL `OTH.Entity`, `OTH.Adapter`, `OTH.XForms` cho `HospitalAdmin.exe`: vá dứt điểm 8 bug kết xuất `XML 130 / QĐ 3556` (`XML-BUG-01..08`) và dựng Cổng Kiểm toán `Pre-XML130` Giường bệnh (`X01..X07` — `XFrmPreXml130GiuongAudit`) trên màn hình **Kiểm tra xuất XML4750 (`XFrmBKXuatXML4750`)**. Không sửa mã nguồn C# của EXE này.
- **Yêu cầu CSDL:** **Zero-DDL 100%**, tương thích **PostgreSQL 9.4+**, mặc định tắt (`BatCongKiemTraPreXml130 = false`) bảo toàn 100% BV xuất `QĐ 3176`.
- **Tài liệu đặc tả (DH-02):** [Mo-ta-va-8-bug-XML130-giuong-benh-Pre-XML130-tolaptrinh-273.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-va-8-bug-XML130-giuong-benh-Pre-XML130-tolaptrinh-273.md)
---
### Phần 2 — Chi tiết thay đổi
- ✨: [HospitalAdmin | `TOLAPTRINH#273` & `TOLAPTRINH#254`] Tích hợp bản vá 8 bug XML 130 (`XML-BUG-01..08`) và Cổng Kiểm toán Pre-XML130 (`XFrmPreXml130GiuongAudit` + 1-click Map 3556 / Tách dòng gộp) vào `XFrmBKXuatXML4750`.
- 🐛: Vá lệch biên `<= 240p` (`09`/`0`), rỗng `NGAY_KQ` & `NGAY_TH_YL` dòng `GB`, sai tiền `T_BNTT` khi `giabhdm=0 && tile<100`, ghi đè mất `cd.ma_giuong`, tự nối `H001/K001` trái QĐ 3556, thiếu `.MA_KHOA_NAM` khi mượn giường, mất chênh lệch giường DV `Y=3`, và thiếu check `xml130.bang3.ma_giuong >= 50`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/273 · https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/254
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)`: `tuan_dbgovap_full:5437` `3.863 ms`, `an_thotnot:5436` `0.516 ms`, `emr_tracu:5433` `0.885 ms`.
- 📕: Unit test `26/26 PASS`, review độc lập **`0 P0 / 0 P1 / 0 P2`**, E2E MCP (`dh-his-bridge v3.31.4`, `extract_bhxh_xml`, `0% PII`, 6 ảnh + 1 video S3 `HTTP 200`):
  - **Bổ sung Vòng 3 (`X06 GT_THE_DEN` & `X04 <= 240p`):** ![X06 & X04](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290830-831_composed_horizontal_1798533049413.png)
  - **Bổ sung Vòng 2 (`X05_OVERLAP_100` cùng khoa & `AutoSplitMergedBedLines` 1-click):** ![X05 & AutoSplit](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290803-828_composed_horizontal_1798531364286.png)
  - **Đối chiếu Trước/Sau:** ![Đối chiếu E2E XML130](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290710-821_debug-image-admin-xml130-giuongbenh-doi-chieu-truoc-sau-273.png)
  - **Danh sách 7 nhóm hồ sơ:** ![Danh sách 7 nhóm](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290710-816_debug-image-admin-xfrmbkxuatxml4750-danh-sach-7-nhom-273.png)
  - **Cổng Pre-XML130 Chặn lỗi:** ![Cổng Pre-XML130](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290710-818_debug-image-admin-xfrmprexml130giuongaudit-chan-xuat-273.png)
  - **XML03 Ghép 2 PASS:** ![XML03 Ghép 2 PASS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290710-820_debug-image-admin-xfrmbkxuatxml4750-xml03-ghep2-pass-273.png)
  - 🎬 **Video E2E MCP (0% PII):** [Xem/Tải video (2.51 MB)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-273/202612290710-819_video_agent-frmmain-v7j9_1798528112779.mp4)

## [v.3.26.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612290-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng (TOLAPTRINH#298 · PR #878)

- **Vị trí trên phần mềm (UI HIS):** `HospitalAdmin` → **Kiểm tra xuất XML4750** (`XFrmBKXuatXML4750`).
- **Mục đích:** Đóng gói phát hành **`HospitalAdmin.exe v.3.26.1229.0`** tích hợp **`OTH.Adapter.dll v.1.26.1229.2`** (`Item #344` / `e10374` — PKĐK Phương Nam `96148` & toàn hệ thống). Không sửa mã nguồn C# của EXE này.
- **Yêu cầu CSDL & hiệu năng:** **Zero-DDL 100%** (tương thích **PostgreSQL `9.4+`**). Ghi chú riêng (chưa chạy DDL): `current.qtdieutri` hiện thiếu index `(mabn, maba, makb)`.
- **Bộ phiên bản tương thích (DAG B4 — `TOLAPTRINH#298` · `PR #878`):**
  | Thứ tự DAG | Module | Phiên bản trước | Phiên bản mới |
  | :---: | :--- | :---: | :---: |
  | 1 | `OTH.Adapter.dll` | `1.26.1229.1` | `1.26.1229.2` |
  | 2 | `HospitalAdmin.exe` | `3.26.1228.4` | `3.26.1229.0` |
  | 3 | `Reports.exe` | `3.26.1229.0` | `3.26.1229.1` |
  | 4 | `HospitalPrinter.exe` (`Printer`) | `3.26.1229.1` | `3.26.1229.2` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [HospitalAdmin | `TOLAPTRINH#298` · `PR #878`] Phát hành `HospitalAdmin.exe v.3.26.1229.0` tích hợp `OTH.Adapter.dll v.1.26.1229.2` (vá 5 lỗi `bant=1` / `NGOAI_TRU`: `XML01.LY_DO_VV`, `XML05`, `XML01.MA_DOITUONG_KCB` lần in đầu, `BKChiPhiKCB`, `XML01.MA_LOAI_KCB` QĐ 1804). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục mất lý do vào viện phòng khám thường (`P24`) khi khám ghép phòng BANT ngày (`P18`), lỗi nối `",;"`, lặp đôi dòng `XML05` (`P18` `10:52` & `10:56`), sót ICD cấp chuyên môn 1 lần in đầu, lẫn dòng `xoa=1` ở `01/KBCB`, và nguy cơ ép nhầm `05`/`08` cho BN có BANT đợt (`bant=0`) xuất riêng hồ sơ ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/298
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`. `EXPLAIN (ANALYZE, BUFFERS)` trên `tmp_repro_pkpn_lydovv_2912`: `sQtdieutri` `0.194 ms` (0 thêm round-trip), `GetQtdieutriBANTMetaRows` `0.042 ms`, `GetdtChandoan_xoa0` `0.067 ms`, `HasICD_capchuyenmon1` `0.141 ms`.
- 📕: Unit probe `ProbeItem344.exe` **`17/17 PASS, 0 FAIL`**, review độc lập **`0 P0 / 0 P1`**, E2E WinForms MCP Trước vs Sau (`dh-his-bridge v3.31.4`, `makb=2612022635`, `maba=N2026008710`, `0% PII`, **5/5 ảnh S3 `HTTP 200`**):
  - **Side-by-side `FrmQD3176` Bảng 5 (`XML05` 3 → 2 dòng):** ![Side-by-side Bang 5](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1168_composed_horizontal_1798516358188.png)
  - **`FrmQD3176` Bảng 5 BEFORE (3 dòng):** ![Bang 5 BEFORE](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1166_capture_e2e-rpt-before_1798516324445.png)
  - **`FrmQD3176` Bảng 5 AFTER (2 dòng):** ![Bang 5 AFTER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1167_capture_e2e-rpt-after_1798516324615.png)
  - **`FrmQD3176` Bảng 1 BEFORE:** ![Bang 1 BEFORE](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1164_capture_e2e-rpt-before_1798516314057.png)
  - **`FrmQD3176` Bảng 1 AFTER:** ![Bang 1 AFTER](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/bridge-debug/202612290352-1165_capture_e2e-rpt-after_1798516315956.png)

## [v.3.26.1228.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612284-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612284-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612284-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Cho phép cấu hình ánh xạ nhóm máy PACS (**Tab 3 `XFrmOptionPACS` — `Mapping Nhóm Máy (dmloaicls)`**) có hiệu lực đầy đủ khi bệnh viện dùng kết nối **`ECO_HL7`** (cả khi gửi chỉ định mới `CREATE_ORDER` lẫn hủy chỉ định `CANCEL_ORDER`, trường `OBR-24`), đồng thời giữ an toàn mặc định ECO và chặn ký tự đặc biệt HL7 làm lệch bản tin.
- **Phạm vi ảnh hưởng:** Tab 3 `XFrmOptionPACS` (`HospitalAdmin`) và luồng gửi/hủy chỉ định `ECO_HL7` (`Diagnose`, `Prescription`, `Treatment`, `Register`, `Fees`). Giữ nguyên `ORC-5=SC` khi gửi mới và `ORC-5=CA` khi hủy.
- **Yêu cầu CSDL:** **`Zero-DDL 100%`** — cấu hình lưu trong JSON `current.coderun` (`code = 'EOptionPACS'`), **0 query phát sinh mới** (dùng cache RAM TTL 60s sẵn có của `PacsOptionHelper`), tương thích hoàn toàn **PostgreSQL `9.4+`**.
- **Tương thích ngược:** Các bệnh viện `ECO_HL7` cũ **chưa có** hoặc để `ModalityGroupMap = null` vẫn giữ nguyên ánh xạ chuẩn ECO (`XQ/XQKTS → DX`, `CCT → CT`, `MRI → MR`, `SA → US`, `NS1 → ES`, `NS2 → ED`, `DT → ECG`, `DN → EEG`, `LX/CN/LHN/TL/DC → OT`, `MG → DX`); mở `XFrmOptionPACS` không còn tự bơm bộ mặc định VIETRAD (`XQ → DR`, `DT → TDCN`...).
- **Lưu ý quan trọng cho Tổ Triển Khai:** Rà soát lại **Tab 3 `Mapping Nhóm Máy (dmloaicls)`** tại các bệnh viện đang bật `ECO_HL7` mà **trước đây đã từng lưu giá trị nháp / thử nghiệm** (ví dụ `CCT → CTXXX` trên `emr_omon`) trước khi đưa vào vận hành chính thức, vì từ bản này `ECO_HL7` sẽ gửi đúng giá trị đã cấu hình trên Tab 3 vào `OBR-24`.
- **Bảng phiên bản tương thích (9 repo DAG — `PR #862` / `e2fb0abb1f`):**
  | Tầng | Module | Phiên bản mới |
  | :---: | :--- | :--- |
  | 1 | `OTH.Entity.dll` | `v.1.26.1228.1` |
  | 1 | `DH.PublicCLS.dll` | `v.3.26.1228.0` |
  | 2 | `OTH.XForms.v.1.0.dll` | `v.1.26.1228.2` |
  | 3 | `HospitalAdmin.exe` | `v.3.26.1228.4` |
  | 3 | `Diagnose.exe` | `v.3.26.1228.1` |
  | 3 | `Prescription.exe` | `v.3.26.1228.1` |
  | 3 | `Treatment.exe` | `v.4.26.1228.2` |
  | 3 | `Register.exe` | `v.3.26.1228.0` |
  | 3 | `Fees.exe` | `v.3.26.1228.1` |

---

### Phần 2 — Chi tiết thay đổi

- ✨: [HospitalAdmin | `PR #862` (`e2fb0abb1f`)] Phát hành `HospitalAdmin.exe v.3.26.1228.4`: Đóng gói phát hành `HospitalAdmin.exe v.3.26.1228.4` tích hợp bộ DLL `PR #862` (`OTH.Entity v.1.26.1228.1`, `DH.PublicCLS v.3.26.1228.0`, `OTH.XForms.v.1.0 v.1.26.1228.2`). Không sửa mã nguồn C# của EXE này.
- 🐛: Khắc phục lỗi `ECO_HL7` bỏ qua `ModalityGroupMap` khi gửi mới (`DO56/LX` gửi `OBR-24=OT` thay vì `SC`, `CH3079/CCT` gửi `OBR-24=CT` thay vì `CTXXX`) và gửi thô `LX`/`CCT` khi hủy; chặn lệch số cột `|` bằng `SanitizeHl7Modality()` (`| ^ ~ \ &` + `char.IsControl`); vá P1 #1 tại `XFrmOptionPACS.LoadDataFromDB()` tránh ghi đè mặc định VIETRAD vào `current.coderun` của BV `ECO_HL7` cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1165
- 📗: Zero-DDL 100% — JSON `current.coderun` (`code = 'EOptionPACS'`), 0 query DB phát sinh mới (`EXPLAIN (ANALYZE, BUFFERS)`: `0.097 ms`, `shared hit=2`).
- 📕: Unit test `Yc1165Tests` **153/153 PASS**, review độc lập chỉ-đọc **`APPROVE_WITH_NOTES` (`0 P0 / 0 P1`)**, E2E WinForms trên clone `tmp_repro_yc1165` (`dh-his-bridge v3.31.3`, mock loopback, `0% PII`, **6/6 ảnh S3 `HTTP 200`**):
  1. ![So sánh Trước / Sau (Case 1 vs Case 2)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1292_debug-image-diagnose-yc1165-compare-before-after.png)
  2. ![Case 1 — Trước sửa (DO56→OT, CH3079→CT)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1288_debug-image-diagnose-yc1165-case1-before-clean.png)
  3. ![Case 2 — XFrmOptionPACS Tab 3 (ECO_HL7, caption/hint mới, SC)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1289_debug-image-admin-xfrmoptionpacs-yc1165-tab3-eco.png)
  4. ![Case 2 — XFrmOptionPACS Reset mặc định ECO_HL7](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1290_debug-image-admin-xfrmoptionpacs-yc1165-reset-eco.png)
  5. ![Case 2 — Sau sửa (DO56→SC, CH3079→CTXXX CREATE & CANCEL)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281222-1291_debug-image-diagnose-yc1165-case2-after.png)
  6. ![Vá P1 #1 — Mở XFrmOptionPACS ECO_HL7 (ModalityGroupMap=null) giữ Mặc định ECO](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1165/202612281230-1293_debug-image-admin-xfrmoptionpacs-yc1165-eco-null-map-safe.png)

## [v.3.26.1228.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612283-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Phát hành `HospitalAdmin.exe v.3.26.1228.3` tích hợp `OTH.XForms.v.1.0 v.1.26.1228.1` và `LibraryApp v.4.26.1228.0`: gắn trực tiếp liên kết Wiki hướng dẫn triển khai & sử dụng (`Xem hướng dẫn triển khai & sử dụng (Wiki) ↗`) trên Tab 3 `Quản lý kho Dược + Nhà thuốc` (`UcQuanLyKhoDuocNT`) của màn hình `Cấu hình tùy chọn quản trị hệ thống` (`XFrmOptionAdmin`), đồng bộ cùng bản vá mở lại 3 hàng trên `HospitalPrinter → Cấu hình máy` (`PA-1`).
- **Tài liệu hướng dẫn triển khai & sử dụng (Wiki):** [Kho dược — Cấu hình nhiều kho dược trên cùng máy tính](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Kho-duoc-Cau-hinh-nhieu-kho-duoc-tren-cung-may-tinh) (đã kiểm chứng `HTTP 200`, bao phủ cả luồng cũ và luồng phân quyền kho `YEUCAU#1142`).
- **Yêu cầu CSDL:** **`Zero-DDL`** (tương thích hoàn toàn **PostgreSQL `9.4+`**).

---

### Phần 2 — Chi tiết thay đổi

- ✨: [HospitalAdmin | OTH.XForms.v.1.0 | LibraryApp | `PR #861` (`d56b18afc9`)] Phát hành `HospitalAdmin.exe v.3.26.1228.3` (tích hợp `OTH.XForms.v.1.0 v.1.26.1228.1` & `LibraryApp v.4.26.1228.0`):
  - Bổ sung `HyperlinkLabelControl` `lnkHuongDanKhoDuoc` (`Xem hướng dẫn triển khai & sử dụng (Wiki) ↗`) trên Tab 3 `UcQuanLyKhoDuocNT` (bấm được cả ở chế độ Xem và Chỉnh, bọc `try/catch` + `XMsgBox.Warn` khi lỗi mở trình duyệt).
  - Đồng bộ `LibraryApp v.4.26.1228.0` (mở lại 3 hàng trên `HospitalPrinter → Cấu hình máy`, bảo toàn `681×375` cho `Medicine`/`SecondStore` và `681×569` cho `Prescription`/`Diagnose`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/292
- 📗: Zero-DDL 100%, tương thích PostgreSQL `9.4+`.
- 📕: Build Release `0` lỗi, review độc lập chỉ-đọc `0 P0 / 0 P1`, E2E MCP (`dh-his-bridge` v3.31.3) PASS toàn bộ Case 1–5 + Admin Tab 3 + PG 9.4 (`0% PII`, 5/5 ảnh S3 `HTTP 200`):
  - **Bổ sung `e10055` — `HospitalAdmin` Tab 3 (`UcQuanLyKhoDuocNT`) link Wiki:** ![1278_t292-case6-admin-tab3-wiki-clean.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1278_t292-case6-admin-tab3-wiki-clean.png)
  - **Case 1 & 2 — `HospitalPrinter` Trước vs Sau (`681×375` → `681×456` + `Chọn kho...` + link Wiki):** ![1285_t292-compare-printer-before-after.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1285_t292-compare-printer-before-after.png)
  - **Case 3 — Hồi quy `HospitalMedicine` & `HospitalSecondStore` (`681×375`, 0 ghi đè chéo):** ![1286_t292-compare-regression-med-sec.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1286_t292-compare-regression-med-sec.png)
  - **Case 4 — Hồi quy `Prescription` & `Diagnose` (`681×569`):** ![1287_t292-compare-regression-pre-diag.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1287_t292-compare-regression-pre-diag.png)
  - **Case 2c — CSDL cũ PG `9.4` thiếu cột `phankhu_ky` (tự khóa, không crash):** ![1284_t292-case2c-printer-nophankhuky-pg94.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-292/202612281120-1284_t292-case2c-printer-nophankhuky-pg94.png)

## [v.3.26.1228.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612282-NasDHSolutions.json)</sup></sup></sub>
---
### [2026-12-28] TOLAPTRINH#271 (Epic 2/6 · GIUONG-BENH-V2.7) — Chuẩn hóa Danh mục Giường bệnh 10 cột BHXH, mã QĐ 3556, Import/Export CSV–XLSX & xFrmRemoveMagiuong
- ✨: Mở rộng current.dmgiuongbenh giữ đủ 10 cột gốc BHXH + cột HIS/QĐ 3556 (UpdateStruc PG 9.4+, OTH.Entity, DMGiuongBenhService schema-aware), nâng cấp XFrmDMGiuongBenh (Tab 1 song song + Tab 2 Wizard 3 bước CSV UTF-8 RFC 4180 & XLSX, UPSERT bảo toàn 100% mabn/maba/ngayrv, chuẩn hóa hàng loạt QĐ 3556, xóa mềm/khôi phục #888) và nâng cấp xFrmRemoveMagiuong (#854 hiển thị Họ tên BN, Ngày RV, dọn hàng loạt stale_rv có log DON_KET_GIUONG).
- 🐛: Vá current.fn_check_sudung & tạo current.fn_check_giuong_hieuluc (xử lý sudung IS NULL & tính trọn ngày
gaykt), bỏ khóa cứng MaxLength = 4, sửa KiemTraNgay() cho phép Từ ngày có & Đến ngày trống, sửa chidinhcls.ma_giuong từ Decimal sang string.
- ☑: [TOLAPTRINH#271](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/271) | [TOLAPTRINH#254](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/254) | [Đặc tả DH-02](https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-chuan-hoa-danh-muc-giuong-benh-bhxh-qd3556-271.md)
- 📗: UpdateStruc PG 9.4+ idempotent (bảo toàn trigger EMR     rg_notify_current_dmgiuongbenh_changes, không ON CONFLICT, không DEFAULT trên bảng lớn; tách riêng Partial Index ngoài giờ) — PASS 3/3 DB (an_thotnot_chuyenphong_25112025:5436 PG 9.4.26,     uan_dbgovap_full:5437, emr_tracu:5433); EXPLAIN ANALYZE 62.69 ms (Index Scan).
- 📕: E2E MCP dh-his-bridge (% PII, clone Trà Cú): 🎬 [Xem/Tải Video xFrmRemoveMagiuong (MP4 · 227 KB)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-722_video_agent-xfrmremovemagiuong-8ub3_1798442562281.mp4) | ![Compose Admin Import 402 dòng](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-723_e2e-271-compose-admin-import.png) ![Compose xFrmRemoveMagiuong](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-724_e2e-271-compose-remove-stale.png) ![Preview 3 Tab Diff](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-713_e2e-271-tc03a-preview-3tab-diff.png) ![Export CSV 10 cột BHXH](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-715_e2e-271-tc04-export-csv-bhxh.png) ![Chuẩn hóa QĐ 3556](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-716_e2e-271-tc05-chuan-hoa-3556.png) ![Xóa mềm Khôi phục #888](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-717_e2e-271-tc06-xoa-mem-khoi-phuc.png) ![Cập nhật cấu trúc CSDL UpdateStruc (FrmAppDriveFile)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612281055-media_1798455212334_200d7e90.png)
### [2026-12-28] TOLAPTRINH#270 — Nền tảng Option Nội trú (`noitru_option`), Tab `Nội trú` Admin & Công thức chung `BedDayCalculator`
- ✨: Dồn nhật ký từ `OTH.Adapter` & `OTH.XForms.v.1.0`: bổ sung `EOptionNoiTru`, `NoiTruOptionService` (`current.coderun` `code = 'noitru_option'`), `BedDayCalculator`, gợi ý chéo `noitru_giuongbenh` và Tab `Nội trú` (`UcOptionNoiTru`) trên `XFrmOptionAdmin`.
- 🐛: Bảo toàn 100% luồng cũ khi `CheDoVanHanh = 0`; `SaveOption()` tương thích PG `9.4+` và tự dọn trùng dòng `current.coderun`; `BedDayCalculator.cs` (P2 `#71708`) dùng `unitAmt` cho mọi đoạn sub-day BN thu phí thuần.
- ☑: [TOLAPTRINH#270](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/270) | [TOLAPTRINH#254](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/254) | [Đặc tả DH-02](https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-nen-tang-option-noitru-va-beddaycalculator-tolaptrinh-270.md)
- 📗: Zero-DDL; `EXPLAIN (ANALYZE, BUFFERS)` `0.342 ms` (PG `9.4.26`) & `0.068 ms` (PG `11.19`); `50/50` Unit Tests `BedDayCalculator` PASS (gồm `T50`).
- 📕: Video & Ảnh kiểm chứng E2E qua `dh-his-bridge` trên `HospitalAdmin.exe` (`0% PII`): 🎬 [Xem/Tải Video E2E toàn trình (MP4 · 658 KB)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280358-702_video_e2e-270-video_1798430314167.mp4) | ![E2E Hồi quy P2 Thu phí thuần](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280427-708_e2e-p2-03-compose-before-after.png) ![Đối chiếu Trước vs Sau PG 9.4.26](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-705_e2e-pg94-03-compose-before-after.png) ![E2E PG 9.4.26 Mặc định ReadOnly](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-e2e-pg94-01-macdinh-readonly.png) ![E2E PG 9.4.26 Lưu & Đọc lại 100%](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-e2e-pg94-02-sua-luu-doclai.png) ![Đối chiếu Trước vs Sau Tab Nội trú (tiếng Việt)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-701_e2e-06-compose-vi-0-vs-2.png) ![E2E-01 Tab Nội trú phần trên](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-01-tab-noitru-vi-top.png) ![E2E-03 Lưu chế độ 2 Tự động](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-03-tab-noitru-vi-option2.png) ![E2E-03b Dọn trùng coderun PG 11](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280253-e2e-03-pg11-govap-dedup-coderun.png) ![E2E-05 Cuộn đáy Nhóm 3 và 4](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-05-tab-noitru-vi-bottom.png) ![E2E-04 Gợi ý chéo nt.magiuong](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280253-e2e-04-goiy-cheo-nt-magiuong.png)
- **Bằng chứng E2E (`0% PII`, đã kiểm tra trực quan & S3 `HTTP 200`):**
  - Đối chiếu Trước/Sau Import CSV 402 dòng BHXH (`XFrmDMGiuongBenh`): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-723_e2e-271-compose-admin-import.png
  - Đối chiếu Trước/Sau Dọn Giường Kẹt (`xFrmRemoveMagiuong #854`): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-724_e2e-271-compose-remove-stale.png
  - Video E2E `xFrmRemoveMagiuong`: https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612280723-722_video_agent-xfrmremovemagiuong-8ub3_1798442562281.mp4
  - UI/UX Vòng 2 — Tab 1 `XFrmDMGiuongBenh` (2 dòng toolbar, `QĐ 3556`, `Dòng 1 / 838`): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280806-capture_agent-xfrmdmgiuongbenh-qng6_1798445073807.png
  - UI/UX Vòng 2 — Hộp thoại `BatchStandardize3556Action` (`cboKhoa3556` + `txtTenKhoa3556`): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280816-capture_agent-xfrmdmgiuongbenh-4vbe_1798445748419.png
  - UI/UX Vòng 2 — Tab 2 Wizard (icon 3 tab Diff, `Dòng 1 / 7` & `Dòng 1 / 14`): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280806-capture_agent-xfrmdmgiuongbenh-qng6_1798445114492.png
  - UI/UX Vòng 2 — `xFrmRemoveMagiuong`: https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280806-capture_agent-xfrmremovemagiuong-su4d_1798445175303.png
  - Case biên `TC-R1` — Chặn xóa mềm giường đang có BN (`#888`, `0% PII`): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280855-capture_agent-xfrmdmgiuongbenh-de8d_1798447827963.png
  - Case biên `TC-R2` — Xuất & Nạp lại tệp `.xlsx` thật (`838` dòng): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280855-capture_agent-xfrmdmgiuongbenh-de8d_1798447902172.png
  - Case biên `TC-R3` — Bật `BatChuanMaGiuongQD3556 = true` + `H.2.901` + Tab `Cấu hình mở rộng HIS & QĐ 3556`: https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280855-capture_agent-xfrmdmgiuongbenh-de8d_1798447963404.png
  - Case biên `TC-R4` — `BatchStandardizeQd3556` chọn khoa `YHCT` an toàn giường có BN: https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280855-capture_agent-xfrmdmgiuongbenh-de8d_1798448001788.png
  - Case biên `TC-R5` — `xFrmRemoveMagiuong` sau dọn (`0` giường kẹt, bảo toàn `bnnoitru.sogiuong` BN đã xuất viện): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280855-capture_agent-xfrmremovemagiuong-iuhh_1798448125951.png
  - Hồi quy TC-V2.2 — Thêm mới giường H999 + Tab Cấu hình mở rộng HIS & QĐ 3556 (SaveBed PG 12+): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612280912-capture_agent-xfrmdmgiuongbenh-4nup_1798449109265.png
  - Cập nhật cấu trúc CSDL UpdateStruc đã publish trên FrmAppDriveFile (2 tệp tolaptrinh-271): https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-271/202612281055-media_1798455212334_200d7e90.png

## [v.3.26.1228.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612281-NasDHSolutions.json)</sup></sup></sub>
---
### [2026-12-28] TOLAPTRINH#270 — Nền tảng Option Nội trú (`noitru_option`), Tab `Nội trú` Admin & Công thức chung `BedDayCalculator`
- ✨: Phát hành đồng bộ `OTH.Adapter` (`1.26.1228.0`) & `OTH.XForms.v.1.0` (`1.26.1228.0`): bổ sung `EOptionNoiTru`, `NoiTruOptionService` (`current.coderun` `code = 'noitru_option'`), `BedDayCalculator`, gợi ý chéo `noitru_giuongbenh` và Tab `Nội trú` (`UcOptionNoiTru`) trên `XFrmOptionAdmin`.
- 🐛: Bảo toàn 100% luồng cũ khi `CheDoVanHanh = 0`; `SaveOption()` tương thích PG `9.4+` và tự dọn trùng dòng `current.coderun`; `BedDayCalculator.cs` dùng `unitAmt` cho mọi đoạn sub-day BN thu phí thuần.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/270 | https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/254 | [Đặc tả DH-02](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-nen-tang-option-noitru-va-beddaycalculator-tolaptrinh-270.md)
- 📗: Zero-DDL; `EXPLAIN (ANALYZE, BUFFERS)` `0.342 ms` (PG `9.4.26`) & `0.068 ms` (PG `11.19`); `50/50` Unit Tests `BedDayCalculator` PASS (gồm `T50`).
- 📕: Video & Ảnh kiểm chứng E2E qua `dh-his-bridge` trên `HospitalAdmin.exe` (`0% PII`): 🎬 [Xem/Tải Video E2E toàn trình (MP4 · 658 KB)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280358-702_video_e2e-270-video_1798430314167.mp4) | ![E2E Hồi quy P2 Thu phí thuần](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280427-708_e2e-p2-03-compose-before-after.png) ![Đối chiếu Trước vs Sau PG 9.4.26](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-705_e2e-pg94-03-compose-before-after.png) ![E2E PG 9.4.26 Mặc định ReadOnly](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-e2e-pg94-01-macdinh-readonly.png) ![E2E PG 9.4.26 Lưu & Đọc lại 100%](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-e2e-pg94-02-sua-luu-doclai.png) ![Đối chiếu Trước vs Sau Tab Nội trú (tiếng Việt)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-701_e2e-06-compose-vi-0-vs-2.png) ![E2E-01 Tab Nội trú phần trên](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-01-tab-noitru-vi-top.png) ![E2E-03 Lưu chế độ 2 Tự động](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-03-tab-noitru-vi-option2.png) ![E2E-03b Dọn trùng coderun PG 11](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280253-e2e-03-pg11-govap-dedup-coderun.png) ![E2E-05 Cuộn đáy Nhóm 3 và 4](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-05-tab-noitru-vi-bottom.png) ![E2E-04 Gợi ý chéo nt.magiuong](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280253-e2e-04-goiy-cheo-nt-magiuong.png)

## [v.3.26.1228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612280-NasDHSolutions.json)</sup></sup></sub>
---
### [2026-12-28] TOLAPTRINH#270 — Nền tảng Option Nội trú (`noitru_option`), Tab `Nội trú` Admin & Công thức chung `BedDayCalculator`
- ✨: Dồn nhật ký từ `OTH.Adapter` & `OTH.XForms.v.1.0`: bổ sung `EOptionNoiTru`, `NoiTruOptionService` (`current.coderun` `code = 'noitru_option'`), `BedDayCalculator`, gợi ý chéo `noitru_giuongbenh` và Tab `Nội trú` (`UcOptionNoiTru`) trên `XFrmOptionAdmin`.
- 🐛: Bảo toàn 100% luồng cũ khi `CheDoVanHanh = 0`; `SaveOption()` tương thích PG `9.4+` và tự dọn trùng dòng `current.coderun`; `BedDayCalculator.cs` (P2 `#71708`) dùng `unitAmt` cho mọi đoạn sub-day BN thu phí thuần.
- ☑: [TOLAPTRINH#270](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/270) | [TOLAPTRINH#254](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/254) | [Đặc tả DH-02](https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-nen-tang-option-noitru-va-beddaycalculator-tolaptrinh-270.md)
- 📗: Zero-DDL; `EXPLAIN (ANALYZE, BUFFERS)` `0.342 ms` (PG `9.4.26`) & `0.068 ms` (PG `11.19`); `50/50` Unit Tests `BedDayCalculator` PASS (gồm `T50`).
- 📕: Video & Ảnh kiểm chứng E2E qua `dh-his-bridge` trên `HospitalAdmin.exe` (`0% PII`): 🎬 [Xem/Tải Video E2E toàn trình (MP4 · 658 KB)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280358-702_video_e2e-270-video_1798430314167.mp4) | ![E2E Hồi quy P2 Thu phí thuần](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280427-708_e2e-p2-03-compose-before-after.png) ![Đối chiếu Trước vs Sau PG 9.4.26](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-705_e2e-pg94-03-compose-before-after.png) ![E2E PG 9.4.26 Mặc định ReadOnly](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-e2e-pg94-01-macdinh-readonly.png) ![E2E PG 9.4.26 Lưu & Đọc lại 100%](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280411-e2e-pg94-02-sua-luu-doclai.png) ![Đối chiếu Trước vs Sau Tab Nội trú (tiếng Việt)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-701_e2e-06-compose-vi-0-vs-2.png) ![E2E-01 Tab Nội trú phần trên](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-01-tab-noitru-vi-top.png) ![E2E-03 Lưu chế độ 2 Tự động](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-03-tab-noitru-vi-option2.png) ![E2E-03b Dọn trùng coderun PG 11](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280253-e2e-03-pg11-govap-dedup-coderun.png) ![E2E-05 Cuộn đáy Nhóm 3 và 4](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280332-e2e-05-tab-noitru-vi-bottom.png) ![E2E-04 Gợi ý chéo nt.magiuong](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-270/202612280253-e2e-04-goiy-cheo-nt-magiuong.png)

## [v.3.26.1227.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612271-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Bổ sung không gian **Bệnh án ngày (Hồ sơ EMR)** ngay trong màn hình Khám bệnh (hỗ trợ đầy đủ **BANT Chung 20**, **RHM 21**, **YHCT 26**), thay thế tab `DS Bệnh án ngày` khi bật tùy chọn; giữ nguyên 100% quy trình cũ khi tắt.
- **Đường dẫn cấu hình bật/tắt (UI thực tế HIS → nghiệp vụ):**
  1. **Mặc định sau cập nhật: TẮT (`false`)** — không làm thay đổi màn hình Khám bệnh của bệnh viện chưa triển khai.
  2. Mở **`HospitalAdmin.exe`** → menu trái **`Cấu hình hệ thống`** → **`Cấu hình tùy chọn quản trị`** (`XFrmOptionAdmin`) → tab **`Khám bệnh`** → nhóm **`Hồ sơ Bệnh án ngày (EMR) tại màn hình Khám bệnh`**.
  3. Bấm **`Chỉnh`** → tick **`Bật hồ sơ Bệnh án ngày (EMR) tại màn hình Khám bệnh`** (hoặc bấm liên kết **`Xem hướng dẫn triển khai & sử dụng (Wiki)`** để mở tài liệu chi tiết) → bấm **`Lưu`**.
  4. Đóng và mở lại **`Prescription.exe`** → menu trái **`Khám bệnh`** (`FrmKhamBenh`) để nạp cấu hình mới.
- **Quy trình thao tác từng bước trên UI thực tế:**
  1. Tại **`FrmKhamBenh`** → tab **`Đăng ký`** → chọn radio **`BANT`** → chọn dòng bệnh nhân → bấm nút **`Khám bệnh`** → chuyển sang tab **`Bệnh án ngày (Hồ sơ EMR)`**.
  2. **Cây hồ sơ EMR trái:** xem cột **`Trạng thái CKS`** (`Số hóa`, `Chưa nhập`, `Chưa ký số`, `Đã ký số`, cảnh báo đỏ **`Thiếu <<SIGN>>`**); dùng ô **`Tìm phiếu...`**, bộ lọc trạng thái, nút **`? F1`** (hướng dẫn nổi), **`Làm mới`** (tải lại cây, trạng thái và dữ liệu Tổng kết), **`Mẫu BA ▾`** (chỉ hiện khi bật PR #817 và đã có bảng `current.bant_mau`).
  3. **Mở từng tờ (đa tab phải):** mỗi tab gồm 2 nút pill **`Nhập liệu`** (nhúng form gốc `FrmBANT*` / `FrmTKBANT*`, tự mở đúng tab **`Tổng kết`**; tự mở khóa nút **`Chỉnh`** khi có diễn biến trong ngày `qtdieutri` và khóa sửa toàn bộ khi đã ra viện `ravien = 1`) và **`Trang in / Ký số`** (thanh gọn 1 hàng chứa `In`, `‹ 1/1 ›`, `Toàn trang`, `Vừa rộng`, `Ký số`, `Ký BADT`, `Trình ký`, `Ký lần 1`, `Hủy ký 1`, `Từ chối`).
  4. **Xử lý mẫu thiếu `<<SIGN>>` (KHÔNG tự bơm tọa độ cứng):** hệ thống giữ nguyên mẫu, vẫn xem trước/in giấy bình thường, hiện dải vàng mảnh trên đầu tab **`Trang in / Ký số`** và khóa 6 nút ký số.
     - **Tài khoản thường & QTPH phân hệ (`qAdmin`):** chỉ thấy thông báo *"Mẫu chưa cấu hình ký số (<<SIGN>>) — liên hệ Quản trị để thiết lập."* (ẩn hoàn toàn nút Thiết kế và nút Rà soát theo `YEUCAU#947`).
     - **Tài khoản Quản trị hệ thống:** bấm nút **`Thiết kế & Chèn <<SIGN>>`** ngay trên dải vàng (hoặc bấm nút **`Rà soát <<SIGN>>`** cạnh nút `Làm mới` → bấm **`[Thiết kế]`** trên từng dòng mẫu thiếu) để mở đúng **`XRDesignForm`** mẫu gốc (tuyệt đối không mở trang trắng, chặn cứng Lưu rỗng) → dùng dropdown **`Chèn chữ ký / EMR ▼`** → bấm **`Lưu`** → hệ thống tự làm mới tab và mở khóa ký số.
  5. **Gộp & ký hàng loạt (`PHIEU GOP`):** tick các tờ trên cây trái → chọn **`Phiếu gộp & Ký hàng loạt (PHIEU GOP)`** → bấm **`Xem gộp PDF`** (tự khử trùng nếu tick cả `Phiếu khám vào viện` và `Tờ I`, ẩn sạch chữ thô `<<SIGN>>`), **`Xuất PDF`**, **`In tất cả`**, hoặc **`Ký tờ đã tick`**.
- **Yêu cầu CSDL:** **`Zero-DDL`** (tương thích PostgreSQL `9.4+`; không cần chạy script SQL Admin). Cấu hình lưu tại `current.coderun` (`code = "khambenh_option"`, nhánh `EmrBant.BatHoSoEmrTaiKhamBenh`).
- **Phiên bản tương thích đợt phát hành B4:** `OTH v1.26.1227.0`, `OTH.Adapter v1.26.1227.0`, `DH.XML4750 v1.26.1227.0`, `OTH.XForms.v.1.0 v1.26.1227.0`, `OTH.XForms v1.26.1227.0`, `XtraRPT v3.26.1227.0`, `HosPre.Reports v1.26.1227.0`, `HospitalAdmin v3.26.1227.1`, `Prescription v3.26.1227.2`.
- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Kham-benh-Ho-so-EMR-BANT-ngay-PR-814) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/kham-benh/ho-so-emr-bant-ngay-pr-814.html)

---

### Phần 2 — Chi tiết thay đổi

- ✨: Phát hành kèm `OTH.XForms.v.1.0` để khách hàng sử dụng ngay công tắc bật/tắt **Hồ sơ Bệnh án ngày (EMR)** (mặc định TẮT) và liên kết Wiki hướng dẫn tại **`Cấu hình hệ thống` → `Cấu hình tùy chọn quản trị` → Tab `Khám bệnh`**.
- 🐛: Không thay đổi luồng quản trị hiện hữu.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/277
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`). Cấu hình lưu tại `current.coderun` (`code = "khambenh_option"`, nhánh `EmrBant`). Query popup `Rà soát <<SIGN>>` chỉ lấy metadata + boolean (`14.829 ms` trên `EXPLAIN ANALYZE`, không kéo cột nặng `xmlreport` về RAM).
- 📕: Đã build Release sạch toàn bộ cây DAG (`0` lỗi), review độc lập chỉ-đọc (`0 P0 / 0 P1` sau vá trọn bộ phát hiện của `Gemini Neon XHigh` và reviewer độc lập), kiểm chứng E2E WinForms qua `dh-his-bridge v3.31.2` (`blockSigning=true`, `eInvoiceMode=block`, `outboundNetMode=block_external`, `aliveCount=0`, `0% PII`, `13/13` ảnh S3 `HTTP 200`, `0` đụng row `4,183 B` `TT32_YHCT` trên `pknp_26122026_full`):
  - **Video E2E đầy đủ (BA YHCT 26):** https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612260340-item263_pr814_full_e2e_yhct26.mp4
  - **[P0-1] Designer nạp đủ 7 band / 98 control cho mẫu chưa có trong DB (`pknp_26122026_full`):** ![pr814_p01_designer_loaded_full_bangoaitruchung.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-263/202612270003-842_pr814_p01_designer_loaded_full_bangoaitruchung.png)
  - **[P0-2] YHCT (26) Tờ III mở đúng tab `Tổng kết` (`tabIdxTk: 4`), khóa `Chỉnh` khi `ravien = 1` & badge `Thiếu <<SIGN>>`:** ![pr814_p02_yhct26_to3_tongket_ravien1_locked.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612270004-843_pr814_p02_yhct26_to3_tongket_ravien1_locked.png)
  - **[P0-EXTRA-2] `PHIEU GOP` trang 1 (`DEMO YHCT 26 NP`, `4/4 tờ · 8 trang`, khử trùng `vaovien`+`to1`, `Mã số lưu trữ` không cắt):** ![pr814_phieugop_dedup_page1.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-263/202612270006-847_pr814_phieugop_dedup_page1.png)
  - **[P0-EXTRA-2] `PHIEU GOP` trang 3 (`Tờ I`, `0` chữ thô `<<SIGN>>`, `0` lặp `Page1`):** ![pr814_phieugop_dedup_page3_to1.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612270006-848_pr814_phieugop_dedup_page3_to1.png)
  - **[P0-EXTRA-1] Non-admin (`ldhoanp`, `YEUCAU#947`) ẩn nút `Thiết kế & Chèn <<SIGN>>` & `Rà soát <<SIGN>>`, khóa 6 nút ký:** ![pr814_yc947_nonadmin_hidden_design_audit.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-263/202612270007-849_pr814_yc947_nonadmin_hidden_design_audit.png)
  - **[P0-2] PKPN (`96148`) Chung (20) `ravien = 0` có diễn biến ngày: nút `Chỉnh` mở & giữ sau `Làm mới`:** ![pr814_p02_pkpn_chung20_ravien0_btnChinhTK_enabled.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612270008-850_pr814_p02_pkpn_chung20_ravien0_btnChinhTK_enabled.png)
  - **[NoSign #1] User thường thiếu `<<SIGN>>` (dải vàng chỉ dẫn liên hệ Quản trị):** ![pr814_final_01_user_nonadmin_thieusign_clean.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-751_pr814_final_01_user_nonadmin_thieusign_clean.png)
  - **[NoSign #2] Admin dải vàng & nút `[Thiết kế & Chèn <<SIGN>>]`:** ![pr814_final_02_admin_banner_crisp.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-755_pr814_final_02_admin_banner_crisp.png)
  - **[NoSign #3] Admin popup `Rà soát mẫu thiếu <<SIGN>>` (không kéo `xmlreport` về RAM):** ![pr814_final_03_admin_audit_dialog_crisp.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-756_pr814_final_03_admin_audit_dialog_crisp.png)
  - **[NoSign #4] Admin mở `XRDesignForm` kèm dropdown `Chèn chữ ký / EMR ▼`:** ![pr814_final_04_admin_report_designer.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-757_pr814_final_04_admin_report_designer.png)
  - **[NoSign #5] `Trang bìa SỐ HÓA` khóa 6 nút ký & không cảnh báo thiếu `<<SIGN>>`:** ![pr814_final_05_sohoa_bia_0pii.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-759_pr814_final_05_sohoa_bia_0pii.png)
  - **[NoSign #6] Hồi quy Option TẮT giữ nguyên tab `DS Bệnh án ngày`:** ![pr814_final_06_option_off_regression.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-754_pr814_final_06_option_off_regression.png)
  - **[NoSign #7] Hồi quy `PHIEU GOP` hết ký tự ô vuông `□`:** ![pr814_final_07_phieugop_0pii_v2.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-761_pr814_final_07_phieugop_0pii_v2.png)

### HospitalAdmin.v.3.26.1223.1

- ✨: Phát hành đồng bộ OTH.Adapter (1.26.1223.4) + OTH.XForms.v.1.0 (1.26.1223.1): bổ sung tab Khám bệnh trên XFrmOptionAdmin (tạo động, không sửa Designer.cs, có icon tab, GroupControl riêng, tiêu đề/chức năng đậm, padding 2) để cấu hình current.coderun (code = "khambenh_option", Zero-DDL, mặc định false).
- 🐛: Bảo toàn 100% hành vi cũ khi tùy chọn TẮT (mặc định).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1151
- 📗: Zero-DDL, tương thích PG 9.2+.
- 📕: Kiểm thử E2E qua dh-his-bridge v3.30.4 (0% PII, HTTP 200):
  - HospitalAdmin → XFrmOptionAdmin → tab Khám bệnh (icon tab, group cấu hình riêng, tiêu đề/chức năng đậm, padding 2, mặc định TẮT): ![admin-tab-khambenh-polished](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230650-803_debug-image-admin-optionadmin-1151-tab-khambenh-polished.png)
  - Tab DS Bệnh án ngày — lọc Đã XN nhưng thiếu giờ (đúng 1 ca, chữ cam đậm): ![tab-dsbantngay-thieu-gio](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230643-799_debug-image-prescription-khambenh-1151-tab-dsbantngay-thieu-gio.png)
  - Tab DS Bệnh án ngày — Tất cả (Tổng: 78 | Chưa KT: 44 | Đã KT: 34 | Thiếu giờ XN: 1): ![tab-dsbantngay-all-78](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230644-800_debug-image-prescription-khambenh-1151-tab-dsbantngay-all-78.png)
  - Mở FrmTKBANTChung từ tab DS Bệnh án ngày (Option TẮT — không thanh đáy, không popup): ![tkbantchung-off](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230644-801_debug-image-prescription-tkbantchung-1151-option-off-no-bar.png)
  - Khử nhân đôi 2612005089 (1 dòng) → mở thẳng FrmTKBANTYHCT (Option TẮT): ![tkbantyhct-off](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1151/202612230646-802_debug-image-prescription-tkbantyhct-1151-2612005089-option-off.png)

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612270-NasDHSolutions.json)</sup></sup></sub>

### Phần 1 — Hỗ trợ triển khai & hướng dẫn khách hàng

- **Mục đích:** Bổ sung không gian **Bệnh án ngày (Hồ sơ EMR)** ngay trong màn hình Khám bệnh (hỗ trợ đầy đủ **BANT Chung 20**, **RHM 21**, **YHCT 26**), thay thế tab `DS Bệnh án ngày` khi bật tùy chọn; giữ nguyên 100% quy trình cũ khi tắt.
- **Đường dẫn cấu hình bật/tắt (UI thực tế HIS → nghiệp vụ):**
  1. **Mặc định sau cập nhật: TẮT (`false`)** — không làm thay đổi màn hình Khám bệnh của bệnh viện chưa triển khai.
  2. Mở **`HospitalAdmin.exe`** → menu trái **`Cấu hình hệ thống`** → **`Cấu hình tùy chọn quản trị`** (`XFrmOptionAdmin`) → tab **`Khám bệnh`** → nhóm **`Hồ sơ Bệnh án ngày (EMR) tại màn hình Khám bệnh`**.
  3. Bấm **`Chỉnh`** → tick **`Bật hồ sơ Bệnh án ngày (EMR) tại màn hình Khám bệnh`** (hoặc bấm liên kết **`Xem hướng dẫn triển khai & sử dụng (Wiki)`** để mở tài liệu chi tiết) → bấm **`Lưu`**.
  4. Đóng và mở lại **`Prescription.exe`** → menu trái **`Khám bệnh`** (`FrmKhamBenh`) để nạp cấu hình mới.
- **Quy trình thao tác từng bước trên UI thực tế:**
  1. Tại **`FrmKhamBenh`** → tab **`Đăng ký`** → chọn radio **`BANT`** → chọn dòng bệnh nhân → bấm nút **`Khám bệnh`** → chuyển sang tab **`Bệnh án ngày (Hồ sơ EMR)`**.
  2. **Cây hồ sơ EMR trái:** xem cột **`Trạng thái CKS`** (`Số hóa`, `Chưa nhập`, `Chưa ký số`, `Đã ký số`, cảnh báo đỏ **`Thiếu <<SIGN>>`**); dùng ô **`Tìm phiếu...`**, bộ lọc trạng thái, nút **`? F1`** (hướng dẫn nổi), **`Làm mới`** (tải lại cây, trạng thái và dữ liệu Tổng kết), **`Mẫu BA ▾`** (chỉ hiện khi bật PR #817 và đã có bảng `current.bant_mau`).
  3. **Mở từng tờ (đa tab phải):** mỗi tab gồm 2 nút pill **`Nhập liệu`** (nhúng form gốc `FrmBANT*` / `FrmTKBANT*`, tự mở đúng tab **`Tổng kết`**; tự mở khóa nút **`Chỉnh`** khi có diễn biến trong ngày `qtdieutri` và khóa sửa toàn bộ khi đã ra viện `ravien = 1`) và **`Trang in / Ký số`** (thanh gọn 1 hàng chứa `In`, `‹ 1/1 ›`, `Toàn trang`, `Vừa rộng`, `Ký số`, `Ký BADT`, `Trình ký`, `Ký lần 1`, `Hủy ký 1`, `Từ chối`).
  4. **Xử lý mẫu thiếu `<<SIGN>>` (KHÔNG tự bơm tọa độ cứng):** hệ thống giữ nguyên mẫu, vẫn xem trước/in giấy bình thường, hiện dải vàng mảnh trên đầu tab **`Trang in / Ký số`** và khóa 6 nút ký số.
     - **Tài khoản thường & QTPH phân hệ (`qAdmin`):** chỉ thấy thông báo *"Mẫu chưa cấu hình ký số (<<SIGN>>) — liên hệ Quản trị để thiết lập."* (ẩn hoàn toàn nút Thiết kế và nút Rà soát theo `YEUCAU#947`).
     - **Tài khoản Quản trị hệ thống:** bấm nút **`Thiết kế & Chèn <<SIGN>>`** ngay trên dải vàng (hoặc bấm nút **`Rà soát <<SIGN>>`** cạnh nút `Làm mới` → bấm **`[Thiết kế]`** trên từng dòng mẫu thiếu) để mở đúng **`XRDesignForm`** mẫu gốc (tuyệt đối không mở trang trắng, chặn cứng Lưu rỗng) → dùng dropdown **`Chèn chữ ký / EMR ▼`** → bấm **`Lưu`** → hệ thống tự làm mới tab và mở khóa ký số.
  5. **Gộp & ký hàng loạt (`PHIEU GOP`):** tick các tờ trên cây trái → chọn **`Phiếu gộp & Ký hàng loạt (PHIEU GOP)`** → bấm **`Xem gộp PDF`** (tự khử trùng nếu tick cả `Phiếu khám vào viện` và `Tờ I`, ẩn sạch chữ thô `<<SIGN>>`), **`Xuất PDF`**, **`In tất cả`**, hoặc **`Ký tờ đã tick`**.
- **Yêu cầu CSDL:** **`Zero-DDL`** (tương thích PostgreSQL `9.4+`; không cần chạy script SQL Admin). Cấu hình lưu tại `current.coderun` (`code = "khambenh_option"`, nhánh `EmrBant.BatHoSoEmrTaiKhamBenh`).
- **Phiên bản tương thích đợt phát hành B4:** `OTH v1.26.1227.0`, `OTH.Adapter v1.26.1227.0`, `DH.XML4750 v1.26.1227.0`, `OTH.XForms.v.1.0 v1.26.1227.0`, `OTH.XForms v1.26.1227.0`, `XtraRPT v3.26.1227.0`, `HosPre.Reports v1.26.1227.0`, `HospitalAdmin v3.26.1227.0`, `Prescription v3.26.1227.1`.
- **Tài liệu hướng dẫn:** [Wiki hướng dẫn](https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Kham-benh-Ho-so-EMR-BANT-ngay-PR-814) | [HTML offline](https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/kham-benh/ho-so-emr-bant-ngay-pr-814.html)

---

### Phần 2 — Chi tiết thay đổi

- ✨: Phát hành kèm `OTH.XForms.v.1.0` để khách hàng sử dụng ngay công tắc bật/tắt **Hồ sơ Bệnh án ngày (EMR)** (mặc định TẮT) và liên kết Wiki hướng dẫn tại **`Cấu hình hệ thống` → `Cấu hình tùy chọn quản trị` → Tab `Khám bệnh`**.
- 🐛: Không thay đổi luồng quản trị hiện hữu.
- ☑: Tham chiếu Item #263 (`PR #814`, tích hợp `YEUCAU#947`, `e8074`, `e8128`, `e8221`, `e8448`, `e8550`, `e8587`, `e8647`, `e8854`, `e8872`, `e9086`).
- 📗: Zero-DDL 100% (tương thích PostgreSQL `9.4+`). Cấu hình lưu tại `current.coderun` (`code = "khambenh_option"`, nhánh `EmrBant`). Query popup `Rà soát <<SIGN>>` chỉ lấy metadata + boolean (`14.829 ms` trên `EXPLAIN ANALYZE`, không kéo cột nặng `xmlreport` về RAM).
- 📕: Đã build Release sạch toàn bộ cây DAG (`0` lỗi), review độc lập chỉ-đọc (`0 P0 / 0 P1` sau vá trọn bộ phát hiện của `Gemini Neon XHigh` và reviewer độc lập), kiểm chứng E2E WinForms qua `dh-his-bridge v3.31.2` (`blockSigning=true`, `eInvoiceMode=block`, `outboundNetMode=block_external`, `aliveCount=0`, `0% PII`, `13/13` ảnh S3 `HTTP 200`, `0` đụng row `4,183 B` `TT32_YHCT` trên `pknp_26122026_full`):
  - **Video E2E đầy đủ (BA YHCT 26):** https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612260340-item263_pr814_full_e2e_yhct26.mp4
  - **[P0-1] Designer nạp đủ 7 band / 98 control cho mẫu chưa có trong DB (`pknp_26122026_full`):** ![pr814_p01_designer_loaded_full_bangoaitruchung.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-263/202612270003-842_pr814_p01_designer_loaded_full_bangoaitruchung.png)
  - **[P0-2] YHCT (26) Tờ III mở đúng tab `Tổng kết` (`tabIdxTk: 4`), khóa `Chỉnh` khi `ravien = 1` & badge `Thiếu <<SIGN>>`:** ![pr814_p02_yhct26_to3_tongket_ravien1_locked.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612270004-843_pr814_p02_yhct26_to3_tongket_ravien1_locked.png)
  - **[P0-EXTRA-2] `PHIEU GOP` trang 1 (`DEMO YHCT 26 NP`, `4/4 tờ · 8 trang`, khử trùng `vaovien`+`to1`, `Mã số lưu trữ` không cắt):** ![pr814_phieugop_dedup_page1.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-263/202612270006-847_pr814_phieugop_dedup_page1.png)
  - **[P0-EXTRA-2] `PHIEU GOP` trang 3 (`Tờ I`, `0` chữ thô `<<SIGN>>`, `0` lặp `Page1`):** ![pr814_phieugop_dedup_page3_to1.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612270006-848_pr814_phieugop_dedup_page3_to1.png)
  - **[P0-EXTRA-1] Non-admin (`ldhoanp`, `YEUCAU#947`) ẩn nút `Thiết kế & Chèn <<SIGN>>` & `Rà soát <<SIGN>>`, khóa 6 nút ký:** ![pr814_yc947_nonadmin_hidden_design_audit.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-263/202612270007-849_pr814_yc947_nonadmin_hidden_design_audit.png)
  - **[P0-2] PKPN (`96148`) Chung (20) `ravien = 0` có diễn biến ngày: nút `Chỉnh` mở & giữ sau `Làm mới`:** ![pr814_p02_pkpn_chung20_ravien0_btnChinhTK_enabled.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612270008-850_pr814_p02_pkpn_chung20_ravien0_btnChinhTK_enabled.png)
  - **[NoSign #1] User thường thiếu `<<SIGN>>` (dải vàng chỉ dẫn liên hệ Quản trị):** ![pr814_final_01_user_nonadmin_thieusign_clean.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-751_pr814_final_01_user_nonadmin_thieusign_clean.png)
  - **[NoSign #2] Admin dải vàng & nút `[Thiết kế & Chèn <<SIGN>>]`:** ![pr814_final_02_admin_banner_crisp.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-755_pr814_final_02_admin_banner_crisp.png)
  - **[NoSign #3] Admin popup `Rà soát mẫu thiếu <<SIGN>>` (không kéo `xmlreport` về RAM):** ![pr814_final_03_admin_audit_dialog_crisp.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-756_pr814_final_03_admin_audit_dialog_crisp.png)
  - **[NoSign #4] Admin mở `XRDesignForm` kèm dropdown `Chèn chữ ký / EMR ▼`:** ![pr814_final_04_admin_report_designer.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-757_pr814_final_04_admin_report_designer.png)
  - **[NoSign #5] `Trang bìa SỐ HÓA` khóa 6 nút ký & không cảnh báo thiếu `<<SIGN>>`:** ![pr814_final_05_sohoa_bia_0pii.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-759_pr814_final_05_sohoa_bia_0pii.png)
  - **[NoSign #6] Hồi quy Option TẮT giữ nguyên tab `DS Bệnh án ngày`:** ![pr814_final_06_option_off_regression.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-754_pr814_final_06_option_off_regression.png)
  - **[NoSign #7] Hồi quy `PHIEU GOP` hết ký tự ô vuông `□`:** ![pr814_final_07_phieugop_0pii_v2.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-263/202612261653-761_pr814_final_07_phieugop_0pii_v2.png)

### HospitalAdmin.v.3.26.1223.1

- ✨: Phát hành đồng bộ OTH.Adapter (1.26.1223.4) + OTH.XForms.v.1.0 (1.26.1223.1): bổ sung tab Khám bệnh trên XFrmOptionAdmin (tạo động, không sửa Designer.cs, có icon tab, GroupControl riêng, tiêu đề/chức năng đậm, padding 2) để cấu hình current.coderun (code = "khambenh_option", Zero-DDL, mặc định false).
- 🐛: Bảo toàn 100% hành vi cũ khi tùy chọn TẮT (mặc định).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1151
- 📗: Zero-DDL, tương thích PG 9.2+.
- 📕: Kiểm thử E2E qua dh-his-bridge v3.30.4 (0% PII, HTTP 200):
  - HospitalAdmin → XFrmOptionAdmin → tab Khám bệnh (icon tab, group cấu hình riêng, tiêu đề/chức năng đậm, padding 2, mặc định TẮT): ![admin-tab-khambenh-polished](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230650-803_debug-image-admin-optionadmin-1151-tab-khambenh-polished.png)
  - Tab DS Bệnh án ngày — lọc Đã XN nhưng thiếu giờ (đúng 1 ca, chữ cam đậm): ![tab-dsbantngay-thieu-gio](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230643-799_debug-image-prescription-khambenh-1151-tab-dsbantngay-thieu-gio.png)
  - Tab DS Bệnh án ngày — Tất cả (Tổng: 78 | Chưa KT: 44 | Đã KT: 34 | Thiếu giờ XN: 1): ![tab-dsbantngay-all-78](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230644-800_debug-image-prescription-khambenh-1151-tab-dsbantngay-all-78.png)
  - Mở FrmTKBANTChung từ tab DS Bệnh án ngày (Option TẮT — không thanh đáy, không popup): ![tkbantchung-off](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1151/202612230644-801_debug-image-prescription-tkbantchung-1151-option-off-no-bar.png)
  - Khử nhân đôi 2612005089 (1 dòng) → mở thẳng FrmTKBANTYHCT (Option TẮT): ![tkbantyhct-off](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1151/202612230646-802_debug-image-prescription-tkbantyhct-1151-2612005089-option-off.png)

<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Triển khai tính năng **Bệnh án mẫu ngoại trú YHCT (PA 2 — `current.bant_mau`)** & **Trình thiết kế / áp dụng trực quan bằng `XtraReport`** (100% DevExpress v17.1): quản lý đa mẫu Toàn viện + Cá nhân BS (`FrmBantMauDesigner`, `FrmBantMauPicker`, `FrmBantMauPickPatient`), nút `Bệnh án mẫu` trên cả **`FrmTKBANTYHCT` (đầy đủ 47/47 trường)** lẫn **`FrmBANTYHCT` (nhận viện 12/47 trường giao nhau, mặc định xem trước Tờ I `19/BV-01`)**, `cboLoaiHsbaBant` trên `FrmKhamBenh` lấy động từ `EnumMauBenhAn`, thanh công cụ `DocumentViewerBarManager` (khóa Print/Export ở preview mẫu), `Xem đầy đủ (F11)`, lưu layout splitter, và **Hướng dẫn từng bước dạng Spotlight Overlay (`F1`) + `SuperToolTip`** (`BantMauGuideTour`). Công tắc bật/tắt tập trung fail-closed tại `HospitalAdmin` → Tab `Khám bệnh` (`current.coderun`, `code='khambenh_option'`, mặc định TẮT). Giữ nguyên 100% `ClsGiaTriMacDinh` (PR #703).
- 🐛: Vá tự cấp `txtSoLuu` (`GetSoLuuTru()`) khi áp mẫu `tabTongKet` (`ba.soluutru=2`, chống cấp trùng số lưu khi đã có số), vá mất dữ liệu chưa lưu khi chuyển tab trên `FrmTKBANTYHCT` (`_bantMauDirtyTabs`), vá fail-closed audit `WriteNhatKy`, cô lập mẫu cá nhân tại SQL, đồng bộ `MaxLength` 255/500/1000 tránh lỗi PG `22001`, và chặn bật công tắc khi chưa có bảng `current.bant_mau`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1139
- 📗: Tệp SQL Admin tách riêng (0 DDL runtime, PG 9.4+ tương thích, idempotent kiểm tra cấu trúc `pg_index`, PASS 15/15 DB, 0 dòng `current.system`): https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/Cap-nhat-cau-truc-CSDL-Admin-yeucau-1139-bant-mau.sql
- 📕: Hướng dẫn triển khai & sử dụng (`dh-assets/dh-huong-dan`): https://i.dh-his.com/dh-assets/dh-huong-dan/wiki/Kham-benh-Benh-an-mau-YHCT-YEUCAU-1139 (HTML offline: https://i.dh-his.com/dh-assets/dh-huong-dan/raw/branch/main/guides/kham-benh/benh-an-mau-yhct-yeucau-1139.html). Đã gắn trực tiếp `HyperlinkLabelControl` mở Wiki ngay trong `grpBantMau` của `XFrmOptionAdmin` (Tab `Khám bệnh`, `e8782`).
  - GIF tổng hợp 31 khung hình (`79.5s`, `0% PII`): https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260354-yeucau-1139-pr817-e2e-v2-31frames.gif
  - Toàn bộ **61 ảnh E2E S3 (`0% PII`, `HTTP 200`)**:
    - G1: Picker (47/47) — Guide Overlay Bước 1/12 (Bộ lọc mẫu): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8656-01-picker-guide-step1.png)
    - G2: Picker (47/47) — Guide Overlay Bước 6/12 (Lưu nhanh từ BA): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8656-02-picker-guide-step6-luunhanh.png)
    - G3: Designer — Guide Overlay Bước 1/12 (DisabledNote vàng): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8656-03-designer-guide-step1-disablednote.png)
    - G4: Picker (12/47 từ FrmBANTYHCT) — Guide Overlay Bước 1/9 (Tờ I): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8656-04-picker-12fields-guide-step1-to1.png)
    - B1: FrmBANTYHCT — Chế độ Xem (btnBantMau khóa đúng chuẩn): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8624-00-frmbantyhct-readonly.png)
    - B2: FrmBANTYHCT — Nhận viện mới (bThem=true, chưa có maba): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8624-01-frmbantyhct-them-moi.png)
    - B3: FrmBantMauPicker mở từ FrmBANTYHCT — Mặc định Tờ I (19/BV-01): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8624-02-picker-default-to1.png)
    - B4: FrmBantMauPicker — Checklist đúng 12/47 trường giao nhau: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8624-03-picker-12fields.png)
    - B5: FrmBANTYHCT — Áp đủ 12/12 trường (giữ nguyên sinh hiệu/ICD/Số BA): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e8624-04-frmbantyhct-applied-12fields.png)
    - P1: FrmBantMauPicker — Gom bộ lọc/CRUD/Lưu nhanh sang trái + icon 16×16: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260800-175_capture_agent-frmmain-mouj_1798271949484.png)
    - P2: FrmBantMauPicker — 3 cột mở Tùy chọn (nút đậm Xác nhận áp dụng vừa khít): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260800-176_capture_agent-frmmain-mouj_1798271962200.png)
    - P3: FrmBantMauPicker — Chế độ FULL (F11) ẩn trọn cả bộ lọc trái & panel phải: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260800-177_capture_agent-frmmain-mouj_1798271977921.png)
    - P4: FrmBantMauDesigner — Đồng bộ icon 16×16: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260800-178_capture_agent-frmmain-mouj_1798271996742.png)
    - A1: Case 1 — HospitalAdmin Tab Khám bệnh (Chưa có bảng): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260651-167_paa_01_admin_case1_no_table.png)
    - A2: Case 2 — Chặn BẬT khi thiếu bảng current.bant_mau: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260651-168_paa_02_admin_case2_blocked.png)
    - A3: Case 1b — Prescription TẮT an toàn (ẩn UI, 0 lỗi): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260651-169_paa_01b_prescription_case1_off.png)
    - A4: Case 3 — HospitalAdmin BẬT (nhãn xanh, && + Width=980): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260651-170_capture_agent-frmmain-1wan_1798267620070.png)
    - A5: Case 4b — Prescription BẬT (hiện [Bệnh án mẫu]): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260651-172_capture_agent-frmmain-2c2u_1798267740440.png)
    - A6: Case 5 — TẮT lại công tắc (giữ nguyên 1/1 dòng dữ liệu): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260651-173_capture_agent-frmmain-1wan_1798267809679.png)
    - D1: FrmKhamBenh — DevExpress ComboBoxEdit (20/21/26): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-157_e8428_01_khambenh_devex_combo_v3.png)
    - D2: FrmBantMauDesigner — Full DevExpress + Toolbar 1 hàng: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-165_e8428_02_designer_devex_toolbar_v2.png)
    - D3: FrmBantMauDesigner — Chế độ FULL trang in (F11): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-161_e8428_03_designer_full_f11.png)
    - D4: FrmBantMauPickPatient — GridControl + FindPanel: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-162_e8428_04_pickpatient_gridcontrol.png)
    - D5: FrmBantMauPicker — Sửa tùy chọn live & giữ Zoom 80%: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-164_e8428_05_picker_devex_tuychon_zoom_kept.png)
    - D6: FrmBantMauPicker — Chế độ FULL trang in (F11): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-159_e8428_06_picker_full_f11.png)
    - D7: FrmTKBANTYHCT — SimpleButton & hồi quy GetSoLuuTru(): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260611-166_e8428_07_tkbantyhct_apply_saved.png)
    - F1: Trước áp mẫu (txtSoLuu trống, chế độ Xem): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260400-147_item187_pr817_01_before_apply.png)
    - F2: Sau áp mẫu 26_M54.20 — Tự cấp số lưu 2026000384 ngay: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260400-149_item187_pr817_02_after_apply_visible.png)
    - F3: Bấm Lưu lần đầu THÀNH CÔNG NGAY (0 lỗi): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260400-150_item187_pr817_03_after_first_save.png)
    - F4: Hồi quy ca đã có số lưu 2026000380 (bật Ghi đè): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/202612260400-151_item187_pr817_04_case2_existing_soluu_kept.png)
    - #01: FrmKhamBenh — Toggle OFF: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-01_gd1_frmkhambenh_toggle_off.png)
    - #02: FrmKhamBenh — Toggle ON (20/21/26): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-02_gd1_frmkhambenh_toggle_on.png)
    - #03: Import BN thật M54.20 (0% PII): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-02b_gd1_import_bn_m5420.png)
    - #04: Designer Tab 1 — Hỏi bệnh: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-03_gd1_designer_tab1_hoibenh.png)
    - #05: Designer Tab 2 — YHHĐ (TRÊN): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-04_gd1_designer_tab2_yhhd_top.png)
    - #06: Designer Tab 2 — YHHĐ (DƯỚI): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-05_gd1_designer_tab2_yhhd_bot.png)
    - #07: Designer Tab 3 — YHCT (đủ 8 ô): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-06_gd1_designer_tab3_yhct_top.png)
    - #08: Designer Tab 3 — Tờ II p2: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-07_gd1_designer_tab3_yhct_to2_p2.png)
    - #09: Designer Tab 4 — Điều trị (9 ô): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-08_gd1_designer_tab4_dieutri_top.png)
    - #10: Designer Tab 4 — Tờ II p3: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-09_gd1_designer_tab4_dieutri_to2_p3.png)
    - #11: Designer Tab 5 — Tổng kết + Tờ III: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-10_gd1_designer_tab5_tongket_to3.png)
    - #12: Tờ I (19/BV-01) & Lưu Toàn viện: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-11_gd1_designer_to1_luu_thanhcong.png)
    - #13: RBAC & Clone TV->CN (lntanh): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-12_gd1_rbac_clone_canhan.png)
    - #14: Picker — Highlight vàng (bant=1): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-13_gd2_picker_highlight_vang.png)
    - #15: Áp tùy chọn — Panel phải TRÊN: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-14_gd2_picker_tuychon_top.png)
    - #16: Áp tùy chọn — Panel phải DƯỚI: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-15_gd2_picker_tuychon_bot.png)
    - #17: FrmTKBANTYHCT — Hỏi bệnh: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-16a_gd2_tkbant_tab1_hoibenh.png)
    - #18: FrmTKBANTYHCT — YHHĐ: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-16b_gd2_tkbant_tab2_yhhd.png)
    - #19: FrmTKBANTYHCT — YHCT: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-16c_gd2_tkbant_tab3_yhct.png)
    - #20: FrmTKBANTYHCT — Điều trị: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-16d_gd2_tkbant_tab4_dieutri.png)
    - #21: FrmTKBANTYHCT — Tổng kết (Trước vá): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-16e_gd2_tkbant_tab5_tongket.png)
    - #22: In thật Tờ II p1 — M54.20: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-17_gd3_xtrareport_print_m5420.png)
    - #23: In thật Tờ II p3 — Điều trị: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-17b_gd3_xtrareport_print_p3_dieutri.png)
    - #24: In thật Tờ III Tổng kết: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-17c_gd3_xtrareport_print_to3.png)
    - #25: Ký số EMR — Guard chặn an toàn: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-18_gd3_kyso_xacnhan.png)
    - #26: Viện phí Fees — N2026148036: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-19_gd4_fees_bant_chiphi.png)
    - #27: XFrmBKXuatXML4750 — D.S Xml: ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-20a_gd4_xml4750_list.png)
    - #28: Tab XML01 (2,105 B): ![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1139/e2e-v2/202612260334-20_gd4_xml4750_export.png)
    - #29: Tab XML05 (574 B): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-20b_gd4_xml4750_tab_xml5.png)
    - #30: Tab XML07 (854 B): ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-20c_gd4_xml4750_tab_xml7.png)
    - #31: Bảng đối chiếu 1-1 toàn chuỗi: ![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1139/e2e-v2/202612260334-21_gd4_bang_doi_chieu_xml_1_1.png)

## [v.3.26.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612250-NasDHSolutions.json)</sup></sup></sub>
- ✨: [PA 2] Phát hành `HospitalAdmin.exe` đồng bộ với `OTH.Entity.v.1.26.1225.2` & `OTH.XForms.v.1.0.v.1.26.1225.1` (`XFrmOptionPACS`: cấu hình mẫu link xem film PACS `{ORC-2}`/`{OBR-2}`, nút chèn nhanh, xem trước `&service_id=`, validate URL an toàn, Tab 3 tự mở theo từng loại CLS `dmloaicls`).
- 🐛: Bảo toàn `GetResultEndpoint` khi Lưu `XFrmOptionPACS` (vá P1 #4) và giữ `null` map cho cấu hình `VIETRAD`/`ECO` cũ khi không chỉnh bảng mapping.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1136#issuecomment-69251 (hdhiswork/YEUCAU#1136)
- 📗: Zero-DDL 100% (lưu JSON trong `current.coderun`, `code = 'EOptionPACS'`).
- 📕: Ảnh kiểm chứng E2E trên DB clone `tmp_repro_yc1136_69251` (0% PII, 0 secret):
  - Cấu hình URL mẫu `XFrmOptionPACS`: ![XFrmOptionPACS URL mẫu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-945_debug-image-admin-xfrmoptionpacs-savina-viewer-url-v3.png)
  - Chặn URL nguy hiểm (`javascript:alert(1)`): ![XFrmOptionPACS chặn URL](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-943_debug-image-admin-xfrmoptionpacs-invalid-url-blocked-v2.png)
  - Tab 3 `Mapping Nhóm Máy (dmloaicls)`: ![XFrmOptionPACS Tab 3](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1136/202612250240-939_debug-image-admin-xfrmoptionpacs-tab3-auto-open.png)

## [v.3.26.1224.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612244-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612244-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612244-NasDHSolutions.json)</sup></sup></sub>
- ✨: TOLAPTRINH#248: Đóng gói sẵn công cụ `HospitalAdmin/Tools/dh-pgbackup.exe` (**`1.2612.24.0`** chuẩn Assembly DH-HIS `1.YYMM.DD.<seq>`, Release: https://i.dh-his.com/dh-assets/dh-pgbackup-package/releases/tag/1.2612.24.0, Pure-Go `CGO_ENABLED=0`, **`14,577,152 B`**, SHA-256 **`cb09ee4ff4076e69bbec901bf866facfba6a650c87488c8a28625709e7f4063c`**, PE `FileVersion=1.2612.24.0`, `RT_ICON=7`, PE Imported DLLs = `[]`) kèm mục `<None Include="Tools\dh-pgbackup.exe">` (`CopyToOutputDirectory=PreserveNewest`) trong `HospitalAdmin.csproj` (tương đồng `Tools\DH.Hotfix.exe`) để gói MSI cài đặt 100% offline có sẵn `dh-pgbackup.exe` cạnh `HospitalAdmin.exe`, đồng thời tích hợp cơ chế tự tải/cập nhật dự phòng có kiểm chứng SHA-256 vào `%LocalAppData%\DH\dh-pgbackup\` trong `HosAdmin` (giữ thư mục MSI bất biến 100%).
- 🐛: Vá lỗi P0 gói MSI `HospitalAdmin` không kèm `dh-pgbackup.exe` khi bấm `Công cụ hỗ trợ → Trích xuất dữ liệu (Mới)` (vì `AsmSpy` chỉ gom assembly `.NET` tham chiếu nên bản Go cần đóng gói qua `Tools\`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/248
- 📗: Zero-DDL · 0 câu truy vấn DB mới · 0 sửa `LibraryApp.dll` · 0 chỉnh sửa `dhlibraries/` hay `otherlibraries/`.
- 📕: Phát hành `dh-pgbackup-go 1.2612.24.0`: [Release 1.2612.24.0](https://i.dh-his.com/dh-assets/dh-pgbackup-package/releases/tag/1.2612.24.0) · Tài liệu hướng dẫn khôi phục: [HUONG-DAN-SU-DUNG-RESTORE.md](https://i.dh-his.com/code-dh-hospital/dh-pgbackup-go/src/branch/main/docs/HUONG-DAN-SU-DUNG-RESTORE.md) · Video E2E (`1366×900` MP4, `0% PII`): [202612241306-v18_e2e_restore_nas_demo.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241306-v18_e2e_restore_nas_demo.mp4). Build Release sạch `HospitalAdmin.csproj` tự sao chép `bin\Release\dh-pgbackup.exe` đúng **`14,577,152 B`** & SHA-256 **`cb09ee4ff4076e69bbec901bf866facfba6a650c87488c8a28625709e7f4063c`** (`FileVersion=1.2612.24.0`); E2E WinForms qua `dh-his-bridge` ĐẠT 3/3 kịch bản (Option A offline MSI + Option C thiếu file tự tải & xác thực SHA-256 vào `%LocalAppData%` + Option C nâng cấp giữ `appDir` bất biến); E2E Benchmark 7+1 chế độ + 8/8 phân hệ DH-HIS & E2E Restore UX ĐẠT 100%; kiểm tra độc lập bảo mật & C#: `0 P0 / 0 P1 / 0 P2` (`PASS`).
  - ![Menu Công cụ hỗ trợ → Trích xuất dữ liệu (Mới) trên HospitalAdmin](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241110-895_e2e_msi_01_optionA_admin_menu.png)
  - ![Option C: Hộp thoại XMsgBox xác nhận tải khi thiếu dh-pgbackup.exe](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241110-898_e2e_msi_02_optionC_missing_prompt.png)
  - ![Option C: Hộp thoại XMsgBox hỏi cập nhật (Chọn Bỏ qua)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241140-916_e2e_msi_03_optionC_update_prompt_boqua.png)
  - ![v1.8.0-mvp: Restore Presets, Kỳ 2 tháng gần nhất & DPAPI prefs bền vững](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241306-v18_01_prefs_presets_periods.png)
  - ![v1.8.0-mvp: Tự sinh tên DB <= 63B & Tái sử dụng tệp cục bộ khớp SHA-256](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241306-v18_02_download_sha_reuse_autodbn.png)
  - ![v1.8.0-mvp: Báo đỏ trùng DB trực tiếp trên PG & gợi ý tên mới 1-click](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241306-v18_03_collision_red_alert_suggest.png)
  - ![v1.8.0-mvp: Khôi phục hoàn tất 100% bảng/dòng/OID & companion DB](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612241306-v18_04_restore_100pct_done.png)

## [v.3.26.1224.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612243-NasDHSolutions.json)</sup></sup></sub>
- ✨: TOLAPTRINH#245: HospitalAdmin.exe - menu Công cụ hỗ trợ → "Cấu hình dịch vụ ký số (khóa gọi dịch vụ, log, kiểm tra)" (giao diện DevExpress): cấu hình dịch vụ ký số lưu current.coderun (ưu tiên hơn .env), quản lý khóa gọi dịch vụ X-DH-Key (khóa chính do dịch vụ Go tự sinh + khóa đối tác, thu hồi bằng cách xóa), kiểm tra dịch vụ, xem log, nhật ký thay đổi. Dùng với dịch vụ ký số bản Go dh-chukyso-go (thay hoàn toàn bản NodeJS; luôn bắt buộc khóa, HIS cũ được 90 ngày chuyển tiếp).
- 🐛: Đóng gói lại với DLL đã phát hành của TOLAPTRINH#245 (DH.ChuKySo, HosAdmin): HIS gửi khóa chính X-DH-Key (đọc từ current.coderun) khi gọi dịch vụ ký số, chỉ tới đúng máy chủ cks.url (CallAPI, XtraRPT trình ký EMR, OTH.XForms hủy ký Phiếu 01).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/245
- 📗: Zero-DDL - 1 dòng `current.coderun` code `dhchukyso_cauhinh` (JSON bọc DHENC1; giá trị bảo mật DHSEC1 mã hóa bằng khóa chính). Không thêm bảng / cột / tham số current.system.
- 📕: Chi tiết: [Mo-ta-tolaptrinh-245-dich-vu-ky-so-go-coderun-khoa.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-245-dich-vu-ky-so-go-coderun-khoa.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-tolaptrinh-245-dich-vu-ky-so-go-coderun-khoa.md)). Launcher Issue245 Direct `--auto` 19/19 ĐẠT (môi trường tạm, dịch vụ Go thật; gồm gắn khóa kiểu XtraRPT HttpWebRequest); FullFlow mở form từ menu Công cụ hỗ trợ 8/8 ĐẠT; bộ dh-kyso-test 48 ĐẠT / 0 KHÔNG ĐẠT / 2 BỎ QUA (50 kịch bản); ký thật qua dịch vụ Go: Viettel MySign và VNPT SmartCA (PDF hợp lệ + XML CheckSignature = True), Viettel qua giao diện HIS (Prescription In & ký số DH EMR); bản NodeJS tự chuyển sang Go trên máy test 192.168.50.88: ĐẠT. Báo cáo: PR #769.
  - ![Cấu hình dịch vụ ký số - tab Cấu hình (gọn)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-misc/debug-image-hosadmin-frmcauhinhdichvukyso-lan3-cauhinh-gon.png)
  - ![Tab Khóa gọi dịch vụ - luôn bắt buộc](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-misc/debug-image-hosadmin-frmcauhinhdichvukyso-lan3-khoa-batbuoc.png)
  - ![Tab Kiểm tra dịch vụ & Log](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-245/debug-image-hosadmin-frmcauhinhdichvukyso-03-kiemtra-log.png)
  - ![Vị trí menu Công cụ hỗ trợ → Cấu hình dịch vụ ký số](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-misc/debug-image-hosadmin-frmmain-menu-congcuhotro-cauhinhdichvukyso.png)
  - ![Form trong HospitalAdmin thật](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-245/debug-image-hosadmin-his-cauhinhdichvukyso-03-kiemtra-log.png)

## [v.3.26.1224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612242-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin] Phát hành đồng bộ cùng `HosAdmin.v.3.26.1224.0`: bổ sung menu mới **`Trích xuất dữ liệu (Mới)`** (`mnBackupBDNew`) dưới `Công cụ hỗ trợ`, gọi công cụ Pure-Go `dh-pgbackup.exe ui --mode backup --handoff=stdin` (ẩn hoàn toàn Restore, `0` mật khẩu trên CLI/`%TEMP%`/log, kiểm tra quyền System Admin chặt fail-closed).
- 🐛: Giữ nguyên 100% menu cũ `Trích xuất dữ liệu` (`mnBackupBD`), không sửa `LibraryApp.dll`.
- ☑: [TOLAPTRINH #248](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/248) · [PR #779](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/779) · [dh-pgbackup-go v1.5.1-mvp](https://i.dh-his.com/dh-assets/dh-pgbackup-package/releases/tag/v1.5.1-mvp).
- 📗: Zero-DDL 100%, tương thích PostgreSQL 9.4+.
- 📕: Kiểm thử E2E qua `dh-his-bridge` (0% PII, HTTP 200):
  - **Menu mới `Trích xuất dữ liệu (Mới)` trên `HospitalAdmin → Công cụ hỗ trợ`:** ![admin-new-menu](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-248/202612232144-ui_v11_06_admin_new_menu.png)
  - **Mở `dh-pgbackup.exe --mode backup` từ menu mới (`stdin` pipe, ẩn Restore, `/api/restore*` trả `403`):** ![backup-only-from-admin](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-248/202612232144-ui_v11_07_backup_only_from_admin.png)
  - **Sao lưu hoàn tất (`v1.5.0-mvp`, badge 3 CSDL phụ, nút Mở thư mục, ẩn Tạm dừng):** ![backup-done-v15](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-248/202612240233-ui_v15_02_backup_done_ux_v15.png)
  - **Icon PE đa độ phân giải Windows (`dh-pgbackup.exe` & `dh-pgrestore.exe`, `v1.5.1-mvp`, `PE DLLs = []`):** ![windows-exe-icons](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-248/202612240316-ui_v151_01_windows_exe_icons.png)

## [v.3.26.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612241-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ phát hành OTH.Adapter.v.1.26.1224.2 (R3 P1-1 & P1-2 — AGiamDinh.4750.XML01.MA_DOITUONG_KCB.cs): thay CmdPgSQL.DbOid (live SQL pg_database) bằng KqClsToaThuocHelper.BuildDbScopeKey(CmdPgSQL.conn) (0 SQL round-trip, null-safe); bổ sung TTL 60s, giới hạn 256 entries và không cache giá trị rỗng "" cho _dmDoiTuongBhytFallbackCache; khóa chặt Guard Nhóm 0 (string.IsNullOrEmpty(bhyt) || bhyt == "0" trả "9" kể cả khi isTheTam == true).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát Unit (0 SQL pg_database, biên isTheTam) & E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 thấy trực tiếp cột MA_DOITUONG_KCB (0% PII):
  - ![R3 XML01 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240137-545_debug-image-r3-xml01-vienydhdt-case2-3-4-5c-1143.png)
  - ![R3 XML01 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612240138-543_capture_qa-adm-r3_1798076196552.png)

## [v.3.26.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612240-NasDHSolutions.json)</sup></sup></sub>
- ✨: `[HospitalAdmin]` Phát hành đồng bộ `OTH.Adapter` + `OTH.XForms.v.1.0` (`XFrmOptionAdmin`): bổ sung Tab 5 **`Tham số hệ thống`** (`UcThamSoHeThong`) lọc 100% RAM `< 5 ms` theo Phân hệ / Form lớn / Phạm vi / Tìm kiếm không dấu, chế độ nhóm truyền thống theo cột `module` DB, thanh gợi ý chéo `current.coderun`, nút **`Mở form cũ`** (`FrmTSHeThong`), cảnh báo `XMsgBox` cho tham số dùng chung ≥ 2 PH và che 22 tham số Secret (`••••••••` trên UI, `[MASKED]` trong `current.nhatky`).
- 🐛: Giữ nguyên 100% 4 tab cũ (`AppUpdate`, `Phân quyền chức năng`, `Quản lý kho Dược + Nhà thuốc`, `Khám bệnh`) và form truyền thống `FrmTSHeThong` / `FrmInputThamSo`; không sửa `LibraryApp.dll`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/249
- 📗: Zero-DDL 100%, tương thích PostgreSQL 9.4+; 1 `SELECT` loại cột `anh` bytea (~1.09 ms PG execution), parameterized `UPDATE WHERE LOWER(tents) = LOWER(:tents)` an toàn khi thiếu PK / trùng `id=1`; kèm script `tools/scan-system-params.py --check-diff`.
- 📕: Kiểm thử E2E qua `dh-his-bridge` v3.30.5 trên DB clone cô lập TTL 24h (`HTTP 200`, `0% PII`, `0 secret`):
  - **TC-01 — `XFrmOptionAdmin` đủ 5 tab + Tab 5 chế độ nhóm truyền thống:** ![tc01-5tabs](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-249/202612232215-debug-image-hosadmin-optionadmin-249-tc01-v2.png)
  - **TC-01b — Mở qua lại form cũ `FrmTSHeThong`:** ![tc01b-old-form](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-249/202612232203-debug-image-hosadmin-optionadmin-249-tc01b-old-frmtshethong.png)
  - **TC-02 & TC-03 — Lọc `Prescription → FrmRaToa` & Tìm không dấu `ky so` + gợi ý `current.coderun`:** ![tc02-tc03](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-249/202612232215-548_debug-image-hosadmin-optionadmin-249-tc02-tc03-filter-search-coderun.png)
  - **TC-04 — Cảnh báo `XMsgBox.Ques` dùng chung 5 PH & nhắc khởi động lại EXE:** ![tc04](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-249/202612232215-549_debug-image-hosadmin-optionadmin-249-tc04-shared-warning-and-restart.png)
  - **TC-05 — Lọc 20/971 tham số Secret che `••••••••` + nút `Hiện` & `[MASKED]` trong `current.nhatky`:** ![tc05](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-249/202612232215-debug-image-hosadmin-optionadmin-249-tc05-v2.png)

## [v.3.26.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` (`v.1.26.1223.0`): chuẩn hóa thứ tự xác định `MA_DOITUONG_KCB` theo QĐ 3276/QĐ-BYT (`XML4750_MA_DOITUONG_KCB_QD3276()`), bổ sung Guard không BHYT, tối ưu cache `Common.HisObj.Dmdoituong` & static cache `current.system` (TTL 60s), và xử lý các edge case theo chỉ đạo #67483.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên `db_vienydhdt_122026` (cấp 3) & `an_omon_full_07122026` (cấp 2) (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)
  - ![XML01 Grid Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-502_composed_grid_1797989102837.png)
  - ![XML01 Grid Case 5a, 5b & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/bridge-debug/202612230125-503_composed_grid_1797989104418.png)

## [v.3.26.1222.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612225-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612225-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612225-NasDHSolutions.json)</sup></sup></sub>
- ✨: TOLAPTRINH#232 (lần 2): Admin -> Danh mục chứng thư số -> nút **Kiểm tra dịch vụ ký số** gọi `GET <gốc cks.url>/kyso/version` và hiển thị **PHIÊN BẢN DỊCH VỤ KÝ SỐ** (trường `version`) in đậm, cỡ lớn ở dòng đầu hộp thoại; bỏ dòng "URL kiểm tra". `KetQuaKiemTraDichVuKySo.PhienBan` / `MoTaPhienBan`, `NoiDungHienThi(html)`.
- 🐛: Trước đây hộp thoại chỉ có đường dẫn `/kyso/version`, không có số phiên bản dịch vụ (trường `version` bị bỏ qua). Bản cũ (404) hiện "Không xác định (dịch vụ bản cũ...)", lỗi/không kết nối hiện "Không lấy được (...)"; `version = unknown` (chạy từ mã nguồn) có chú thích.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/232
- 📗: Không thay đổi CSDL; không đổi dịch vụ NodeJS (`/kyso/version` trả `{success, ok, version, name}`).
- 📕: Chi tiết: [Mo-ta-tolaptrinh-232-nut-kiem-tra-dich-vu-ky-so.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-232-nut-kiem-tra-dich-vu-ky-so.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-tolaptrinh-232-nut-kiem-tra-dich-vu-ky-so.md)). E2E launcher Issue232 `--capture` 65/65 PASS.
  - ![Phiên bản dịch vụ ký số](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-232/debug-image-chukyso-frmthongtincts-phienban-dichvu-01-hoat-dong.png)
  - ![Bản cũ 404](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-232/debug-image-chukyso-frmthongtincts-phienban-dichvu-02-ban-cu-404.png)

## [v.3.26.1222.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612224-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612224-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612224-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đồng bộ logic xác định MA_DOITUONG_KCB theo QĐ 3276/QĐ-BYT từ OTH.Adapter (XML4750_MA_DOITUONG_KCB_QD3276): thêm Guard không BHYT (trừ thẻ tạm 	hetam = 1), đưa 10 và nhóm không phải tự đến (1.2 -> 1.1 -> 1.3 -> 1.4 -> 1.5 -> 1.7) lên trước nhóm tự đến (1.16/1.17 -> 1.13/1.14/1.18 -> 1.11 -> 1.12 -> 1.15 -> 3.6 -> 3.2 -> 3.3), dùng IsNoiTruThuc() cho 1.15/3.6/3.2, và cache in-memory 5 tham số current.system.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1143
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md
- 📕: Đối soát E2E trên 192.168.50.79:5433 / db_vienydhdt_122026 & 192.168.50.79:5438 / an_omon_full_07122026 (0% PII):
  - ![Bảng kê 01/KBCB Trước (1.17) vs Sau (1.1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220235-477_debug-image-bangke-01kbcb-truoc-vs-sau-1143.png)
  - ![XML3176 Case 2, 3, 4, 5c](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220236-482_debug-image-xml4750-case2-3-4-5c-1143.png)
  - ![XML3176 Case 5a Không BHYT -> 9](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220303-483_capture_qa-adm-5a_1797908590661.png)
  - ![XML3176 Case 5b Cấp cứu & Hồi quy cấp 2 Ô Môn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1143/202612220349-486_debug-image-xml4750-omon-case5b-cap2-1143.png)

## [v.3.26.1222.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612223-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612223-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612223-NasDHSolutions.json)</sup></sup></sub>
- ✨: YEUCAU#1142: HospitalAdmin.exe: Công cụ hỗ trợ > Cấu hình tùy chọn quản trị > Tab 3 “Quản lý kho Dược + Nhà thuốc” (bật tính năng, gán kho theo tài khoản cho Medicine / SecondStore / Printer).
- 🐛: Đóng gói lại với DLL đã phát hành của YEUCAU#1142 (không đổi mã nguồn EXE): OTH.Adapter 1.26.1222.1, OTH.XForms 1.26.1222.0, OTH.XForms.v.1.0 1.26.1222.5, LibraryApp 4.26.1222.0, HosMed.Core 3.26.1222.0, HosPrinter 3.26.1222.3.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1142
- 📗: Zero-DDL — 1 dòng `current.coderun.option_phanquyen_kho_duoc_nt` (mặc định tắt => hành vi cũ 100%).
- 📕: Chi tiết: [Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md) (Local: [Mo-ta-he-thong](../../Mo-ta-he-thong/KHOADUOC-NHATHUOC/Mo-ta-yeucau-1142-chon-kho-cap-phat-theo-tai-khoan.md))
  - ![HospitalAdmin Tab 3](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1142/debug-image-hosadmin-xfrmoptionadmin-tab3.png)

## [v.3.26.1222.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612222-NasDHSolutions.json)</sup></sup></sub>
- ✨: TOLAPTRINH#238 (PA A-V2): Đóng gói `OTH.Entity.dll` & `OTH.XForms.v.1.0.dll` bổ sung tùy chọn **Bắt đầu thực hiện: Mặc định để trống NV thực hiện & nhớ NV đã chọn trong phiên (khi không chọn ê-kíp)** cùng danh sách Loại CLS áp dụng trên `XFrmOptionCLS`.
- 🐛: Nới chiều cao form `XFrmOptionCLS` (`898×630`) không cắt chữ; bật/tắt có hiệu lực tức thì sang `Diagnose` đang mở mà không cần khởi động lại.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/238
- 📗: Zero-DDL; lưu trong `current.coderun` (`code = 'EOptionCLS'`).
- 📕: Hướng dẫn thao tác & lưu đồ Mermaid theo từng tổ hợp tùy chọn: [Mo-ta-tolaptrinh-238-batdau-trong-nvth.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-238-batdau-trong-nvth.md)
![HospitalAdmin XFrmOptionCLS — Tắt vs Bật tùy chọn trống NV thực hiện](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-964_debug-image-hosadmin-xfrmoptioncls-tolaptrinh-238-before-after.png)
![Diagnose XFrmBatDauThucHienCDHA — Tắt option vs Ca 1 trống vs Ca 2 nhớ phiên RAM vs Cập nhật dath=4](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-965_debug-image-diagnose-xfrmbatdauthuchien-tolaptrinh-238-before-after.png)
![HospitalAdmin XFrmOptionCLS — Trạng thái bật đủ 6 dòng](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-capture_qa-238-admin_1797896734875.png)
![Diagnose XFrmBatDauThucHienCDHA — Ca 1 mặc định trống cả 3 ô](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-capture_qa-238-diag_1797896812381.png)
![Diagnose XFrmBatDauThucHienCDHA — Ca 2 tự nhớ NV thực hiện & Máy trong phiên RAM](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-238/202612212352-capture_qa-238-diag_1797896852614.png)

## [v.3.26.1222.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612221-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` (`1.26.1222.0`) & `OTH.XForms.v.1.0` (`1.26.1222.1`) (eCDS): ẩn checkbox `Không có CCCD` khi tạo ca mới (chỉ cho phép khi cập nhật ca cũ có `ID eCDS`) và khóa `Không có SĐT` với trẻ `< 12` tuổi trên `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E trên `HospitalAdmin.exe` (`tra_tracu_sobhxh3220_17112026`, 0% PII):
  - ![Ca mới ẩn Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-471_e2e-66328-newcase-cccd-sdt-adult.png)
  - ![Trẻ < 12 tuổi khóa Không có SĐT](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-472_e2e-66328-child-under12-sdt.png)
  - ![Ca cũ có ID hiện Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-473_e2e-66328-existingcase-cccd-bypass.png)

## [v.3.26.1222.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` (eCDS): ẩn checkbox `Không có CCCD` khi tạo ca mới (chỉ cho phép khi cập nhật ca cũ có `ID eCDS`) và khóa `Không có SĐT` với trẻ `< 12` tuổi trên `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E trên `HospitalAdmin.exe` (`tra_tracu_sobhxh3220_17112026`, 0% PII):
  - ![Ca mới ẩn Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-471_e2e-66328-newcase-cccd-sdt-adult.png)
  - ![Trẻ < 12 tuổi khóa Không có SĐT](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-472_e2e-66328-child-under12-sdt.png)
  - ![Ca cũ có ID hiện Không có CCCD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612210902-473_e2e-66328-existingcase-cccd-bypass.png)

## [v.3.26.1221.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612213-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612213-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612213-NasDHSolutions.json)</sup></sup></sub>
- ✨: TOLAPTRINH#232: đóng gói `DH.ChuKySo.dll` mới: Danh mục -> Danh mục chứng thư số có nút **Kiểm tra dịch vụ ký số** (trạng thái, `cks.url`, URL kiểm tra, mã HTTP, tên dịch vụ, thời gian phản hồi), kiểm tra ở luồng nền tối đa 5 giây.
- 🐛: Quản trị viên kiểm tra được dịch vụ ký số còn chạy / đúng bản / có chậm không trước khi bác sĩ ký, thay vì chỉ thấy lỗi lúc ký.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/232
- 📗: Không thay đổi CSDL (0 DDL/DML). Mô tả: [Mo-ta-tolaptrinh-232-nut-kiem-tra-dich-vu-ky-so.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-232-nut-kiem-tra-dich-vu-ky-so.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-tolaptrinh-232-nut-kiem-tra-dich-vu-ky-so.md))
- 📕: Admin -> Danh mục -> Danh mục chứng thư số -> bấm `Kiểm tra dịch vụ ký số`.
![Kiểm tra dịch vụ ký số - hoạt động](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-232/debug-image-chukyso-frmthongtincts-kiemtradichvu-01-hoat-dong.png)

## [v.3.26.1221.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612212-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612212-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612212-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin / Tổng hợp EXE từ OTH.Adapter, OTH.XForms.v.1.0, HosAdmin] (18/12/2026 — Orca Item #172, Đợt 1) Tổng hợp phát hành màn hình cấu hình giới hạn min/max nhập liệu 13 chỉ số sinh hiệu (`XFrmCauHinhSinhHieu` mở qua `mnOptionSinhHieu`: `HosAdmin -> Hệ thống -> Cấu hình giới hạn chỉ số sinh hiệu`) cùng lõi dùng chung `OTH.Adapter/SinhHieu/` (cache RAM 60s + `InvalidateCache()`, công tắc `KichHoat` mặc định `false`, 13 mẫu chuẩn y khoa, validate chéo `HardMin <= SoftMin <= SoftMax <= HardMax`). Thực hiện theo mô tả [CẤU HÌNH GIỚI HẠN MIN/MAX NHẬP LIỆU CHỈ SỐ SINH HIỆU (ĐỢT 1)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-cau-hinh-gioi-han-minmax-chi-so-sinh-hieu-dot1.md).
- 🐛: Đảm bảo công tắc mặc định `KichHoat = false` chạy 100% như cũ; tách ghi nhật ký `current.nhatky` (`WriteAuditLogBestEffort`) chạy ngoài transaction sau `tx.Commit()` tránh lỗi PostgreSQL `25P02` mất bản lưu `current.coderun`; bổ sung dirty-check `XMsgBox.Ques` khi đóng `XFrmCauHinhSinhHieu` có thay đổi chưa lưu (Lưu và Đóng im lặng không bật popup thứ 2 / Đóng không lưu / Hủy quay lại).
- ☑: Orca Item #172 — Triển khai Đợt 1 (Kế hoạch V3: Cấu hình giới hạn min/max nhập liệu chỉ số sinh hiệu).
- 📗: Zero-DDL 100% (PostgreSQL 9.4+). Lưu 1 dòng JSON duy nhất trong `current.coderun` (`code = 'sinhhieu_cauhinh_option'`, `UPDATE` trước rồi `INSERT WHERE NOT EXISTS`), hiển thị chỉ-đọc 5 tham số `current.system` (`ktcannang`, `ktsinhhieu`, `ktsinhhieu.customize`, `nt.gcs_chieucao_cannang`, `toasinhhieu`) và ghi nhật ký `current.nhatky`. Xem tài liệu: [Mo-ta-cau-hinh-gioi-han-minmax-chi-so-sinh-hieu-dot1.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Mo-ta-cau-hinh-gioi-han-minmax-chi-so-sinh-hieu-dot1.md).
- 📕: Quản trị viên mở `HospitalAdmin -> Hệ thống -> Cấu hình giới hạn chỉ số sinh hiệu` (`ShowForm.loginAdmin`), chọn `Tải mẫu chuẩn y khoa` hoặc chỉnh tay ngưỡng `Soft/Hard`, bật `KichHoat` và bấm `Lưu` để áp dụng ngay cho 6 màn hình Tiếp nhận / Hiệu chỉnh Đợt 1.
![Tong hop E2E HosAdmin XFrmCauHinhSinhHieu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-865_debug-image-hosadmin-xfrmcauhinhsinhhieu-tonghop.png)
![Tong hop E2E HosReg Soft va Hard R1](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-908_debug-image-hosreg-sinhhieu-tonghop-r1.png)
![Tong hop E2E BANT KSK NhanBenh HoiLuu R2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181202-918_debug-image-hosreg-dot1-morong-tonghop.png)
- Ảnh E2E chi tiết (S3 bucket `votranh415`, 0% PII):
  - `XFrmCauHinhSinhHieu` mặc định: ![844](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-844_debug-image-hosadmin-xfrmcauhinhsinhhieu-macdinh.png)
  - Tải mẫu chuẩn 13 chỉ số: ![845](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-845_debug-image-hosadmin-xfrmcauhinhsinhhieu-mauchuan.png)
  - Bắt lỗi `HardMin > SoftMin`: ![846](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-846_debug-image-hosadmin-xfrmcauhinhsinhhieu-loihardmin.png)
  - Lưu & mở lại `KichHoat = true`: ![847](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-847_debug-image-hosadmin-xfrmcauhinhsinhhieu-luukichhoat.png)
  - `XFrmCauHinhSinhHieu` hỏi lưu khi đóng Bước 1 (`XMsgBox.Ques` Lưu và Đóng im lặng / Bỏ qua): ![910](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-910_debug-image-hosadmin-xfrmcauhinhsinhhieu-hoiluu.png)
  - `XFrmCauHinhSinhHieu` hỏi lưu khi đóng Bước 2 qua `Esc` (Đóng không lưu / Hủy quay lại): ![912](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181202-912_debug-image-hosadmin-xfrmcauhinhsinhhieu-hoiluu-buoc2.png)
  - `FrmDangKyBH` chặn Hard + HA 100/120: ![850](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-850_debug-image-hosreg-frmdangkybh-chanhard.png)
  - `FrmDangKyBH` cảnh báo Soft 39.8°C: ![854](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-854_debug-image-hosreg-frmdangkybh-canhbaosoft.png)
  - `FrmHieuChinhBN` chặn Hard + tự mở `palSinhHieu` (0% PII): ![904](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-904_debug-image-hosreg-frmhieuchinhbn-chanhard.png)
  - `FrmChinhNhapVien` chặn Hard: ![858](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612180952-858_debug-image-hosreg-frmchinhnhapvien-chanhard.png)
  - `FrmDangKyKSK` chặn Hard + HA 100/120: ![902](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-902_debug-image-hosreg-frmdangkyksk-chanhard.png)
  - `FrmNhanBenh` import Excel `280 cm -> 2.8 m` & chặn Hard (0% PII, ẩn path): ![917](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181202-917_debug-image-hosreg-frmnhanbenh-chanhard.png)
  - `FrmDangKyBANT` chặn Hard 7 chỉ số + tự mở `palChuyenTuyen`: ![906](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-172/202612181139-906_debug-image-hosreg-frmdangkybant-chanhard.png)

## [v.3.26.1221.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612211-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin] Phát hành đồng bộ `OTH.Adapter`, `LibraryApp`, `HosAdmin` cho PA 1 (V4-A theo chỉ đạo `e4548`) chuyển đổi version thương hiệu `DHG.Hospital <-> DH.HIS` (và mở rộng đa version từ `BrandVersions.json`): giữ nguyên form cập nhật key cũ (`XFrmInputOneTextMultiline`), lưu tối đa 1 phiên bản `ver_*` duy nhất trong `current.coderun` (`code = 'MabvIsUsePrivateCodeBy'`), whitelist 8 trường hiển thị `override`, đọc 1 round-trip SQL lúc mở app, áp/lùi version live (`ver_default` xóa sạch `ver_*`/`ver_*_ext`) và bảo toàn 100% các key chức năng riêng legacy.
- 🐛: Vá phím tắt `F12` trên `FrmDangNhap` khi chạy bản `DH.HIS`; tối ưu cache `Bitmap` logo GDI+ trong `ClsBanQuyen.cs`; tự lọc sạch khoảng trắng/xuống dòng Base64 khi dán key trên hộp thoại cũ.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Zero-DDL (không thay đổi cấu trúc bảng CSDL). Thực hiện theo mô tả [CHUYỂN ĐỔI VERSION THƯƠNG HIỆU DHG.HOSPITAL ↔ DH.HIS THEO KEY TỔNG THỂ (PA 1 — V4-A)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/DUAN-34-Version-HIS/Mo-ta-chuyen-doi-version-his-v4a.md).
- 📕: `HospitalAdmin -> Hệ thống -> Cập nhật Hạn sử dụng chức năng riêng` → dán key version từ công cụ sinh key nội bộ (bàn giao riêng cho Quản trị viên, không lưu trên Gitea/GitHub) → xem chi tiết thay đổi trên `XMsgBox.Ques` → bấm `Đồng ý` (dán key `ver_default` để lùi về `DHG.Hospital` mặc định).
![R2-A1 - Hộp thoại XFrmInputOneTextMultiline cũ + dán key ver_dhhis có xuống dòng/khoảng trắng (P2-3)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180819-599_duan34_r2_a1_legacy_dialog_wrapped_key.png)
![R2-A2 - Hộp thoại XMsgBox.Ques xác nhận ver_dhhis hiện rõ Phiên bản, Dấu bản quyền và 12 phân hệ](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180819-600_duan34_r2_a2_confirm_ver_dhhis.png)
![R2-A3 - HospitalAdmin áp dụng live DH.HIS 2026 (DB chỉ lưu đúng 1 key ver_dhhis + 4 key legacy)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180819-601_duan34_r2_a3_live_dhhis_admin.png)
![R2-A4a - Hộp thoại XMsgBox.Ques xác nhận ver_dhhis + override tiếng Việt và cảnh báo whitelist](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180819-603_duan34_r2_a4a_confirm_ver_dhhis_override.png)
![R2-A4b - HospitalAdmin áp dụng live ver_dhhis + override tiếng Việt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-duan-34/202612180819-604_duan34_r2_a4b_live_dhhis_override.png)
![R2-A5a - Xác nhận lùi về mặc định bằng key ver_default (lưu ý tự xóa _ext cũ)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-duan-34/202612180819-605_duan34_r2_a5a_confirm_ver_default_rollback.png)
![R2-A5b - HospitalAdmin lùi live về DHG.Hospital mặc định (ver_default xóa sạch ver_* / ver_*_ext, giữ nguyên 4 key legacy)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180824-610_duan34_r2_a5b_live_default_clean_db.png)
![R2-A6 - XMsgBox.Warn từ chối key version không tồn tại (ver_khongtontai) không ghi DB](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-duan-34/202612180819-607_duan34_r2_a6_reject_unknown_version.png)
![R2-A7 - Cảnh báo key ver_dhhis hết hạn (< CURRENT_DATE PostgreSQL) tự trả về mặc định DHG.Hospital](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180819-608_duan34_r2_a7_expired_fallback_default.png)
![R2-A8 - Key chức năng legacy (pacs_release) giữ nguyên 100% hộp thoại XMsgBox.Ques cũ](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180819-609_duan34_r2_a8_legacy_key_unchanged.png)
![R1-Case 1 - Mặc định DHG.Hospital khi chưa có key](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180720-573_duan34_case1_default_dhg_admin.png)
![R1-Case 2c - Prescription tự nhận diện DH.HIS từ key DB](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-duan-34/202612180720-578_duan34_case2c_prescription_dhhis.png)
![R1-Case 3c - Đổi tiêu đề form con MDI bất kỳ qua MdiChildActivate](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-duan-34/202612180720-580_duan34_case3c_mdi_child_override.png)
![R1-Case 5 - Key ver_default + override giữ nền/menu DHG gốc và đổi tiêu đề](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180720-583_duan34_case5_ver_default_override.png)
![R1-Case 7 - Từ chối key sai Mã BV (mabvbh) bằng tiếng Việt](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-duan-34/202612180720-574_duan34_case7_wrong_mabvbh.png)
![R1-Case 9 - Vá phím tắt F12 trên FrmDangNhap khi bật DH.HIS](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-duan-34/202612180720-585_duan34_case9_login_f12_blocked_dhhis.png)

## [v.3.26.1221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành HospitalAdmin.exe với HosAdmin.dll và bộ thư viện PACS Việt Tiến của YEUCAU#1138.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1138
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PACS/Mo-ta-yeucau-1138-viettien-modern-pacs.md
- 📕: Vào Công cụ hỗ trợ → Cấu hình kết nối Hệ thống PACS → Việt Tiến (JSON REST). Chỉ bật tại cơ sở thật sau khi đối chiếu mẫu ACK của đối tác.

## [v.3.26.1218.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612182-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phát hành đồng bộ `OTH.Adapter` & `OTH.XForms.v.1.0` cho phân hệ Liên thông Bệnh truyền nhiễm (eCDS): sửa ánh xạ Nghề nghiệp (`TE1`/`LR`/`TM`/`DV`/`100`/`TN`/`NT2`/`KH`), bảo vệ `SyncThonByCachedXa` & `SaveSharedMappingsFromUi`, tối ưu `dmxa4750`, sửa `XFrmEcdsCaseEditor` (Thôn, Tử vong, G6PD) và gỡ toàn bộ ảnh rò rỉ PII cũ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📕: Đối soát E2E trên `HospitalAdmin.exe` (`tra_tracu_sobhxh3220_17112026`, `17/11/2026`, 0% PII):
  - ![AutoMap Nghề nghiệp TE1](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612181449-459_e2e-66064-config-nghe-te1.png)
  - ![Tab 5 Sốt rét G6PD](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612181427-454_capture_e2e-65452-admin_1797603803182.png)

## [v.3.26.1218.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp bản cập nhật `OTH.Adapter` & `OTH.XForms.v.1.0` cho phân hệ Quản lý & Cấu hình Liên thông Bệnh truyền nhiễm (eCDS QĐ 4039): Tab `Ánh xạ Dân tộc & Nghề nghiệp (dùng chung)`, `LookUpEdit` tìm kiếm cho Thôn/Ấp, Phân loại lâm sàng, Đơn vị XN, Cơ sở chuyển tuyến.
- 🐛: Khắc phục lấy Xã/Phường 2 cấp (`maxa2cap`), reset Thôn khi đổi Xã, tách khóa ánh xạ `his:`/`4750:` (Khmer `58` không bị Tày `6` ghi đè), và đồng bộ 100% 20 enum theo OpenAPI `gs.vadp.gov.vn/public/api-docs/fast-api`.
- ☑: [YEUCAU #863 (Comment #65160, #65200, #65219)](https://i.dh-his.com/hdhiswork/YEUCAU/issues/863#issuecomment-65200 (hdhiswork/YEUCAU#863))
- 📗: Đọc `current.dmxa4750`, `current.dmdantoc`, `current.dmnghe` và lưu ánh xạ dùng chung vào `EOptionECDS.CustomMappings` (`current.coderun`).
- 📕: Đã kiểm chứng E2E trên `HospitalAdmin.exe` (`tra_tracu_sobhxh3220_17112026`, `17/11/2026`): [E2E-1 AutoMap](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-306_capture_e2e-65219-admin_1797559628473.png), [E2E-1 Ca Khmer 58](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-307_capture_e2e-65219-admin_1797559681330.png), [E2E-2 Đổi Xã reset Thôn](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-308_capture_e2e-65219-admin_1797559692331.png), [E2E-3 Tab 3 Enum](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-309_capture_e2e-65219-admin_1797559717607.png), [E2E-4 Hình thức ĐT](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-310_capture_e2e-65219-admin_1797559727636.png), [E2E-5 Sốt rét](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612180211-311_capture_e2e-65219-admin_1797559763381.png).

## [v.3.26.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận cập nhật từ thư viện `DH.ChuKySo`: màn hình Danh mục chứng thư số (`FrmThongTinCTS`) hỗ trợ khai báo tùy chọn `Client ID` / `Client Secret` / `Profile ID` theo từng đơn vị cho Viettel MySign (`loai = 1`, Zero-DDL), mở đồng bộ ký PDF cho VNPT SmartCA (`loai = 3`) và bổ sung cache RAM ngắn (TTL 60s) cho CTS tổ chức khi ký lô XML4750.
- 🐛: Bật che ký tự mật khẩu (`●`) cho các ô bí mật trên `FrmThongTinCTS` (`Password`, `Pin/User secret`, `SP Password/Client Secret`), khóa `ReadOnly` đầy đủ `txtSpId`/`txtSpPassword` sau `Insert`/`Update` và chống lộ mật khẩu cũ khi đổi loại CTS.
- ☑: [hdhiswork/YEUCAU#1111](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1111#issuecomment-64746 (hdhiswork/YEUCAU#1111)) | [PR #696](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/696)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL). Xem tài liệu: [Tích hợp chữ ký số VNPT SmartCA & đa nhà cung cấp CKS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md)).
- 📕: Cập nhật `DH.ChuKySo.dll` mới nhất trên `HospitalAdmin`, `Reports` và các phân hệ ký PDF; cập nhật dịch vụ ký số NodeJS `dhchukyso` phiên bản mới.
![FrmThongTinCTS - VNPT che mật khẩu](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1111/debug-image-chukyso-frmthongtincts-sau-vnpt-che-matkhau.png)
![FrmThongTinCTS - Viettel Client ID theo đơn vị](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1111/debug-image-chukyso-frmthongtincts-sau-viettel-clientid.png)

## [v.3.26.1217.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612173-NasDHSolutions.json)</sup></sup></sub>
- ✨: Không có (cập nhật bản phát hành kèm `OTH.Entity` `1.26.1217.3` và `OTH.Adapter` `1.26.1217.5`).
- 🐛: Khắc phục lỗi xuất XML2 4750 và in Bảng kê 6556 mẫu 697 sai đơn giá & tỷ lệ thanh toán đối với thuốc thanh toán theo tỷ lệ (`0 < tyle_tt < 100`) theo phương án PA-M3 (`xSQLTHUOC.cs`, `EBKChiPhiKCB.cs`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1139
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL). Giữ nguyên quy ước gốc `giabhyt` lưu giá đã nhân tỷ lệ.
- 📕: Tài liệu mô tả hệ thống: [Mo-ta-loi-1139-thuoc-ty-le-thanh-toan-bhyt-xml2-bang-ke-697.md](../../Mo-ta-he-thong/BHXH/Mo-ta-loi-1139-thuoc-ty-le-thanh-toan-bhyt-xml2-bang-ke-697.md) ([GitHub](https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-loi-1139-thuoc-ty-le-thanh-toan-bhyt-xml2-bang-ke-697.md)).
  ![LOI#1139 XML02 trước/sau (BV Tâm Phúc)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1139/debug-image-admin-xfrmbkxuatxml4750-xml02-pam3-truoc-sau.png)
  ![LOI#1139 Bảng kê 697 trước/sau (BV Tâm Phúc)](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1139/debug-image-admin-xfrmbkhosokcb-bangke-pam3-truoc-sau.png)

## [v.3.26.1217.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612172-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận cập nhật từ thư viện `DH.ChuKySo`: hoàn thiện fallback nhãn động `GetTenLoaiCts` trên màn hình Thông Tin CTS (tránh in nhầm `"0 - SoftDream"` cho loại CKS ngoài `{0, 1, 3}`) và bảo toàn stack trace gốc (`throw;`) trong `CTSAdapter.GetDanhSachCtsXmlActive`.
- 🐛: Vá hậu kiểm toán `TOLAPTRINH#201#issuecomment-64681` và cập nhật ảnh bằng chứng E2E đọc rõ nội dung hộp thoại `XMsgBox.Warn` chặn trùng `xml = 1`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/201#issuecomment-64681 (hdhiswork/TOLAPTRINH#201)
- 📗: Zero-DDL (không thay đổi cấu trúc bảng `current.dmcts`).
- 📕: Tài liệu mô tả chi tiết: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-tolaptrinh-201-chan-trung-cts-xml-va-cboloai.md
![E2E Sau sửa: Chặn cứng trùng CTS ký XML BHXH bằng XMsgBox.Warn đọc rõ danh sách dòng trùng](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-201/202612171253-debug-image-admin-frmthongtincts-chan-trung-xml-xmsgbox-ro-net-201.png)

## [v.3.26.1217.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận dồn nhật ký EXE cho **PA 1 (`YEUCAU#1131`)** từ `OTH.Entity`, `OTH.XForms`: bổ sung checkbox `Truyền mã tra cứu (hddtprefixfkey) vào trường BuyerCode khi phát hành HĐĐT MISA` (`V_MisaSendBuyerCodeByPrefixFKey`, mặc định TẮT `NotUse = 0`) trên màn hình **Cấu hình hóa đơn điện tử** (`XFrmHisOption`).
- 🐛: Không sửa mã nguồn C# trên `HospitalAdmin`; tương thích ngược nhị phân 100% và dựng UI động trên `XFrmHisOption.cs` không gây xung đột.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1131
- 📗: Zero-DDL — cấu hình lưu JSON tại `current.coderun` (`code = 'hddt_allhisoption'`). Xem tài liệu: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-buyercode-1131.md
- 📕: Mở `HospitalAdmin.exe` → Cấu hình hóa đơn điện tử (`XFrmHisOption`) → tab `Cấu hình sử dụng` → `Cấu hình đặc thù`. Ảnh UI Tắt/Bật: https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1131/202612170619-605_debug-image-fees-xfrmhisoption-tat-bat-buyercode.png

## [v.3.26.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận cập nhật từ thư viện `DH.ChuKySo` v.24.26.1217.0: màn hình `Danh mục chứng thư số` (`FrmThongTinCTS`) bổ sung Loại **`3 - VNPT SmartCA`** (SP769, ký tự động TOTP) để ký **XML gửi BHXH** (`<CHUKYDONVI>` XML 4750/130/3176, Check-in) qua dịch vụ ký số chung `POST {cks.url}/kyso`. Khi chọn VNPT: hiện ô **SP ID (client_id) / SP Password (client_secret)** tự điền sẵn giá trị mặc định, đổi nhãn theo tên thẻ VNPT (`uid`, `password`, `user_secret`) kèm chú thích (tooltip) nơi lấy khoá **TOTP Nâng cao**, tự tích "Sử dụng ký số Hồ sơ XML gửi BHXH"; giữ nguyên chốt chặn duy nhất 01 CTS ký XML (TOLAPTRINH#201).
- 🐛: `Danh mục chứng thư số` — dòng `loai = 3` không còn bị hiển thị thành SoftDream khi đổi dòng trên lưới; bấm Thêm rồi Bỏ qua không làm dòng đang chọn hiển thị sai dữ liệu vừa gõ.
- ☑: [hdhiswork/YEUCAU#1111](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1111) | [PR C# #601](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/601)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL): dùng lại `current.dmcts` (`loai = 3`, `taikhoan = uid`, `matkhau` = JSON `{password, sp_id, sp_password}`, `pin = user_secret`, `xml = 1`) và `cks.url`. Cần dịch vụ ký số NodeJS (`dh-javascript-sources`) bản có `providers/vnpt.provider.js`. Thực hiện theo mô tả [Tích hợp chữ ký số VNPT SmartCA ký XML BHXH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md) ([Local Relative](../../Mo-ta-he-thong/Chu-ky-so/Mo-ta-yeucau-1111-tich-hop-cks-vnpt-smartca.md)).
- 📕: Cập nhật `DH.ChuKySo.dll` mới nhất trên `HospitalAdmin`; mở `Khai báo số liệu → Nhân viên → Danh mục chứng thư số`, chọn Loại `3 - VNPT SmartCA` để khai báo chứng thư tổ chức VNPT ký XML BHXH. SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) giữ nguyên.
  ![Danh mục chứng thư số - Loại 3 VNPT SmartCA](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1111/debug-image-chukyso-frmthongtincts-02-vnpt-go-tay.png)

## [v.3.26.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Ghi nhận cập nhật từ thư viện `DH.ChuKySo`: bổ sung chốt chặn cứng duy nhất 01 CTS ký XML BHXH (`xml = 1`) trên màn hình `Thông Tin CTS` bằng `XMsgBox.Warn` liệt kê chi tiết các dòng cấu hình trùng, bổ sung `ORDER BY COALESCE(loai, 0) ASC, manv ASC LIMIT 1` khi lấy CTS XML đơn vị và thông báo tường minh khi ký PDF cá nhân bị chặn do nhân viên gắn cờ `xml = 1`.
- 🐛: Khắc phục lỗi cho phép lưu trùng nhiều dòng `xml = 1` trên `Thông Tin CTS` và lỗi Combobox loại chữ ký số (`cboLoai`) không thay đổi theo tài khoản đang chọn trên lưới (`YEUCAU#1104#issuecomment-63122`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/201#issuecomment-62976 (hdhiswork/TOLAPTRINH#201)
- 📗: Zero-DDL (không thay đổi cấu trúc bảng `current.dmcts`).
- 📕: Cập nhật `DH.ChuKySo.dll` mới nhất trên `HospitalAdmin`; mở `Khai báo số liệu → Nhân viên → Danh mục chứng thư số` để kiểm tra và quản trị duy nhất 01 chứng thư đơn vị ký XML BHXH.
  ![Đối soát Trước/Sau: Chặn cứng trùng CTS ký XML BHXH bằng XMsgBox](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-201/202612160629-177_debug-image-admin-frmthongtincts-chan-trung-xml-truoc-sau.png)
  ![Đối soát Trước/Sau: Sửa bug Combobox cboLoai đổi đúng theo từng tài khoản](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-201/202612160629-178_debug-image-admin-frmthongtincts-cboloai-truoc-sau.png)

## [v.3.26.1215.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612153-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612153-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612153-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin / OTH.Entity / OTH.XForms.v.1.0] Đồng bộ phát hành tùy chọn EOptionCLS (BatDauThucHienMacDinhTrongBSDocKQ, DsMaLoaiClsBatDauThucHienTrongBSDocKQ mặc định false) trên màn hình XFrmOptionCLS phục vụ Diagnose (Bắt đầu thực hiện CĐHA mặc định để trống BS đọc KQ chung hoặc theo Loại CLS như DT; XQ).
- 🐛: Tự động đồng bộ trạng thái khóa/mở ô chọn Loại CLS theo checkbox; bảo toàn 100% hành vi khách hàng cũ khi chưa kích hoạt tùy chọn.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/192
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL); lưu JSON mở rộng vào current.coderun (code = 'EOptionCLS'). Thực hiện theo mô tả [BẮT ĐẦU THỰC HIỆN CĐHA MẶC ĐỊNH ĐỂ TRỐNG BS ĐỌC KẾT QUẢ THEO TÙY CHỌN EOPTIONCLS, TỰ ĐỘNG NẠP MÃ MÁY THỰC HIỆN TRONG RAM VÀ ĐỒNG BỘ LỌC Ê-KÍP THEO LOẠI CLS TRÊN DIAGNOSE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-192-bat-dau-thuc-hien-cdha-trong-bs-doc-kq-va-loc-ma-may-ekip.md)
- 📕: Cấu hình tại HospitalAdmin → Khai báo số liệu → Cận lâm sàng và dịch vụ → Cấu hình tùy chọn in phiếu cận lâm sàng (XFrmOptionCLS). ![Cấu hình XFrmOptionCLS & Hồi quy Nhóm 1](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-192/202612150805-060_issue192-comp4-option-case4.png)

## [v.3.26.1215.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612152-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612152-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612152-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản phát hành `DH.ThongTinKSK.dll v1.26.1215.0` (TOLAPTRINH#196 · Hướng R2) cho phân hệ Quản trị & Hồ sơ SKSS/BMTE (HospitalAdmin.exe): thiết kế lại giao diện `FrmThongTinSKSS` (Hồ sơ SKSS/BMTE E-MCH V1.15) bằng DevExpress `LayoutControl` v17.1 (`LayoutMode.Table`), tách khung Xem trước XML vào Tab 7 (`7. Nhật ký & Xem XML`) và chuẩn hóa khung vỏ 3 tầng (`tblRoot`: `AutoSize` / `100%` / `AutoSize`) với thanh nút đáy cố định tự căn gọn `<= 94% WorkingArea` độc lập mọi độ phân giải (`1024×768` đến `1920×1080`, DPI `125%–150%`).
- 🐛: Khắc phục triệt để lỗi `FrmThongTinSKSS` tràn đáy/che khuất thanh nút chức năng ở màn hình `1366×768`, `1280×720`, `1024×768` và DPI cao; đồng bộ ẩn/hiện `ApplyTreSoSinhRules` (Tab 3) bằng `LayoutVisibility` chống nhãn mồ côi; bảo toàn 100% 106 trường nhập liệu, kiểm tra ràng buộc và cấu trúc XML E-MCH V1.15.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/196
- 📗: Không thay đổi cấu trúc CSDL (Zero-DDL 100%); giữ nguyên toàn bộ logic lưu trữ `current.skss_bmte` và cấu trúc XML E-MCH V1.15 trong `ASkssBmte`.
- 📕: Mở chức năng Hồ sơ SKSS/BMTE (`FrmThongTinSKSS`) trên Quản trị & Hồ sơ SKSS/BMTE (HospitalAdmin.exe). Tài liệu đặc tả DH-02: [THIẾT KẾ LẠI GIAO DIỆN HỒ SƠ SKSS/BMTE (FrmThongTinSKSS) BẰNG DEVEXPRESS LayoutControl v17.1 + TÁCH XML SANG TAB 7 + KHUNG 3 TẦNG](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH.ThongTinKSK/Mo-ta-tolaptrinh-196-thiet-ke-lai-frmthongtinskss-layoutcontrol.md). ![Ảnh 1: Trước vs Sau 1366x768 & 1280x720](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-196/202612150524-380_tolaptrinh-196-anh1-truoc-vs-sau.png) ![Ảnh 2: Đa độ phân giải 1024x768 đến 1920x1080](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-196/202612150524-381_tolaptrinh-196-anh2-da-do-phan-giai.png) ![Ảnh 3: Luồng nghiệp vụ thật, Tab 7 Xem XML & Tab 3 Sinh đẻ](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-196/202612150524-382_tolaptrinh-196-anh3-luong-nghiep-vu-tab7-tab3.png)

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản vá liên thông Bệnh truyền nhiễm (eCDS - QĐ 4039) theo review `#61957` từ `OTH.Adapter` và `OTH.XForms.v.1.0` (tự điền `maTinh` cho `CatThon`, đồng bộ đạt `11/11` danh mục).
- 🐛: Đồng bộ bản vá P0 chống retry sai mật khẩu/khóa tài khoản/thiếu cấu hình và khắc phục toàn bộ lỗi cắt chữ giao diện trên `XFrmEcdsManager`, `XFrmEcdsConfig`, `XFrmEcdsCaseEditor`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không thay đổi cấu trúc CSDL; tiếp tục tái sử dụng `current.uuid_state` (tiền tố `syncecds`).
- 📕: Đã kiểm thử E2E live trên `HospitalAdmin.exe` (`emr_tracu` + Cổng Đào tạo `daotao-gs.vadp.gov.vn`) xác nhận `11/11` danh mục, hết cắt chữ 3 form, lọc đủ 6 nhóm, gửi lại `998630005` (`B50`) về `Đã gửi` và kiểm tra dirty-check. ![079](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-079_capture_e2e-61957-admin_1797297787067.png) ![081](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-081_capture_e2e-61957-admin_1797297900746.png) ![082](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-082_capture_e2e-61957-admin_1797297915101.png) ![083](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-083_capture_e2e-61957-admin_1797297952443.png) ![085](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612150131-085_capture_e2e-61957-reports_1797298242211.png)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.XForms, OTH.Adapter, Roo.Exe] Nâng cấp Quản lý cài đặt module (`XFrmModule`): bổ sung nút **Ngừng áp dụng** và **Xóa phiên bản** lẻ trên lưới con `viewDsInPg`; hoàn thiện dọn rác `pglibs` & `pg_largeobject_metadata` an toàn tham chiếu theo lô SQL.
- 🐛: [OTH.XForms, OTH.Adapter, Roo.Exe] Sửa lỗi nút **Xóa cập nhật** không xóa `pgactive`/`pgexe`/`pglibs`/Large Object và kết thúc im lặng; bỏ 2 dòng rác `UNKNOW`, chặn ghi rác `pgactive` cho nhóm chưa hỗ trợ nhiều phiên bản, báo lỗi minh bạch qua `XMsgBox.Error`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1134
- 📗: Không thay đổi cấu trúc CSDL (`<ten_csdl>_app`); tương thích ngược 100% PostgreSQL 9.0+/11+.
- 📕: Vào `Tiện ích` → `Quản lý cài đặt module`. Thực hiện theo mô tả [SỬA LỖI ADMIN KHÔNG XÓA ĐƯỢC CẬP NHẬT MODULE, DỌN RÁC THƯ VIỆN AN TOÀN THAM CHIẾU VÀ NÂNG CẤP LƯỚI PHIÊN BẢN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Mo-ta-loi-1134-admin-xoa-cap-nhat-module.md). ![171_loi1134_compare_before_after_case1a.png](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612142243-171_loi1134_compare_before_after_case1a.png) 🎬 [Video E2E có overlay](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1134/202612142249-175_video_loi1134-db1-after_1797288555819.mp4)

## [v.3.26.1214.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612142-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ bản vá liên thông Bệnh truyền nhiễm (eCDS - QĐ 4039) từ `OTH.Adapter.v.1.26.1214.1`: ánh xạ mã ICD-10 `A91` → `A97` cho Sốt xuất huyết Dengue (hỗ trợ lọc theo cả `A91` và `A97`, giữ nguyên seed HIS).
- 🐛: Bổ sung retry tạm thời (tối đa 2 lần) khi đồng bộ danh mục lớn như `thon` và giữ nguyên cache cũ nếu lỗi mạng/HTML tạm thời.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không thay đổi cấu trúc CSDL; tiếp tục tái sử dụng `current.uuid_state` (tiền tố `syncecds`).
- 📕: Đã kiểm thử E2E live trên `HospitalAdmin.exe` (`emr_tracu` + Cổng Đào tạo `daotao-gs.vadp.gov.vn`) xác nhận 4 ca `A91` hiển thị với mã `A97` và gửi live thành công ca `998630001` (`ID eCDS: 75d31f1e-0216-4801-9875-b4f5c002d107`, `Mã ca bệnh: 294614520`). ![060](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141318-060_capture_e2e-863-admin_1797252809217.png) ![075](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141335-075_capture_e2e-863-phaseb_1797255119443.png) ![077](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/202612141335-077_capture_e2e-863-phaseb_1797255330376.png)

## [v.3.26.1214.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612141-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin / OTH.Entity / OTH.XForms.v.1.0] Đồng bộ phát hành 2 tùy chọn `EOptionCLS` (`UuTienKhoaCLSKhiChonBacSi`, `LocEkipTheoLoaiCLSCauHinhMay` mặc định `false`) trên màn hình `XFrmOptionCLS` phục vụ `Diagnose`.
- 🐛: Bảo toàn 100% hành vi khách hàng cũ khi chưa bật tùy chọn.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/183
- 📗: Lưu JSON mở rộng vào `current.coderun` (`code = 'EOptionCLS'`). Thực hiện theo mô tả [ƯU TIÊN KHOA CẬN LÂM SÀNG KHI CHỌN NHÂN VIÊN CHẨN ĐOÁN VÀ LỌC Ê KÍP THỰC HIỆN THEO LOẠI CLS CỦA MÁY TRÊN DIAGNOSE](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Mo-ta-tolaptrinh-183-diagnose-chon-bs-ekip-theo-loaicls.md)
- 📕: Cấu hình tại HospitalAdmin → Khai báo số liệu → Cận lâm sàng và dịch vụ → Cấu hình tùy chọn in phiếu cận lâm sàng (`XFrmOptionCLS`):
  - Cấu hình `XFrmOptionCLS` & Tương thích ngược: ![E2E 1 - EOptionCLS](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-183/202612131913-debug-image-diagnose-optioncls-tuong-thich-nguoc.png)

## [v.3.26.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612140-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Tích hợp bản cập nhật `OTH.Adapter.dll` cho phân hệ `HospitalAdmin` (`XFrmBKXuatXML4750`): ưu tiên `current.qtdieutri.hoibenh` & fallback `bant=1` cho `LY_DO_VV` trên BANT, lọc `COALESCE(kb.xoa,0)=0` & lọc chuẩn dòng `bant=0` trùng `(madv,maphong)` trên BANT ngày (bảo toàn chuyên khoa khác), và khử trùng lặp phòng vệ `CHAN_DOAN_VAO`.
- 🐛: Khắc phục triệt để lỗi thẻ số 22 XML1 (`LY_DO_VV`) trên BANT hiển thị nhầm `Diễn biến` hoặc rỗng và lỗi `CHAN_DOAN_VAO` bị nhân lặp x2..x21 lần khi xem/xuất XML 4750/3176 trên `HospitalAdmin`; bảo toàn 100% Ngoại trú thường, BANT đa chuyên khoa, Nội trú và Giấy hẹn chuyển tuyến.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/184
- 📗: Zero-DDL runtime. Thực hiện theo mô tả [XỬ LÝ TRIỆT ĐỂ LỖI TRƯỜNG SỐ 22 XML1 (LY_DO_VV) TRÊN BANT LẤY NHẦM DIỄN BIẾN & LỖI CHAN_DOAN_VAO NHÂN LẶP X2..X21 LẦN](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Mo-ta-tolaptrinh-184-fix-lydovv-bant-va-chandoanvao-xml1.md)
- 📕: HospitalAdmin → Xuất XML4750 (`XFrmBKXuatXML4750`) → Xem XML4750/3176 kiểm tra tab `XML01` cột `LY_DO_VV` và `CHAN_DOAN_VAO`.
![Ảnh 1/4 — Lỗi 1A XML 4750: Đối soát 1-1 khách hàng vs Sau chỉnh R3](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-184/202612132024-debug-image-xml4750-1a-lydovv-khachhang-vs-saufix-r3-tolaptrinh-184.png)
![Ảnh 4/4 — Hồi quy đa tuyến BVĐK 5 loại hồ sơ & BANT đa chuyên khoa bất biến 100%](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-184/202612132024-debug-image-xml4750-hoiquy-5loaihoso-bvdk-r3-tolaptrinh-184.png)

## [v.3.26.1213.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612134-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612134-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612134-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin / OTH.Entity / OTH.Adapter / OTH.XForms] Bổ sung tùy chọn `current.coderun` (`hddt_allhisoption`, mặc định TẮT) chặn lập HĐĐT khi còn phiếu thu ngày cũ chưa lập HĐĐT trên màn hình `XFrmHisOption` (tab `Cấu hình đặc thù`), tách bạch độc lập Viện phí (`nhathuoc = 0`) và Nhà thuốc (`nhathuoc = 1`) kèm Ngày mốc bắt đầu kiểm soát, dùng giờ server PostgreSQL + Cache RAM và tự động reload/xóa cache ngay sau khi lưu cấu hình.
- 🐛: Đảm bảo tương thích ngược 100% JSON cấu hình cũ (mặc định TẮT), không chặn thay thế (`synchddt != 0`) và hủy hóa đơn (`DeleteInv`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1116
- 📗: Không thay đổi DDL (`0` DDL runtime); mở rộng JSON `current.coderun` (`code = 'hddt_allhisoption'`). Thực hiện theo mô tả [OPTION CHẶN LẬP HÓA ĐƠN ĐIỆN TỬ KHI CÒN PHIẾU THU NGÀY CŨ CHƯA LẬP HĐĐT](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-chan-lap-hddt-ngay-cu-1116.md)
- 📕: Quản trị viên cấu hình tại `Hóa đơn điện tử` → `Cấu hình tham số` (`XFrmHisOption`) → tab `Cấu hình đặc thù` → nhóm `Kiểm soát chặn lập HĐĐT khi còn phiếu thu ngày cũ chưa lập (Viện phí / Nhà thuốc)`:
  - Cấu hình `XFrmHisOption`: ![XFrmHisOption So sánh](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmhisoption-chanhddt-sosanh-24px.png)
  - Đối chiếu Viện phí: ![Viện phí So sánh song song](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-vienphi-sosanh-songsong-24px.png)
  - Đối chiếu Nhà thuốc: ![Nhà thuốc So sánh song song](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/2026-12-13/issue-1116-24px/202612131517-debug-image-fees-xfrmsync-nhathuoc-sosanh-songsong-24px.png)

## [v.3.26.1213.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612133-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DataHelper, Statistics.HealthInsurance, Admin.DataAccess, HosAdmin] Đối soát hồ sơ XML130/3176 sau khi EMR đổ/hủy phiếu PTTT trên `Admin` (`XFrmBKXuatXML4750` → *Kiểm tra thiếu hồ sơ, sai chi phí so với 4210* → `FrmQD4210` → `FrmCheck4210_130`: nhận diện hồ sơ `trangthai_doisoat = 1` ngay cả khi không lệch tiền, tô màu cam `Cần đối soát lại` + cột `Lý do đối soát`, lọc nhanh & nút cập nhật 1-click, tự reset `trangthai_doisoat = 0` và ghi nhật ký `DOISOAT_XML130_OK`) và bổ sung tab lọc `EMR - PTTT sau XML130 (EMR_PTTT)` cùng cột `Bảng DL`, `Hóa đơn / Mã LK` trên Form Nhật ký hệ thống (`FrmNKyHeThong`).
- 🐛: Khắc phục tình huống bỏ sót hồ sơ BHYT cần cập nhật lại thông tin PTTT trong XML130 khi tổng chi phí không chênh lệch.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1115
- 📗: Tương thích ngược hoàn toàn trên CSDL cũ chưa có cột `trangthai_doisoat`/`lydo_doisoat` trên `xml130.bang1` (0 DDL runtime); truy vấn tận dụng partial index `idx_xml130_bang1_doisoat`. Thực hiện theo mô tả [ĐỐI SOÁT HỒ SƠ XML130 SAU KHI EMR ĐỔ/HỦY PHIẾU PTTT TRÊN REPORTS & ADMIN VÀ NHẬT KÝ HỆ THỐNG (EMR_PTTT)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Mo-ta-yeucau-1115-doi-soat-xml130-sau-emr-do-pttt.md)
- 📕: Admin → Xuất XML4750 (`XFrmBKXuatXML4750`) → `Kiểm tra thiếu hồ sơ, sai chi phí so với 4210` → `FrmQD4210` → `FrmCheck4210_130`; Admin → Hệ thống → Nhật ký hệ thống (`FrmNKyHeThong`) → Tab `EMR - PTTT sau XML130 (EMR_PTTT)`.
![Admin so sánh trước và sau đối soát XML130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1115/202612131233-debug-image-admin-frmcheck4210_130-sosanh-truoc-sau.png)
![Admin trước đối soát XML130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1115/202612131231-066_debug-image-admin-frmcheck4210_130-truoc-doisoat.png)
![Admin sau đối soát XML130](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1115/202612131232-067_debug-image-admin-frmcheck4210_130-sau-doisoat.png)
![Admin Form Nhật ký hệ thống lọc module EMR_PTTT](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1115/202612131232-068_debug-image-admin-frmnkyhethong-emr-pttt.png)

## [v.3.26.1213.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612132-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật phân quyền Danh sách ê kíp PTTT (`dmekip`) trên màn hình `Admin → Công cụ hỗ trợ → Cấu hình tùy chọn quản trị` (`XFrmOptionAdmin`, `OTH.Entity`, `OTH.Adapter`, `OTH.XForms.v.1.0`).
- 🐛: Cho phép Quản trị viên bật/tắt tập trung chính sách khóa chỉnh sửa `dmekip` trong `current.coderun` (`EOptionAdmin`), 0 DDL runtime.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/180
- 📗: Không thay đổi cấu trúc CSDL (0 DDL runtime); lưu JSON cấu hình trong `current.coderun` (`EOptionAdmin`) và truy vấn quyền chỉ đọc trên `current.psndnhom`, `current.dmnhomnd`, `current.psquyennhom` với `COALESCE(b.admin, false) = true`.
- 📕: Cấu hình tại `Admin → Công cụ hỗ trợ → Cấu hình tùy chọn quản trị` → Tab `Phân quyền chức năng` (mặc định `0` giữ nguyên hành vi hiện tại). Tài liệu đặc tả DH-02: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/PTTT/Mo-ta-tolaptrinh-180-phanquyen-ekip-pttt-coderun.md
  ![So sánh trực quan 3 trạng thái phân quyền ê kíp PTTT trên xfrmEKip](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130842-07_collage_compare_3states.png)
  ![Giao diện cấu hình R3 — Bỏ text dài, chuyển sang SuperToolTip + ButtonEdit chọn Danh mục](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612130929-01_r3_admin_option_clean_tooltips.png)
  ![Nút [...] ô Danh sách tài khoản mở Danh mục nhân viên chọn nhiều bằng checkbox](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130929-02_r3_picker_danhmuc_nhanvien.png)
  ![R4 E2E — Đối chiếu CapDo = 2 theo tài khoản và theo nhóm người dùng trên xfrmEKip](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612130951-e2e_r4_03_cap2_user_vs_group_collage.png)
  ![Nút [...] ô Danh sách mã nhóm mở Danh mục nhóm người dùng tự tick sẵn [13, 15] và đồng bộ bỏ tick](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612130951-e2e_r4_01_group_picker_prechecked.png)
  ![Nút [...] ô Danh sách tài khoản mở Danh mục nhân viên tự tick sẵn [cmhuyen, hthnhien] và đồng bộ bỏ tick](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130951-e2e_r4_02_user_picker_prechecked.png)
  ![Kết quả chọn tự động điền vào 2 ô ButtonEdit ở Mức 2](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130929-04_r3_admin_option_capdo2_filled.png)
  ![Nhóm 1B — Không cấu hình mặc định 0: Tài khoản thường giữ nguyên nút và không hiện ghi chú đáy form](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130842-02_prescription_user_default_capdo0.png)
  ![Nhóm 2 — Quản trị bật cấu hình khóa 1 (Chỉ tài khoản Admin phân hệ) và lưu thành công](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130910-03_r2_admin_option_saved_capdo1.png)
  ![Nhóm 3A — Bật khóa 1: Tài khoản thường (nhóm admin IS NULL) bị khóa nút Thêm/Sửa/Xóa và hiện ghi chú đáy form](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612130842-04_prescription_user_locked_capdo1.png)
  ![Nhóm 4 — Tài khoản thường đang bị khóa vẫn bấm Chọn ê kíp trả thành công thành viên về Tình hình phẫu thuật](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612130842-05_prescription_user_chon_ekip_ok.png)
  ![Nhóm 3B — Bật khóa 1: Tài khoản Admin phân hệ vẫn bật nút Thêm/Sửa/Xóa và hiện thanh thông tin xanh nhẹ đáy form](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-tolaptrinh-180/202612130842-06_prescription_admin_allowed_capdo1.png)
  ![Nhóm 3C — Xác nhận tài khoản Admin phân hệ bấm Sửa ê kíp vào chế độ chỉnh sửa trực tiếp thành công](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-tolaptrinh-180/202612130842-06b_prescription_admin_editing_capdo1.png)

## [v.3.26.1213.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói bản cập nhật đồng bộ `DH.ChuKySo` và `XtraRPT` cho phân hệ Quản trị (`HospitalAdmin`), hỗ trợ khai báo và vận hành song song SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) cùng dịch vụ ký số đã gia cố `keepAlive` + cache JWT `id_token`.
- 🐛: Khắc phục luồng QT10 `XtraRPT` đọc động `loai` từ `current.dmcts`, chuyển `MessageBox.Show` sang `XMsgBox` trong `DH.ChuKySo`, và đồng bộ bản vá `TOLAPTRINH#177` chống `read ECONNRESET` trên dịch vụ ký số chung.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104) | [hdhiswork/TOLAPTRINH#177](https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/177) | [PR C# #575](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/575)
- 📗: Không thay đổi cấu trúc CSDL (0 DDL); cấu hình tham số dùng chung `cks.url = http://<server>:8440` và khai báo nhân viên tại `current.dmcts` (`loai = 0` hoặc `1`). Thực hiện theo mô tả [Tích hợp chữ ký số Viettel MySign & tối ưu dịch vụ ký số chung](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Chu-ky-so/Mo-ta-yeucau-1104-tich-hop-cks-viettel-mysign.md).
- 📕: Quản trị viên chọn loại chứng thư số ngay tại ComboBox `Loại` trên `FrmThongTinCTS`, cấu hình `cks.url = http://<server>:8440` dùng chung cho cả 2 nhà cung cấp.
![FullFlow HospitalAdmin cấu hình CTS Viettel MySign và SoftDream song song](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-hosadmin-frmmain-fullflow-viettel-mysign.png)

## [v.3.26.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ cấu hình và quản trị song song chứng thư số SoftDream (`loai = 0`) và Viettel MySign (`loai = 1`) trên màn hình `Thông Tin CTS` (`DH.ChuKySo.Forms.FrmThongTinCTS`) trong `HospitalAdmin`.
- 🐛: Đóng gói bản cập nhật `DH.ChuKySo` (hỗ trợ Viettel MySign `loai = 1`, timeout `120s`, định tuyến legacy `CallAPI.CTS`) và `XtraRPT` (timeout `120s`, gửi kích thước gốc `markerWidth`/`markerHeight` 1:1) cho phân hệ quản trị.
- ☑: [hdhiswork/YEUCAU#1104](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1104#issuecomment-60095 (hdhiswork/YEUCAU#1104)) | [PR C# #525](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/pulls/525) | [PR NodeJS #10](https://i.dh-his.com/code-dh-hospital/dh-javascript-sources/pulls/10)
- 📗: Không thay đổi cấu trúc CSDL; bảng `current.dmcts` sử dụng `COALESCE(loai, 0)` (`0 = SoftDream`, `1 = Viettel MySign`) và lọc `COALESCE(xoa, 0) = 0`.
- 📕: Quản trị viên chọn loại chứng thư số ngay tại ComboBox `Loại` trên `FrmThongTinCTS`, cấu hình `cks.url = http://192.168.50.111:8440` (dùng chung cho cả 2 nhà cung cấp).
  ![HospitalAdmin FullFlow cấu hình CTS Viettel MySign và SoftDream song song](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-hosadmin-frmmain-fullflow-viettel-mysign.png)
  ![Ký số Toa thuốc TT05 thật trên Prescription bằng Viettel MySign](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-prescription-frmratoa-in-toa-cks-viettel-1x1.jpg)
  ![Ký số Phiếu chỉ định CLS thật trên Prescription bằng Viettel MySign](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-prescription-frmcanlamsang-in-cls-cks-viettel-1x1.jpg)
  ![Ký số trực tiếp trên Web DH-EMR và xác thực Viettel-CA 1/1](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1104/debug-image-emrweb-hoso-kyso-viettel-live.png)

## [v.3.26.1212.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612124-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612124-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612124-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin, HosAdmin, OTH.XForms.v.1.0, OTH.Adapter] Tổng hợp sửa lỗi review #60047 & E2E #60048 cho Liên thông Bệnh truyền nhiễm (eCDS): lưới Tab 1 phản ánh ngay `LoiValidate` từ `payload_draft` sau *Lưu tạm HIS*, giữ `_isLoadingUi` tới hết `Shown` để không cảnh báo dirty giả khi mở xem rồi đóng, chuẩn hóa `XMsgBox.Warn` và link tài liệu GitHub.
- 🐛: Khắc phục lỗi lưới Tab 1 vẫn hiện lỗi SQL gốc sau khi lưu tạm bản nháp, lỗi hỏi lưu giả trên `XFrmEcdsCaseEditor` và thông báo chưa dùng `XMsgBox`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` và `current.uuid_state`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Quản trị hệ thống -> Công cụ hỗ trợ -> Liên thông Bệnh truyền nhiễm (eCDS).
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên HospitalAdmin](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-frmmain-menu-ecds.jpg)
![XFrmEcdsConfig - Tab 1: Môi trường & Tài khoản kết nối](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsconfig-tab1-moi-truong.jpg)
![XFrmEcdsManager - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsmanager-tab1-danh-sach-ca-benh.jpg)
![XFrmEcdsCaseEditor - Tab 1: Chọn bệnh & Trạng thái](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdscaseeditor-tab1-chon-benh.jpg)
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung 2 tùy chọn con thụt lề thuộc `XML07` trên `XFrmOptionBHXH` cho phép cấu hình gửi/không gửi XML7 riêng đối với BANT điều trị theo ngày và BANT điều trị theo đợt; tự làm mới cache `HisObj.ResetOptionBHXH()` ngay sau khi lưu để `XFrmBKXuatXML4750` áp dụng tức thì không cần khởi động lại.
- 🐛: Giữ nguyên 100% hành vi mặc định với cấu hình cũ và đảm bảo Bệnh án Nội trú vẫn sinh đầy đủ XML7 bình thường.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1107
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md)
- 📕: Cấu hình tại `XFrmOptionBHXH` (tab `API Gửi dữ liệu` → `Cấu hình xuất XML`) và kiểm chứng trực tiếp trên `XFrmBKXuatXML4750`.
![XFrmOptionBHXH — Chế độ Xem tương thích ngược JSON cũ (2 option con thụt lề mặc định True, khóa ReadOnly & mờ khi XML07 cha tắt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-bant-default-view-1107.png)
![XFrmOptionBHXH — Chế độ Sửa bật XML07 cha & tắt riêng 2 option con BANT theo ngày / theo đợt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-edit-bant-off-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ BANT không sinh XML7 (tab XML07 trống, các bảng XML còn lại bất biến 100%)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-bant-no-xml7-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ Bệnh án Nội trú vẫn sinh đầy đủ XML7 (CHI_TIEU_DU_LIEU_GIAY_RA_VIEN)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-noitru-has-xml7-1107.png)

## [v.3.26.1212.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612123-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612123-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612123-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung 2 tùy chọn con thụt lề thuộc `XML07` trên `XFrmOptionBHXH` cho phép cấu hình gửi/không gửi XML7 riêng đối với BANT điều trị theo ngày và BANT điều trị theo đợt; tự làm mới cache `HisObj.ResetOptionBHXH()` ngay sau khi lưu để `XFrmBKXuatXML4750` áp dụng tức thì không cần khởi động lại.
- 🐛: Giữ nguyên 100% hành vi mặc định với cấu hình cũ và đảm bảo Bệnh án Nội trú vẫn sinh đầy đủ XML7 bình thường.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1107
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-yeucau-1107-cau-hinh-xml07-bant.md)
- 📕: Cấu hình tại `XFrmOptionBHXH` (tab `API Gửi dữ liệu` → `Cấu hình xuất XML`) và kiểm chứng trực tiếp trên `XFrmBKXuatXML4750`.
![XFrmOptionBHXH — Chế độ Xem tương thích ngược JSON cũ (2 option con thụt lề mặc định True, khóa ReadOnly & mờ khi XML07 cha tắt)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-bant-default-view-1107.png)
![XFrmOptionBHXH — Chế độ Sửa bật XML07 cha & tắt riêng 2 option con BANT theo ngày / theo đợt](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmoptionbhxh-xml07-edit-bant-off-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ BANT không sinh XML7 (tab XML07 trống, các bảng XML còn lại bất biến 100%)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-bant-no-xml7-1107.png)
![XFrmBKXuatXML4750 — Hồ sơ Bệnh án Nội trú vẫn sinh đầy đủ XML7 (CHI_TIEU_DU_LIEU_GIAY_RA_VIEN)](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1107/202612121223-debug-image-hospitaladmin-xfrmbkxuatxml4750-noitru-has-xml7-1107.png)

## [v.3.26.1212.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612122-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Đợt 2 — Misa HĐĐT hỗn hợp DLL+Web (`OTH.Adapter`, `OTH.XForms`)] Phát hành đồng bộ `HospitalAdmin.exe` cùng chuỗi thư viện HĐĐT Misa hỗn hợp (lazy-init Misa DLL, tự làm mới `OptionHddtAllHisVersion` khi cấu hình `XFrmHisOption`, chuẩn hóa `XFrmHoaDonTong` & `XFrmSync`).
- 🐛: Đảm bảo màn hình quản trị cấu hình HĐĐT (`XFrmHisOption`) và đồng bộ hóa đơn trên `HospitalAdmin` luôn sử dụng phiên bản `OTH.Adapter`/`OTH.XForms` mới nhất và tự cập nhật cache tức thì sau khi lưu.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113 | https://i.dh-his.com/hdhiswork/YEUCAU/issues/1113#issuecomment-60054 (hdhiswork/YEUCAU#1113)
- 📗: Không thay đổi DDL/DML CSDL (0 DDL runtime). Tài liệu đặc tả DH-02: [Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/Mo-ta-fees-misa-hddt-hon-hop-dll-web-1113.md)
- 📕: Quản trị viên cấu hình chế độ Misa hỗn hợp DLL + Web (Viện phí / Nhà thuốc) tại `XFrmHisOption` có hiệu lực tức thì cho các form liên quan.
![XFrmHisOption — Tương thích ngược mặc định Theo cấu hình chung (Nhóm 2)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-tuong-thich-nguoc-misa-1113.png)
![XFrmHisOption — Cấu hình hỗn hợp VP=Misa DLL / NT=Misa Web MTT](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-cau-hinh-hon-hop-vp-dll-nt-web-1113.png)
![XFrmHisOption — Kiểm tra kết nối Misa Web thành công](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-kiem-tra-ket-noi-misaweb-1113.png)
![XFrmSync — Phát hành hóa đơn Viện phí qua Misa DLL (API v3)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-vp-misa-dll-1113.png)
![XFrmSync — Phát hành hóa đơn Nhà thuốc MTT qua Misa Web (meInvoice)](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmsync-phat-hanh-nt-misa-web-mtt-1113.png)
![XFrmHisOption — Nhóm 1 không dùng Misa ẩn hoàn toàn cụm cấu hình Misa](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-misc/debug-image-fees-xfrmhisoption-nhom1-khong-dung-misa-1113.png)

## [v.3.26.1212.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612121-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosAdmin, OTH.XForms.v.1.0, OTH.Adapter, OTH.Entity.v.1.0, OTH.Common] Bổ sung chức năng Cấu hình & Quản lý đồng bộ Giấy chứng sinh (Mẫu 01), Giấy báo tử về Kho dữ liệu ngành Y tế TP.HCM (KDL-YT-API-POST v1.0) dưới menu `Công cụ hỗ trợ` -> `Kho dữ liệu SYT TP.HCM`.
- 🐛: Không (tính năng mới).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1099
- 📗: Cấu hình lưu tại `current.coderun` (`EOptionSytHcmKdl`), trạng thái & lịch sử lưu tại `current.uuid_state` (tiền tố `syncsythcm`). Mô tả: [Mo-ta-yeucau-1099-lien-thong-gcs-gbt-kho-du-lieu-syt-hcm.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHO-DU-LIEU-SYT-HCM/Mo-ta-yeucau-1099-lien-thong-gcs-gbt-kho-du-lieu-syt-hcm.md).
- 📕: Quản trị hệ thống -> Công cụ hỗ trợ -> Kho dữ liệu SYT TP.HCM (Cấu hình & Kết nối + Quản lý & Đồng bộ GCS/GBT).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1099/debug-image-hospitaladmin-frmmain-menu-sythcm.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1099/debug-image-hospitaladmin-xfrmsythcmkdlconfig-live-tab1-ketnoi.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1099/debug-image-hospitaladmin-xfrmsythcmkdlmanager-live-tab3-gbt-datiepnhan.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1099/debug-image-hospitaladmin-xfrmsythcmkdlmanager-live-tab4-lichsuapi-http200.jpg)

## [v.3.26.1212.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612120-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosAdmin, OTH.XForms.v.1.0, OTH.Adapter] Tổng hợp sửa lỗi review #59692 & kiểm thử E2E #59889 cho phân hệ Liên thông Bệnh truyền nhiễm (eCDS): tách tài khoản kết nối độc lập Đào tạo/Chính thức, ngắt lô khi sai mật khẩu, phân quyền Admin trên `mnuEcdsConfig`, truyền đúng tài khoản HIS, hoàn thiện Tab 5 Sốt rét, nạp lịch sử Tab 3 on-demand và đồng bộ danh mục bất đồng bộ.
- 🐛: Khắc phục crash `InvalidCastException` (`smallint` `uuid_state.state`), lệch index `_cboLoaiDt`, bind `_lueXaQuanLy` sang `CatDonVi`, fallback `NgayRaVien` tử vong `ravien = 0`, `NULLIF` `dmdantoc.ma4750`, tối ưu `LookupPatientByKeyword` và xuất `.csv` UTF-8.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; tái sử dụng `current.coderun` và `current.uuid_state`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Quản trị hệ thống -> Công cụ hỗ trợ -> Liên thông Bệnh truyền nhiễm (eCDS).
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên HospitalAdmin](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-frmmain-menu-ecds.jpg)
![XFrmEcdsConfig - Tab 1: Môi trường & Tài khoản kết nối](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsconfig-tab1-moi-truong.jpg)
![XFrmEcdsManager - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsmanager-tab1-danh-sach-ca-benh.jpg)
![XFrmEcdsCaseEditor - Tab 1: Chọn bệnh & Trạng thái](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdscaseeditor-tab1-chon-benh.jpg)

## [v.3.26.1211.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612113-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612113-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612113-NasDHSolutions.json)</sup></sup></sub>
- ✨: [DH.ChuKySo | OTH.Adapter | OTH.XForms] Bổ sung retry có giới hạn (`1s`/`3s`, tối đa 3 lượt cho lỗi tạm thời, fail-fast lỗi CTS cố định) khi ký số XML BHXH, giải mã Base-64 1 lần có loại UTF-8 BOM, và hộp thoại `XMsgBox` chuẩn hệ thống (HTML màu xanh/đỏ, truncate tối đa 8 dòng, mặc định Đồng ý) cho phép chạy lại riêng hồ sơ lỗi khi xuất XML4750.
- 🐛: [DH.ChuKySo | OTH.Adapter | OTH.XForms] Sửa lỗi Base-64 khi xuất XML4750 chỉ hồ sơ (do `_KySoXmlBHXH` trả chuỗi `"error: ..."` đưa thẳng vào `.fromBase64()`), sửa `client.Timeout = -12000` thành `30000ms`, chống phình log `CHUKYSO_LOG.txt`, tách riêng nhánh `Xuất XML theo cấu hình - Chỉ hồ sơ (không check-in)` bỏ gọi dư `exportQD130CheckIn()`, và ghi đầy đủ `StackTrace` vào log lỗi.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1133 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/547
- 📗: Không thay đổi DDL/DML CSDL (Zero-DDL). Thực hiện theo mô tả [SỬA LỖI BASE-64 KHI XUẤT XML4750 CHỈ HỒ SƠ, BỎ GỌI DƯ CHECK-IN, BỔ SUNG RETRY KÝ SỐ VÀ HỘP THOẠI XMSGBOX CHẠY LẠI HỒ SƠ LỖI](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH/Mo-ta-loi-1133-xml4750-kyso-retry-va-chay-lai-ho-so-loi.md)
- 📕: Cập nhật đồng bộ các DLL phụ thuộc theo thứ tự DAG (`DH.ChuKySo.dll` → `OTH.Adapter.dll` → `OTH.XForms.dll`) cho `HospitalAdmin.exe`. Chức năng `Kiểm tra xuất XML4750` → `Xuất XML theo cấu hình - Chỉ hồ sơ (không check-in)` giảm 50% request ký số và hỗ trợ chạy lại riêng các hồ sơ lỗi ngay trên `XMsgBox.Ques`.
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1133/202612111544-127_loi1133_anh1_kyso_that_thanh_cong.png)
![](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1133/202612111547-129_loi1133_anh3_xmsgbox_retry_2_of_5_loi.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1133/202612111547-130_loi1133_anh4_chay_lai_2_ho_so_loi_thanh_cong.png)

## [v.3.26.1211.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612112-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosAdmin, OTH.XForms.v.1.0, OTH.Adapter, OTH.Entity.v.1.0] Triển khai chức năng Liên thông dữ liệu Bệnh truyền nhiễm lên hệ thống eCDS (QĐ 4039/QĐ-BYT, API `/api/fast/v1`): bổ sung menu `mnuECDS` (*Liên thông Bệnh truyền nhiễm (eCDS)*) dưới mục *Công cụ hỗ trợ* gồm **Cấu hình & Kết nối Cổng eCDS** (`XFrmEcdsConfig`) và **Liên thông Bệnh truyền nhiễm (eCDS)** (`XFrmEcdsManager`), cùng form chi tiết ca bệnh `XFrmEcdsCaseEditor`.
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/863
- 📗: Không tạo bảng mới; lưu cấu hình `EOptionECDS` tại `current.coderun`, trạng thái đồng bộ tại `current.uuid_state` (`syncecds_*`) và cache danh mục nén cục bộ tại `%ProgramData%\binOTH\ecds_cache\{env}\*.json.gz`. Mô tả: [Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md](../../Mo-ta-he-thong/BAOCAO/Mo-ta-yeucau-863-lien-thong-benh-truyen-nhiem-ecds.md).
- 📕: Quản trị hệ thống -> Công cụ hỗ trợ -> Liên thông Bệnh truyền nhiễm (eCDS) -> Cấu hình môi trường Đào tạo/Chính thức và Liên thông ca bệnh.
![Menu Liên thông Bệnh truyền nhiễm (eCDS) trên HospitalAdmin](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-frmmain-menu-ecds.jpg)
![XFrmEcdsConfig - Tab 1: Môi trường & Tài khoản kết nối](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsconfig-tab1-moi-truong.jpg)
![XFrmEcdsConfig - Tab 2: Cấu hình Endpoints (/api/fast/v1)](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsconfig-tab2-endpoints.jpg)
![XFrmEcdsManager - Tab 1: Danh sách ca bệnh & Gửi eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsmanager-tab1-danh-sach-ca-benh.jpg)
![XFrmEcdsManager - Tab 2: Đồng bộ Danh mục eCDS](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsmanager-tab2-dong-bo-danh-muc.jpg)
![XFrmEcdsManager - Tab 3: Lịch sử gửi & Nhật ký JSON](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdsmanager-tab3-lich-su-json.jpg)
![XFrmEcdsCaseEditor - Tab 1: Chọn bệnh & Trạng thái](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdscaseeditor-tab1-chon-benh.jpg)
![XFrmEcdsCaseEditor - Tab 2: Thông tin hành chính](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdscaseeditor-tab2-hanh-chinh.jpg)
![XFrmEcdsCaseEditor - Tab 3: Chẩn đoán & Xét nghiệm](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdscaseeditor-tab3-chan-doan-xet-nghiem.jpg)
![XFrmEcdsCaseEditor - Tab 4: Thông tin ghi nhận & Cơ sở ĐT](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-863/debug-image-hospitaladmin-xfrmecdscaseeditor-tab4-ghi-nhan-csdt.jpg)

## [v.3.26.1211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thay thế hoàn toàn cơ chế cập nhật `Roo.Exe` (`Resources/Roo.Exe.dll.zip`) bằng Thin Shim `DhHotfixBootstrapShim` bàn giao sang `Tools/DH.Hotfix.exe` đơn tệp (`v2.26.1211.2`, `427,008 B`, `0` DLL rời, tách 2 chế độ: có `args` chạy ngầm cho app điều khiển; `0 args` mở UI Cứu hộ tự quét 5 tầng + đóng tiến trình kẹt + gom 1 lần UAC); tổng hợp tích hợp kiến trúc **Gitea Public Package (`dh-assets/dh-hotfix-package`) → `FrmHotfixAdmin` (Admin-only) → `{db}_app` (`public.module` `DH_HOTFIX`) → Máy trạm tự cập nhật ngầm** cùng dịch vụ kiểm tra nền 5 phút + Toast không cướp focus từ `HosAdmin` và gỡ sạch `Roo.Exe` khỏi `OTH.XControl`.
- 🐛: Cô lập `RunBusinessApp()` bằng `[MethodImpl(MethodImplOptions.NoInlining)]` khỏi `Main()` giúp `HospitalAdmin.exe` tự cứu khi bị xóa/hỏng chính tệp `HosAdmin.dll`; kiểm `Mutex.TryOpenExisting` thuần BCL trước khi gọi `DH.Hotfix.exe` để đưa cửa sổ cũ lên trước tức thì (`~74 ms`, `0` spawn Hotfix, chống swap DLL dưới tiến trình sống); ghi log lỗi khởi động vào `%TEMP%\DH.Hotfix\logs\`.
- ☑: [hdhiswork/YEUCAU#845](https://i.dh-his.com/hdhiswork/YEUCAU/issues/845) | [Báo cáo B1 #529](https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/529) | [DH.HotfixUnifiedLab PR #2](https://i.dh-his.com/code-dh-hospital/DH.HotfixUnifiedLab/pulls/2) | [Release v2.26.1211.2](https://i.dh-his.com/dh-assets/dh-hotfix-package/releases/tag/v2.26.1211.2) | [Tài liệu DH-02](https://github.com/code-dh-hospital/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-yeucau-845-tich-hop-dh-hotfix-phan-he-admin.md)
- 📗: Không cần Central Hotfix DB, không `dblink`, không schema `hotfix.*`, không file XML mới ở trạm; máy trạm chỉ đọc `HospitalAdmin.exe.xml` sẵn có → `EOptionAdmin` / `{db}_app` (`public.module` & `public.pgactive`) với Fast Fingerprint `< 700 ms`.
- 📕: Bảo toàn 100% cấu hình khởi động chuẩn (`en-US` + `dd/MM/yyyy`, `LegacyV2Runtime` cho Crystal Reports v13, ngôn ngữ DevExpress tiếng Việt) và vượt 100% 8/8 ca E2E (`CA-01` → `CA-04c` + `E2E-RESCUE-01` UI cứu hộ 0 args + `E2E-RESCUE-02` `--scan-all --auto`) + live `his-bridge`.
  ![rescue_ui_before_apply.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/202612110449-rescue_ui_before_apply.png)
  ![rescue_ui_after_apply_pass.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/202612110449-rescue_ui_after_apply_pass.png)
  ![ca1_gitea_push_to_local_db_proof.png](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/202612110449-ca1_gitea_push_to_local_db_proof.png)

## [v.3.26.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật liên thông Dược Quốc Gia v1.1 (vượt chặn F5 WAF bằng Adaptive Split `50 -> 25 -> 5 -> 1`, nút `[Đã có tồn đầu (Bỏ qua)]`, UX Tab 3 & xem JSON Request on-demand Tab 4).
- 🐛: Khắc phục lỗi tải DM Thuốc QG trang 13/1091 (`<`), nuốt `message` tồn đầu, chặn `kiemkho` rác `tontt = 0`, tinh gọn JSON TOAST và tối ưu truy vấn PostgreSQL.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/175
- 📗: Không thay đổi DDL (0 DDL runtime); `current.uuid_state.json` giảm -92.2% dung lượng TOAST trên dòng mẫu.
- 📕: Thực hiện theo mô tả [Liên thông Dược Quốc Gia v1.1](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-956-lien-thong-duoc-quoc-gia-v2.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110242-006_debug-image-hospitaladmin-xfrmdqgv2manager-tab3-vuot-trang13-waf.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110243-007_debug-image-hospitaladmin-xfrmdqgv2manager-tab2-tondau-kiemkho.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110243-008_debug-image-hospitaladmin-xfrmdqgv2manager-tab4-log-gon-toast.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-175/202612110244-009_debug-image-hospitalmedicine-xfrmdqgv2manager-tab3-ux-moi.png)

## [v.3.26.1209.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612093-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612093-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612093-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Chuẩn hóa kết xuất `MA_NGHE_NGHIEP` và `MA_DAN_TOC` theo Quyết định 3412/QĐ-BYT cho hồ sơ liên thông SKSS/BMTE Bộ Y tế.
- 🐛: [OTH.Adapter] Khắc phục lỗi Cổng SKSS/BMTE trả về `["MA_NGHE_NGHIEP không hợp lệ"]` do lấy mã nội bộ `manghe`/`madt`. Chuyển sang ánh xạ `current.dmnghe.ma4750` (trẻ em `< 6` tuổi để trống `""`, fallback `"00000"`) và `current.dmdantoc.ma4750` (trống hoặc `"56"` fallback sang `"99"`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/967#issuecomment-57750 (hdhiswork/YEUCAU#967)
- 📗: Truy vấn `LEFT JOIN current.dmnghe` và `LEFT JOIN current.dmdantoc` lấy cột `ma4750`.
- 📕: Quản trị viên tại màn hình `Quản lý gửi hồ sơ SKSS/BMTE` bấm `[Xem XML (F3)]` hoặc `[Gửi cổng SKSS BYT (F9)]` sẽ gửi đúng mã nghề nghiệp/dân tộc chuẩn 4750.
![Xem XML chuẩn ma4750 trên HospitalAdmin](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-967/debug-image-hosadmin-xfrmquanlyhososkss-xml-ma4750-thucte.jpg)

## [v.3.26.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612092-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [HosReg.Plus] Đồng bộ `HosReg.Plus.dll` (`v.1.26.1209.1`) cho chức năng **Hiệu chỉnh thông tin bệnh nhân ngoại trú** (`FrmHieuChinhBN` gọi từ `HosAdmin.Classes.ShowForm` trên `HospitalAdmin.exe`): sửa lỗi ghi nhận sai `tuyenxml = 1` và `muc_huong_188 = 50` khi bệnh nhân BHYT có giấy chuyển tuyến hợp lệ theo Nghị định 188/2025/NĐ-CP; đồng bộ 2 chiều UI `grpTuyen`/`optCungTuyen` khi thêm hoặc xóa giấy chuyển tuyến và bổ sung cập nhật `muc_huong_188` cho BANT/OPC.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1129
- 📕: Trên `HospitalAdmin.exe`, khi mở **Hiệu chỉnh thông tin ngoại trú** để bổ sung hoặc xóa giấy chuyển tuyến cho bệnh nhân thuộc diện NĐ 188/2025, hệ thống tự đồng bộ đúng `tuyenxml` và `muc_huong_188` (`0` khi có giấy chuyển hợp lệ, `50` khi trái tuyến không giấy chuyển).
  - ![Hiệu chỉnh có giấy chuyển 50% → 0%](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090917-LOI1129_05_TC4a_Prescription_HieuChinh_0pct_overlay.png)
  - ![Hiệu chỉnh xóa giấy chuyển 0% → 50%](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1129/202612090917-LOI1129_06_TC4b_Prescription_HieuChinh_50pct_overlay.png)

## [v.3.26.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612091-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Common, OTH.Entity.v.1.0, OTH.Adapter, OTH.XForms.v.1.0, HosAdmin] Phát hành phân hệ Quản trị `HospitalAdmin.exe` bổ sung chức năng Liên thông dữ liệu dược phẩm với Hệ thống Cơ sở dữ liệu về Dược Quốc Gia (19 API theo QĐ `232/QĐ-TTYQG`): menu `Công cụ hỗ trợ -> Liên thông CSDL về Dược` gồm 02 chức năng `Cấu hình & Kết nối Cổng Dược` (`XFrmDqgV2Config` — 4 Tab cấu hình kết nối, kho áp dụng, chính sách dữ liệu biên Việt hóa 100%, 19 Endpoints sắp xếp `1..19`) và `Quản lý & Đồng bộ dữ liệu` (`XFrmDqgV2Manager` — 4 Tab xem tổng thể tất cả các kho theo kỳ kế toán `thangkt/namkt`, tải danh mục Thuốc QG song song 6 luồng có checkpoint, hộp thoại tìm/chọn nhanh mã thuốc QG & ĐVT Cổng, đồng bộ 1 chạm `Tồn đầu -> Nhập -> Xuất -> Kiểm kê`).
- 🐛: [OTH.Adapter, OTH.XForms.v.1.0] Khắc phục lỗi `HTTP 500` Sandbox & F5 BigIP WAF TLS reset trên Production `api.csdlduoc.com.vn/v2`, lỗi timeout khi tải `/master/drugs`, xung đột alias `khocp` trong `GROUP BY` PostgreSQL, khớp chuẩn chữ ký `current.insert_uuid_state(text, text, integer, jsonb, text, integer)`, thoát ký tự `&` mnemonic và bỏ hộp thoại tổng kết tràn màn hình sau khi đồng bộ 1 chạm hoàn tất 100%.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/956 | https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/483
- 📗: Tái sử dụng duy nhất bảng `current.uuid_state (uuid, state, json)` và hàm `current.insert_uuid_state('syncdqg', ...)`, cột `current.dmthuoc.mathuoc_duocquocgia`, bảng kỳ kế toán `current.thangkt` và khóa `EOptionDQGV2` trong `current.coderun`. Thực hiện theo mô tả [LIÊN THÔNG DỮ LIỆU DƯỢC PHẨM VỚI HỆ THỐNG CƠ SỞ DỮ LIỆU VỀ DƯỢC QUỐC GIA (API V1.1 - QĐ 232/QĐ-TTYQG)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHOADUOC-NHATHUOC/Mo-ta-yeucau-956-lien-thong-duoc-quoc-gia-v2.md)
- 📕: Quản trị viên vào `HospitalAdmin.exe` -> *Công cụ hỗ trợ* -> *Liên thông CSDL về Dược* -> *Cấu hình & Kết nối Cổng Dược* để thiết lập tài khoản MST, bật kho áp dụng và chính sách dữ liệu biên; mở *Quản lý & Đồng bộ dữ liệu* để đối soát danh mục Thuốc/ĐVT và giám sát/đồng bộ chứng từ tổng thể các kho theo kỳ kế toán.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-frmmain-menu-lienthongduoc.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2config-tab1-ketnoi-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2config-tab2-khoapdung-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2config-tab3-chinhsach-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2config-tab4-endpoints-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2manager-tab1-tongquan-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2manager-tab2-chungtu-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2manager-tab3-danhmuc-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2manager-tab4-lichsuapi-thucte.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-956/debug-image-hospitaladmin-xfrmdqgv2manager-popup-chonthuocqg.png)

## [v.3.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung checkbox `Cổng SYT Cần Thơ (2062): [ ] Sử dụng` và tab `Cấu hình SYT Cần Thơ (2062)` trên form `Cấu hình gửi tự động` (`XFrmOptionBHXH`, menu *DM dùng chung, cổng BHXH, BYT -> Cổng giám định BHXH -> Cấu hình gửi tự động*) phục vụ liên thông dữ liệu KSK QĐ 2062 về Cổng SYT TP. Cần Thơ (CV 9808/SYT-TC & QĐ 1977/QĐ-SYT).
- 🐛: Không (tính năng mới, mặc định tắt `SytCanTho2062_SuDung = false`, tương thích ngược 100%).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1090
- 📗: [Tổng hợp DLL liên quan] `OTH.Entity` (`EOptionTT25.SytCanTho2062_*`), `OTH.XForms.v.1.0` (`XFrmOptionBHXH`). Lưu JSON tại `current.coderun` mã `EOptionTT25KSK` (không thay đổi DDL/DML CSDL). Thực hiện theo mô tả [Bổ sung cấu hình Admin và gửi hồ sơ KSK QĐ 2062 về Cổng SYT TP. Cần Thơ](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONGTU_25/Mo-ta-gui-ho-so-ksk-2062-ve-cong-syt-can-tho.md)
- 📕: Quản trị viên mở `HospitalAdmin` -> *DM dùng chung, cổng BHXH, BYT* -> *Cổng giám định BHXH* -> *Cấu hình gửi tự động* -> tích chọn `Cổng SYT Cần Thơ (2062)` và nhập thông số tại tab *Cấu hình SYT Cần Thơ (2062)* -> bấm **Lưu**.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1090/debug-image-hosadmin-xfrmoptionbhxh-cauhinh-syt-cantho-2062.png)

## [v.3.26.1208.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612081-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp bản vá QĐ 3556 / XML 130-4750 GO] Đồng bộ trọn bộ 6 DLL (`OTH.Entity`, `OTH.Adapter v1.26.1208.1`, `HosReg.Code`, `HosReg.Plus`, `Statistics.HealthInsurance`, `HosFees.BusinessLogic`) + dọn SQL hồi quy `Mo-ta-he-thong`: giữ overload 3 tham số `REG-1`, sửa `MucHuongTheDong3556` (`REG-2`), bump version `1.26.1208.1` (`P0-3/REG-3`), tách trần 6 TLCS 2 thẻ BHYT (`REG-4`), đồng bộ `IsUse3556` tại 6 điểm (`REG-6`), `XML12 MA_BHXH` & `Year > 1900`, phân bổ tỷ lệ 6 TLCS trên Bảng kê 6556 (`C2`/`H6`), đồng bộ `FrmQD130`/`FrmQD3176` (`C3/P1-4`) và `NULLIF(nt.tongtienbn_luyke, 0)` (`P1-1`).
- 🐛: Đóng toàn bộ lỗi NO-GO / P0 / P1 của đợt QA Round 3 trên cả 2 CSDL thực địa (Ô Môn & YDHDT); xác nhận tương thích ngược 100% khi `V_APDUNG_QD3556 = NotUse`.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Dọn block `ALTER TABLE current.dmthuoc` hồi quy (`P1-5 / REG-5`), giữ duy nhất `public.dh_alter_varchar`. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Kiểm thử hợp nhất 6/6 DLL trên `HospitalAdmin`, `HospitalRegister`, `HospitalPrinter (FrmInPhieuKCB 6556)`, `Fees`, `Reports` đều PASS 100%; cần build theo đúng thứ tự DAG và rebuild đủ 8/8 EXE.
  - ![Hồi quy tương thích ngược NotUse](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-167/202612081234-094_s6_combined_omon_notuse_compat.png)
  - ![Hồi quy hợp nhất 6 DLL Ô Môn 3556](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-167/202612081237-096_s6_combined_omon_3556_pass.png)
  - ![Hồi quy hợp nhất 6 DLL YDHDT 3556](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-167/202612081235-095_s6_combined_ydhdt_3556_pass.png)

## [v.3.26.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành `HospitalAdmin.exe` đồng bộ bộ thư viện QĐ 3556/4750 (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`, `OTH.XForms`), hỗ trợ `XFrmBKXuatXML4750` phân biệt `Xem XML4750` vs `Xem XML3176/3556`, xuất `NHOM_MAU` sau `GIOI_TINH`, xuất đủ `XML04` CĐHA, `XML12` ngày 8 ký tự, giữ `NGAY_VAO` chuẩn CheckIn/XML01 và hiển thị hồ sơ Không BHYT (`HS08_NT`).
- 🐛: Khắc phục các lỗi hiển thị/xuất XML4750 & XML3556 trên `HospitalAdmin -> Xuất XML 4750` (`#57590`, `#57616`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57590 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới tại module EXE. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalAdmin.exe -> Xuất XML 4750 (XFrmBKXuatXML4750)`: kiểm thử đạt 11 ảnh minh chứng thực tế (`HS08_NT`, `HS01`, `HS06A`).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs08nt-tatca-ds.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs08nt-khongbhyt-ds.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs08nt-khongbhyt-xml01.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs01-ds.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs01-xem4750-xml12rong.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs01-xem3556-xml12.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs01-xem3556-xml01-nhommau8.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs01-xem3556-xml04-2dong.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs06a-ds.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs06a-checkin-ngayvao.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-hs06a-xml01-ngayvao.jpg)

## [v.3.26.1207.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Build và phát hành đồng bộ `HospitalAdmin.exe` với bộ thư viện QĐ 3556 mới (`OTH.Entity`, `DH.PublicCLS`, `OTH.Adapter`).
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Không thay đổi cấu trúc CSDL. Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: `HospitalAdmin.exe` đồng bộ phiên bản DLL QĐ 3556 mới nhất (xuất XML 4750/3556, cấu hình QĐ 3556, SKSS/BMTE).

## [v.3.26.1207.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ `HospitalAdmin.exe` cùng các bản vá QĐ 3556/4750 (`OTH.Entity`, `OTH.Adapter`, `DH.PublicCLS`): hỗ trợ `XML12.MA_LK`, `V_QD3556_DIEN_BIEN_LS` cho `XML5`, và kiểm tra `xml130.bang1.t_vtyt` tại `XmlSchemaGuard3556`.
- 🐛: Khắc phục lỗi đổ nhầm `MA_DINH_CHI_THAI = "1"` trong XML7/XML11 cho hồ sơ không phải phá thai, thứ tự ưu tiên `XML4750_GIAY_CHUYEN_TUYEN` và mặc định `XML4750_PP_DIEU_TRI` ngoại trú (`"Nội khoa"`).
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167#issuecomment-57096 (hdhiswork/TOLAPTRINH#167)
- 📗: Không phát sinh bảng/cột mới (`XmlSchemaGuard3556` bổ sung kiểm tra `t_vtyt`). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Admin -> Giám định / Xuất XML 4750-3556 sử dụng đồng bộ DLL mới nhất.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-nutdongxml3556.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-xml01-tbncctlk.jpg)

## [v.3.26.1204.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612043-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612043-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612043-NasDHSolutions.json)</sup></sup></sub>
- ✨: QĐ 3556/QĐ-BYT (Phát hành đồng bộ `HospitalAdmin.exe`): cập nhật cấu hình áp dụng QĐ 3556/QĐ-BYT (`XFrmOptionBHXH` — kiểm tra cấu trúc CSDL `XmlSchemaGuard3556`, chọn ngày mốc hồ sơ), hiển thị động nút `Xem XML3556` / `Xem XML3176` theo từng dòng hồ sơ trên lưới Xuất XML 4750 (`XFrmBKXuatXML4750`) và bổ sung menu **Danh mục thuật ngữ lâm sàng (QĐ 3556)** (`XFrmDmThuatNguLS` — tìm kiếm, nhập Excel mẫu 33.328+ dòng) trong phân hệ Quản trị.
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/167
- 📗: Chạy script cập nhật cấu trúc CSDL QĐ 3556 trong mô tả trước khi bật QĐ 3556 (phần mềm tự kiểm tra cột thiếu và không cho bật nếu chưa chạy script). Mô tả: [Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3556/Mo-ta-thuc-hien-QD3556-sua-doi-XML130-4750.md)
- 📕: Quản trị Hệ thống (`HospitalAdmin`) -> Cấu hình BHXH (`tab XML4750` -> nhóm "Áp dụng QĐ 3556/QĐ-BYT"), Xuất XML 4750 và Cổng giám định BHXH -> Danh mục thuật ngữ lâm sàng (QĐ 3556).
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-admin-giamdinh-qd3556-ketqua.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-admin-giamdinh-qd3556-xml1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-admin-xfrmoptionbhxh-qd3556-cauhinh.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-nutdongxml3556.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-xml01-tbncctlk.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmbkxuatxml4750-xml07-ngayvaonoitru.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmdmthuatnguls-danhmuc33328dong.jpg)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-167/debug-image-hospitaladmin-xfrmoptionbhxh-cauhinhqd3556.jpg)

## [v.3.26.1204.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612042-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL liên quan] Cập nhật `DH.XML4750` cải tiến toàn diện chức năng **Mẫu 09/BH - Bảng kê chi tiết điều chỉnh (Thông tư 12/2026)** cả 2 giai đoạn cho phân hệ Quản trị (`HospitalAdmin`, đồng thời `Reports` tự động kế thừa qua `DH.XML4750.dll`): lọc hồ sơ theo kỳ quyết toán (`FrmChonHoSoBang1`), xuất file mẫu Excel `09/BH` chuẩn 20 cột, `+ Nhập nhanh Mã LK`, lookup dây chuyền `[...]` (`F2`), CRUD `xml130.dm_09_lydodieuchinh`, và màn hình sửa trực quan đa tab `XML1..XML15` + **Auto-Diff** (`FrmLapDieuChinh09TuXML`) nạp từ DB hoặc file XML 3176 (thuần / ký số Base64 / nhiều hồ sơ), xem trước `<HOSO_DIEUCHINH_GD>` (`utf-8`) và gửi hàng loạt nhiều `MA_LK`.
- 🐛: Khắc phục tải chậm ~690k dòng khi chọn hồ sơ (`xml130.bang1`, `LIMIT (limit + 1)` bỏ `SELECT COUNT(*)`, còn 23 ms/kỳ), tải file mẫu Excel sai cột, import Excel (hỗ trợ nhiều sheet/bỏ sheet ẩn, tiêu đề gộp 2 tầng, `Xét nghiệm máu` → `XML3`, ngày `dd-MM-yyyy`/OADate/chặn `"25,000"`, `XML1_ID` trống), lỗi `FormatXml` `utf-16`/XXE, lỗi ký số Base64 BOM/dương tính giả `"ERROR"`, chỉ đánh dấu `ngay_kyso` đúng `id` đã gửi (tách `try/catch` DB sau `200 OK`), `Update()` lưu đủ cột BN/`ma_lk`/`ngay_thuchien`, `Upsert` bảo vệ dòng đã ký & cùng batch, xử lý UTF-8 BOM/khoảng trắng/`CDATA`, cache GDI `Font` & cảnh báo thay đổi chưa lưu. Đã kiểm thử E2E & regression **22/22 PASS** (`FullFlow` MDI **EXIT=0**).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1084
- 📗: Tài liệu đặc tả DH-02 & script SQL index tối ưu `idx_bang1_nam_thang_qt`: [Mo-ta-yeucau-1084-cai-tien-mau-09bh-tt12.md](../../Mo-ta-he-thong/XML130/Thong-tu-12-BTC/Mo-ta-yeucau-1084-cai-tien-mau-09bh-tt12.md).
- 📕: Người dùng mở `HospitalAdmin` (hoặc `Reports`) → *Thông tư 12* → *Mẫu 09/BH - Bảng kê chi tiết điều chỉnh*: bấm `Lập ĐC từ XML / DB` / `Import XML 3176` để sửa trực quan và tự sinh dòng `09/BH`, hoặc `Thêm → Từ dữ liệu / Từ Excel` (đã hỗ trợ file mẫu chuẩn & mẫu `"Lỗi Tự động phần 1"`).
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1084/debug-image-admin-frmmain-fullflow.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1084/debug-image-admin-frmlapdieuchinh09tuxml-diff.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1084/debug-image-admin-frmlapdieuchinh09tuxml-preview.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1084/debug-image-admin-frmlapdieuchinh09tuxml-ketquagui.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1084/debug-image-admin-frmchitietdieuchinh-signed.png)

## [v.3.26.1204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612041-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL: OTH.Entity, OTH.XForms.v.1.0, OTH.Adapter] Bổ sung nhóm cấu hình 5 tùy chọn chi tiết chế độ gửi PACS sau khi thu viện phí (`ModernFramework + AfterPayment`) trên màn hình Cấu hình PACS (`XFrmOptionPACS`): bật/tắt áp dụng cho Nội trú, BANT theo đợt, chế độ xử lý BHYT cùng chi trả, BHYT chênh lệch (`bhytthuchenhlech = 2`), và dịch vụ thu phí khi `thu1lan = 0`; đồng thời cập nhật `OTH.Adapter` truyền connection string `CmdPgSQL.conn` khi dispatch QR.
- 🐛: Đóng gói lại `HospitalAdmin.exe` với DLL `OTH.Entity`, `OTH.XForms.v.1.0`, `OTH.Adapter` mới nhất (YEUCAU #1081).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1081
- 📗: Không thay đổi schema CSDL; 5 option mới lưu JSON trong `current.coderun` (`code = 'EOptionPACS'`). Mô tả: [Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-yeucau-1081-pacs-gui-sau-thu-vien-phi.md)
- 📕: Quản trị viên mở `HospitalAdmin` -> Cấu hình PACS (`XFrmOptionPACS`), chọn `ModernFramework` và `AfterPayment` để bật/tắt 5 tùy chọn chi tiết theo quy trình bệnh viện.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-hospitaladmin-xfrmoptionpacs-onsaveorder-disabled.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-hospitaladmin-xfrmoptionpacs-afterpayment-defaults.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-image-hospitaladmin-xfrmoptionpacs-afterpayment-enabled.png)
🎬 **Video kiểm thử E2E trên phân hệ thật (9/9 trường hợp · 02:00 · 1600×900 HD):** [debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1081/debug-video-yeucau-1081-pacs-afterpayment-e2e-live.mp4)

## [v.3.26.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói phát hành lại `HospitalAdmin.exe` đồng bộ đầy đủ với `OTH.XForms.v.1.0.dll` (`1.26.1203.0`) và `OTH.Entity.dll` (`1.26.1203.0`) đã cập nhật trên `dhlibraries`, hiển thị đầy đủ Tab `3. Mapping Nhóm Máy (dmloaicls)` (`gridModalityMap`, `chkShowAllLoaiCls`, `[Khôi phục mặc định PACS]`) trong `XFrmOptionPACS`.
- 🐛: Khắc phục tình trạng gói `HospitalAdmin.exe` trước đó đóng gói trước thời điểm `OTH.XForms.v.1.0.dll v.1.26.1203.0` xuất bản lên `dhlibraries` khiến chưa hiện Tab thứ 3 Mapping nhóm máy trên giao diện Admin.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Nạp danh mục từ `current.dmloaicls`, lọc mặc định `kho IN ('HA','CN')` và lưu bảng `ModalityGroupMap` vào JSON `current.coderun` (`code = 'EOptionPACS'`). Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Quản trị viên mở *Tiện ích -> Cấu hình kết nối Hệ thống PACS -> Tab 3. Mapping Nhóm Máy (dmloaicls)* -> bấm `[Chỉnh]` để điều chỉnh nhóm máy PACS cho từng loại CLS và `[Lưu]`.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-mapping-dmloaicls.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/202612031353-141_debug-image-hospitaladmin-xfrmoptionpacs-live-tab3-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/202612031353-142_debug-image-hospitaladmin-xfrmoptionpacs-live-edited.png)

## [v.3.26.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ giao diện cấu hình PACS (`XFrmOptionPACS` thuộc `OTH.XForms.v.1.0` & `EOptionPACS` thuộc `OTH.Entity`), bổ sung Tab `3. Mapping Nhóm Máy (dmloaicls)` với giá trị mặc định chuẩn Vietrad/PACS (`XQ/XQKTS -> DR`, `CCT -> CT`, `MRI -> MR`, `SA -> US`, `NS1/NS2 -> ED`, `DT/DN/CN/... -> TDCN`), chức năng lọc theo `kho IN ('HA','CN')`, checkbox hiển thị tất cả `dmloaicls`, nút `[Khôi phục mặc định PACS]` và validate JSON `CustomHeaders`.
- 🐛: Đảm bảo khi Admin lưu `XFrmOptionPACS`, các cấu hình ẩn (`TamPhuc`, `Vnhi`, `Savina`, `Eco`) và bảng `ModalityGroupMap` được bảo toàn nguyên vẹn trong `current.coderun`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Nạp từ `current.dmloaicls` và lưu cấu hình JSON `EOptionPACS` trong `current.coderun` (`code = 'EOptionPACS'`). Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Người dùng Quản trị vào `HospitalAdmin` -> *Tiện ích* -> *Cấu hình kết nối Hệ thống PACS* -> Tab *3. Mapping Nhóm Máy (dmloaicls)* để xem/sửa ánh xạ mã loại CLS sang nhóm máy PACS (`orders[].group`).
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-cauhinhchung.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-vietrad-json.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-mapping-dmloaicls.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/202612031353-141_debug-image-hospitaladmin-xfrmoptionpacs-live-tab3-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/202612031353-142_debug-image-hospitaladmin-xfrmoptionpacs-live-edited.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/202612031354-144_debug-image-hospitaladmin-xfrmoptionpacs-live-restored-dr.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-frmmain-fullflow-main.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-fullflow.png)

## [v.3.26.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612020-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Tổng hợp DLL liên quan] Cập nhật `OTH.Entity` nâng giới hạn kiểm tra độ dài `MACCHN` danh mục nhân lực Thông tư 12 lên 250 ký tự cho phân hệ Quản trị (`HospitalAdmin`).
- 🐛: Khắc phục lỗi khi người dùng Quản trị vào chức năng Danh mục nhân lực TT12 (`FrmDM02_NhanVien`) bị chặn sửa/lưu, xuất XML và tạo XML từ Excel đối với nhân viên có mã chứng chỉ hành nghề dài hơn 20 ký tự (`MACCHN vượt quá 20 ký tự`).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1119
- 📗: Tài liệu đặc tả & script SQL mở rộng cột `current.dmnhanvien.macc_hanhnghe_cv2348` lên `character varying(250)`: [Mo-ta-loi-1119-nang-gioi-han-macchn-tt12.md](../../Mo-ta-he-thong/XML130/Thong-tu-12-BTC/Mo-ta-loi-1119-nang-gioi-han-macchn-tt12.md).
- 📕: Người dùng Quản trị mở `HospitalAdmin` -> *Thông tư 12* -> *Danh mục nhân lực KBCB* (`FrmDM02_NhanVien`), thực hiện sửa/lưu, xuất XML và tạo XML từ file Excel với nhân viên có `MACCHN` từ 21 đến 250 ký tự.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1119/debug-image-admin-frmdm02nhanvien-macchn.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1119/debug-image-admin-frmmain-fullflow.jpg)

## [v.3.26.1201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32612010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ phân hệ Quản trị Hệ thống `HospitalAdmin` tích hợp cấu hình *Giờ chỉ định mặc định (khác ngày hiện tại)* (`timeGioChiDinhMacDinh`, mặc định `07:30`) trên form `XFrmOptionCLS` (Tab *Chỉ định CLS theo lịch (trước ngày)*).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1069
- 📗: [Tổng hợp DLL liên quan] `OTH.Entity` (`1.26.1201.0`: `EOptionCLS.GioChiDinhMacDinhKhacNgay`, `GetGioChiDinhMacDinhKhacNgay()`), `OTH.XForms.v.1.0` (`1.26.1201.1`: `XFrmOptionCLS` bổ sung `timeGioChiDinhMacDinh`); lưu JSON tại `current.coderun` (`code = 'EOptionCLS'`). Tài liệu mô tả: [Mo-ta-yeucau-1069-gio-chidinh-cls-nhieu-ngay.md](../../Mo-ta-he-thong/BANT/Mo-ta-yeucau-1069-gio-chidinh-cls-nhieu-ngay.md)
- 📕: Quản trị viên vào `HospitalAdmin` -> *Tùy chọn phiếu cận lâm sàng* -> Tab *Chỉ định CLS theo lịch (trước ngày)* để thiết lập *Giờ chỉ định mặc định (khác ngày hiện tại)*.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1069/debug-image-hosadmin-xfrmoptioncls-giomacdinh-thucte.jpg)
- ✨: Phát hành đồng bộ phân hệ Quản trị Hệ thống `HospitalAdmin` tích hợp cấu hình PACS VIETRAD (JSON thuần REST API) từ `OTH.Entity` (`VietradPacsConfig`) và `OTH.XForms.v.1.0` (`XFrmOptionPACS`), bổ sung đầy đủ 8 trường cấu hình (`SecretKeyHeaderName`, `CustomHeaders`, `OrderEndpoint`, `CancelEndpoint`, `UpdatePatientEndpoint`, `WrapPatientInUpdateRequest`, `ViewerUrlPattern`, `PreviewUrlPattern`).
- 🐛: [Tổng hợp DLL liên quan] `OTH.XForms.v.1.0` (`XFrmOptionPACS.SetOptionFromEditControl`) đã clone `_currentOption` thay vì `new EOptionPACS()` để không ghi đè mất các cấu hình ẩn (`TamPhuc`, `Vnhi`, `Savina`, `Eco.FileEndpoint`), kèm kiểm tra JSON hợp lệ cho `CustomHeaders`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Đọc và lưu đối tượng `EOptionPACS` dưới dạng JSON trong `current.coderun` (`code = 'EOptionPACS'`). Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Người dùng Quản trị vào `HospitalAdmin` -> *Tiện ích* -> *Cấu hình kết nối Hệ thống PACS* -> Tab *2. Cấu hình Chi tiết Đối tác* -> *VIETRAD (JSON REST)* để thiết lập đầy đủ thông số kết nối, headers, endpoint và mẫu URL Viewer/Preview.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-cauhinhchung.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-vietrad-json.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-frmmain-fullflow-main.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-fullflow.png)

## [v.3.26.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành phân hệ Quản trị Hệ thống `HospitalAdmin.exe` đồng bộ tích hợp cấu hình PACS VIETRAD (JSON thuần REST API) từ `OTH.Entity` (`VietradPacsConfig`) và `OTH.XForms.v.1.0` (`XFrmOptionPACS`), bổ sung đầy đủ 8 trường cấu hình (`SecretKeyHeaderName`, `CustomHeaders`, `OrderEndpoint`, `CancelEndpoint`, `UpdatePatientEndpoint`, `WrapPatientInUpdateRequest`, `ViewerUrlPattern`, `PreviewUrlPattern`).
- 🐛: [Tổng hợp DLL liên quan] `OTH.XForms.v.1.0` (`XFrmOptionPACS.SetOptionFromEditControl`) đã clone `_currentOption` thay vì `new EOptionPACS()` để không ghi đè mất các cấu hình ẩn (`TamPhuc`, `Vnhi`, `Savina`, `Eco.FileEndpoint`), kèm kiểm tra JSON hợp lệ cho `CustomHeaders`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Đọc và lưu đối tượng `EOptionPACS` dưới dạng JSON trong `current.coderun` (`code = 'EOptionPACS'`). Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Quản trị viên vào `HospitalAdmin` -> *Tiện ích* -> *Cấu hình kết nối Hệ thống PACS* -> Tab *2. Cấu hình Chi tiết Đối tác* -> *VIETRAD (JSON REST)* để thiết lập đầy đủ thông số kết nối, headers, endpoint và mẫu URL Viewer/Preview.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-cauhinhchung.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-vietrad-json.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-frmmain-fullflow-main.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-fullflow.png)

## [v.3.26.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ phân hệ Quản trị Hệ thống `HospitalAdmin` tích hợp cấu hình PACS VIETRAD (JSON thuần REST API) từ `OTH.Entity` (`VietradPacsConfig`) và `OTH.XForms.v.1.0` (`XFrmOptionPACS`), bổ sung đầy đủ 8 trường cấu hình (`SecretKeyHeaderName`, `CustomHeaders`, `OrderEndpoint`, `CancelEndpoint`, `UpdatePatientEndpoint`, `WrapPatientInUpdateRequest`, `ViewerUrlPattern`, `PreviewUrlPattern`).
- 🐛: [Tổng hợp DLL liên quan] `OTH.XForms.v.1.0` (`XFrmOptionPACS.SetOptionFromEditControl`) đã clone `_currentOption` thay vì `new EOptionPACS()` để không ghi đè mất các cấu hình ẩn (`TamPhuc`, `Vnhi`, `Savina`, `Eco.FileEndpoint`), kèm kiểm tra JSON hợp lệ cho `CustomHeaders`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1058
- 📗: Đọc và lưu đối tượng `EOptionPACS` dưới dạng JSON trong `current.coderun` (`code = 'EOptionPACS'`). Tài liệu mô tả: [Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/Mo-ta-Tich-hop-PACS-VIETRAD-JSON-va-InsertDiagnose-issue-1058.md)
- 📕: Người dùng Quản trị vào `HospitalAdmin` -> *Tiện ích* -> *Cấu hình kết nối Hệ thống PACS* -> Tab *2. Cấu hình Chi tiết Đối tác* -> *VIETRAD (JSON REST)* để thiết lập đầy đủ thông số kết nối, headers, endpoint và mẫu URL Viewer/Preview.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-cauhinhchung.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-vietrad-json.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-frmmain-fullflow-main.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1058/debug-image-hospitaladmin-xfrmoptionpacs-fullflow.png)

## [v.3.26.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành đồng bộ bộ cài đặt `HospitalAdmin.exe` tích hợp cấu hình Admin *"Chỉ định CLS theo lịch (trước ngày)"* trên `OTH.XForms.v.1.0` (`XFrmOptionCLS`), cho phép Quản trị viên bật/tắt tính năng chọn nhiều ngày trên BANT theo đợt (`SuDungChiDinhTruocNgay`) và cấu hình danh sách mã loại CLS áp dụng (`dmloaicls.maloai`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1054
- 📗: [Tổng hợp DLL liên quan] `OTH.Entity` (`1.26.1126.0`: `EOptionCLS`), `OTH.Adapter` (`1.26.1126.0`: `HisObj.ResetOptionCLS()`), `OTH.XForms.v.1.0` (`1.26.1126.0`: tab cấu hình `layGrpChiDinhTruocNgay` trên `XFrmOptionCLS`), lưu JSON cấu hình tại `current.coderun` (`code = 'EOptionCLS'`). Tài liệu mô tả: [Mo-ta-yeucau-1054-chon-ngay-chidinh-cls-bant.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BANT/Mo-ta-yeucau-1054-chon-ngay-chidinh-cls-bant.md)
- 📕: Quản trị Hệ thống (`HospitalAdmin`) -> Khai báo số liệu -> Tùy chọn phiếu cận lâm sàng -> tab *Chỉ định CLS theo lịch (trước ngày)*.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1054/debug-image-hosadmin-xfrmoptioncls-chidinhcls-theolich.png)

## [v.3.26.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Nâng cấp `RecheckRooExeDll()` trong `HospitalAdmin/ProgramAdmin.cs` sang so sánh `AssemblyVersion` giữa tài nguyên nhúng và `Roo.Exe.dll` trên đĩa qua tệp tạm `%TEMP%\roover_*.dll` (không nạp vào AppDomain) và đóng gói lại `Resources/Roo.Exe.dll.zip` chuẩn `1.26.0916.7`.
- 🐛: Sửa lỗi `RecheckRooExeDll()` kiểm tra `md5File != md5InResource` gây hạ cấp nhầm `Roo.Exe.dll` trên đĩa về `1.26.0915.12` khiến `HospitalAdmin.exe` không phát hiện và không tự cập nhật phiên bản mới từ remote DB (`3.26.1117.1`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845#issuecomment-54852 (hdhiswork/YEUCAU#845)
- 📗: Không thay đổi DDL; sử dụng cấu hình `current.coderun` (`code = 'EOptionAdmin'`) trên DB HIS và kiểm tra metadata/MD5 trong `public.module` trên DB AppUpdate remote (`tra_codo_092026`).
- 📕: Khi khởi chạy `HospitalAdmin.exe`, nếu `Roo.Exe.dll` trên đĩa thiếu hoặc cũ hơn bản nhúng sẽ tự chữa lành lên `1.26.0916.7`, nếu đĩa đang có bản cao hơn hoặc bằng sẽ giữ nguyên không hạ cấp, sau đó hiển thị `MsgBoxUpdater` thông báo phiên bản mới. Xem chi tiết: [Mo-ta-sua-loi-cap-nhat-module-admin-printer-khong-ha-cap-roo-exe.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-sua-loi-cap-nhat-module-admin-printer-khong-ha-cap-roo-exe.md)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitaladmin-xfrmoptionadmin-appupdate.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitaladmin-xfrmmodule-remotedb.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitaladmin-msgboxupdater-thongbao.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitaladmin-frmmain-fullflow-main.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-845/debug-image-hospitaladmin-xfrmoptionadmin-fullflow.png)

## [v.3.26.1123.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa 3 mức hiển thị của ComboBox "Khám dịch vụ" trong Danh mục đối tượng (FrmDmDoiTuong): 0 - "Không", 1 - "Khám DV (Chỉ công khám)", 2 - "Khám dịch vụ (Công khám và CLS)" theo góp ý comment #54288.
- 🐛: Diễn giải cụ thể hơn các nghiệp vụ hỗ trợ cho nhân viên quản trị danh mục đối tượng tại HospitalAdmin.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1032
- 📗: Lưu trữ cờ khamdichvu dạng số nguyên (0: Không; 1: Khám DV (Chỉ công khám); 2: Khám dịch vụ (Công khám và CLS)) trong bảng current.dmdoituong.
- 📕: Thực hiện theo mô tả [MỞ RỘNG CẤU HÌNH DANH MỤC ĐỐI TƯỢNG VÀ TỰ ĐỘNG CHECK DỊCH VỤ CẬN LÂM SÀNG KHI CHỈ ĐỊNH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAN_LAM_SANG/Mo-ta-Prescription-Register-tu-dong-check-dich-vu-khi-chi-dinh-cls-yeucau-1032.md) và comment #54288.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1032/debug-image-hospitaladmin-frmdmdoituong-combobox-khamdichvu.png)

## [v.3.26.1123.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Nâng cấp trường "Khám dịch vụ" trong Danh mục đối tượng (FrmDmDoiTuong) từ ô chọn checkbox thành ComboBoxEdit 3 mức giá trị: 0 - Không áp dụng (rỗng); 1 - Khám dịch vụ; 2 - Khám dịch vụ & chỉ định CLS DV. Đồng bộ lưu trường khamdichvu dạng số nguyên (0, 1, 2) xuống bảng dmdoituong.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1032
- 📗: Không thay đổi cấu trúc bảng CSDL; trường dmdoituong.khamdichvu lưu giá trị kiểu int (0: Không; 1: Khám DV; 2: Khám DV & chỉ định CLS DV).
- 📕: Thực hiện theo mô tả [MỞ RỘNG CẤU HÌNH DANH MỤC ĐỐI TƯỢNG VÀ TỰ ĐỘNG CHECK DỊCH VỤ CẬN LÂM SÀNG KHI CHỈ ĐỊNH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAN_LAM_SANG/Mo-ta-Prescription-Register-tu-dong-check-dich-vu-khi-chi-dinh-cls-yeucau-1032.md)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/FOR_HIS_BUCKET/issues/issue-1032/debug-image-hospitaladmin-frmdmdoituong-combobox-khamdichvu.png)

## [v.3.26.1117.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611171-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosAdmin / Admin.DataAccess] Bổ sung cấu hình "Khám dịch vụ" cho danh mục đối tượng.
- 🐛: Cho phép người quản trị cấu hình đối tượng mặc định khám dịch vụ khi tiếp nhận.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1008
- 📗: Cột khamdichvu NUMERIC(1,0) trong current.dmdoituong.
- 📕: Mở Danh mục đối tượng -> Tick chọn "Khám dịch vụ" cho đối tượng có tính chất dịch vụ.
- Thực hiện theo mô tả [TỰ ĐỘNG CHECK "KHÁM DỊCH VỤ" THEO CẤU HÌNH DANH MỤC ĐỐI TƯỢNG (YEUCAU #1008)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/REGISTER/Mo-ta-Register-Prescription-tu-dong-check-kham-dich-vu-dm-doi-tuong-yeucau-1008.md)
![Giao diện cấu hình Khám dịch vụ tại Danh mục đối tượng](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-1008/debug-image-admin-frmdmdoituong-cauhinh-khamdichvu.png)

## [v.3.26.1117.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611170-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin] Bổ sung cấu hình và tính năng ghi nhận người thực hiện, ngày kết quả công khám bảng XML3 theo QĐ 3176/4750 (BV TMĐ TG)
- 🐛: Đồng bộ cập nhật từ OTH.Entity, OTH.Adapter và OTH.XForms.v.1.0 phục vụ phân hệ Quản trị hệ thống
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/993
- 📗: Lưu cấu hình EOptionBHXH vào `current.coderun`
- 📕: Vào Quản trị hệ thống -> Cấu hình BHYT -> Tab XML4750 -> Thiết lập cấu hình công khám XML3
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmbkxuatxml4750-xml03-congkham.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-993/debug-image-admin-xfrmoptionbhxh-cauhinh-xml3.png)

## [v.3.26.1116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611160-NasDHSolutions.json)</sup></sup></sub>
# 2026-11-16
- ✨: Tích hợp menu [Hồ sơ SKSS/BMTE (Bộ Y tế)] tại Cổng Bộ Y tế và màn hình quản lý, điều phối gửi cổng hồ sơ Sức khỏe sinh sản & Bà mẹ trẻ em (e-MCH v1.15) tập trung.
- 🐛: Đồng bộ luồng liên thông dữ liệu chuyên khoa SKSS lên Cổng Bộ Y tế (kèm DLL OTH.Adapter, OTH.XForms, HosAdmin).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/967
- 📗: Quản lý và đối soát dữ liệu bảng current.skss_bmte theo các tiêu chí thời gian, phân loại 6 loại hồ sơ và trạng thái gửi.
- 📕: Quản trị viên vào 'DM dùng chung, cổng BHXH, BYT' -> 'Cổng Bộ Y tế' -> 'Hồ sơ SKSS/BMTE (Bộ Y tế)' để kiểm tra, xem trước XML, gửi cổng hàng loạt hoặc mở form chi tiết.
![Menu Hồ sơ SKSS/BMTE trên HospitalAdmin](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-967/debug-image-hosadmin-menu-hoso-skss-bmte.jpg)
![Form Quản lý Hồ sơ SKSS/BMTE](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-967/debug-image-hosadmin-xfrmquanlyhososkss-danhsach.jpg)

## [v.3.26.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cấu hình danh mục chỉ tiêu sinh hiệu Thông tư 32 cho Phiếu chăm sóc cấp 1 trong Tùy chọn in ấn (`XFrmOptionInAn`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- 📗: Cho phép thiết lập mã chỉ tiêu tương ứng cho Mạch, Nhiệt độ, Huyết áp, Nhịp thở, SpO2, Cân nặng để ánh xạ vào biểu đồ sinh hiệu.
- 📕: Quản trị viên/Người dùng vào Quản trị hệ thống -> Tiện ích -> Tùy chọn in ấn -> Tab Phiếu chăm sóc TT32 để cấu hình mã chỉ tiêu.
![Cấu hình chỉ tiêu sinh hiệu trên HospitalAdmin](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-admin-xfrmoptioninan-cauhinh-tt32.jpg)

## [v.3.26.1111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611110-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosAdmin] Phục hồi toàn bộ icon hiển thị trên hệ thống menu ExplorerBar (Janus ExplorerBar) và menu Bar của Form main Admin (FrmMain.designer.cs); khôi phục menu "Danh mục chỉ tiêu biểu mẫu" (mnCSDanhmuc) mở Form XFrmCSDanhmuc.
- 🐛: [HosAdmin] Khắc phục triệt để lỗi mất toàn bộ icon trên menu ExplorerBar và mất menu "Danh mục chỉ tiêu biểu mẫu" do xung đột nhị phân UTF-16 khi merge subtree HosAdmin. Chuyển đổi mã hóa FrmMain.designer.cs sang UTF-8 with BOM chuẩn hóa.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- 📗: Đọc và đồng bộ dữ liệu danh mục chỉ tiêu phiếu chăm sóc TT32 từ bảng current.cs_dm_chitieu, cs_dm_nhom.
- 📕: Mở phân hệ Quản trị HospitalAdmin -> Menu Khai báo số liệu -> Khác -> Danh mục chỉ tiêu biểu mẫu (mnCSDanhmuc) để mở form quản lý danh mục biểu mẫu phiếu chăm sóc TT32; toàn bộ icon trên các nhóm và mục của ExplorerBar hiển thị đầy đủ, trực quan.
- ✨: [OTH.XForms.v.1.0] Cập nhật form Danh mục chỉ tiêu biểu mẫu (XFrmCSDanhmuc): ẩn cột Thuộc tính (`colGiaTri_ThuocTinh`); bật viết hoa tự động (`CharacterCasing.Upper`) và cấu hình `MaskType.RegEx` (`[A-Z0-9_]{0,40}` cho `csNhom_MasoTextEdit`; `[A-Z0-9_]{0,60}` cho `csGiaTri_MasoTextEdit` và `csChiTieu_MaSoTextEdit`) để chỉ cho phép nhập chữ in hoa, số và dấu `_`.
- 🐛: [OTH.XForms.v.1.0] Cột Thuộc tính của Danh mục giá trị do chưa có phát sinh nhu cầu thực tế nên chưa chuẩn hóa, tạm thời ẩn đi chưa sử dụng; sửa nhãn `labelControl12` từ `"Mã giá trị :"` thành `"Mã chỉ tiêu :"` và chặn ký tự đặc biệt (`%`, `!`, khoảng trắng, dấu...) trên các ô mã số của `XFrmCSDanhmuc` tránh lỗi lưu dữ liệu.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- 📗: Bảng current.cs_dm_nhom (`maso` VARCHAR(40)), current.cs_dm_chitieu (`maso` VARCHAR(60)) và current.cs_dm_giatri (`maso` VARCHAR(60)).
- 📕: Mở phân hệ Quản trị HospitalAdmin -> Menu Khai báo số liệu -> Khác -> Danh mục chỉ tiêu biểu mẫu (XFrmCSDanhmuc): khi thêm mới, các ô mã số tự động viết hoa và chỉ nhận `A-Z`, `0-9`, `_`; tab Danh mục giá trị tạm thời ẩn cột Thuộc tính.
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-treatment-phieuchamsoc-hienthi-donvi-report.jpg)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-treatment-designer-ngay-gio-chamsoc.jpg)

## [v.3.26.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611090-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HosAdmin] Hỗ trợ nhập và lưu trữ mã số BHXH (sobhxh) lên 12 chữ số theo quy chuẩn mới của BHXH Việt Nam trên Danh mục nhân viên (FrmDmNhanVien).
- 🐛: [HosAdmin] Nâng giới hạn sobhxhEditBox.MaxLength từ 10 lên 12 ký tự; cập nhật hàm IsValidBHXHNumber regex chấp nhận cả định dạng 10 số cũ và 12 số mới (^(\d{10}|\d{12})$); cập nhật cảnh báo định dạng nhập liệu.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1005
- 📗: Cột current.dmnhanvien.sobhxh kiểu varchar(20), không cần chạy DDL migration trên PostgreSQL.
- 📕: Quản trị Admin -> Quản trị người dùng -> Nhân viên - người dùng: Người dùng có thể nhập số BHXH 10 hoặc 12 số, hệ thống kiểm tra hợp lệ trước khi lưu vào CSDL.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1005/debug-image-admin-frmdmnhanvien-sobhxh.png)

## [v.3.26.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung khả năng nhận diện toa thuốc 0 đồng (chương trình viện trợ ARV) trong câu lệnh `sqlToa0Dong` khi tính toán Bảng 1 XML130/4750 và XML3176.
- 🐛: Sửa lỗi phân hệ Admin xuất XML 3176 bị lệch `so_ngay_dtri = 0` và `ma_loai_kcb = 08` so với module Reports (`so_ngay_dtri = 35`, `ma_loai_kcb = 05`). Loại bỏ điều kiện lọc cứng `AND COALESCE(bhyt,0) = 1` trong `sqlToa0Dong` tại `XML4750_MA_LOAI_KCB()` và `XML4750_MA_LOAI_KCB_1804()` trong `AGiamDinh.4750.XML01.cs` để thống nhất với hàm `get_SO_NGAY_DTRI_Toa0Dong`.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1081
- 📗: Không thay đổi cấu trúc database; truy vấn dữ liệu từ bảng `current.pshdxn`, `current.pscls`, `xml130.bang1`.
- 📕: Nghiệp vụ bệnh nhân điều trị ARV ngoại trú theo ngày (`bant = 1`), cấp toa thuốc ARV 0 đồng (`thanhtien = 0, thanhtienbhyt = 0, bhyt = 0`). Khi xuất XML hoặc giám định tự động, hệ thống nhận diện đúng toa 0 đồng để xác định `ma_loai_kcb = 05` và tính đủ `so_ngay_dtri = 35` ngày dùng thuốc, khớp chính xác 100% giữa Admin và Reports.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1081/debug-image-admin-xuatxml-so-ngay-dtri-35.jpg)

## [v.3.26.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32611050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ phát hành lại HospitalAdmin.exe theo bản cập nhật thư viện OTH.Adapter mới nhất (bổ sung key sync_misa).
- 🐛: Cập nhật thư viện dùng chung cho toàn hệ thống phần mềm DH-HIS.
- ☑: [YEUCAU Issue #1000](https://i.dh-his.com/hdhiswork/YEUCAU/issues/1000)
- 📗: Cơ sở dữ liệu `nghia_vienydhdt` (Viện Y Dược Học Dân Tộc TP.HCM, mã CSKCB `79426`), bảng `current.coderun` (`code = 'MabvIsUsePrivateCodeBy'`).
- 📕: Thực hiện theo mô tả [Mo-ta-Medicine-Dong-bo-chung-tu-nhap-kho-Misa-Amis.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/Mo-ta-Medicine-Dong-bo-chung-tu-nhap-kho-Misa-Amis.md)

## [v.3.26.1030.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ giao diện cấu hình danh mục chỉ tiêu biểu mẫu `XFrmCSDanhmuc`, hiển thị cột `type_dm` và icon nút chức năng.
- 🐛: Khắc phục lỗi hiển thị icon nút bấm và đồng bộ cấu hình danh mục biểu mẫu phiếu chăm sóc TT32.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891

## [v.3.26.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dồn nhật ký cập nhật phân hệ HospitalAdmin cho chức năng Danh mục Phiếu chăm sóc Thông tư 32 (XFrmCSDanhmuc): hoàn thiện giao diện danh mục chỉ tiêu, căn chỉnh panel nhập kiểu số và sắp xếp thứ tự chỉ tiêu.
- 🐛: Khắc phục toàn bộ các lỗi phản ánh tại YEUCAU #891 và #920: lỗi thiếu cột thutu khi lưu chỉ tiêu, rỗng cột ngày tạo nhóm, dấu [+] mở subgrid rỗng, và đơ tab liên thông khi chuyển dòng.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891, https://i.dh-his.com/hdhiswork/YEUCAU/issues/920
- 📗: CSDL `current.cs_dm_chitieu` bổ sung cột `thutu` (INTEGER DEFAULT 0) và cập nhật hàm `current.load_cs_dm_chitieu` sắp xếp theo thứ tự `ORDER BY c.manhom, c.thutu, c.id`.
- 📕: Phân hệ Quản trị Bệnh viện hỗ trợ cấu hình đầy đủ và mượt mà danh mục Phiếu chăm sóc Thông tư 32/2023/TT-BYT.
![](https://i.vgy.me/khThZn.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-admin-xfrmcsdanhmuc-lienthong-unfrozen.gif)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-admin-xfrmcsdanhmuc-loi-them-chi-tieu-thieucot.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-admin-xfrmcsdanhmuc-masterdetail-disabled.png)
![](https://lqqnqxgltxypjldfawom.supabase.co/storage/v1/object/public/HIS_BUCKET/issues/issue-891/debug-image-admin-xfrmcsdanhmuc-ngaytao-nhom.png)

## [v.3.26.1023.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610231-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ thư viện OTH.XForms.v.1.0.dll mới nhất chứa đầy đủ giao diện và nghiệp vụ quản lý danh mục biểu mẫu phiếu chăm sóc TT32.
- 🐛: Khắc phục lỗi không thêm được danh mục và trống vùng nhập liệu trên màn hình 'Danh mục chỉ tiêu biểu mẫu' (XFrmCSDanhmuc) theo phản ánh kiểm thử lần 3 của Tester; cập nhật hiển thị đúng tiêu đề tiếng Việt 'Danh mục chỉ tiêu biểu mẫu'.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/920
- 📗: current.cs_dm_nhom, current.cs_dm_chitiet, current.cs_dm_giatri
- 📕: Phân hệ Quản trị Admin (HospitalAdmin) - Menu Khai báo số liệu -> Khác -> Danh mục chỉ tiêu biểu mẫu.

## [v.3.26.1023.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Phân hệ Quản trị Admin: Sửa lỗi bệnh nhân nội trú thu phí hiển thị trên danh sách XML BHYT và văng lỗi Nullable object must have a value khi xem XML4750.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1059
- 📗: CSDL `tra_tracu_xmlthuphi_22102026`: Đồng bộ hiển thị ca bệnh 2026031221 trong nhóm Không BHYT (KO_BHYT), đảm bảo BHYT chỉ hiển thị đúng hồ sơ BHYT.
- 📕: Màn hình Xuất XML theo 4750 (XFrmBKXuatXML4750): Lọc chính xác theo Loại đối tượng BHYT / Không BHYT.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/debug-image-admin-xfrmbkxuatxml4750-thuphi.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1059/debug-image-admin-xfrmbkxuatxml4750-loc-bhyt.png)

## [v.3.26.1022.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610222-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610222-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610222-NasDHSolutions.json)</sup></sup></sub>
- ✨: Form cấu hình tham số gửi Xml lên cổng BHXH (`XFrmOptionBHXH`, thư viện `OTH.XForms.v.1.0`) - tab Cổng dữ liệu sức khỏe > Cấu hình BYT (TT25) thêm ô **Mã CSKCB**: lưu nhiều bộ cấu hình Cổng BYT theo Mã CSKCB (bệnh viện khám hộ trạm y tế); chọn mã -> nạp lại thông tin của mã; Lưu: mã mới -> thêm, mã cũ -> cập nhật.
- 🐛: Cấu hình Cổng BYT (TT25) chỉ lưu 1 bộ, không cấu hình được đơn vị gửi riêng cho từng trạm y tế được khám hộ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/940
- 📗: Ghi JSON `current.coderun` mã `EOptionTT25KSK` (thêm khóa `MaCskcb`, `DsCauHinhTheoMa` - không đổi cấu trúc CSDL). Đặc tả: [Mo-ta-cau-hinh-api-ksk-2062-theo-ma-cskcb-kham-ho](../../Mo-ta-he-thong/THONGTU_25/Mo-ta-cau-hinh-api-ksk-2062-theo-ma-cskcb-kham-ho.md)
- 📕: Quản trị viên mở HospitalAdmin -> Khai báo số liệu -> Cấu hình tham số gửi Xml lên cổng BHXH -> Cổng dữ liệu sức khỏe -> Cấu hình BYT (TT25) -> Chỉnh -> chọn / nhập Mã CSKCB -> nhập thông tin -> Lưu.
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-940/debug-image-hosadmin-xfrmoptionbhxh-tt25-macskcb-mac-dinh-mabvbh.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-940/debug-image-hosadmin-xfrmoptionbhxh-tt25-nhap-ma-moi-92034.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-940/debug-image-hosadmin-xfrmoptionbhxh-tt25-chon-lai-ma-benh-vien.png)

## [v.3.26.1022.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610221-NasDHSolutions.json)</sup></sup></sub>
- ✨: Quản lý danh mục nhóm và danh mục chỉ tiêu biểu mẫu phiếu chăm sóc theo Thông tư 32/2023/TT-BYT; đồng bộ các thư viện phục vụ phân hệ Admin.
- 🐛: Đồng bộ thư viện HosAdmin.dll v.3.26.1022.0 và OTH.Entity.dll mới nhất để khắc phục mất menu "Danh mục chỉ tiêu biểu mẫu" (Phiếu chăm sóc TT32) trên bản cài đặt Admin.exe.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/920
- 📗: current.cs_dm_nhom, current.cs_dm_chitiet
- 📕: Phân hệ Quản trị Admin (HospitalAdmin) - Menu Khai báo số liệu -> Khác -> Danh mục chỉ tiêu biểu mẫu (mnCSDanhmuc)
![](https://i.vgy.me/Fjp0wY.png)

## [v.3.26.1022.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Quản lý danh mục nhóm và danh mục chỉ tiêu biểu mẫu phiếu chăm sóc theo Thông tư 32/2023/TT-BYT; đồng bộ các thư viện phục vụ phân hệ Admin.
- 🐛: Cập nhật thư viện OTH.Entity.dll và HosAdmin.dll để hoàn thiện chức năng quản lý danh mục biểu mẫu phiếu chăm sóc TT32 (XFrmCSDanhmuc).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/920
- 📗: current.cs_dm_nhom, current.cs_dm_chitiet
- 📕: Phân hệ Quản trị Admin (HospitalAdmin) - Menu Khai báo số liệu -> Khác -> Danh mục chỉ tiêu biểu mẫu
![](https://i.vgy.me/Fjp0wY.png)

## [v.3.26.1016.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610160-NasDHSolutions.json)</sup></sup></sub>
- ✨: [OTH.Adapter] Bổ sung logic tra cứu và ánh xạ loại chức danh người khám từ `current.dmnhanvien.loai` sang mã danh mục người khám Cổng e-MCH QĐ 4750 (1-Bác sĩ, 2-Y sĩ, 3-Hộ sinh, 4-Điều dưỡng/CBYT khác, 9-Khác) trong `AGiamDinh_130.skss.cs`.
- 🐛: [OTH.Adapter] Khắc phục lỗi Cổng e-MCH báo `["NGUOI_KHAM phải trong các giá trị sau: 1, 2, 3, 4, 9"]` tại Comment 49201 do trước đó truyền mã định danh nhân viên `manv` vào thẻ `<NGUOI_KHAM>`; đồng thời truyền đúng họ tên người khám vào `<HO_TEN_NGUOI_DO_DE>` và `<NGUOI_THUC_HIEN>`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596
- 📗: Truy vấn trường `loai` và `TRIM(holot || ' ' || ten)` từ bảng `current.dmnhanvien` theo mã `manv` (hỗ trợ pad 3 số).
- 📕: Màn hình Xuất XML4750 -> [Lấy dữ liệu - Hồ sơ sức khỏe SKSS (Bộ Y tế)] -> [Gửi XML4750 - liên thông Hồ sơ sức khỏe SKSS BYT], sinh thẻ `<NGUOI_KHAM>` chuẩn danh mục Cổng e-MCH.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-danhsach.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-khamphukhoa-z014.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-loaidt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-menu-popup.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-trangthai-guicong.png)

## [v.3.26.1014.0]()
- 🐛: Cập nhật thư viện HosAdmin.dll để fix lỗi mất menu "Danh mục chỉ tiêu biểu mẫu" (Phiếu chăm sóc TT32) trong module Admin.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- 📕: Menu Khai báo số liệu -> Khác -> Danh mục chỉ tiêu biểu mẫu (mnCSDanhmuc) mở form quản lý danh mục biểu mẫu phiếu chăm sóc TT32 (XFrmCSDanhmuc).
![](https://i.vgy.me/FvuKEF.png)

## [v.3.26.1013.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tự động trích xuất CCCD người nuôi dưỡng trẻ em và chuẩn hóa chiều cao sang cm khi xuất hồ sơ SKSS.
- 🐛: Tự động sinh khối chuyên khoa KHAM_THAI, KHAM_SANG_LOC hoặc TRE_EM_DEN_6_TUOI trong gói hồ sơ XML 4750 liên thông Sức khỏe sinh sản, tránh lỗi cổng e-MCH từ chối do thiếu thông tin KCB.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596#issuecomment-48540 (hdhiswork/YEUCAU#596)
- 📗: Trích xuất thông tin lâm sàng và sinh hiệu từ cơ sở dữ liệu khám bệnh.
- 📕: Giao diện XtraFormBKXuatXML4750 xuất hồ sơ liên thông SKSS sang cổng skss.tkyt.vn.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-danhsach.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-khamphukhoa-z014.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-loaidt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-menu-popup.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-trangthai-guicong.png)

## [v.3.26.1012.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chức năng liên thông Hồ sơ sức khỏe SKSS (Bộ Y tế) trên giao diện XFrmBKXuatXML4750 với quy trình 3 bước chuẩn hóa.
- 🐛: Sửa lỗi load lan toàn bộ bệnh nhân không BHYT nam giới/người già, thay bằng cơ chế nạp đúng hồ sơ SKSS chuyên khoa.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596
- 📗: Truy vấn xSQLHoSoSKSS_BYT kết hợp đối tượng BHYT và viện phí, ánh xạ dữ liệu CSDL lâm sàng sang chuẩn XML e-MCH Bộ Y tế.
- 📕: Hướng dẫn người dùng chọn tiêu chí -> [Lấy dữ liệu - Hồ sơ sức khỏe SKSS (Bộ Y tế)] -> Chọn hồ sơ và click [Gửi XML4750 - liên thông Hồ sơ sức khỏe SKSS BYT].
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-danhsach.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-loaidt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-menu-popup.png)

## [v.3.26.1009.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Bổ sung lại mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị MaBVBH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1008.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tổng hợp bản cập nhật chức năng nạp danh sách và liên thông Hồ sơ sức khỏe sinh sản (SKSS - Bộ Y tế QĐ 4750/QĐ-BYT) trên phân hệ `HospitalAdmin` (`XFrmBKXuatXML4750`).
- 🐛: Khắc phục lỗi không nạp được hồ sơ khám phụ khoa có mã ICD `Z01.4` (`makb = 2608010364`) và chuẩn hóa nguồn dữ liệu theo bộ lọc Loại đối tượng (`Tất cả`, `BHYT`, `Không BHYT`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596#issuecomment-47333 (hdhiswork/YEUCAU#596)
- 📗: Truy vấn dữ liệu hồ sơ SKSS từ `current.psxml`, `xml130.psxml`, `xml130.bang1` và `current.psdangky`.
- 📕: Vào `DHG.Hospital Admin -> Xuất XML4750`, chọn thời gian, Loại đối tượng, Loại hồ sơ và bấm menu `Lấy dữ liệu - Hồ sơ sức khỏe SKSS (Bộ Y tế)`.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-danhsach.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-khamphukhoa-z014.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-loaidt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-menu-popup.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-trangthai-guicong.png)

## [v.3.26.1008.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung mã CSKCB 79426 - Viện Y Dược Học Dân Tộc (TP HCM) vào danh sách đơn vị theo hợp đồng MaBVBH_ByHopDong
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/953
- 📕: Cấp key bản quyền HIS cho Viện Y Dược Học Dân Tộc sử dụng phân hệ theo hợp đồng

## [v.3.26.1007.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610072-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610072-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610072-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa câu lệnh truy vấn nạp dữ liệu quản trị hệ thống, báo cáo thống kê và điều chỉnh chứng từ sử dụng OTH.Common.ClsSqlOidHelper.CastOid(...) và đồng bộ build HospitalAdmin.exe phòng ngừa lỗi tràn số OID > 2.14 tỷ
- 🐛: Khắc phục triệt để lỗi OverflowException / ArgumentException khi nạp danh mục, chứng từ và báo cáo quản trị hệ thống trên các cơ sở dữ liệu có OID vượt ngưỡng 2.14 tỷ
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/161
- 📗: Toàn bộ các bảng danh mục, chứng từ, viện phí, dược, khám bệnh, điều trị, BHXH truy vấn cột oid được ép kiểu CAST(oid AS bigint) AS oid
- 📕: Phân hệ Quản trị hệ thống (HospitalAdmin) - Ứng dụng điều hành tổng thể bệnh viện. Chi tiết tài liệu: [Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md](../../Mo-ta-he-thong/PGDATABASE/Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-bang-ke-bien-lai.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chi-tiet-hoa-don-thu-phi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktoncuoi-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktrunglo-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmtkthekho-the-kho-duoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-secondstore-frmtkthekhotutruc-tu-truc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmcanlamsang-chi-dinh-cls.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmratoa-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frminphieukcb-kcb-ngoaitru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmketoa-ke-toa-tong-hop.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmphucvu-phuc-vu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmxacnhan-xac-nhan-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmmau192021-mau-21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu-vtyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-monitor-goi-so.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-frmbctonghop-ngoaitru-mau21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-xfrmbkxuatxml4750-thuoc-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmdoituong.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmphankhu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-thtoant-du-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-chungtu-noi-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-cls-chidinhcls-xet-nghiem.png)

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Admin (Quản trị hệ thống) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cấu hình kết nối Cổng tiếp nhận Kho dữ liệu Y tế Vĩnh Long theo Quyết định 2062/QĐ-BYT vào form cấu hình tham số BHXH (`XFrmOptionBHXH`) qua thư viện `OTH.XForms.v.1.0`.
- 🐛: Phân hệ Quản trị hệ thống (`HospitalAdmin`) chưa có giao diện cấu hình thông số kết nối API Cổng SYT Vĩnh Long cho phân hệ Khám sức khỏe.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/948
- 📗: Đọc và ghi các trường cấu hình Cổng SYT Vĩnh Long 2062 vào bảng `current.coderun` thông qua `EOptionTT25KSK` (`OTH.Entity`).
- 📕: Quản trị viên mở HospitalAdmin -> Khai báo số liệu -> Cấu hình tham số gửi Xml lên cổng BHXH -> Cổng dữ liệu sức khỏe -> chọn tab "Cấu hình SYT Vĩnh Long (2026)" để khai báo thông tin kết nối và tích chọn "Sử dụng".
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-948/debug-image-hosadmin-xfrmoptionbhxh-cauhinh-syt-vinhlong-2026.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-948/debug-image-prescription-frmkhamsuckhoe-gui-cong-syt-vinhlong-2062.png)

## [v.3.26.1006.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610062-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung tiếp nhận và truyền ngày đủ 5 năm liên tục khi kiểm tra thông tuyến BHYT tại các nút Kiểm tra thông tuyến trên phân hệ Quản trị (HospitalAdmin) qua HosReg.Plus
- 🐛: Khắc phục lỗi khi gọi hàm setCheckMaThe kiểm tra thông tuyến trên màn hình Hiệu chỉnh thông tin bệnh nhân (FrmHieuChinhBN), đảm bảo bệnh nhân đã có ngày 5 năm trên hệ thống khớp đúng ngày 5 năm, không bị cảnh báo sai lệch thẻ hoặc hiện popup hỏi cập nhật ngày 5 năm
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015#issuecomment-46368 (hdhiswork/LOI#1015)
- 📗: Lấy giá trị ngày đủ 5 năm từ control cboNgay5Nam (tương ứng trường ngay5nam bảng current.psdangky) truyền vào hàm setCheckMaThe
- 📕: Phân hệ Quản trị (HospitalAdmin) - Hiệu chỉnh thông tin bệnh nhân: hệ thống kiểm tra và khớp đúng ngày 5 năm, không cảnh báo sai lệch
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-prescription-frmhieuchinhbn-kttt-khop-ngay5nam.png)

## [v.3.26.1006.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đồng bộ nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN=1: nạp thư viện LibraryApp mới, tự động đổi hình nền đăng nhập FrmDangNhap theo tông màu y tế background_dh, chuẩn hóa thanh trạng thái Status Bar 4 ô với biểu tượng logoDH và gán tiêu đề Form Home DH.HIS Admin.
- 🐛: Khắc phục lỗi kiểm tra kết nối ClsConnection.v_conn trong FrmDangNhap, đảm bảo phân hệ khởi chạy an toàn khi kiểm thử hoặc ngoại tuyến.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-46526 (hdhiswork/DUAN#34)
- 📗: Không thay đổi cấu trúc bảng hay dữ liệu PostgreSQL, cơ chế bản quyền chạy độc lập hoàn toàn với CSDL.
- 📕: Khi biến môi trường DHHIS_BANQUYEN=1:
  1. Giao diện đăng nhập FrmDangNhap chuyển sang hình nền nhận diện DH.HIS, loại bỏ thương hiệu cũ DHG Pharma.
  2. Tiêu đề Form Home chuyển thành DH.HIS Admin.
  3. Thanh trạng thái Status Bar chuẩn hóa 4 ô: Tháng làm việc: MM/YYYY | Tài khoản đăng nhập: Fullname | [logoDH] Bản quyền © 2020-2026 thuộc về DH | Phiên bản: <version>.
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-default.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmdangnhap-giaodien-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)

## [v.3.26.1006.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chức năng liên thông Hồ sơ sức khỏe SKSS (Bộ Y tế) trên giao diện XFrmBKXuatXML4750 với quy trình 3 bước chuẩn hóa.
- 🐛: Sửa lỗi load lan toàn bộ bệnh nhân không BHYT nam giới/người già, thay bằng cơ chế nạp đúng hồ sơ SKSS chuyên khoa.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596
- 📗: Truy vấn xSQLHoSoSKSS_BYT kết hợp đối tượng BHYT và viện phí, ánh xạ dữ liệu CSDL lâm sàng sang chuẩn XML e-MCH Bộ Y tế.
- 📕: Hướng dẫn người dùng chọn tiêu chí -> [Lấy dữ liệu - Hồ sơ sức khỏe SKSS (Bộ Y tế)] -> Chọn hồ sơ và click [Gửi XML4750 - liên thông Hồ sơ sức khỏe SKSS BYT].
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-danhsach.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-loaidt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-menu-popup.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-596/debug-image-admin-xfrmbkxuatxml4750-skss-trangthai-guicong.png)

## [v.3.26.1002.0]()
- ✨: bổ sung Form quản lý danh mục biểu mẫu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
![](https://i.vgy.me/FvuKEF.png)

## [v.3.26.1001.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610012-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610012-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610012-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Khắc phục MissingMethodException hàm toSerializeXmlBHXHAutoCDDataByGPT khi ký số/xuất XML TT12 (BV Ô Môn) #941 (Tester phản hồi tại comment #45648)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/941
- 📗: Không thay đổi cấu trúc CSDL
- 📕: Bổ sung overload 4 tham số tại OTH.Common đảm bảo tương thích ngược nhị phân cho các module DLL/EXE cũ; duy trì bảo toàn nguyên vẹn 100% ký tự Unicode tổ hợp NFD cho các danh mục mẫu 03, 04, 05 Thông tư 12 khi xuất XML.
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-941/debug-image-admin-frmdm03_thuoc-xuatxml-tt12.png)

## [v.3.26.1001.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610011-NasDHSolutions.json)</sup></sup></sub>
- 🐛: [DH.XML4750] Xuất XML mẫu 03, 04, 05 TT12 đúng ký tự theo thông tin đã nhập (BV Ô Môn)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/941
https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-941/debug-image-admin-frmdm03_thuoc-xuatxml-tt12.png

## [v.3.26.1001.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32610010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Màn hình Hiệu chỉnh thông tin BN tự động điền ngày 5 năm liên tục từ KTTT
- 🐛: Sửa lỗi mất ngày 5 năm do FormatException và loại bỏ cảnh báo sai lỗi mạng khi bấm Bỏ qua
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📗: Bảng current.psdangky trường ngay5nam
- 📕: Đóng gói EXE HospitalAdmin với DLL cập nhật: HosReg.Plus
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-ngay5nam.gif)

## [v.3.26.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đóng gói HosAdmin.dll mới - bổ sung menu Khai báo số liệu > Y tế > Danh mục cổng SYT_HCM: lấy danh mục cổng khám sức khỏe SYT TP.HCM từ API và map danh mục (dân tộc, nghề nghiệp, nhóm máu, xã/phường, các danh mục mới của cổng); phân quyền theo Phân quyền người dùng.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/935
- 📕: Thực hiện theo mô tả [Thong-mo-ta-chuan-hoa-du-lieu-gui-cong-ksk-syt-hcm-bang-api.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuan-hoa-du-lieu-gui-cong-ksk-syt-hcm-bang-api.md)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-935/debug-image-hosadmin-frmmain-yte-dmcongsythcm.png)

## [v.3.26.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609280-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Utilities.Executable & DH.BLLCLS, DH.DALCLS, HosPre.DataAccess] Bổ sung nút Bỏ TV trên giao diện Xét nghiệm và mở rộng hiển thị trên Chẩn đoán hình ảnh theo cauhinh_phong_cls; cập nhật trạng thái Đang thực hiện khi lấy mẫu đủ hoặc mở chẩn đoán/gửi PACS; kiểm tra hoàn tất toàn bộ dịch vụ của phòng trước khi xóa dòng trên Tivi
- 🐛: Khắc phục tình trạng mất dòng bệnh nhân trên Tivi khi mới trả 1 kết quả dù còn nhiều chỉ định tại phòng; bổ sung công cụ hủy Tivi khi bệnh nhân bỏ về
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd, current.chidinhcls
- 📕: Giao diện FrmDanhSach (XN & CĐHA), FrmXetNghiem, FrmSieuAmNoiSoi, FrmSieuAmTim, FrmSieuAmTim2, FrmSieuAmTim10, FrmSieuAmTim11; nạp text nút Bỏ TV động từ EMonitorClsOption (current.coderun code monitor_cls_tv_option)
- Thực hiện theo mô tả [Cập nhật việc hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0925.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609251-NasDHSolutions.json)</sup></sup></sub>
﻿- 🐛: Đóng gói các DLL OTH.Entity.dll, OTH.Adapter.dll, DH.EMR.dll mới nhất — khắc phục lỗi XML1 thiếu thông tin giấy chuyển tuyến (GIAY_CHUYEN_TUYEN) đối với đối tượng KCB 1.3 (bệnh nhân có giấy chuyển viện đến tiếp nhận ngoại trú/nội trú).
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1009
- 📕: Thực hiện theo mô tả [BỔ SUNG THÔNG TIN GIAY_CHUYEN_TUYEN TRONG XML1 ĐỐI VỚI ĐỐI TƯỢNG KCB 1.3](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-bo-sung-giay-chuyen-tuyen-xml1-doi-tuong-1.3.md)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-giaychuyentuyen13.png)

![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-1009/debug-image-admin-xfrmbkxuatxml4750-chuoixml-chitiet.png)

## [v.3.26.0925.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói HosReg.Plus.dll đã sửa - 'Hiệu chỉnh thông tin bệnh nhân' (FrmHieuChinhBN): bấm KTTT khi chưa bấm 'Chỉnh' nay hỏi chuyển sang Chỉnh và gán 'ngày đủ 5 năm liên tục' từ Cổng BHXH (Cổng không trả về thì cảnh báo), thay vì bỏ qua kết quả như trước.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-1.png)
![](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1015/debug-image-hosreg-frmhieuchinhbn-kttt-chedoxem-ngay5nam-2.png)

## [v.3.26.0923.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609230-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Đóng gói lại `HosAdmin.dll` → `HosReg.Plus.dll` mới nhất — sửa lỗi chức năng "Hiệu chỉnh thông tin bệnh nhân" (`FrmHieuChinhBN.cs`, nút "KTTT") không cảnh báo khi kiểm tra thông tuyến thất bại hoặc không trả về "ngày đủ 5 năm liên tục" BHYT.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/1015
- 📕: Hiệu chỉnh thông tin bệnh nhân → bấm "Sửa" → bấm "KTTT". Nếu Cổng BHXH không trả về "ngày đủ 5 năm liên tục" hoặc bản thân việc kiểm tra thất bại, hệ thống hiển thị cảnh báo thay vì bỏ trống âm thầm như trước. Thực hiện theo mô tả [Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Mo-ta-Canh-bao-thieu-ngay-5-nam-lien-tuc.md)

⚠️ Chưa build/test được trên máy hiện tại (thiếu `DevExpress.Patch.Common` đúng phiên bản — lỗi môi trường có sẵn từ trước, không liên quan đến thay đổi lần này).

## [v.3.26.0921.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609210-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Đẩy dữ liệu KSK thông qua API của cổng dữ liệu SYT TP HCM. #926
![](https://i.vgy.me/jE1Cwg.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/926

## [v.3.26.0917.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609171-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi/cập nhật
1. Tự động check `[Không BHYT]` khi thực hiện lệnh tại menu `[Lấy dữ liệu - Ngoại trú không BHYT]`: 
![](https://lh3.googleusercontent.com/pw/AP1GczPnP6KkKQqyN3HkpLeB7Z3OQ_ggGnmazzncGfeL9cTicRsrGNNGIaDK8oZHoFaM3ve6D2iPhJ4ZRefAURg-2QfZXKVTWcVjsGR80ja4xEWLRF3PEmreiuspLJnrKcTzar2vtU8bJR8suXcIIkwLRdAl=w1653-h879-s-no-gm?authuser=0)
2. Sửa lỗi thực hiện `[Gửi XML4750 - liên thông Hồ sơ sức khỏe SKSS BYT]`: 
![](https://lh3.googleusercontent.com/pw/AP1GczOM2fwwPfsZljSkJO4H8hy6xbsZrIbhthph3Y6bH-x8F-kjHLxcV-3DDQLUfkYgD5gJ24WXo_l-pkFhO-S2KyPpr1PzqQqTca-5WD04trqtuSzSylEcsNYvWqQUpxekCXgq-BiMc-1ttv1oIEBT2P2q=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596#issuecomment-36009 (hdhiswork/YEUCAU#596)

## [v.3.26.0917.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Đồng bộ dữ liệu KCB lên CSDL Ngành Y Tế #830
- ✨:  THỰC HIỆN CHỨC NĂNG GHI NHẬN TRẠNG THÁI GỬI XML
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-ghi-nhan-trang-thai-gui-cong-file-xml.md)
![](https://i.vgy.me/FRgxCh.png)
![](https://i.vgy.me/NKCXeX.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/830

## [v.3.26.0916.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609160-NasDHSolutions.json)</sup></sup></sub>

- ✨: [HospitalAdmin & OTH.Common, OTH.Entity, OTH.Adapter, OTH.XForms, OTH.XForms.v.1.0, HosAdmin, Roo.Exe] Tách CSDL lưu trữ file cập nhật phân hệ ứng dụng độc lập, hỗ trợ cấu hình DB cập nhật qua Coderun EOptionAdmin, giao diện XFrmOptionAdmin, form Quản lý cập nhật XFrmModule, và hỗ trợ nạp gói cập nhật trực tiếp từ file ZIP (chỉ gồm file dll, exe) không cần đóng gói MSI; bổ sung cấu hình BuildZip tự động đóng gói toàn bộ thư mục bin/BuildZip thành file ZIP qua visualstudio-external-tool.js (không chép vào dhlibraries)
- 🐛: Khắc phục lỗi bắt buộc phải build MSI khi đẩy binary lên PostgreSQL; tối ưu hóa connection pool đóng mở an toàn tuyệt đối (Pooling=false); tự động khởi tạo bảng public.pglibs, public.pgexe và bảo đảm kích hoạt đúng public.pgactive khi chọn file zip hoặc đổi phiên bản trong XFrmModule
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📗: current.coderun (EOptionAdmin = 145), fallback {database}_app, public.pgactive, public.pgexe, public.pglibs, public.module
- 📕: Truy cập Hỗ trợ -> Cấu hình tùy chọn quản trị để thiết lập CSDL cập nhật; Form Quản lý cập nhật hỗ trợ chọn file ZIP trực tiếp từ bin/Release hoặc MSI truyền thống; chuyển sang cấu hình BuildZip trên Visual Studio để tự động tạo gói nén ZIP sẵn sàng cập nhật; tự động kích hoạt phiên bản vào public.pgactive trên remote DB phục vụ client tự động cập nhật
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)
![](https://images-worker.tlt28.workers.dev/i/01a0a843-4fb7-72c0-8474-a262bc0afb93)
![](https://images-worker.tlt49.workers.dev/i/01a08a61-d1e5-75ff-ad90-9fd69d25f6f8)
![](https://images-worker.tlt14.workers.dev/i/01a08b33-4103-79d2-9e16-a4c443e701b8)

## [v.3.26.0914.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609141-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tại form xuất dữ liệu XML4750 => Bổ sung menu `"Lấy dữ liệu - Ngoại trú không BHYT"` để load dữ liệu danh sách những bệnh nhân không phải đối tượng BHYT *(thu phí, miễn phí, ...)* hỗ trợ gửi dữ liệu `Hồ sơ SKSS BYT`. Lưu ý: phải chọn loại đối tượng là `"Không BHYT"`.
![](https://lh3.googleusercontent.com/pw/AP1GczNq7TxXWiMR8HHs8LJI9nPnd6_vg1KvyP5LeIy4lJn2wf0nHcfw0e2c_dBT7PiXSjQXcE7ZkRBFmUzeto1o-bwoHI5Kt6mbu1Bgq6fqxxi6aEGjfRyBkJyJnC5e3LeNsCGvU5NBBSMeSKbGf6Ne9LQK=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596#issuecomment-35867 (hdhiswork/YEUCAU#596)

## [v.3.26.0914.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727
- 📕: Fix lỗi hồ sơ gửi cổng thiếu kyQT dẫn đến lỗi kyQT không hợp lệ

## [v.3.26.0911.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609113-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609113-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609113-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin & OTH.Common, OTH.Entity, OTH.Adapter, OTH.XForms, OTH.XForms.v.1.0, HosAdmin, Roo.Exe] Tách CSDL lưu trữ file cập nhật phân hệ ứng dụng độc lập, hỗ trợ cấu hình DB cập nhật qua Coderun EOptionAdmin, giao diện XFrmOptionAdmin, form Quản lý cập nhật XFrmModule, và hỗ trợ nạp gói cập nhật trực tiếp từ file ZIP (chỉ gồm file dll, exe) không cần đóng gói MSI; bổ sung cấu hình BuildZip tự động đóng gói toàn bộ thư mục bin/BuildZip thành file ZIP qua visualstudio-external-tool.js (không chép vào dhlibraries)
- 🐛: Khắc phục lỗi bắt buộc phải build MSI khi đẩy binary lên PostgreSQL; tối ưu hóa connection pool đóng mở an toàn tuyệt đối (Pooling=false); tự động khởi tạo bảng public.pglibs, public.pgexe và bảo đảm kích hoạt đúng public.pgactive khi chọn file zip hoặc đổi phiên bản trong XFrmModule
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/845
- 📗: current.coderun (EOptionAdmin = 145), fallback {database}_app, public.pgactive, public.pgexe, public.pglibs, public.module
- 📕: Truy cập Hỗ trợ -> Cấu hình tùy chọn quản trị để thiết lập CSDL cập nhật; Form Quản lý cập nhật hỗ trợ chọn file ZIP trực tiếp từ bin/Release hoặc MSI truyền thống; chuyển sang cấu hình BuildZip trên Visual Studio để tự động tạo gói nén ZIP sẵn sàng cập nhật; tự động kích hoạt phiên bản vào public.pgactive trên remote DB phục vụ client tự động cập nhật
- Thực hiện theo mô tả [Mô tả bổ sung cấu hình AppUpdate Postgres App tách biệt DB HIS chính](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Mo-ta-bo-sung-cau-hinh-appupdate-postgres-app-tru-db-his-chinh.md)

![](https://images-worker.tlt49.workers.dev/i/01a08a61-d1e5-75ff-ad90-9fd69d25f6f8)
![](https://images-worker.tlt14.workers.dev/i/01a08b33-4103-79d2-9e16-a4c443e701b8)

## [v.3.26.0910.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng tra cứu tiền miễn cùng chi trả theo phụ lục công văn 1839/CNTT-PM #900
- tab Tra cứu tiền MCCT bị che khuất -> đề nghị mỡ rộng form hoặc đưa ra phía tab bệnh nhân để người dùng nhìn thấy.
- Khi tra cứu tiền miễn cùng chi trả báo lỗi 400
![](https://i.vgy.me/mhdkbI.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/900

## [v.3.26.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609090-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung tùy chọn cấu hình trong Form Option BHXH (`XFrmOptionBHXH`) cho phép xác định `MA_DOITUONG_KCB (1.16, 1.17)` theo toàn bộ mã ICD (mặc định) hoặc chỉ theo mã ICD bệnh chính.
- 🐛: [HospitalAdmin & OTH.Adapter] Khắc phục lỗi Cổng BHXH từ chối hồ sơ (BV QDY) do gán mã đối tượng KCB 1.16/1.17 khi bệnh chính không thuộc cấp chuyên môn kỹ thuật 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/911
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/26
- 📕: Mở rộng giao diện cấu hình thông số BHXH tại phân hệ Quản trị hệ thống (HospitalAdmin).
- Thực hiện theo mô tả [TÙY CHỌN XÁC ĐỊNH MÃ ĐỐI TƯỢNG KCB (1.16, 1.17) THEO ICD CHÍNH TRONG FORM OPTION BHXH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-xac-dinh-ma-doi-tuong-kcb-116-117-theo-icd-chinh.md)
  ![](https://images-worker.tlt22.workers.dev/i/01a080ee-1446-74e7-91b0-f92d16f8247e)
- 🐛: Chỉnh lỗi không gửi được hồ sơ  XML
![](https://images-worker.tlt46.workers.dev/i/01a0858d-dfb2-79dd-95fd-5fbb7fdff720)

## [v.3.26.0908.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609082-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Bổ sung tùy chọn cấu hình trong Form Option BHXH (`XFrmOptionBHXH`) cho phép xác định `MA_DOITUONG_KCB (1.16, 1.17)` theo toàn bộ mã ICD (mặc định) hoặc chỉ theo mã ICD bệnh chính.
- 🐛: [HospitalAdmin & OTH.Adapter] Khắc phục lỗi Cổng BHXH từ chối hồ sơ (BV QDY) do gán mã đối tượng KCB 1.16/1.17 khi bệnh chính không thuộc cấp chuyên môn kỹ thuật 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/911
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/26
- 📕: Mở rộng giao diện cấu hình thông số BHXH tại phân hệ Quản trị hệ thống (HospitalAdmin).
- Thực hiện theo mô tả [TÙY CHỌN XÁC ĐỊNH MÃ ĐỐI TƯỢNG KCB (1.16, 1.17) THEO ICD CHÍNH TRONG FORM OPTION BHXH](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Mo-ta-xac-dinh-ma-doi-tuong-kcb-116-117-theo-icd-chinh.md)
  ![](https://images-worker.tlt22.workers.dev/i/01a080ee-1446-74e7-91b0-f92d16f8247e)

## [v.3.26.0908.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609081-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin & HosHrm] Mở rộng nhập liệu và quản lý thẻ BHYT 17 ký tự (mã định danh CCCD) trên FrmDangKyBH (HosHrm): mở rộng MaxLength txtBH6 từ 5 lên 7 ký tự (2+1+2+2+3+7 = 17 ký tự), cập nhật split_BH() tự động phát hiện mã thẻ 15 hoặc 17 ký tự, đảm bảo tương thích ngược 100% với thẻ 15 ký tự cũ.
- 🐛: [HospitalAdmin & HosHrm] Khắc phục tình trạng cắt cụt 2 ký tự cuối khi tiếp nhận thẻ BHYT định danh 17 ký tự trong phân hệ nhân sự / đăng ký hành chính.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/909
- ☑: https://i.dh-his.com/tolaptrinh-ai/loi/issues/25
- Thực hiện theo mô tả [MỞ RỘNG HỖ TRỢ MÃ THẺ BHYT 17 KÝ TỰ (CCCD/ĐDCN)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Thong-mo-ta-Mo-rong-ho-tro-ma-the-BHYT-17-ky-tu-CCCD.md)
- 📗: current.psdangky, current.benhan, current.thebhyt
- 📕: Quản trị hệ thống / Tiếp nhận đăng ký BHYT (FrmDangKyBH - HosHrm).

![](https://images-worker.tlt40.workers.dev/i/01a07f0f-6a88-75df-9d3f-5519df9a8612)
![](https://images-worker.tlt37.workers.dev/i/01a07f15-70bd-7b34-a6d6-b5aa1e3a1fa7)
![](https://images-worker.tlt33.workers.dev/i/01a07f11-332c-7292-8740-11ad3b851c5f)

## [v.3.26.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Đồng bộ dữ liệu Hồ sơ sức khỏe nhằm tạo lập cơ sở dữ liệu dùng chung ngành Y tế (Theo Quyết định 831) #847
- ✨: Bổ sung cấu hình gửi cổng KSK - theo quyết định 831
![](https://i.vgy.me/aON1Z2.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/847

## [v.3.26.0907.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609071-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Số ngày điều trị trên form chỉ định CLS Prescription và Mô tả ma_loai_kcb_QD1804: MA_LOAI_KCB = 02 và 08 thiếu cách lấy SO_NGAY_DTRI #986

	+ Cập nhật:

	Fix lỗi BA_NGOAITRU không lấy được SO_NGAY_DTI khi MA_LOAI_KCB = '08'

	![](https://i.vgy.me/qjnFBz.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/986
<<<<<<< HEAD

## [v.3.26.0907.0]()
- 🐛: LỖI - Số ngày điều trị trên form chỉ định CLS Prescription và Mô tả ma_loai_kcb_QD1804: MA_LOAI_KCB = 02 và 08 thiếu cách lấy SO_NGAY_DTRI #986

	+ Cập nhật:

	Fix lỗi BA_NGOAITRU không lấy được SO_NGAY_DTI khi MA_LOAI_KCB = '08'

	![](https://i.vgy.me/qjnFBz.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/986
=======

## [v.3.26.0905.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609050-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin & HosAdmin] Tích hợp `LibraryApp.ClsBanQuyen.ApplyMainForm` tại `FrmMain_Load` (trước khi đăng nhập) và `ApplyChildForm` trong constructor của `FrmHome`, tự động đổi tiêu đề thành `DH.HIS Admin` (loại bỏ tiền tố DHG trên tab Home), nạp ảnh nền `background_dh.png` ngay từ bước khởi động ban đầu, cập nhật bản quyền DH và tự động quét ẩn nhóm Trợ giúp (expMain.Groups["Trogiup"]) khi `DHHIS_BANQUYEN=1`.
- 🐛: Khắc phục việc menu Trợ giúp chưa bị ẩn trên Janus ExplorerBar và ảnh nền FrmHome phải đợi sau khi đăng nhập mới hiển thị.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34
- 📗: Độc lập 100% CSDL PostgreSQL, không dùng `current.system`.
- 📕: Thực hiện theo mô tả [Bổ sung key chức năng riêng quản lý nâng cấp version DHG.Hospital thành DH.HIS](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHUC-NANG-RIENG/DUAN34_NangCap_Version_DHHIS_BanQuyen.md).
![](https://images-worker.tlt01.workers.dev/i/01a06f07-da9f-736c-9be6-dfa792a126f6)

## [v.3.26.0904.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Đồng bộ dữ liệu Hồ sơ sức khỏe nhằm tạo lập cơ sở dữ liệu dùng chung ngành Y tế (Theo Quyết định 831) #847
- 🐛: Bổ sung thêm cấu hình gửi cổng Vĩnh Long
![](https://i.vgy.me/z7dOjd.png)
![](https://i.vgy.me/EtR6ak.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/847

## [v.3.26.0903.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609030-NasDHSolutions.json)</sup></sup></sub>
- ✨: [HospitalAdmin & HosAdmin, DH.PublicCLS] Bổ sung và đồng bộ module cấu hình hệ thống PACS đa đối tác (EOptionPACS): hỗ trợ thiết lập tham số kết nối API REST / HL7, kiểm tra thông tuyến, chuẩn hóa 9 chủng loại máy OBR-24 (CT, MR, DX, US, ES, ED, ECG, EEG, OT) và luồng bác sĩ chỉ định đồng bộ cho Diagnose và toàn hệ thống.
- 🐛: [HospitalAdmin & DH.PublicCLS] Khắc phục triệt để lỗi thiếu ORC-12.3 (Tên bác sĩ chỉ định) và sai mã loại máy OBR-24 khi gửi ECO PACS; bảo đảm tương thích dữ liệu cấu hình giữa HosAdmin và Diagnose.
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
  https://i.dh-his.com/hdhiswork/DUAN/issues/38
- 📗: [HosAdmin & DH.PublicCLS] Đọc và cập nhật chuỗi JSON cấu hình EOptionPACS qua bảng current.coderun và lưu vết bản tin vào current.pacs_message_log.
- 📕: [HospitalAdmin & HosAdmin] Vào menu Tiện ích -> Chọn "Cấu hình kết nối Hệ thống PACS" (form XFrmOptionPACS) để thiết lập và kiểm tra thông tuyến các kết nối PACS.
  ![](https://images-worker.tlt29.workers.dev/i/01a06521-0f49-766d-a0d2-512ddf2abcfb)
  ![](https://images-worker.tlt06.workers.dev/i/01a0651f-b86b-798b-bcd7-1afb8645bea0)

## [v.3.26.0902.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609021-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện theo Mô tả: [DH-PACS/mota-thaydoi-hethong-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/mota-thaydoi-hethong-pacs.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ![](https://images-worker.tlt05.workers.dev/i/01a06134-19aa-701e-b8e7-6c016db36387)
- ![](https://images-worker.tlt02.workers.dev/i/01a06133-9dfb-70c2-a544-ae578def98bd)
- ![](https://images-worker.tlt09.workers.dev/i/01a06132-e5fa-71ba-b588-24434263473d)
- ![](https://images-worker.tlt10.workers.dev/i/01a06132-80b4-768c-8224-25f3870f2857)
- ![](https://images-worker.tlt07.workers.dev/i/01a06147-67f9-7120-9bee-a0f18971e819)

## [v.3.26.0902.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32609020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML 3176 mã loại KCB 02 bệnh án ngoại trú ngày không lấy được thông tin Quá trình bệnh lý (BV Ô Môn) #984
	
	+ Cập nhật: Admin

	+ Nguyên nhân: BANT ngày chưa lấy thông tin từ current.tongketba --> bổ sung lấy thông tin cho BANT ngày

	![](https://i.vgy.me/UnvhzZ.png)

	
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/984

## [v.3.26.0831.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608311-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm chức năng gửi dữ liệu KSK bằng API theo phụ lục 2 QĐ 2062/QĐ-BYT #884
- ✨: Bổ sung thêm các cấu hình gửi cổng dữ liệu KSK TT25
![](https://i.vgy.me/JciYyZ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/884

## [v.3.26.0831.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm chức năng gửi dữ liệu KSK bằng API theo phụ lục 2 QĐ 2062/QĐ-BYT #884
- ✨: Bổ sung cấu hình gửi cổng dữ liệu KSK TT25
![](https://i.vgy.me/HDxLfU.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/884

## [v.3.26.0828.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608281-NasDHSolutions.json)</sup></sup></sub>
- ✨: Xây dựng toàn bộ core framework tích hợp PACS Đa đối tác trong namespace DH.PublicCLS.Pacs gồm Models (HisPacsPatient, HisPacsEncounter, HisPacsItem, HisPacsOrder, HisPacsCancelRequest, HisPacsResult, PacsSendResponse, HisPacsCatalogService), Interfaces (IPacsProvider, IPacsIntegrationService), Transport (PacsHttpClient, PacsAuditLogger), Providers (VietradJsonPacsProvider, VietradFhirPacsProvider, EcoHl7JsonPacsProvider, LegacyPacsProviders), Factory và Services (PacsProviderFactory, PacsLegacyDispatcher, PacsIntegrationService).
- 🐛: Loại bỏ phụ thuộc cứng vào từng mã bệnh viện, chuẩn hóa xử lý lỗi, retry tự động và ghi nhận nhật ký chi tiết hai chiều HIS <-> PACS.
- 📗: Ghi log giao tiếp hai chiều vào bảng current.pacs_message_log; cập nhật trạng thái kết quả, bác sĩ đọc và link xem ảnh vào bảng current.chidinhcls.
- 📕: Thực hiện quy trình gửi chỉ định CĐHA sang PACS, hủy chỉ định, đồng bộ thông tin bệnh nhân, tiếp nhận kết quả từ PACS và sinh link mở Viewer trực tiếp cho bác sĩ.
- ✨: Thực hiện theo Mô tả: [DH-PACS/mota-thaydoi-hethong-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/mota-thaydoi-hethong-pacs.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ![](https://images-worker.tlt20.workers.dev/i/01a0461d-7241-703b-b11a-c15bea4c9f16)
- ![](https://images-worker.tlt25.workers.dev/i/01a045f1-a1eb-72cd-bcc1-d50fddaee223)
- ![](https://images-worker.tlt23.workers.dev/i/01a04658-449d-745d-8542-ec9d01aa117b)

## [v.3.26.0828.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung menu `Cấu hình kết nối Hệ thống PACS` (mnuOptionPACS) trong menu Tiện ích (ngay phía dưới menu `Cập nhật Hạn sử dụng chức năng riêng`) trong HosAdmin.FrmMain để mở form XFrmOptionPACS cấu hình kết nối và tham số tích hợp PACS đa đối tác (VIETRAD / ECO / Legacy).
- 📕: Vào menu Tiện ích -> Chọn `Cấu hình kết nối Hệ thống PACS` để thực hiện quản trị, thiết lập các tham số kết nối API REST / HL7 và kiểm tra thông tuyến đối tác PACS.
- ✨: Thực hiện theo Mô tả: [DH-PACS/mota-thaydoi-hethong-pacs.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DH-PACS/mota-thaydoi-hethong-pacs.md)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/39
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/38
- ![](https://images-worker.tlt20.workers.dev/i/01a0461d-7241-703b-b11a-c15bea4c9f16)
- ![](https://images-worker.tlt25.workers.dev/i/01a045f1-a1eb-72cd-bcc1-d50fddaee223)
- ![](https://images-worker.tlt23.workers.dev/i/01a04658-449d-745d-8542-ec9d01aa117b)

## [v.3.26.0826.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
- 🐛: Ngày y lệnh chỉ nhận ký tự số và >= 12 ký tự
![](https://i.vgy.me/c1xTPm.png)
- 🐛: Khi nhập thông tin và chọn bỏ qua phần mềm vẫn giữ thông tin hiện tại đã nhập
![](https://i.vgy.me/KCfx8l.gif)
- 🐛: Khi điều chỉnh thông tin -> thực hiện lưu phần mềm load lại thông tin của bệnh nhân đầu tiên -> fix hiện đúng thông tin bệnh nhân đang thực hiện chỉnh
![](https://i.vgy.me/7VLzV0.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0826.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
- 🐛: Cho phép để trống STT trong bảng XML do khi chỉnh thông tin ở XML 1 thì cổng BH trả về file excel không có STT trong bảng XML và xuất XML cũng không cần thông tin này
- 🐛: Vẫn còn lỗi không chỉnh được ngày y lệnh 
![](https://i.vgy.me/r2XwgA.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0824.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng kiểm tra thông tuyến => Sửa lỗi form hiệu chỉnh thông tin bệnh nhân sau khi kiểm tra thông tuyến/lưu: ghi nhận sai họ tên, giới tính, ngày kết thúc thẻ, ngày đủ 5 năm, ...
![](https://lh3.googleusercontent.com/pw/AP1GczMFhQPdiIPPPeE0S57bY9D6_YI0EaGCC_JHBjid3Oq7RhSljn2GRx-ehxeM5q50PJWl2SM_wzRvbk4LNSAhkWvnWICtfXrcm6SNh3JXCJBC2w_mysJYVrMIYGvJFpnhdMdJ5V__R3UjWO_y4TgQFBeu=w1553-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOR97da7W744vwD8Iwm4kc9xNFWq64X4GKN_eTpc6wCfdOTKulXgOZx510ukfJ1lwi66Vl9LfhLN8oJmqG0_nobMTCsDWgKuORBkRqqbom_uoXWE4TBoed1J4KQXmOpjFb8efBxKj6dECcZhS8RTr8t=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33724 (hdhiswork/YEUCAU#862)

## [v.3.26.0822.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608221-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
- 🐛: XML lấy tên người lập biểu thiếu khoản trắng, nên lấy họ lót không chức danh thay cho họ lót
![](https://i.vgy.me/1ntJA5.png)
- 🐛: Chỉnh được ngày y lệnh chỉnh nhưng lưu lại không được
![](https://i.vgy.me/U6JbiU.png)
- 🐛: Số bảng, số TT khi bỏ trống bấm chuột chổ khác cũng bị treo phần mềm
- ✨: Khi import từ file excel , dựa vào `ma_lk` để ưu tiên lấy các trường `ma_bn`, `ho_ten`, `ngay_vao`, `ngay_ra`, `ma_the_bhyt`. Trường hợp dữ liệu không có thì mới lấy từ file excel
![](https://i.vgy.me/d7CWwO.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0822.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật chức năng kiểm tra thông tuyến => Form hiệu chỉnh thông tin bệnh nhân: Khi thực hiện hiệu chỉnh => Cho phép kiểm tra thông tuyến: Bỏ ràng buộc phải có thông tin mã đối tượng, nếu có thì chỉ áp dụng cho đối tượng BHYT. Nếu chưa có đối tượng, sau khi kiểm tra thông tuyến sẽ gán giá trị mặc định cho đối tượng (phụ thuộc vào mã thẻ).
![](https://lh3.googleusercontent.com/pw/AP1GczMjhc6_zE5jq2PAxlGxKaM1M-cR9iN-ia75rm_OOI7P2YYnk7nDIlZsCMIwKmXv3HrvPjqFqPhRgsiWGNhTqpDgspIPvBZNSagSEje-seS2sTkyZT7BiTPcs6scfTa-bCh7mc3GhaQZePg7nIfkgoQ4=w1529-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMYmJpeOR9NeywLrs5oYO_YLbakEzwQFShx2ckWooK3T-gdI5y0PkhQIP340f_jT1FHb-zCVijpYjxHAJQ1MJWBbIVCPQg1MM6ngvdl6NlVus5H3b9mhgBfyNG1k2l5BR_Bg1yR068--E-YfJU7ZdZ3=w1529-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMpxYMSiFbYCgHSf4WTClOIMYKrkIPR2icmDKdw8_viD_0dVZbvGsMX8cpz3Ww96iAcJxFBSK5brV667KyvbM8CKnzjhPd6s152dX8jd2nOEUDTv54vAMaj7i1FhXDyAl2ECZYIS1vEg9WvCPmKmG2g=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-33587 (hdhiswork/YEUCAU#862)

## [v.3.26.0820.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608201-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - THỰC HIỆN BỔ SUNG PHIẾU CHĂM SÓC CẤP 1-2-3
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- 📕: Bổ sung nút xoá nếu người dùng không muốn cấu hình danh mục cho Chẩn đoán điều dưỡng

![](https://i.vgy.me/dY0s7B.png)

## [v.3.26.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - XML3176 BANT đợt lấy mã bệnh kèm theo cấu hình lấy chẩn đoán ra viện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/885
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/BO_SUNG_OPTION_BHXH_LAY_CHAN_DOAN_BANT_DOT.md
- 📕: Bổ sung option lấy chẩn đoán kèm theo và chẩn đoán ra viện khi xuất XML và xử lý theo option khi xuất XML1

![](https://i.vgy.me/YcePKl.png)

## [v.3.26.0819.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608192-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - THỰC HIỆN BỔ SUNG PHIẾU CHĂM SÓC CẤP 1-2-3
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/891
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONGTU32/PHIEU_CHAM_SOC_CAP_1_23_TT32.md
- 📕: Bổ Form Option cấu hình chung cho các biểu mẫu, bổ sung option cấu hình phiếu chăm sóc

![](https://i.vgy.me/dFUOIZ.png)

## [v.3.26.0819.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608191-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình và load dữ liệu `XML4750/XML3176` `bang1.ngay_vao_noi_tru` theo `bang1.ma_loai_kcb là 05 hoặc 08` theo mô tả: [XML130/QD3176/bang1.ngay_vao_noi_tru.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/bang1.ngay_vao_noi_tru.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPMcYCr1LPmJmGqWRsZollI8tD93FlSGiwsTIqWimrhr0TxEHwhsKeoGC_VExviZny5ubUh5u8_IqhPNYaXsOIn9BHnmtOtnpu3Xxswc8HURf6no9i004nOURUkbGqM_OHq7jvbc2oxypO_HRXEZv2X=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPy7DKJxeeL23ICtX91dnnpk8rHXJLIkv-m1rY6noxowcLvHaQdxZQoT1yUXZkBh6Qt5DW12EzxieIXjqSVs5q9SaHLhlGKxrIfzPLRlrUbki1Fb6CMhbaRTfFLDBL3eFddIwAkAm4XMxmg_3qoIPEN=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPI07rkWYwhrFa8k3jK6ayX0Tno0u5k82v-buG3g3dlzYBBfoBrAuCEi_3V2P8_iXp3HPVSsMbp8vpxSqO6KOdTMF-CSvEGvwpw0vsYx3TAShJ9il9FiCFzAz-mEYjdAGwpMn7-O4d0swL_jKxsOsEP=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/882#issuecomment-33248 (hdhiswork/YEUCAU#882)

## [v.3.26.0819.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608190-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
- ✨: Yêu cầu xây dựng chức năng nhập từ file excel
![](https://i.vgy.me/RMV6me.png)
- 🐛: Fix lỗi khi gửi cổng mẫu 09/BH
- 🐛: Khi phần mềm hiện bất kỳ cảnh báo thiếu dữ liệu nào thì dù nhập bất kỳ thông tin gì cũng báo lỗi dấu X đỏ và khóa form không cho thao tác
![](https://files.catbox.moe/p22yex.gif)
- 🐛: Cho phép để trống XML1_ID
![](https://files.catbox.moe/ftws70.png)
- 🐛: Cho phép chỉnh ngày y lệnh
![](https://i.vgy.me/xvTVOk.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0814.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608141-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ công văn 2746/BHXH-CNTT sử dụng ĐDCN/CCCD thay thế mã số BHXH - Hệ thống thông tin giám định BHYT. Bổ sung chức năng cấu hình `[Sử dụng mã kiểm tra thông tuyến cổng BHYT]` theo mô tả [BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md). Lưu ý: hiện tại test trên cổng đào tạo => cổng chưa cập nhật.
![](https://lh3.googleusercontent.com/pw/AP1GczPK7T-jgKgMibDneH2zJXWJqZxLurYKGwNHpkjVT9ynUu99TC1GxN6pHgPQVNNcqKCvQEXPSWNI9QoEZnq5JyApq58WDHNewC-0AqHFt9QfkV8iB3buBezs1QEuh1MBAVfw_wAFHlRL3BTqKirLhdKk=w1651-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOoABq7MlhxSEmP1QpK7nIR0dLORBu9Z_AhsFOWk1a0BrAmKjZTTgZMSVuHAjTdNyPqPZQEiLDFGteqoCntwetWPnVXxQcYnKdxpNLSS4LSSvfo285beACBr4cRKPYy9fzsRk2CWmMrRGKi0NUjyMh_=w1452-h826-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-32791 (hdhiswork/YEUCAU#862)

## [v.3.26.0814.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ công văn 2746/BHXH-CNTT sử dụng ĐDCN/CCCD thay thế mã số BHXH - Hệ thống thông tin giám định BHYT. Bổ sung chức năng cấu hình `[Sử dụng mã kiểm tra thông tuyến cổng BHYT]` theo mô tả [BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Ma-kiem-tra-thong-tuyen-cong-BHYT.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOQmLQEUhnK-BpGywV8qcYIUU0XjutSnykxz-KckfMADQ0wgllLKOdINRQDY2PJpNFaNoIhQuJLI5UKhe1QM6du1LkByH_-0KoCD_ORyqq4ps79zaRKlpucMwPBGDW_nUznUfGHUq03jDP4Q0zcga_3=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/862#issuecomment-32791 (hdhiswork/YEUCAU#862)

## [v.3.26.0811.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Admin, Reports thêm dữ liệu vào 6 bảng danh mục theo thông tư 12 (BV QDY) #951
	- Bảng 1:
	
	![](https://i.vgy.me/L8Wxw7.png)
	![](https://i.vgy.me/t1U36q.png)
	
	- Bảng 2:
	
	![](https://i.vgy.me/9OIzh0.png)
	![](https://i.vgy.me/AiXITP.png)
	
	- Bảng 3:
	
	![](https://i.vgy.me/GTr07D.png)

	- Bảng 4:
	
	![]https://i.vgy.me/vkGDqK.png)
	![](https://i.vgy.me/u3V1FC.png)

	- Bảng 5:

	![](https://i.vgy.me/CsJkDd.png)
	![](https://i.vgy.me/edOxhx.png)

	- Bảng 6:

	![](https://i.vgy.me/dFePtV.png)
	![](https://i.vgy.me/8822is.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/951
<<<<<<< HEAD

## [v.3.26.0811.0]()
﻿- ✨: Lỗi - Admin, Reports thêm dữ liệu vào 6 bảng danh mục theo thông tư 12 (BV QDY) #951
	- Bảng 1:
	
	![](https://i.vgy.me/L8Wxw7.png)
	![](https://i.vgy.me/t1U36q.png)
	
	- Bảng 2:
	
	![](https://i.vgy.me/9OIzh0.png)
	![](https://i.vgy.me/AiXITP.png)
	
	- Bảng 3:
	
	![](https://i.vgy.me/GTr07D.png)

	- Bảng 4:
	
	![]https://i.vgy.me/vkGDqK.png)
	![](https://i.vgy.me/u3V1FC.png)

	- Bảng 5:

	![](https://i.vgy.me/CsJkDd.png)
	![](https://i.vgy.me/edOxhx.png)

	- Bảng 6:

	![](https://i.vgy.me/dFePtV.png)
	![](https://i.vgy.me/8822is.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/951
=======

## [v.3.26.0810.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608100-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML4750/XML3175 `bang3.NGAY_KQ` lấy sai giờ trả kết quả.
![](https://lh3.googleusercontent.com/pw/AP1GczNZuEVEcnlaX0nFPuw9244OJGJBD_SHp-_ga2R6a4Gn3Zk6txUT4eHKylw_U11bYM6Uuq2R-0ZDrpT4kf0Zz1NJpISg9sPnGToVDHS9S5Wz3DwRJUUAxXtullL7az69428JRBf6rfwX-qSAc_im2yfh=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/952#issuecomment-31851

## [v.3.26.0806.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- 🐛: Fix - file xml đã ký số gửi cổng báo lỗi `ký sai, file gốc có thể đã bị chỉnh sửa`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0805.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32608050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: XML 09/BH hiện tại gửi cổng báo lỗi sai thẻ MA_CO_SO_KCB (Do cổng điều chỉnh tên thẻ):
![](https://i.vgy.me/Yx5yMT.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0731.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607310-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin: Thông tư 12 lỗi không thêm được dữ liệu từ danh mục
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/940
- 📕: Sai logic khi kiểm tra trường hợp chọn dòng đang chọn hoặc chọn theo danh sách gây ra lỗi
- 📕: Sửa lại điều kiện nếu chọn theo danh sách thì lấy theo danh sách đã chọn hoặc nếu không check chọn và đồng ý sẽ lấy dòng đang chọn trả về

![](https://i.vgy.me/QFlXA6.gif)

## [v.3.26.0729.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607290-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML cột `ma_loai_kcb`
1. BN có BANT đợt khám bệnh thuộc phụ lục I, có toa thuốc, không có CLS trừ công khám => ma_loai_kcb = 05. (Hiện tại phần mềm ghi nhận ma_loai_kcb = 02)
![](https://lh3.googleusercontent.com/pw/AP1GczPOti77N8jbpENFMuWaSB4skAxd0_Rwiii87xMlIFZ_oV5mJrLhAyBmhGGqbhIhzEqe3rlouJNrepuUkoHMwu9uwze1SzQijmCxuzP0WhKaajmyfHgcQU7xCluditsqnyKUjjXzGoJFV1EbTt6h9jzs=w1555-h879-s-no-gm?authuser=0)
2. BN có BANT đợt khám bệnh thuộc phụ lục I, có hoặc không toa thuốc, có CLS khác công khám => ma_loai_kcb = 08 (Hiện tại phần mềm ghi nhận ma_loai_kcb = 02)
![](https://lh3.googleusercontent.com/pw/AP1GczPrclyZ8FPZ4TVhR0yjqq8qePKvWRoe-ErTusr1K8Pzw1OplZu33JtCNJpVhPG_nfnRv689vuBs59euvVcC245zjr4rSbLsLvguz-2ihW9IgqkP3qGoP2augJtnRZDdrDt8iN-NA-QZAJ-PHmvT-e8j=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31482

## [v.3.26.0728.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607280-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung xuất ma_loai_kcb theo cập nhật mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md): 
![](https://lh3.googleusercontent.com/pw/AP1GczOa0AWjFF78unZDpPPcSXkectC30WoyPUhy3kOdG7bU_91Jr_aFgIdB0yuKTG7O6l0ihxO6poQq3skkA5VnPfEFg9BoIMWZeMuIpW6jKcYfRHJghzFM88hMuEVdA-_ywIsqhjepVmqClSgePepXDjG4=w1025-h837-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN68_UmJiyuPSWhsM6ACxTF_7OvO3mjwPk912ETBaGVL4M41oF9hf_5kHEx3CQ26uGzVidXtntmqsuHNGcpWnmHbcGS1GZJocwwmNfGyQ7Q183-Hu5yoGdjMInrb56IhiU3Fw_LXI6WGJuEBQuSD6QQ=w1028-h555-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNaFOCXcFohOr5kyC_z_n6AuRObYQyQ_QvvmrZMHNNDZRcYFHXqxmfN9TgeQzF2IVhUk7x161N6rNwlAjy9esYHwNjJwbHn9rZonfNjReYarB8nat5bKsOYjTy4y3matxVKWSZ7wikvBEwrNu25HE5j=w1554-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31428

## [v.3.26.0723.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607231-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật cách tính mức hưởng khi xuất XML đối với người bệnh bệnh án ngoại trú theo mô tả: [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNg8SjTo5N5ju8W1O73C6DXgSi7tEm4tgTawvHpCpPfKSdMdl48NRoHhb6nc5Ox1kqxuJOJmxSR3KC-b5MN0byKRyvfZRNJiDEmuskpimlcW4cx-dCv7o4JpGXLNB0BYBcfBGieT-XuromB8Qzjvk-Y=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOClubb2ZiyJ5Zt-iScibElpXumHM-q204ZZL-QiZ39eYT82CtcVQ6rvVWwpWJ6jzBTVRaXoWKoU9wu9WmdRbK5nIked_IFymQjJVNaMBVcwqXQkwpJp6j7hywGxaazXzQEl-LAg0FE2JGZewrxkAhK=w1555-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPoCXu4xtcxhSLjejbw9sTNDsz-5lVrs-73EsmZI6AU6y641PIVHmoMziMi9WiM6QDkguWhUwS_CYR_diotl_KrY3PfZnQ61NMNbMdnBgwFuPTxgnA9ZcPoBIO8OQMlq91UYghDy4e0pkvy-umsGp3q=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/852#issuecomment-31238

## [v.3.26.0723.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu - Cấp key HIS và Buiding các module triển khai cho Phòng khám đa khoa Thánh Tâm (TP. HCM (tỉnh Bình Dương cũ))- Yêu
- ✨:  ***Bổ sung key theo Hợp đồng: `74167`.***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/851#issuecomment-31292

## [v.3.26.0722.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607220-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật
1. Thay đổi menu `Danh mục Mã loại KCB - XML (ma_loai_kcb)`
![](https://lh3.googleusercontent.com/pw/AP1GczNjQ37LBFKzYVx4hsZIlDJG0gpTQxdGGE0gtECqGy-VmnVRN--r2SKkqWff71x_KPacZ6FIl4GsuzO-ryyTMR0KP-pRzC4ZrATUQlthIi8GMgs-eAfWys843QIAis2jd8QeNjihFIzh0TTnqTzLlWei=w1078-h563-s-no-gm?authuser=0)
2. Bổ sung nút `Danh mục Mã loại KCB - XML (ma_loai_kcb)`
![](https://lh3.googleusercontent.com/pw/AP1GczNQaywCjkdc0U-N36at3QskqOB5XVop8a3znUuN2Bc-dGoLC7jQ0f7LQ6U5aV9onaknes4dxk6fhiXE4mHpmLI0ztQxmvrwCplD07KZh9Jbsmq1xQrz-SfHoEJh0i1g1tEeICR_gcQACtvV6-BAtJIE=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31236

## [v.3.26.0721.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607211-NasDHSolutions.json)</sup></sup></sub>

- ✨: Xuất dữ liệu XML ma_loai_kcb theo mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMYCP5XTSV4X6YPWI8I5Md_65BN9IPKPgpADRQmYSjR90eUsUW3JIeNgjPxILvDis_9BkLh0sCe73a7h00B1zpLxZ9RAhpCP2pHbaSzBV2Ji6TwQEOkYqJfoCqhKNw-ondO6ibrg3W95HhBz0WYRpvk=w1555-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31029

## [v.3.26.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607210-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng cấu hình và danh mục loại KCB theo mô tả [XML130/QD4570/ma_loai_kcb_QD1804.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb_QD1804.md).
1. Bổ sung cấu hình ngày áp dụng Quyết định 1804/QĐ-BYT.
![](https://lh3.googleusercontent.com/pw/AP1GczMXbQgoxH-I1E49dFK9i0l_IRVAcyk3TcoVCJbblkBFV-rnr_Fn_I_RlVb39W683z-U61Y1XxwySCsODUGPGn-XnLXFZByXs9MfIWxzrpg1oPeP9gDa7uTy1gBoIPOQ3kFeViPRog4lLGA6UxWJnzsS=w1658-h879-s-no-gm?authuser=0)
2. Bổ sung danh mục loại KCB.
![](https://lh3.googleusercontent.com/pw/AP1GczPvm55aV3ziCO_rxHAXlFfauSAsMTODi4yLLAB_V3kZPQ1KUeRhTU6cm2A5t2MLuFn0udoctk51dVcn7e0Q5rwmc3BrhBX90nrg2RWAlDQd5LOyc07-l_yMoi_sPiq_y7rEwjS0KA0w2WoHBYyG_3kJ=w1061-h583-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNFvHSWzViiSEtCzgu_S-GinvTamCSXhxjvjVcLPs4fWaHGAPL0KwdUmQYIZDDMLENm7LiZldwr_ASs2bApObWgN-5KVpj0--9it8UJ9BroFzAg_tMLh9IBjWjyuGpm29rR3oMOjr_T-NzX-C2QwZVk=w1221-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/839#issuecomment-31029

## [v.3.26.0715.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng chỉnh chẩn đoán đối với bệnh án nội trú và bệnh án ngoại trú (BV Quận 12) #834
	- Fix lỗi chỉ hiển thị 1 mã ICD

	![](https://i.vgy.me/KRbLb3.gif)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/834

## [v.3.26.0714.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607142-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng chỉnh chẩn đoán đối với bệnh án nội trú và bệnh án ngoại trú (BV Quận 12) #834
	- Mãi ICD cũ: lấy toàn bộ, bao gồm ICD đã xóa

	![](https://i.vgy.me/lneh0I.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/834

## [v.3.26.0714.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng chỉnh chẩn đoán đối với bệnh án nội trú và bệnh án ngoại trú (BV Quận 12) #834
	- Fix lỗi không cập nhật chungtu

	- Chuyển E78 sang E78.7

	![](https://i.vgy.me/cPIn3V.png)
	![](https://i.vgy.me/D2D9St.png)

	Check chọn tất: chuyển tất cả bệnh nhân có trong danh sách

	- Chuyển J44.1 sang J44.9

	![](https://i.vgy.me/ZCtwIS.png)
	![](https://i.vgy.me/1Y7uwo.png)

	- Trường hợp không thay thế được tên bệnh: người dùng có thể đã thay đổi tên bệnh khi chỉ định --> khi đối chiếu tên bệnh không khớp, nên không thay thế được

	![](https://i.vgy.me/Hwjw3O.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/834

## [v.3.26.0714.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607140-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu: Đồng bộ dữ liệu KCB lên CSDL Ngành Y Tế- Yêu
- ✨:  ***Thêm option cấu hình gửi dữ liệu SYT Vĩnh Long.***
- ✨:  ***Thay đổi cách tổ chức giao diện đối với các thông số kết nối tới hệ thống bên ngoài theo dạng Tab quản lý.***
- ✨:  ***Thêm chức năng gửi hồ sơ lên SYT Vĩnh Long.***
![](https://zbzmkkizcbbvkjszwlbz.storage.supabase.co/storage/v1/object/public/o6s22.0121k/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h17p43.635.png)
![](https://deggavwnuhuivxjcccbl.storage.supabase.co/storage/v1/object/public/othau25.05/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h17p32.513.png)
![](https://nxgwivvwptepiotfhfja.storage.supabase.co/storage/v1/object/public/o25.8plus.0424/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h33p58.368.png)
![](https://htufsdhcxkdtrxdzvvjw.storage.supabase.co/storage/v1/object/public/o6s21.1231g/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-14-08h59p54.622.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/830#issuecomment-30746

## [v.3.26.0713.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Sử dụng UserControl `MaMayControl` cho phép chọn nhiều mã máy khi thực hiện CLS/TT/PT. Hỗ trợ xuất XML theo nhiều mã máy.
![](https://lh3.googleusercontent.com/pw/AP1GczMUKP9wfiT0u17bkprQXhuhdWdDwzLO6j8FzehyQtFM6AZ7mduluBq0M-6vIZgG9nIdwN6pwuzREvRAF7fdIUM6kPNMNbxDU5d2bYJm2mrOaowoTw6Qf6RAdScHHo6_BwADbBfPiscrrQhwMDiX9wt9=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/706#issuecomment-30270

## [v.3.26.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607130-NasDHSolutions.json)</sup></sup></sub>
- ✨:  cầu - Kết nối Hệ thống thông tin lĩnh vực sức khỏe bà mẹ - trẻ em, sức khỏe sinh sản (SKBMTE/SKSS)- Yêu
- ✨:  *** Thêm cấu hình gửi dữ liệu.*** 
![](https://fjegkdsbbtdmikvgejxj.storage.supabase.co/storage/v1/object/public/doanonghien/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-14h48p09.176.png)
![](https://ycdtffavntbzqzhzgtds.storage.supabase.co/storage/v1/object/public/tuyethoai625/public-bucket-proxy/DESKTOP-281KMLH-explorer-2026-07-13-14h55p32.930.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/596

## [v.3.26.0710.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607100-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Báo cáo Phẫu thuật/Thủ thuật bổ sung chi tiết theo ekip #805
	- Bổ sung VANHANH vào danh mục công việc phẫu thuật - thủ thuật

	![](https://i.vgy.me/wxJVv6.png)
	![](https://i.vgy.me/rp91FL.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/805

## [v.3.26.0709.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607092-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng chỉnh chẩn đoán đối với bệnh án nội trú và bệnh án ngoại trú (BV Quận 12) #834
	- Cập nhật chức năng:
	- Menu:

	![](https://i.vgy.me/eOFiwW.png)

	- Test chuyển E78.9 sang K10

	![]https://i.vgy.me/DXhwsZ.png)

	Check chọn tất: chuyển tất cả bệnh nhân có trong danh sách

	- Nhật ký:

	![](https://i.vgy.me/1vTopL.png)

	- Bảng kê:

	![](https://i.vgy.me/8nQH2E.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/834
<<<<<<< HEAD

## [v.3.26.0709.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Presscription hỗ trợ thêm mẫu Giấy cam kết chấp nhận thủ thuật, phẫu thuật, gây mê hồi sức theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/827

- Cập nhật thư viện bổ sung thông tin ngày sinh và tuổi quan hệ thân nhân vào chức năng Chỉnh thông tin bệnh nhân ngoại trú.

![](https://i.vgy.me/9KL5XT.png)

## [v.3.26.0709.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607090-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 2, 3 hiển thị mức hưởng trên Form chưa đúng (47.5 -> hiển thị =48).
![](https://lh3.googleusercontent.com/pw/AP1GczNaZSQpjMBs9cbrdHAXfw6XZH728lXr5PwUeQ7szIYyXTTGNJBsMcz5IuGJdiEvEEMTnx5MYViK47AW2ws7UGVT-80--lVk39kB548AkxBIxc9HbnsS_f7eY7lHm5HQL0Qy-DmnBhL_UKrSn0Tvj97S=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOC_w7ZTcp-Do_Q4deG5aEJEODmmB6RVZgXCZYC2TAMumVO4Cwg9UaudvCKjFGDx74U_nYXT1tUO8bvmMJZWf_6gJlo8XUN7E7o1d4X61bwG0S1cFds_Vnf91ODrNqicJDHjM_vsgJGMDTVhEzDnMJf=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30513

## [v.3.26.0708.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607081-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lấy trạng thái trái tuyến theo Nghị định 188/2025/NĐ-CP và tiếp nhận/hiệu chỉnh người bệnh trái tuyến theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
![](https://lh3.googleusercontent.com/pw/AP1GczM67jJF4aQUGjZ1Md9lvGa5BrL1unGyMbr3xsyoqiPnC5ROf-VUF9e4puxN4RckM5-IqqKoqGejYGfaFmfN2UwKGMzd8PeaGS7dYuoLqNBaWO4-tCgCYoQs4iEKuGi914pTfQXhiVRG812x25XEsY5g=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0708.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng lấy trạng thái trái tuyến theo Nghị định 188/2025/NĐ-CP và tiếp nhận/hiệu chỉnh người bệnh trái tuyến theo mô tả [XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Nghi-dinh-188-2025/Thuc-hien-Nghi-dinh-188-2025-Kham-benh-trai-tuyen.md).
1. Cấu hình ngày áp dụng và tỷ lệ trái tuyến:
![](https://lh3.googleusercontent.com/pw/AP1GczM67jJF4aQUGjZ1Md9lvGa5BrL1unGyMbr3xsyoqiPnC5ROf-VUF9e4puxN4RckM5-IqqKoqGejYGfaFmfN2UwKGMzd8PeaGS7dYuoLqNBaWO4-tCgCYoQs4iEKuGi914pTfQXhiVRG812x25XEsY5g=w1663-h879-s-no-gm?authuser=0)
2. Xuất dữ liệu XML:
![](https://lh3.googleusercontent.com/pw/AP1GczOuixi_WwjjocffxivDrIuqtlq6BmT8m8_I_iS1Dw3WE6fxpIa8v8oLlQPwovBtgx3VkJyeo92qhPAUyFIFw_VNQt3LTBGtKEnkYEgWBMlGjbjCpAqjbQSnMhfFMohSbXs5aqhu9jndt8rD3UJ-gcYV=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMmjVx5jBDPtEJcXEWXK1iiQhbT_fqNezsfmlqEVwUPHBlYFYgC0pJPUrg7ndAI89xjdjM2h2y3Vp9g1jd3jSF0GqZHJnrw4Gwv_hqBVqAU98__jITrUT5TpSUn3onmDrk4KBmOexr3P-I1m6KqILMJ=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2VLqw7ZaAtSYr8MXajmQqqMIaeTAoe_U85Qu2_NbzKWA0ZrTcHwfPM8jvooL7NY0cCjI6-tZb4Knw-XWTlBUgcfrX4xqGktQulMEz-p2u1qHtwYlHMw-0Cbp-yMk9VkOmCX3eeFYXjnhuB92y6C29=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/814#issuecomment-30246

## [v.3.26.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32607030-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin Danh mục chứng thư số Bấm chỉnh Lưu lại không có hiệu lực #908
![](https://i.vgy.me/8EL2jn.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/908
- 📕: Nguyên nhân:
- SQL update chứng thư số đang truyền dạng string cho `ngày bắt đầu` và `ngày kết thúc` dẫn đến lỗi `date/time field value out of range: "26/06/2026"`
=> postgres hiểu `26` là `tháng` dẫn đến lỗi
![](https://i.vgy.me/tdczVi.png)

## [v.3.26.0619.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606190-NasDHSolutions.json)</sup></sup></sub>

- ✨: Tích hợp `UserControl`: [PatientFilter](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/code-docs/UserControl-PatientFilter.md) lên các báo cáo theo mô tả [XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md). Lọc mã bệnh nhân/mã liên kết khi xuất dữ liệu Mẫu 01/BH và Mẫu 02/BH - Thông tư 12
![](https://lh3.googleusercontent.com/pw/AP1GczMsaIB6J7fSiL7SqE15fW6iujrW7ENbNubbhjfQo7N27AUuKiWhFMGlzazh5JkWfbrzxA8XaLe8Ed1jHYvrB1If8pZmdOBOGxGSDok3PKQFKQ1ToEFuYcK-Rt5eQMoPWdaXO0mNi2Ku0mwUV0mIVKim=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/803#issuecomment-29697

## [v.3.26.0617.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606170-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Hỗ trợ load danh sách mã máy sắp xếp mặc định theo cột `mamay`, sửa lỗi khi đang ở tab `Tất cả` thực hiện chỉnh và lưu dữ liệu bị thay đổi tab khác:
![](https://lh3.googleusercontent.com/pw/AP1GczMl73zXxTJKAVureClQSyvFSl8ckhN6CDEyxllY-E4RH4DrcVQYiG11UWhCOqYMU5PVQK7KnvCW6BknNDWIjJHmaTyDUQZ0Cha571UBkgaDZZcmZvyPg9MTm9NYMgPxXxnk-1RhgZGTxmXVkirANa4e=w1715-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29703

## [v.3.26.0616.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606162-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi:
1. Admin, Thao tác chỉnh sửa mã máy phần mềm nhảy qua trỏ đến mã máy khác, đang bị rối.
![](https://lh3.googleusercontent.com/pw/AP1GczMfQyml5pcCjPl5RmC_KvgKFv3vEW3fuvHoPBvjx08JXeA6i77edQ-A4AArFDlTRMNgPk2NyqNNCu1-B_E5-EIWgRyU7bmoRTfpoxPa_AOHYmP7L3kw0WjH7SNPEQqZQ9b38Lf3u-ojUn3Oq2BqDHkZ=w1661-h879-s-no-gm?authuser=0)
2. Yêu cầu phát sinh thêm: Cập nhật nội dung thông báo Từ ngày không thể lớn hơn Đến ngày, câu thông báo nằm trên cùng 1 dòng! Đang xuống dòng chỗ Đến ngày mặc dù vẫn còn khoản trống
![](https://lh3.googleusercontent.com/pw/AP1GczNUeTkeZZhmd7dcmmj8Bxg4APDkSU8zIj-zoRnuUUMDAF-ppzw3xQlnyD65nuHhSseY03wfb-e1hrVGdUvdXmSqO9dR4BP6W7srOWqYGisb5uuCR9WmdsBUg4LWq0CslzVZ_-gfq3sSbX8N7xiRRqg_=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29663

## [v.3.26.0616.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606161-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Bổ sung ngày bắt đầu hiệu lực và ngày kết thúc hiệu lực mã giường #768
	- Fix ngày trên lưới thể hiện giờ "00:00:00"
	- Fix trên lưới thể hiện dư cột: Ngày BD, Ngày KT

	![](https://i.vgy.me/pa8tk1.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/768

## [v.3.26.0616.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606160-NasDHSolutions.json)</sup></sup></sub>

1. Admin, Mã máy có giá trị Đến ngày nhỏ hơn ngày thực hiện thao tác load danh sách, nhưng vẫn nằm trong tab Đang sử dụng (Mã máy hết ngày dùng, vẫn nằm trong tab Đang sử dụng!)
![](https://lh3.googleusercontent.com/pw/AP1GczMKk7C5FnJ7pynRTho3pDg_BKx7uITqi__To3rfzZNYD8Vi1LJTB8OcbaP9pkJfz6EfNoALFJgbtBVX1ozVY9CGPQd8VWZztN3rBz9A8yxIND4JC_iPdxOYNIuzl0dbgoJw-I__3SslgDqTyfRWeD0U=w1654-h879-s-no-gm?authuser=0)
2. Admin, danh sách mã máy thao tác Chỉnh -> Bỏ qua, phần mềm hiển thị chưa đúng (chưa clear giá trị khi ấn Bỏ qua không lưu)
![](https://lh3.googleusercontent.com/pw/AP1GczPOXJs68Q3t96mM4LWSRo95YfGunAfT8zeXEC0bcBJIh6LZjDyNvUyxv1wjg12G7_jzjqVtQ9oHPg2X-77j2fe-QI8YwRGJO4Gi2UrDVQovKo4vmxSwuzSsxTwSlsR2tod3DpsQCQ_7bErW0w_7iW5T=w1280-h720-s-no-gm?authuser=0)
3. Admin, Chưa ràng buộc giá trị Từ ngày phải nhỏ hơn hoặc bằng Đến ngày
![](https://lh3.googleusercontent.com/pw/AP1GczM2qir7DN3-xVb2CJ_h_cLc3ocPzIDSe47fbzvIAvpD1GKpCmJ8H6IBlRpjQKyYjYwXaNwvWHBAmq2i816JkNdlMlTRx7p3N09y2x2yNZ58m_zNQT84qZaYw4b-BL9N-UDXKmiVBiOUZhpD44hyoRrz=w1661-h879-s-no-gm?authuser=0)
4. Admin, khi xóa Từ ngày, Đến ngày, Phần mềm hiển thị chưa đúng giá trị từ ngày, đến ngày
![](https://lh3.googleusercontent.com/pw/AP1GczOuk_6sFCWOSyT-fl4bW12aHy4X2iV-R0vNbni6lAG96ZfjwBfO_kA-HrBp2bEPgSQeYtOFemoy8ZT2F2mIjKMeeuzBm-fKD7HC96b6we6f-4PDnZGHijKb824xN9K7s5TvMLV1sgOdBbHyY6qalxzY=w1280-h720-s-no-gm?authuser=0)
5. Yêu cầu phát sinh thêm: Admin, mỗi khi chỉnh lại thông tin mã máy, phải đóng chức năng đó và mở lại thì phần mềm mới load đúng dữ liệu, gây bất tiện cho người dùng. Đơn vị mong muốn, khi click vào Tab Đang sử dụng, Ngưng sử dụng sẽ load đúng danh sách luôn!
![](https://lh3.googleusercontent.com/pw/AP1GczNhbwBIeD3PLWVdijhg8TuqEc3w_robvy1U-fJLKuHCNSycDDPrQuLbIStndsD37Kog48NNHS_vDJD4aNN8wuQRxac9tbk4qSPSsDuO74dT7HebASlG3S41PnTUugGXpVctHExdcqEYF9t1apuKof43=w1280-h720-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29531

## [v.3.26.0612.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu PDF 02/BH báo cáo quí có ký số theo thông tư 12/2026/TT-BTC
- ✨: Điều chỉnh lại chức năng Menu ký số PDF cho mẫu 02/BH
- 🐛: Fix lỗi chưa lấy đúng manv theo cấu hình Người lập phiếu của mẫu 02/BH
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/715
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/KY_SO_PDF_MAU_02BH.md
- 📕: Bổ sung thông tin cho Xtra.Option để xuất PDF theo cập nhật mới.

![](https://i.vgy.me/ft6uDP.png)

- 🐛: Lỗi - Mẫu in 01/BH, 02/BH không lấy được thời gian lên mẫu in khi chọn Loại BC là BC Quí
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/888
- 📕: Lỗi do bàn đầu khởi tạo tên loại báo cáo và khi kiểm tra loại báo cáo không đúng gây ra lỗi không có giá trị khi chọn báo cáo quí.
- 📕: Sửa lại qui cách gán giá trị tiêu chí thời gian khi chọn loại báo cáo tháng

- Tháng

![](https://i.vgy.me/ZrMtBb.png)

- Quí

![](https://i.vgy.me/Lo9rNb.png)

## [v.3.26.0611.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606110-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật danh mục mã máy theo mô tả [Quan-tri-Admin/Danh-muc-Ma-may.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/Danh-muc-Ma-may.md).
![](https://lh3.googleusercontent.com/pw/AP1GczM56NzIe7NZcg1gyqhkg8RUaKf0NJ2kMCV_OIxiTcpAbYJvAbARpN8Nvti5puD2Ne9DerQjqJ5IvWE5C4ywRh1TmWSt25cJswBIuC0foIobsTGwply_Oojjq7bc8nP4TlyLApOrZgLu0SM4V0dtC9OY=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOg5oiniCplRSIkRJ8LdBPzzRLQQyNGtKFmOYF0cWXEOmNsGhMW4pHT2A_n_TohgBaaYIv_gmwpn1SYxdcl-ZNNpzBWMbAQABnjkqvsAj1pPjU9axBINlgIT_IZ9byplNdNntl9qkQMKpYDSzTBUxPi=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP3sVu99V-EAJNRoNnlE1W3Psp2Mo48hTzRrlm6s0_P87tUp_sbW-dwjxEJkTM8Qf_u3J0d8miJ08AUK9dWfXMScjg9ULg8znrLFWV1HuFIU5CrkhQZU7uFiLGrOdRL4oPc7khNfkBE4dAFXDJfLRrC=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/793#issuecomment-29357

## [v.3.26.0608.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606081-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Mẫu PDF 02/BH báo cáo quí có ký số theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/715
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/KY_SO_PDF_MAU_02BH.md
- 📕: Bổ sung chức năng in ký số mẫu 02/BH

![](https://i.vgy.me/IXAxcC.png)

![](https://i.vgy.me/7peIQL.png)

## [v.3.26.0608.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tự động tính chỉ số BMI trên form thông tin sinh hiệu theo mô tả: [THONG-TIN-BENH-NHAN/Chi-so-BMI.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Chi-so-BMI.md). Chỉ số BMI tự thay đổi khi cân nặng hoặc chiều cao thay đổi giá trị.
![](https://lh3.googleusercontent.com/pw/AP1GczMl--1-LU72qnHbph7myHC8YppEWot2j2owxL2s_8tAfLfH43sVD2EZFj0LNC2PaYetVmL0LgjeYtWM8a3uofawN2UF-QJpXPhUKWe907pYNcGn5HV9Kbw_C8QZcozhSLdp3TYJ89TcTh5V-5lW0gOi=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/777#issuecomment-29272

## [v.3.26.0605.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606052-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606052-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606052-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung tự động tính chỉ số BMI trên form thông tin sinh hiệu theo mô tả: [THONG-TIN-BENH-NHAN/Chi-so-BMI.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Chi-so-BMI.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMl--1-LU72qnHbph7myHC8YppEWot2j2owxL2s_8tAfLfH43sVD2EZFj0LNC2PaYetVmL0LgjeYtWM8a3uofawN2UF-QJpXPhUKWe907pYNcGn5HV9Kbw_C8QZcozhSLdp3TYJ89TcTh5V-5lW0gOi=w1529-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/777#issuecomment-28830

## [v.3.26.0605.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Bổ sung ngày bắt đầu hiệu lực và ngày kết thúc hiệu lực mã giường #768
	- Cập nhật: 
		- Cập nhật script:

		![](https://i.vgy.me/GxnNhW.png)

		```sql
			DO $$
			BEGIN
				IF NOT EXISTS (
					SELECT 1
					FROM information_schema.columns
					WHERE table_schema = 'current'
					  AND table_name = 'dmgiuongbenh'
					  AND column_name = 'ngaybd'
				) THEN
					ALTER TABLE current.dmgiuongbenh ADD COLUMN ngaybd DATE;
				END IF;
				COMMENT ON COLUMN current.dmgiuongbenh.ngaybd IS 'Ngày có hiệu lực sử dụng';
    
				IF NOT EXISTS (
					SELECT 1
					FROM information_schema.columns
					WHERE table_schema = 'current'
					  AND table_name = 'dmgiuongbenh'
					  AND column_name = 'ngaykt'
				) THEN
					ALTER TABLE current.dmgiuongbenh ADD COLUMN ngaykt DATE;
				END IF;
				COMMENT ON COLUMN current.dmgiuongbenh.ngaykt IS 'Ngày hết hiệu lực sử dụng';
			END
			$$;
		```

		- Cập nhật danh mục giường bệnh: `Khai báo số liệu - y tế - giường bệnh 4210`

		![](https://i.vgy.me/CQhhwZ.png)
		
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/768

## [v.3.26.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606050-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng `Kiểm tra trùng thẻ` form `Hiệu chỉnh thông tin`.
![](https://lh3.googleusercontent.com/pw/AP1GczPYrFiBEtDgCx5cfSDpHegjsMuw6sCMSlE-EIVs2qmmLvPRVkCxwmV_iDrWhC_eL2-gK_JdXTp8H6UUUuajJzAStp0Vv6ijj3Gq5CZhxUaQGEhwfadxbMPan8n5k9VMeM3B_TT58ho2G_HOibv1XGlS=w1575-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/879#issuecomment-29051

## [v.3.26.0603.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh danh mục cận lâm sàng sửa lỗi Reports xuất XML3176 sai TEN_DICH_VU bảng 3.
![](https://lh3.googleusercontent.com/pw/AP1GczM-vqLWU9GBLU8mctZdzYrBOXegZ1NB--7O64ToTAnBr8Xjs30NJqsVWgeSGdooSIHbLM-2tPO6TLWY8UYl5rtLG4QN0Jyc_H5UjabLDPxBNddvkyEHIsGQO49eVO_HBsym1WESWh9B1xGwUFq3rkrr=w1635-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/877#issuecomment-28888

## [v.3.26.0601.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32606010-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Cập nhật danh mục cận lâm sàng hỗ trợ dữ liệu chuẩn hóa Unicode:
1. Cập nhật danh mục CLS: hỗ trợ chuẩn hóa dữ liệu Unicode: tên cận lâm sàng, đơn vị tính, ...
![](https://lh3.googleusercontent.com/pw/AP1GczM-pi3QtscbawnUCKgrEwoMy8ohOni2t9QAiunRy7ZgEfMrJ7ye1G6vJhythrid-_TKFCJ4CSPkPw6Az0TGhGrrQx0eMa3YwLL6MuORC36CHSL_Ib0zLJnB-cORI0F8s2QTjZ9PTL7xnkBtnV2R5wrt=w1658-h879-s-no-gm?authuser=0)
2. Reports/Admin: thực hiện đối soát lại dữ liệu XML3176 sau khi cập nhật dữ liệu từ danh mục CLS.
![](https://lh3.googleusercontent.com/pw/AP1GczOW8Lx3iMS9Mdi2Bdnly9PEDW9RK6djT7LkuYWAXXvh9ThOfYuv_2mPuh0XcVqu92myR4YbYmXE4mpPSYhT_H_ztPHD1BCuqcUDCf8cUTwR0VW7XrLjJyKtI6F7mYzqrZf6qDkmrlgt49LsHcAhEupr=w1654-h879-s-no-gm?authuser=0)
3. Kết quả so sánh trước và sau khi cập nhật dữ liệu tên cận lâm sàng:
![](https://lh3.googleusercontent.com/pw/AP1GczOsFycaFJ5LjWc-IQ2d1IK2bRhTjmhRoIgd6n8ymx_Bcau60lHASlM0p8GRlH4zsdJtvXOiW7cVMIZsX-qZ-Vr27sB-dYFNiPepOJhnQFUnq9HRpZ9qsfHdbNOader08E1bjeIQzPOO7rlwybZcB38i=w1211-h158-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/877#issuecomment-28754

## [v.3.26.0527.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605272-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

- ✨: Lỗi - Admin/Reports: Xuất file XML 6 bảng danh mục TT12 chưa ghi nhận thẻ <DEN_NGAY/>
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/875

- 📕: Sai điều kiện khi set giá trị cho trường str_tu_ngay gây ra giá trị = null nên không ra được thẻ XML
- 📕: Xử lý lại điều kiện nếu TU_NGAY không có giá trị set về chuỗi rỗng.

![](https://i.vgy.me/JXvj6r.png)

![](https://i.vgy.me/8CZvIH.png) 

![](https://i.vgy.me/RQ1urG.png)

![](https://i.vgy.me/rjs3aj.png)

![](https://i.vgy.me/u4RUFo.png)

![](https://i.vgy.me/0qu0rR.png)

## [v.3.26.0527.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- 🐛: chỉnh lại thông báo khi chọn nhìu bệnh nhân có mã liên kết khác nhau
![](https://i.vgy.me/kz1p5T.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605270-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- 🐛: Đã xuất được XML không ký số nhưng các thẻ chưa sắp xếp -> Sắp xếp lại để dễ kiểm tra:
![](https://i.vgy.me/fBpID9.png)
- 🐛: Phần mềm chặn xuất XML nhiều mã bệnh nhân nhưng không chặn khi xuất XML cùng mã bệnh nhân nhưng khác mã khám bệnh: hiện tại nên bắt theo mã liên kết:
![](https://i.vgy.me/Y66f3X.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0526.6]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605266-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605266-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605266-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

- ✨: Yêu cầu - Admin/Reports: Mở rộng mẫu 04/DM trường số lưu hành cho phép lưu đến 50 ký tự
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/781

- 📕: Push lại cập nhật thiếu thư viện Fix Form 4

![](https://i.vgy.me/4el6kK.png)

## [v.3.26.0526.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605265-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605265-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605265-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 3176 tính sai tiền BNTT đối với stent 2.
![](https://lh3.googleusercontent.com/pw/AP1GczM_9Vid_kgbPP6dgQ2Yr5w8kyLXRH4hPnscuoacyfPrGD-1_7_zX13dKecgBeXjkDRfj6wqbGxkAt7elagqbZ7RLx_y9iAiPVZbrmIVC7MPlpiIMQ_DekPoJmat1GuekWuScsKYEgicPRGDFttv0fsE=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/869#issuecomment-28419

## [v.3.26.0526.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605264-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605264-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605264-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- 🐛: Fix lỗi thao tác Form 3-4-5
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742
- 📕: Điều chỉnh kiểm tra trường TU_NGAY và các trường khác nếu null

- 📕 Form 3

- Fix lỗi khi thao tác chỉnh trên Form nếu bỏ trống trường TU_NGAY

![](https://i.vgy.me/pcbvLl.png)

- Xuất XML từ Excel

![](https://i.vgy.me/tGWPl2.png)

- 📕 Form 4

- 🐛 Fix lỗi khi xuất XML từ Excel

![](https://i.vgy.me/Rhb5XS.png)

- 📕 Form 5

- 🐛 Fix lỗi khi xuất XML từ Excel

![](https://i.vgy.me/YRunqW.png)


- ✨: Yêu cầu - Admin/Reports: Mở rộng mẫu 04/DM trường số lưu hành cho phép lưu đến 50 ký tự
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/781
- 📕: Điều chỉnh kiểm tra trường SO_LUU_HANH cho danh mục VTYT lên 50 ký tự.

![](https://i.vgy.me/ZeQVzs.png)

## [v.3.26.0526.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605263-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
- 🐛: Phần mềm vẫn còn lỗi khi chọn đối tượng từ danh sách, nếu chọn đối tượng BHYT khác thì mất thông tin thẻ, nếu chọn đúng đối tượng đang có thì mất thông tin thẻ và khóa ô nhập thông tin thẻ:
![](https://i.vgy.me/SLy9oX.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0526.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605262-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 3176 tính sai tiền BNTT đối với stent 2.
![](https://lh3.googleusercontent.com/pw/AP1GczO8iYrGwaTewXWYYo7aMKBJM5WTsFfhuB9VeLyTrLn9jvmpdBSnd4T_L3GhrW6gK2r6s-bKyM_JT_4Y88ngDUdNPWsa3d9Nr-xER6ObjZp03d6-20O5Vi1DeC4Ku7Nc8UgaWj5QwJz4B9yx0TE9tCzv=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/869#issuecomment-28419

## [v.3.26.0526.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Bổ sung cấu hình mã khoa XML 3 hồ sơ khám nội trú
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/769
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/BO_SUNG_CAU_HINH_MA_KHOA_XML3.MAKHOA_CHO_CONG_KHAM_NOI_TRU.md
- 📕: Bổ sung option cấu hình mã khoa thay thế cho XML3.MA_KHOA áp dụng toàn bộ công khám thuộc hồ sơ nội trú khi xuất XML

![](https://i.vgy.me/nOvAsS.png)

![](https://i.vgy.me/Di8aAR.png)

## [v.3.26.0526.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605260-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
- 🐛: Khi chọn đối tượng BHYT khác thì phần mềm tự cập nhật lại hạn dùng thẻ, mất thông tin thẻ, khóa nhập thông tin thẻ:
![](https://i.vgy.me/ELKL3p.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0525.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- 🐛: Fix bổ sung khi chọn nhiều dòng để xuất Excel/XML thì luôn thiếu 1 dòng, nếu chỉ chọn 1 dòng thì báo chưa chọn dữ liệu cho Form 1 đến Form 4
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

![](https://i.vgy.me/JnYzxm.png)

## [v.3.26.0525.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- 🐛: Fix Form 3 thiếu kiểm tra trường từ ngày
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

![](https://i.vgy.me/AQvu7K.png)

## [v.3.26.0525.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- 🐛: Đã xuất được XML không ký số nhưng các thẻ chưa sắp xếp -> Sắp xếp lại để dễ kiểm tra:
![](https://i.vgy.me/xD3KG5.png)
- 🐛: Không cảnh báo chỉ được chọn 1 bệnh nhân nữa nhưng chọn nhiều dòng thì xuất ra chỉ có thông tin của 1 bệnh nhân đầu tiên (1 bệnh nhân có nhiều dòng thì xuất đủ) -> Nếu mỗi file chỉ được 1 bệnh nhân và mỗi lần chỉ được xuất 1 file thì chặn lúc lựa chọn chỉ được check 1 bệnh nhân:
![](https://i.vgy.me/tITXPp.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0522.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin tự chỉnh lại mã quyền lợi và hạn dùng thẻ BHYT #867
![](https://i.vgy.me/ad32ts.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/867

## [v.3.26.0520.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi tại chức năng tách file XML Mẫu 01/BH sau khi ký, lỗi: `Ký sai, file gốc có thể đã bị chỉnh sửa`.
![](https://lh3.googleusercontent.com/pw/AP1GczM__-Yu2yu8C_-09250VYzcQsG3J4nh4PmAI_JnZc68sY-XPdSScw6QQ3pgybYED2Gx8yRt5Uonxz6706EN7i5_LeRoEnCvSyZ5-zyGXEQerwhcxvwIYVJ-lL07PDEG2udwYjyVsLxZNGLoHqmjPP_q=w1801-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-28111

## [v.3.26.0519.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605192-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605192-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605192-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình `XML01.NGAY_VAO_NOI_TRU` đối với hồ sơ có `XML01.MA_LOAI_KCB = 02`.
![](https://lh3.googleusercontent.com/pw/AP1GczMvPFIsymuz1Q_pxf-tz2GKYCqVt7Fl_Jxt4W_GSR3nc8wVNR8g6WzmkYUZhD_nnHVEwVjQrBUb2X31RRuOkEsO1AQLJy-i-5nxzRchDzKk6gVVBn2wWf4ECM9DfYEmUbxxh8nn1pAhrPANUe1j-4L4=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNgRTLYydV6D6KQ-H62-VDDWQh7QZmuNyeI7ah3Skj5h3fqs5WtdDijuRtWjuOJcZ5opaZl18wxZMWrDgtpviXZR7nEoGGS1hmAcJwIYtRNTDXT9P16LViV8JDirvIt0x9QK5nNiT4Z6G9eXol0V6dy=w1185-h543-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/855#issuecomment-27975

## [v.3.26.0519.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605191-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605191-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605191-NasDHSolutions.json)</sup></sup></sub>

- ✨: Xuất XML04.MA_BS_DOC_KQ theo cấu hình lấy Ekip TT/PT từ mô tả [DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md), [XML130/QD4570/Table xml130.bang04 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md), [XML130/QD3176/Table xml3176.bang04 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNrES4WLNZwaoXm_Fqcrt3V2qUv6qkjbdMrMiFmxsa_XObvV0d9cMQuJ3-bDiNVZ3xClujyQ5wqYxaXOGWaBoqAX5F5YN-QdD5GmF8-toB8QIzZTkGqEWleiZ6wGw2FlEFG-iOnSlLxDf90gXcVRQVk=w1576-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713#issuecomment-27926

## [v.3.26.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605190-NasDHSolutions.json)</sup></sup></sub>


- ✨: Bổ sung chức năng cấu hình lấy Ekip TT/PT đối với XML04.MA_BS_DOC_KQ theo mô tả [DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/DIAGNOSE/Vuong_mota_chucnang_lap_ekip_thuchien_module_Diagnose.md), [XML130/QD4570/Table xml130.bang04 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md), [XML130/QD3176/Table xml3176.bang04 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczM6WlDGVNb3ryE5TrSZC5vQZhRmDrG6f_B9Yn9ib-AikrCRvHMAz3hmXcYgAHebnPGSN90msmKeEZ00ElEYTgAbQV_hWjy82Ksqm971qm6t3Q2ooMyB4MPugIhzQKkK1HzOuQxNA5U7zWuBXRKTPyw4=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713#issuecomment-27926

## [v.3.26.0518.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605181-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742#issuecomment-28086
- 📕: Không kiểm tra cột TU_NGAY cho Entity Form 1 Danh mục khoa

- 🐛: Form 1 : có đầy đủ thông tin nhưng báo không được bỏ trống, không bắt trống đối với cột TU_NGAY
![](https://i.vgy.me/g2V4On.png)

- 🐛: Form 4 Phát sinh lỗi khi thêm từ danh mục HIS vào danh mục Thông tư 12

![](https://i.vgy.me/UJ3h3x.gif)

## [v.3.26.0518.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

- 🐛: Form 1 : kiểm tra các trường bắt buộc theo qui định khi xuất XML

![](https://i.vgy.me/n1IZQx.png)

- 🐛: Form 2 : Không kiểm tra bỏ trống trường VI_TRI

![](https://i.vgy.me/2bu16q.png)

- 🐛: Form 3 : Fix lỗi kiểm tra TU_NGAY

![](https://i.vgy.me/J9fsJR.png)

- Form 4 : 
- 🐛: Fix Lỗi cập nhật danh mục 4 VTYT Thông tin đã nhập đủ vẫn báo trống.
- ✨: Chức năng xuất Excel không kiểm tra bỏ trống các thông tin theo qui định, chỉ kiểm tra khi xuất XML

![](https://i.vgy.me/Ghcnc4.png)


- ✨: Yêu cầu - Admin, Prescription, Treatment hỗ trợ danh mục ICD10 theo Thông tư 06/2026/TT-BYT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/749
- 📕: Push lại cập nhật thư viện để xuất file ICD mẫu có đầy đủ cột theo mô tả

![](https://i.vgy.me/TwDjCd.png)

## [v.3.26.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Prescription, Treatment hỗ trợ danh mục ICD10 theo Thông tư 06/2026/TT-BYT
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/749
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/ICD/ICD10_THONG_TU_06_BYT.md
- 📕: Bổ sung thông tin ICD TT06 lên giao diện danh mục ICD và chức năng thao tác ICD bằng Excel

Form ICD 10
![](https://i.vgy.me/LozZyv.png)

Xuất ICD File mẫu
![](https://i.vgy.me/NiNrs7.png)

Cập nhật ICD từ File mẫu
![](https://i.vgy.me/cgeo08.png)

## [v.3.26.0514.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- 🐛: Fix Form 2-3-4 Chưa kiểm tra hợp lệ các trường theo qui định khi xuất XML/Import Excel
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742

Form 2
![](https://i.vgy.me/EldXO5.png)

Form 3
![](https://i.vgy.me/2lXkHp.png)

Form 4
![](https://i.vgy.me/XNirvF.png)

## [v.3.26.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605140-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi sai tên bệnh nhân mẫu 01/BH TT12 so với XML3176.
![](https://lh3.googleusercontent.com/pw/AP1GczPyGD2LJ6he9KFBfGU2ZKNRJLPNmTA3XwUuPWlDm3tlyOJSqPQTttsuXdk4SItrQJTH4-BOVStZhqzqX2ZrU5nRCnMKHuwHzdC03bD81kyYOD12v3Gq2rmKwjDHObZtcHgfmNfnzbwj7Vmt3LgkNmXt=w1588-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/851#issuecomment-27749

## [v.3.26.0513.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605131-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất XML Mẫu 01/BH chia file vượt tham số dung lượng tối đa.
![](https://lh3.googleusercontent.com/pw/AP1GczMYuYEMIS2wg4ZNhsSOdlAfP_sqiGmT43o6iFhBVGLDcrxpe5DxJ5nZLwSvEHhSE8FXovkJaaaMlfBfB11LV3PkhCZGF2Mf3zEDeu4t-0vXKM8SfuN8aIu66CLhMPgyEWgtgt_1aF9M03BXSoNsd0Rv=w1575-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27775

## [v.3.26.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin, Reports Điều chỉnh chức năng thêm danh mục 6 bảng theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/742
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/BO_SUNG_CHUC_NANG_XUAT_XML_KY_SO_FILE_EXCEL.md

- Bổ sung chức năng Xuất XML ký số bằng file Excel nhận vào cho 6 danh mục theo TT12

![](https://i.vgy.me/37oQSF.png)
![](https://i.vgy.me/DOuDha.png)
![](https://i.vgy.me/ZOD4dd.png)
![](https://i.vgy.me/jZPGHB.png)
![](https://i.vgy.me/KKclRd.png)

## [v.3.26.0512.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605122-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất file XML Mẫu 01/BH Thông tư 12 sau khi chia file.
![](https://lh3.googleusercontent.com/pw/AP1GczOpQ4QLWD3bR-_QzL80p6Gzcwijk_8KoYyaBlVieNxcMfkJhhYSvuBOzFFjWoRCdkfuhxyLfkciP_ytCnSCvZVjI93t2SUcpDRGnNlK33ID7d3s5I0lRGtbcpGM2RzEnk3OANLwXInURXzZp_sUivev=w1809-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27713

## [v.3.26.0512.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605121-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng chia nhỏ file XML ký số 01/BH theo thông tư 12. Theo mô tả [XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md)
![](https://lh3.googleusercontent.com/pw/AP1GczNv6vz0bw7LPNjWJtyzU8bn-WSLHMcUbqICH_PqA_-lEjPgXjSgm4FC3_tCIK3w0hvLdOIE580IB5H2kjdMRZ5eF84N9Mmrr4aIeGaafsAtWlLbrE9IpPXveZ_Vzx9NxZeInNyabb225szM0UcE08Y3=w1248-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczONU2dkXZd2qirK3OfoQMAe15YQnIy9plIOM2VTUrQdV97YJ_0lcmM0cWArrEknWJ8sRc4ysDwtqJalJs3KXHYggSvzL1whtb9apVt1YvfkqpLENEe8WcyQsx4kURjsOPqhbJs9zscCiK0GHUQKcPlV=w1594-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPtAblCTyT-QR7Xk6McxMPO0I-BU9l6eZdepkLZwX0jhP-XuMG317KbJhqAaWo6x081-e1439g3Aaot5ayajJJLF3BtgJJbi0lYjaP22iQMTTqAE3eOVTADHAkO5Si66eRYRRNPDpXTZCERAAbAiVmZ=w1030-h318-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczOThHAx3V7mpnVzgkZQXulw6vyBDUDO98e57m5CC5a7HVInsYtUqTfvZus3r3GNtXcvhkKVLhEWrsnYnrPxZLq1YVLZDwN26uZCPYG0teg6awv-Ys9kQ67Q8TDQKVQ5phVz2pHzxMskIh6LcUDNWtyc=w1604-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27492

## [v.3.26.0512.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605120-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình số dòng tối đa và số MB tối đa khi xuất XML Mẫu 01/BH - Thông tư 12 theo mô tả [XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Tong-hop-chi-phi-KCB-BHYT-Thong-tu-12-BTC.md).
![](https://lh3.googleusercontent.com/pw/AP1GczP5wPMEJFg3Q6TMxK5HlxNth077snfIG82VTEsJ0bPF4mbRUIubKZ-uMial9IJ2T0gIrbHXnjSRnfReTOcSAzQJJmnNupBKlGes2N1fHaOucrgNeAuZEyyUUzGaX9BaoPM9uieY8f3m1C7w6aSQWCJA=w1248-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/753#issuecomment-27492

## [v.3.26.0511.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Danh mục 03 Thuốc và DM04 VTYT theo thông tư 12 không hiển thị và xuất được ký tự %
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/843

- 📕: Fix mất ký tự % khi load dữ liệu do Extension mặc định tự xoá ký tự %

![](https://i.vgy.me/Z309y3.png)

![](https://i.vgy.me/h3lMSL.png)

## [v.3.26.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32605050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu độ dài cột `xml130.dm_06_thietbi.so_luu_hanh` lên tối đa 255 ký tự theo cập nhật cổng BHXH
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/832

![](https://i.vgy.me/JAYbUR.png)

![](https://i.vgy.me/pKlZdL.png)

## [v.3.26.0429.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604290-NasDHSolutions.json)</sup></sup></sub>
- ✨ Yêu cầu - Diagnose Bộ ekipt trả kết quả thuộc kho Chẩn đoán hình ảnh cho phép chọn nhiều nhân viên thực hiện y lệnh #713
	- Cập nhật: 
		XML5: Cập nhật admin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/713

## [v.3.26.0425.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604251-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được ShortCut khi cài đặt.*** ![](https://images-worker.tlt48.workers.dev/i/019dc2e9-1b9b-7732-9db2-19724f8712ee)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0425.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604250-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin, service, printer Khi cài đặt mới không tạo được shortcut (BV Thạnh Trị)- Lỗi
- 🐛:  ***Chỉnh lỗi không tạo được ShortCut khi cài đặt.*** ![](https://images-worker.tlt48.workers.dev/i/019dc2e9-1b9b-7732-9db2-19724f8712ee)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/701#issuecomment-26569

## [v.3.26.0424.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604243-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Mẫu 01/DM sai tiêu đề mã khoa:
![](https://i.vgy.me/BMw7L5.png)
- 🐛: Mẫu 04/DM mất thông báo gửi:
![](https://i.vgy.me/UtCe1r.png)
- 🐛: Mẫu 05/DM xuất XML và gửi XML lỗi sai định dạng file XML:
![](https://i.vgy.me/tLTjc0.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0424.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604242-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng check chọn cận lâm sàng để cập nhật dữ liệu trên lưới.
![](https://lh3.googleusercontent.com/pw/AP1GczN_pchgvP3dNCcCyz75MdJ6s5KIvbBnIowQq-674Br1ul2uv2lhJifJ8cTwZgig_ie_kkwk218-dBfvNgHVPqyCT2ceRdNsanHHCiG2Di93Mr-vAAcrxYr3mpSzhKL5z3mUetQ9d01N7G9F6rm_sHFM=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/732#issuecomment-26358

## [v.3.26.0424.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604241-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lệch tiền tiền BHTT và BNCCT giữa XML và bảng kê 6556.
![](https://lh3.googleusercontent.com/pw/AP1GczMHOiSBFoHwEaOOc0u5J9eio1KGu9qtTra8t0PiI6KIjM4LSeoEsb3fPzKaSv4OQWr3hebC0Ow1QOMl0N6KY32BmNgAzUQUnVACfWrWo35XZheGRFhbWzMCEA92qGrevpptQmcPxwW-txRWWg2sPuN2=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-26863

## [v.3.26.0424.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Admin mới Lỗi gửi BHXH ở tất cả các danh mục (Đang cấu hình gửi cổng đào tạo)
![](https://i.vgy.me/u5xRUb.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0423.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604233-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604233-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604233-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Admin mới Lỗi gửi BHXH ở tất cả các danh mục (Đang cấu hình gửi cổng đào tạo)
![](https://i.vgy.me/Q3KFeL.gif)
![](https://i.vgy.me/RruD6v.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0423.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604232-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Thông tư 12 - MẪU 06: Danh mục thiết bị y tế 
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/832

![](https://i.vgy.me/xAwT0a.png)

## [v.3.26.0423.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604231-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Admin mới Lỗi gửi BHXH ở tất cả các danh mục (Đang cấu hình gửi cổng đào tạo)
![](https://i.vgy.me/Q3KFeL.gif)
![](https://i.vgy.me/RruD6v.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604230-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký XML danh mục 6 bảng TT12 khi trường chứa ký tự đặc biệt (Chỉnh lại code để không bị lỗi tương tự cho tất cả fields, tất cả danh mục khi liên quan tới xml)
- Bảng 01/DM
![](https://lh3.googleusercontent.com/pw/AP1GczPzqr2DfualF1VPpklDXXg6XwRsUGDycvhvNVMSyCKVzUuQQOcDhINlPF8m-rYOzu0zxvvTdMCpVBCbi2ASQYKdULXnlzoLgLbymo7kOij-umazGX7Z9L3T5D7Ysbm8LwcjNK0VTknTo8Rb27euge3l=w1636-h879-s-no-gm?authuser=0)
- Bảng 02/DM
![](https://lh3.googleusercontent.com/pw/AP1GczOovjB9jxqe6Rof99Vh_EXxkFjQXQsX4-mDzSzGNNK91odnqw6TGB68NQ1If583u5ENLmqUlfg3ictfAvFopqTyhgs6naxuLtzD5pzEGOTel4Pdds8ttJmRfAGuqJ16L5j79RcP229BVf7VkeKTwqV7=w1633-h879-s-no-gm?authuser=0)
- Bảng 03/DM
![](https://lh3.googleusercontent.com/pw/AP1GczPM94gIia9i39_PcUMCwhZVX6f3oX1j-tqcvx68ykyUpzuhQZRMQQqBTFscj7725AOWLYJWNbtm-FmQ0wMKAw8VJ4Z1BtYRs4s66q73rd14gYUgIDD4X8D6O86N3MIQdB59O-Wy-yusfZsV77KwfjBG=w1636-h879-s-no-gm?authuser=0)
- Bảng 04/DM
![](https://lh3.googleusercontent.com/pw/AP1GczOvWDQqtH0NRCdF8Rxz1TpQeNuq7q7eZH9pOdbc9bJr95lVatH38CGI-XQTCdbTB2alVwS98bAfryiow6x5xHA_C1D_zecRocZ33nz-yPwsMnJ0azIEnHNO5BJXAm5y3mpFv9wVssO_0d2QsjGeZeLO=w1634-h879-s-no-gm?authuser=0)
- Bảng 05/DM
![](https://lh3.googleusercontent.com/pw/AP1GczOHrAuAHSFE0_CiU_-AmNayvUl65q9-4-oXgNxA4anhiLwyXKU3mKFTzTiodTDUJfm0x5ZpypDMszSWEUmPSdQVD7ipc2a4_VrRSDq8kMd11SWS2TdTKXidshvuYwjL31k3T-k1DbpgSK2vUNpXRy9a=w1638-h879-s-no-gm?authuser=0)
- Bảng 06/DM
![](https://lh3.googleusercontent.com/pw/AP1GczNj-fYrVuKgyIir5PdVKiivWCIYgmkp58eeAYhntiDH8NoNFSQBZhO5C5SOAD6_Y4k-jewWxsh_KSNK2UtWxpCJD5_0QMw1kly737mnoK86UtnQETtca42pm75KiAKFg3fxJmdJu1ThUpVPbJyIH3v5=w1634-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/825#issuecomment-26743

## [v.3.26.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604221-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ký XML danh mục 6 bảng TT12 khi trường chứa ký tự đặc biệt
	- Bảng 01/DM
	![](https://lh3.googleusercontent.com/pw/AP1GczPzqr2DfualF1VPpklDXXg6XwRsUGDycvhvNVMSyCKVzUuQQOcDhINlPF8m-rYOzu0zxvvTdMCpVBCbi2ASQYKdULXnlzoLgLbymo7kOij-umazGX7Z9L3T5D7Ysbm8LwcjNK0VTknTo8Rb27euge3l=w1636-h879-s-no-gm?authuser=0)    
    - Bảng 02/DM
    ![](https://lh3.googleusercontent.com/pw/AP1GczOovjB9jxqe6Rof99Vh_EXxkFjQXQsX4-mDzSzGNNK91odnqw6TGB68NQ1If583u5ENLmqUlfg3ictfAvFopqTyhgs6naxuLtzD5pzEGOTel4Pdds8ttJmRfAGuqJ16L5j79RcP229BVf7VkeKTwqV7=w1633-h879-s-no-gm?authuser=0)
    - Bảng 03/DM    
    ![](https://lh3.googleusercontent.com/pw/AP1GczPM94gIia9i39_PcUMCwhZVX6f3oX1j-tqcvx68ykyUpzuhQZRMQQqBTFscj7725AOWLYJWNbtm-FmQ0wMKAw8VJ4Z1BtYRs4s66q73rd14gYUgIDD4X8D6O86N3MIQdB59O-Wy-yusfZsV77KwfjBG=w1636-h879-s-no-gm?authuser=0)    
    - Bảng 04/DM
    ![](https://lh3.googleusercontent.com/pw/AP1GczOvWDQqtH0NRCdF8Rxz1TpQeNuq7q7eZH9pOdbc9bJr95lVatH38CGI-XQTCdbTB2alVwS98bAfryiow6x5xHA_C1D_zecRocZ33nz-yPwsMnJ0azIEnHNO5BJXAm5y3mpFv9wVssO_0d2QsjGeZeLO=w1634-h879-s-no-gm?authuser=0)
    - Bảng 05/DM
    ![](https://lh3.googleusercontent.com/pw/AP1GczOHrAuAHSFE0_CiU_-AmNayvUl65q9-4-oXgNxA4anhiLwyXKU3mKFTzTiodTDUJfm0x5ZpypDMszSWEUmPSdQVD7ipc2a4_VrRSDq8kMd11SWS2TdTKXidshvuYwjL31k3T-k1DbpgSK2vUNpXRy9a=w1638-h879-s-no-gm?authuser=0)
    - Bảng 06/DM
    ![](https://lh3.googleusercontent.com/pw/AP1GczNj-fYrVuKgyIir5PdVKiivWCIYgmkp58eeAYhntiDH8NoNFSQBZhO5C5SOAD6_Y4k-jewWxsh_KSNK2UtWxpCJD5_0QMw1kly737mnoK86UtnQETtca42pm75KiAKFg3fxJmdJu1ThUpVPbJyIH3v5=w1634-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/825#issuecomment-26657

## [v.3.26.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

- ✨: Bổ sung thông báo khi gửi XML BHXH cho Form 5 và 6

![](https://i.vgy.me/xvSIQn.png)

![](https://i.vgy.me/7iYTz2.png)

## [v.3.26.0421.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604211-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604211-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604211-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription hỗ trợ cảnh báo hoặc chặn khi có chẩn đoán chính bệnh Mạn tính theo ICD 10 mà không lập Bệnh án ngoại trú #731
![](https://i.vgy.me/ihy8VO.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/731
- 📗: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-canh-bao-chan-doan-mang-tinh-khong-xu-tri-bant.md

## [v.3.26.0421.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi hiển thị sai ma_nhom XML3
![](https://lh3.googleusercontent.com/pw/AP1GczPjOywvGX7KZc1MV6g1dtZD-B8kseOVa0XLUwyNqrTsROByWBX5KaMB0OeJHQpXwzsfUjLjXJe9pGtH6k-6xLv-fMJkUEnrVOEbWWr5j225YgGcWHu9vWYFHBy1XZs71rUdcm-xjr26vEByoBHFFqcd=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-26379

## [v.3.26.0420.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604204-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604204-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604204-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi
	- Mẫu 03/DM Cập nhật dữ liệu từ excel đầy đủ không cập nhật được dữ liệu dạng bào chế khi thông tin dạng bào chế hiện tại trống:
    ![](https://lh3.googleusercontent.com/pw/AP1GczMVMs_350nLqAUyaazvfkSvUMV73Rse8p-Om8IIk5RI6XzWmv1_6CPGYm8FTLZauEjmKn6OWvjpSJ2kvHjliKM4ZoHvmOw6g8ZyAa-tMW4T785AeoKzJjLGYW5JkDTUquZHoXGxUMsVsyyH3P35k_gL=w1661-h879-s-no-gm?authuser=0)
    ![](https://lh3.googleusercontent.com/pw/AP1GczPRe2aIuHGMG2hgbm49fj1ovlBE3lIw92w1GJ4pnPkcaWCpRoDL81bFwsDEzO6UhNXFKeMab0tqs2ebBw4-TrA6t835mftSeMu0Oa4kNQKksINkiRky9sVLpoIHW5SwyKs3PQoqS8xHsY2Qh4hRA85c=w1658-h879-s-no-gm?authuser=0)
	- Mẫu 03/DM - đề nghị ghi nhật ký thêm chi tiết thông tin: mã hàng hóa thay đổi (mã nội bộ), hàng hóa đó thay đổi thông tin gì, thông tin cũ và thông tin mới, Tên máy cập nhật:
    ![](https://lh3.googleusercontent.com/pw/AP1GczO4169SWtlaI8S-BZ4seoPjyfY-cPjm2o2XouVEAp2xwSyrH4xlpIBWx4Iuyzy_OrbmCCOfx-JceEAsMElB8kA3BYcT6_sr1v6wBVbqyb7PzZrUIytGIpz-Upmu8jN27TJVNk2bgOVW-2Mx_JsHswyU=w1654-h879-s-no-gm?authuser=0)
	- Mẫu 04/DM - đề nghị ghi nhật ký thêm chi tiết thông tin: mã hàng hóa thay đổi (mã nội bộ), hàng hóa đó thay đổi thông tin gì, thông tin cũ và thông tin mới, Tên máy cập nhật:
    ![](https://lh3.googleusercontent.com/pw/AP1GczPXQQ5HYuJC2tdPPV_vFZykFMAJdcq78zIZTDCt_BL6z9RD2VKNl7VV-bI6FF_9PVejm2fYOmUTZn8utqhJJnmNttjF5V7s-tinxc-UyPTlXf2pgZMi4X8jSGwMLRyfX54uoITVNk0xkqZiWhAhhx5R=w1654-h879-s-no-gm?authuser=0)
    - Mẫu 05/DM đề nghị ghi nhật ký thêm chi tiết thông tin như mã nội bộ (khóa), trường thay đổi = thông tin cũ -> thông tin mới
    ![](https://lh3.googleusercontent.com/pw/AP1GczPm4WJ0S76Gj1l-A1y2ajkvLrwAR51AZolO6ub5_bt0ErhsfPNsBYjZw_9hcmGEkTKlirm5INU02xPAmOPCfkKhqKFANrELEFn3DAFoz2V4lv_ILZ2XaUcxOjgvFaulpwzFZq2s_HDxFQ27uYtBIYtm=w1659-h879-s-no-gm?authuser=0)
    - Mẫu 06/DM đề nghị ghi nhật ký thêm chi tiết thông tin như mã nội bộ (khóa), trường thay đổi = thông tin cũ -> thông tin mới
    ![](https://lh3.googleusercontent.com/pw/AP1GczO4gz8F5yz7VOg3xI2lF1zc0zpU_FJQB6DH4lUbctJJGTPr8D1z6bPrX7mzU5ZMo4OttQMqb1CTbI8v__ghiCIH7mTZoEUc-cG9x8uRlFC1v0P4Er8lGuNDQh_i2UgMjCo3fkOtHVi0u4LBa2-MFSKk=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724#issuecomment-26376

## [v.3.26.0420.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604203-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604203-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604203-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Fix Khi Cập nhật từ file Excel thì ký tự % bị mất
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

![](https://i.vgy.me/hbPNu0.png)

## [v.3.26.0420.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604202-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604202-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604202-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Bổ sung thông tin phân biệt kỹ thuật YHCT hoặc PHCN và tách phiếu thực hiện kỹ thuật tương ứng (BV Trung Mỹ Tây) #137
	- Cập nhật Admin:
	    - Bổ sung script: tham số và cập nhật tên cột
		```sql
		  INSERT INTO current.system(id,tents,diengiai,giatri,loai,module)
		  SELECT (SELECT CAST(MAX(id) AS DECIMAL)+ 1 from current.system),'tach_phieuphcn',
			'Tách phiếu phục hồi chức năng theo mã loại cận lâm sàng.
			 Giá trị:
			 - 0: Không tách phiếu
			 - 1: Tách phiếu theo mã loại cận lâm sàng',
			 '0','1','0'
		  WHERE NOT EXISTS (SELECT * FROM current.system WHERE tents = 'tach_phieuphcn');
  
		```
		```sql
		DO $$
		BEGIN
			IF NOT EXISTS (
				SELECT 1
				FROM information_schema.columns
				WHERE table_schema = 'current'
				  AND table_name = 'dmloaicls'
				  AND column_name = 'tenphieu_phcn'
			) THEN
				ALTER TABLE current.dmloaicls ADD COLUMN tenphieu_phcn VARCHAR ;
				COMMENT ON COLUMN current.dmloaicls.tenphieu_phcn IS 'Tên phiếu phục hồi chức năng';
			END IF;
		END
		$$;
		```
		![](https://i.vgy.me/mW3Jcd.png)
		![](https://i.vgy.me/lhRh72.png)

		- Cập nhật tên phiếu theo mã loại cận lâm sàng

		![](https://i.vgy.me/rEf4ZT.png)
		![](https://i.vgy.me/81RMO3.png)

- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/137
<<<<<<< HEAD

## [v.3.26.0420.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Mẫu 02: Nút Gửi BHXH vẫn chưa gửi được file
![](https://i.vgy.me/8asdRf.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0420.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Fix Form 5 Load danh mục lên mất ký tự %.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

![](https://i.vgy.me/qrfmTL.png)

## [v.3.26.0417.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604174-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604174-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604174-NasDHSolutions.json)</sup></sup></sub>
-- 🐛: Lỗi - Admin: Xem hồ sơ XML, Xuất file XML phần mềm load chậm #815
	- Fix lỗi:
		
		![](https://i.vgy.me/oLrqjL.png)
		![](https://i.vgy.me/BQtpwK.png)

		- Xuất XML:
		
		![](https://i.vgy.me/p1Oyw3.png)
		![](https://i.vgy.me/fAHCFx.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/815

## [v.3.26.0417.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604173-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604173-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604173-NasDHSolutions.json)</sup></sup></sub>

- 🐛: XML13 theo QD3176 bỏ trường TEN_DICH_VU, TEN_THUOC
![](https://lh3.googleusercontent.com/pw/AP1GczO7r7IPlJGdnVMt9sPgRKGE6aNndZSl3AtB0VEOHOwhlFwlPKWBiHpFV4Q_N7n_CsKd4ZFfeNamVF2XS2_X-SkPPdHtujJ6VGCrjUx6QKYwweLEkCPr8O7fOdoVrJxhNmBtqUouwxGmwYCorKlfsli6=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNnKzoAprOMtS1gsiOjCQ-czKRMyRTE57wg5E0hmM4VbXbqP7NqSV6oWWoa0B4wEmnKEwzzB6mA8K9D_7sHg0NNPjaS3OUuTroBpq-2KjJQ_pCcNIoE6Ng9sTEJB9QschgzGUwtVcci_eNL-hektTNz=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/818#issuecomment-26282

## [v.3.26.0417.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604172-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604172-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604172-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOYWb6yRPIcnqcldCAPhLoQct3DUO21JRSLqWFTRjgfoAzJiFA4YDbmLngmsuQJQi_lWNcxdMI8_WyM7pgqfOZOAtz4-8YrrhWjrS31PCrTaMLmWOETBxe46MriXxmo9rjJyeqJGBVL1X6CgNiW-107=w1658-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0417.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604171-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription: Bổ sung chức năng tách thẻ BHYT 2 cho BANT Theo đợt #529
	- Cập nhật Admin: xuất xml BANT đợt 2 thẻ
			![](https://i.vgy.me/h4Ysff.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/529
<<<<<<< HEAD

## [v.3.26.0417.0]()
- ✨: Yêu cầu - Prescription: Bổ sung chức năng tách thẻ BHYT 2 cho BANT Theo đợt #529
	- Cập nhật Admin: xuất xml BANT đợt 2 thẻ
			![](https://i.vgy.me/h4Ysff.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/529
=======

## [v.3.26.0416.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604163-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604163-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604163-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Mẫu 01/DM -  đề nghị ghi nhật ký thêm chi tiết thông tin.
![](https://i.vgy.me/4zFwLq.png)
- 🐛: Mẫu 02/DM thêm nhân viên từ danh mục báo lỗi
![](https://i.vgy.me/SUK8nI.gif)
- 🐛: Mẫu 02/DM Cập nhật dữ liệu từ excel đầy đủ báo lỗi
![](https://i.vgy.me/lDGIrP.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0416.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604162-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- 🐛: Fix Form 5 :
- Chọn gửi XML BHXH nhưng lại xuất file.
- Load danh mục lên mất ký tự %.
- Xuất XML có ký tự đặc biệt báo lỗi thư viện => thêm CDATA

![](https://i.vgy.me/NITbkZ.png)

- 🐛: Fix Form 5 :
- Chọn gửi XML BHXH nhưng lại xuất file.
- Chức năng xuất file mẫu bị sai File danh mục.

![](https://i.vgy.me/k9kBcx.png)

## [v.3.26.0416.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604161-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu 03 và 04 - Thông tư 12:
	- Mẫu 03/DM Xuất Excel không lấy được dữ liệu NHA_SX và sai vị trí cột NHA_SX:
    ![](https://lh3.googleusercontent.com/pw/AP1GczNjvhW1eR5bTyRBe3qg-DuUV-ROQR4XozYiFItQlu3qPPFOnWJNb0ubVH4DAO0UK2qcTP70B5vV378sc5E7qOxhllcCRSkgw0iZtxFjp7irC5HJf1JBeUgdMJCqqq3bEGr3pEw0kwaIf3A2Me4WSPK4=w1658-h879-s-no-gm?authuser=0)
    - Mẫu 03/DM Cập nhật dữ liệu từ excel đầy đủ báo lỗi:
    ![](https://lh3.googleusercontent.com/pw/AP1GczMBp9Hus3-6pQ_9jPuOkpCzL_Nl-AEHIDsomBuzpCZAbpEzmqDMHLQn1MddXZYAc6KRCD84QdKwyQlSM8NhG3YutHXrwWEmuEgHNIG44XJWwR7LpVr-HAtA95ZZg1I_Tjhv5V8FNbSyC7J4RyhukZAG=w1658-h879-s-no-gm?authuser=0)
	- Mẫu 04/DM Xuất Excel không lấy được dữ liệu NHA_SX và sai vị trí cột NHA_SX:
    ![](https://lh3.googleusercontent.com/pw/AP1GczP5Zv2zBrknJzNDkZIoTBjnqx807PL8-z2mUXdSwfbAu_LsvFz7kGXHy1Xep3VqSYgCGIbuuRZGvYgPPucyhygPaZz3pCK7ZnNjrnZtxnG1Ec0Ujxebxs149L-D46k_a2VzEd1yfi4qDE-P9szgnSQr=w1663-h879-s-no-gm?authuser=0)
    - Mẫu 04/DM Cập nhật dữ liệu từ excel đầy đủ báo lỗi: ![](https://i.vgy.me/lLAqw2.png)
    ![](https://lh3.googleusercontent.com/pw/AP1GczNGZINCpiNb73uJieqBFzMJTzqobjM6skYy5BFMIe7JVMemzP7a6zuJI7CakBRGSwUq3ZopuK-DBQ6ZAJBOjvRyNdZ-wdHJodzVn5uU9rXvS6RoBLOEyMFXxQfCRt9IMbEv7uOQMpn1_6uULJvkNi9T=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724#issuecomment-26195

## [v.3.26.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604160-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczOGSEEd85eAui3Vr2iCdzGTqiaeo5jotwYeibxWxTLRFLU828r4o6KbxjlB99tT7uZEwVWnJcuP2Q6erJ3EqEyWRxp-SiKFkRk4GwyDtfuPv_o1jK_qMIPkFHZOnMN8uSVyk9EoAihpsUYoor5NK-8z=w1287-h870-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN1ublVWsMEoAakb-M4i0XkCxxkfWAXKhhrJUXltuHMk_zHFf_1RB7KyeIh1CdCiwek6R20qUv7TgrCAB95FNIiB_AMra34wq6UMqwk8bYLgpOz1ppIMhLNLyb7mAnVLnCjxIcOsknsw4bZLPDRFbdx=w1654-h879-s-no-gm?authuser=0)
https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604150-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu 02 (nhân viên) dữ liệu BV Tâm Minh Đức.
![](https://lh3.googleusercontent.com/pw/AP1GczOwHkpr-y9OUe4GJknrg9vfSMc9jP5LoYnZLw0Jy5Ag3kIw27rTZ0w6qM-VBcYlcqc93PG8Q3HrfHiUDdz2_dfGAJFK4e8mTK5L9oCthZzYinaLwfhJPm9GTbcxQsoHNGxJvFnEtd6zFKpOI7cuq9L7=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-26183

## [v.3.26.0414.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604142-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604142-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604142-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: **MẪU 03** khi xuất XML hoặc XML ký số báo lỗi: Do cột **NHA_SX** có ký tự `&`
![](https://lh3.googleusercontent.com/pw/AP1GczPK42HLfAfoaJyURDk_6vP2plHwlFnPoT0jfbh-rfw4KAn4zfKPsnNJdysvVpUQ933BRSAdsrx6wEkJYA31pTIm47mQe4u7s0Vls2QRhnPsVEsvu4fBLAyzMis6dkmXmHVyDZZlBklp0LqWIXCRlm-y=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-26107

## [v.3.26.0414.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Form 02 : Lỗi Add danh mục bằng file excel không lưu được ngày cấp chứng chỉ hành nghề và từ ngày, đến ngày
![](https://i.vgy.me/0KCmQ7.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695
- 📕: Bỏ ràng buộc trường DEN_NGAY cho Form 5 và Form 6

![](https://i.vgy.me/LToFmC.png)

![](https://i.vgy.me/XrMbP5.png)

## [v.3.26.0413.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604133-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cập nhật dữ liệu từ file Excel theo mô tả: [XML130/Thong-tu-12-BTC/Xuat-xml-danh-muc-Thong-tu-12.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Xuat-xml-danh-muc-Thong-tu-12.md) cho 6 mẫu Thông tư 12.
![](https://lh3.googleusercontent.com/pw/AP1GczN13iYsELouAGpqj7SwsQ7yqUDv2YEp12Y9euB0c9YCKeYHuK1C_K-XUqhuXX4kqSMw3lP-KJkfF7zn7YLdReCoN2zrMJXuqPeDkuLMSH6mW7Jr4jedqtWqOZMRimeud3DywZf6jmMsSNde5F3a3Ho3=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMcXbPrj0vfvNfAEk2luVRA9SqyPeUlpkuOofidGN1JCkmTARkmqbJAoMpAm6CDJMJFNmCha0jUSe1Z8bldpMHQ87rvWai2fVJ3ErZTAz0Q6Pub0kJG-ucvh58tRms8I69rQTB32repXlVtPWbCall8=w1663-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczNcTKRvniXzg2VoXnRh6vNVaDCbXVbNkrCWzmvAubgzBygYttrrqcD7133s0RvJZ3tGzInPwQtXIRsvkU7IkUdM7nMXJUwMIu_XrEOTGWRQRuzLWB9X4ID7WXC8yeUN_7SESn29L6AxPzdYgGPHH192=w1658-h879-s-no-gm?authuser=0)
 - ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724#issuecomment-26035

## [v.3.26.0413.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604132-NasDHSolutions.json)</sup></sup></sub>

1. Sửa lỗi Mẫu số 3:
	- DM3 Xuất xml ký số lỗi -> phần mềm vẫn báo ký thành công và thông báo 3 lần và có 1 lần trống:
	![](https://lh3.googleusercontent.com/pw/AP1GczNi9XaOB4wAOZ0CAR0cu1UaXC0ofrlFrdGE5QpU7ZjHMxBZAuehZ71PnzGeZ4315vWo19I4ELw68BIux2SnvBa7jJvSREG5Q04QL67moNs1jCMQ5GtJFSkkpoeRc1d85ouH0_3a1Q4cvksi7DJ-RY4q=w1654-h879-s-no-gm?authuser=0
    - Không lấy được Đơn giá lên form và xuất file:
    ![](https://lh3.googleusercontent.com/pw/AP1GczNOXO6W4LMRtSU5TX6D85y2fJOZs4T3vY-og15jVCq0NsSqe2YHWl1ZjYvv904aKO6KpCNhRJZcY4rsw-C_9ywVnF_fCsrPGCl2hmAEsxLkOKhqibbEpnSPZhJajCYJHThqyE3hOFzPQaAGJYNbqWAJ=w1654-h879-s-no-gm?authuser=0)
2. Sửa lỗi Mẫu số 4:
	- DM4: xuất XML không ký số phần mềm vẫn báo ký số thành công. Xuất xml ký số lỗi -> phần mềm vẫn báo ký thành công và thông báo 3 lần và có 1 lần trống:
    ![](https://lh3.googleusercontent.com/pw/AP1GczO-LodmjLvl9r2bIF3l3fq6rHC5p4uzVbdHkc_zQhzbXq6bgEJyXrBp2-mIM7jsp--GHoi_WHTeBepl9mX0PFELEg87cmQ8_su9_rlJ_n2FcU6fTkZPGsvNyl5qpIa4EVGi0uS372eJsODD36zzOEWa=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-26050
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-26072

## [v.3.26.0413.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Chức năng ký số và gửi bằng API Mẫu 01/BH theo TT12/2026/TT-BTC #726
- 🐛: Lỗi khi cấu hình gửi cổng chính thức
![](https://i.vgy.me/q0sYCv.png)
- ✨: Bổ sung thêm cấu hình url
![](https://i.vgy.me/5Ugefj.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/726

## [v.3.26.0413.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- 🐛: Fix lỗi Form 5 :
- check chọn để xuất xml bị thiếu so với số lượng đã check
- Check 1 dòng luôn báo lỗi chưa chọn dữ liệu
- Ràng buộc định dạng cột TU_NGAY và DEN_NGAY theo Thông tư 12
- Ràng buộc 1 số trường không được bỏ trống khi xuất XML.
- Nhập giá trị sai thông báo lỗi sau đó nhập lại giá trị đúng vẫn không lưu được.

![](https://i.vgy.me/tz1G9n.png)

![](https://i.vgy.me/TC8rOC.png)

![](https://i.vgy.me/zjNtra.png)

- 🐛: Fix lỗi Form 6 :

- Số lưu hành nhập quá 20 ký tự, phần mềm báo lỗi không cho lưu chỉnh lại vẫn không lưu được , các thông tin khác đánh dấu X đỏ bỏ phải tắt form mở lại
- Ràng buộc thêm thông tin khi xuất XML

![](https://i.vgy.me/waEBoX.png)

![](https://i.vgy.me/KB6zEA.png)

## [v.3.26.0410.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604103-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604103-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604103-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC #695
- 🐛: Mẫu 02/DM: Mã Khoa, Tên khoa lấy sai qui định TT12. Em và anh Bình đã có báo lỗi nhưng chưa có phản hồi -> Đề nghị cho phép chọn nhiều mã khoa, tên khoa hoặc tự nhập phần này
![](https://i.vgy.me/coq7zZ.png)
- 🐛: Mẫu 01/DM: Cách hiển thị lỗi khi nhập liệu không thỏa điều kiện, toàn bộ đều báo lỗi code, người dùng không biết sai chổ nào
![](https://i.vgy.me/yX4AeB.gif)
- 🐛: Mẫu 02/DM: Chức năng Thêm dữ liệu từ file excel không cập nhật được dữ liệu của 1 số cột.
![](https://files.catbox.moe/d2ykub.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0410.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604102-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC #695
- 🐛: Mẫu 02/DM: Mã Khoa, Tên khoa lấy sai qui định TT12. Em và anh Bình đã có báo lỗi nhưng chưa có phản hồi -> Đề nghị cho phép chọn nhiều mã khoa, tên khoa hoặc tự nhập phần này
![](https://i.vgy.me/coq7zZ.png)
- 🐛: Mẫu 01/DM: Cách hiển thị lỗi khi nhập liệu không thỏa điều kiện, toàn bộ đều báo lỗi code, người dùng không biết sai chổ nào
![](https://i.vgy.me/yX4AeB.gif)
- 🐛: Mẫu 02/DM: Chức năng Thêm dữ liệu từ file excel không cập nhật được dữ liệu của 1 số cột.
![](https://files.catbox.moe/d2ykub.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0410.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604101-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu 03 và 04 khi thêm mới dữ liệu
![](https://lh3.googleusercontent.com/pw/AP1GczMGGOY3wLFmG2w8M4qlHygHI2kKgmMzpvjdyc3rHGcAYkjB1ayfagP75OzQz6mZaktDnyI6tD601kk863X___ZiMNG_uiDGsUqiI5N_BqiLMaBdiq78vkhi9pthqpWd10gRzK1wltbfGC4iIiMwDzej=w1661-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP7ybwYTp9uUpzMS5U7h8EJSB6e-mR2ElpC6vnpQf8NE8_3c3fSPICQ0a15xwB3-tkPD8wn_mXKzt8ycUGZQEvV4FhrTtL3SJBodYsVGw4Mz9fZZdgOdDLzeQoUyjOOAJsNIEJ23SmShHv-PYo4gmdf=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-26003

## [v.3.26.0410.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- 🐛: Lỗi phát sinh mẫu 02/DM nếu Thêm từ Danh mục (Dư dấu phẩy)
![](https://i.vgy.me/MQe5Af.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0409.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604093-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604093-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604093-NasDHSolutions.json)</sup></sup></sub>

- 🐛: XML3176 `so_ngay_dtri` và `ma_loai_kcb` ghi nhận theo cập nhật [XML130/QD4570/ma_loai_kcb.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb.md)
![](https://lh3.googleusercontent.com/pw/AP1GczPRIOpPN3xieCcG36d1OW22brxSTOgRncj_EBzkpc9-YTK1vLuzi80oN9RKZFmppImTfJQ1nO9h7qeIESWoh-fmUtUs9_nJoqTe9OqDuq1u6tyrnOkOvebVlL9GaHJNPOBxZKZdkUlwZ8JNKBkmyNRO=w1290-h690-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPgwczAlKwIE1xoQB3qr5wZ_BWM55J3MrgIeDzxuF1giW9D566PHHX-KTIY8JWAmi3MIz1LCOTYV4n__vmyxkUP1j8Krp3Vjd2QdBGi2VbSqQM_cVwg1NxVWD0zz7lT1UqN-_BRLd27hWyXswFmmKbM=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/805#issuecomment-25916

## [v.3.26.0409.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604092-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Mẫu 03 và 04: `Đề xuất khi xuất file XML nếu DON_GIA_BH không có lẻ thì xuất file bỏ ký tự . và số lẻ phía sau.`
![](https://lh3.googleusercontent.com/pw/AP1GczMd7AAh9jhiO3qtr3bhV8My1Lh4qaw7tYb1zmbD5s7vGXd1AyN5h1J_NCX5-SEsjN9qs-4AHnrCOYUxiSP99FzABqqG7-Bx1WHxmD4bPh7fZJiExHWIauNXvV29zfLpa0zWjUfGNa8pT5uPsW0PHfUP=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMueJIIsp34W_A5EwIj2KXTA83DIEe2JZSXZbbiTs_eUKBDCHN76utFcvZTiY8xxa0YZDsKo4-Ji2IGtBFJyhg-6jl5VUINQkEjuyufoU-Ha0Tki2CrbESVNbi6oBn7H2cyJZi43myWiuY4q31PvfDp=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25989

## [v.3.26.0409.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- 🐛: Fix lỗi xuất xml và xuất xml ký số
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Chức năng ký số và gửi bằng API Mẫu 01/BH theo TT12/2026/TT-BTC #726
- 🐛: Hiển thị các thông báo lỗi nếu gửi cổng không được.
![](https://i.vgy.me/veK6Au.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/726

## [v.3.26.0408.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604083-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604083-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604083-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ tính tiền chí phí gói VTYT vượt 45 tháng lương cơ bản theo mô tả: [XML130/Goi-VTYT-theo-thang-luong-co-ban.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Goi-VTYT-theo-thang-luong-co-ban.md)
![](https://lh3.googleusercontent.com/pw/AP1GczPFLTCiJi2h6F5iijH5kAm5DvbJ32MyS4VJc7PyAnaW0N6WKKYr-FhxFAq0OYrl5DAHrmxtw1Mg_Aff-PL4xYJCdVWwyIgBW_8t3DvR-tRfB9qewxoHj_rC7hXIVg0mlvMQk488BkjFB0r74GcyLV8c=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/723#issuecomment-25824

## [v.3.26.0408.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604082-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604082-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604082-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật ghi nhận cột XML3.GOI_VTYT theo mô tả [XML130/QD3176/Table xml3176.bang03 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang03%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPFLTCiJi2h6F5iijH5kAm5DvbJ32MyS4VJc7PyAnaW0N6WKKYr-FhxFAq0OYrl5DAHrmxtw1Mg_Aff-PL4xYJCdVWwyIgBW_8t3DvR-tRfB9qewxoHj_rC7hXIVg0mlvMQk488BkjFB0r74GcyLV8c=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798#issuecomment-25972

## [v.3.26.0408.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604081-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi mẫu 03 và 04:
1. Mẫu 03:
	- Xuất excel - dữ liệu đầy đủ bỏ ràng buộc cảnh báo thiếu Nhà thầu và Loại thuốc,... vì xuất ra là để cập nhật các thông tin:
    ![](https://lh3.googleusercontent.com/pw/AP1GczPMhlf7h6h4mm830DoLiq_99ndtPk1OCLyKncw09RDYb6IcGdWPHVhF9PAhCnaVE1wAYowjeeF_byZqedk2Oi5RITuEB-jUqI5RfRl0C6fzpBi7zAgaAfX4lAxqrjy-0JciYDAJufHkrwaAgUfaiStQ=w1654-h879-s-no-gm?authuser=0)
	- Khi chọn 1 dòng bấm chỉnh rồi bỏ qua hoặc lưu lại thì phần mềm chọn lại dòng đầu danh sách -> Giữ nguyên dòng đang chọn chỉnh:
    ![](https://lh3.googleusercontent.com/pw/AP1GczP_XqhE_3YMb9HAVF6syThvP2LLeF2CUrXiL0YoB9xfFouLnDyI_CiX7fTHwqWjP3rtpwWOiRhJZjQdI7r6Pu-yia-O_XEO6ekR2WlRTp9jeBoJZvzFyZgOBcVnp9E9f37AQ-RSVWKDUqraPPztJSTq=w1661-h879-s-no-gm?authuser=0)
	- Thêm dữ liệu từ anh mục bỏ các ràng buộc thông tin thiếu:
    ![](https://lh3.googleusercontent.com/pw/AP1GczNH10yQEjOo-EyNE3lDHO3tZ1w3gq91D1BUMNugPy6IUD_Zu8S1QmzQgy5n5-rnH4FVJBejZ1FCe_7cq-lY08tRHg75H4LhGj7SwHY6_VmvHtxUEjma1etrRJUG5Z6421PgNsOLYI8SdPWDJqz2JhIN=w1658-h879-s-no-gm?authuser=0)
2. Mẫu 04:
	- Nhóm VTYT chưa lấy tên nhóm:
    ![](https://lh3.googleusercontent.com/pw/AP1GczPeoolQBCWIER8RFVg2cl9FOrRSKkCnJkw2vFukUxpaa-ANCLckw1Pwd7OFdamL6VGCY4vW3iYDe668Lx9VlBLdW1H1MIe6-Jr5hju0J2Ba4mbe4weSkIgZVJetKb7q-tQAA8bmTYuFdzTWtmV4a5iu=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25953

## [v.3.26.0408.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API #724
- ✨: Mẫu 02/DM Nhân lực: Đề xuất cột Vị trí (<VI_TRI/>) cho phép bỏ trống không bắt buộc chọn. Khi xuất XML thì giá trị để trống luôn. Nếu để 0 cổng sẽ báo lỗi
![](https://files.catbox.moe/38hdkq.gif)
- ✨: Mẫu 03/DM (Thuốc, Máu, Chế phẩm): Đề xuất khi bấm nút Thêm-> Chọn từ Danh mục thì trường nào thiếu chỉ cảnh báo thôi nhưng cho phép người dùng thêm vào được. Hiện tại canh rbaso và không cho thêm khi cập nhật thủ công
![](https://files.catbox.moe/gga733.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

## [v.3.26.0407.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi XML bằng API cho mẫu 09/BH Hồ sơ điều chỉnh theo TT 12/2026/TT-BTC #727
- Do cổng lỗi nên chưa test được.
![](https://files.catbox.moe/gu4604.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/727

## [v.3.26.0407.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Chức năng ký số và gửi bằng API Mẫu 01/BH theo TT12/2026/TT-BTC #726
![](https://files.catbox.moe/0z98z6.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/726

## [v.3.26.0406.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604061-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604061-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi danh mục Thông tư 12
1. Mẫu 03:
	- Nhập sai dữ liệu lưu phần mềm báo lỗi dạng code, chỉnh lại đúng vẫn báo lỗi đó không lưu được -> Chuyển sang báo lỗi dạng thông báo hoặc chỉ cho nhập số ký tự giới hạn và cho lưu khi chỉnh lại đúng:
	- Cảnh báo thiếu Nhà thầu, Loại thuốc thì không lưu được dữ liệu, nhập vào thông tin gì cũng báo lỗi X đỏ và không lưu được dữ liệu , phải bỏ qua tắt form mở lại mới mất X đỏ:
    ![](https://lh3.googleusercontent.com/pw/AP1GczMwa5geamu9tFp3WbtDARMkjI2e2n-D9f30acv1nZkW9L_8MGi-Fdjhey92p-fX06mt9s3pLbI03fh__5fWKjWBKUNS348aI4lh9T_FA7JhHZGcKDXQT3Sc21T2YZYBo0ET_T_DMZSgSCAOy1vlxDHZ=w1654-h879-s-no-gm?authuser=0)
	- Xuất excel - dữ liệu đầy đủ bỏ ràng buộc cảnh báo thiếu Nhà thầu và Loại thuốc,... vì xuất ra là để cập nhật các thông tin:
    ![](https://lh3.googleusercontent.com/pw/AP1GczMatI-uA4SryF3O-x9c6EAPfuB1VK0M1o2klJsgbFKmgcA-82kolSzIpuIsNvG5jmaGdf6MWJN1C0lrbh20SYLbl4vEnwEdnOLfBLlxvF7ikqfiVHxT8oq1IoIEnULNptuQpQEmSGKeJP7aoU7s8iAz=w1658-h879-s-no-gm?authuser=0)
	- Nước sản xuất ghi tên nước không phải ghi mã viết tắt:
    ![](https://lh3.googleusercontent.com/pw/AP1GczPrmsd3MtmZQWavZHeJZRm5WycOAMeSrzv_uNr5MQODkg76bYAT2wgAlFLXx7tewr5pNAjoItCLq0wWQzwMZmys2ZJQzHGScqvwPlXFoaZkGONTZERvyU5zEM_CY4vZKD0pF4HgDY4p6k-q2OZgASdX=w1658-h879-s-no-gm?authuser=0)
2. Mẫu 04:
	- Lấy sai dữ liệu nhóm VTYT và nước sản xuất:
    ![](https://lh3.googleusercontent.com/pw/AP1GczOF1LA-vVlr18Ujl2yf_dYLJgPbWKtX0RkCb6ddgk-ODOysVfXIXYCC8EB8Te1KwI8kKN1iXZu_N-NwzJ0eq9cPeD9hebIWCGrmdpVfO_8F9UCFeGOVnzkqJSaINm9YRQOkymkTqC8F-e9ibeUiT4f8=w1563-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25854

## [v.3.26.0406.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724
- Thực hiện build lại:
```
	- Bổ sung chức năng Xuất XML ký số, và gửi BHXH theo mô tả cho 6 Form danh mục và Form Chi tiết điều chỉnh
	- Click trực tiếp vào nút XML : xuất file XML không ký số
	- Click menu XML ký số : xuất file XML ký số (nếu ký thành công)
	- Click Gửi BHXH : gọi hàm gửi BHXH theo cấu hình
```

## [v.3.26.0405.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

- Bổ sung chức năng Xuất XML ký số, và gửi BHXH theo mô tả cho 6 Form danh mục và Form Chi tiết điều chỉnh
- Click trực tiếp vào nút XML : xuất file XML không ký số
- Click menu XML ký số : xuất file XML ký số (nếu ký thành công)
- Click Gửi BHXH : gọi hàm gửi BHXH theo cấu hình

![](https://i.vgy.me/yUFYKV.png)
![](https://i.vgy.me/s0nKQ5.png)

## [v.3.26.0403.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604032-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu 03 và 04
	- Mẫu 03: Yêu cầu Thêm dữ liệu excel bỏ ràng buộc dữ liệu MA_THUOC (Lỗi do em test chưa kỹ nên yêu cầu thêm) chỉ ràng buộc dữ liệu cột MAHH (do hiện tại nhập gì cũng được thì không cần ràng buộc trống):
	- Mẫu 03: Gửi XML báo lỗi 1 số thẻ dữ liệu như SO_LUONG (không phải dạng số), BO_PHAN_VT (không nằm trong danh sách) -> dữ liệu không có thì để trống không để số 0 TLHH_BQ, TLHH_CB, BO_PHAN_VT.
	- Dữ liệu nhập sai bị treo phần mềm (Nhờ code fix lại ở tất cả các ô nhập dữ liệu).
	- Mẫu 04: Yêu cầu Thêm dữ liệu excel chỉ ràng buộc dữ liệu cột MAHH bỏ ràng buộc trống dữ liệu cột khác (do hiện tại nhập gì cũng được thì không cần ràng buộc trống).
	- Mẫu 04: Tích chọn xuất excel vài bệnh nhân mà phần mềm xuất hết danh sách, XML nhiều dữ liệu bị dư số thập phân, XML sai dữ liệu thẻ STT.
	- Mẫu 04: Gửi XML báo lỗi TYLE_TT_BH , SO_LUONG không nên thêm số thập phân.
	- Mẫu 04: Dữ liệu nhập sai bị treo phần mềm (Nhờ code fix lại ở tất cả các ô nhập dữ liệu).
- ✨: Mẫu 03 và 04 => Bổ sung chức năng xuất và import excel dữ liệu đầy đủ.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25768

## [v.3.26.0403.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- 🐛: Fix form 5 sai giá trị cột TU_NGAY và DEN_NGAY khi nhập dữ liệu từ Excel
- 🐛: Fix form 5 lỗi cột DON_GIA thêm dữ liệu từ Excel
- 🐛: Fix form 5 lỗi cột SO_LUONG_CGKT có phần thập phân sai định dạng khi gửi cổng
- 🐛: Fix form 5 hiển thị thiếu thông tin trên lưới
- 🐛: Fix form 5 - 6 chọn lại dòng vừa chỉnh.
- 🐛: Fix form 6 Kiểm tra bỏ trống thông tin khi xuất XML

![](https://i.vgy.me/uliRTR.png)
![](https://i.vgy.me/QUsFnr.png)
![](https://i.vgy.me/7WpQSf.png)
![](https://i.vgy.me/n7V1Xy.png)

## [v.3.26.0403.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

- Bổ sung cấu hình BHXH gửi XML Thông tư 12

![](https://i.vgy.me/A8ngM4.png)

## [v.3.26.0402.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604022-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604022-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604022-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC bằng API
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/724

- Bổ sung cấu hình BHXH gửi XML Thông tư 12

![](https://i.vgy.me/A8ngM4.png)

## [v.3.26.0402.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604021-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sửa lỗi: Mẫu 01 và 02
- Mẫu 01: Chỉnh dữ liệu khi có trường dữ liệu không thỏa điều kiện thì bị báo lỗi chéo đỏ, sau đó không thao tác được gì, phải tắt pm mở lại.
- Mẫu 01: Chức năng xuất excel lỗi, sau khi chọn nơi lưu trữ bấm Lưu là xuất hiện lỗi
![](https://files.catbox.moe/eyfo31.gif)
- Mẫu 02: Cổng bắt buộc tất cả các trường dữ liệu đều phải có dữ liệu, nhưng phần mềm hiện vẫn chưa bắt buộc phải nhập liệu các trường
- Mẫu 02: Chức năng chỉnh, khi còn 1 vài ô chưa thỏa điều kiện thì phần mềm báo lỗi, sau đó chọn lại nhưng không có tác dụng, không lưu được, bỏ qua cũng không được. Hoặc đã chọn chức danh nhưng vẫn báo lỗi yêu cầu nhập chức danh
![](https://files.catbox.moe/w8det3.gif)
- Bổ sung chức năng xuất và import excel dữ liệu đầy đủ.
![](https://files.catbox.moe/w8det3.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0402.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- Bổ sung xuất Excel và cập nhật dữ liệu bằng File excel đã xuất theo mô tả cho Form 5 và 6

![](https://i.vgy.me/zLIhqH.png)

![](https://i.vgy.me/uJ92g0.png)

## [v.3.26.0401.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604013-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604013-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604013-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sửa lỗi: Mẫu 01 và 02
- Mẫu 01: Tích chọn xuất excel vài bệnh nhân mà phần mềm xuất hết danh sách, Xuất XML sai dữ liệu thẻ STT:
![](https://files.catbox.moe/ht10rm.gif)
- Mẫu 01: Dữ liệu nhập sai bị treo phần mềm:
![](https://files.catbox.moe/q8inw9.gif)
- Mẫu 02: Tích chọn xuất excel vài bệnh nhân mà phần mềm xuất hết danh sách:
- Mẫu 02: Dữ liệu nhập sai bị treo phần mềm:
![](https://files.catbox.moe/m9o694.gif)
! Mẫu 02: Xuất XML thiếu thẻ dữ liệu , sai giới tính -> Dù không có dữ liệu thì vẫn phải xuất file đủ thẻ:
![](https://files.catbox.moe/zei4m2.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0401.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604012-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604012-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604012-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi: Mẫu 03: Lỗi chức năng nhập từ file excel dòng cuối file mẫu bắt buộc phải có dữ liệu TEN_HOAT_CHAT, TEN_THUOC, DON_VI_TINH, MA_DUONG_DUNG (nhập gì cũng được).
![](https://lh3.googleusercontent.com/pw/AP1GczNUccbOep2JvuD3s5Kmv7E0YyhToyxg8iPS9orStTfHu3sxwLy0OdgPmZJb53cd32K4oy26BWhN7Vcm9T-ulY0AfzzHGq0bjIphiyGSjzTtWZuk5CT-cSCiw-f7faDRT8QPNuW5P2YeD6r9FPVh1jXr=w1659-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMEa9CMBVswPd95IyjPEs84_nkxC3NsHe4DEgF8ur-YVxh7a-nQAKlnxOZheVD9r5hLnrFA45APlP-xWZVX9XbXWNdp5-EfuOZ-CVNdmtKva5Nv74TDyQB-Fi51jTYkCGLcZ1f5ta7-QjvIDVqc5lhI=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25703

## [v.3.26.0401.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604011-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604011-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604011-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Mẫu số 03 và 04, danh mục Thông tư 12.
	- Mẫu 03: Tích chọn xuất excel vài bệnh nhân mà phần mềm xuất hết danh sách:
	![](https://lh3.googleusercontent.com/pw/AP1GczNg3qN27k-4oXO1q6ZgfZ_S9a-RNyTyNhVrHNUD0qnz32YKUucpVH6bzhI_IZg4Ya7Ga2Ad8F7kgQWCwfj6rYQadCtIi3nOf34t29V-IF4NZ39JDCA-tk7lX7L8sKTzMvuJ4v2skV0mi8mV8luAMQUZ=w1656-h879-s-no-gm?authuser=0)
	- Mẫu 03: Dữ liệu nhập sai bị treo phần mềm và nhập được số âm:
	![](https://lh3.googleusercontent.com/pw/AP1GczMQ7rzkxi6cUcOeYOzbO7cL5M2UXURW1T1NEqVVyefGaTRkf2TP_nHc8iLBOLC4YWj3ljP82614qotUeV91Vi2Lav-HTkfVRXO0j53mySxSodTW5b-8A_iovbAfaQlwPvorubFjPlNovHKVFLOeSUBo=w1658-h879-s-no-gm?authuser=0)
	- Mẫu 03: Xuất XML gửi cổng BHXH báo lỗi các thẻ dữ liệu không phải dạng số (dư số thập phân):
	![](https://lh3.googleusercontent.com/pw/AP1GczMNnFiMUufyeAxmXZFDpQD00aa3gct38HE80Kplgg9uQiPLRAWltgF-LaePcXJCKG0IfcVudYBdpHeCeq-d7-Yl2FrGWkCBnJClpaorzbsB4jZApAKtvhr2M55L6Iw0RKv3yDsYYABuBY2vK-XvFkZn=w561-h778-s-no-gm?authuser=0)
	- Mẫu 04: Dữ liệu nhập sai bị treo phần mềm:
	![](https://lh3.googleusercontent.com/pw/AP1GczOOg1fOB2BS2RauvGg0CH8VZBrHFEausersYApYnsCap9uQ_-sb_o316u2Tkm6SmR6E1TAsLrWlP0LpvjbEDE-KEFhb0Ez-QEoZzBXpnmtZaKaYCQllsyXz-oz09U4GyTia1pz2MCAwnqVnstYhwV7v=w1654-h879-s-no-gm?authuser=0)
	- Mẫu 04: Tích chọn xuất excel vài bệnh nhân mà phần mềm xuất hết danh sách, XML nhiều dữ liệu bị dư số thập phân, XML sai dữ liệu thẻ STT:
	![](https://lh3.googleusercontent.com/pw/AP1GczPquV78hTOhEMTJbrTHc6onS5hvE_VO7uT9UbhmwnKCWWbFyDfet44HwcZpdcLEoXch6_oi13ph0k-9uug-yoXIcuI3wAspJAur0NDzYvV0fap2znPYJfw007kehJaKpUIMD1HchbbO1uqb3kCenHXi=w1229-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25652

## [v.3.26.0401.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32604010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- Fix Form 5 Không cho phép lưu giá trị số nhỏ hơn 0

![](https://files.catbox.moe/wyib83.png)

- Fix Form 5 xuất XML thiếu giá trị thẻ TU_NGAY và DEN_NGAY

![](https://files.catbox.moe/q0enwf.png)

- Fix Form 6 không lock form khi nhập sai giá trị.

![](https://files.catbox.moe/bsuhvr.gif)

## [v.3.26.0331.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603312-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603312-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603312-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật ghi nhận cột XML3.GOI_VTYT theo mô tả [XML130/QD3176/Table xml3176.bang03 - [Phụ lục - Mô tả XML3176].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD3176/Table%20xml3176.bang03%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML3176%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOvYw_57KUN5gqDGbozTsDSQFr4oNzYLwJqSToLp14yPhSLVaCCUBklgb_vgHbbQ60tW43fT8q7LkFIXIkot_xShl-Jw1jTWDimtY1bqktGRmKSps9YtGl4jIFPX0VwspDUlaIGQuzi75Nq_cgYtRhX=w1288-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798#issuecomment-25667

## [v.3.26.0331.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603311-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695
- 📕: Form 5 Điều chỉnh load đơn giá và giá thanh toán theo mô tả, các thao tác thêm hoặc chỉnh chỉ cho phép chỉnh cột GIA_THANH_TOAN

![](https://files.catbox.moe/wtot6a.png)
![](https://files.catbox.moe/ktpba2.png)

## [v.3.26.0331.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603310-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi ghi nhận GOI_VTYT.
![](https://lh3.googleusercontent.com/pw/AP1GczPvNJ0And6Er1jPjmnDIK1YtaVvFw4n7ZTek-EMUzQATlfrfYgRKoEuwrhzXZ5rHjD3G4YKW44LebIWaw0ol14-FML7uKzU8_0f_cmGM1abZMOHQLN-xx8QwjVMtSsz810PJtX7zbXhihma2qbl40ss=w1188-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798

## [v.3.26.0330.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603301-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML3176 ghi nhận sai trường GOI_VTYT so với qui định QĐ 3176.
![](https://lh3.googleusercontent.com/pw/AP1GczObQW1U_B2Xek1XnDuhY98zYYcjMvYW3KZ8WPQOPTvxsmojX8tyMMVNth33-myKccvvOb6Y7IfDw4vC5GmT0U6iq_Jlu1HjNy2YlefqfvIRGnTSB0MEbp3zO9E2sZqqEQrd6qdQsVuR77skMVASF0Sq=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/798

## [v.3.26.0330.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
- 🐛: 1 số thông tin bị sai chữ, sai thứ tự, không lưu được dữ liệu:
![](https://files.catbox.moe/p9wiyx.png)
- 🐛: Thống nhất thông tin các tiêu đề và sữa lỗi không lưu được thông tin của trường 'Thông tin gốc'
![](https://files.catbox.moe/ogvzpj.png)
- 🐛: khóa chức năng gõ chữ vào Trạng thái, chỉ cho chọn từ danh sách.
- 🐛: Tên chức năng thêm số mẫu vào để dễ nhận biết.
- 🐛: Treo phần mềm khi quên chọn trạng thái lúc chỉnh.
- 🐛: Xuất excel tích chọn xuất vài bệnh nhân mà phần mềm xuất hết danh sách.
![](Xuất excel tích chọn xuất vài bệnh nhân mà phần mềm xuất hết danh sách)
- 🐛: Tích chọn tất cả bỏ chọn tất cả thứ tự danh sách bị thay đổi.
- 🐛: Xuất XML thiếu thẻ khi không nhập đủ dữ liệu.
![](https://files.catbox.moe/272qig.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0327.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603272-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603272-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603272-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- 🐛: Fix Mẫu 05: Không lưu được Quyết định phê duyệt danh mục kỹ thuật

![](https://files.catbox.moe/bi9t2r.png)

- 🐛: Fix Mẫu 06: Xuất XML thiếu thẻ dữ liệu.

![](https://files.catbox.moe/oyqq1u.png)

## [v.3.26.0327.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603271-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603271-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603271-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Form 03 và 04:
	- Mẫu 03: Vẫn không hiển thị đường dùng và dạng bào chế, không xuất được XML, excel dạng bào chế, Vẫn còn lỗi và treo phần mềm khi chọn Bộ phận.:
	- Mẫu 03: Khi tích chọn vài hồ sơ bấm xuất XML xong hoặc cancel bấm lên danh sách thì danh sách bị lỗi mất dòng, dòng trùng lặp, tự tích chọn:
![](https://lh3.googleusercontent.com/pw/AP1GczM5FxmpzEr5MzqYbMzF47Yd2SYIApItTYDhLlkNEt5L0t-zifJduPJE3NoJMqcgblwTQBx42v43Oln_PyTFxr6PncJfP5JpJsfEgSId0SeJCh_Ja3WD9AujvD9ToirTrNqpfDe34zd6ua2RXOujQUlf=w1658-h879-s-no-gm?authuser=0)
	- Mẫu 04: Nhập sai dữ liệu phần mềm khóa form và các chức năng khác không thao tác được phải tắt phần mềm mở lại:
	- Mẫu 04: Bấm chỉnh rồi lưu hoặc tích chọn tất cả rồi bỏ chọn thì danh sách bị đổi thứ tự, xuất excel sai STT:
	- Mẫu 04: dữ liệu dạng số có thể nhập số âm, nhập sai thông tin bị treo phần mềm, không chỉnh được tỉ lệ thanh toán (nếu không cho chỉnh thì khóa lại):
![](https://lh3.googleusercontent.com/pw/AP1GczMmInZ9DQU0sYmInrAdccruYwRuXNfUWgjSHPFFaBKpmXl1K-eqnPFIr_78oN1Ae1kaYmrIKDBVkRj9ZXYYDF6kIqYgRUMUj0-fN5DywuiY_gFSutJUD5XBP1BQ-pnUG8FbuL2R_MFauUtYL--HTF5p=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695#issuecomment-25440

## [v.3.26.0327.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Form 01 - Tích chọn tất cả rồi bỏ qua vẫn đổi thứ tự trên danh sách, Bấm xuất xml rồi bấm lên danh sách thì mất các dòng không có chọn, tự tích chọn, bị khóa 1 số dòng không chọn được, bấm xuất excel thoát thì danh sách cũng bị đổi. 
![](https://files.catbox.moe/vqaaub.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0326.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603263-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603263-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603263-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC
- Bổ sung Menu trên phân hệ Reports theo thứ tự: Danh Mục (các form danh mục đang thực hiện ở Admin), Tổng hợp chi phí (đang có), Điều chỉnh chi phí (form mới). Xử lý thống nhất tên menu giữa 2 phân hệ: Reports và Admin, tên bám sát với tên mà TT12 qui định.
![](https://files.catbox.moe/epxsar.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0326.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603262-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC
- Bổ sung Menu trên phân hệ Reports theo thứ tự: Danh Mục (các form danh mục đang thực hiện ở Admin), Tổng hợp chi phí (đang có), Điều chỉnh chi phí (form mới). Xử lý thống nhất tên menu giữa 2 phân hệ: Reports và Admin, tên bám sát với tên mà TT12 qui định.
![](https://files.catbox.moe/d3wzi1.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0326.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603261-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xây dựng chức năng tiếp nhận, tạo lập mẫu 09/BH hồ sơ điều chỉnh, ký số, gửi cổng tiếp nhận theo thông tư 12/2026/TT-BTC #696
![](https://files.catbox.moe/xsvddr.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/696

## [v.3.26.0326.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695


☑ Form 5 DM Cận lâm sàng
- 🐛: Fix : Chức năng thêm dữ liệu từ danh mục: Chưa load được đơn giá dịch vụ

![](https://files.catbox.moe/v2nriv.png)
![](https://files.catbox.moe/2xxwlm.png)

- 🐛: Fix Chức năng xuất XML: thông tin thuốc phóng xạ kèm theo nếu không nhập ở danh mục thì khi xuất XML không có các thẻ này nên gây ra lỗi sai cấu trúc.

![](https://files.catbox.moe/51zld0.png)

---

☑ Form 6 DM Thiết bị

- 🐛: Fix Chức năng chỉnh dữ liệu: trường năm sử dụng có định dạng dữ liệu không đúng khi hiển thị dạng thập phân.

![](https://files.catbox.moe/dxq46u.png)

- 🐛: Fix Chức năng thêm dữ liệu từ file Excel: file có nhập thông tin mã máy nhưng lúc import thì báo cột này trống

![](https://files.catbox.moe/864jyp.png)

## [v.3.26.0325.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603253-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603253-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603253-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ✨: Xuất file XML và excel xuất ra thì phần tên file như excel thì có ghép thêm ngày giờ xuất, tên file XML thì có thêm tên mẫu và ngày giờ xuất để dễ phân biệt.
- 🐛: Lỗi **Form 02**:
- Chức năng Check chọn tất cả ở các form danh mục khi check chọn rồi bỏ chọn thì thứ tự các dòng dữ liệu bị thay đổi liên tục
- Khi chỉnh rồi lưu dữ liệu thì thứ tự các dòng cũng bị thay đổi liên tục
![](https://files.catbox.moe/rd9gu4.gif)
- Mẫu 02/DM và 03/DM xuất XML hoặc Excel bị sai STT
![](https://files.catbox.moe/6n3odv.png)
- Form và mẫu 02/DM xuất XML hoặc Excel lấy sai thông tin Giới tính
![](https://files.catbox.moe/4cwvz1.png
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0325.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Lỗi **Form 02**:
- Chức năng chỉnh dữ liệu: ở form 01/DM thì chỗ Ngày chỉnh sửa không có tác dụng khi click vào và tự động lấy theo thời gian của hệ thống, còn ở form 02/DM thì có thể chọn và lưu tùy ý.
![](https://files.catbox.moe/kfkbym.gif)
- Ở cột Tài khoản cập nhật cuối cùng vẫn chưa tự động lấy theo tài khoản đăng nhập
![](https://files.catbox.moe/jo3qch.gif)
- Nhập Quyết định chuyển giao kỹ thuật báo lỗi 
![](https://files.catbox.moe/7scm10.png)
- Chức năng Xuất XML vẫn còn lỗi khi gửi tiếp nhận
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0325.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Lỗi **Form 02**:
- Lỗi khi chỉnh danh mục nhân lực trưc tiếp trên lưới
- Lỗi không chọn hồ sơ vẫn xuất được XML
- Họ tên có chức danh, Vị trí không hiển thị hết thông tin
![](https://files.catbox.moe/2dbirj.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0325.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi **Form 03 và 04**:
1. Sửa lỗi: Mẫu số 03/DM `Danh mục thuốc, máu, chế phẩm máu`
	- Giao diện lần đầu mở bị khuất một số nút, chỉ khi bấm vào một nút nào đó mới load các nút đủ:
![](https://lh3.googleusercontent.com/pw/AP1GczPSjVhYF6g_GduJcPStZVlyjPGXJHORGbFowRgJYXsz2y_2PbnaqKk2CZMT_ecDmRoE0zCr3sf-Of1F7Snznnz6UvkK8bXK-xY1pGzD_MNTb-jJo5cGsMrqb7kLIy7ocK-8O2Rt6wxBDv27STVRSdSJ=w1654-h879-s-no-gm?authuser=0)
	- Chức năng xuất excel và thêm dữ liệu từ file excel: File excel xuất thiếu cột `MAHH` nên khi thêm dữ liệu báo lỗi: 
=> Chức năng xuất Excel từ form là mẫu Excel theo chuẩn cổng BHXH, phục vụ để upload lên cổng nên sẽ không có cột MAHH. Chỉ có chức năng xuất Excel mẫu (phục vụ import) mới có cột MAHH.
- Chức năng click chọn dòng dữ liệu: Khi click chọn tất cả và bỏ click thì vẫn còn dấu tích chọn ở 2 dòng đầu tiên:
![](https://lh3.googleusercontent.com/pw/AP1GczM_OMT9j9qg4kC6lLQLmhoc0sjXxDe4bQeJ9dXWbqy3zeLUVWYeCrDolLFBPIyzYvwfwXwlSVZmdo9BocCv9R_58klPJyZvfg4IdXhyVqDQh2BtNjnxr-MeWXLwymF_cBD4kxCGSxhLL0NFh5COaz6V=w1661-h879-s-no-gm?authuser=0)
2. Sửa lỗi: Mẫu số 04/DM `Danh mục VTYT`
	- Giao diện lần đầu mở bị khuất một số nút, chỉ khi bấm vào một nút nào đó mới load các nút đủ
![](https://lh3.googleusercontent.com/pw/AP1GczOseL-RIvikotN3jd4I5lGY2yVcc92AFUyp04Kljz76auBTWHjFEThTb5tRT3Lw2_G9UzvsdXDZllg3_6VeJkrXifq1SH5Y-uPpcFKi0UngBwHMF5SjUiKGhBX3eDOALZzMdCjFSX8QDCVV0ozfXKfz=w1658-h879-s-no-gm?authuser=0)
	- Chức năng xuất excel và thêm dữ liệu từ file excel: File excel xuất thiếu cột `MAHH` nên khi thêm dữ liệu báo lỗi
=> Chức năng xuất Excel từ form là mẫu Excel theo chuẩn cổng BHXH, phục vụ để upload lên cổng nên sẽ không có cột MAHH. Chỉ có chức năng xuất Excel mẫu (phục vụ import) mới có cột MAHH.
	- Chức năng click chọn dòng dữ liệu: Khi click chọn tất cả và bỏ click thì vẫn còn dấu tích chọn ở dòng đầu tiên
![](https://lh3.googleusercontent.com/pw/AP1GczM_OMT9j9qg4kC6lLQLmhoc0sjXxDe4bQeJ9dXWbqy3zeLUVWYeCrDolLFBPIyzYvwfwXwlSVZmdo9BocCv9R_58klPJyZvfg4IdXhyVqDQh2BtNjnxr-MeWXLwymF_cBD4kxCGSxhLL0NFh5COaz6V=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0324.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603245-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603245-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603245-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- Form 6 Danh mục thiết bị
- 🐛: Fix xử lý lại kiểm tra hợp lệ NAM_SX, NAM_SD, SO_LUU_HANH

Form 5 
- 🐛: Fix Form chọn danh mục các cột chưa được mở rộng.

- 🐛: Xử lý lại nút chọn check tất cả cho tất cả form TT12

![](https://i.postimg.cc/J76D7Q6G/image.png)
![](https://i.postimg.cc/tJYgnLS7/image.png)
![](https://i.postimg.cc/8CQwKGMM/image.png)

## [v.3.26.0324.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603244-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603244-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603244-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: From 01 : Chức năng xuất file excel, thêm dữ liệu từ file excel vừa xuất: Báo lỗi cột MADV không tồn tại do chức năng xuất Excel thiếu cột MADV
![](https://files.catbox.moe/ofl4na.png)
- 🐛: From 02: Chức năng xuất excel và thêm lại dữ liệu bằng file excel: báo lỗi cột MANV không tồn tại do chức năng xuất Excel thiếu cột MANV
- 🐛: Sau khi chỉnh sửa lại file excel để thêm cột MANV và thêm lại thấy có cột chon không có tác dụng khi click vào:
- 🐛: Chức năng thêm dữ liệu từ danh mục: Khi thêm xong không có dữ liệu hiển thị trên lưới
- 🐛: Chức năng cập nhật dữ liệu: thông tin tài khoản cập nhật lần cuối không tự động lấy theo tài khoản đang đăng nhập khi không nhập dữ liệu
- 🐛: Chức năng xuất XML: xuất và lưu file thành công nhưng gửi cổng tiếp nhận báo sai cấu trúc
![](https://files.catbox.moe/pl13zj.gif)
![](https://files.catbox.moe/0oc1my.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0324.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603243-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603243-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603243-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Form 01 và 02: Khi mở form Thêm danh mục, chọn thêm dữ liệu từ option Chọn từ danh mục, sau khi chọn dữ liệu ra xong, vẫn còn 1 số cột chưa thể hiện đủ tên cột, mặc dù đã có thanh cuộn scroll bar.
![](https://files.catbox.moe/64epa8.png)
![](https://files.catbox.moe/f924u5.png)
- 🐛: Form 02: Chức năng Thêm/Lưu dữ liệu từ danh mục.: Sau khi chọn nhân viên từ danh mục, khi nhấn Đồng ý không còn phát sinh lỗi nữa nhưng không lưu được dữ liệu. Xem clip sau.
- 🐛: Khi thông tin để trống trên form, thì lúc XML cũng không có tên thẻ dữ liệu luôn, dẫn đến gửi cổng bị lỗi thiếu thẻ dữ liệu trong XML, nguyên tắt không có dữ liệu thì cũng phải tên trường dữ liệu.
- 🐛: Khi đã có đầy đủ dữ liệu, khi xuất xml lại không có thẻ Mã CSKCB
- 🐛: Chức năng xuất excel, cột MA_CSKCB không có dữ liệu.
![](https://files.catbox.moe/s6kqje.png)
![](https://files.catbox.moe/1knk3q.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0324.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603242-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- Fix Form danh mục Dịch vụ kỹ thuật TT12
- 🐛: Fix lỗi không thêm được CLS từ danh mục
- 🐛: Fix lỗi không thêm được CLS từ Excel
- 🐛: Thông báo xác nhận khi xuất Excel theo TT12

![](https://i.postimg.cc/KjqnQ7xK/image.png)
![](https://i.postimg.cc/8zrhBrYK/image.png)
![](https://i.postimg.cc/FFWcMZ5q/image.png)
![](https://i.postimg.cc/RhN3Skx5/image.png)

## [v.3.26.0324.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603241-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi danh mục Thông tư 12.
1. Danh mục thuốc:
=> Sửa lỗi: Giao diện chính của form có một khoảng cách ở đầu form. Giao diện của lưới dữ liệu em góp ý nên hiển thị đầy đủ tên cột luôn vì hiện tại vẫn đang bị khuất.
![](https://lh3.googleusercontent.com/pw/AP1GczMgFrwHMmBzez4UyMxuO_ZPEBqmBlFha9OtVyHFSTod8_DPVZXzd_vFl59y84Z-SqLfq3lgeyvPVRHNIqZFCm3WmGTZVMVz6N1B7ydDXIf2RN9-AeUQOklOegwUbuWLhhxyb6caQe6cv1Gt2FkIXOxx=w1659-h879-s-no-gm?authuser=0)
=> Sửa lỗi: Chức năng xuất XML: Lưu file XML thành công nhưng khi gửi dữ liệu cổng tiếp nhận báo sai cấu trúc.
![](https://lh3.googleusercontent.com/pw/AP1GczOKXfg5p0S0IQq5U-Qic1r7LEmBXAU4MdqGXrMcXUnUtrgRVayGqnUgf9TRF3C_wvr7hWkBX-X3RqnUC08HVGSkBuQD4KmcMvtkz7ygOcxAd76osRcYAI-wgXIwYT4w67bg3ZQSi6pB4MuAIDvgynRQ=w1752-h794-s-no-gm?authuser=0)

2. Danh mục VTYT:
=> Sửa lỗi: Chức năng thêm dữ liệu từ danh mục: Đã load được lên danh sách các dữ liệu được chọn sau đó chọn Đồng ý nhưng danh mục bên ngoài không hiển thị dữ liệu.
![](https://lh3.googleusercontent.com/pw/AP1GczOiMci7JCG3eWBvAC9fISG-q1rIqFD7pG2N0TmpnFdlrqtyLH1qS8ODbimyQcVNyZpL481iJvhlKU5XJeeSk9IOllj4tL7WrFeWUOCe7WObK7jI1RQ2stgg4R6xXaogu-wSBlb0vCBZftwFeVbBXnZA=w1658-h879-s-no-gm?authuser=0)
=> Sửa lỗi: Chức năng xuất Excel: bấm vào không có tác dụng
![](https://lh3.googleusercontent.com/pw/AP1GczNTOs-gyr2eRlXTVRW1DmKh_4Ax4jlOXHzVDr_PaaL41DPVKtjRkg7hEacOSNlxZFvfTZW3hg0AqZr7eAMDM5cYTuDm3Y1mZU5XavDLppLaB17CO9yaFgM3uRRy2iMmZdTZD-Jsgqp5xrx0CRoZvrPT=w1658-h879-s-no-gm?authuser=0)
=> Chức năng xuất XML: thông báo trường `Nhóm vật tư` bị trống dữ liệu nhưng lúc chỉnh sửa dữ liệu thì ô này và một số ô khác bị disabled không nhập được. <== trường Nhóm vật tư được cập nhật từ danh mục nhóm sản phẩm.
![](https://lh3.googleusercontent.com/pw/AP1GczOZlNirON51eiQQY2FT2WthSgH941veh2n5gUy4oYYQeqHqWRXmymRPtWxUa5_CT6TXxMf3DdrTws0pSIHeY3id1yUurtXALNO6AMo4tmZSysBi9otVh8u87YPBg8NyXRPScpAf-lnAB1nOvcRS5qpX=w1654-h879-s-no-gm?authuser=0)
=> Chức năng chỉnh dữ liệu: một số ô không nhập được dữ liệu <== Xem chi tiết mô tả [XML130/Thong-tu-12-BTC/Xuat-xml-danh-muc-Thong-tu-12.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Thong-tu-12-BTC/Xuat-xml-danh-muc-Thong-tu-12.md) để biết 1 số cột không được phép điều chỉnh.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Tiêu đề cột tại form chọn Danh mục đơn vị và Thêm danh mục chưa đủ độ rộng để thể hiện đủ.
![](https://files.catbox.moe/cjy48q.png)
- 🐛: cột GIUONG_HSTC đã lưu được dữ liệu nhưng chưa load được trên lưới, xuất xml thì vẫn có đúng thông tin.
![](https://files.catbox.moe/57gt6h.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

## [v.3.26.0323.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603230-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695

- Điều chỉnh lại design 6 Form danh mục, Form thêm danh mục.
- Xử lý lỗi không chọn được ngày cấp CCHN Form Nhân viên.
- Xử lý lỗi load sai danh mục bộ phận của Form Thuốc.
- Ràng buộc Năm sản xuất và năm sử dụng cho Form Thiết bị.
- Bổ sung hoàn thiện Form VTYT

![](https://i.postimg.cc/BnxgjbzF/image.png)

![](https://i.postimg.cc/CMX4zqws/image.png)

![](https://i.postimg.cc/QNQMTL3b/image.png)

## [v.3.26.0322.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695
- 📕: Bổ sung Form Danh mục thuốc TT12

![](https://i.postimg.cc/mkjqFzMT/image.png)

## [v.3.26.0320.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695
- 📕: Bổ sung Form Danh mục Nhân viên, CLS và Thiết bị TT12

![](https://files.catbox.moe/p2nlkv.png)
![](https://files.catbox.moe/7xz6j7.png)
![](https://files.catbox.moe/umjatq.png)

## [v.3.26.0320.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603200-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Admin: Xem hồ sơ XML3176 không ký số được- Lỗi
- 🐛:  ***Chỉnh lỗi không xuất được XML3716 có ký số.*** ![](https://images-worker.tlt13.workers.dev/i/019d0a2e-6e5c-79b6-8a4a-ef7e31055f00)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/787

## [v.3.26.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- 🐛: Fix lỗi khi chỉnh danh mục
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695
- 📕: Điều chỉnh lại sửa và xoá theo id không dựa vào madv cho Danh mục đơn vị TT12
- 📕: Bổ sung chức năng xuất excel, excel mẫu và thêm Danh mục đơn vị bằng Excel

![](https://files.catbox.moe/o3vfti.png)

## [v.3.26.0317.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603171-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603171-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603171-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Services: Gửi không thành công hồ sơ Checkin ký số USB Viettel Token
![](https://i.vgy.me/2075No.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/789
- 📕: Bỏ chức năng kiểm tra Chưa cấu hình chữ ký số sử dụng các nghiệp vụ XML.

## [v.3.26.0317.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ký số và gửi BH 6 bảng danh mục theo thông tư 12/2026/TT-BTC
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/695
- 📕: Thêm menu Danh mục TT12 demo ký số XML Danh mục Đơn vị

![](https://files.catbox.moe/oyp1mg.png)
![](https://files.catbox.moe/v7uf1w.png)

## [v.3.26.0313.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603131-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung hàm chung để kiểm tra dữ liệu trước khi lưu dữ liệu, bổ sung trên các phân hệ có chức năng nhập thông tin này.
	+ Cập nhật:
		- Bổ sung hàm kiểm tra chiều cao và cân nặng

		![](https://files.catbox.moe/mqo8qy.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771
<<<<<<< HEAD

## [v.3.26.0313.0]()
- ✨: Bổ sung hàm chung để kiểm tra dữ liệu trước khi lưu dữ liệu, bổ sung trên các phân hệ có chức năng nhập thông tin này.
	+ Cập nhật:
		- Bổ sung hàm kiểm tra chiều cao và cân nặng

		![](https://files.catbox.moe/mqo8qy.gif)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771
=======

## [v.3.26.0311.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin khi cập nhật Danh mục Bệnh viện theo cổng BHXH
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/781

![](https://files.catbox.moe/f1qdiy.png)

## [v.3.26.0310.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603102-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Thay đổi đặc tả SMS Viettel BV Da Liễu- Yêu
- ✨:  ***Bổ sung các chức năng cấu hình theo tài liệu mới. https://gofile.me/78TQg/6eoMIeCMO/.*** 
![](https://images-worker.tlt09.workers.dev/i/019cd6f5-caf0-7278-a55a-4d4e3b5b8203)
![](https://images-worker.tlt11.workers.dev/i/019cd6f1-d31c-7114-9618-3b27200fa832)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/697#issuecomment-2475

## [v.3.26.0310.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603101-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung hàm chung để kiểm tra dữ liệu trước khi lưu dữ liệu, bổ sung trên các phân hệ có chức năng nhập thông tin này.
	+ Cập nhật:
		- Bổ sung hàm kiểm tra chiều cao và cân nặng

		![](https://i.vgy.me/zSctf5.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/771

## [v.3.26.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin khi cập nhật Danh mục Bệnh viện theo cổng BHXH
- 🐛: Fix lỗi thêm mới bệnh viện dư khoảng trắng gây ra lỗi trùng lập khi cập nhật Danh mục bệnh viện qua Excel
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/781

![](https://files.catbox.moe/xz4w6e.png)

## [v.3.26.0304.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603040-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chuẩn hóa lại các menu Xuất XML trên phân hệ Admin.
![](https://lh3.googleusercontent.com/pw/AP1GczO1itIrysGUN1lQWWRmPNiI4v8BGXnIms6kGpBsYmNZCPPS5wxM6bBgR1WLZmXEfvtSXYmZSON2Aoy7J7260y90nnJe4PJJcgKswgPbdhEk6CnS9pj_wgMLzGWFCdmThwZw5O1wed7FRcv1XleiIRYs=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/699

## [v.3.26.0303.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32603030-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML1 cột LY_DO_VV lấy double phần hỏi bệnh của phòng khám đầu tiên.
![](https://lh3.googleusercontent.com/pw/AP1GczPcPjwQCzeuTG-cPZwrxRX9o0NwkThhCJ3ndBXXhUIzDnoP6mIVjcvfe6InXwU5I0X9BcodAOZzUNRuKO4XlOZ-JG8bHVkizFXfUN1TIz0Q1M2Y7XLR4a_DRkofW2T0uim_AZ26CR0Ut0D7EuX0ByGB=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/761

## [v.3.26.0225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602250-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - XML3176: cột MA_BENH_KT và CHAN_DOAN_RV tự động loại bỏ các khoảng trắng dư thừa mã ICD khi có khoản trắng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/687

![](https://i.vgy.me/DVP7sU.png)

## [v.3.26.0224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602242-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Xử lý không loại bỏ các ký tự rác (không thể hiện trong unicode) đối với trường TEN_DICH_VU, đảm bảo giống danh mục gửi cổng BHXH.***
- ![](https://images-worker.tlt31.workers.dev/i/019c8e89-0e51-7527-a862-b2a2c76555c8)
![](https://images-worker.tlt34.workers.dev/i/019c8e88-d3d4-754b-bcb5-421444e46ef5)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602241-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - ADMIN - QĐ 3176: XML1 - CHAN_DOAN_RV không có dữ liệu - LOI - dh-issue- #749
- 🐛:  ***Chỉ lấy bản ghi có kqcdoan không rỗng, thay vì chỉ lấy bản ghi mới nhất bất kể có dữ liệu hay không, đối với trường hợp cấu hình sử dụng chỉ lấy phòng khám cuối.***
- 🐛: Thay đổi chính: Thêm .Where(x => !String.IsNullOrEmpty(x.kqcdoan)) trước OrderByDescending để lọc ra các bản ghi có kết quả chẩn đoán, sau đó mới sắp xếp theo ngày và lấy bản ghi mới nhất — đảm bảo CHAN_DOAN_RV luôn có dữ liệu ![](https://images-worker.tlt33.workers.dev/i/019c8e4c-729c-7ce3-815e-97fe1e0a58d4)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/749

## [v.3.26.0224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602240-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin chức năng gửi tự động XML3 sai tên cls so với danh mục (BV DDKTP CT) - LOI - dh-issue- #730
- 🐛:  ***Chỉnh lỗi mất dấu Tiếng  Việt khi xuất XML4750.*** ![](https://images-worker.tlt36.workers.dev/i/019c8dd1-d764-71df-8881-3e0813f253dd)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/730

## [v.3.26.0204.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602041-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung form cấu hình `[Cấu hình tùy chọn in phiếu chỉ định cận lâm sàng]`
![](https://lh3.googleusercontent.com/pw/AP1GczNozxJNhVBwXP6xP-4zLD1pkqswciIHH8XwGEcvtWSwy2CTbvkFZTd611qFICS0FgMhdZ2oveCezqoXg2F9asGbwNCVPvxxEHkiQfBepBdF9CmMX7x8SQZ8XNdOndLGlFkSPR9pddw5sOTy475EPOur=w1654-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczPobttMRXcIagsXSYRrUkdHnLF6hz76uEEK3UlJ2RFyf_Il_U14d1NmGsDpZESgeIxyCprPhXHWBELtOE2WX1k0WWOwR5rgXsQED2BUe-q6tKJro8wk9iNxKTEjcolut-JX_fYyiLltSoHznT9lMMkA=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/672

## [v.3.26.0204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602040-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨: Thay đổi menu `Gửi XML4750 theo cấu hình` thành `Gửi XML theo cấu hình` gửi XML theo tham số áp dụng QĐ3176
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0203.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602032-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bổ sung: PP_DIEUTRI).*** ![](https://images-worker.tlt23.workers.dev/i/019c2246-ac4a-7375-9239-a76fd45d8db0)
![](https://images-worker.tlt46.workers.dev/i/019c2246-b221-72f4-a621-291276be2371)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0203.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602031-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Admin còn load XML bệnh nhân đã mở khóa
![](https://i.vgy.me/NFI0gZ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/723

## [v.3.26.0203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602030-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bổ sung: PP_DIEUTRI).***
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0202.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602022-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602022-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602022-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bỏ: PP_DIEU_TRI, PP_DIEUTRI, MA_NOI_DEN,MA_NOI_DI).***
- ✨:  ***Điều chỉnh XML13 theo 3176 (Lấy lại: TEN_THUOC, TEN_DICH_VU).***
- ✨:  ***Điều chỉnh XML11 theo 3176 (MA_BS: lấy theo cchn trưởng khoa).***
- Lưu ý: XML07.MA_BS (đã lấy theo cchd)
- ✨: Thay đổi menu `Gửi XML4750 theo cấu hình` thành `Gửi XML theo cấu hình` gửi XML theo tham số áp dụng QĐ3176
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0202.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602021-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Điều chỉnh XML13 theo 3176 (Bỏ: PP_DIEU_TRI, PP_DIEUTRI, MA_NOI_DEN,MA_NOI_DI).***
- ✨:  ***Điều chỉnh XML13 theo 3176 (Lấy lại: TEN_THUOC, TEN_DICH_VU).***
- ✨:  ***Điều chỉnh XML11 theo 3176 (MA_BS: lấy theo cchn trưởng khoa).***
- Lưu ý: XML07.MA_BS (đã lấy theo cchd)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673#issuecomment-23355

## [v.3.26.0202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Admin bổ sung chức năng Ngưng sủ dụng chữ ký số và thêm nút Xóa Chữ ký số
![](https://i.vgy.me/g9DF4R.png)
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-chuc-nang-ngung-su-dung-chu-ky-so.md)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/657

## [v.3.26.0201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32602010-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Admin bổ sung Tùy chọn Xuất XML3176 - XML1 cột SO_NGAY_DTRI lấy theo QĐ4750 - YEUCAU - dh-issue- #673
- ✨:  ***Bổ sung tùy chọn để cấu hình số ngày điều trị mặc định theo mã loại kcb.***
- ![](https://images-worker.tlt30.workers.dev/i/019c1835-896c-7d68-b946-01cb0f65b5ee)
![](https://images-worker.tlt28.workers.dev/i/019c1836-e3ef-7e31-9be0-9b2d1a52bb9f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/673

## [v.3.26.0129.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription hỗ trợ cảnh báo hoặc chặn Đối với bệnh mãn tính có số ngày uống Toa thuốc nhỏ hơn số ngày uống cấu hình
[Mô tả](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-bo-sung-chuc-nang-cau-hinh-so-ngay-uong-theo-icd.md)
![](https://i.vgy.me/4AHiKt.png)
![](https://i.vgy.me/nGRNLT.png)
![](https://i.vgy.me/6huTnt.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/666

## [v.3.26.0128.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601283-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601283-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601283-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer hỗ trợ cập nhật lại đúng Chẩn đoán Ra viện của Bệnh án ngoại trú theo ngày khi In phiếu 01KCB
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/665
- 📕: Mô tả https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/THAY_DOI_LAY_CHAN_DOAN_BANT_NGAY_XML_6556.md

![](https://files.catbox.moe/36ia02.png)

![](https://files.catbox.moe/mw347o.png)

## [v.3.26.0128.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601282-NasDHSolutions.json)</sup></sup></sub>

- ✨: Mở rộng `mamay` lên 255 ký tự.
![](https://lh3.googleusercontent.com/pw/AP1GczOjHc3WM_8WDjG1OFWZqp5nVE92i7xvoeaOJ5LbTV23cF5XTmXS66y4PhZXx1-obtltKYOmJA1dDuAsXHsyACdHf9xcoqo7zwHBfob6GShLucrY8s8NYAFpXjH4BD_830e0ky6U3rO9GMxX39X5YiuD=w1665-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/667

## [v.3.26.0128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601281-NasDHSolutions.json)</sup></sup></sub>

- ✨: Form đối soát: Bổ sung cột [Đặt lại trạng thái CHƯA gửi BHXH]: Khi thực hiện các chức năng `Cập nhật XML130 Hồ sơ được chọn`, `Cập nhật XML130 Hồ sơ chưa đúng (màu vàng)`, `Cập nhật XML130 Tất cả hồ sơ trên lưới` theo mô tả: [XML130/QD4570/kiem-tra-4210-130.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md).
![](https://lh3.googleusercontent.com/pw/AP1GczOyhNQ0wZneNyGRIMhgfKNcyjnbrl52CWv-udgmSzBRNvRK4syKeMhU_aozg7FFBZ7cj1FR4vUSW8jkjapqhPfcExxFTiipJj4eIvRlRy3X0lnclZylRQdfb9HEDuGENh_FFja0TZunkHF5KMU6v0GW=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/659

## [v.3.26.0128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Printer hỗ trợ cập nhật lại đúng Chẩn đoán Ra viện của Bệnh án ngoại trú theo ngày khi In phiếu 01KCB
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/665

- 📕: Mô tả https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/KHAMBENH/THAY_DOI_LAY_CHAN_DOAN_BANT_NGAY_XML_6556.md

![](https://files.catbox.moe/36ia02.png)

![](https://files.catbox.moe/mw347o.png)

## [v.3.26.0126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin cảnh báo thiếu sinh hiệu nhưng nhập vào không lưu được #714
![](https://i.vgy.me/u3ZqgS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/714

## [v.3.26.0126.0]()
- 🐛: Lỗi - Hiệu chỉnh thông tin cảnh báo thiếu sinh hiệu nhưng nhập vào không lưu được #714
![](https://i.vgy.me/u3ZqgS.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/714

## [v.3.26.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin bệnh nhân có BANT không chỉnh được thông tin lãnh thuốc Lao, thông tin chuyển viện #710

![](https://i.vgy.me/44GRcO.png)

![](https://i.vgy.me/8Swtms.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/710

## [v.3.26.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Lỗi - Admin: Chức năng cấu hình chỉ số cls nhập từ tập tin không cập nhật dữ liệu - TOLAPTRINH - dh-issue- #96
- ✨:  ***Chỉnh chức năng không cập nhật trường ĐVT EMR khi nhập từ tệp tin.*** ![](https://images-worker.tlt22.workers.dev/i/019bd932-de71-79eb-98ef-ac6499633bde)
- ✨: ***Thể hiện thêm ĐVT EMR trong lưới con (danh sách chỉ số con)*** ![](https://images-worker.tlt21.workers.dev/i/019bd937-b048-76d0-856c-71ff0078d4a4)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/96#issuecomment-21880

## [v.3.26.0116.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601162-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose ghi nhận mã máy BYT mặc định theo Người thực hiện y lệnh và người đọc kết quả
- 🐛: Fix Load lại danh mục loaicls khi thao tác lưu hoặc bỏ qua của Form Danh mục mã máy
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613

![](https://i.vgy.me/IdMWMO.png)

## [v.3.26.0116.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601161-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi dư cột khi chọn Loại CLS trong Danh mục mã máy
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613

![](https://i.vgy.me/IdMWMO.png)

## [v.3.26.0116.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Diagnose ghi nhận mã máy BYT mặc định theo Người thực hiện y lệnh và người đọc kết quả
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/613
- 📕: Bổ sung trường mã loại CLS lên Form danh mục mã máy cho người dùng cấu hình

![](https://i.vgy.me/BH6Hlr.png)

## [v.3.26.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix khi kiểm tra giờ toa thuốc thiếu trạng thái chungtu.dain = 2
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/570
- 📕: Bổ sung bắt theo trạng thái chungtu.dain = 2 hoặc 3 thì không kiểm tra thời gian ra toa

![](https://i.vgy.me/qim2Yv.png)

## [v.3.26.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin: Form Hiệu chỉnh thông tin ngoại trú
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/690
- 📕: Hiển thị thanh cuộn nếu màn hình độ phân giải thấp cho phần thông tin của Form hiệu chỉnh thông tin bệnh nhân ngoại trú

![](https://files.catbox.moe/6ss8g7.png)

## [v.3.26.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung kiểm tra trường hợp bệnh nhân không lấy thuốc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/570

- 📕: Kiểm tra bệnh nhân không lấy thuốc chungtu.dain = 3 thì không kiểm tra số phút tối thiểu loại trừ giờ toa thuốc

![](https://i.vgy.me/FM2hRn.png)

## [v.3.26.0108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tích hợp CKS Viettel (Token) với XML thanh toán BHYT.
- ✨: Bổ sung các nghiệp vụ ký số USB Viettel tương tự ký số đối với SoftDream.
![](https://i.vgy.me/E91GwG.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/616

## [v.3.26.0106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601061-NasDHSolutions.json)</sup></sup></sub>
- ✨: XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Build lại thêm option web api

![](https://i.vgy.me/Y2n41Y.png)

## [v.3.26.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32601060-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Bổ sung option API KEY và Bucket Option Json cho Option Web API

![](https://i.vgy.me/Y2n41Y.png)

## [v.3.25.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Đông Tây: Cấu hình số phút từ ngày giờ cấp toa, kết quả CLS đến ngày giờ in phiếu
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/570

- 📗: Mô tả [CAU_HINH_SO_PHUT_TOI_THIEU_IN_PHIEU_6556.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CAU%20HINH%20IN%20PHIEU%20KCB%206556/CAU_HINH_SO_PHUT_TOI_THIEU_IN_PHIEU_6556.md)
- 📕: Bổ sung kiểm tra số phút tối thiểu khi chỉnh ngày in phiếu trên Admin

![](https://i.vgy.me/1ZtAgw.png)

## [v.3.25.1230.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tích hợp CKS Viettel (Token) với XML thanh toán BHYT.
![](https://i.vgy.me/ct0BT5.png)
![](https://i.vgy.me/T3Trnr.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/616

## [v.3.25.1230.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512300-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Admin chức năng xuất XML 4750 bổ sung XML13.ten_dich_vu đối với bệnh nhân không có chi phí cls (BV Ô Môn) - YEUCAU - dh-issue- #622
- ✨:  ***Bổ sung cấu hình mặc định khi XML13 không có dịch vụ được chỉ định.***
- ![](https://images-worker.tlt30.workers.dev/i/019b6d8a-2fe5-700a-beaf-95dfb1066e14)![](https://images-worker.tlt27.workers.dev/i/019b6d8e-87ab-7509-bbdd-855462d2ed2f)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/622#issuecomment-21413

## [v.3.25.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi sai ma_benh_chinh và ma_benh_kt khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPB_YJHh5zgpqIAHZi0Ax-CsKYdMn4H5rxWhxV_QPQEDCwKrsXlEY4csNCPKshK9gFGOhcm9YNZB4lE1dWM75joy-Up2IcQnV35l_V-htSj5DXBQ-w9fTiMNhc-l29Y5ODaIPC92qNwrv6VIvz-tBOH=w1663-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512240-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng xuất XML4750 khi in phiếu 01 ngoại trú.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512230-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán theo phòng khám đối với khám ngoại trú khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMHUM0iTM8gf48O0TICFZBwpqtfvH6tnYAwfxp9M6reFnk6XV86zfrf4qjHk2HNxDTRZH0WUURy_wgwnOXcvIpF4RnKF272xdOhs8epDfuoT8PYpoM4T2ytkxrVreenzZkmsiRag-XFTfzxgoBey3-J=w954-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/614

## [v.3.25.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512170-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Hỗ trợ chức năng bổ sung chỉ số chuẩn đoán hình ảnh đối với XML4
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/585

- 📗: Theo mô tả [CAU_HINH_CHI_SO_XML4_CHO_CDHA.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/CAU_HINH_CHI_SO_XML4_CHO_CDHA.md)
- 📕: Bổ sung option tách dòng chỉ số XML4 cho CDHA theo tham số ha.sudungmotabenhly

![](https://i.vgy.me/iFm8pZ.png)

![](https://i.vgy.me/8coRWd.png)

## [v.3.25.1216.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512160-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi danh mục cận lâm sàng => Chức năng tạo CLS từ CLS khác (nữa giá) ==> Lấy thiếu thông tin.
![](https://lh3.googleusercontent.com/pw/AP1GczMgFaueSqV6xePSBHe-NEV5Hx4JIsqEzUv64fD0qPQcPGQab9KRX1F4ze6FivYUHmqgKjIqfggUQ-30UoqYWQ0-bkcNwaWvGnwEsSgs6uApvVo7EXo7WU_l9VmdxPzTxmSjFCYXUDwADBwPUA8dq0E-=w1658-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/666

## [v.3.25.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512092-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Chỉnh thời gian token (phiên làm việc giá trị 10 phút, tự động lấy lại token mới khi hết hạn).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h09p11.227.png) ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-13h45p09.655.png)
- ✨: ***Thêm chi tiết cảnh báo từ cổng giám định nếu thực hiện kiểm tra thông tuyến không được.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h06p04.834.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549#issuecomment-20300

## [v.3.25.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512091-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Chỉnh thời gian token (phiên làm việc giá trị 10 phút, tự động lấy lại token mới khi hết hạn).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h09p11.227.png) ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-13h45p09.655.png)
- ✨: ***Thêm chi tiết cảnh báo từ cổng giám định nếu thực hiện kiểm tra thông tuyến không được.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-14h06p04.834.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549#issuecomment-20300

## [v.3.25.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin : Hiệu chỉnh thời gian của ngày đăng ký - Ngày in phiếu 01KCB không lưu được - LOI - dh-issue- #658
- 🐛:  ***Chỉnh lỗi không lưu được dữ liệu khi gõ ngày thay đổi mà không chọn.*** 
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/09/DESKTOP-2FLMTI6-explorer-2025-12-09-09h28p18.536.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/658#issuecomment-20267

## [v.3.25.1208.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512081-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512081-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512081-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ✨:  ***Cải tiến kiểm thông tuyến, lưu phiên làm việc 50 phút để sử dụng cho lần sau, trên cùng phân hệ.***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-13h19p29.752.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-11h41p42.454.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ hàm tra cứu lịch sử KCB BHYT (BV Ô Môn) - YEUCAU - dh-issue- #549
- ✨:  ***Cập nhật chức năng lấy thêm thông tin lịch sử KCB theo công văn mới trường hợp cổng không trả về, theo tài liệu: api/egw/Lskcb2025.*** 
- ✨:  ***Xử lý gom chung logic kiểm tra thẻ giữa các phân hệ và Ordinal (theo tham số: kios.taikhoanthongtuyen)***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/12/08/DESKTOP-2FLMTI6-explorer-2025-12-08-11h41p42.454.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/549

## [v.3.25.1206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512060-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung ghi nhận chẩn đoán đầu tiên cập nhật theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/586

## [v.3.25.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512050-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cột `[Số phút tối đa (XML03.NGAY_TH_YL đến XML03.NGAY_KQ)]` tại form `[Danh mục Cận lâm sàng]` => Tab `[Cấu hình thời gian thực hiện CĐHA,CN]`.
![](https://lh3.googleusercontent.com/pw/AP1GczOi8s1a6XRC8P82UxOHXTY6QmYdmC2_mg0jCNtNKWrZLUSRSHzxtVyWuMZ4VWsO-bTaXtEx6yZA5LZqLkp88jgx_YRKNFycXeqeEbPk9kPtlO3JTQ-9OmU3lmOapNH-D4kRiznnttmrHyyTJ9cXnPYR=w1629-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/590

## [v.3.25.1204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512040-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczPFORxWhT8IA7YRYQg_x3J-eVBQ92Sf-7piguq18HDZfN6Iy3xn_3PCziPAe9WxxQU-kIZ7R00pABPMwi5vUZ5f-1qZoO0WWQVYk0KomY_UgVvNsbuekH67Qoeo90sxjwWnXONb6EWzQ2bxCqkDg5cX=w1658-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczP9cv5A1K7ZxJDBfdGPE1eSqN5STEaBr8yfKw2jaZGabo-eZHQv7qaULtkjECecKB7H-E7SO9u9lkZ7w2rKwiQHhFr9SrsqNMhrZkjggDtSed-KBhZLEm-38V1hkn_0746ix_ALDvHpdo_6Yt4mxpOQ=w1661-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1202.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32512020-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md).
![](https://lh3.googleusercontent.com/pw/AP1GczMi7oYbvvcsQEEbD_caW4KKURaDsJMww5KXskFymT8pQjcSQF0RLdUuogRXFUuDwuCe4KHwqd-HFfH1nkiWBMNb_3bJrPssvzlw9N5sCQIEbucZE0MM90S6RqkQBMQATtaUTB-RDQ2LFkxGELHzsGEs=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511281-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cách tính stent thứ 3, thứ 4 theo mô tả [XML130/Stent-thu3-thu4-CV24-2025.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Stent-thu3-thu4-CV24-2025.md). Lưu ý: các stent từ thứ 2, 3 và 4 phải cùng mã hàng hóa.
![](https://lh3.googleusercontent.com/pw/AP1GczOWfuIqlBRZQdJ6Fc68ArBbN1EVhB8hGu-FYmAHGcMBFGmsXVEXYFh1WkGh2P3g8b6uLExBmQ0azgerW73JKvsw2sjHfjfJe41t80Bagq-m_O0mYysQBbnSCGZzXCnC25DVX4CJcx3rf8-8nYavZYJW=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/580

## [v.3.25.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511280-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28
- 📕: Thêm enum để kiểm tra key kết quả CLS online

![](https://files.catbox.moe/55kdt2.png)

## [v.3.25.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511270-NasDHSolutions.json)</sup></sup></sub>
- ✨: DỰ ÁN XEM KẾT QUẢ CLS TRÊN WEB
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/28

- 📕: Mở chức năng cấu hình Web Api

![](https://files.catbox.moe/6pdkyi.png)

## [v.3.25.1126.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511262-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511262-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511262-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán ra viện đối với hồ sơ khám ngoại trú theo cập nhật mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNhYsTQTp-ge_cJROeHuypsTut15xZ9ywWirItIbXe92eIsKXj6H75tQTyYAjSKl5mIw2CnyM5bTdlFLmnOBPegp_PRIqwT5ceVURkpzgMalLEiNnCt1zHmdlV96r3V-S1_3Eq_Zgfmuhs25eLJU02I=w1160-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjE1vzgDUT7hg6Iuz3m0M64YdToJ50nCfzCTXD_Os-pSM0fguTl4J5x5d5VjDroYPxqlTupQhBabeZqA0pKeUZACM1cNiE4diPxJD6Y9TegPsiGG8geGUWs5R24g5qhQ10VACnD9XdgvgEOn8-4mV2=w1246-h494-s-no-gm?authuser=0)

![](https://lh3.googleusercontent.com/pw/AP1GczNRvVH-HPUMQCx3_kp5LBwpF0ZaOGV4Qab_6X9AINBDxu7iCg-0oWRzrSVsCvbtf6fd86nieqCl6-iSiiUMoUqAFn0SKnxHD81FVhWE5zAYhrj0yJsuzuDFuJa11LGoMRiQVY7TGL8P2mb-8xx9-ywW=w955-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2lWfBJHlTRHgnppLwh_f_cB7NhM_tR73us4A-blHwI-Vi0UuhOO6XmwOxqhN_G44UBLDzsGnxvtE9KU2Y7tVNaCR_kievD0aeeY7wJDDJ-kgTpW2llSvRCwNBK80uRxvkapSH1xYvsPsLSoo9FtDJ=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/576

## [v.3.25.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511261-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Liên thông Hồ sơ sức khoẻ điện tử của TTYT Khu Vực Đức Linh (Lâm Đồng) - YEUCAU - dh-issue- #565
- ✨:  ***Bổ sung chức năng gửi dữ liệu lên SYT Lâm Đồng.*** 
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h23p47.150.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h24p26.808.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/26/DESKTOP-2FLMTI6-explorer-2025-11-26-14h25p45.203.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/565#issuecomment-19669

## [v.3.25.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511260-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình lấy chẩn đoán ra viện đối với hồ sơ khám ngoại trú theo cập nhật mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNhYsTQTp-ge_cJROeHuypsTut15xZ9ywWirItIbXe92eIsKXj6H75tQTyYAjSKl5mIw2CnyM5bTdlFLmnOBPegp_PRIqwT5ceVURkpzgMalLEiNnCt1zHmdlV96r3V-S1_3Eq_Zgfmuhs25eLJU02I=w1160-h879-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczMjE1vzgDUT7hg6Iuz3m0M64YdToJ50nCfzCTXD_Os-pSM0fguTl4J5x5d5VjDroYPxqlTupQhBabeZqA0pKeUZACM1cNiE4diPxJD6Y9TegPsiGG8geGUWs5R24g5qhQ10VACnD9XdgvgEOn8-4mV2=w1246-h494-s-no-gm?authuser=0)
![](https://lh3.googleusercontent.com/pw/AP1GczN2lWfBJHlTRHgnppLwh_f_cB7NhM_tR73us4A-blHwI-Vi0UuhOO6XmwOxqhN_G44UBLDzsGnxvtE9KU2Y7tVNaCR_kievD0aeeY7wJDDJ-kgTpW2llSvRCwNBK80uRxvkapSH1xYvsPsLSoo9FtDJ=w1658-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/576

## [v.3.25.1124.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Dự án xem kết quả trên Web
- 📕: Bổ sung option lưu cấu hình kết nối về DH API

![](https://files.catbox.moe/ukedu3.png)

## [v.3.25.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Điều chỉnh ngay_kq theo mô tả XML4750.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511200-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi xuất dữ liệu XML4750 không lấy được ngày kết quả.
![](https://lh3.googleusercontent.com/pw/AP1GczN2sAcCYM0ZNjKv7pWgQZ_tM2fruHvN46ua-nI0bj7bu5PWoHrCMIQMppJn1yQptI5E6IWud7ZkN3TJX_kLw2HKv1R1sOwQa_sb2fQb1nVEByzqIuDOjtJRT16abC_xRAsd2PsB16kiIiFJ3727fpQI=w1656-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/627

## [v.3.25.1113.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin bệnh nhân ngoại trú không load được thông tin bệnh nhân (BV Ô Môn ) #542(tt)
![](https://i.vgy.me/HaHFw6.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/619

## [v.3.25.1113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thêm đơn vị đo để gửi kết quả xét nghiệm lên DHS.EMR
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/13/DESKTOP-2FLMTI6-DH.UpModuleToDrive-2025-11-13-14h20p50.832.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/13/DESKTOP-2FLMTI6-explorer-2025-11-13-14h37p52.344.png)
- ☑: https://discord.com/channels/1413367974555025512/1438161524496666775

## [v.3.25.1112.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511122-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511122-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511122-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Phiếu Phẫu thuật: Chọn Mã máy nhưng không hiển thị tên máy - XML3 không load được MA_MAY - LOI - dh-issue- #617
- 🐛:  ***Chỉnh lỗi không lấy được XML03.MA_MAY (Lý do, trong danh mục không lưu dạng Upper, mà lúc lập phiếu, lưu dữ liệu trong bảng current.phauthuat lại Upper lên).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/12/DESKTOP-2FLMTI6-explorer-2025-11-12-18h41p24.397.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/617

## [v.3.25.1112.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511121-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Phiếu Phẫu thuật: Chọn Mã máy nhưng không hiển thị tên máy - XML3 không load được MA_MAY - LOI - dh-issue- #617
- 🐛:  ***Chỉnh lỗi không lấy được XML03.MA_MAY (Lý do, trong danh mục không lưu dạng Upper, mà lúc lập phiếu, lưu dữ liệu trong bảng current.phauthuat lại Upper lên).*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/12/DESKTOP-2FLMTI6-explorer-2025-11-12-18h41p24.397.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/617

## [v.3.25.1112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511120-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin Chức năng trích xuất dữ liệu theo mã bệnh nhân (BV Thốt Nốt) - LOI - dh-issue- #616
- 🐛:  ***Chỉnh lỗi không được dữ liệu của bảng bnnoitru, lý do, danh sách nhiều bệnh nhân quá, mà command của window lại hạn chế nên không lấy được dữ liệu.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/12/DESKTOP-2FLMTI6-explorer-2025-11-12-15h40p47.812.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/616

## [v.3.25.1109.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511090-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - Đăng ký nhận bệnh tìm kiếm tên địa phương - chọn tên đia phương có trùng tên viết tắt thì lỗi khi Chọn - LOI - dh-issue- #455
- 🐛:  ***Chỉnh lỗi khi chọn Xã, lại thể hiện sai thông tin.*** 
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/09/DESKTOP-2FLMTI6-explorer-2025-11-09-16h39p42.227.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/09/DESKTOP-2FLMTI6-explorer-2025-11-09-16h35p08.076.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/455

## [v.3.25.1108.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511080-NasDHSolutions.json)</sup></sup></sub>

- ✨: Hỗ trợ cảnh báo loại giấy tờ theo mô tả [THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md).
![](https://lh3.googleusercontent.com/pw/AP1GczNofQcGnlZpxz2qfyB1p1v7U_jRQKl4o2pcGthlSlXyTtJ8glrSusOBpcLNqHx51uqgfmkhr0cgzxGGGG0Q0bF4eiQedx9O8X4xHJgwyhkgYc3X1JjffHD_h-C5W4UL3gV0F84qG8Jh4Le6Zkq8wgiS=w1654-h879-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1107.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511070-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin ngoại trú và BANT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/542
- 📕: Cập nhật thư viện chỉnh thông tin bệnh nhân ngoại trú.

![](https://files.catbox.moe/rjhg94.png)

## [v.3.25.1106.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511062-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung chức năng ghi nhận chẩn đoán sơ bộ theo mô tả [XML130/QD4570/bang1.chan_doan_vao.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/bang1.chan_doan_vao.md) khi xuất XML4750, cột `bang1.chan_doan_vao`:
![](https://lh3.googleusercontent.com/pw/AP1GczPPLQrg0O_KsVekrxgR9tetGMZFB8cz3ZO0F2-XRMzE5pbP4k4iLOGBkRgNa1g-jOBAi87YUCT-fV-POUTmsrpBmhku72u0ZfjOtijSmDSNnumpAavw8QldzxlZfkGk42Utj8P56slLr9kSFcYo6vWL=w1654-h879-s-no-gm?authuser=0)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/553

## [v.3.25.1106.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ordinal cho phép cấu hình tài khoản thông tuyến tại Kiosk và một số tính năng khác
- ✨: Bổ sung cấu hình độ tuổi khám bệnh, số lượt đăng ký tối đa theo phòng khám tại Kiosk
![](https://i.vgy.me/w2xK5h.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/554

## [v.3.25.1106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511060-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung Danh mục loại giấy tờ (Menu: `[Khai báo số liệu] => [Con người] => [Loại giấy tờ]`). Theo mô tả [THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THONG-TIN-BENH-NHAN/Xuat-Excel-Tom-tat-ho-so-benh-an.md)
![](https://lh3.googleusercontent.com/pw/AP1GczMIj7x-_Ou_Oh_tNeIXFN8ylCysMwVqji9cIu6gQfPg2vmtK-2os3p9Vm5qtq10U77Rz1NrFb03Art2cNfi4D8fsTe01JcK4_V7G1NfaxD9UeAvTkB2rbrW1YOSygHgQcPgSOX35hd224-9wKMoXGG5=w1153-h705-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511050-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung Danh mục loại giấy tờ (Menu: `[Khai báo số liệu] => [Con người] => [Loại giấy tờ]`).
![](https://lh3.googleusercontent.com/pw/AP1GczOpaD4zWqcS9H10TRKazIoIVpnrc_SvAuzH2pOPM1JbDfFOHQyktAxXy6Lhy7KLK56Z34MCZwPk2MdjLl80s8fYhX4AitcotRq54CnO8P17-KU9tOVbmJs0Hakh5OdkSgsO49NqY8w-Bh50s2yq37aS=w1168-h772-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/552

## [v.3.25.1104.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511044-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511044-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511044-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi `MA_DOITUONG_KCB = 1.3`: psdangky.trangthaichuyentuyen=2 -> mã 1.3 nhưng phần mềm xuất mã khác.
![](https://lh3.googleusercontent.com/pw/AP1GczM-wVtPzqsiA6dPz1NmR36ddrJr9UJbrfWGZC6o8mWKNG29FORdmpaNfmJ2mXf62kn5kU1QTyUlBzwolkGdOaRxZLGJ3h9TwF8Nx48G-kEOSWzddSKUT988HLbd_lHdE1Olz4wNOexV8Umm-O7HFFYo=w909-h319-s-no-gm?authuser=0)

- 🐛: Cập nhật Mô tả: [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md). Chi tiết tại tại sheet `[MA_DOITUONG_KCB_3276]` của [Google Sheet: MA_DOITUONG_KCB_3276](https://docs.google.com/spreadsheets/d/1BJ-fbwLxY8W1kzgqmW-xd6CwgVw1g28TUTcZxblSans/edit?pli=1&gid=1845462824#gid=1845462824). Gồm:
1. Tại `MA_DOITUONG_KCB = 1.18`: Thêm điều kiện của ngoại trú `&& system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczNvX7qZxsC5btnpJNggc1WqF9pTulC15OANKj0lSJm-GV2lqvzxJaqncr9sTphOM38iNKKOZ83N7cqfVCGEHaKklggV-vh6zPCtRg7MIn3UoB65Byl7k7dkHBBOZ3dYpswo5rzHIGMq6q38LNQq8xoj=w1239-h210-s-no-gm?authuser=0)
2. Tại `MA_DOITUONG_KCB = 3.2`: Điều chỉnh điều kiện của nội trú `system.tuyenbv = 3`
![](https://lh3.googleusercontent.com/pw/AP1GczM00wHVkCVMbD3l3d05KKfvXfI3EyqWMbIGgWIrclUEZ9qaKxi-WN_xU9KpLFEAj81GRUTgm0asyBHq3EFWQsn0ezb-xQ7vUT4I5TlQ0e4TpJZRL6nzGMbWT1YJYOcHKeEMaAoNyCoIMX7p-99h5ziO=w1299-h127-s-no-gm?authuser=0)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1104.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511043-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511043-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511043-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  LỖI - XML13: Ten_dich_vu tối đa 4000 ký tự - LOI - dh-issue- #524
- 🐛:  ***Xử lý lại XML13.TEN_DICH_VU (không lấy tên vật tư).***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-15h05p11.457.png)
![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-15h03p50.125.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/524

## [v.3.25.1104.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511042-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung vai trò chữ ký số thứ 2 trên danh mục chức vụ và form cấu hình vai trò chữ ký số thứ 2 trên các mẫu HSBA. Theo mô tả: [EMR/So-hoa/So-hoa-ky-so.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/EMR/So-hoa/So-hoa-ky-so.md)

## [v.3.25.1104.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511041-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung vai trò chữ ký số thứ 2 trên danh mục chức vụ và form cấu hình vai trò chữ ký số thứ 2 trên các mẫu HSBA. Theo mô tả: [EMR/So-hoa/So-hoa-ky-so.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/EMR/So-hoa/So-hoa-ky-so.md)

## [v.3.25.1104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Prescription không ghi nhận phần trăm cùng chi trả khi tổng tiền bảo hiểm lớn hơn 15% mức lương cơ sở - LOI - dh-issue- #606
- 🐛:  ***Chỉnh lỗi tính sai tiền Miễn cùng chi trả (khi không có check mienchitra, mà lại có ngày miễn chi trả ngaymienct). Xét đồng thời 2 điều kiện, phải có check mienchitra.***
- ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/04/DESKTOP-2FLMTI6-explorer-2025-11-04-09h46p16.603.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/606#issuecomment-18290

## [v.3.25.1103.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32511030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin khi xem và xuất XML4750 - LOI - dh-issue- #602
- 🐛:  ***Chỉnh lỗi loại bỏ ký tự đặc biệt trong địa chỉ.*** ![](https://storage.googleapis.com/calf-sure-sawfly.appspot.com/2025/11/03/DESKTOP-2FLMTI6-explorer-2025-11-03-13h31p32.140.png)
- 🐛: ***Lưu ý: chỉ loại được ký tự đặc biệt đã biết, trường hợp khác thì thử nhập lại địa chỉ.***
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/602#issuecomment-18125

## [v.3.25.1029.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510292-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510292-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510292-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Laboratory: tham số xn.sudungmauchuan=8 Hỗ trợ phiếu kết quả gom tất cả các Xét nghiệm trên cùng một phiếu và nhóm theo loại cls
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/463

- 📗: Bổ sung cấu trúc theo mô tả [CAU_HINH_PHIEUYC_PHIEUKQ_THEO_MA_LOAI_CLS.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/CAU_HINH_PHIEUYC_PHIEUKQ_THEO_MA_LOAI_CLS.md)
- 📕: Bổ sung thông tin phieuyc và phieukq trên Form Danh mục loại CLS

![](https://files.catbox.moe/ivq4ae.png)

## [v.3.25.1029.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510291-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật `ma_doituong_kcb` theo [Quyết định 3276/QĐ-BYT](https://gofile.me/78TQg/twkbxNC6l) và theo mô tả [XML130/QD4570/ma_doituong_kcb_qd3276.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd3276.md) khi xuất dữ liệu XML4750/XML3176.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1029.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật `ma_doituong_kcb` theo [Quyết định 3276/QĐ-BYT](https://gofile.me/78TQg/twkbxNC6l) và theo mô tả [XML130/QD4570/ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md) khi xuất dữ liệu XML4750/XML3176.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/537

## [v.3.25.1024.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510240-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật/Bổ sung chức năng khảo sát CareMe theo mô tả [CareMe/CareMe.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CareMe/CareMe.md).

## [v.3.25.1020.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510200-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Hỗ trợ chức năng cấp thẻ tạm theo địa phương 2 cấp (BV Thạnh trị) - YEUCAU - dh-issue- #525
- ✨:  ***Chỉnh lỗi không lấy được danh sách địa phương 2 cấp.*** ![](https://i.vgy.me/c9gERW.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/525

## [v.3.25.1015.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng kiểm tra hạn dùng thẻ BHYT (BV Thạnh Trị) #517
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-tham-so-kiem-tra-han-dung-the.md
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/517

## [v.3.25.1011.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510110-NasDHSolutions.json)</sup></sup></sub>
- ✨: 🛣️SMS báo tái khám (VNPT): Bổ sung chức năng theo private code (https://discord.com/channels/1413367974555025512/1423289077553299598)

## [v.3.25.1010.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510100-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: Không load được dữ liệu XML 4750 đối tượng thu phí điều trị nội trú - LOI - dh-issue- #473
- 🐛:  ***Chỉnh lỗi không lấy được chi phí ngoài BHYT.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-10-14h49p42.004.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/473

## [v.3.25.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510070-NasDHSolutions.json)</sup></sup></sub>

- ✨: Cập nhật/thay đổi `ma_doituong_kcb` theo mô tả: [XML130/QD4570/ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md)
=> Thay đổi thứ tự ưu tiên:
![](https://lh3.googleusercontent.com/pw/AP1GczPIMIp3Zb2ii38ELIOeOPdf4tItbeMP-Rldxngmg0drpRa5D2r4GIHgP0AYd5YOlQs8kA6bRkXiPJ44QJrfg6BRn9_z73ZEDUr2yW0eiXPnYzUTHMq8QTjDoiIABDmSVd4_xZ51yjElmzVh-EjVuG9C=w1534-h608-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczPdmIv7XLQM1x2scHDonWeZwE1Kly-gaUqU22lw6-HSM99W--4zD7wBbBt4Aqltnc1oIr7_KFHaXnx7J_hGCK-SComzeuxBQNUYadWhFwKZZTX8_-4TAZxDWIfKrRKbsAUaoslLKVJ80gAIacLhUdtw=w1658-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.2`:
![](https://lh3.googleusercontent.com/pw/AP1GczPEUwlFeHlv2oHFVrZMcrTcisPnUyeKpiAeQeW04QEB4UOz_7vZqeJ0pmoV5bpeHHBJCVsk2sNt-fT8rXINLRRp4_jHkQQp1Okkq6y9kOgLEd0dDJt0W-UGsSRDCIM_TXQaHv7JVLTFPv289CZxXE-3=w1397-h387-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczMA6L-UhO2XZcuUVDUkai-ey5fuITAE9_v6oDWVxgW3lz_CWBQFihi_BVLeRpJb7oCFY2GUG6v0pNP2s015Fmz-XTgJ-6IDdOE5tUecWDo_2nWvFVpTIO88VZXaHkX4XQVaSesUcMlz7KPTxSPyJzx7=w1654-h879-s-no-gm?authuser=1)

=> Thay đổi điều kiện đối với `ma_doituong_kcb = 1.7 và 1.11`:
![](https://lh3.googleusercontent.com/pw/AP1GczNyDlPSKW7kQLRJG-xWgy6L3y3-SyJItWCeAZN8zsth4L6ZMnQbIxuNuuYdKPPApEnR7aOpWGGSiDOxEvRwafbCboQOHXiZOZF35kbyZaBNcx44ijW27oQhg5hj7HBKUClxC8HjynKIWWdC4a_Kybn9=w1411-h604-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNg4qBeCX-B8tT1-SbdJRa2dsnRuTj8JmjGs2snT86nJYVkQuJ4OP339Nz9epgR87R-GHHQa7CiuIkEFNr1MRvow1bGGjSJgG--iC8NMTYShliA81Me209qHY1XOxLIwbgnpWucw3riMcRVhzwheCBP=w1654-h879-s-no-gm?authuser=1)
![](https://lh3.googleusercontent.com/pw/AP1GczNAC6VQj7bD-4EIzmLabFfMQrbzy-HUPAcjbsmR30lrgcPK-zmF02j_VGcFgzz82Zt_iAkDfNCh4RIdO95BQ7DJT0O2WGCJs5ESJ25Jvp4Nqisz-ODKV4WIdTouSxO2nmArBk1TLlOlmhglxlYmZvC9=w1658-h879-s-no-gm?authuser=1)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.1003.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510033-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510033-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510033-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.1003.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510032-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin: XML1 lấy sai Tiền bảo hiểm thanh toán và tiền bệnh nhân cùng chi trả - LOI - dh-issue- #550
- 🐛:  ***Chỉnh lỗi tính sai chi phí đồng chi trả khi theo tham số baohiem.tinhvuotmuc=1.***  ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-15h13p38.426.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/550

## [v.3.25.1003.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510031-NasDHSolutions.json)</sup></sup></sub>
- ✨:  TK - Triển khai KIOS thông minh - BV Phước Long (Bạc Liêu) - TRIENKHAI - dh-issue- #37
- ✨:  ***Thể hiện thêm thông tin xã tỉnh 2 cấp trên danh mục địa phương 3 cấp.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-13h59p35.535.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.3.25.1003.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510030-NasDHSolutions.json)</sup></sup></sub>
- ✨:  TK - Triển khai KIOS thông minh - BV Phước Long (Bạc Liêu) - TRIENKHAI - dh-issue- #37
- ✨:  ***Bổ sung chức năng lấy XML01 ma_xa_cutru và ma_tinh_cutru theo danh mục địa phương 2 cấp.***![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-explorer-2025-10-03-13h44p50.306.png) ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/10/DESKTOP-2FLMTI6-DH.UpModuleToDrive-2025-10-03-13h31p55.496.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.3.25.1002.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510021-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510021-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510021-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung link tải file SQL và đổi tên button `Import SQL` sang `Ánh xạ 3 cấp sang 2 cấp`
![](https://i.vgy.me/WAnaZR.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.3.25.1002.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32510020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thêm chức năng  `Import SQL` trên form danh mục địa phương 2 cấp để cập nhật dữ liệu các fields (matinh2cap, maxa2cap....) 
![](https://i.vgy.me/VO2m8t.png)
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/37

## [v.3.25.0926.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509261-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Xuất XML 4750 hỗ trợ tính lại XML3 cột tiền Bệnh nhân tự trả đối với Stent2 - YEUCAU - dh-issue- #308
- ✨:  ***Tính tiền theo mô tả.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-sidekick-2025-09-26-13h51p34.351.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/308

## [v.3.25.0926.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509260-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Xuất XML 4750 hỗ trợ tính lại XML3 cột tiền Bệnh nhân tự trả đối với Stent2 - YEUCAU - dh-issue- #308
- ✨:  ***Tính tiền theo mô tả.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-PgManager-2025-09-26-13h57p01.852.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/308

## [v.3.25.0924.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng ngưng sử dụng mã máy thực hiện cls (BV Thanh Bình) 
![](https://i.vgy.me/TUoro8.png)
![](https://i.vgy.me/LtWrYs.png)
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-mo-ta-cap-nhat-chuc-nang-ngung-su-dung-ma-may-thuc-hien-cls.md
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/448

## [v.3.25.0922.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509220-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Lỗi XML05 - Tạo số thứ tự không theo thời điểm biễn biến lâm sàng - TOLAPTRINH - dh-issue- #30
- ✨:  ***Chỉnh lại STT theo THOI_DIEM_DBLS trên XML05.*** ![](https://storage.googleapis.com/accurately-sharp-katydid.appspot.com/ShareX/2025/09/DESKTOP-2FLMTI6-explorer-2025-09-22-14h25p04.493.png)
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/30

## [v.3.25.0909.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509091-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung NGAY_TH_YL XML2 theo 4750 và 3762 (BV CLM và Châu thành BT) - YEUCAU - dh-issue- #144
- ✨:  ***Bổ sung theo yêu cầu, nếu NGAY_TH_YL rỗng, sẽ lấy giá trị NGAY_YL.*** ![](https://live.staticflickr.com/65535/54775972754_3a59da2ff3_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/144#issuecomment-14440

## [v.3.25.0909.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin: Chức năng Cập nhật danh mục bệnh viện theo cổng BHXH cập nhật sai cấp CMKT
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/510
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/498

- Ban đầu

![](https://i.vgy.me/n76hw4.png)

- Cập nhật lại

![](https://i.vgy.me/76x8U8.png)

- Sau khi cập nhật

![](https://i.vgy.me/l38dPy.png)

![](https://i.vgy.me/nFIGU6.png)

![](https://i.vgy.me/LKdK5k.png)

![](https://i.vgy.me/dBJfb2.png)

## [v.3.25.0908.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32509080-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML3 VTYT khi xuất có ngày kết quả và mã máy (BV Tam Nông)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/478

- Fix lỗi không gán giá trị ngay_kq, ma_may cho VTYT
![](https://i.vgy.me/ohBFZr.png)

## [v.3.25.0829.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508290-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Mã thẻ có ký Hiệu TQ tại XML4750_Bảng 1 cột gt_the_den không hiển thị hạn thẻ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/468

- Loại trừ chữ cái TQ của mã thẻ không áp dụng theo option BHXH giá trị thẻ đến

![](https://i.vgy.me/Ueq7wb.png)

## [v.3.25.0828.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - Mã thẻ có ký Hiệu TQ tại XML4750_Bảng 1 cột gt_the_den không hiển thị hạn thẻ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/468

- Loại trừ chữ cái TQ của mã thẻ không áp dụng theo option BHXH giá trị thẻ đến

![](https://i.vgy.me/Ueq7wb.png)

## [v.3.25.0821.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix không lưu được cấu hình phiếu chuẩn cho Vi sinh khi chỉnh và ghi nhật ký thay đổi cấu hình phiếu chuẩn.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

![](https://i.vgy.me/A6Dzbe.png)

## [v.3.25.0820.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508202-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508202-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508202-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Phụ Sản: Cập nhật danh mục mã đối tượng khám bệnh chữa bệnh theo QĐ 2010/QĐ-BYT - YEUCAU - dh-issue- #376
- ✨:  ***Cập nhật theo mô tả [ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md).*** 
- ![](https://live.staticflickr.com/65535/54707350475_f09e427448_b.jpg)
- ![](https://live.staticflickr.com/65535/54707214108_b164970a2c_c.jpg) ![](https://live.staticflickr.com/65535/54733205091_8408f3406f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.0820.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508201-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Treatment , Prescription hỗ trợ tham số không bắt buộc nhập Phương pháp vô cảm khi lập phiếu TT/PT
- ✨: Cho phép cấu hình không bắt buộc nhập phương pháp vô cảm khi lập phiếu TT/PT
![](https://i.vgy.me/SDoNFx.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/380

## [v.3.25.0820.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix chỉ hiển thị cập nhật thông tin cấu hình phiếu kết quả chuẩn cho mã loại : SH, HH, NT, ND, CM, VS1 sử dụng cho TT32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

![](https://i.vgy.me/G2JKTE.png)

![](https://i.vgy.me/rbTaNy.png)

## [v.3.25.0818.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508181-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Bổ sung NGAY_TH_YL XML2 theo 4750 và 3762 (BV CLM và Châu thành BT) - YEUCAU - dh-issue- #144
- ✨:  ***Bổ sung module theo yêu cầu.*** ![](https://live.staticflickr.com/65535/54728447039_1556299f66_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/144

## [v.3.25.0818.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription: Cập nhật toa thuốc theo thông tư 26
- ✨: Bổ sung checkbox `ICD được kê đơn thuốc trên 30 ngày - TT26` tại form Danh Mục ICD
![](https://i.vgy.me/1qt2Jc.png)
![](https://i.vgy.me/tRNf8P.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/367

## [v.3.25.0808.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508080-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Phụ Sản: Cập nhật danh mục mã đối tượng khám bệnh chữa bệnh theo QĐ 2010/QĐ-BYT - YEUCAU - dh-issue- #376
- ✨:  ***Cập nhật theo mô tả [ma_doituong_kcb_qd2010.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb_qd2010.md).*** 
- ![](https://live.staticflickr.com/65535/54707350475_f09e427448_b.jpg)
- ![](https://live.staticflickr.com/65535/54707214108_b164970a2c_c.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/376

## [v.3.25.0806.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508062-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Nghĩa Hành: Đổi mẫu xét nghiệm qua mẫu XN theo thông tư 32
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/60

- Bổ sung thông tin cấu hình thứ tự kết quả trên phiếu chuẩn
- Theo mô tả [Mau-Xet-Nghiem.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XETNGHIEM/Mau-Xet-Nghiem.md).

![](https://i.vgy.me/X0hqFx.png)

## [v.3.25.0806.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508061-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi không cập nhật được hồ sơ.***
![](https://live.staticflickr.com/65535/54703885910_0d227bc9d2_b.jpg)
![](https://live.staticflickr.com/65535/54703885410_ed353c7a81_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0806.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508060-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Lỗi Void DH.XML4750.HOSO..ctor khi in bảng kê - cập nhật tháng kế toán, cập nhật đối chiếu hồ sơ XML - LOI - dh-issue- #448
- 🐛:  ***Chỉnh lỗi code không cập nhật được xml.***![](https://live.staticflickr.com/65535/54703098515_0557950e96_b.jpg) ![](https://live.staticflickr.com/65535/54702968608_51f46006dc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/448

## [v.3.25.0804.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508042-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508042-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508042-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Treatment, Prescription hỗ trợ bắt chọn mã máy khi lập phiếu TT/PT dựa vào Danh mục cận lâm sàng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/381

- Bổ sung thông tin checkbox batbuoc_mamay DMCLS theo mô tả [BO_SUNG_THONG_TIN_NHAP_MA_MAY_PTTT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Quan-tri-Admin/BO_SUNG_THONG_TIN_NHAP_MA_MAY_PTTT.md)

![](https://i.vgy.me/Mwhkew.png)
![](https://i.vgy.me/FUKvaE.png)

## [v.3.25.0804.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508041-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Sa Đéc: XML 130 sai số tiền và số lượng thuốc khi bệnh nhân có chỉ định số lượng 3 số thập phân - LOI - dh-issue- #422
- 🐛:  ***Tăng số chữ số làm tròn đối với tiền thuốc, vtyt lên 3 con số.*** ![](https://live.staticflickr.com/65535/54698688405_7329156e63_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/422

## [v.3.25.0804.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32508040-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Admin - Reports XML1 4750 không lấy được GIAY_CHUYEN_TUYEN đối với BANT thanh toán ngày (BV Cái Răng) - LOI - dh-issue- #434
- 🐛:  ***Chỉnh lỗi không lấy được giay_chuyen_tuyen khi có chuyển viện đối với BANT thanh toán ngày lưu thiếu maba trong bảng chuyenvien.*** ![](https://live.staticflickr.com/65535/54697493202_52f3c99dd9_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/434

## [v.3.25.0730.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507302-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507302-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507302-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports - Admin: Chức năng Kiểm tra và cập nhật hồ sơ XML130 lệch số tiền - LOI - dh-issue- #362
- 🐛:  ***Tính lại Tổng chi đối với 4210 khi so sánh với 130 (Chỉ BHYT).*** ![](https://live.staticflickr.com/65535/54688413261_8c8fa58002_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/362

## [v.3.25.0730.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507301-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML3 cột Nguoi_thuc_hien load thêm CCHN của Bác sĩ trực (Bác sĩ đọc kết quả) - YEUCAU - dh-issue- #223
- ✨:  ***Chỉnh lỗi lấy sai người thực hiện, trường hợp chidinhcls.nguoi_thuc_hien đã lưu CCHN.*** ![](https://live.staticflickr.com/65535/54688528174_7b743c0b9f_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/223

## [v.3.25.0730.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507300-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - XML - Ký số dữ liệu chi phí khám chữa bệnh bảo hiểm y tế #337
- ✨: Bổ sung chức năng sinh file log `CHUKYSO_LOG.txt` vào thư mục cài đặt của module khi ký số phát sinh lỗi.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/337

## [v.3.25.0729.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật dll `DH.ChuKySo.dll` , bổ sung log khi ký xml báo lỗi
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/337

## [v.3.25.0729.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật dll `DH.ChuKySo.dll` , bổ sung log khi ký xml báo lỗi

## [v.3.25.0725.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507251-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML - Ký số dữ liệu chi phí khám chữa bệnh bảo hiểm y tế - YEUCAU - dh-issue- #337
- ✨:  ***Chỉnh lỗi xuất XML dạng base64 sau khi ký số, (ký số thành công, trả về định dạng xml như bình thường).*** 
- ![](https://live.staticflickr.com/65535/54677671426_0b324be99c_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/337

## [v.3.25.0725.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507250-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML - Ký số dữ liệu chi phí khám chữa bệnh bảo hiểm y tế - YEUCAU - dh-issue- #337
- ✨:  ***Chỉnh lỗi không tính được tổng chi khi xuất XML.*** ![](https://live.staticflickr.com/65535/54677510690_8fc526e776_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/337

## [v.3.25.0724.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507240-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML - Ký số dữ liệu chi phí khám chữa bệnh bảo hiểm y tế - YEUCAU - dh-issue- #337
- ✨:  ***Chỉnh các chức năng xuất XML thực hiện ký số theo cấu hình.*** 
- ![](https://live.staticflickr.com/65535/54675922789_1e44cf2474_b.jpg) 
- ![](https://live.staticflickr.com/65535/54676018255_f983eabcba_b.jpg) 
- ![](https://live.staticflickr.com/65535/54675905314_ded0059a02_b.jpg)  
- ![](https://live.staticflickr.com/65535/54675904749_ce346854cc_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/337

## [v.3.25.0722.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507220-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Printer: Cập nhật đối tượng chưa đúng khi bệnh nhân BANT (theo ngày, theo đợt) có hiệu chỉnh thông tin
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/409

- Cập nhật chức năng chỉnh thông tin bệnh nhân ngoại trú khi chỉnh đối tượng BANT

![](https://live.staticflickr.com/65535/54670835746_2c16d78b00_b.jpg)
![](https://live.staticflickr.com/65535/54671073814_533ed2e4d7_b.jpg)

## [v.3.25.0721.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507210-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - XML3 cột Nguoi_thuc_hien load thêm CCHN của Bác sĩ trực (Bác sĩ đọc kết quả) - YEUCAU - dh-issue- #223
- ✨:  ***Thực hiện XML03.NGUOI_THUC_HIEN theo mô tả [QD4570/XML03.NGUOI_THUC_HIEN.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/XML03.NGUOI_THUC_HIEN.md).*** ![](https://staging-jubilee.flickr.com/65535/54668781689_51c3e753a3_c.jpg)![](https://staging-jubilee.flickr.com/65535/54668868520_e47197ae00_b.jpg) ![](https://staging-jubilee.flickr.com/65535/54668770278_4fd7a8c602_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/223

## [v.3.25.0715.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507151-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Xử lý lại Viết tắt đối với tên tỉnh, thành phố (loại bỏ chữ `Thành Phố`,`Tp`,`Tỉnh`).*** ![](https://live.staticflickr.com/65535/54656575630_f373468cf3_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346#issuecomment-11106

## [v.3.25.0715.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung chức năng Chặn hoặc Cảnh báo khi sử dụng 1 vài thuốc đặc thù (có quy định số ngày tối thiểu khi sử dụng)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/249

- Bổ sung thông tin songaytoithieu tại chứ năng Tiện ích Thao tác danh mục thuốc
- Theo mô tả : [THUOC_SONGAYTOITHIEU.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/THUOC_SONGAYTOITHIEU.md)

![](https://live.staticflickr.com/65535/54655666714_e230cbacbe_b.jpg)

## [v.3.25.0713.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507130-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
- ✨:  ***Cập nhật ghi nhận thêm `matinh` nếu trong Excel có ghi nhận.*** ![](https://live.staticflickr.com/65535/54648062082_0e6b4c04c5_b.jpg)![](https://live.staticflickr.com/65535/54649134929_bcb5f03f56_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0712.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507121-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
- ✨:  ***Cập nhật ghi nhận thêm `matinh` nếu trong Excel có ghi nhận.*** ![](https://live.staticflickr.com/65535/54648062082_0e6b4c04c5_b.jpg)![](https://live.staticflickr.com/65535/54649134929_bcb5f03f56_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0712.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507120-NasDHSolutions.json)</sup></sup></sub>
- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
- ![](https://live.staticflickr.com/65535/54647958207_30aac279d0_b.jpg) ![](https://live.staticflickr.com/65535/54648855456_ee53158dec_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346

## [v.3.25.0711.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507112-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507112-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507112-NasDHSolutions.json)</sup></sup></sub>

- ✨:  YÊU CẦU - Bổ sung Danh mục địa phương theo Công văn số 1027/CTK-CSCL (gọi tắt Danh mục theo CV 915/CTK-CSCL) - YEUCAU - dh-issue- #346
- ✨:  ***Cập nhật thêm danh mục địa phương 2 cấp theo mô tả [CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CONGVAN-YEUCAU/Cong-van-915-CTK-CSCL-2025/Danh-muc-dia-phuong-Cong-van-915-v2.md).*** 
![](https://live.staticflickr.com/65535/54648177974_a9f28aabf8_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/346
<<<<<<< HEAD

## [v.3.25.0711.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	![](https://i.vgy.me/IJ5BbP.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294
<<<<<<< HEAD

## [v.3.25.0711.0]()
- ✨: Yêu cầu - Bảng kê 6556 bệnh nhân ngoại trú BV Tim Mạch Cần thơ #294
	- Cập nhật:
	![](https://i.vgy.me/IJ5BbP.png)

- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/294
=======

## [v.3.25.0703.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507031-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - Cập nhật MA_LOAI_RV khi xử trí Chuyển viện theo yêu cầu - YEUCAU - dh-issue- #285
- ✨:  ***Xử lý theo mô tả [XML01.MA_LOAI_RV.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/XML01.MA_LOAI_RV.md).*** ![](https://live.staticflickr.com/65535/54630180893_2f2ecef2f4_c.jpg) 
- ✨:  ***Bổ sung chức năng chọn ma4750 trên danh mục xử trí.*** ![](https://live.staticflickr.com/65535/54629136822_e86f8729b0_b.jpg)
- ✨:  ***Xuất XML theo cấu hình.*** ![](https://live.staticflickr.com/65535/54629112902_952fc57ba5_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/285

## [v.3.25.0703.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32507030-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - Reports - Admin: Chức năng Kiểm tra và cập nhật hồ sơ XML130 lệch số tiền - LOI - dh-issue- #362
- 🐛:  ***Bỏ kiểm tra cột t_bntt giữa 4210 và 130, lý do lưu dữ liệu xml là lưu đầy đủ chi phí kể cả pham_vi=2, nên việc so sánh giữa 4210 và 130 không còn hợp lý.*** ![](https://live.staticflickr.com/65535/54629991409_b318fa7cd7_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/362

## [v.3.25.0624.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282

- Fix lỗi không thông báo cập nhật hoá đơn khi đã mở khoá thay thế
- Theo mô tả : [BO_SUNG_CHINH_VA_THAY_THE_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_CHINH_VA_THAY_THE_HDDT.md)

![](https://live.staticflickr.com/65535/54610905713_57883a3132_b.jpg)

## [v.3.25.0618.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506180-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung hàm xử lý hóa đơn điện tử VIETTEL
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/282

- Cập nhật chức năng kiểm tra phiếu thu theo tham số ngoaitru.phieuthu, cập nhật lại trạng thái thuchi.hddt_thaythe cho các phiếu thu đã lập HDDT khi hoàn thành chỉnh thông tin bệnh nhân tại Form Chỉnh thông tin bệnh nhân ngoại trú.
- Ghi nhật ký thêm thông tin chỉnh thông tin khi bệnh nhân đã có phiếu thu.
- Theo mô tả [BO_SUNG_CHINH_VA_THAY_THE_HDDT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/FEES/BO_SUNG_CHINH_VA_THAY_THE_HDDT.md)
![](https://live.staticflickr.com/65535/54597868030_a900845925_b.jpg)

## [v.3.25.0606.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án ngoại trú thanh toán theo ngày (BV Thốt Nốt)
- 🐛: Chức năng đổi mã bệnh án ngoại trú theo ngày chưa cập nhật được thuốc.
![](https://i.vgy.me/AevAnv.png)
![](https://i.vgy.me/7VzMXM.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/346

## [v.3.25.0605.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32506050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án ngoại trú thanh toán theo ngày (BV Thốt Nốt)
![](https://upanh.tv/image/PgManager-qe337kq2uC.e4Nxn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/346

## [v.3.25.0527.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BV Tim Mạch CT: Đề nghị phần mềm bổ sung tính năng Hỗ trợ KCB theo thông tư 01/2025
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/122
- 📗: Tại form [Danh mục bệnh ICD10]8: Bổ sung control hỗ trợ người dùng xác định có hỗ trợ chuyển tuyến hay không, tương ứng với cột dmicd.giatri1nam (áp dụng cho trường hợp xử trí chuyển tuyến người bệnh có bệnh theo Phụ lục III của Thông tư 01).
![](https://i.ibb.co/C3GSYyWt/Debug-Hospital-Admin-i-Xp-KGBE4-OD.png)
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Thong-tu-01-2025-BYT.md#user-content-fnref-2025-04-19-02-c10ebfa67abd0291dd40b079b461049d

## [v.3.25.0519.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505190-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Chỉnh lỗi sai thanh_tien_bh.*** ![](https://live.staticflickr.com/65535/54529635929_a9d30f0a27_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0517.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505170-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu: Thay đổi cách tính stent thứ 2 ở các module (Reports - Admin - Services -Treatment) - YEUCAU - dh-issue- #232
- ✨:  ***Xử lý XML03.*** 
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì t_trantt = 18.000.000***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì vẫn tính THANH_TIEN_BH = SO_LUONG * DON_GlA_BH * TYLE_TT_DV/100 * TYLE_TT_BH/100.***
  - ***Bổ sung mô tả cách ghi nhận đối với VTYT (ma_nhom = 10) và có dmthuoc.stent = 2 thì tyle_tt_bh = 100.***
- ![](https://live.staticflickr.com/65535/54525106753_40e000f815_b.jpg)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/232

## [v.3.25.0515.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung thêm cấu hình trên danh mục Giường bệnh 4210
![](https://i.imgur.com/6Egj7fu.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/204

## [v.3.25.0515.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Sau khi thực hiện cấu hình hiển thị Kiosk một phòng bất kỳ và Lưu lại, thì phần mềm load lại danh mục phòng có cả phòng được đánh dấu cột `dmphong.xoa=1`
![](https://i.imgur.com/TacDQkV.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.3.25.0514.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Hỗ trợ Lấy số thứ tự tại Kios cho Bệnh viện đa khoa thành phố Cần Thơ
- ✨: Tại module Admin: Danh mục phong, bổ sung thêm control cho phép quản trị phần mềm cấu hình phòng khám hiển thị tại Kiosk để người bệnh chọn (tương ứng cập nhật giá trị cột dmphong.showkiosk). Tại Kiosk chỉ hiển thị các phòng có cấu hình được phép hiển thị.
![](https://i.imgur.com/cQpkvKX.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/192

## [v.3.25.0513.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505131-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Prescription chức năng nhập viện chuyển toa thuốc tủ trực ngoại trú đã thu (BV Đặng Thùy Trâm) #286
	- Cập nhật admin: hỗ trợ cập nhật lại những hồ sơ bị sai qua chức năng đối soát

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/286
<<<<<<< HEAD

## [v.3.25.0513.0]()
- 🐛: Lỗi - Prescription chức năng nhập viện chuyển toa thuốc tủ trực ngoại trú đã thu (BV Đặng Thùy Trâm) #286
	- Cập nhật admin: hỗ trợ cập nhật lại những hồ sơ bị sai qua chức năng đối soát

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/286
=======

## [v.3.25.0512.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bổ sung thêm cấu hình trên danh mục Giường bệnh 4210
- ✨: Trên form Danh mục giường bệnh, bổ sung thêm checkbox để ghi nhận trạng thái sử dụng của giường bệnh.
![](https://i.imgur.com/jLtL6Ve.png)
https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/NOITRU/Mo-ta-bo-sung-chuc-nang-cau-hinh-su-dung-danh-muc-giuong.md
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/204

## [v.3.25.0510.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505100-NasDHSolutions.json)</sup></sup></sub>
- 🐛:  Lỗi - BV Ô Môn: XML9 lấy sai thông tin con (lấy dữ liệu con đã xóa) - LOI - dh-issue- #292
- 🐛:  ***Xử lý XML09 lấy theo trạng thái xoa = 0.*** ![](https://i.imgur.com/dTgBqtG.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/292#issuecomment-7438

## [v.3.25.0509.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi: Lệch thành tiền ở Admin, Treatment và Report BV Ung Bướu CT #279
	- Treament:
	![](https://i.imgur.com/8VAq7Oo.png)

	- Amdmi:
	![](https://i.imgur.com/pNETWAt.png)

	- Report:
	![](https://i.imgur.com/Yt6fxFC.png)

	- Chạy đối soát nếu lệch số liệu:
	![](https://i.imgur.com/sCnSaOC.png)
	![](https://i.imgur.com/0ocTVFz.png)
	![](https://i.imgur.com/RSzjvBA.png)

- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/279

## [v.3.25.0505.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32505050-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - SẢN NHI TRÀ VINH - Đăng ký nhận bệnh BHYT có mã nơi ĐKBĐ 84001 thì mặc định Đúng Tuyến
- ✨: https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/BHXH-THONGTUYEN/Tiep-nhan-benh-dung-tuyen-BV-tuyen-tinh.md
- ✨: ![](https://i.imgur.com/jF3XNjp.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/107

## [v.3.25.0423.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504233-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504233-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504233-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Bổ sung chức năng cập nhật Danh mục bệnh viện trên module Admin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/185

- Mặc định bhyt = 1 khi thêm mới CSKCB vào danh mục bệnh viện

![](https://i.imgur.com/xUdzSi4.gif)

## [v.3.25.0423.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504232-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504232-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504232-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - BV Trà Cú: Liên thông dữ liệu Hồ sơ sức khỏe điện tử - YEUCAU - dh-issue- #53
- ✨:  ***Bổ sung chức năng gửi dữ liệu liên thông hồ sơ sức khỏe lên cổng Viettel.*** 
- ![](https://i.imgur.com/zz7Pioe.png)  ![](https://i.imgur.com/wJVVsSt.png)  ![](https://i.imgur.com/uGZG7az.png)
- ✨: ***Bổ sung chức năng gửi tự động theo cấu hình kèm theo khi gửi BHXH*** ![](https://i.imgur.com/AS0VJLN.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/53

## [v.3.25.0423.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504231-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - ADMIN - Hiệu chỉnh thông tin ngoại trú lỗi
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/258

![](https://i.imgur.com/H53Hx8k.png)

## [v.3.25.0423.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504230-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Bổ sung chức năng cập nhật Danh mục bệnh viện trên module Admin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/185

- Bổ sung kiểm tra và cảnh báo mã tỉnh không tồn tại hoặc không xác định khi thêm dữ liệu vào Danh mục bệnh viện
![](https://i.imgur.com/rWznwmx.png)

## [v.3.25.0422.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504221-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504221-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504221-NasDHSolutions.json)</sup></sup></sub>
- ✨: YÊU CẦU - Bổ sung chức năng cập nhật Danh mục bệnh viện trên module Admin
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/185

![](https://i.imgur.com/elqNabM.gif)

## [v.3.25.0422.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504220-NasDHSolutions.json)</sup></sup></sub>
- ✨:  TK - Triển khai 12 trạm xã Châu Thành - Đồng Tháp - TRIENKHAI - dh-issue- #12
- ✨:  ***Bổ sung key bản quyền theo danh sách.***
- ☑: https://i.dh-his.com/hdhiswork/TRIENKHAI/issues/12

## [v.3.25.0421.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504210-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi XML 4750, C79, 21 khi bệnh nhân có CLS thanh BHYT có check lấy giá DV.
![](https://i.imgur.com/MBKgtk5.png)
![](https://i.imgur.com/XqiI8g0.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/249

## [v.3.25.0416.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Treatment, Admin: Cho phép chỉnh thời gian nhập viện trước thời gian đăng ký KCB trong Hiệu chỉnh thông tin bệnh nhân nội trú
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/239

![](https://i.imgur.com/aNrDffo.png)

## [v.3.25.0415.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504150-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Treatment, Admin: Cho phép chỉnh thời gian nhập viện trước thời gian đăng ký KCB trong Hiệu chỉnh thông tin bệnh nhân nội trú
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/239

![](https://i.imgur.com/2UBUZlS.png)

## [v.3.25.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504140-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi lệch MA_LOAI_KCB trên XML4750 giữa Admin và Reports.
![](https://i.imgur.com/bngZQpM.png)
![](https://i.imgur.com/QEAxO9V.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/227

## [v.3.25.0413.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504130-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi Chức năng Đối soát hồ sơ so với XML4210 - Cập nhật hồ sơ XML130 chưa đúng (màu vàng).
![](https://i.imgur.com/WpduqPQ.png)
![](https://i.imgur.com/pSVuHw6.png)
![](https://i.imgur.com/qpnw4nV.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/232

## [v.3.25.0409.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504091-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Treatment: Phần mềm không ràng buộc khi chỉnh ngày ra viện lớn hơn ngày hiện tại trong Hiệu chỉnh thông tin bệnh nhân nội trú
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/215

![](https://i.imgur.com/Udm9UFR.png)

## [v.3.25.0409.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Phần mềm không ràng buộc khi chỉnh ngày ra viện lớn hơn ngày hiện tại trong Hiệu chỉnh thông tin bệnh nhân nội trú
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/215

![](https://i.imgur.com/5YbXi2F.png)

## [v.3.25.0401.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32504010-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Form Xuất XML4750: Sửa lỗi xuất XML và gửi XML có chi phí ngoài bảo hiểm (pham_vi=2).
![](https://i.imgur.com/VZ790v6.png)
![](https://i.imgur.com/SccuRKn.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/189

## [v.3.25.0329.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cấu trúc hỗ trợ khách hàng thay đổi URL gửi SMS đối với VNPT ![](https://i.imgur.com/ZbwWdzu.png)

## [v.3.25.0329.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503290-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung cấu hình xuất dữ liệu C79-HD tại form **Cấu hình tham số gửi dữ liệu Xml lên cổng BHXH** module **Admin**, TAB **Mẫu C79-HD đối với 4750/3176**, cho `Giá trị từ cột 1 đến 10`. Theo mô tả: [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md).
![](https://i.imgur.com/r0QIoGX.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/139

## [v.3.25.0328.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Cập nhật theo nhu cầu thực tế của dự án phân luồng.
![](https://i.imgur.com/XzIQxU7.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/140

## [v.3.25.0325.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503250-NasDHSolutions.json)</sup></sup></sub>

- 🐛: Sửa lỗi chức năng `Tạo cấu trúc hỗ trợ Dược không bị âm kho ==> Xóa cấu trúc` không thực hiện được.
![](https://i.imgur.com/ABajIB1.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/182

## [v.3.25.0324.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503240-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng đổi mã bệnh án trong Hiệu chỉnh thông tin không cập nhật lại mã bệnh án bảng chuyenphong
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/154

## [v.3.25.0316.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503160-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
	Module Admin:
	![](https://i.imgur.com/csbFWwu.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114

## [v.3.25.0314.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503141-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thuộc tính cấu hình `Chi phí chênh lệch VTYT (tại bang3)` và `Chi phí chênh lệch dịch vụ, kỹ thuật (CLS, tại bang3)` đối với `mẫu C79-HD (dữ liệu theo XML4750/XML3176)`. Chi tiết theo mô tả: [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md).
![](https://i.imgur.com/lXmIDd9.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/74

## [v.3.25.0314.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503140-NasDHSolutions.json)</sup></sup></sub>

- ✨: Bổ sung thuộc tính cấu hình `Chi phí chênh lệch VTYT (tại bang3)` và `Chi phí chênh lệch dịch vụ, kỹ thuật (CLS, tại bang3)` đối với `mẫu C79-HD (dữ liệu theo XML4750/XML3176)`. Chi tiết theo mô tả: [XML130/QD4570/Mô tả XML130 - Module Reports xuất XML theo Quyết định 4750 và Mẫu C79 lấy từ dữ liệu XML4750.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20Module%20Reports%20xu%E1%BA%A5t%20XML%20theo%20Quy%E1%BA%BFt%20%C4%91%E1%BB%8Bnh%204750%20v%C3%A0%20M%E1%BA%ABu%20C79%20l%E1%BA%A5y%20t%E1%BB%AB%20d%E1%BB%AF%20li%E1%BB%87u%20XML4750.md).
![](https://i.imgur.com/lXmIDd9.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/74

## [v.3.25.0313.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503134-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503134-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503134-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng xuất dữ liệu `XML4750` và `XML3176` các chi phí trong và ngoài phạm vi. Theo mô tả: [XML130/Xuat-du-lieu-XML4750-va-XML3176.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Xuat-du-lieu-XML4750-va-XML3176.md)
![](https://i.imgur.com/LRUbP9v.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/55

## [v.3.25.0313.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503133-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503133-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503133-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng xuất dữ liệu `XML4750` và `XML3176` các chi phí trong và ngoài phạm vi. Theo mô tả: [XML130/Xuat-du-lieu-XML4750-va-XML3176.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Xuat-du-lieu-XML4750-va-XML3176.md)
![](https://i.imgur.com/LRUbP9v.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/55

## [v.3.25.0313.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503132-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503132-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503132-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bắt buộc nhập CCCD đối với đối tượng Khám sức khỏe (BV Thanh Bình)
- Cập nhật theo mô tả:
![](https://i.imgur.com/8xilS8l.png)
![](https://i.imgur.com/tbJJHIC.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/82

## [v.3.25.0313.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng xuất dữ liệu `XML4750` và `XML3176` các chi phí trong và ngoài phạm vi. Theo mô tả: [XML130/Xuat-du-lieu-XML4750-va-XML3176.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Xuat-du-lieu-XML4750-va-XML3176.md)
![](https://i.imgur.com/LRUbP9v.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/55

## [v.3.25.0313.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503130-NasDHSolutions.json)</sup></sup></sub>

- ✨: Chức năng xuất dữ liệu `XML4750` và `XML3176` các chi phí trong và ngoài phạm vi. Theo mô tả: [XML130/Xuat-du-lieu-XML4750-va-XML3176.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/Xuat-du-lieu-XML4750-va-XML3176.md)
![](https://i.imgur.com/LRUbP9v.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/55

## [v.3.25.0312.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503124-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503124-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503124-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Bắt buộc nhập CCCD đối với đối tượng Khám sức khỏe (BV Thanh Bình)
- Cập nhật theo mô tả:
![](https://i.imgur.com/fJ9ckLv.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/82

## [v.3.25.0312.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503123-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503123-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503123-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114
<<<<<<< HEAD

## [v.3.25.0312.2]()
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114

## [v.3.25.0312.1]()
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114

## [v.3.25.0312.0]()
- 🐛: Lỗi - Lệch tiền XML4750 và Bảng kê 6556 (BV Ung Bướu) #114
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/114
=======

## [v.3.25.0310.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32503100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Bổ sung dấu hiệu trên danh mục CLS cho trường hợp CLS gửi đơn vị khác thực hiện
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/84

- Cập nhật script trước khi sử dụng

![](https://i.imgur.com/AxCwSua.gif)

## [v.3.25.0228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Ràng buộc số điện thoại bệnh nhân - cập nhật Form chỉnh thông tin ngoại trú - nội trú
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/74

![](https://i.imgur.com/zqmFXvt.png)

## [v.3.25.0223.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502231-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502231-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502231-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - xuất Excel cv 3360 mẫu 79/80 - 19, 20, 21 (BV Ung Bướu) - YEUCAU - dh-issue- #61
- ✨:  ***Thêm chức năng cấu hình trường xuất dữ liệu trên chức năng [Cấu hình tham số gửi dữ liệu Xml lên cổng BHXH] .*** ![](https://i.imgur.com/5jcqYjJ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/61

## [v.3.25.0223.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502230-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502230-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502230-NasDHSolutions.json)</sup></sup></sub>
- ✨:  Yêu cầu - xuất Excel cv 3360 mẫu 79/80 - 19, 20, 21 (BV Ung Bướu) - YEUCAU - dh-issue- #61
- ✨:  ***Thêm option để cấu hình.*** ![](https://i.imgur.com/5jcqYjJ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/61

## [v.3.25.0221.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: LỖI - XML4 - DON_VI_DO: Đơn vị đo % không hiển thị - (dh-issue/LOI/#76)
- 🐛: ***Chỉnh lỗi mất XML04.DON_VI_DO, những hồ sơ đã ghi nhận sai phải thực hiện đối soát lại.*** ![](https://i.imgur.com/8JNfwKW.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/76

## [v.3.25.0211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502111-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - Thay đổi option gửi dữ liệu kèm theo thông tin HDDT cho phép người dùng chọn móc thời gian theo ngày
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/BTyb1Nx.png)

## [v.3.25.0211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - rebuild
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/5G753R1.png)

## [v.3.25.0210.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502102-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502102-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502102-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG - rebuild
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/5G753R1.png)

## [v.3.25.0210.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502101-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502101-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502101-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2
- 📗: Bổ sung thêm dll OTH.Entity thêm option less2025

![](https://i.imgur.com/5G753R1.png)

## [v.3.25.0210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp với hệ thống MISA - PHÚC GIA KHANG
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/2

![](https://i.imgur.com/5G753R1.png)

## [v.3.25.0206.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502062-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502062-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502062-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lôi - XML130 tính sai chi phí đối với bệnh nhân có nhập chứng nhận miễn khi chi phsi điều trị ở 2 năm (BV Tim Mạch CT) - (dh-issue/LOI/#60)
- 🐛: Chỉnh lỗi chưa tính ngày kết thúc miễn chi trả ![](https://i.imgur.com/ZLbMeAK.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/60

## [v.3.25.0206.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502061-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502061-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502061-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện kết nối QR (HD Bank) - BV Cù Lao Minh - (dh-issue/YEUCAU/#32)
- ✨: Bổ thanh PrivateCode: `thanhtoanqr`, ![](https://i.imgur.com/UpTWyVA.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/32

## [v.3.25.0206.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32502060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Trà Cú: Không xuất được XML 4750 kèm ký số demo và gửi XML 4750 kèm chữ ký số demo (cổng đào tạo) - (dh-issue/LOI/#51)
- ![](https://i.imgur.com/II6z9C2.png) ![](https://i.imgur.com/UZ78MXu.png) ![](https://i.imgur.com/AaqTEyE.png) ![](https://i.imgur.com/kPRS3TE.png) ![](https://i.imgur.com/NpQr5Vn.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/51

## [v.3.25.0114.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501141-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501141-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501141-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm thông tin Cấp CMKT cho danh mục Bệnh viện và Hỗ trợ Cấp CMKT cho danh mục ICD10 - Chỉnh bố cục form
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/20

![](https://i.imgur.com/UtxTYzR.png)
![](https://i.imgur.com/1pbsezQ.png)

## [v.3.25.0114.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm thông tin Cấp CMKT cho danh mục Bệnh viện và Hỗ trợ Cấp CMKT cho danh mục ICD10
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/20

![](https://i.imgur.com/9F1ltXf.png)

-Thêm Thông tin Cấp CMKT cho danh mục Bệnh viện
![](https://i.imgur.com/f9huVO4.png)

-Thêm thông tin Hỗ trợ cấp CMKT cho danh mục ICD10
![](https://i.imgur.com/s0Y3RcI.png)

## [v.3.25.0113.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501131-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501131-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501131-NasDHSolutions.json)</sup></sup></sub>

- ✨: Yêu cầu: Register mở chức năng Đăng ký khám Online cho BV ĐKTP Cần Thơ và BV Ô Môn - (dh-issue/YEUCAU/#26)
- ✨: Mở rộng chức năng cập nhật các chức năng triển khai riêng. ![](https://i.imgur.com/rdSrg7Y.png) ![](https://i.imgur.com/zFZOBRi.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/26

## [v.3.25.0113.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Register mở chức năng Đăng ký khám Online cho BV ĐKTP Cần Thơ và BV Ô Môn - (dh-issue/YEUCAU/#26)
- ✨: Mở rộng chức năng cập nhật các chức năng triển khai riêng. ![](https://i.imgur.com/rdSrg7Y.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/26

## [v.3.25.0106.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501060-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin tự tắt khi thao tác chức năng chi tiết bộ cls (PK Medic miền đông) - (dh-issue/LOI/#25) ![](https://i.imgur.com/YDuux2j.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/25

## [v.3.25.0105.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501051-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin tự tắt khi thao tác chức năng chi tiết bộ cls (PK Medic miền đông) - (dh-issue/LOI/#25) ![](https://i.imgur.com/YDuux2j.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/25

## [v.3.25.0105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Admin: danh mục CLSTT37, Tham số hệ Thống, Nhật ký hệ thống (BV Phụ Sản) - (dh-issue/LOI/#21) ![](https://i.imgur.com/qAwyzVW.png)
- 🐛: Chỉnh lỗi mất giao diện và Menu Hệ thống không có tác dụng khi click vào.
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/21

## [v.3.25.0104.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501041-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501041-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501041-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - ADMIN 4750: XML3 CỘT NGAY_KQ SAI THỜI GIAN SO VỚI chidinhcls.ngaykq - (dh-issue/LOI/#19) ![](https://i.imgur.com/KyisVS7.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/19

## [v.3.25.0104.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501040-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - ADMIN 4750: XML3 CỘT NGAY_KQ SAI THỜI GIAN SO VỚI chidinhcls.ngaykq - (dh-issue/LOI/#19) ![](https://i.imgur.com/KyisVS7.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/19

## [v.3.25.0102.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32501020-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật thêm cột `current.dmloaicls` vào Danh mục Loại cận lâm sàng
![](https://i.imgur.com/AZnDfkP.png)
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.24.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412310-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Phân luồng Bệnh Viện Phụ Sản Cần Thơ
- ✨: Thực hiện Bổ sung danh mục khu vực
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.24.1228.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - SMS ![](https://i.imgur.com/3jfUSB3.png)
- 🐛: Kiểm thử công cụ build
- ☑: https://i.dh-his.com/test/LOI/issues/4

## [v.3.24.1227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã chính thức 96176 Phòng khám đa khoa Y Đức Sài Gòn - YEUCAU
- ☑: https://i.dh-his.com/test/YEUCAU/issues/4

## [v.3.24.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412260-NasDHSolutions.json)</sup></sup></sub>
- ✨: DUAN - Phân luồng Bệnh Viện Phụ Sản Cần Thơ
- ✨: Thực hiện Bổ sung danh mục khu vực
![](https://i.imgur.com/P9DKFtS.png)
![](https://i.imgur.com/Is4HYVF.png)
- ☑: https://github.com/dhhiswork/DuAn/issues/7

## [v.3.24.1224.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412242-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412242-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412242-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Tích hợp ký số XML lên cổng BHXH theo tài liệu mới từ đối tác SoftDream
- ![](https://i.imgur.com/8VSMycW.png) ![](https://i.imgur.com/mZz7KGC.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/13

## [v.3.24.1224.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412241-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412241-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412241-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mô tả thực hiện QĐ3176-BYT
- ✨: ***Bổ sung theo [Mô tả thực hiện QĐ3176-BYT](https://github.com/dhhiswork/To_lap_trinh/issues/7)*** 
![](https://i.imgur.com/vpL3Ju9.png)
![](https://i.imgur.com/oF5XL2O.png)
![](https://i.imgur.com/qUfDQ6X.png)
![](https://i.imgur.com/A9TwVDy.png)
![](https://i.imgur.com/jf1vb6N.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/7

## [v.3.24.1224.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412240-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412240-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412240-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mô tả thực hiện QĐ3176-BYT
- ✨: ***Bổ sung theo [Mô tả thực hiện QĐ3176-BYT](https://github.com/dhhiswork/To_lap_trinh/issues/7)*** 
![](https://i.imgur.com/vpL3Ju9.png)
![](https://i.imgur.com/oF5XL2O.png)
![](https://i.imgur.com/qUfDQ6X.png)
![](https://i.imgur.com/A9TwVDy.png)
![](https://i.imgur.com/jf1vb6N.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/7

## [v.3.24.1220.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Các module add mã tạm 96151 Phòng khám đa khoa Sài Gòn Y Đức ·
- ☑: https://github.com/dhhiswork/YeuCau/issues/60

## [v.3.24.1217.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412170-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412170-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412170-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin chỉnh đối tượng bệnh nhân không lưu được đối tượng cần chỉnh (BV Ung Bướu)
![](https://i.imgur.com/oq4vzxU.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/68

## [v.3.24.1213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412130-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Hiệu chỉnh thông tin chỉnh đối tượng bệnh nhân không lưu được đối tượng cần chỉnh (BV Ung Bướu)
- ✨: Trường hợp `psdangky.dain = 1` thông báo đến người dùng không thể thay đổi đối tượng
![](https://i.imgur.com/aITaIoD.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/68

## [v.3.24.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412110-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Chức năng hiệu chỉnh thông tin bệnh nhân trên Admin, Register, Prescription, Printer, hiệu chỉnh thông tin BANT không cập nhật lại trạng thái tuyenxml từ 1 thành 0 khi đổi BV cấp thẻ trong psdangky, bnnoitru -> khi in bảng kê bị sai trang thái tuyến (trái tuyến) đúng là thông tuyến.
![](https://i.imgur.com/PCmnZNx.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1210.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412100-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - ADMIN 4750 - XML3: PP_VO_CAM Công khám và Xét nghiệm đều lấy mã PP_Vo_Cam=4 ·
- 🐛: Bỏ cấu hình mặc định PP_VO_CAM=4 nếu không ![](https://i.imgur.com/qV5Z3Tn.png)
- ☑: https://github.com/dhhiswork/Loi/issues/77

## [v.3.24.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Prescription, Treatment bổ sung tham cảnh báo giờ lập phiếu TT/PT cùng ekip ![](https://i.imgur.com/1O4wEGI.png) (***Có cập nhật cấu trúc mới***)
- ✨: Thực hiện theo [Mô tả Kiểm tra thời gian kết quả HA-CN-TT-PT.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20Ki%E1%BB%83m%20tra%20th%E1%BB%9Di%20gian%20k%E1%BA%BFt%20qu%E1%BA%A3%20HA-CN-TT-PT.md)
- ☑: https://github.com/dhhiswork/YeuCau/issues/38

## [v.3.24.1205.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412052-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412052-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412052-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - chức năng gửi xml4750 (BV Ô Môn)
- 🐛: Chỉnh lỗi lấy sai thông tin cấu hình khi gửi hồ sơ XML4750
- ☑: https://github.com/dhhiswork/Loi/issues/69

## [v.3.24.1205.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412051-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412051-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412051-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Xử lý lỗi NGAY_RA đối với chức năng gửi BN HIV 
- ✨: Khi xuất XML4750 riêng đối với HIV, trường hợp NGAY_RA rỗng sẽ lấy giá trị `psdangky.ngayinphieu`, nếu rỗng (chưa in phiếu 01) sẽ lấy tại `fhi.fhi_qtdieutri.ngaydt` ![](https://i.imgur.com/QpK53lN.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/33

## [v.3.24.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - chức năng gửi xml4750 (BV Ô Môn)
- 🐛: Bổ sung ghi nhận chi tiết lỗi khi gửi Hồ sơ 4750 khi gửi gặp lỗi, chi tiết 
```
05/12/2024 08:15:36: AGiamDinhAPIERROR: KHÔNG THỂ LẤY PHIÊN LÀM VIỆC: EMPTY access_token, id_token. Response: . Options: {"username":"92007_BV","passwordHash":"09E4A8C7E1C3B47D40F2B935D0E0BEF5","url":"https://egw.baohiemxahoi.gov.vn","tokenResource":"/api/token/take","hosoXMLResource":"/api/qd130/guiHoSoXmlQD4750","checkInResource":"/api/qd130/checkInKcbQd4750"}
DebugOTH.exe
DebugOTH.exe
1.24.1031.1
```
- ☑: https://github.com/dhhiswork/Loi/issues/69

## [v.3.24.1203.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412032-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện ký số khi với XML lên cổng (test cổng đào tạo)
- ✨: Cập nhật code loại bỏ hết namespace attributes theo Yêu cầu của đối tác Ký số ![](https://i.imgur.com/VS2GqiW.png) ![](https://i.imgur.com/3MoKpkR.gif)
- ☑: https://github.com/dhhiswork/YeuCau/issues/20

## [v.3.24.1203.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412031-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện ký số khi với XML lên cổng (test cổng đào tạo)
- ✨: Cập nhật code 
- ☑: https://github.com/dhhiswork/YeuCau/issues/20

## [v.3.24.1203.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện ký số khi với XML lên cổng (test cổng đào tạo)
- ✨: Cập nhật code 
- ☑: https://github.com/dhhiswork/YeuCau/issues/20

## [v.3.24.1201.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412010-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412010-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32412010-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thực hiện ký số khi với XML lên cổng (test cổng đào tạo) 
- ✨: Bổ sung chức năng xuất XML có ký số với đối tác SoftDream ![](https://i.imgur.com/wPeXx1J.png) ![](https://i.imgur.com/Vyt5JOO.png)
- ✨: Bổ sung chức năng Gửi cổng đào tạo có kèm ký số với đối tác SoftDream ![](https://i.imgur.com/grF8hAj.png)
- ✨: Thêm cấu hình thông số kết nối với cổng đào tạo. Khi thực hiện các nghiệp vụ có liên quan tới cổng đào tạo sẽ sử dụng những thông tin này. ![](https://i.imgur.com/yM3IxvG.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/20

## [v.3.24.1130.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411301-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411301-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411301-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung checkbox XML, các module ký XML dựa vào check để lấy chữ ký
- 🐛: ![](https://i.imgur.com/uvLyTnQ.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/3

## [v.3.24.1130.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật form Thông Tin CTS
![](https://i.imgur.com/djVMxH0.png)
- ☑: https://github.com/dhhiswork/To_lap_trinh/issues/3

## [v.3.24.1129.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411294-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411294-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411294-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Reports XML4210 và XML4750 MA_BENHKHAC VÀ MA_BENH_KT ghi nhận luôn mã bệnh YHCT (PK Đông Tây) ![](https://i.imgur.com/AbsLJUr.png). 
- 🐛: Lưu ý: Những hồ sơ đã lưu sai phải dùng chức năng đối soát để cập nhật lại.
- ☑: https://github.com/dhhiswork/Loi/issues/58

## [v.3.24.1129.3]()
- 🐛: Lỗi - Reports XML4210 và XML4750 MA_BENHKHAC VÀ MA_BENH_KT ghi nhận luôn mã bệnh YHCT (PK Đông Tây) ![](https://i.imgur.com/AbsLJUr.png). 
- 🐛: Lưu ý: Những hồ sơ đã lưu sai phải dùng chức năng đối soát để cập nhật lại.
- ☑: https://github.com/dhhiswork/Loi/issues/58

## [v.3.24.1129.2]()
- 🐛: Lỗi - Reports XML4210 và XML4750 MA_BENHKHAC VÀ MA_BENH_KT ghi nhận luôn mã bệnh YHCT (PK Đông Tây) ![](https://i.imgur.com/AbsLJUr.png). 
- 🐛: Lưu ý: Những hồ sơ đã lưu sai phải dùng chức năng đối soát để cập nhật lại.
- ☑: https://github.com/dhhiswork/Loi/issues/58

## [v.3.24.1129.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411291-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Số 10: Phần mềm lấy sai XML1.SO_NGAY_DTRI bệnh nhân bệnh án nội trú ban ngày 
- 🐛: Chỉnh lỗi sai ngày điều trị khi ma_loaikcb=04 ![](https://i.imgur.com/U7KYnpz.png)
- ☑: https://github.com/dhhiswork/Loi/issues/56

## [v.3.24.1129.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Thêm cách nhập Hộ chiếu mẫu mới gồm 1 chữ cái + 8 số (hiện tại phần mềm chưa cho nhập)
- 🐛: Cho phép nhập thêm dạng hộ chiếu 9 ký tự (1 chữ, 8 số) ![](https://i.imgur.com/FIXDzaJ.png) ![](https://i.imgur.com/PsbqqQY.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/28

## [v.3.24.1128.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411282-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411282-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411282-NasDHSolutions.json)</sup></sup></sub>
- ✨: - 🐛: Lỗi - Admin load sai danh sách đối tượng KHÔNG BHYT
- 🐛: Chỉnh lỗi ghi nhận sai giá trị XML01.T_TONGCHI_BH khi tạo XML4750 (những trường hợp có PHAM_VI=2). Những trường hợp đã ghi nhận sai phải dùng Chức năng đối soát, nếu không có hồ sơ đối soát phải dùng module mới để in lại phiếu 01.
- ![](https://i.imgur.com/KIRuxe5.gif)
- ☑: https://github.com/dhhiswork/Loi/issues/27

## [v.3.24.1128.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411281-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML4750 BANT thanh toán ngày có toa thuốc ghi nhận sai mã loại KCB (BV Ô Môn)
- 🐛: Chỉnh lỗi sai MA_LOAI_KCB khi bệnh nhân có Công khám và VTYT ![](https://i.imgur.com/cF8Ey30.png)
- ☑: https://github.com/dhhiswork/Loi/issues/50

## [v.3.24.1128.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411280-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register, Prescription không nhập được cân nặng với 4 kí tự
- 🐛: Kiểm tra cân nặng vượt quá 200 thì cảnh báo
![](https://i.imgur.com/El7nflk.png)
- ☑: https://github.com/dhhiswork/Loi/issues/35

## [v.3.24.1127.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - BỔ SUNG NGÀY CẤP - NƠI CẤP CỦA CMND TRONG FROM HIỆU CHỈNH THÔNG TIN 
![](https://i.imgur.com/pR3bRVS.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/18

## [v.3.24.1126.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411261-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411261-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411261-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - XML01 không lấy được MA_BENH_KT ![](https://i.imgur.com/YnuM5Wm.png)
- ☑: https://github.com/dhhiswork/Loi/issues/43

## [v.3.24.1126.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - XML5_4750 load thiếu thông tin thủ thuật (BV Quảng ngãi)
- 🐛: Chỉnh lỗi lấy thiếu thông tin phẫu thuật, thủ thuật ![](https://i.imgur.com/pki39Uk.png)
- ☑: https://github.com/dhhiswork/Loi/issues/41

## [v.3.24.1125.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - PK Minh Quang: Hỗ trợ trường hợp thẻ BH của quân đội, công an có mã tỉnh đăng ký thẻ và 2 ký tự đầu mã nơi đăng ký ban đầu khác với 2 ký tự đầu mã BV KCB
- ✨: Cập nhật chức năng xuất XML4750.MA_DOITUONG_KCB. theo mô tả [ma_doituong_kcb](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_doituong_kcb.md) 
- ✨: ![](https://i.imgur.com/dplvjO9.png) ![](https://i.imgur.com/fr4UZa4.png) ![](https://i.imgur.com/KmIFZSm.png) ![](https://i.imgur.com/HXrTVv4.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/14

## [v.3.24.1125.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh lỗi tính sai  MIEN_CUNG_CT đối với thẻ BHYT thứ 2 ![](https://i.imgur.com/CdWCyus.png)
- ☑: https://github.com/dhhiswork/Loi/issues/24

## [v.3.24.1125.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu Cầu - Admin thêm chức năng Xuất file XML Check in không mã hóa
- 🐛: Bổ sung chức năng xuất file checkin không mã hóa. Qui trình xuất vẫn bình thường, nhưng sẽ bổ sung thêm 1 tập tin checkin không mã hóa base64, với tên bắt đầu bằng khongmahoabase64 ![](https://i.imgur.com/JMAGjQT.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/5

## [v.3.24.1121.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411210-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411210-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411210-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Cập nhật tháng ra viện Chức năng kiểm tra tháng ra viện nội trú ![](https://i.imgur.com/Kmmm0UQ.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/32

## [v.3.24.1120.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411201-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411201-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411201-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh lỗi chức năng lọc BHYT và Không BHYT bị sai trên form xuất hồ sơ 4750
- ☑: https://github.com/dhhiswork/Loi/issues/14

## [v.3.24.1120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Chỉnh lỗi chức năng lọc BHYT và Không BHYT bị sai trên form xuất hồ sơ 4750
- ☑: https://github.com/dhhiswork/Loi/issues/14

## [v.3.24.1119.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Trường XML1.MA_BENH_YHCT không lấy được mã yhct đã chỉ định (BV Hồng Ngự)
- 🐛: ***Cập nhật chức năng đối soát hồ sơ không lưu lại được MA_BENH_YHCT trên XML01,03***
- ☑: https://github.com/dhhiswork/Loi/issues/14

## [v.3.24.1118.5]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411185-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411185-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411185-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ bảng kê XML4750 lấy theo chi phí để phân loại BHYT, Không BHYT
- 🐛: Lỗi - XML03.NGAY_TH_YL lớn hơn XML01.NGAY_Ra
- ☑: https://github.com/dhhiswork/Loi/issues/4

## [v.3.24.1118.4]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411184-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411184-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411184-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ bảng kê XML4750 lấy theo chi phí để phân loại BHYT, Không BHYT
- 🐛: Lỗi - XML03.NGAY_TH_YL lớn hơn XML01.NGAY_Ra
- ☑: https://github.com/dhhiswork/Loi/issues/4

## [v.3.24.1118.3]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411183-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411183-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411183-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ bảng kê XML4750 lấy theo chi phí để phân loại BHYT, Không BHYT
- 🐛: Lỗi - XML03.NGAY_TH_YL lớn hơn XML01.NGAY_Ra
- ☑: https://github.com/dhhiswork/Loi/issues/4

## [v.3.24.1118.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411182-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411182-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411182-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ bảng kê XML4750 lấy theo chi phí để phân loại BHYT, Không BHYT
- 🐛: Lỗi - XML03.NGAY_TH_YL lớn hơn XML01.NGAY_Ra
- ☑: https://github.com/dhhiswork/Loi/issues/4

## [v.3.24.1118.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411181-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411181-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411181-NasDHSolutions.json)</sup></sup></sub>
- 🐛: ***Lỗi - XML03.NGAY_TH_YL lớn hơn XML01.NGAY_RA***
- ✨: Thực hiện kiểm tra đối với trường hợp tự động thêm NGAY_TH_YL (gây lỗi), những trường hợp XML03.NGAY_TH_YL > XML01.NGAY_RA, sẽ lấy XML03.NGAY_TH_YL = XML03.NGAY_YL ![](https://i.imgur.com/A2mIzkD.png) ![](https://i.imgur.com/JVx4b4C.png)
- ☑: https://github.com/dhhiswork/Loi/issues/4

## [v.3.24.1118.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **Lỗi - XML3 không lấy được MA_BENH_YHCT (BV Hồng Ngự)**
- 🐛: **Chỉnh lỗi không lấy được MA_BENH_YHCT trên XML03** ![](https://i.imgur.com/EKpNRUo.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/33

## [v.3.24.1115.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411151-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411151-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411151-NasDHSolutions.json)</sup></sup></sub>
- ✨:

## [v.3.24.1115.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411150-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411150-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411150-NasDHSolutions.json)</sup></sup></sub>
- ✨:

## [v.3.24.1114.11]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F324111411-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F324111411-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F324111411-NasDHSolutions.json)</sup></sup></sub>
- ✨:

## [v.3.24.1114.10]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F324111410-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F324111410-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F324111410-NasDHSolutions.json)</sup></sup></sub>
- ✨:

## [v.3.24.1114.9]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411149-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411149-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411149-NasDHSolutions.json)</sup></sup></sub>
- ✨:

## [v.3.24.1114.8]()
- ✨:

## [v.3.24.1114.7]()
- ✨:

## [v.3.24.1114.6]()
- ✨:

## [v.3.24.1114.5]()
- ✨: s

## [v.3.24.1114.4]()
- ✨:

## [v.3.24.1114.3]()
- ✨:

## [v.3.24.1114.2]()
- 🐛: ***Lỗi - BN BHYT load qua tiêu chí Không BHYT***
- 🐛: Trường hợp hồ sơ đã ghi nhận sai phải dùng chức năng kiểm tra chi phí giữa XML4210 và XML130 mới cập nhật đúng trạng thái của hồ sơ lại.
- ![](https://i.imgur.com/K9rVM6E.png) ![](https://i.imgur.com/I9txJ9v.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/6

## [v.3.24.1114.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411141-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411141-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411141-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **💼**: **_Lỗi - XML3 không lấy được MA_BENH_YHCT (BV Hồng Ngự)_**
- 🐛: Chỉnh lỗi thiếu mã YHCT khi xuất XML4750 ![](https://i.imgur.com/QyV1wmb.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/33

## [v.3.24.1114.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411140-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411140-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: **💼**: **_Lỗi - Không hiên thị tên BYT trên mẫu 19_**
- 🐛: ***Chỉnh lỗi không ghi nhận mahh khi lưu trữ hồ sơ XML4750 trên XML02,XML03***. Trường hợp những hồ sơ chưa lưu được mahh, thì thực hiện chức năng kiểm tra hồ sơ giữa 4210 và 4750 để cập nhật lại.
- ![](https://i.imgur.com/SJoH7Ap.png) ![](https://i.imgur.com/oBRMKPJ.png)
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/38

## [v.3.24.1107.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411070-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411070-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32411070-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi khi đăng ký không nhập ngày chứng nhận lao nhưng vào hiệu chỉnh thông tin lại thấy có ghi nhận
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/699

## [v.3.24.1028.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410280-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410280-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410280-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thử cập nhật

## [v.3.24.1027.7]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410277-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410277-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410277-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Prescription Bệnh án ngoại trú theo ngày phiếu hẹn tái khám không check được lý do vào viện
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/3

## [v.3.24.1027.6]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410276-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410276-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410276-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Prescription Bệnh án ngoại trú theo ngày phiếu hẹn tái khám không check được lý do vào viện
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/3

## [v.3.24.1027.5]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410275-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410275-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410275-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Prescription Bệnh án ngoại trú theo ngày phiếu hẹn tái khám không check được lý do vào viện
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/3

## [v.3.24.1027.4]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410274-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410274-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410274-NasDHSolutions.json)</sup></sup></sub>
- ✨: Lỗi - Prescription Bệnh án ngoại trú theo ngày phiếu hẹn tái khám không check được lý do vào viện
- ☑: https://github.com/dh-his/Ghi_Nhan_Loi/issues/3

## [v.3.24.1027.3]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410273-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410273-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410273-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật

## [v.3.24.1027.2]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410272-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410272-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410272-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật

## [v.3.24.1027.1]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410271-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410271-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410271-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thử upload

## [v.3.24.1027.0]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410270-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410270-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410270-NasDHSolutions.json)</sup></sup></sub>
- ✨: executeRcloneSpawnSync

## [v.3.24.1026.8]() <sub><sup><sup>[⬇️OneDrive](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410268-OneDrive.json) [⬇️GoogleStorage](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410268-GoogleStorage.json) [⬇️NasDHSolutions](https://tolaptrinh.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410268-NasDHSolutions.json)</sup></sup></sub>
- ✨: Change url direct

## [v.3.24.1026.7]() <sub><sup><sup>[⬇️OneDrive](https://dh-hos-code.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410267-OneDrive.json) [⬇️GoogleStorage](https://dh-hos-code.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410267-GoogleStorage.json) [⬇️NasDHSolutions](https://dh-hos-code.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410267-NasDHSolutions.json)</sup></sup></sub>
- ✨: deploySections

## [v.3.24.1026.6]() [⬇️OneDrive](https://dh-hos-code.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410266-OneDrive.json) [⬇️GoogleStorage](https://dh-hos-code.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410266-GoogleStorage.json) [⬇️NasDHSolutions](https://dh-hos-code.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FHospitalAdminexe%2F32410266-NasDHSolutions.json)
- ✨: srcSections

## [v.3.24.1026.5]()
- ✨:     const outputPath = `e:/CLOUDCODE/dh-hos-code/dh-javascript-sources/gitignoreJS/hau-readme/combinedSortedFile.md`;

## [v.3.24.1026.4]()
- ✨: [Mô tả XML130 - Bổ sung QĐ 4750](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750.md)

## [v.3.24.1026.3]()
- ✨: Cập nhật deploy exe

## [v.3.24.1021.2]()
- ✨: **💼**: **_Yêu cầu - xuất XML4750 lấy trường MA_KHOA thể hiện mã đơn vị khám cuối đầu tiên_**
- ✨: Bổ sung MA_KHOA khi xuất XML4750 theo mô tả [XML130/QD4570/Table xml130.bang01 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md) ![](https://i.imgur.com/K4Xe3P5.png) ![](https://i.imgur.com/5XsjI6c.png) ![](https://i.imgur.com/0GAJdas.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/709

## [v.3.24.1021.1]()
- 🐛: **💼**: **_Lỗi - XML4750 trường ngày vào = ngày nhập viện_**
- 🐛: Chỉnh lỗi lấy sai thông tin XML01.NGAY_VAO ![](https://i.imgur.com/eO4JTOU.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/144

## [v.3.24.1021.0]()
- ✨: **💼**: **_Lỗi - XML130 vẫn lấy hs không có chi phí thanh toán bhyt (BV Trà Cú)_**
- ✨: ***Thêm option để tùy chọn loại chi phí BHYT*** (`BHYT`: Hồ sơ có `XML01.T_TONGCHI_BH >0`, `Không BHYT`: `XML01.T_TONGCHI_BH <=0`, `Tất cả`: `Lấy tất cả hồ sơ`)
- ✨: ![](https://i.imgur.com/lu4sAYY.gif)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/106

## [v.3.24.1020.1]()
- ✨: **💼**: **_Lỗi - XML130 vẫn lấy hs không có chi phí thanh toán bhyt (BV Trà Cú)_**
- ✨: ***Thêm option để tùy chọn loại chi phí BHYT trên bảng kê Hồ sơ 4750*** (`BHYT`: Hồ sơ có `XML01.T_TONGCHI_BH >0`, `Không BHYT`: `XML01.T_TONGCHI_BH <=0`, `Tất cả`: `Lấy tất cả hồ sơ`)
- ✨: ![](https://i.imgur.com/jfPrrJ5.gif)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/106

## [v.3.24.1020.0]()
- ✨: **💼**: **_💼 Admin - Cải tiến chức năng gửi dữ liệu BHXH thường xuyên bị treo_**
- ✨: Cải tiến chức năng thông báo, ghi nhận log lỗi vào file nếu gặp tình trạng treo (tệp nowait.log) ![](https://i.imgur.com/7hCxH51.png) ![](https://i.imgur.com/6hJhoVW.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/714

## [v.3.24.1017.1]()
- ✨: **💼**: **_Lỗi - CHỨC NĂNG KIỂM TRA CẬP NHẬT CHI PHÍ 4210 CẬP NHẬT THIẾU HỒ SƠ NGOẠI TRÚ_**
- ✨: Chỉnh lỗi khi Đối soát hồ sơ đối Nội trú ![](https://i.imgur.com/YHMXGYD.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/141

## [v.3.24.1017.0]()
- 🐛: **💼**: **_Lỗi - CHỨC NĂNG KIỂM TRA CẬP NHẬT CHI PHÍ 4210 CẬP NHẬT THIẾU HỒ SƠ NGOẠI TRÚ_**
- 🐛: ***Chỉnh lỗi chức năng Đối soát hồ sơ giữa 4210 và 4750 không có hồ sơ trên bảng kê 4750 trên module Admin*** ![](https://i.imgur.com/T3iIhTl.png) 
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/141#issuecomment-2418348830

## [v.3.24.1016.2]()
- 🐛: **💼**: **_Yêu cầu - Điều chỉnh ghi nhận số hộ chiếu (BV Phụ Sản)_**
- 🐛: ***Chỉnh lỗi bắt sai trường hợp Hộ chiếu 8 ký tự*** ![](https://i.imgur.com/uiR46Fx.gif)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/693

## [v.3.24.1016.1]()
- 🐛: **💼**: **_Lỗi - CHỨC NĂNG KIỂM TRA CẬP NHẬT CHI PHÍ 4210 CẬP NHẬT THIẾU HỒ SƠ NGOẠI TRÚ_**
- 🐛: Chỉnh lỗi khi thực hiện thao tác Đối soát hồ sơ ![](https://i.imgur.com/OpDeZn9.png) ![](https://i.imgur.com/TbFcgdH.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/141

## [v.3.24.1016.0]()
- 🐛: **💼**: **_Yêu cầu - Hỗ trợ xuất dữ liệu XML4750 và Mẫu 79/80 đối với bệnh nhân điều trị nội trú ban ngày ma_loai_kcb = 04 (BV YHCT)_**
- 🐛: ***Chỉnh lỗi thiếu XML08 khi xuất ma_loai_kcb=04*** ![](https://i.imgur.com/4WLomgU.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/701

## [v.3.24.1015.3]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ xuất dữ liệu XML4750 và Mẫu 79/80 đối với bệnh nhân điều trị nội trú ban ngày ma_loai_kcb = 04 (BV YHCT)_**
- ✨: ***Hỗ trợ `ma_loai_kcb` theo mô tả*** ![](https://i.imgur.com/wMyG7C0.png)
- ✨: Mô tả [ma_loai_kcb](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/ma_loai_kcb.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/701

## [v.3.24.1015.2]()
- ✨: Thực hiện [Mô tả Người nuôi dưỡng cho thông tin con](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20Ng%C6%B0%E1%BB%9Di%20nu%C3%B4i%20d%C6%B0%E1%BB%A1ng%20cho%20th%C3%B4ng%20tin%20con.md).
- 🐛: Xuất XML09 theo mô tả trên ![](https://i.imgur.com/BFEmLM2.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/697

## [v.3.24.1015.1]()
- ✨: **💼**: **_Yêu cầu - Cập nhật tháng quyết toán (BV Thốt Nốt)_**
- ✨: ***Chỉnh lỗi không cập nhật được các hồ sơ bị thiếu (Có trên 4210 mà không có trong 4750)*** ![](https://i.imgur.com/qwyaAGG.gif)
- ✨: Tính những hồ sơ hợp lệ không so sánh tiền `t_bncct`, Cập nhật lại mô tả [kiem-tra-4210-130.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md)
- ✨: Cập nhật lại ngày 02/10/2024 ![](https://i.imgur.com/cJAb0vQ.png) ![](https://i.imgur.com/FrJDosQ.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/683

## [v.3.24.1015.0]()
- ✨: **💼**: **_Yêu cầu - XỬ LÝ CÁC HỒ SƠ SAI \"NGOAI_TRU_XUAT_VIEN\"_**
- ✨: ***Chỉnh lỗi không cập nhật được hồ sơ BANT sai (không khớp giữa 4210 và 4750)*** ![](https://i.imgur.com/DDvhL01.png) ![](https://i.imgur.com/zDXkLFq.png) ![](https://i.imgur.com/Yi8Bty7.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/704

## [v.3.24.1012.1]()
- ✨: **💼**: **_Yêu cầu - Bổ sung và điều chỉnh chức năng Kiểm tra chi phí so với XML130_**
- ✨: ***Xử lý ghi nhận số lượng hồ sơ xảy ra lỗi trong quá trình cập nhật, tránh tình trạng phải thực hiện lại những hồ sơ đã cập nhật thành công.***
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/698

## [v.3.24.1012.0]()
- ✨: **💼**: **_Yêu cầu - Bổ sung và điều chỉnh chức năng Kiểm tra chi phí so với XML130_**
- ✨: ***Thêm chức năng đối soát hồ sơ 130 so với 4210***. Chức năng này chỉ load 4210 bảng 1 để giảm thời gian lấy dữ liệu ![](https://i.imgur.com/9ooHscL.png)
- ✨: Bổ sung chi tiết mô tả chức năng tại: [Mo-ta-he-thong/XML130/QD4570/kiem-tra-4210-130.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/698

## [v.3.24.1011.0]()
- ✨: **💼**: **_Yêu cầu - Bổ sung và điều chỉnh chức năng Kiểm tra chi phí so với XML130_**
- ✨: ***Thay đổi Tiêu đề các chức năng Kiểm tra hồ sơ XML130*** ![](https://i.imgur.com/Z3XkRxv.png) ![](https://i.imgur.com/11FGvDP.png)
- ✨: Bổ sung chi tiết mô tả chức năng tại: [Mo-ta-he-thong/XML130/QD4570/kiem-tra-4210-130.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/kiem-tra-4210-130.md) ![](https://i.imgur.com/KlhYT6o.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/698

## [v.3.24.1010.3]()
- 🐛: 🐛: Hiệu chỉnh thông tin - Trường hợp bệnh nhân khám lao có giấy hẹn lãnh thuốc : khi chọn psdangky.trangthaichuyentuyen = 6 (giấy hẹn lãnh thuốc người bệnh lao) thì hỗ trợ check chọn mặc định [Bệnh nhân khám lao] = true đồng thời không bắt buộc phải nhập mã bệnh viện nơi giới thiệu
![](https://i.imgur.com/yLgttnO.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/173

## [v.3.24.1010.2]()
- 🐛: **💼**: **_Lỗi - GHI NHẬN SAI THÁNG QUYẾT TOÁN KHI IN BẢNG KÊ BỆNH NHÂN THÁNG CŨ_**
- 🐛: Chỉnh lỗi liên quan tới xuất XML4750 trên báo cáo Admin, Reports ![](https://i.imgur.com/1DKpyWX.png) ![](https://i.imgur.com/bn684Rf.png)![](https://i.imgur.com/ryo2V1I.png)![](https://i.imgur.com/NUJNtfn.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprinter/issues/172

## [v.3.24.1010.1]()
- 🐛: **💼**: **_Lỗi - BA TRẢ VỀ ĐIỀU TRỊ KẾT THÚC TẠI THÁNG MỚI GHI NHẬN SAI THÔNG TIN TRÊN 4750_**
- 🐛: Kiểm soát hồ sơ XML trường hợp trả về điều trị, cho xuất viện, thay đổi tháng ra viện ![](https://i.imgur.com/gGSup0k.png) ![](https://i.imgur.com/pqBY5NR.png) ![](https://i.imgur.com/4tT8wcp.png)
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/276

## [v.3.24.1010.0]()
- 🐛: **💼**: **_Lỗi - BA TRẢ VỀ ĐIỀU TRỊ KẾT THÚC TẠI THÁNG MỚI GHI NHẬN SAI THÔNG TIN TRÊN 4750_**
- 🐛: Kiểm soát hồ sơ XML trường hợp trả về điều trị, cho xuất viện, thay đổi tháng ra viện ![](https://i.imgur.com/gGSup0k.png) ![](https://i.imgur.com/pqBY5NR.png) ![](https://i.imgur.com/4tT8wcp.png)
- ☑: https://github.com/dh-hos/dhg.hosptaltreatment/issues/276

## [v.3.24.1009.2]()
- 🐛: **💼**: **_Lỗi - BANT ĐỢT KẾT THÚC KHÔNG CÓ HỒ SƠ KHI XUẤT 4750 _**
- 🐛: ***Chỉnh lỗi lấy thiếu hồ sơ trên so với báo cáo QĐ130*** ![](https://i.imgur.com/Hwdlwxq.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/349

## [v.3.24.1009.1]()
- ✨: **💼**: **_💼 Admin - Thực hiện - Mô tả ICD10 theo QĐ 4469 - BYT -⏳Dự kiến :  2024-10-09_**
- ✨: ***Thêm chức năng chỉnh ICD loại trừ theo QDD4469 BYT*** ![](https://i.imgur.com/YecaNVk.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/676

## [v.3.24.1009.0]()
- ✨: **💼**: **_Mô tả và thực hiện hỗ trợ gởi bệnh nhân BANT thanh toán ngày XML1.ma_loai_kcb_**
- ✨: Thực hiện theo mô tả tham số ***`ma_loai_kcb.ba_ngoai_ngay`*** ![](https://i.imgur.com/FuxGUHO.png) ![](https://i.imgur.com/24t6x0q.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/84

## [v.3.24.1008.0]()
- 🐛: **💼**: **_Lỗi - Admin, Report XM3 4750 không lấy được mã DỊCH VỤ khi cho Vật tư kèm theo**
- 🐛: ***Chỉnh lỗi: XML03.MA_DICH_VU, XML03.TEN_DICH_VU thiếu đối với những VTYT đánh theo CLS,DV*** ![](https://i.imgur.com/SkH5ZCH.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/103

## [v.3.24.1004.4]()
- 🐛: **💼**: **_Lỗi - Report XML130 bảng 2 double số lượng thuốc_**
- 🐛: Chỉnh lỗi XML4750.bang2,3 bị tăng số lượng thuốc. ![](https://i.imgur.com/QgoL17P.png)
- ✨: ***Bổ sung chức năng xóa Hồ sơ XML4750 thừa (không nằm trong danh sách của 4210, chỉ áp dụng khi chọn Combo `Tất cả`, và không tìm theo Mã bệnh nhân, và chọn tất cả đối tượng )***
- ✨: ***Bổ sung cảnh báo khi có xóa hồ sơ thừa*** ![](https://i.imgur.com/Ba106vn.png)
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/135

## [v.3.24.1004.3]()
- 🐛: **💼**: **_Lỗi - Report XML130 bảng 2 double số lượng thuốc_**
- 🐛: Chỉnh lỗi XML4750.bang3 bị tăng số lượng CLS và VTYT. ![](https://i.imgur.com/X06MDoL.png)
- Lưu ý: nếu cập nhật bản mới vẫn còn, thì vào chức năng ***`Kiểm tra chi chí lại`***
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/135

## [v.3.24.1004.2]()
- 🐛: **💼**: **_Lỗi - Report XML130 bảng 2 double số lượng thuốc_**
- 🐛: Chỉnh lỗi XML4750.bang2 bị tăng số lượng thuốc. ![](https://i.imgur.com/QgoL17P.png)
- Lưu ý: nếu cập nhật bản mới vẫn còn, thì vào chức năng ***`Kiểm tra chi chí lại`***
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/135

## [v.3.24.1004.1]()
- 🐛: **💼**: **_Lỗi - Bệnh nội trú không có nhập thông tin con vẫn có XML9 4750 (bv Ô môn)_**
- 🐛: Thêm điều kiện lấy chính xác thông tin con, dữ liệu giấy chứng sinh XML09 ![](https://i.imgur.com/unyCqh6.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/102

## [v.3.24.1004.0]()
- ✨: **💼**: **_Lỗi - BANT theo ngày khi kết thúc bệnh án thì tạo thêm XML130 có mã bệnh án làm tăng số lượng XML Reports (trùng dữ liệu XML)_**
- ✨: ***Bổ sung chức năng xóa hồ sơ thừa so với danh sách hồ sơ 4210 trên chức năng kiểm tra chi phí***
- ![](https://i.imgur.com/diz3Crb.png) ![](https://i.imgur.com/Jvc3xOV.png) ![](https://i.imgur.com/yBv8fyT.png) ![](https://i.imgur.com/dV92tXP.png) ![](https://i.imgur.com/NM5DcTh.png)
- ☑: https://github.com/dh-hos/dhg.hospitalprescription/issues/341

## [v.3.24.1003.0]()
- 🐛: **💼**: **_Lỗi - XML130 không cấn trừ được thuốc trả_**
- 🐛: Chỉnh lỗi cấn trừ sai thuốc trả trên XML03 ![](https://i.imgur.com/YQG3XVy.png)
- ***Lưu ý, phải thực hiện công cụ sai chi phí lại trên Reports thì XML4750 mới tính lại đúng.***
- ☑: https://github.com/dh-hos/dhg.hospitalreports/issues/132
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/101

## [v.3.24.1002.0]()
- 🐛: **💼**: **_Lỗi - CLS thuộc loại thủ thuật vẫn load vào xml4 4750(bv Ung Bướu)_**
- 🐛: Loại bỏ những CLS thuộc kho TT, PT ra ngoài danh sách XML04 ![](https://i.imgur.com/yrSEyJW.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/100

## [v.3.24.0930.1]()
- ✨: **💼**: **_Yêu cầu - Bổ sung nội dung diễn biến vào XML5.dien_bien_ls đối với xml4750 (BV Châu Thành Đồng Tháp) _**
- ✨: Thay đổi DIEN_BIEN_LS theo mô tả ![](https://i.imgur.com/e1MAHv7.png)
- ![](https://i.imgur.com/J4qyYT1.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/658

## [v.3.24.0930.0]()
- 🐛: **💼**: **_Lỗi - XML4 4750 không lấy được MA_BS_DOC_KQ cls thủ thuật (BV Ung Bướu)_**
- 🐛: Chỉnh lỗi không lấy được MA_BS_DOC_KQ đối với các dịch vụ có thực hiện PT, TT ![](https://i.imgur.com/aVRnMUl.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/99

## [v.3.24.0921.1]()
- 🐛: **💼**: **_Admin thống kê XML bệnh nhân tháng cũ khi chọn ngày thống kê có ngày của tháng cũ (ngày cuối tháng cũ trùng ngày đầu tháng mới)_**
- 🐛: Lấy danh sách hồ theo theo THANG_QT, NAM_QT trên Form quản lý hồ sơ 4750 ![](https://i.imgur.com/hN7DGwT.png)
- 🐛: Chỉnh lỗi không tạo được ngày giờ kết thúc của tháng cũ, và ngày giờ bắt đầu của tháng mới ![](https://i.imgur.com/ulTI8Ok.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/133

## [v.3.24.0921.0]()
- ✨: **💼**: **_Hỗ trợ khách hàng - Yêu cầu có chức năng chỉ xuất XML hồ sơ_**
- ✨: Bổ sung chức năng chỉ xuất XML4750 (không xuất XML check in), sử dụng khi đã sử dụng Services để gửi checkin 
- ![](https://i.imgur.com/58udEc1.png) ![](https://i.imgur.com/HZumWEN.png) ![](https://i.imgur.com/sczh8gL.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/101

## [v.3.24.0919.1]()
- ✨: **💼**: **_Yêu cầu hỗ trợ trường hợp 1 bệnh nhân có dữ liệu XML trong 2 tháng gây lệch số hồ sơ Admin_**
- ✨:***Chỉnh lỗi trùng hồ sơ khi lấy dữ liệu trên Form xuất 4750 (chức năng kiểm tra thiếu hồ sơ nội trú)*** ![](https://i.imgur.com/Ip8ejcB.gif)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/131

## [v.3.24.0919.0]()
- ✨: **💼**: **_Yêu cầu hỗ trợ trường hợp 1 bệnh nhân có dữ liệu XML trong 2 tháng gây lệch số hồ sơ Admin_**
- ✨:***Chỉnh lỗi trùng hồ sơ khi lấy dữ liệu trên Form xuất 4750 (chức năng kiểm tra thiếu hồ sơ nội trú)*** ![](https://i.imgur.com/Aeg0Cku.gif)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/131

## [v.3.24.0918.2]()
- 🐛: **💼**: **_CHỨC NĂNG: KIỂM TRA CHI PHÍ GIỮA 4210 VAD QĐ 130 LỖI_**
- 🐛:![](https://i.imgur.com/BK7ZoSw.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/132

## [v.3.24.0918.1]()
- ✨: **💼**: **_Yêu cầu hỗ trợ trường hợp 1 bệnh nhân có dữ liệu XML trong 2 tháng gây lệch số hồ sơ Admin_**
- ✨: ***Xử lý trùng ma_lk trong current.psxml*** _Thực hiện loại bỏ các hồ sơ bị trùng, **Đồng thời** cập nhật lại giá trị ma_lk, ngay_ttoan, thang_qt, nam_qt trường hợp trùng (các giá trị này được lấy chi tiết từ psdangky và bnnoitru dựa vào loaihosokcb)_ 
- ✨: Việc kiểm tra trùng này trong chức năng ***[Lấy dữ liệu]*** trên form ![](https://i.imgur.com/vXVq6SD.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/131

## [v.3.24.0918.0]()
- 🐛: **💼**: **_Hỗ trợ khách hàng - Không cập nhật được XML4750_**
- 🐛: Chỉnh năng lưu lại XML4750 mới, không xóa được thông tin các XML cũ trước đó.
- ![](https://i.imgur.com/80JsJBI.png) ![](https://i.imgur.com/RH0z4TX.png) ![](https://i.imgur.com/0Hfyv5R.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/100

## [v.3.24.0916.0]()
- ✨: **💼**: **_Yêu cầu - Thực hiện gửi bảng Check in tự động._**
- ✨: ***Chức năng cấu hình gửi tự động theo loại checkin hoặc hồ sơ*** ![](https://i.imgur.com/cAuOKkF.png)
- ✨: ***Bỏ các chức năng gửi hồ sơ theo 4210, thay bằng chức năng gửi CheckIn và Hồ sơ 4750***![](https://i.imgur.com/if3yoev.png)
- ✨: ***Video kiểm thử việc gửi dữ liệu lên cổng đào tạo*** [Video](https://www.youtube.com/watch?v=KBXGYXtGaG0)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/587

## [v.3.24.0914.0]()
- 🐛: **💼**: **_XML 4750 Bệnh nhân lao (BANT ngày) lấy sai mã đối tượng (BV Quảng ngãi)_**
- 🐛: Thực hiện: Mo-ta-he-thong/XML130/QD4570/ma_doituong_kcb.md ![](https://i.imgur.com/YyOLxCN.png)
- 🐛: **XML01.MA_DOITUONG_KCB** ![](https://i.imgur.com/MNeWvLS.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/127

## [v.3.24.0913.0]()
- ✨: **💼**: **_Thực hiện lưu lại XML4750 khi thực hiện thay đổi tháng ra viện ⏳Dự kiến : 2024-09-11_**
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/634

## [v.3.24.0912.2]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ admin loại bỏ hồ sơ trùng_**
- ✨: Thêm chức năng kiểm tra trùng lặp khi bắt đầu lấy dữ liệu. Nếu có trùng MA_LK sẽ hỏi có xử lý xóa trùng hay không?
- ✨: **Xử lý xóa trùng lặp theo nguyên tắt sau: ưu tiên giữ lại dòng có trường daguibhxh lớn hơn, rồi đến ngay_ttoan lớn hơn**
- ![](https://i.imgur.com/FkeiMDa.png)![](https://i.imgur.com/AIGNQJC.png)![](https://i.imgur.com/po3VM8B.png)![](https://i.imgur.com/cFxyZ0A.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/644

## [v.3.24.0912.1]()
- ✨: Thực hiện Mo-ta-he-thong/XML130/QD4570/ma_loai_kcb.md ![](https://i.imgur.com/tqOYdLS.png)
- ✨: **XML01.MA_LOAI_KCB** = 07 khi psdangky.trangthaichuyentuyen IN (5,6)
- ✨: Thực hiện Mo-ta-he-thong/XML130/QD4570/ma_doituong_kcb.md ![](https://i.imgur.com/1Rzz1jh.png)
- ✨: **XML01.MA_DOITUONG_KCB**
- ✨: ![](https://i.imgur.com/eVvUwns.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/127
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/130

## [v.3.24.0912.0]()
- ✨: **💼**: **_💼 Admin - Thực hiện xóa hồ sơ XML4750 khi thực hiện trả về điều trị BA Nội trú⏳Dự kiến : 2024-09-12_**
- ✨: Xóa hồ sơ XML4750 khi trả về điều trị BA Nội trú ![](https://i.imgur.com/bzNTtj7.png)![](https://i.imgur.com/X1BO3hk.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/645

## [v.3.24.0911.6]()
- 🐛: Lỗi - XML13 thông tin TEN_THUOC bị trùng tên thuốc (1 thuốc bị lập lại nhiều lần) ![](https://i.imgur.com/oj9W0ZL.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/95

## [v.3.24.0911.5]()
- 🐛: **💼**: **_Bệnh nhân nội trú có thanh toán chi phí ngoại trú XML4750 admin không load được hs ngoại trú_**
- 🐛:Fix lỗi load thiếu hồ sơ ngoại trú (khi có bệnh án nội trú ) ![](https://i.imgur.com/ILGskmX.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/126

## [v.3.24.0911.4]()
- ✨: **💼**: **_Lỗi - XML9 cột NGAY_SINH_NND nếu để năm sinh +0000 khi bệnh nhân chỉ có năm sinh gởi cổng báo lỗi_**
- ✨: **XML09.NGAYSINH_NND** xử lý nếu **0000**, thì thay đổi thành **0101** ![](https://i.imgur.com/hdxiWLE.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/96

## [v.3.24.0911.3]()
- 🐛: **💼**: **_Lỗi - VTYT lấy sai DON_GIA_BV trên XML03 Trường hợp sử dụng chức năng (option) DON_GIA_BV là DON_GIA_BH_**
- 🐛: Xử lý DON_GIA_BV theo cấu hình trên Admin ![](https://i.imgur.com/wca7ckz.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/94

## [v.3.24.0911.2]()
- ✨: XML03.GOI_VTYT theo mô tả ![](https://i.imgur.com/BuCQJie.png)

## [v.3.24.0911.1]()

- 🐛: **💼**: **_Yêu cầu - Admin và Report thống nhất cách lấy XML để đơn vị đối chiếu số lượng hồ sơ_**
- 🐛: Thống nhất lấy THANG_QT, NAM_QT giống 4210 (nội trú, bệnh án ngoại trú theo đợt lấy theo thangrv, namrv trong bnnoitru)
- 🐛: Chức năng kiểm tra hồ sơ sai giữa 4210 và 4750 theo THANG_QT và NAM_QT. ![](https://i.imgur.com/5FrT7sv.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/627

## [v.3.24.0911.0]()
- ✨: Thêm chức năng kiểm tra sai chi chi phí đối với tất cả hồ sơ 4210 theo danh sách đã lấy lên ![](https://i.imgur.com/0Catr61.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/642

## [v.3.24.0909.0]()
- ✨: Đổi màu tab XML đang chọn ![](https://i.imgur.com/xI6Iny8.png)
- ✨: **💼**: **_💼 DLL - Thực hiện không lưu hồ sơ XML130 khi chi phí bằng 0 ⏳Dự kiến :  2024-09-13_**
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/124

## [v.3.24.0904.2]()
- 🐛: **💼**: **_Yêu cầu - Cập nhật mô tả cột pp_dieutri của XML13 theo cấu hình trên Admin_**
- 🐛: XML07.PP_DIEU_TRI lấy theo XML01 ![](https://i.imgur.com/iPQdv5s.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/279

## [v.3.24.0904.1]()
- 🐛: **💼**: **_Yêu cầu - Cập nhật mô tả cột pp_dieutri của XML13 theo cấu hình trên Admin_**
- 🐛: XML01.PP_DIEU_TRI, PP_DIEUTRI lấy theo XML01 ![](https://i.imgur.com/rlz2Pa0.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/279

## [v.3.24.0904.0]()
- 🐛: **💼**: **_Hỗ trợ khách hàng - XML03 sai TY_LE_DV_**
- 🐛: XML03.TY_LE_DV, TY_LE_BH bị sai khi có pshdxn_giabhyt > 0 ![](https://i.imgur.com/hL1Ikrq.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/88

## [v.3.24.0903.0]()
- 🐛: **💼**: **_XML13: TOMTAT_KQ không load dữ liệu_**
- 🐛:XML13.TOMTAT_KQ không lấy được dữ liệu ![](https://i.imgur.com/tDtuPN9.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/120

## [v.3.24.0830.4]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ XML1 mã loại KCB = 02_**
- ✨: Thêm cấu hình để lựa chọn NGAY_RA theo QĐ4750 hoặc theo ngày in phiếu ![](https://i.imgur.com/8WzOVwC.png)![](https://i.imgur.com/kmTDmJp.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/277

## [v.3.24.0830.3]()
- ✨: **💼**: **_Yêu cầu - Module Reports bổ sung form xuất XML130 (theo Quyết định 4750) và Mẫu C79 (được lấy từ dữ liệu XML4750)._**
- ✨: Bổ sung chức năng kiểm tra thiếu hồ sơ, sai chi phí XML4750 và XML4210
- ✨: Xem XML4750 giống phân hệ Reports
- ![](https://i.imgur.com/5bkiE5w.png)![](https://i.imgur.com/eS7uh4L.png) ![](https://www.youtube.com/watch?v=UREWiotZZZw)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0830.2]()
- ✨: **💼**: **_Yêu cầu - Module Reports bổ sung form xuất XML130 (theo Quyết định 4750) và Mẫu C79 (được lấy từ dữ liệu XML4750)._**
- ✨: Bổ sung chức năng kiểm tra thiếu hồ sơ, sai chi phí XML4750 và XML4210
- ✨: Xem XML4750 giống phân hệ Reports
- ![](https://i.imgur.com/5bkiE5w.png)![](https://i.imgur.com/eS7uh4L.png) ![](https://www.youtube.com/watch?v=UREWiotZZZw)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0830.1]()
- ✨: **💼**: **_Yêu cầu - Module Reports bổ sung form xuất XML130 (theo Quyết định 4750) và Mẫu C79 (được lấy từ dữ liệu XML4750)._**
- ✨: Bổ sung chức năng kiểm tra thiếu hồ sơ, sai chi phí XML4750 và XML4210
- ✨: Xem XML4750 giống phân hệ Reports
- ![](https://i.imgur.com/5bkiE5w.png)![](https://i.imgur.com/eS7uh4L.png) ![](https://www.youtube.com/watch?v=UREWiotZZZw)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0830.0]()
- ✨: **💼**: **_Yêu cầu - Module Reports bổ sung form xuất XML130 (theo Quyết định 4750) và Mẫu C79 (được lấy từ dữ liệu XML4750)._**
- ✨: Bổ sung chức năng kiểm tra thiếu hồ sơ, sai chi phí XML4750 và XML4210
- ✨: Xem XML4750 giống phân hệ Reports
- ![](https://i.imgur.com/5bkiE5w.png)![](https://i.imgur.com/eS7uh4L.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0829.4]()
- ✨: **💼**: **_Yêu cầu - Hỗ trợ trường hợp lỗi báo từ cổng BHXH Ngày Thực hiện y lệnh không hợp lệ_**
- Thêm chức năng cấu hình ![](https://i.imgur.com/98ifU0F.png) ![](https://i.imgur.com/o3teEcA.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/275

## [v.3.24.0829.3]()
- 🐛: **💼**: **_Module admin không hoạt động được khi thực hiện gửi xml 4750_**
- 🐛: Bỏ thông báo lỗi khi gửi nhiều hồ sơ
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/116

## [v.3.24.0829.2]()
- ✨: **💼**: **_Yêu cầu - Module Reports bổ sung form xuất XML130 (theo Quyết định 4750) và Mẫu C79 (được lấy từ dữ liệu XML4750)._**
- ✨: Bổ sung chức năng kiểm tra thiếu hồ sơ so với C79-HD![](https://i.imgur.com/GBIaQMZ.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0829.1]()
- ✨: **💼**: **_Yêu cầu - Module Reports bổ sung form xuất XML130 (theo Quyết định 4750) và Mẫu C79 (được lấy từ dữ liệu XML4750)._**
- ✨: Bổ sung chức năng kiểm tra thiếu hồ sơ so với C79-HD![](https://i.imgur.com/GBIaQMZ.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/577

## [v.3.24.0829.0]()
- 🐛: **💼**: **_Lỗi - XML2 LẤY SỐ LƯỢNG CẤN TRỪ THUỐC TRẢ SAI THEO MÃ THẺ_**
- 🐛: XML02,03 cấn trừ thuốc sai số lượng theo mức hưởng ![](https://i.imgur.com/Sa7ypak.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/92

## [v.3.24.0827.4]()
- ✨: **💼**: **_Hỗ trợ khách hàng - Chức năng chọn nhiều mã liên kết từ Cổng GĐBHYT trả về_**
- ✨: Thêm chức năng cho phép load danh sách bệnh nhân từ tập tin Excel (từ cổng GĐ trả về). Điều kiện là trong tệp Excel phải có cột `ma_lk` hoặc `Mã liên kết` hoặc `malk`
- ![](https://i.imgur.com/zLL6uMI.png) ![](https://i.imgur.com/iKyBWo9.png) ![](https://i.imgur.com/oicGBLN.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/81

## [v.3.24.0827.3]()
- ✨: **💼**: **_Hỗ trợ khách hàng - Chức năng chọn nhiều mã liên kết từ Cổng GĐBHYT trả về_**
- ✨: Thêm chức năng cho phép load danh sách bệnh nhân từ tập tin Excel (từ cổng GĐ trả về). Điều kiện là trong tệp Excel phải có cột `ma_lk` hoặc `Mã liên kết` hoặc `malk`
- ![](https://i.imgur.com/zLL6uMI.png) ![](https://i.imgur.com/iKyBWo9.png) ![](https://i.imgur.com/oicGBLN.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/81

## [v.3.24.0827.2]()
- 🐛: **💼**: **_Hỗ trợ - Lỗi XML4750 - Lệch tiền thuốc giữa XML01 và XML02_**
- 🐛: **XML01.T_THUOC** lệch với SUM(**XML02.THANH_TIEN_BV**) ![](https://i.imgur.com/0gNSfZl.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/80

## [v.3.24.0827.1]()
- ✨: **💼**: **_Yêu cầu - BỔ SUNG OPTION ĐƠN VỊ TUỲ CHỌN GIỜ PHÚT MẶC ĐỊNH THEO MÔ TẢ CHO XML1.NGAY_RA_**
- ✨: Thực hiện XML01.NGAY_RA theo mô tả [xml130.bang01](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md) ![](https://i.imgur.com/N78HDJM.png)
- ![](https://i.imgur.com/ou10K57.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/618
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/620

## [v.3.24.0827.0]()
- 🐛: **💼**: **_Lỗi - Admin XML3 không lấy được người thực hiện Siêu âm_**
- 🐛:Không xử trí trường hợp XML03.NGAY_YL lớn hơn XML01.NGAY_RA ![](https://i.imgur.com/S3Cf2CZ.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/91

## [v.3.24.0826.0]()
- ✨: **💼**: **_Yêu cầu - Bổ sung thêm chức năng lưu Loại bênh nhân 4750_**
- ✨:XML06.MA_LOAI_BN lấy theo loaibenhnhan4750 trong fhi_dieutriarv nếu khác rỗng, ngược lại lấy theo cách hiện tại
- ![](https://i.imgur.com/AspaKbC.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/595

## [v.3.24.0823.1]()
- ✨: **💼**: **_Yêu cầu - BỆNH NHÂN ĐIỀU TRỊ OPC CHƯA LẤY ĐÚNG XML1.MA_DOITUONG_KCB_**
- ✨: Thực hiện XML01.MA_DOITUONG_KCB: theo mô tả [Table xml130.bang01](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md) ![](https://i.imgur.com/TK2eONV.png) 
- ![](https://i.imgur.com/TinUOhF.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/266

## [v.3.24.0823.0]()
- ✨: **Thực hiện**: **_Yêu cầu - Bổ sung tham số cho phép người dùng tự cập nhật nội dung XML1.pp_dieu_tri đối với bệnh nhân khám ngoại trú/toa xuất viện_**
- ✨: Hỗ trợ cấu trúc thêm option chọn XML01.PP_DIEU_TRI đối với Ngoại trú, Toa xuất viện ![](https://i.imgur.com/YKtd4K4.png) ![](https://i.imgur.com/NjTbBOi.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/621

## [v.3.24.0822.2]()
- ✨: **Thực hiện**: **_Yêu cầu - ĐIỀU CHỈNH CÁCH LẤY XML13.TEN_DV_**
- ✨: XML13.TEN_DICH_VU: Xử lý loại bỏ trùng ![](https://i.imgur.com/ZzKJTPO.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/267

## [v.3.24.0822.1]()
- ✨: **Thực hiện**: **_Yêu cầu - Bổ sung tham số cho phép người dùng tự cập nhật nội dung XML1.pp_dieu_tri đối với bệnh nhân khám ngoại trú/toa xuất viện_**
- ✨: Hỗ trợ cấu trúc thêm option chọn XML01.PP_DIEU_TRI đối với Ngoại trú, Toa xuất viện
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/621

## [v.3.24.0822.0]()
- 🐛: **Chỉnh lỗi**: **_XML3 lấy sai NGAY_TH_YL không đúng với mô tả_**
- 🐛: XML03.NGAY_TH_YL: Lấy sai không theo mô tả ![](https://i.imgur.com/UTn9D9A.png)
- ![](https://i.imgur.com/PzBVwa3.png) ![](https://i.imgur.com/sDIGlrU.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/617

## [v.3.24.0821.6]()
- 🐛: **Chỉnh lỗi**: **_XML3 lấy sai NGAY_TH_YL không đúng với mô tả_**
- 🐛: XML03.NGAY_TH_YL: Lấy sai không theo mô tả ![](https://i.imgur.com/UTn9D9A.png)
- ![](https://i.imgur.com/PzBVwa3.png) ![](https://i.imgur.com/sDIGlrU.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/617

## [v.3.24.0821.2]()
- 🐛: **Chỉnh lỗi**: **_XML3 lấy sai NGAY_TH_YL không đúng với mô tả_**
- 🐛: XML03.NGAY_TH_YL: Lấy sai không theo mô tả ![](https://i.imgur.com/UTn9D9A.png)
- ![](https://i.imgur.com/PzBVwa3.png) ![](https://i.imgur.com/sDIGlrU.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/617

## [v.3.24.0821.1]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - XUẤT XML 4750 THIẾU T_BNTT CỦA VTYT_**
- ✨: Đối với VTYT (không thuộc stent): TYLE_TT_DV=100, TYLE_TT_BH =100
- XML03.DON_GIA_BH = nếu pshdxn.giabhyt > 0 lấy pshdxn.giabhyt ngược lại pshdxn.dongia
- XML03.DON_GIA_BV = pshdxn.dongia, 
- Trường hợp sử dụng chức năng (option) DON_GIA_BV là DON_GIA_BH (XML03.DON_GIA_BV = XML03.DON_GIA_BH)
- ✨: Đối với THUỐC (không thuộc stent): TYLE_TT_DV=100, TYLE_TT_BH =100
- XML02.DON_GIA = nếu pshdxn.giabhyt > 0 lấy pshdxn.giabhyt ngược lại pshdxn.dongia, 
- ![](https://i.imgur.com/Rc8shLM.png) ![](https://i.imgur.com/wVMqN63.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/90

## [v.3.24.0821.0]()
- 🐛: **Chỉnh lỗi**: **_Yêu cầu hỗ trợ thay đổi cách ghi nhận dữ liệu bệnh nhân nhận thuốc lao theo hẹn khi đăng ký KCB và điều kiện lấy mã đối tượng KCB 7.1 (Lĩnh thuốc không khám bệnh)_**
- 🐛: XML01.MA_DOITUONG_KCB lấy sai điều kiện 7.1 ![](https://i.imgur.com/hHMPD3g.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/105

## [v.3.24.0819.1]()
- 🐛: **Chỉnh lỗi**: **_XML3 MA_BAC_SI lấy thông tin sai mô tả (đang lấy bác sĩ chỉ định + bác sĩ trả kết quả)_**
- 🐛: XML03.MA_BAC_SI: sai khi các dịch vụ có thực hiện PT,TT ![](https://i.imgur.com/yUFHB8P.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/609

## [v.3.24.0819.0]()
- 🐛: **Chỉnh lỗi**: **_Lỗi XML3 không lấy được NGAY_TH_YL khi mã nhóm CLS CĐHA = 18 (thủ thuật)_**
- 🐛: XML03.NGAY_TH_YL: lấy sai khi nhóm 8,18 ![](https://i.imgur.com/eRP7uXy.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/607

## [v.3.24.0816.1]()
- 🐛: **Chỉnh lỗi**: **_LỖI KHI GỬI XML4750 LÊN CỔNG VÀ XUẤT XML4750_** ![](https://i.imgur.com/EnsOczn.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/110

## [v.3.24.0816.0]()
- 🐛: **Chỉnh lỗi**: **_LỖI KHI GỬI XML4750 LÊN CỔNG VÀ XUẤT XML4750_** ![](https://i.imgur.com/EnsOczn.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/110

## [v.3.24.0814.2]()
- ✨: **Thực hiện**: **_💼 Thực hiện Xuất XML4750 theo Mô tả XML130 - Bổ sung QĐ 4750 ⏳Dự kiến :  2024-08-19_**
- ✨: **XML01.MA_DOITUONG_KCB** theo mô tả
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN/issues/109

## [v.3.24.0814.1]()
- ✨: **Thực hiện**: **_Yêu cầu - BỔ SUNG MÔ TẢ XML3.NGAY_YL_**
- ✨: Xử lý lại **XML03.NGAY_YL** đối với PT,TT (lấy theo thông tin chỉ định ngaykcb, nguyên nhân là theo mô tả cũ không còn phù hợp với 4750 **Vinh - Mo ta cot [dien_bien] [hoi_chan] va [phau_thuat] XML5 - 20220602.3.pdf**)
- ![](https://i.imgur.com/eYE022S.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/599

## [v.3.24.0814.0]()
- ✨: **Thực hiện**: **_Kiểm tra XML4.ma_bs_doc_kq với mô tả_**
- ✨: XML03.MA_BAC_SI theo mô tả [xml130.bang3](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang03%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md):  ![](https://i.imgur.com/JG02sol.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/92

## [v.3.24.0812.0]()
- ✨: **Thực hiện**: **_Kiểm tra XML4.ma_bs_doc_kq với mô tả_**
- ✨:Mô tả [Table xml130.bang04](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang04%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md)
![](https://i.imgur.com/2WxiokN.png)![](https://i.imgur.com/ImBp80Q.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/591

## [v.3.24.0811.2]()
- 🐛: **Chỉnh lỗi**: **_Lỗi - NHẬP GIÁ TRỊ TÌM KIẾM NHÂN VIÊN PHÁT SINH LỖI_**![](https://i.imgur.com/BNh3KHy.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/86

## [v.3.24.0811.1]()
- ☑: **Chỉnh lỗi**: **_Chức năng xuất xml 4750 bệnh nhân có 1 đợt điều trị hiển thị nhiều lần trong danh sách xuất xml_** ![](https://i.imgur.com/OYiBhXF.png)
- 🐛: https://github.com/dh-hos/To_Lap_Trinh/issues/582

## [v.3.24.0811.0]()
- ✨: Yêu cầu - Hỗ trợ hàm kiểm tra thông tuyến theo Công văn 1923/BHXH-CNTT ngày 20/06/2024
- ✨: Mô tả thực hiện [Ham API tra cuu TT - theo CV 1923-BHXHVN.md
](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Ham%20API%20tra%20cuu%20TT%20-%20theo%20CV%201923-BHXHVN.md)
- ✨:  + Chuyển hàm sử dụng thông tuyến KQNhanLichSuKCB2024 (Không theo cấu hình trên Admin)
- ✨:  + Sử dụng tài khoản kiểm tra theo tài khoản đăng nhập, điều kiện cụ thể để tài khoản có thể sử dụng tra cứu là có tài khoản BHXH cung cấp khác rỗng, có họ lót và Số CCCD
- ✨:  + Trường hợp tài khoản đăng nhập không hợp lệ, sẽ tìm theo tài khoản được cấu hình theo khoa, và theo bệnh viện trên Danh mục Nhân viên
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/565

## [v.3.24.0810.2]()
- 🐛: Lỗi - Cấn trừ thuốc trả sai khi xuất 4750 ![](https://i.imgur.com/lKwPbZQ.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/87

## [v.3.24.0810.1]()
- 🐛: Yêu cầu - Cập nhật kết quả XN cho ngày cũ tại form khám HIV ![](https://i.imgur.com/hi4V2AF.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/547

## [v.3.24.0810.0]()
- ✨: **XML01.LY_DO_VNT** (Chưa lấy theo [Mô tả XML130 - Bổ sung QĐ 4750](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750.md))  ![](https://i.imgur.com/upcYGv2.png)
- 🐛: **XML4750 tính sai tiền VTYT** ![](https://i.imgur.com/ijvw0o4.png)
- 🐛: **Lỗi - Cấn trừ thuốc trả bị sai khi xuất XML 4750** ![](https://i.imgur.com/7SqaBx3.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/589
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/88

## [v.3.24.0806.0]()
- 🐛: Lỗi - Admin hiển thị thông báo cập nhật nhiều lần
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/85

## [v.3.24.0805.3]()
- ✨: XML03 sai tỉ lệ thanh toán đối với nhóm MÁU
- ✨: XML4570 tính sai tiền BHTT đối với bệnh có nhập chứng nhận miễn.
![](https://i.imgur.com/nnESRUF.png) ![](https://i.imgur.com/A5NdfZb.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/572

## [v.3.24.0805.2]()
![](https://i.imgur.com/qjQ6yIZ.png) ![](https://i.imgur.com/3QI9yH0.png)![](https://i.imgur.com/ALs17dj.png)
- ✨: Thêm chức năng hỗ trợ XML03_DON_GIA_BV_IS_DON_GIA_BH
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/574

## [v.3.24.0805.1]()
![](https://i.imgur.com/qjQ6yIZ.png) ![](https://i.imgur.com/3QI9yH0.png)![](https://i.imgur.com/ALs17dj.png)
- ✨: Thêm chức năng hỗ trợ XML03_DON_GIA_BV_IS_DON_GIA_BH
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/238

## [v.3.24.0805.0]()
![](https://i.imgur.com/qjQ6yIZ.png) ![](https://i.imgur.com/3QI9yH0.png)![](https://i.imgur.com/ALs17dj.png)
- ✨: Thêm chức năng hỗ trợ XML03_DON_GIA_BV_IS_DON_GIA_BH
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/238

## [v.3.24.0803.3]()
- ✨: Yêu cầu - Gửi HIV không theo cấu hình các bảng tại module Admin
- ✨: Khi gửi HIV sẽ không theo cấu hình các bảng XML trên Admin
- ![](https://i.imgur.com/PKoQquT.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/556

## [v.3.24.0803.2]()
- 🐛: Xử lý mất trạng thái form khi thông báo gửi hồ sơ thành công

## [v.3.24.0803.1]()
- ✨: Thực hiện theo Mô tả Kiểm tra thời gian kết quả HA/CN/TT/PT
- ![](https://i.imgur.com/VeIVeHQ.png)
![](https://i.imgur.com/JnFa8mo.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/63

## [v.3.24.0803.0]()
- ✨: XML03.ngay_th_yl thực hiện theo mô tả 
- ![](https://i.imgur.com/0wf6uwP.png)
- 🐛: XML4570 tính sai tiền BHTT đối với bệnh có nhập chứng nhận miễn (Thiếu điều kiện cùng ngày miễn chi trả), => Lớn hơn hoặc bằng NGAY_MIEN_CT sẽ tính MUC_HUONG = 100_
- ![](https://i.imgur.com/2i6gwnJ.png) https://i.imgur.com/96n4aGP.png
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/365
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/572

## [v.3.24.0802.1]()
- ✨: Yêu cầu - Gủi thông tin XML11.MAU_SO![](https://i.imgur.com/9XcL3Lg.png)
- ![](https://i.imgur.com/KBSKGbL.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/564

## [v.3.24.0802.0]()
- ✨: XML01.PP_DIEU_TRI
![](https://i.imgur.com/Cmw0zVb.png)
- ✨: XML13.TOMTAT_KQ,PP_DIEUTRI,PP_DIEU_TRI
![](https://i.imgur.com/y71CGOa.png)![](https://i.imgur.com/MQPZNzG.png)![](https://i.imgur.com/FUO7JOn.png)
- 🐛: XML03.DON_GIA_BV (trường hợp XML03.DON_GIA_BV < XML03.DON_GIA_BH, xử lý XML03.DON_GIA_BV = XML03.DON_GIA_BH) để phù hợp với công thức T_BNTT = THANH_TIEN_BV - THANH_TIEN_BH
- 🐛: Tiền T_BNTT < 0 trường hợp CLS có giá BH lớn hơn giá Dịch vụ, dân
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/365

## [v.3.24.0801.1]()
- 🐛: XML01.PP_DIEU_TRI (trường hợp không thuộc Bệnh án sẽ lấy [`Ngoại khoa`])
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/82

## [v.3.24.0801.0]()
- 🐛: Fix Lỗi - Admin Khi thêm nhân viên mới ![](https://i.imgur.com/YTOP4MY.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/83

## [v.3.24.0731.1]()
- ✨: 💼 Thực hiện - Admin Thêm chức năng cấu hình thời gian đối với Loại CLS, CLS
- ![](https://i.imgur.com/7jwGMJE.png)
- ![](https://i.imgur.com/cCeOriM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/529

## [v.3.24.0731.0]()
- ✨: 💼 Thực hiện - Admin Thêm chức năng cấu hình thời gian đối với Loại CLS, CLS
- ![](https://i.imgur.com/7jwGMJE.png)
- ![](https://i.imgur.com/cCeOriM.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/529

## [v.3.24.0730.1]()
- ✨: Mặc định mở rộng độ dài các tiêu đề của Grid XML (để header không bị khuất chữ)
- 🐛: Fix: XML0 trống MA_DICH_VU/TEN_THUOC/MA_VAT_TU
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/554

## [v.3.24.0730.0]()
- 🐛: XML4750 không load được bệnh nhân bệnh án ngoại trú thanh toán ngày ![](https://i.imgur.com/5bZ030c.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/553

## [v.3.24.0729.1]()
- 🐛: Fix XML01.MA_DKBD thiếu thông tin thẻ 2 (trường hợp 2 thẻ) ![](https://i.imgur.com/r2qv7Hp.png)

## [v.3.24.0729.0]()
- 🐛: Fix XML 4750 tính sai tiền BHTT và BNCCT
- ![](https://i.imgur.com/MID08ug.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/549

## [v.3.24.0726.5]()
- 🐛: Fix: Admin - Chức năng xuất xml 4750 vẫn xuất bệnh nhân chưa ra viện (loại bệnh án lấy hồ sơ ra viện `ravien!=0`, ngoại trú lấy hồ sơ đã in 01`dain!=0`) 
- ![](https://i.imgur.com/nivASCj.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/535

## [v.3.24.0726.4]()
- 🐛: Fix: Lỗi - Mô tả sai mã đối tượng KCB với trường hợp bệnh nhân tuyến xã nhập viện BV tuyến tỉnh không có giấy chuyển tuyến
- ![](https://i.imgur.com/oieNqHi.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/80

## [v.3.24.0726.3]()
- ✨: Thực hiện mô tả, thực hiện bổ sung chức năng chọn nhân viên thực hiện cho XN, HA, cập nhật hỗ trợ gởi XML4750
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/522
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/541

## [v.3.24.0726.2]()
- ✨: Bổ sung XML10 theo mô tả [Table xml130.bang10 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang10%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md)

## [v.3.24.0726.1]()
- 🐛: Lỗi - XML13 lấy thông tin phiếu chuyển viện đã xóa ![](https://i.imgur.com/kUZKHAU.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/543

## [v.3.24.0726.0]()
- ✨: Bổ sung checkbox [Được thực hiện CLS], ghi nhận những nhân viên được phép thực hiện CLS
- ![](https://i.imgur.com/UU9IDd3.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/538
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/522

## [v.3.24.0725.6]()
- 🐛: Fix: XML3 tính sai tiền VTYT có trần thanh toán 
- ![](https://i.imgur.com/GPtjfds.png)
- 🐛: Fix: XML11.PP_DIEUTRI (ngoại trú lấy sai)
- ![](https://i.imgur.com/JYVkFhi.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/542
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/199

## [v.3.24.0725.5]()
- 🐛: XML11.MA_BS: lấy thông tin số BHXH trưởng khoa
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/199

## [v.3.24.0725.4]()
- 🐛: Fix: Lỗi - Không lấy được Người Thực Hiện XML3 khi đã có kết quả Siêu âm ![](https://i.imgur.com/nvtMSpW.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/81
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0725.3]()
- 🐛: Fix: Admin - Chức năng xuất xml 4750 vẫn xuất bệnh nhân chưa ra viện (loại bệnh án lấy hồ sơ ra viện `ravien!=0`, ngoại trú lấy hồ sơ đã in 01`dain!=0`)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/535

## [v.3.24.0725.2]()
- ✨: Yêu cầu - Bổ sung bảng XML 11 (GIẤY CHỨNG NHẬN NGHỈ HƯỞNG BHXH)
- 🐛: Fix lỗi XML11.MA_BS (lấy thiếu thông tin) ![](https://i.imgur.com/fu0LPdU.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/199
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0725.1]()

- 🐛: Fix lỗi mở form xuất XML4750

## [v.3.24.0725.0]()
- ✨: Yêu cầu - Hỗ trợ chuyển ngày bắt đầu/kết thúc xử trí ![](https://i.imgur.com/xm7Ytzf.png) ![](https://i.imgur.com/2ux7f8s.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/532

## [v.3.24.0724.4]()
- 🐛: XML2 4750 tính sai tiền BNTT đối với thuốc thanh toán theo tỷ lệ
![](https://i.imgur.com/YIyxoTO.png) ![](https://i.imgur.com/T3b3oIx.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/530

## [v.3.24.0724.3]()
- ✨: Yêu cầu - Hỗ trợ xuất XML6 đối với 4750 ![](https://i.imgur.com/2jzHlO9.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/531
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0724.2]()
- ✨: Yêu cầu - Hoàn thiện XML9 ![](https://i.imgur.com/44d0lsC.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/198
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0724.1]()
- ✨: Yêu cầu - Bổ sung bảng XML 11 (GIẤY CHỨNG NHẬN NGHỈ HƯỞNG BHXH) ![](https://i.imgur.com/1pHSAuu.png)
- ✨: Yêu cầu - Mô tả và thực hiện hỗ trợ gởi bệnh nhân BANT thanh toán ngày XML1.ma_loai_kcb ![](https://i.imgur.com/HMSzYM7.png)
- 🐛: Fix lỗi: XML3 chưa lấy Nguoi_thuc_hien cho Mã Nhóm 2 ![](https://i.imgur.com/IeSaP0d.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/83
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/199
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/519

## [v.3.24.0724.0]()
- ✨: Yêu cầu - Bổ sung bảng XML 11 (GIẤY CHỨNG NHẬN NGHỈ HƯỞNG BHXH) ![](https://i.imgur.com/1pHSAuu.png)
- ✨: Yêu cầu - Mô tả và thực hiện hỗ trợ gởi bệnh nhân BANT thanh toán ngày XML1.ma_loai_kcb ![](https://i.imgur.com/HMSzYM7.png)
- 🐛: Fix lỗi: XML3 chưa lấy Nguoi_thuc_hien cho Mã Nhóm 2 ![](https://i.imgur.com/IeSaP0d.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/83
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/199

## [v.3.24.0723.0]()
- ✨: CheckIn lấy thẻ theo mô tả
- ![](https://i.imgur.com/HbhbDM2.png)
- ✨: Thực hiện: Yêu cầu - Hoàn thiện XML9 (đang chờ mô tả thêm)
- ![](https://i.imgur.com/jaMoqtP.png)
- ☑: https://github.com/dh-hos/Yeu_cau_ho_tro/issues/198
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/514

## [v.3.24.0722.2]()
- 🐛: xml.LOAI_DTRI_LAO

## [v.3.24.0722.1]()
- 🐛: Fix lỗi xml.LOAI_DTRI_LAO

## [v.3.24.0722.0]()
- ✨: Bổ sung chức năng xem XML4750 đối với các bệnh viện triển khai HIV
- 🐛: Fix lỗi HIV

## [v.3.24.0721.1]()
- ✨: Xuất XML HIV
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/511
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/512
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/497

## [v.3.24.0721.0]()
- ✨: Xử lý XML01.MA_NOI_DI theo [Table xml130.bang01](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/509
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0719.1]()
- 🐛: Fix thiếu XML01.CAN_NANG: trường hợp BANT
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0719.0]()
- 🐛: 
Lỗi - Lấy sai mã đối tượng khám chữa bệnh XML1 (MA_DOITUONG_KCB) với bệnh nhân nhập viện trái tuyến tại BV tuyến tỉnh
![](https://i.imgur.com/QyFqKHB.png)
- 🐛: Xử lý đơn giá thuốc (DON_GIA, DON_GIA_BV, DON_GIA_BH), vtyt lấy giabhyt khi giabhyt>0 (không thuộc thanh toán Stent)
- ![](https://i.imgur.com/kKOpa7P.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/78
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0718.0]()
- ✨: Bổ sung chức năng cấu hình sử dụng chức năng thông tuyến theo 1923/BHXH-CNTT
- ![](https://i.imgur.com/4WUjZHp.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/450

## [v.3.24.0716.2]()
﻿- ✨: Bổ sung form Danh mục chứng thư số
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/446
![](https://i.imgur.com/hrBhKo2.png)

## [v.3.24.0716.1]()
﻿- ✨: Bổ sung form Danh mục chứng thư số
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/446
![](https://i.imgur.com/hrBhKo2.png)
<<<<<<< HEAD

## [v.3.24.0716.1]()
- 🐛: FIX Lỗi xuất, gửi XML4750 khi bệnh nhân có sử dụng CLS có phương pháp vô cảm
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/491
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0716.0]()
﻿- ✨: Bổ sung form Danh mục chứng thư số
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/446
![](https://i.imgur.com/hrBhKo2.png)
=======

## [v.3.24.0716.0]()
- ✨: Bổ sung XML13
- ![](https://i.imgur.com/d57JB4C.png)
- 🐛: XML01.CHAN_DOAN_VAO (không lấy được khi phòng đầu tiên chưa khám)
- ![](https://i.imgur.com/eLOaYJu.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/494
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/77
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/489
>>>>>>> 12353681bff8ff606193e7ef15c9c8eda9abe9dd

## [v.3.24.0714.2]()
- ✨: Test cập nhật

## [v.3.24.0714.0]()
- 🐛: Fix: Admin xuất xml tính sai tiền BHTT 
- ![](https://i.imgur.com/E349XGv.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/484

## [v.3.24.0713.4]()
- ✨: Test cập nhật

## [v.3.24.0713.3]()
- ✨: Test cập nhật
- ✨: XML01.MA_BENH_KT theo tham số ma_benh_kt.soluong [Mô tả XML130 - Bổ sung QĐ 4750](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750.md)
- ✨: XML01 và Checkin: MA_DOITUONG_KCB [Table xml130.bang01](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md#user-content-fnref-2024-07-12-02-1ec9d201cbe3c6fd4b2a050757091faf)
- 🐛: XML01.NGUOI_THUC_HIEN, NGAY_TH_YL đối với Loại CLS (TL: Test tâm lý)
![](https://i.imgur.com/CfraF7I.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/479
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/62

## [v.3.24.0711.2]()
- ✨: Thực hiện gởi tối đa 12 ICD, XML01.MA_BENH_KT giới hạn 12 mã bệnh (cách nhau bằng dấu ;)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/476
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0711.1]()
- ✨: XML4750: tự động thêm CDDATA đối với những trường dữ liệu có ký tự đặc biệt
- 🐛: Fix: XML4750 bảng 2 tính sai số tiền T_BHTT ![](https://i.imgur.com/OBWJla8.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/477

## [v.3.24.0711.0]()
- ✨: XML08.TOMTAT_KQ, QT_BENHLY:  theo mô tả [Table xml130.bang08 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang08%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md#user-content-fnref-2024-07-11-01-42b2e71eadf2a2eaa04e5b87f8fa0048)
- ✨: Yêu cầu - BANT ĐỢT LƯU THÔNG TIN THEO MÔ TẢ 130 CHO XML8.QT_BENHLY VÀ XML8.TOMTAT_KQ
- 🐛: Lỗi XML7 CHAN_DOAN_RV khi chẩn đoán có ký tự đặc biệt ![](https://i.imgur.com/7BUJG1l.png)
- ☑: `https://github.com/dh-hos/To_Lap_Trinh/issues/472
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/471

## [v.3.24.0710.3]()
- ✨: XML01.CHAN_DOAN_VAO, KET_QUA_DTRI theo mô tả [xml130.bang1](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang00checkin%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md)
- ✨: Thực hiện Yêu cầu bỏ mặc định CAN_NANG = 0.01
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/469
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0710.2]()
- 🐛: Fix - DANH MỤC ĐỊA PHƯƠNG 4750 TÊN VIẾT TẮT BỊ SAI #54 
- Trường hợp viettat lấy sai tenhuyen
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/54

## [v.3.24.0710.1]()
- 🐛: Fix lỗi - DANH MỤC ĐỊA PHƯƠNG 4750 TÊN VIẾT TẮT BỊ SAI
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/54
![](https://i.imgur.com/yzMsYaF.png)

## [v.3.24.0710.0]()
- 🐛: Fix: Lỗi - XML 4750 không cấn trừ thuốc đã trả
![](https://i.imgur.com/o4W2XtA.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/75
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0709.4]()
- ✨: THỰC HIỆN CHỦ ĐỀ: MÔ TẢ THỰC CẬN LÂM SÀNG THĂM DÒ CHỨC NĂNG (KHO = 'CN')
- Xử lý thêm Không được xóa các loại CLS mặc định như sau (bổ sung thêm): 
![](https://i.imgur.com/UpIdIem.png)
- Cho phép thêm loại thuộc kho CN
![](https://i.imgur.com/M61PKfh.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/460
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/309

## [v.3.24.0709.3]()
- 🐛: Fix Lỗi - Bị mất mã giường khi thêm mã giường thủ công
- ![](https://i.imgur.com/rP5mxvw.png)
- 🐛: XML01.NGAY_RA, NGAY_TTOAN, khi null (tránh lỗi xml)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/74
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0709.2]()
- 🐛: Fix Lỗi - Bị mất mã giường khi thêm mã giường thủ công
- ![](https://i.imgur.com/rP5mxvw.png)
- 🐛: XML01.NGAY_RA, NGAY_TTOAN = '', khi null (tránh lỗi xml)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0709.1]()
- 🐛: Fix Lỗi - Bị mất mã giường khi thêm mã giường thủ công
- ![](https://i.imgur.com/rP5mxvw.png)
- 🐛: XML01.NGAY_RA, NGAY_TTOAN, khi null (tránh lỗi xml)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/74
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0709.0]()
- ✨: XML08.NGAY_VAO, CHAN_DOAN_VAO theo mô tả [Mô tả XML130 - Bổ sung QĐ 4750.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750.md)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0708.2]()
- ✨: Thực hiện: Yêu cầu thực hiện 4750 - Bổ sung dử liệu XML8
- 🐛: XML08.CHAN_DOAN_VAO, XML08.TOMTAT_KQ , XML08.QT_BENHLY
- ![](https://i.imgur.com/vWcHAaY.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/451
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0708.1]()
- ✨: Form Xuất 4750 định dạng số các cột thành tiền
- 🐛: XML03.NGAY_KQ, XML04.NGAY_KQ (các xét nghiệm sinh thiết không lấy được)
- 🐛: Fix Lỗi - Thông tin của danh mục nhân viên bị khuất.
- ![](https://i.imgur.com/2xRPvpo.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/72

## [v.3.24.0708.0]()
- ✨: Kiểm tra Định dạng CCCD phải có 9,12 ký tự số hoặc hộ chiếu 8 ký tự bắt đầu là chữ in hoa và 7 ký tự số ở sau, khi lưu (kiểm tra khi số CCCD khác rỗng)
- ![](https://i.imgur.com/raV9QXV.png)
- ✨: Thực hiện theo mô tả [Ham API tra cuu TT - theo CV 1923-BHXHVN.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Ham%20API%20tra%20cuu%20TT%20-%20theo%20CV%201923-BHXHVN.md)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/450
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0707.1]()
- ✨: Thêm form xuất và xem XML4750
- ![](https://i.imgur.com/r5vq1m1.png)
- 🐛: XML03.NGAY_TH_YL (lấy sai thông tin so với chidinhcls.giolaymau)
- 🐛: XML04 loại bỏ những dịch vụ không nằm trong XML03 (trường hợp thực hiện đối với các chi phí không thuộc BHYT)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0707.0]()
- ✨: XML14.NGAY_HEN_KL xử lý Giờ phút mặc định (08:00) khi dữ liệu không ghi nhận giờ phút hẹn tái khám
- ![](https://i.imgur.com/ZU2cE6N.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/48

## [v.3.24.0706.1]()
- ✨: Bổ sung các thông tin trên XML14
![](https://i.imgur.com/ArYFIEb.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0706.0]()
- ✨: Bổ sung các thông tin trên XML14
![](https://i.imgur.com/ArYFIEb.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0705.2]()
- ✨: Thực hiện Yêu cầu hỗ trợ kiểm tra thông tuyến theo công văn 1923/BHXH-CNTT
- ✨: Bổ sung chức năng nhập Thông tin API - BHXH (tài khoản, mật khẩu, số cccd, ngày sinh) trên danh mục nhân viên
- Check Theo đơn vị: Tất cả tài khoản trong cùng đơn vị (madv) sẽ được phép sử dụng tài khoản này khi thực hiện kiểm tra thông tuyến, khi chưa được cấu hình tài khoản và mật khẩu trên cổng giám định.
- Check Cả bệnh viện: Tất cả tài khoản trong danh mục nhân viên sẽ được phép sử dụng tài khoản này khi thực hiện kiểm tra thông tuyến, khi chưa được cấu hình tài khoản và mật khẩu trên cổng giám định.
- ![](https://i.imgur.com/i7MRcj1.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/450
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0705.1]()
- 🐛: Fix Lỗi - Lấy sai mã loại Đối tượng Khám chưa bệnh XML01.MA_DOITUONG_KCB
- ![](https://i.imgur.com/laQIFQx.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/71
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0705.0]()

- 🐛: XML03.NGUOI_THUC_HIEN (Nguyên nhân không lấy được do tham số congdulieuBHXH.guitudongxml45=0, xử lý không quan tâm tới tham số này đối với 4750)
- ![](https://i.imgur.com/2U7Do7e.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/448
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0704.2]()
- ✨: Thực hiện Xuất XML cấn trừ thuốc trả Theo mô tả - [MÔ TẢ QUY TRÌNH TRẢ THUỐC/VTYT NGƯỜI BỆNH ĐIỀU TRỊ NỘI TRÚ](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/M%C3%B4%20t%E1%BA%A3%20Quy%20tr%C3%ACnh%20tr%E1%BA%A3%20thu%E1%BB%91c-VTYT%20b%E1%BB%87nh%20%C3%A1n%20n%E1%BB%99i%20tr%C3%BA.md) 
- Dựa vào sohdx để cấn trừ thuốc trả, nếu không có sohdx việc cấn trừ vẫn giữ trước không thay đổi.
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/42
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0704.1]()
- ✨: Bổ sung XML03.MA_XANG_DAU (ưu tiên theo thứ tự mã xăng dầu ở dmcls => tham số hệ thống ma_xang_dau)
![](https://i.imgur.com/JA1YD9D.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/445
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0704.0]()
- ✨: Bổ sung chức năng nhập mã xăng dầu theo danh mục cận lâm sàng (theo kho CV, CV2)
![](https://i.imgur.com/HLLCltb.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/445
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- 📗: ma_xang_dau trên current.dmcls

## [v.3.24.0703.3]()
- 🐛: XML06.LOAI_DTRI_LAO: Lấy fhi_dgxutri.maxutri join qua bảng fhi_dmxutri để lấy giá trị cột ma4750 để gửi.
- ![](https://i.imgur.com/Np7bfnQ.png) ![](https://i.imgur.com/bHw9r5M.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/70
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/70#issuecomment-2206058751

## [v.3.24.0703.2]()
- ✨: Bổ sung XML7.MA_DINH_CHI_THAI giá trị mặc định "0"
- ![](https://i.imgur.com/qAtp6oL.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/441

## [v.3.24.0703.1]()
- 🐛: XML06.LOAI_DTRI_LAO (lấy maxutri để link dmchon lấy giá trị 4750)
- ![](https://i.imgur.com/rj6jaP3.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/70

## [v.3.24.0703.0]()
- ✨: Bổ sung XML06.MA_BENH_KT, NGAY_TAI_KHAM 
- ![](https://i.imgur.com/OrQHdbw.png)
- ![](https://i.imgur.com/KQgls8j.png)
![](https://i.imgur.com/oWX4uHQ.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/442

## [v.3.24.0702.2]()
- ✨: Bổ sung điều kiện để xuất các XML, theo thứ tự ưu tiên theo option Cấu hình gửi tự động => Điều kiện xuất theo mô tả [Mô tả QĐ 4750](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750.md)
- XML06: Dữ liệu phải có trong fhi.qtdieutri (phải có khám ARV)
- XML09, XML10, XML11, XML12, XML13, XML14, XML15
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/37

## [v.3.24.0702.1]()
- ✨: Thực hiện Yêu cầu - Thực hiện xuất xml lấy thông tin mã máy theo mô tả Table xml130.bang03
- 🐛: XML03.MA_MAY theo phiếu PT, TT
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/36

## [v.3.24.0702.0]()
- ✨: Bổ sung Tại form quản lý [Danh mục mã máy thực hiện CLS], bổ sung thêm giá trị cho [Kho CLS] là TT (thủ thuật) và PT (phẫu thuật)
![](https://i.imgur.com/TA70SNR.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/33
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0701.4]()
- ✨: XML03.PP_VO_CAM lấy mặc định 4, khi rỗng
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/439
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0701.3]()
- 🐛: XML07.TEN_BS ưu tiên lấy họ lót không chức danh trước, nếu rỗng thì mới lấy họ lót bình thường
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/30

## [v.3.24.0701.2]()
- ✨: Bổ sung chức năng nhập họ lót không chức danh trên danh mục nhân viên
![](https://i.imgur.com/MtRm1eS.png) 
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/30
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0701.1]()
- 🐛: Fix thiếu XML04.MA_BS_DOC_KQ
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0701.0]()
- 🐛: Sai MA_DOITUONG_KCB bệnh nhân thông tuyến, trái tuyến được hưởng cùng tuyến
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/438

## [v.3.24.0630.1]()
- ✨: Bổ sung theo mô tả [Table xml130.bang07 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang07%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md#user-content-fnref-2024-06-30-02-662b588869adb0bca8862f41127d9b1a)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0630.0]()

- 🐛: Lỗi tính sai số tiền T_VTYT XML1: phần mềm tính tiền CLS xét nghiệm vào tiền vật tư
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/433#issuecomment-2198239795

## [v.3.24.0629.3]()
- 🐛: XML03.NGAY_YL theo mô tả [Table xml130.bang03 - [Phụ lục - Mô tả XML130 - Bổ sung QĐ 4750].md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang03%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0629.2]()
- 🐛: Fix stent2 (dmthuoc.stent=2): 
- xml03.DON_GIA_BH = dmthuoc_t_trantt.toRound(3);
- xml03.TYLE_TT_DV = 100.toVString();
- xml03.TYLE_TT_BH = xml4210.dmthuoc_tyle_tt.toVString();
- xml01.T_VTYT
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/425
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0629.1]()
- 🐛: Fix stent2 (dmthuoc.stent=2): 
- xml4750.DON_GIA_BH = dmthuoc_t_trantt.toRound(3);
- xml4750.TYLE_TT_DV = 100.toVString();
- xml4750.TYLE_TT_BH = xml4210.dmthuoc_tyle_tt.toVString();
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/425
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0629.0]()
- 🐛: Fix lỗi CLS con không load được dữ liệu đơn vị đo lên phần mềm
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/427

## [v.3.24.0628.9]()
- ✨: Hỗ trợ chức năng Import ICD 9 từ excel  COD thực hiện.
- ✨: Hỗ trợ script áp mã ICD 9 cho danh mục cận lâm sàng theo mã tương đương 
COD thực hiện.
![](https://i.imgur.com/3dMDbUf.png)
![](https://i.imgur.com/pnX7oj1.png)
![](https://i.imgur.com/yJQnkFQ.png)
- ☑: https://github.com/dh-hos/THEO-DOI-THUC-HIEN-4750/issues/16
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.8]()
- 🐛: Sai số tỷ lệ thanh toán dịch vụ phải là số nguyên dương, 
- 🐛: SO_LUONG, DON_GIA_BV, DON_GIA_BH => toRound(3);
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/426

## [v.3.24.0628.7]()
- 🐛: XML1 và XML3 sai số tiền bệnh nhân có công khám lần 2. số tiền bị nhân lên nhiều lần
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/426
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.6]()
- 🐛: Lỗi sai số tiền T_BNTT XML1 và XML3 khi bệnh nhân có chỉ định CLS DV có chênh lệch giá DVKT (hiện tại phần mềm chưa tính tiền chênh lệch vào T_BNTT )
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/424
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.5]()
- ✨: Một số thông tin mặc định có thể sử dụng khi dữ liệu trống:
        Mã quốc tịch: 000 <MA_QUOCTICH>000</MA_QUOCTICH> -> Việt Nam
        Mã dân tộc: 56 <MA_DANTOC>56</MA_DANTOC> -> Không xác định
        Mã nghề nghiệp: 00000 <MA_NGHE_NGHIEP>00000</MA_NGHE_NGHIEP> -> Không xác định
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/423
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.4]()
- 🐛: XML02.TYLE_TT_BH, TYLE_TT_DV, DON_GIA_BV,DON_GIA_BH,THANH_TIEN_BV,THANH_TIEN_BH
- 🐛: Công khám lần 2
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.3]()
- 🐛: XML02.TT_THAU (trường hợp vật tư chưa lấy theo 4750)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.2]()
- 🐛: XML01.ma_loai_kcb, so_ngay_dtri theo mô tả mới [Table xml130.bang01.md](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/Table%20xml130.bang01%20-%20%5BPh%E1%BB%A5%20l%E1%BB%A5c%20-%20M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750%5D.md#user-content-fn-2024-06-28-01-8d3a94d0508a2e3ff81e19212fc59a54)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0628.1]()
- ✨: Test NASs

## [v.3.24.0628.0]()
- 🐛: XML01.SO_NGAY_DTRI (MA_LOAI_KCB=05, lấy MAX ngayuong trong current.chungtu)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0627.6]()
- 🐛: Fix lỗi phải chọn lại thư mục khi xuất nhiều hồ sơ
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0627.5]()
- 🐛: Fix: XML01.MA_LOAI_KCB, XML01.SO_NGAY_DTRI
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0627.4]()
- 🐛: XML1: Trùng mã icd9 MA_PTTT_QT -> Cần phải lọc trùng ICD9
- 🐛: XML3: Không lấy được mã ICD9 MA_PTTT_QT
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20#issuecomment-2193919323

## [v.3.24.0627.3]()
- 🐛: Fix lỗi ma_giuong_bak_ trong bảng chidinhcls
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/403

## [v.3.24.0627.2]()
- 🐛: Fix lỗi phát sinh khi add danh mục địa phương 4750 bằng excel - phiên bản postgres 9.4
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
<<<<<<< HEAD

## [v.3.24.0627.1]()
- 🐛: Fix lỗi phát sinh khi add danh mục địa phương 4750 bằng excel - phiên bản postgres 9.4
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0627.0]()
- 🐛: Fix lỗi phát sinh khi add danh mục địa phương 4750 bằng excel - phiên bản postgres 9.4
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
<<<<<<< HEAD

## [v.3.24.0627.0]()
- ✨: Thử NAS

## [v.3.24.0626.3]()
- ✨: Test KS

## [v.3.24.0626.2]()

- 🐛: Fix lỗi xuất XML4750 ![](https://i.imgur.com/IR465Cc.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
>>>>>>> dc4c06299ac0ee184352431b6ca8d58e59db3c61

## [v.3.24.0626.1]()
- 🐛: Fix lỗi xuất XML4750 ![](https://i.imgur.com/IR465Cc.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0626.0]()
- ✨: Hỗ trợ Thao tác danh mục thuốc xuất ra file Excle bổ sung thêm cột Dạng bào chế, Mã phương pháp chế biến, Thông tin thầu 130, Mã cơ sở KCB để người dùng có thể làm ngoài file Excel để cập nhật nhanh.
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/415

## [v.3.24.0625.1]()
- 🐛: Kiểm tra qui tắc số BHXH khi lưu
- Định dạng: Số BHXH gồm 10 ký tự, tất cả đều là chữ số từ 0 đến 9.
- Không có ký tự chữ: Số BHXH không bao gồm bất kỳ ký tự chữ nào, chỉ có các con số.
- Độ dài cố định: Số BHXH luôn có độ dài cố định là 10 chữ số.
- ![](https://i.imgur.com/jlqCSe6.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/29

## [v.3.24.0625.0]()
- ✨: XML02.tt_thau lấy theo danh mục 4750
- 🐛: XML05.DIEN_BIEN_LS: Bệnh nhân ngoại trú chưa lấy được <DIEN_BIEN_LS /> dù có nhập chỉ số sinh hiệu
- 🐛: XML01.NGAY_VAO_NOI_TRU: Bệnh nhân ngoại trú không lập bệnh án lấy dư ngày vào nội trú
- 🐛: XML05.NGUOI_THUC_HIEN
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0622.0]()
- ✨: Bỏ hiển thị 2 cột Cấp và Tên tiếng anh
- ✨: Thêm groups Trong tỉnh và ngoài tỉnh
- 🐛: Fix lỗi lấy sai tên viết tắt khi add
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/61
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0621.1]()
- ✨: Yêu cầu thực hiện 4750 - Bổ sung danh mục Địa phương theo 4750 
- ![](https://i.imgur.com/YdVGqUR.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/399
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0621.0]()
- ✨: Yêu cầu thực hiện 4750 - Bổ sung danh mục Địa phương theo 4750 
- ![](https://i.imgur.com/YdVGqUR.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/399

## [v.3.24.0617.4]()
- 🐛: Thêm chức năng cấu hình chọn xuất XML (02->15) 
- ![](https://i.imgur.com/38Jfh0I.png)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0617.3]()
- 🐛: Fix lỗi stent2 trên 4210
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20#issuecomment-2165074926
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0617.2]()
- 🐛: Fix lỗi stent2 trên 4210
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20#issuecomment-2165074926
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0617.1]()
- 🐛: Fix lỗi stent2
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20#issuecomment-2165074926
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0617.0]()
- 🐛: Fix lỗi stent2
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20#issuecomment-2165074926
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
>>>>>>> c3162f775d68b60918a1d21dcd8976b4d78c527d

## [v.3.24.0613.1]()
- 🐛: Fix lỗi mất cột 4750 ở các danh mục (dân tộc, nghề nghiệp, tai nạn, phương pháp vô cảm)
=======
=======

## [v.3.24.0613.0]()
- 🐛: XML05.DIEN_BIEN_LS (Thêm CDData)
- 🐛: Fix lỗi chưa có Mã 4750 trên danh mục quốc gia
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0612.5]()
- 🐛: XML1.MA_NOI_DEN - BN có phiếu chuyển viện nhưng khi xuất XML1 lại chưa có thông tin
- 🐛: XML6.LOAI_DTRI_LAO, NGAYBD_DTRI_LAO, NGAYKT_DTRI_LAO - Sau khi triển khai ở 2 đơn vị thì thống nhất lại chổ lấy hợp lý hơn là Xử trí phác đồ, khi fhi_dgxutri.maxutri = 2 hoặc 3, gửi khi điều kiện sẽ là tungay=< ngaykham <= denngay, hoặc tungay=< ngaykham, denngay is null
- ☑: https://github.com/dh-hos/92010-send4750/issues/1
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0612.4]()
- 🐛: XML1.MA_NOI_DEN - BN có phiếu chuyển viện nhưng khi xuất XML1 lại chưa có thông tin
- 🐛: XML6.LOAI_DTRI_LAO, NGAYBD_DTRI_LAO, NGAYKT_DTRI_LAO - Sau khi triển khai ở 2 đơn vị thì thống nhất lại chổ lấy hợp lý hơn là Xử trí phác đồ, khi fhi_dgxutri.maxutri = 2 hoặc 3, gửi khi điều kiện sẽ là tungay=< ngaykham <= denngay, hoặc tungay=< ngaykham, denngay is null
- ☑: https://github.com/dh-hos/92010-send4750/issues/1
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0612.3]()
- ✨: XML01.NHOM_MAU 
- ✨: XML03.PP_VO_CAM
- ✨: XML05.DIEN_BIEN_LS
- ✨: XML01,06,09,12.MAXA_CU_TRU, MAHUYEN_CU_TRU, MATINH_CU_TRU => Xử lý ưu tiên theo [Địa phương (theo QĐ 4750)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML130/QD4570/M%C3%B4%20t%E1%BA%A3%20XML130%20-%20B%E1%BB%95%20sung%20Q%C4%90%204750.md#user-content-fn-2024-06-12-02-4e793f573b226b50144acb4151da95a9), sau đó đến dmxa,dmhuyen,dmtinh (như cũ)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0612.2]()
- ✨: Yêu cầu thực hiện 4750 - Bổ sung nhập sobhxh trên danh mục nhân viên (sử dụng trong XML07.MA_BS)![](https://i.imgur.com/8qmBPJK.png)
- 🐛: https://github.com/dh-hos/To_Lap_Trinh/issues/398 
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0612.1]()
- ✨: Yêu cầu thực hiện 4750 - Bổ sung nhập sobhxh trên danh mục nhân viên (sử dụng trong XML07.MA_BS)![](https://i.imgur.com/8qmBPJK.png)
- 🐛: https://github.com/dh-hos/To_Lap_Trinh/issues/398

## [v.3.24.0612.0]()

- 🐛: XML7: MA_BS sai định dạng mã số BHXH , phần mềm đang lấy chứng chỉ hành nghề-> Mã bác sĩ lấy mã BHXH trưởng khoa. hiện tại chưa có chức năng nhập mã BHXH cho nhân viên -> thêm chức năng nhập mã BHXH trưởng khoa
![](https://i.imgur.com/J2zWtnF.png) 
- 🐛: XML1, 2, 3 sai số tiền khi bệnh nhân có chứng nhận miễn (XML không tính được chi phí được hưởng chứng nhận miễn), thẻ 1 và thẻ 2 đều bị sai ![](https://i.imgur.com/E1kZxvR.png) 
- 🐛: Fix Yêu cầu - Xác định mã lý do vào viện trên bảng kê 6556 và XML 4210 ( trường hợp bệnh nhân có giấy xác nhận cư trú) ![](https://i.imgur.com/lJrTENa.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0611.5]()
- ✨: xml06.KQ_DTRI_LAO = ""

## [v.3.24.0611.4]()
- ✨: XML06.NGAYBD_DTRI_LAO - Ngày bắt đầu phác đồ đầu tiên điều trị Lao, khi fhi_gdxutri.maxutri=2 liên kết fhi_dmxutri.maxutri, khi lần khám nào có phát sinh phác đồ Lao thì từ đó trờ về sau khám lần nào thì đẩy lần đó
- ✨: XML06.NGAYKT_DTRI_LAO - Ngày kết thúc phác đồ đầu tiên điều trị Lao, khi fhi_gdxutri.maxutri=2 liên kết fhi_dmxutri.maxutri, khi ngày khám = ngày kết thúc(người dùng nhập) thì mới đẩy
- ✨: XML06.LOAI_DTRI_LAO - Thống nhất lấy tại fhi_gdxutri.malydo liên kết fhi_dmchon.loai=16(gửi cột 4750), khi fhi_gdxutri.maxutri=2, khi lần khám nào có phát sinh phác đồ Lao thì từ đó trờ về sau khám lần nào thì đẩy lần đó
- ✨: XML06.MA_LYDO_XNTL_VR - Trường này thì chỉ đẩy lên dữ liệu khi có cấu hình XN đó thuộc fhi_dmxetnghiem.loai=2 và fhi_dmchon.loai=14(gửi cột 4750)
- ✨: XML06.NGAY_CHUYEN_PHAC_DO
- ✨: XML06.MA_PHAC_DO_DIEU_TRI

## [v.3.24.0611.3]()
- ✨: Cập nhật xml HIV

## [v.3.24.0611.2]()
- ✨: Thực hiện [CHỦ ĐỀ: CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md)
![](https://i.imgur.com/sDpfvF4.png)
![](https://i.imgur.com/eNNVLHF.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0611.1]()
- ✨: Thực hiện [CHỦ ĐỀ: CÁCH GHI NHẬN GIÁ TRỊ CỘT XML1.MA_LYDO_VVIEN (cột 16, bảng 1 - XML4210)](https://github.com/dh-hos/Mo-ta-he-thong/blob/main/XML4210/Vinh%20-%20Mo%20ta%20XML4210%20-%20XML1.MA_LYDO_VVIEN.md)
![](https://i.imgur.com/BlhPztm.png)
![](https://i.imgur.com/dVtIYn3.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/389

## [v.3.24.0611.0]()
- 🐛: Fix Lỗi - Cập nhật tự động bị mất phiên bản, không cập nhật được version của phiên bản cài đặt
- ![](https://i.imgur.com/O2Chxhk.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/67

## [v.3.24.0609.1]()
- ✨: Cập nhật XML06
- 🐛: Thêm ma4750 trong fhi_dmnoikhangdinhhiv: <NOI_XN_KD>00</NOI_XN_KD> <--Sử dụng mã dùng chung của cơ sở KBCB nơi BN được khẳng định HIV, fhi_dieutriarv.manoikhangdinhhiv liên kết bảng fhi_dmnoikhangdinhhiv(chưa có cột mã dùng chung) ![](https://i.imgur.com/Y5eHEYP.png)
- 🐛: <MA_LYDO_XNTL_VR />
- 🐛: <NGAY_XN_TLVR />
- 🐛: <KQ_XNTL_VR /> 
- 🐛: <NGAY_KQ_XN_TLVR /> Lấy ngày trên form HIV, được nhập và lưu/load từ fhi_xetnghiem
- 🐛: <MA_TINH_TRANG_DK /> Có thể check chọn nhiều tình trạng, liên kết bảng fhi_dmchon.loai=4
- 🐛: <LAN_XN_PCR /> Phần mềm hiện tại chỉ có 2 lần, 4750 thì quy định 3 lần, sẽ yc Pre bổ sung sau, dl từ bảng fhi_dieutriarv.
- 🐛: <NGAY_XN_PCR /> và <NGAY_KQ_XN_PCR /> Lấy chung 1 ô Ngày PCR.
- 🐛: <MA_KQ_XN_PCR /> Kết quả - Mã "0": Âm tính; Mã "1": Dương tính.
- 🐛: <MA_BAC_PHAC_DO /> fhi_gdxutri.maphacdo liên hết fhi.phacdo để lấy bậc
- 🐛: <NGAY_CHUYEN_PHAC_DO /> và <LY_DO_CHUYEN_PHAC_DO /> Hình 6
- ☑: https://github.com/dh-hos/92010-send4750/issues/1
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/387
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/388
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0607.0]()
- 🐛: Lỗi - Chỉnh thông tin bệnh nhân nội trú nút Lưu không lưu được
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/65#issuecomment-2153690364

## [v.3.24.0605.2]()
- ✨: Bổ sung XML04, XML05 theo mô tả mới [Mô tả XML QĐ 130 - Bổ sung QĐ 4750 [version 4]](https://github.com/dh-hos/Mo-ta-he-thong/blob/3d8dc81f63b3bb144848fd0643de2250aee28efb/XML130/QD4570/Vinh%20-%20Mo%20ta%20XML%20Quyet%20Dinh%20130%20-%2025-05-2024%20-%20Bo%20sung%20QD%204750%20-%20V4.docx)
- 🐛: Fix: <GIOI_TINH>: Mã hóa sai giới tính bệnh nhân ngược giữa Nam và Nữ ( theo 130 (1: Nam; 2: Nữ; 3: Chưa xác định) hiện tại bệnh nhân nữ phần mềm mã hóa 1 , nam mã hóa 2
- 🐛: Fix: <CAN_NANG>: chưa lấy được thông tin
- 🐛: Fix: <MA_MAY />: chưa lấy được dữ liệu
- 🐛: Fix: <MA_DOITUONG_KCB>: đang lấy sai. bệnh nhân ngoại trú có giấy chuyển nhưng mã hóa thành 2 (cấp cứu)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0605.1]()
- ✨: Bổ sung XML04, XML05 theo mô tả mới [Mô tả XML QĐ 130 - Bổ sung QĐ 4750 [version 4]](https://github.com/dh-hos/Mo-ta-he-thong/blob/3d8dc81f63b3bb144848fd0643de2250aee28efb/XML130/QD4570/Vinh%20-%20Mo%20ta%20XML%20Quyet%20Dinh%20130%20-%2025-05-2024%20-%20Bo%20sung%20QD%204750%20-%20V4.docx)
- 🐛: Fix: <GIOI_TINH>: Mã hóa sai giới tính bệnh nhân ngược giữa Nam và Nữ ( theo 130 (1: Nam; 2: Nữ; 3: Chưa xác định) hiện tại bệnh nhân nữ phần mềm mã hóa 1 , nam mã hóa 2
- 🐛: Fix: <CAN_NANG>: chưa lấy được thông tin
- 🐛: Fix: <MA_MAY />: chưa lấy được dữ liệu
- 🐛: Fix: <MA_DOITUONG_KCB>: đang lấy sai. bệnh nhân ngoại trú có giấy chuyển nhưng mã hóa thành 2 (cấp cứu)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0605.0]()
- ✨: Thêm chức năng nhập liệu đơn vị đo (DON_VI_DO trên XML04) trên danh mục CLS
- ![](https://i.imgur.com/2VNcw1u.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/383
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0604.2]()
- 🐛: Sai định dạng chổ này nha anh utf-8 mới đúng (Bỏ dòng này luôn)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0604.1]()
- 🐛: Fix: <CAN_NANG_CON>3300.00;2800.00</CAN_NANG_CON>: bỏ phần thập phân  .00 
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0604.0]()
- 🐛: Lấy sai: xml1.MA_NOI_DEN = this.TONG_HOP.psdangky_manoigt; -> theo mô tả thì MA_NOI_DEN là là mã BV mà BV đang khám sẽ chuyển bệnh nhân đi (chuyenvien.mabv)
- 🐛: <NGAY_TAI_KHAM /> chỉ lấy ngoại trú thôi ->hiện tại có thể chỉ lấy của ngoại trú (sau này nên bổ sung thêm vì nếu chỉ lấy ở ngoại trú thì sẽ thiếu do bệnh nhân nội trú vẫn có giấy hẹn, và ngoại trú cần bổ sung trường hợp bệnh nhân có giấy hẹn theo từng chuyên khoa.), => Lấy bnnoitru.ngaytaikham
- 🐛: <CAN_NANG_CON /> -> chưa lấy được số cân nặng con (ttcon.cannang)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0603.0]()
- ✨: Xuất XML theo thứ tự 1 -> 15 
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0531.1]()
- 🐛: xml1.MA_NOI_DEN = this.TONG_HOP.psdangky_manoigt;
- 🐛: XML1: không lấy được <T_TONGCHI_BV>0</T_TONGCHI_BV>
- 🐛: XML1: không lấy được <T_TONGCHI_BH>0</T_TONGCHI_BH>
- 🐛: XML1: <GIOI_TINH>2</GIOI_TINH> -> Yêu cầu bổ sung trường hợp giới tính = 3 : Không xác định
- 🐛: XML1: Chưa lấy được <NGAY_TAI_KHAM /> chỉ lấy ngoại trú thôi
- 🐛: XML1: Chưa lấy được <CAN_NANG_CON />
- 🐛: XML1: Chưa lấy được <MA_TAI_NAN />
- 🐛: XML2: Chưa lấy được <DANG_BAO_CHE />
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0531.0]()
- 🐛: Xử lý toa trả ngày YL giống với ngày YL toa nhận
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/61

## [v.3.24.0529.0]()
- 🐛: Fix lỗi column "mabn" does not exist
- 🐛: Fix XML4750_CHAN_DOAN_VAO => CDDATA nếu cần thiết
- 🐛: Fix XML4750_LY_DO_VV => CDDATA nếu cần thiết
- 🐛: Fix XML4750_MA_TAI_NAN lấy dữ liệu ma4750 từ bảng tainan và dmnntn thông qua mann
- 🐛: Fix XML2: DANG_BAO_CHE (dmtoathuoc.dangbc)
- 🐛: Fix XML2: THANH_TIEN_BV, THANH_TIEN_BH theo công thức
- 🐛: Fix XML3: THANH_TIEN_BV, THANH_TIEN_BH theo công thức, (DON_GIA_BH: lấy theo DON_GIA của XML4210, DON_GIA_BV: dongiabv theo bảng kê 6556, )
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0528.1]()
- 🐛: Fix lỗi sai MA_NGHE_NGHIEP trên XML1
- 🐛: Fix lỗi sai MA_DANTOC,MA_QUOCTICH trên XML1
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0528.0]()
- 🐛: Fix lỗi không lấy được SO_CCCD trong checkIn
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0526.2]()
- ✨: Hỗ trợ xuất XML4750.xml8 (hoàn thiện)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0526.1]()
- ✨: Hỗ trợ xuất XML4750.xml7 (hoàn thiện)
![](https://i.imgur.com/ZmwuliO.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0526.0]()
- ✨: Hỗ trợ xuất XML4750.xml3 (hoàn thiện)
![](https://i.imgur.com/LVwXRY8.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0525.1]()
- ✨: Hỗ trợ xuất XML4750.xml2 (hoàn thiện)
![](https://i.imgur.com/WzIwyPR.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0525.0]()
- ✨: Chuẩn hóa XML4750.xml1 (hoàn thiện)
![](https://i.imgur.com/gn6AijX.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0524.2]()
- ✨: Hỗ trợ xuất XML4750, chọn thư mục 1 lần khi chọn nhiều hồ sơ
- ✨: Chuẩn hóa XML1 (có thể xuất hiện lỗi do thiếu dữ liệu thì phải cập nhật các giá trị lại, chủ yếu các danh mục dùng chung)
![](https://i.imgur.com/XpiXzli.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0524.1]()
- ✨: Hỗ trợ xuất XML4750, chọn thư mục 1 lần khi chọn nhiều hồ sơ
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0524.0]()
- ✨: Bổ sung control để chỉnh sửa mã 4750
![](https://i.imgur.com/8lWx8OR.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/366

## [v.3.24.0523.4]()
- ✨: Chuẩn hóa xml.checkin
![](https://i.imgur.com/rg2i7fN.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20"

## [v.3.24.0523.3]()
- ✨: Thay đổi URL gửi xml lên cổng giám định theo QĐ4750: /api/qd130/checkInKcbQd4750 và /api/qd130/guiHoSoXmlQD4750
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0523.2]()
- ✨: Fix XML4750_MA_DOITUONG_KCB trong bảng checkin (HOÀN THÀNH CHECKIN)
- PS: (nhờ KT, HT kiểm thử các giá trị trong trường này có theo đúng qui định của 4750 và 130 chưa)
![](https://i.imgur.com/7RNGz4c.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57- 
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20"

## [v.3.24.0523.0]()
- ✨: Bổ sung chức năng xuất XML 4750 để test VAS
![](https://i.imgur.com/lQd6Ola.png)
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57- 
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20

## [v.3.24.0522.1]()
- 🐛: Fix lỗi thiếu cấu trúc FHI (schema)
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20#issuecomment-2123814211

## [v.3.24.0522.0]()
- ✨: Hoàn thiện xml4750.checkin để gửi cổng đào tạo
- ☑: https://github.com/dh-hos/To_Ho_Tro/issues/20
- ☑: https://github.com/dh-hos/To_Trien_Khai/issues/57

## [v.3.24.0517.1]()
- ✨: Bổ sung control để chỉnh sửa mã liên thông
![](https://i.imgur.com/XAVMzeT.png) ![](https://i.imgur.com/dxi4bey.png)
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/58

## [v.3.24.0517.0]()
- 🐛: Fix lỗi sai ngày lại sau khi đăng xuất
- 🐛: Fix sai ngày làm việc trên form Nhật ký hệ thống
- ☑: https://github.com/dh-hos/dhg.hospitaladmin/issues/59
- 📕: Gom tất cả code đăng xuất trở về lúc đăng nhập lúc đầu