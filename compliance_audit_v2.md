# compliance_audit_v2.md

## MedRoute AI - Compliance Audit v2

**Phiên bản:** v2.0  
**Ngày:** 08/05/2026  
**Nguồn đầu vào:**
- `TrongTien_Milestone1_InvestorPackage.pdf`
- `marketing_materials.md`
- `data_flow.md`
- `territorial_scope.md`
- `document_trail.md`

**Vai trò audit:** AI Compliance Officer cho startup AI Việt Nam.  
**Mục tiêu:** Tìm vi phạm pháp lý tiềm tàng trước pilot/public marketing, ưu tiên các rủi ro có thể khiến founder không chứng minh được “đã thẩm định”.

---

## 0. Kết luận nhanh

**Mức rủi ro tổng thể:** **CAO**

**Lý do:** MedRoute AI là hệ thống AI patient-facing trong lĩnh vực y tế, xử lý dữ liệu triệu chứng và booking, có safety layer cấp cứu, gợi ý chuyên khoa và có khả năng gửi dữ liệu sang LLM vendor nước ngoài ở giai đoạn 1. Dù sản phẩm tự định vị là “routing/điều phối, không chẩn đoán”, user vẫn có thể hiểu nhầm gợi ý chuyên khoa là nhận định y khoa nếu wording, UI và handover không đủ rõ.

**TOP 1 ưu tiên trong 1 tuần:**  
Hoàn thành **DPIA/CTIA + Data Transfer Decision Memo** trước khi dùng dữ liệu bệnh nhân thật với LLM API nước ngoài.

---

## 1. Bảng tổng hợp vi phạm/rủi ro

| # | Vi phạm/rủi ro | Luật áp dụng | Mức độ | Deadline | Owner |
|---:|---|---|---|---|---|
| 1 | Claim “AI triage / gợi đúng chuyên khoa” có thể bị hiểu là chẩn đoán hoặc quyết định y khoa | BLHS, Luật AI VN, Luật KCB | Cao | 7 ngày | Founder + Clinical Advisor |
| 2 | Claim “0 ca cấp cứu bỏ sót” / “Safety layer cấp cứu” chưa đủ hồ sơ kiểm thử | Luật AI VN, BLHS | Cao | 7 ngày | Founder + Clinical Advisor |
| 3 | Claim “routing accuracy >80%” dựa trên 50 test case tự build, dễ bị xem là quảng cáo gây nhầm lẫn | Luật AI VN, Luật quảng cáo/marketing nội bộ | Trung bình-Cao | 7 ngày | Product Owner |
| 4 | Xử lý transcript triệu chứng, lịch khám, correction signal mà chưa có consent/notice đủ rõ | PDPL/PDPD | Cao | 5 ngày | Product + Legal |
| 5 | Gửi dữ liệu sức khỏe sang OpenAI/Claude/Gemini mà chưa có hồ sơ đánh giá chuyển dữ liệu xuyên biên giới | PDPL/PDPD | Cao | 7 ngày | Engineering + Legal |
| 6 | Chưa lập hồ sơ phân loại AI rủi ro cao/trung bình và hồ sơ kỹ thuật tương ứng | Luật AI VN | Cao | 10 ngày | Founder + Engineering |
| 7 | Vendor terms chưa chứng minh được không dùng dữ liệu bệnh nhân để train/retention ngoài mục đích | PDPL/PDPD, contract/vendor risk | Cao | 7 ngày | Engineering + Legal |
| 8 | Escalation dashboard gửi transcript cho nhân viên nhưng chưa có RBAC/access log rõ ràng | PDPL/PDPD, cybersecurity | Trung bình-Cao | 14 ngày | Engineering |
| 9 | Data flywheel/fine-tune dùng correction signal sức khỏe khi chưa có opt-in riêng | PDPL/PDPD, Luật AI VN | Cao | 14 ngày | Product + Legal |

---

## 2. Vi phạm 1 - Claim “AI triage / gợi đúng chuyên khoa” có thể bị hiểu là chẩn đoán

**Luật áp dụng:** Luật AI VN / Luật KCB / BLHS risk nếu hậu quả nghiêm trọng.  
**Điều liên quan:** Luật AI VN Điều 9, Điều 10, Điều 11, Điều 14; nhóm healthcare cần quản lý rủi ro chặt hơn.  
**Bằng chứng trong sản phẩm:** Marketing/pitch mô tả agent hỏi triệu chứng, gợi ý chuyên khoa, hỗ trợ booking. User có thể coi output là quyết định y tế nếu UI không nhấn mạnh “gợi ý”.

