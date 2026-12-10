# Hướng dẫn cài đặt & sử dụng GitHub cho thành viên nhóm `UniTeam-1`

> Dành cho thành viên nhóm môn **RobotCN** (kể cả khi chưa rành GitHub). Chỉ cần làm **1 lần duy nhất** (mất khoảng 3 phút).

---

## Bảng nhánh (Branch) của từng thành viên

| Thành viên | GitHub username | Branch riêng |
| :--- | :--- | :--- |
| **Duy** (Leader) | `SevDonor` | `duy` |
| **Vũ** | `kimhoanhvu2809-cloud` | `vu` |
| **Thiện** | `lethien2106-star` | `thien` |
| **Tuấn** | `nguyenthanhtuan12a4-jpg` | `tuan` |
| **Tiến** | `PhanTien73` | `tien` |
| **Thư** | `vothanh06123-netizen` | `thu` |

---

## Bước 1: Chấp nhận lời mời vào nhóm
1. Mở **Email** (Gmail đã gửi cho Duy) → tìm email từ **GitHub** mời vào **`UniTeam-1`** → bấm **Accept invitation**.
2. *(Hoặc truy cập thẳng link https://github.com/UniTeam-1 khi đã đăng nhập GitHub rồi bấm **Join**).*
3. Báo lại cho **Duy** để Duy gắn tài khoản của bạn vào đúng Team (khi đó mới có quyền push lên branch của mình).

---

## Bước 2: Cài đặt Git và GitHub CLI (`gh`) trên Windows
Mở **PowerShell** (bấm Windows → gõ `PowerShell` → Enter) và chạy lần lượt:

```powershell
# 1. Cài Git (nếu máy chưa có)
winget install --id Git.Git -e --source winget

# 2. Cài GitHub CLI (gh)
winget install --id GitHub.cli -e --source winget
```

> **Quan trọng:** Cài xong nhớ **tắt cửa sổ PowerShell rồi mở lại** để Windows nhận lệnh `git` và `gh`.

---

## Bước 3: Đăng nhập GitHub trên máy
Mở lại **PowerShell**, chạy:

```powershell
gh auth login -h github.com -p https -w
```

1. Màn hình sẽ hiện một **mã 8 ký tự** (ví dụ `ABCD-1234`) → **copy mã đó** rồi bấm **Enter**.
2. Trình duyệt tự mở trang GitHub → đăng nhập tài khoản GitHub của bạn → **dán mã 8 ký tự** → bấm **Authorize**.
3. Quay lại PowerShell thấy báo `Logged in as <username>` là xong.

*(Chạy thêm 2 lệnh cấu hình tên & email cho Git nếu máy chưa từng cấu hình — thay bằng tên và email GitHub của bạn):*
```powershell
git config --global user.name "Ten Cua Ban"
git config --global user.email "email-github-cua-ban@gmail.com"
```

---

## Bước 4: Tải repo về máy & chuyển sang branch của mình
Chọn thư mục lưu code (ví dụ ổ `D:\`), mở PowerShell tại đó và chạy (thay `<ten-nhanh>` bằng `vu` / `thien` / `tuan` / `tien` / `thu`):

```powershell
gh repo clone UniTeam-1/RobotCN
cd RobotCN
git checkout <ten-nhanh>
```

Kiểm tra lại xem đã đứng đúng nhánh chưa:
```powershell
git branch --show-current
```
*(Nếu hiện đúng tên nhánh của bạn là thành công!)*

---

## Bước 5: Cách làm việc hằng ngày với AI Agent
Trong repo đã có sẵn file **`AGENTS.md`**, nên khi mở thư mục `RobotCN` bằng AI (Antigravity / VS Code / Cursor...), bạn **không cần nhớ lệnh Git**. Chỉ cần nhắn AI:

- **Trước khi bắt đầu code:** *"Cập nhật code mới nhất từ `main` về nhánh của mình."*
- **Khi code xong muốn lưu lên GitHub:** *"Commit và push code lên nhánh của mình."*
- **Khi xong hẳn 1 phần và muốn nộp vào `main`:** *"Push code và tạo Pull Request vào `main` để Duy duyệt."*

---

## Xử lý nhanh nếu gặp lỗi
- **Lỗi `GH013: Repository rule violations` khi push:** Bạn đang push nhầm vào `main` hoặc nhánh của người khác (hoặc Duy chưa gắn bạn vào Team sau khi Accept). Kiểm tra lại nhánh hiện tại bằng `git branch --show-current`.
- **Lỗi `gh is not recognized`:** Tắt hẳn PowerShell / VS Code / Antigravity rồi mở lại.
