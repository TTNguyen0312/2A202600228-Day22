# data_flow.md

## MedRoute AI - Sơ đồ luồng dữ liệu phục vụ compliance audit

**Phiên bản:** v1.0  
**Ngày:** 08/05/2026  
**Nguồn:** `TrongTien_Milestone1_InvestorPackage.pdf`, `submission.md`, `submission_v2.md`  
**Mục đích:** Mô tả các điểm thu thập, xử lý, lưu trữ, chuyển giao và xoá dữ liệu để audit theo PDPL/PDPD, Luật AI Việt Nam và hồ sơ founder-protection.

---

## 1. Mermaid diagram

```mermaid
flowchart TD
    A[Patient / Bệnh nhân] -->|Tên, SĐT/email tùy pilot, tuổi, giới tính, triệu chứng tự nhập| B[MedRoute Web/App/Tablet UI]
    B --> C[Consent + Privacy Notice]
    C -->|Nếu đồng ý| D[Input Validator + PII Minimizer]
    C -->|Không đồng ý| Z[Không dùng AI / gặp nhân viên]

    D --> E[Safety Rule Layer]
    E -->|Red flag: đau ngực dữ dội, khó thở cấp, liệt, mất ý thức...| F[Emergency Escalation Screen + gọi 115 / khoa Cấp cứu]
    E -->|Không có red flag rõ| G[Triage Agent LLM]

    G -->|Gửi symptom summary tối thiểu, không gửi tên/SĐT nếu không cần| H[LLM Vendor/API giai đoạn 1]
    H -->|Câu hỏi tiếp theo / gợi ý chuyên khoa / confidence| G

    G --> I[Specialty Classifier]
    I -->|Confidence >= 70%| J[Recommendation Screen: 1 chuyên khoa phù hợp]
    I -->|Confidence < 70% hoặc uncertainty| K[Escalation Dashboard cho nhân viên]

    J -->|Bệnh nhân chọn Đúng rồi| L[Booking Agent]
    J -->|Không đúng 2 lần / muốn gặp nhân viên| K

    L -->|Đọc bác sĩ + slot| M[Hospital HIS / Doctor Schedule]
    M -->|Slot real-time| L
    L -->|User xác nhận| N[Appointment Record]

    B --> O[(MedRoute Operational DB)]
    G --> O
    I --> O
    K --> O
    N --> O

    O --> P[Audit Log: input/output/confidence/escalation/final outcome]
    O --> Q[Correction Signal Store]
    Q -->|Dữ liệu đã khử định danh / được phép dùng| R[Monthly Evaluation/Fine-tuning Dataset]
    R --> S[Self-hosted Qwen/Llama giai đoạn 2]

    O --> T[Retention + Deletion Job]
    T --> U[Delete / anonymize theo policy và yêu cầu chủ thể dữ liệu]
```

---

## 2. Data inventory

| Nhóm dữ liệu | Ví dụ | Mức nhạy cảm | Nguồn | Nơi xử lý/lưu | Mục đích | Retention đề xuất |
|---|---|---:|---|---|---|---|
| Định danh | Họ tên, SĐT, email, mã bệnh nhân nếu có | Cao | Bệnh nhân/HIS | UI, Operational DB, HIS | Booking, liên hệ, đối soát lịch | Chỉ lưu khi cần booking; xoá/ẩn sau pilot nếu không có hợp đồng |
| Nhân khẩu học cơ bản | Tuổi, giới tính | Trung bình-Cao | Bệnh nhân | Operational DB, LLM context tối thiểu | Hỏi triệu chứng phù hợp, tránh routing sai | Theo retention pilot; ưu tiên khử định danh |
| Dữ liệu sức khỏe | Triệu chứng, transcript, red flag, mức độ đau, thời gian khởi phát | Rất cao | Bệnh nhân | UI, Safety Layer, LLM, DB, Dashboard | Triage, escalation, audit safety | Ngắn nhất có thể; bản audit đã khử định danh giữ lâu hơn |
| AI output | Câu hỏi follow-up, gợi ý khoa, confidence, lý do escalate | Cao | MedRoute | DB, Dashboard | Giải trình, audit, cải thiện model | Theo audit policy |
| Booking data | Chuyên khoa, bác sĩ, slot, trạng thái đến khám | Cao | HIS + bệnh nhân | HIS, DB | Đặt lịch, đo Aha Moment | Theo hợp đồng bệnh viện |
| Correction signal | Reject gợi ý, đổi khoa, không đổi khoa 7 ngày, user override | Cao nếu liên kết ID | UI/HIS | Correction store | Data flywheel, fine-tune/evaluation | Chỉ dùng bản pseudonymized/anonymized |
| Technical logs | IP/device/session ID, API latency, timeout, token usage | Trung bình | System | Logging/monitoring | Security, debugging, cost control | 30–90 ngày, trừ incident |

