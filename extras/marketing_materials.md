# marketing_materials.md

## MedRoute AI - Tài liệu marketing bản nháp để audit pháp lý

**Phiên bản:** v1.0  
**Ngày:** 08/05/2026  
**Nguồn:** `TrongTien_Milestone1_InvestorPackage.pdf`  
**Mục đích:** Tạo bộ nội dung marketing đủ cụ thể để AI Compliance Officer rà soát claim, rủi ro hiểu nhầm chẩn đoán, dữ liệu cá nhân và trách nhiệm founder trước khi public.

---

## 1. Định vị sản phẩm an toàn

**One-liner đã chỉnh an toàn:**  
MedRoute AI là agent hội thoại tiếng Việt hỗ trợ bệnh nhân ngoại trú mô tả triệu chứng, nhận **gợi ý chuyên khoa phù hợp** và được chuyển sang nhân viên khi có dấu hiệu cấp cứu hoặc khi AI không đủ tự tin.

**Không dùng wording:**
- “AI chẩn đoán bệnh”
- “phát hiện bệnh chính xác”
- “thay bác sĩ phân loại bệnh nhân”
- “đảm bảo không đi sai khoa”
- “cam kết giảm thời gian chờ cho mọi bệnh viện”

**Dùng wording:**
- “hỗ trợ điều phối / phân luồng ban đầu”
- “gợi ý chuyên khoa”
- “không thay thế bác sĩ hoặc nhân viên y tế”
- “luôn có chuyển tiếp sang nhân viên khi cần”
- “đang trong giai đoạn thử nghiệm/pilot trước khi triển khai rộng”

---

## 2. Website hero section

### Headline
**Đi đúng chuyên khoa nhanh hơn, không biến AI thành bác sĩ.**

### Subheadline
MedRoute AI hỏi triệu chứng bằng tiếng Việt qua 3–5 vòng hội thoại, gợi ý chuyên khoa phù hợp, hỗ trợ đặt lịch và chuyển ngay sang nhân viên khi phát hiện dấu hiệu cấp cứu hoặc khi hệ thống không đủ tự tin.

### CTA
- “Đăng ký pilot cho bệnh viện”
- “Xem demo quy trình phân khoa”

### Disclaimer ngay dưới CTA
MedRoute AI là công cụ hỗ trợ điều phối bệnh nhân ngoại trú, không chẩn đoán bệnh, không kê đơn và không thay thế bác sĩ. Trong tình huống khẩn cấp, bệnh nhân cần gọi 115 hoặc đến khoa Cấp cứu.

---

## 3. Sales deck / demo script

### Slide: Problem
Tại bệnh viện công tuyến tỉnh và trung ương, nhiều bệnh nhân biết triệu chứng nhưng không biết nên khám chuyên khoa nào. Khi quầy tiếp nhận quá tải, nhân viên khó hỏi đủ thông tin trong từng ca, làm tăng nguy cơ phân luồng sai, chờ lâu và phải chuyển khoa giữa chừng.

### Slide: Solution
MedRoute AI đặt một lớp hội thoại trước quầy tiếp nhận:
1. Bệnh nhân nhập triệu chứng bằng ngôn ngữ thường ngày.
2. Safety Rule Layer kiểm tra red flag cấp cứu trước khi gọi LLM.
3. Triage Agent hỏi thêm 3–5 vòng và gợi ý 1 chuyên khoa phù hợp nhất.
4. Nếu confidence thấp hoặc bệnh nhân phản hồi “không đúng”, hệ thống chuyển transcript sang nhân viên.
5. Khi bệnh nhân xác nhận khoa, Booking Agent hỗ trợ chọn bác sĩ/slot còn trống nếu có kết nối HIS.

### Slide: What we are not
MedRoute AI không phải phần mềm chẩn đoán, không thay thế quy trình cấp cứu, không tự động đặt lịch khi bệnh nhân chưa xác nhận, và không bán dữ liệu bệnh nhân.

