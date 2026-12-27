# Concept Bridge (Hospitality & Research)

Ứng dụng web AI theo mô hình **BYOK (Bring Your Own Key)** giúp sinh viên Quản trị Khách sạn và Nghiên cứu Khoa học chuyển hóa một khái niệm bất kỳ thành 3 góc nhìn thực chiến: **quy luật cốt lõi**, **ánh xạ đa ngành** và **câu hỏi phản biện**.

Đây là phiên bản MVP đầu tiên đặt nền móng cho hệ thống cầu nối kiến thức đa ngành cá nhân.

## Demo
- **Live App (Vercel):** https://concept-bridge-hospitality-q2xa.vercel.app/
- **Yêu cầu:** Tự nhập Gemini API Key cá nhân (lưu cục bộ trên trình duyệt qua `localStorage`, không gửi hay lưu trữ trên máy chủ/GitHub).

## Tính năng chính
- **Phân tích 3 thẻ cấu trúc cố định:**
  1. **Quy luật cốt lõi:** Cô đọng bản chất của khái niệm trong 1–2 câu.
  2. **Ánh xạ thực tế:** Tách gạch đầu dòng riêng cho từng lĩnh vực (Khách sạn, F&B, Kinh tế vi mô, Nghiên cứu...), nêu rõ cơ chế hoạt động và rủi ro áp dụng sai.
  3. **Câu hỏi phản biện:** Đặt câu hỏi dạng đánh đổi để rèn tư duy phản biện.
- **Định dạng ổn định (Dual-layer parsing):** Dùng Gemini Structured Outputs (`responseSchema` JSON) kết hợp cơ chế fallback tách khối văn bản và làm sạch Markdown/tiêu đề lặp.
- **Trải nghiệm nhập liệu mượt:** Hỗ trợ phím `Enter` để lưu key hoặc chạy phân tích, có xử lý bộ gõ tiếng Việt (`e.isComposing`).

## Công nghệ & Kiến trúc
- **Frontend:** HTML / CSS / Vanilla JavaScript (không cần build step)
- **AI Model:** Google Gemini API (`gemini-3.5-flash-lite`)
- **Lưu trữ khóa:** Client-side `localStorage` (`gemini_byok_key`)
- **Triển khai:** GitHub + Vercel (CI/CD tự động khi commit)

## Cách sử dụng
1. Truy cập link Vercel ở trên.
2. Dán Gemini API Key của bạn vào ô đầu tiên và bấm **Lưu key** (hoặc nhấn `Enter`).
3. Nhập một khái niệm (ví dụ: `chi phí cơ hội`, `giá động`, `hiệu ứng thùng gỗ`, `tính trễ thông tin`).
4. Bấm **Phân tích** (hoặc nhấn `Enter`) để xem kết quả trên 3 thẻ.
5. Có thể bấm **Xóa key** bất cứ lúc nào để dọn khóa khỏi trình duyệt.

## Lưu ý bảo mật
- Mã nguồn hoàn toàn không chứa API key.
- Khi demo hoặc chia sẻ màn hình công khai, nên dùng key riêng cho mục đích thử nghiệm và bấm **Xóa key** sau khi xong.