---

## 3. Processing points có rủi ro cao

| Điểm xử lý | Rủi ro | Kiểm soát tối thiểu |
|---|---|---|
| Consent screen | Bệnh nhân không hiểu dữ liệu triệu chứng sẽ được xử lý bởi AI | Notice ngắn, dễ hiểu; có lựa chọn gặp nhân viên; lưu consent event |
| LLM API giai đoạn 1 | Chuyển dữ liệu sức khỏe ra vendor nước ngoài | PII minimization; Dossier/CTIA; vendor terms review; không gửi tên/SĐT/mã bệnh nhân |
| Safety Rule Layer | Miss red flag cấp cứu | Rule chạy trước LLM; test log; bác sĩ review; incident playbook |
| Specialty recommendation | User hiểu nhầm là chẩn đoán | UI gọi là “gợi ý chuyên khoa”, không “chẩn đoán”; disclaimer cố định |
| Escalation dashboard | Lộ transcript nhạy cảm cho nhân viên không có quyền | RBAC; audit access log; masked PII; least privilege |
| Correction signal/fine-tune | Dùng dữ liệu sức khỏe để train ngoài scope consent | Consent riêng cho improvement; de-identification; opt-out; không đưa vào model nếu chưa hợp lệ |
| HIS integration | Sai/thiếu slot hoặc ghi sai appointment | API contract; reconciliation log; fallback cấp số thứ tự local |

---

## 4. Data minimization rule cho LLM call

**Không gửi cho LLM nếu không bắt buộc:**
- Họ tên
- Số điện thoại
- Email
- Mã bệnh nhân
- Địa chỉ cụ thể
- Số CCCD/BHYT
- Tên bác sĩ cụ thể nếu không cần reasoning

**Có thể gửi cho LLM ở dạng tối thiểu:**
- Tuổi theo nhóm hoặc tuổi cụ thể nếu ảnh hưởng triage
- Giới tính nếu ảnh hưởng triệu chứng
- Triệu chứng mô tả tự nhiên
- Thời gian khởi phát
- Mức độ đau
- Red flag boolean/summary
- Danh sách chuyên khoa khả dụng của bệnh viện

---

## 5. Evidence logs cần sinh tự động

| Log | Trường bắt buộc | Dùng để bảo vệ founder |
|---|---|---|
| `consent_log` | session_id, timestamp, notice_version, consent_yes/no | Chứng minh đã thông báo và xin đồng ý |
| `ai_claim_test_log` | test_case, expected_specialty, AI_output, reviewer, pass/fail | Chống claim marketing sai |
| `routing_audit_log` | symptom_summary, suggested_specialty, confidence, final_specialty | Giải trình khi sai khoa |
| `red_flag_log` | matched_keyword/rule, action, timestamp, human_ack | Chứng minh không bỏ qua dấu hiệu cấp cứu |
| `vendor_transfer_log` | vendor, data_fields_sent, region, retention setting | Chứng minh kiểm soát chuyển dữ liệu |
| `human_handover_log` | reason, transcript_sent, staff_id, resolution | Chứng minh human-in-the-loop |
| `incident_log` | severity, discovery_time, action, notification_status | Chứng minh xử lý sự cố đúng hạn |

---

## 6. Decision points trước pilot

1. Có dùng OpenAI/Claude/Gemini cho dữ liệu bệnh nhân thật không?  
   - Nếu có: hoàn thành vendor review + cross-border transfer impact assessment.
   - Nếu không: chỉ dùng self-host/on-prem hoặc mock data.

2. Có lưu transcript đầy đủ không?  
   - Nếu có: mã hóa, retention ngắn, RBAC.
   - Nếu không: chỉ lưu symptom summary + audit outcome.

3. Có dùng correction signal để fine-tune không?  
   - Nếu có: consent riêng + pseudonymization/anonymization.
   - Nếu không: chỉ dùng cho monitoring nội bộ.

4. Có booking thật qua HIS không?  
   - Nếu có: ký data processing agreement với bệnh viện.
   - Nếu không: dùng mã số hàng chờ local để giảm rủi ro tích hợp.