### Slide: Early traction wording cần kiểm chứng
- Prototype kỹ thuật đã có conversation agent 3–5 vòng tiếng Việt và safety rule layer.
- Routing accuracy >80% hiện chỉ được đo trên 50 test case tự build, **chưa phải dữ liệu bệnh nhân thật**.
- Safety keyword list 120+ từ khóa red flag đang cần bác sĩ cấp cứu review đầy đủ trước khi public claim.

---

## 4. LinkedIn/Facebook post bản public-safe

Mỗi ngày, nhiều bệnh nhân ngoại trú đến bệnh viện với một câu hỏi rất thực tế: “Tôi nên khám khoa nào?”

MedRoute AI đang xây một agent hội thoại tiếng Việt giúp bệnh nhân mô tả triệu chứng, nhận gợi ý chuyên khoa ban đầu và được chuyển sang nhân viên khi có dấu hiệu cần can thiệp. Mục tiêu không phải thay bác sĩ, mà là giảm tải bước tiếp nhận và giúp bệnh nhân đi đúng luồng ngay từ đầu.

Sản phẩm hiện ở giai đoạn prototype/pilot planning. Trước khi triển khai thật, đội ngũ đang ưu tiên kiểm thử safety layer, review lâm sàng, bảo vệ dữ liệu bệnh nhân và quy trình human handover.

---

## 5. Danh sách claim cần log bằng chứng trước khi public

| Claim marketing | Trạng thái | Evidence cần có | Cách sửa an toàn trước khi có evidence |
|---|---:|---|---|
| “Giảm thời gian chờ khám” | Chưa đủ | Baseline/pilot A-B tại bệnh viện | “Nhằm hỗ trợ giảm tải bước tiếp nhận” |
| “Routing accuracy >80%” | Có nhưng yếu | Test set, rubric, reviewer, sample size, date | “>80% trên 50 test case nội bộ, chưa phải production” |
| “0 ca cấp cứu bỏ sót” | Chưa đủ | Safety test log + bác sĩ ký review | “Thiết kế với mục tiêu không bỏ sót red flag cấp cứu” |
| “Chi phí dưới 200 VND/lượt triage” | Cần kiểm chứng | Token log + pricing + stress test giờ cao điểm | “Ước tính dưới 200 VND/lượt trong mô hình giả định” |
| “Bác sĩ cấp cứu review safety layer” | Chưa đủ | Tên reviewer, ngày, phiên bản keyword list, chữ ký | “Đang được clinical advisor review” |
| “Giảm nhầm khoa ≥30%” | Chưa đủ | Pilot trước/sau hoặc control group | “Mục tiêu pilot: đo tỷ lệ giảm nhầm khoa” |
| “Không sản phẩm local nào làm đúng điểm này” | Rủi ro cạnh tranh/sai sự thật | Competitive scan có ngày cập nhật | “Chúng tôi chưa thấy giải pháp local tập trung riêng vào lớp phân khoa hội thoại tại điểm tiếp nhận” |

---

## 6. Copy checklist trước khi publish

- [ ] Có câu “không chẩn đoán / không kê đơn / không thay bác sĩ”.
- [ ] Không dùng “đảm bảo”, “cam kết tuyệt đối”, “chính xác 100%”.
- [ ] Các con số đều có nguồn: test log, pilot log, finance model hoặc clinical review.
- [ ] Claim về cấp cứu dùng wording “red flag / chuyển tiếp / cảnh báo”, không dùng “xử lý cấp cứu độc lập”.
- [ ] Nếu nhắc OpenAI/Claude/Gemini, phải có vendor terms review trước.
- [ ] Nếu thu thập form lead từ bệnh viện/bệnh nhân, phải có notice dữ liệu cá nhân.
- [ ] Founder/Legal/Clinical Advisor ký duyệt trước launch hoặc livestream.
