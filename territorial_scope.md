# territorial_scope.md

## Product
**MedRoute AI** - agent hội thoại tiếng Việt giúp bệnh nhân ngoại trú tại bệnh viện công tuyến tỉnh/trung ương ở Việt Nam mô tả triệu chứng, nhận gợi ý chuyên khoa phù hợp, chọn bác sĩ/slot khám, và được chuyển sang nhân viên khi AI không đủ tự tin.

---

## 1. Câu hỏi 1: User EU?

**Kết luận:** **KHÔNG áp dụng EU AI Act ở giai đoạn MVP / 12 tháng đầu.**

**Lý do:**
- Customer list hiện tại chỉ nhắm tới **bệnh viện công tuyến tỉnh và trung ương tại Việt Nam**, có khoa khám ngoại trú lớn và đang đầu tư chuyển đổi số.
- Target user trong PRD là **bệnh nhân phổ thông 25-   60 tuổi tại Việt Nam**, đến bệnh viện công tuyến tỉnh/trung ương để khám ngoại trú.
- Product scope 12 tháng đầu chỉ tập trung vào **3-5 bệnh viện pilot tại Việt Nam**, chưa có kế hoạch mở sang EU, chưa có đa ngôn ngữ, và chưa có native mobile app phục vụ thị trường quốc tế.

**EU exposure hiện tại:** Thấp.

**Điều kiện cần re-check EU AI Act sau này:**
- Có bệnh viện/đối tác tại EU dùng MedRoute;
- Cho phép bệnh nhân đang ở EU truy cập và nhận triage/routing;
- Mở rộng sang đa ngôn ngữ hoặc gia nhập mạng lưới bệnh viện quốc tế;
- Dùng dữ liệu người dùng EU để train/evaluate model.


---

## 2. Câu hỏi 2: Dữ liệu Việt Nam?

**Kết luận:** **PDPL/PDPD áp dụng. Cần đánh giá tác động xử lý dữ liệu cá nhân và đánh giá tác động chuyển dữ liệu ra nước ngoài nếu dùng API/model nước ngoài.**

### 5 loại dữ liệu cá nhân đang xử lý

1. **Thông tin định danh bệnh nhân:** họ tên, tuổi/năm sinh, giới tính, mã bệnh nhân hoặc số hồ sơ nếu tích hợp HIS.
2. **Thông tin liên hệ:** số điện thoại, email hoặc tài khoản đặt lịch.
3. **Dữ liệu sức khỏe / triệu chứng:** mô tả triệu chứng bằng tiếng Việt, red flag cấp cứu, transcript hội thoại, lý do phân khoa.
4. **Dữ liệu lịch khám:** chuyên khoa được gợi ý, bác sĩ được chọn, slot khám, trạng thái đặt lịch, trạng thái đến khám đúng slot.
5. **Correction signal / dữ liệu hành vi trong hệ thống:** bệnh nhân reject gợi ý, chọn “không đúng”, yêu cầu gặp nhân viên, đổi khoa trong 7 ngày, confirm booking, session length.

### Có chuyển dữ liệu ra nước ngoài không?

**Có khả năng CÓ trong giai đoạn 1**, vì PRD đang chọn **GPT-4o / OpenAI API** làm reasoning engine trong 6 tháng đầu. Nếu transcript triệu chứng, dữ liệu sức khỏe, hoặc booking context được gửi đến API/model đặt ngoài Việt Nam, đây là chuyển/xử lý dữ liệu cá nhân Việt Nam ra nước ngoài.

**Giai đoạn 2 giảm rủi ro hơn**, vì PRD dự kiến chuyển sang self-hosted Qwen/Llama và không dùng OpenAI API cho bệnh viện yêu cầu data residency. Tuy nhiên, vẫn cần kiểm tra GPU/cloud đặt ở đâu, nhà cung cấp hạ tầng là ai, và log/backup có rời khỏi Việt Nam không.

### Việc cần làm

