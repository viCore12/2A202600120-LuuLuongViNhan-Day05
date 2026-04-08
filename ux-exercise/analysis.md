# Phân Tích 4 Paths — Feedback Thực Tế Từ Người Dùng
## Sản phẩm: MoMo — Moni AI Assistant (phân loại chi tiêu)

## 4 Paths

### Path 1: Khi AI đúng
- Giao dịch tại merchant có tên rõ ("cô bán bún bò", cửa hàng QR) → app tự phân loại đúng danh mục
- UI hiển thị badge danh mục ngay trong lịch sử giao dịch
- Nhắc hóa đơn định kỳ đúng hạn → được người dùng đánh giá tốt
- **Điểm mạnh nhất:** Khi context đủ rõ (tên merchant, loại QR), phân loại hoạt động trơn tru
- User quote: *"ứng dụng gợi ý xếp vào tiền đi chợ, giải trí... tiện lợi vô cùng."*

### Path 2: Khi AI không chắc 
- Chuyển tiền tự do (không ghi chú) → AI phân loại vào "Khác" hoặc im lặng không hỏi lại
- Không có UI "AI chưa chắc, bạn muốn xếp vào đâu?"
- Không có confidence indicator
- **Xử lý im lặng:** MoMo hướng dẫn người dùng "nhớ thêm ghi chú khi chuyển tiền" — tức là đẩy trách nhiệm về phía user thay vì AI chủ động hỏi lại

### Path 3: Khi AI sai 
- Khi AI phân loại nhầm, user phải tự vào từng giao dịch → sửa danh mục thủ công
- Không có "report sai" 1 tap, không có học từ correction
- Chatbot Moni khi hỏi ngoài phạm vi tài chính → trả lời chung chung hoặc lạc đề
- **Điểm gãy:** Không rõ bao nhiêu bước để sửa một giao dịch phân loại sai. Không có feedback loop — AI không học từ lần sửa của user để cải thiện lần sau

### Path 4: Khi mất tin 
- Giao dịch bị lỗi (rút tiền thất bại nhưng vẫn trừ tiền) → chatbot/AI không giải quyết được → user bị loop giữa app và tổng đài
- Tổng đài không nghe máy 2 ngày
- Fallback "gọi hotline 1900545441" khó tìm trong app
- **Review App Store:** *"Gọi lên tổng đài không ai nghe 2 ngày trời... kêu 5 ngày. Không thể thông cảm nổi."* — Khi AI không giải quyết được, không có exit rõ ràng sang human support

---

## Path yếu nhất: Path 3 + Path 4
- Khi AI sai, recovery flow không rõ số bước, không có "report sai" nhanh
- Không có feedback loop — user sửa nhưng AI không học, không cải thiện
- Khi vấn đề nghiêm trọng (lỗi giao dịch), không có exit/escalation rõ ràng sang human support

---

## Gap Thực Tế vs Kỳ Vọng
- **Kỳ vọng từ UI/marketing:** AI phân loại tự động, thông minh, tiện lợi
- **Thực tế:** AI hoạt động tốt khi có đủ context (merchant rõ, QR), nhưng các edge case (chuyển tiền không ghi chú, giao dịch lỗi) thường bị tag sai hoặc không tag
- **Gap lớn nhất:** Không có cơ chế confidence indicator + không có feedback loop học từ user correction → user không biết AI có học không, dần mất niềm tin vào báo cáo tự động

---

## Sketch / As-is vs To-be

**As-is:**
> Giao dịch → AI auto-tag → user thấy kết quả → nếu sai: vào sửa thủ công nhiều bước → AI không ghi nhận

**To-be:**
> Giao dịch → AI auto-tag → nếu confidence thấp: hiện *"Bạn muốn phân loại giao dịch này không?"*
> → user chọn category → AI ghi nhận correction → hiện *"Đã học, lần sau sẽ chính xác hơn"*
> Nếu lỗi giao dịch nghiêm trọng → chatbot nhận diện giới hạn → hiện rõ nút *"Kết nối CSKH ngay"* thay vì loop lại