**Pattern không an toàn:**
> “AI Triage Agent giúp bệnh nhân đến đúng khoa.”

**Vì sao nguy hiểm:** Từ “triage” trong ngữ cảnh y tế có thể bị hiểu là phân loại y khoa. Nếu AI routing sai và bệnh nhân chậm gặp bác sĩ, founder phải chứng minh sản phẩm chỉ hỗ trợ điều phối, có human override, có disclaimer, có audit log và có safety layer.

**Hành động sửa trong 1 tuần:**
- Đổi toàn bộ wording public từ “triage” sang “hỗ trợ điều phối / gợi ý chuyên khoa ban đầu”.
- UI phải có disclaimer cố định: “Không chẩn đoán, không thay thế bác sĩ”.
- Mỗi output phải có nút “Tôi muốn gặp nhân viên”.
- Lưu `routing_audit_log`: symptom_summary, suggested_specialty, confidence, final_human_outcome.

**Deadline:** 15/05/2026.

---

## 3. Vi phạm 2 - Claim “0 ca cấp cứu bỏ sót” chưa đủ hồ sơ kiểm thử

**Luật áp dụng:** Luật AI VN / BLHS risk nếu có thiệt hại sức khỏe.  
**Điều liên quan:** Luật AI VN Điều 12 về xử lý sự cố; Điều 14 về quản lý hệ thống rủi ro cao và can thiệp con người.

**Bằng chứng:** Investor package nêu KPI “0 ca cấp cứu cho phép bỏ sót” và safety keyword list 120+ red flag đang được bác sĩ review sơ bộ.

**Pattern không an toàn:**
> “0 ca cấp cứu bỏ sót.”

**Sửa thành:**
> “Mục tiêu safety: mọi red flag đã định nghĩa phải được phát hiện và chuyển sang nhân viên/cấp cứu; kết quả sẽ được đo trong pilot bằng red_flag_test_log.”

**Hành động sửa trong 1 tuần:**
- Tạo `red_flag_test_log.md` với 120 keyword, test case, expected action, pass/fail.
- Bác sĩ cấp cứu ký review version 1.0 trước pilot.
- Tạo incident severity: S0 = possible missed emergency.
- Cài rule: red flag chạy trước LLM, không cho LLM override.

**Deadline:** 15/05/2026.

---

## 4. Vi phạm 3 - Claim “routing accuracy >80%” dễ gây hiểu nhầm

**Luật áp dụng:** Luật AI VN Điều 11 minh bạch; rủi ro quảng cáo sai/gây nhầm lẫn.  
**Bằng chứng:** Package ghi “Routing accuracy >80% trên 50 test case tự build với GPT-4o”, nhưng chưa có user thật và chưa có clinical review đầy đủ.

**Pattern nguy hiểm:**
> “Routing accuracy >80%.”

**Sửa thành:**
> “Trong test nội bộ 50 ca mô phỏng, prototype đạt >80% theo rubric tự xây; chưa đại diện cho môi trường bệnh viện thật.”

**Hành động sửa trong 1 tuần:**
- Tạo `ai_claim_test_log.md`.
- Mỗi claim số phải có: dataset, ngày test, model version, prompt version, expected output, reviewer, pass/fail.
- Không dùng claim này trên website cho tới khi có pilot thật hoặc clinical validation.

**Deadline:** 15/05/2026.

---

## 5. Vi phạm 4 - Consent/notice chưa đủ rõ cho dữ liệu sức khỏe

**Luật áp dụng:** PDPL/PDPD.  
**Điều liên quan:** PDPL Điều 4 về quyền được biết, đồng ý/không đồng ý, rút lại đồng ý, xem/sửa/xóa/hạn chế xử lý; Điều 37 về trách nhiệm bên kiểm soát/xử lý dữ liệu.

**Bằng chứng từ data flow:** Hệ thống thu thập triệu chứng, transcript, red flag, gợi ý khoa, booking data, correction signal và technical logs.

**Rủi ro:** Nếu bệnh nhân chỉ nghĩ “đang chat lấy số khám” nhưng dữ liệu được lưu để audit/fine-tune, việc xử lý có thể vượt quá kỳ vọng của chủ thể dữ liệu.

**Hành động sửa trong 1 tuần:**
- Consent screen 2 tầng:
  1. Consent bắt buộc cho xử lý để điều phối/booking.
  2. Consent riêng cho dùng dữ liệu đã khử định danh nhằm cải thiện model.
