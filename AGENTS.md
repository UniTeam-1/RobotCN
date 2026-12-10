# AGENTS.md — Quy tắc Git & GitHub cho AI Agent (UniTeam-1/RobotCN)

Mọi AI Agent (Antigravity, Cursor, Copilot, Claude, Codex...) khi làm việc trong repository này **bắt buộc** tuân thủ quy trình dưới đây.

## 1. Tự nhận diện thành viên & branch sở hữu
Trước khi thực hiện bất kỳ thao tác `git commit`, `git push`, hoặc tạo Pull Request nào, chạy:
```bash
gh api user --jq .login
```
Đối chiếu kết quả với bảng sau để xác định **branch được phép làm việc**:

| GitHub username | Thành viên | Branch bắt buộc | Vai trò |
| :--- | :--- | :--- | :--- |
| `SevDonor` | Duy | `duy` (và `main` với quyền Admin) | Admin / Leader |
| `kimhoanhvu2809-cloud` | Vũ | `vu` | Member |
| `lethien2106-star` | Thiện | `thien` | Member |
| `nguyenthanhtuan12a4-jpg` | Tuấn | `tuan` | Member |
| `PhanTien73` | Tiến | `tien` | Member |
| `vothanh06123-netizen` | Thư | `thu` | Member |

## 2. Luật cứng (GitHub Rulesets đang bật)
- **KHÔNG BAO GIỜ** push trực tiếp lên `main` (trừ khi user là `SevDonor` yêu cầu rõ ràng).
- **KHÔNG BAO GIỜ** push lên branch của thành viên khác.
- **KHÔNG BAO GIỜ** dùng `git push --force` hoặc xóa branch trên remote.
- Trước khi commit/push, luôn kiểm tra `git branch --show-current`. Nếu đang đứng sai branch, chuyển ngay về đúng branch của user (`git checkout <branch>`).

## 3. Quy trình chuẩn khi hỗ trợ thành viên
1. **Đồng bộ code mới nhất từ `main` trước khi làm việc:**
   ```bash
   git fetch origin
   git checkout <branch-cua-user>
   git merge origin/main
   ```
   *(Nếu có conflict, giải thích ngắn gọn cho user và hỗ trợ xử lý cẩn thận, không xóa nhầm code của người khác.)*
2. **Lưu & đẩy code lên nhánh riêng:**
   ```bash
   git status
   git add <cac-file-lien-quan>
   git commit -m "<mo-ta-ngan-gon-ro-rang>"
   git push origin <branch-cua-user>
   ```
3. **Tạo Pull Request (PR) khi thành viên yêu cầu nộp/gộp vào `main`:**
   ```bash
   gh pr create --base main --head <branch-cua-user> --title "<tieu-de-ngan>" --body "<tom-tat-thay-doi>"
   ```
   *(Không tự merge PR nếu user không phải `SevDonor`.)*