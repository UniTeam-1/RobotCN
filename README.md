# RobotCN

Repository của nhóm **UniTeam-1** cho môn RobotCN.

## Phân công thành viên & Branch

| Thành viên | Vai trò | GitHub | Branch |
| :--- | :--- | :--- | :--- |
| **Duy** | Admin / Leader | @SevDonor | `duy` |
| **Vũ** | Member | @kimhoanhvu2809-cloud | `vu` |
| **Thiện** | Member | @lethien2106-star | `thien` |
| **Tuấn** | Member | @nguyenthanhtuan12a4-jpg | `tuan` |
| **Tiến** | Member | @PhanTien73 | `tien` |
| **Thư** | Member | @vothanh06123-netizen | `thu` |

## Quy tắc làm việc với Git

1. **Không push trực tiếp lên `main`** (đã khóa bằng Ruleset).
2. Mỗi thành viên chỉ được push code lên **branch riêng của mình**.
3. Khi hoàn thành tính năng, tạo **Pull Request (PR)** từ branch của bạn vào `main` để Leader duyệt và merge.

```bash
# Clone repo và chuyển sang branch của mình (ví dụ: vu)
git clone https://github.com/UniTeam-1/RobotCN.git
cd RobotCN
git checkout vu

# Cập nhật code mới nhất từ main trước khi code
git pull origin main

# Code xong thì commit và push lên branch của mình
git add .
git commit -m "mo ta thay doi"
git push origin vu
```