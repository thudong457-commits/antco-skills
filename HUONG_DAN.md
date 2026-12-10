# Hướng dẫn sử dụng Antco skills (cho người mới)

Tài liệu này dành cho người lần đầu dùng bộ skill: làm theo từ trên xuống, khoảng 15 phút là xong. Chi tiết kỹ thuật đầy đủ xem [README.md](README.md).

**Antco skills làm gì?** Bạn mô tả nhu cầu bằng tiếng Việt ("thêm trường Ngành hàng vào Tài khoản", "dựng phần quản lý khảo sát hiện trường..."), trợ lý AI (Claude Code, Codex...) sẽ tự cấu hình trên Antco: đối tượng, trường, giao diện, bộ lọc, báo cáo, quy trình. Trợ lý luôn hỏi lại và chờ bạn duyệt trước khi ghi.

## 1. Chuẩn bị

| Cần có | Ghi chú |
|---|---|
| Tài khoản Antco của công ty bạn | Phải có quyền tạo API Token (mặc định: Quản trị hệ thống, đã bật xác thực 2 bước) |
| Node.js từ bản 18 trở lên | Tải ở <https://nodejs.org>. Kiểm tra: mở PowerShell, gõ `node -v` |
| Một trợ lý AI đọc được skill | Claude Code, Codex, hoặc agent khác hỗ trợ `SKILL.md` |

## 2. Tải bộ skill về máy

Chọn **một** trong ba cách:

- Có git:

  ```powershell
  git clone https://github.com/thudong457-commits/antco-skills.git
  ```

- Có GitHub CLI (đã đăng nhập):

  ```powershell
  gh repo clone thudong457-commits/antco-skills
  ```

- Không có cả hai: mở <https://github.com/thudong457-commits/antco-skills>, bấm **Code > Download ZIP**, giải nén.

Sau đó mở PowerShell trong thư mục `antco-skills` vừa tải.

## 3. Cài vào trợ lý AI

Claude Code (dùng được ở mọi dự án trên máy):

```powershell
node scripts/install.mjs --target claude-user
```

Codex:

```powershell
node scripts/install.mjs --target codex-user
```

Cài xong **đóng rồi mở lại trợ lý AI** để nó nhận skill. Các đích cài khác xem README mục 5.

## 4. Tạo Khoá kết nối trong Antco

1. Đăng nhập Antco, vào **Cài đặt > Tích hợp > API Token**, bấm **"+ Tạo mới Token"**.
2. Đặt tên dễ nhận ra, ví dụ "Claude - cấu hình khảo sát".
3. **Chạy API dưới vai trò:** chọn người có đủ quyền cho việc bạn định làm. Trợ lý AI sẽ có đúng quyền của người đó, không hơn.
4. **Hạn dùng:** chọn ngắn (30 hoặc 90 ngày).
5. Bấm tạo. Hộp thoại hiện **Khoá kết nối** bắt đầu bằng `antco_ck_`. Bấm **Sao chép** ngay: khoá chỉ hiện **một lần**, đóng hộp là không xem lại được. Lỡ đóng thì xoá token đó và tạo token mới.

Khoá kết nối đã chứa sẵn địa chỉ công ty của bạn, nên không cần nhập địa chỉ ở đâu nữa.

## 5. Dán khoá vào file `.env`

Trong thư mục `antco-skills`:

```powershell
Copy-Item .env.example .env
```

Mở file `.env` bằng Notepad, sửa thành đúng một dòng (không dấu nháy, không khoảng trắng):

```dotenv
ANTCO_API_KEY=<dán Khoá kết nối antco_ck_... vào đây>
```

Lưu file. File `.env` chỉ nằm trên máy bạn, không bị đưa lên GitHub.

## 6. Kiểm tra kết nối

```powershell
node scripts/antco_client.mjs --env .env whoami
```

Hiện tên công ty và tên người chạy là đã kết nối xong. Nếu báo lỗi, xem mục 9.

## 7. Bắt đầu dùng

