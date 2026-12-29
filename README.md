# BẾP NHÀ AI

Ứng dụng web quản lý thực phẩm gia đình, gợi ý món ăn, lập thực đơn và danh sách mua sắm.

## Triển khai GitHub Pages (miễn phí)

1. Tạo một GitHub repository **Public**, ví dụ `bep-nha-ai`.
2. Upload toàn bộ nội dung trong thư mục này vào **root** của repository (đặc biệt `index.html` phải nằm ở root).
3. Mở repository → **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main`, folder `/(root)`, rồi nhấn **Save**.
6. Chờ GitHub Pages build xong. URL sẽ có dạng `https://<github-username>.github.io/bep-nha-ai/`.

## Lưu ý quan trọng về dữ liệu

- Đây là prototype frontend tĩnh. Dữ liệu được lưu trong LocalStorage của từng trình duyệt/thiết bị.
- Các thành viên chưa đồng bộ dữ liệu qua Internet; đăng nhập thật, backend và database chưa được triển khai.
- Không đưa dữ liệu gia đình thật hoặc thông tin nhạy cảm vào bản demo công khai.
- Repository Public nghĩa là mã nguồn công khai; không commit API keys, mật khẩu hay dữ liệu cá nhân.
- Không cần API key và không sử dụng dịch vụ API trả phí.