- Lưu `consent_log`: session_id, notice_version, timestamp, lựa chọn.
- Có nút “Không dùng AI, gặp nhân viên”.
- Có cơ chế yêu cầu xóa/sửa/hạn chế xử lý.

**Deadline:** 13/05/2026.

---

## 6. Vi phạm 5 - Cross-border transfer sang LLM vendor

**Luật áp dụng:** PDPL/PDPD.  
**Điều liên quan:** PDPL Điều 20 về chuyển dữ liệu cá nhân xuyên biên giới; Điều 22 về cập nhật hồ sơ đánh giá tác động; Điều 23 về thông báo vi phạm.

**Bằng chứng:** PRD/package chọn GPT-4o/OpenAI ở giai đoạn 1; financial model tính LLM API vendor, data flow có node `LLM Vendor/API giai đoạn 1`.

**Rủi ro:** Gửi transcript triệu chứng hoặc patient context tới vendor nước ngoài có thể được xem là chuyển dữ liệu cá nhân xuyên biên giới, đặc biệt nếu có dữ liệu sức khỏe hoặc định danh.

**Hành động sửa trong 1 tuần:**
- Làm `vendor_transfer_decision_memo.md`.
- Không gửi tên, SĐT, email, mã bệnh nhân, CCCD/BHYT vào LLM.
- Chỉ gửi symptom summary tối thiểu.
- Ghi `vendor_transfer_log`: vendor, fields sent, region, retention, DPA status.
- Với bệnh viện yêu cầu data residency: chỉ dùng self-host/on-prem hoặc cloud tại Việt Nam.

**Deadline:** 15/05/2026.

---

## 7. Vi phạm 6 - Chưa lập hồ sơ phân loại AI rủi ro

**Luật áp dụng:** Luật AI VN.  
**Điều liên quan:** Điều 9 phân loại rủi ro; Điều 10 tự phân loại/thông báo; Điều 13 đánh giá sự phù hợp với hệ thống rủi ro cao; Điều 14 quản lý hệ thống AI rủi ro cao.

**Phân loại đề xuất:** **Rủi ro cao** hoặc tối thiểu “rủi ro cao cần xin hướng dẫn”, vì hệ thống dùng trong healthcare workflow và có thể ảnh hưởng đến sức khỏe nếu routing sai.

**Hành động sửa trong 1 tuần:**
- Tạo `ai_classification_dossier.md` gồm:
  - mục đích sử dụng;
  - user affected;
  - dữ liệu input chính;
  - output;
  - mức rủi ro;
  - human oversight;
  - safety rule layer;
  - incident process;
  - transparency notice.
- Chuẩn bị hồ sơ kỹ thuật: prompt version, model version, safety rules, evaluation logs.
- Nếu chưa chắc classification: ghi action “xin ý kiến legal/regulator trước pilot bệnh nhân thật”.

**Deadline:** 18/05/2026.

---

## 8. Vi phạm 7 - Vendor terms chưa được review

**Luật áp dụng:** PDPL/PDPD, contract risk, vendor risk.  
**Điều liên quan:** PDPL Điều 37 yêu cầu lựa chọn bên xử lý dữ liệu phù hợp, hợp đồng/thỏa thuận xử lý dữ liệu và biện pháp bảo vệ dữ liệu.

**Rủi ro:** Nếu OpenAI/Claude/Gemini hoặc cloud vendor giữ log, dùng dữ liệu để train, lưu ngoài region, hoặc không cam kết delete, MedRoute không thể chứng minh đã chọn vendor phù hợp cho dữ liệu sức khỏe.

**Hành động sửa trong 1 tuần:**
- Tạo `vendor_terms_review.md` cho từng vendor:
  - data used for training? yes/no;
  - retention duration;
  - region;
  - DPA available?;
  - healthcare/sensitive data allowed?;
  - subprocessor list;
  - deletion/export support;
  - breach notification.
- Nếu vendor không đạt: chỉ dùng synthetic/mock data hoặc self-host.

**Deadline:** 15/05/2026.

---

## 9. Vi phạm 8 - Escalation dashboard thiếu kiểm soát truy cập

**Luật áp dụng:** PDPL/PDPD, cybersecurity.  
**Bằng chứng:** Data flow chuyển transcript + lý do escalate sang dashboard nhân viên.

