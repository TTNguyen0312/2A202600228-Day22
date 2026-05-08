# document_trail.md

## Product
**MedRoute AI** - agent hội thoại tiếng Việt hỗ trợ bệnh nhân ngoại trú tại bệnh viện công tuyến tỉnh/trung ương mô tả triệu chứng, nhận gợi ý chuyên khoa, chọn bác sĩ/slot khám và được chuyển sang nhân viên khi AI không đủ tự tin.

---

## 1. Đối chiếu 5 loại hồ sơ bảo vệ founder

| # | Loại hồ sơ | Trạng thái hiện tại | Link/file hiện có hoặc sẽ build | Nhận xét cho MedRoute AI |
|---|---|---|---|---|
| 1 | **Nhật ký kiểm thử claim AI** | **CHƯA CÓ** | Sẽ build: `ai_claim_test_log.md` | Cần vì sản phẩm có thể claim “gợi ý đúng khoa”, “dưới 5 phút”, “giảm chuyển khoa”. Nếu không có log test, founder khó chứng minh claim đã được kiểm chứng trước khi đưa vào pitch/website/demo. |
| 2 | **Hồ sơ rà soát điều khoản vendor** | **CHƯA CÓ** | Sẽ build: `vendor_terms_review.md` | Cần vì PRD dùng OpenAI API giai đoạn 1 và có thể dùng cloud/GPU/self-host giai đoạn 2. Phải kiểm tra data processing, retention, data residency, indemnity, và điều khoản dùng dữ liệu y tế. |
| 3 | **Nhật ký giám sát giao dịch / ca bất thường** | **ĐÃ CÓ một phần** | `incident_playbook.md`, `risk_register.md`, `risk_register_v2.md` | Repo đã có playbook/risk register, nhưng nên đổi scope từ “giao dịch” sang “ca bất thường”: red flag cấp cứu, false routing, user reject 2 lần, low confidence, API timeout, escalation fail. |
| 4 | **DPIA / CTIA đã nộp** | **CHƯA CÓ** | Đã có nền: `territorial_scope.md`; sẽ build: `dpia_ctia_medroute.md` | Đây là hồ sơ quan trọng nhất vì MedRoute xử lý dữ liệu cá nhân và dữ liệu sức khỏe, có khả năng chuyển dữ liệu ra nước ngoài nếu dùng API nước ngoài. `territorial_scope.md` mới là bước scope, chưa phải DPIA/CTIA hoàn chỉnh. |
| 5 | **Phê duyệt nội dung marketing** | **CHƯA CÓ** | Sẽ build: `marketing_approval_log.md` | Cần vì sản phẩm y tế rất dễ bị hiểu nhầm là “chẩn đoán bệnh”. Mọi pitch, demo, website, livestream, post LinkedIn/Facebook phải có người ký xác nhận wording trước khi public. |

---

## 2. TOP 1 ưu tiên cần build trong 1 tuần

**Ưu tiên số 1:** `dpia_ctia_medroute.md` — **DPIA / CTIA cho xử lý dữ liệu cá nhân và chuyển dữ liệu ra nước ngoài.**

**Lý do:** Đây là rủi ro cao nhất hiện tại vì MedRoute xử lý transcript triệu chứng, thông tin đặt lịch, dữ liệu sức khỏe và correction signal của bệnh nhân Việt Nam; đồng thời PRD đang dùng GPT-4o/OpenAI API trong 6 tháng đầu nên có khả năng phát sinh chuyển dữ liệu cá nhân ra nước ngoài. Nếu có sự cố hoặc cơ quan quản lý hỏi “anh có biết dấu hiệu không?”, founder cần chứng minh đã biết rủi ro dữ liệu y tế, đã đánh giá tác động, đã giảm thiểu PII, đã xin consent, và đã có phương án self-host hoặc on-prem cho bệnh viện yêu cầu data residency.

---

## 3. Template tài liệu sẽ build trong 1 tuần

### File: `dpia_ctia_medroute.md`

```md
# DPIA / CTIA — MedRoute AI

## 1. Data inventory
- Data collected: name/phone/email, age, gender, symptom transcript, red-flag signal, suggested specialty, booking slot, doctor selected, reject/confirm signals.
- Purpose: patient routing, appointment booking, escalation handover, safety audit, product improvement.

## 2. Processing and transfer map
- Stored in: hospital deployment database / MedRoute backend.
- Sent to vendor: only minimum symptom summary; no name, phone, patient ID unless legally approved.
- Cross-border transfer: YES/NO; vendor, region, retention, encryption, access control.

## 3. Risk assessment
- High-risk data: health symptoms + patient identifiers.
- Key risks: wrong routing, unauthorized disclosure, excessive retention, vendor reuse, API outage, missing consent.
- Severity / likelihood / mitigation recorded for each risk.

## 4. Mitigation checklist
- Consent screen approved before pilot.
- PII minimization before LLM call.
- Red-flag rule layer before LLM.
- Human handover for low confidence / reject 2 times / uncertainty.
- Log input → output → confidence → escalation → final specialty outcome.

## 5. Approval
- Product owner: [name/date]
- Engineering owner: [name/date]
- Legal/compliance owner: [name/date]
- Clinical advisor: [name/date]
```

---

## 4. Người chịu trách nhiệm + tần suất cập nhật

| Tài liệu | Owner chính | Người duyệt | Tần suất cập nhật |
|---|---|---|---|
| `dpia_ctia_medroute.md` | Product Owner / Founder | Legal/Compliance + Clinical Advisor | **1 lần trước pilot**, sau đó cập nhật khi đổi data flow, đổi vendor, đổi model provider, đổi nơi hosting hoặc thêm loại dữ liệu mới |
| `vendor_terms_review.md` | Engineering Lead | Legal/Compliance | Hằng quý + mỗi khi đổi vendor/model/cloud |
| `ai_claim_test_log.md` | Product Owner | Founder + Clinical Advisor | Mỗi feature mới + hằng quý |
| `incident_playbook.md` / `risk_register_v2.md` | Engineering Lead | Founder | Hằng tuần trong pilot, hằng tháng sau khi ổn định |
| `marketing_approval_log.md` | Marketing/Product | Founder + Legal/Clinical Advisor | Trước mỗi launch, demo, livestream, website update hoặc post public quan trọng |

---

## 5. Hành động 1 tuần

| Ngày | Việc cần làm | Output |
|---|---|---|
| Day 1 | Chốt data inventory từ PRD + HIS integration + OpenAI API flow | Bảng loại dữ liệu, mục đích, nơi lưu, retention |
| Day 2 | Vẽ processing map: bệnh nhân → MedRoute → model/vendor → HIS → dashboard nhân viên | Data flow diagram bản text/mermaid |
| Day 3 | Điền risk assessment: privacy, cross-border, safety, vendor, consent, outage | Risk table v1 |
| Day 4 | Điền mitigation checklist: PII minimization, consent, red flag, human handover, logging | Checklist có owner |
| Day 5 | Review với Legal/Clinical Advisor/Engineering | Comment + sign-off |
| Day 6–7 | Freeze bản v1 trước pilot | `dpia_ctia_medroute.md` bản v1, lưu trong repo |