Mở trợ lý AI và mô tả nhu cầu. Vài câu để thử, từ nhỏ đến lớn:

- "Antco của tôi đang có những đối tượng nào?" (chỉ đọc, an toàn để thử đầu tiên)
- "Thêm vào Tài khoản trường 'Ngành hàng' dạng lựa chọn: F&B, Sản xuất, Văn phòng, Khác."
- "Tạo bộ lọc 'Phiếu quá hạn của tôi' cho đối tượng Phiếu khảo sát, chia sẻ cho phòng Kỹ thuật."
- "Làm bảng điều khiển: số phiếu khảo sát theo tháng và tổng giá trị phương án đã duyệt."

Việc lớn (dựng cả một phần nghiệp vụ): gõ `/build-antco-app` trong Claude Code (Codex: `$build-antco-app`) rồi mô tả. Trợ lý sẽ đi theo trình tự:

1. Khảo sát hệ thống (chỉ đọc).
2. Gửi bạn một form câu hỏi để làm rõ.
3. **Cổng duyệt 1:** bạn duyệt bản yêu cầu.
4. Đề xuất thiết kế và kế hoạch.
5. **Cổng duyệt 2:** bạn duyệt kế hoạch. Chỉ sau bước này trợ lý mới ghi vào Antco.
6. Triển khai, kiểm tra lại, bàn giao.

Ví dụ một dự án hoàn chỉnh: [`examples/pcs-khao-sat/`](examples/pcs-khao-sat/).

## 8. Giữ an toàn

- **Không gửi Khoá kết nối cho ai**, không dán vào nhóm chat, email, ảnh chụp màn hình. Ai có khoá là làm được mọi việc như người "chạy API dưới vai trò".
- **Xong việc thì vô hiệu hoá hoặc xoá token** ở Cài đặt > Tích hợp > API Token.
- Nghi khoá bị lộ: xoá token đó ngay và tạo token mới.
- Trợ lý không đổi được tài khoản, vai trò, phân quyền, thanh toán. Cấp quyền cho đối tượng mới là việc bạn tự làm ở Cài đặt > Phân quyền.
- Dữ liệu nghiệp vụ có sẵn (CRM, Kho, Kế toán, Nhân sự...) trợ lý chỉ đọc; dữ liệu demo chỉ tạo ở đối tượng tự tạo và dọn lại được.

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| `node` không phải lệnh | Chưa cài Node.js, hoặc cài xong chưa mở lại PowerShell |
| 401 khi chạy `whoami` | Dán khoá thiếu / thừa ký tự, token hết hạn hoặc đã bị vô hiệu hoá. Tạo token mới và dán lại |
| 401 `WRONG_WORKSPACE` | Khoá của công ty này nhưng đang gọi sang địa chỉ công ty khác. Xoá dòng `ANTCO_BASE_URL` trong `.env` (nếu có), chỉ để lại `ANTCO_API_KEY` |
| 403 ở mọi lệnh, kể cả `whoami` | Người "chạy API dưới vai trò" là Quản trị nhưng chưa bật xác thực 2 bước, hoặc tài khoản đó đã bị khoá. Bật 2 bước, hoặc tạo token chạy dưới người khác |
| 403 khi làm một việc cụ thể | Người "chạy API dưới vai trò" không có quyền đó. Nhờ quản trị cấp quyền, hoặc tạo token chạy dưới người có quyền |
| Lỗi cấu hình (mã 3) | `.env` có cả `ANTCO_BASE_URL` và khoá kết nối nhưng hai địa chỉ khác nhau. Xoá dòng `ANTCO_BASE_URL` |
| Trợ lý không thấy skill | Chưa khởi động lại trợ lý sau khi cài, hoặc cài nhầm đích (`--target`) |

## 10. Cập nhật và gỡ

Cập nhật lên bản mới:

```powershell
git pull
```

```powershell
node scripts/install.mjs --target claude-user
```

Gỡ:

```powershell
node scripts/install.mjs --target claude-user --uninstall
```

Đổi `claude-user` thành đích bạn đã dùng lúc cài.
