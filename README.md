# ☀ Morning Career Brief

Mỗi sáng phải tự dò email thông báo việc làm, soạn lại CV cho từng chỗ ứng tuyển, rồi quên mất đã nộp đâu rồi — **app Windows miễn phí** này làm giúp bạn ba việc đó, chạy ngay trên máy, không cần đăng ký, không gửi dữ liệu đi đâu nếu bạn không bật AI.

### [⬇ TẢI VỀ](https://github.com/hoangdaohuy/MorningCareerBrief/releases/latest) · Windows 10/11 · miễn phí · không cần đăng ký

![Chạy thử: nhập 3 thông tin, kéo CV cũ vào, xem bản tin](anh/demo.gif)

▶️ **Video giới thiệu có lời giải thích:** [xem trên LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7542446665958572032/) (có bình luận), hoặc [tải trực tiếp từ repo này](video/gioi-thieu.mp4) nếu không mở được LinkedIn. *(App thật chạy với dữ liệu giả định; phần "bản tin nhà máy" trong video là ý tưởng, chưa có trong app.)*

## Cài trong 4 bước — hoặc không cần cài
1. Tải tệp `MorningCareerBrief-1.0.0.zip` ở trang [Releases](https://github.com/hoangdaohuy/MorningCareerBrief/releases/latest).
2. Chuột phải vào tệp, chọn **Extract All** (Giải nén).
3. Mở `MorningCareerBrief-Setup.exe`.
4. Windows báo "Windows protected your PC" vì app **chưa ký số**: đối chiếu SHA-256 ghi ở trang Releases, nếu khớp và bạn đồng ý thì bấm **More info → Run anyway**.

**Máy công ty chặn cài đặt, không có quyền admin?** Tải `MorningCareerBrief-Portable.zip` ở cùng trang Releases, giải nén ra (để nguyên cả thư mục, ví dụ để ở Desktop) rồi mở `MorningCareerBrief.exe` chạy luôn — giống hệt kiểu bạn hay tải **Unikey bản portable** về dùng khi máy công ty chặn cài đặt: không cần cài, không cần admin, không ghi gì vào Registry, IT không thấy là "cài phần mềm". Lưu ý: đừng tách file `.exe` ra khỏi thư mục `_internal` đi kèm — hai cái phải nằm chung một chỗ mới chạy được.

Dù chọn cách nào, hãy xin phép IT trước khi dùng trên máy công ty. Hướng dẫn đầy đủ: [HUONG-DAN.md](HUONG-DAN.md).

## Làm được gì
Phần mềm tìm việc làm, tạo CV online miễn phí và theo dõi đơn ứng tuyển — gộp chung trong một app Windows, không cần dùng nhiều trang web hay file Excel riêng lẻ.

| | |
|---|---|
| ☀ **Bản tin sáng hoặc tối:** tin nghề, việc làm, việc cần làm, thư cần xử lý | <img src="anh/1-ban-tin.png" width="420" alt="Bản tin sáng"> |
| 📄 **Tạo CV (mẫu CV xin việc):** tự điền từ CV cũ, 5 mẫu, xuất Word và PDF | <img src="anh/3-cvmake.png" width="420" alt="Tạo CV"> |
| 📋 **Theo dõi đơn ứng tuyển:** ngày nhắc, xuất Excel (CSV) | <img src="anh/4-board.png" width="420" alt="Theo dõi ứng tuyển"> |
| 🔎 **Tìm việc làm nhanh:** mở các trang tuyển dụng với vị trí đã điền | <img src="anh/2-jobs.png" width="420" alt="Việc làm"> |

Ngoài ra: so từ khoá CV với tin tuyển dụng, nháp thư ứng tuyển, gợi ý trả lời thư (cần AI), soạn bài đăng.

## 🧰 Không được cài app? Dùng vài dòng lệnh PowerShell
Công ty đã cho dùng Copilot, Gemini, ChatGPT hoặc Claude thì bạn tự làm bản tin được: **[xem hướng dẫn](cong-cu/README.md)**. Không cần quyền admin. Hỏi IT trước khi dùng trên máy công ty.

## Dữ liệu của bạn đi đâu?
- CV và dữ liệu lưu trên máy bạn.
- Đọc thư là tuỳ chọn, hiện chỉ hỗ trợ **Gmail cá nhân**, bằng mật khẩu ứng dụng của Google (bạn thu hồi được bất cứ lúc nào).
- AI là tuỳ chọn. Khi bật, nội dung liên quan được gửi sang nhà cung cấp AI. Đừng đưa tài liệu mật hay thư công ty vào.
- App không tự đăng bài, không tự nộp đơn.
- Chi tiết: [PRIVACY.md](PRIVACY.md)

## Giới hạn (nói trước)
- Tự điền từ CV cũ là đoán, cần soát lại. Không đọc được CV dạng ảnh.
- So CV chỉ đếm từ khoá, không phải khả năng trúng tuyển.
- Việc làm vào bản tin qua email thông báo bạn đăng ký; app không tự lấy tin từ trang tuyển dụng.
- Mã nguồn của app chưa công khai.

## Góp một tay (không cần biết lập trình)
- 🐞 [Báo lỗi hoặc đề xuất](https://github.com/hoangdaohuy/MorningCareerBrief/issues): một câu là đủ, mình đọc và trả lời tất cả.
- 💬 [Hỏi đáp, khoe cách bạn dùng](https://github.com/hoangdaohuy/MorningCareerBrief/discussions)
- ✍️ Sửa câu lệnh bản tin cho nghề của bạn rồi gửi lại.
- ⭐ Thấy có ích thì bấm Star, hoặc gửi trang này cho một người đang tìm việc.

Đừng dán CV thật, email hay số điện thoại vào Issues và Discussions.

---
*Free Windows app for job seekers in Vietnam: daily job brief, CV builder, application tracker, post drafting. UI in Vietnamese. Independent project, not affiliated with LinkedIn, Google, Anthropic, OpenAI, Microsoft, Meta or any job board.*

*Kostenlose Windows-App für Jobsuche, Lebenslauf-Erstellung und Bewerbungsverfolgung. Die Benutzeroberfläche ist ausschließlich auf Vietnamesisch.*

*Application Windows gratuite pour la recherche d'emploi, la création de CV et le suivi des candidatures. Interface uniquement en vietnamien.*

*កម្មវិធី Windows ឥតគិតថ្លៃសម្រាប់ស្វែងរកការងារ បង្កើត CV និងតាមដានពាក្យសុំការងារ។ ចំណុចប្រទាក់ប្រើប្រាស់ជាភាសាវៀតណាមតែប៉ុណ្ណោះ។ (bản dịch Khmer bằng AI, chưa có người bản xứ kiểm tra lại)*