- Lập **data inventory**: loại dữ liệu, mục đích xử lý, nơi lưu trữ, thời gian lưu, bên xử lý dữ liệu.
- Xin **consent rõ ràng** từ bệnh nhân cho việc log hội thoại, dùng dữ liệu để cải thiện sàng lọc, và chuyển dữ liệu nếu có.
- Tách dữ liệu: chỉ gửi tối thiểu triệu chứng cần thiết cho model; không gửi tên, SĐT, mã bệnh nhân nếu không cần.
- Hoàn thành Data Processing Impact Assessment cho xử lý dữ liệu cá nhân.
- Nếu dùng OpenAI/API nước ngoài: hoàn thành Cross-border Data Transfer Impact Assessment trước pilot thật.
- Với bệnh viện yêu cầu data residency: chỉ triển khai bằng self-hosted/on-prem hoặc cloud đặt tại Việt Nam.

---

## 3. Câu hỏi 3: Tăng rủi ro luật AI VN?

**Kết luận:** **Cao.**

**Lập luận:** MedRoute không chỉ là chatbot thông tin chung mà là AI patient-facing trong healthcare workflow. Hệ thống hỏi triệu chứng, phát hiện red flag, gợi ý chuyên khoa, chuyển transcript cho nhân viên, và ảnh hưởng đến việc bệnh nhân đi đến khoa nào. Dù PRD đã ghi rõ “không chẩn đoán bệnh” và có human override, một routing sai vẫn có thể làm bệnh nhân chờ sai khoa, chậm gặp bác sĩ phù hợp, hoặc bỏ lỡ dấu hiệu cấp cứu. Vì vậy, sản phẩm chạm vào dữ liệu sức khỏe, quyết định điều phối khám bệnh, workflow bệnh viện, và an toàn bệnh nhân — tất cả đều làm rủi ro pháp lý cao hơn chatbot thông thường.

**Mức rủi ro:**
- Healthcare / y tế: **Cao**
- Giáo dục: Không liên quan
- Tài chính: Không liên quan
- Tạo content nhầm lẫn: Trung bình, vì AI có thể diễn giải triệu chứng sai hoặc khiến bệnh nhân hiểu nhầm là chẩn đoán
- Rủi ro tổng thể theo luật AI VN: **Cao**

**Guardrails bắt buộc:**
- Không gọi kết quả là “chẩn đoán”, chỉ gọi là “gợi ý chuyên khoa”.
- Luôn hiển thị disclaimer: AI hỗ trợ điều phối, không thay thế bác sĩ.
- Safety rule layer chạy trước LLM cho red flag cấp cứu.
- Human escalate khi confidence thấp, khi user reject 2 lần, hoặc khi xuất hiện uncertainty.
- Log đầy đủ input → output → specialty recommendation → human override → final outcome.
- Bắt buộc bệnh nhân xác nhận trước khi booking.
- Định kỳ audit false routing và false escalation theo từng bệnh viện.

---

## 4. Lịch / 4 mốc deadline đưa vào Notion

| Deadline | Việc cần hoàn thành | Owner | Output |
|---|---|---|---|
| **10/05/2026** | Chốt territorial scope: chỉ Việt Nam trong 12 tháng đầu; ghi rõ điều kiện re-check EU AI Act | Product/Legal | `territorial_scope.md` bản v1 |
| **13/05/2026** | Hoàn thành data inventory: tên, SĐT, email, triệu chứng, vị trí/bệnh viện, lịch khám, transcript, correction signal | Product + Engineering | Data map + purpose + retention table |
| **17/05/2026** | Quyết định data hosting/model route: OpenAI API có lọc PII hay self-hosted/on-prem cho hospital data residency | Engineering + Legal | Vendor/data transfer decision memo |
| **24/05/2026** | Hoàn thành AI risk assessment cho healthcare routing: red flag, human handover, consent, logging, audit metric | Product + Clinical advisor | AI risk register + mitigation checklist |

---

## Final answer summary

- **EU AI Act:** Chưa áp dụng ở MVP vì user/customer/scope đều ở Việt Nam, chưa có EU user hoặc kế hoạch mở EU trong 12 tháng đầu.
- **Vietnam PDPL/PDPD:** Có áp dụng vì xử lý dữ liệu cá nhân và dữ liệu sức khỏe của bệnh nhân Việt Nam.
- **Cross-border transfer:** Có khả năng cần đánh giá nếu dùng OpenAI/GPT-4o API hoặc cloud/model nước ngoài.
- **Vietnam AI law risk:** Cao vì sản phẩm nằm trong healthcare workflow và có thể ảnh hưởng đến việc bệnh nhân được điều phối sang chuyên khoa nào.
