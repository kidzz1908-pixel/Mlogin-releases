# Tải Mlogin

Bản mới nhất: **0.4.6**. Bấm vào đúng dòng của máy bạn là tải.

| Máy của bạn | Bấm để tải |
|---|---|
| **Windows** | [Tải cho Windows](https://github.com/kidzz1908-pixel/Mlogin-releases/releases/download/v0.4.6/Mlogin-Setup-0.4.6.exe) |
| **Mac chip Apple** (M1, M2, M3, M4 — máy từ cuối 2020 trở đi) | [Tải cho Mac chip Apple](https://github.com/kidzz1908-pixel/Mlogin-releases/releases/download/v0.4.6/Mlogin-0.4.6-arm64.dmg) |
| **Mac chip Intel** (máy cũ hơn) | [Tải cho Mac Intel](https://github.com/kidzz1908-pixel/Mlogin-releases/releases/download/v0.4.6/Mlogin-0.4.6-x64.dmg) |

Không biết Mac của mình là loại nào: bấm quả táo góc trên trái → **Giới thiệu về máy Mac này**
(About This Mac). Dòng **Chip** ghi "Apple M…" là chip Apple; ghi "Intel" là Intel.

## Cài trên Mac

1. Mở file vừa tải, kéo **Mlogin** vào **Applications**.
2. Mở ứng dụng **Terminal**, dán dòng dưới rồi bấm Enter (chỉ cần làm một lần sau mỗi lần cài):

   ```
   xattr -dr com.apple.quarantine /Applications/Mlogin.app
   ```

3. Mở Mlogin, đăng nhập bằng email và mật khẩu được cấp.

## Cài trên Windows

Mở file vừa tải. Nếu Windows hiện bảng xanh "Windows protected your PC": bấm **More info** →
**Run anyway**. Mở Mlogin, đăng nhập bằng email và mật khẩu được cấp.

## Các lần sau

Không cần vào đây nữa: khi có bản mới, Mlogin hiện nút **Cập nhật** ngay trong app.

---

Kho này chỉ chứa file cài. Các file `.yml` và `.blockmap` trong mục Releases là để app tự cập
nhật, không cần tải.