**Rủi ro:** Transcript triệu chứng là dữ liệu sức khỏe. Nếu mọi nhân viên đều xem được mọi transcript, rủi ro lộ dữ liệu và truy cập vượt quyền rất cao.

**Hành động sửa:**
- RBAC theo role: receptionist, clinical advisor, admin.
- Access log: staff_id, session_id, fields_viewed, timestamp.
- Mask PII mặc định, chỉ reveal khi cần booking.
- Auto-expire transcript view sau ca xử lý.

**Deadline:** 22/05/2026.

---

## 10. Vi phạm 9 - Data flywheel/fine-tune dùng correction signal chưa có opt-in riêng

**Luật áp dụng:** PDPL/PDPD, Luật AI VN về quản trị dữ liệu.  
**Bằng chứng:** Package nhấn mạnh data flywheel: mỗi hội thoại tạo correction signal để fine-tune model riêng.

**Rủi ro:** Dữ liệu dùng để phục vụ ca khám ban đầu không đồng nghĩa được phép dùng để huấn luyện/cải thiện model, nhất là dữ liệu sức khỏe.

**Hành động sửa:**
- Tách mục đích “routing/booking” và “model improvement”.
- Chỉ dùng data đã pseudonymized/anonymized.
- Có opt-out.
- Không đưa raw transcript vào fine-tuning dataset nếu chưa qua de-identification.
- Tạo `training_data_lineage_log`.

**Deadline:** 22/05/2026.

---

## 11. Kế hoạch hành động 1 tuần

| Ngày | Hành động | Output |
|---|---|---|
| Day 1 | Freeze marketing copy an toàn; sửa wording “triage/chẩn đoán/đảm bảo” | `marketing_materials.md` v1.1 |
| Day 2 | Chốt data inventory + consent screen | `consent_notice_v1.md`, `data_flow.md` v1.1 |
| Day 3 | Vendor review OpenAI/Claude/Gemini + quyết định có gửi data thật không | `vendor_terms_review.md` |
| Day 4 | Lập DPIA/CTIA bản v1 | `dpia_ctia_medroute.md` |
| Day 5 | Lập AI classification dossier + safety test log | `ai_classification_dossier.md`, `red_flag_test_log.md` |
| Day 6 | Review với clinical advisor + legal | Comment/sign-off |
| Day 7 | Founder ký release gate trước pilot | `compliance_audit_v2.md` signed |

---

## 12. Release gate trước khi demo/pilot

Không public demo/pilot với bệnh nhân thật nếu thiếu một trong các mục sau:

- `marketing_approval_log.md`
- `ai_claim_test_log.md`
- `red_flag_test_log.md`
- `vendor_terms_review.md`
- `dpia_ctia_medroute.md`
- `ai_classification_dossier.md`
- `consent_log` hoạt động trong staging
- `routing_audit_log` hoạt động trong staging
- RBAC dashboard + access log
- Incident playbook cho missed emergency / data breach / LLM outage

---

## 13. Bản sửa wording bắt buộc

| Cũ | Mới an toàn |
|---|---|
| AI Triage Agent | AI hỗ trợ điều phối chuyên khoa ban đầu |
| Gợi đúng chuyên khoa | Gợi ý chuyên khoa phù hợp để bệnh nhân/nhân viên xác nhận |
| 0 ca cấp cứu bỏ sót | Mục tiêu safety: red flag đã định nghĩa được chuyển sang quy trình cấp cứu/human handover |
| Routing accuracy >80% | >80% trên 50 test case nội bộ; chưa đại diện production |
| Giảm nhầm khoa ≥30% | Mục tiêu pilot: đo tỷ lệ giảm nhầm khoa so với baseline |
| Bác sĩ review safety layer | Safety layer chỉ được claim đã review sau khi có biên bản/chữ ký |

---

## 14. Kết luận founder-protection

Nếu có sự cố, câu hỏi của cơ quan điều tra/đối tác/bệnh viện sẽ không phải “AI có hoàn hảo không?”, mà là: **founder có biết rủi ro và đã làm gì để giảm rủi ro trước khi đưa ra thị trường?**

Bộ hồ sơ tối thiểu để trả lời câu hỏi đó gồm:
1. `marketing_materials.md` + `marketing_approval_log.md`
2. `data_flow.md`
3. `dpia_ctia_medroute.md`
4. `vendor_terms_review.md`
5. `ai_classification_dossier.md`
6. `ai_claim_test_log.md`
7. `red_flag_test_log.md`
8. `incident_playbook.md`
