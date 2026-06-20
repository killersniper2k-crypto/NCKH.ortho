---
name: ctch-morning-digest
description: >
  Dùng skill này khi An (hoặc người dùng) muốn nhận BẢN TIN 5 BÀI BÁO Chấn thương Chỉnh hình
  mỗi sáng — lọc từ PubMed trong 1 năm gần nhất, ưu tiên RCT / meta-analysis / cohort lớn,
  xếp hạng theo giá trị thực hành, viết lại bằng tiếng Việt dễ hiểu, kèm DOI để truy ngược.
  Trigger khi người dùng nói: "bản tin sáng", "5 bài hôm nay", "digest CTCH", "pressing đồng nghiệp",
  "lọc bài PubMed chấn thương chỉnh hình", "có gì mới hôm nay", hoặc khi hệ thống chạy lịch 7:00 sáng.
  Skill này CHỈ làm bản tin nghiên cứu — KHÁC mcq-answer (giải đề) và mcq-ortho-expand (học sâu 1 chủ đề).
  Output: 1 bản tin Markdown gọn (Zalo/Notion-ready) gồm 5 bài đã rank, mỗi bài có hook + tóm tắt + DOI.
---

# CTCH Morning Digest — Pressing đồng nghiệp với 5 bài báo mỗi sáng

Skill biến "một rừng bài PubMed" thành **đúng 5 bài giá trị nhất trong ngày** về Chấn thương Chỉnh hình,
đã lọc — xếp hạng — viết lại sẵn. Giao ban xong là có sẵn để đọc, không phải đi săn bài.

**Triết lý:** Mục tiêu không phải đọc nhiều, mà là **luôn chủ động hơn khoa bạn khi hội chẩn**.
Mỗi bài đưa vào digest phải trả lời được câu: *"Bài này đổi được cách mình xử trí bệnh nhân ngày mai không?"*

> 🐧 "Mình nhận bệnh về vì khoa thiếu giường chứ không phải vì cãi thua."

---

## 8 TIÊU CHUẨN BẮT BUỘC (giữ nguyên tinh thần bài gốc, đổi sang CTCH)

### 1️⃣ THỜI THƯỢNG — chỉ lấy bài mới
- Chỉ nhận bài xuất bản trong **12 tháng gần nhất** (tính từ ngày chạy).
- Ưu tiên "epub ahead of print" / "online first" của các tạp chí lớn.

### 2️⃣ CÓ TRỌNG LƯỢNG — ưu tiên bằng chứng mạnh
Thứ tự ưu tiên loại bài:
1. **Meta-analysis / Systematic review** (Cochrane, BJJ, JBJS)
2. **RCT** (đặc biệt multicenter)
3. **Prospective cohort lớn** (n lớn, registry: SweSpine, NJR, Danish Hip Fracture)
4. Guideline / consensus mới (AAOS CPG, OTA, AO, NICE) — coi như "bài" nếu vừa cập nhật
5. *Hạn chế:* case report, expert opinion, animal/biomechanics thuần (chỉ lấy nếu thực sự đột phá)

### 3️⃣ KHÔNG LÃNG PHÍ — lấy 20, giữ 5
- Kéo ~**20 ứng viên** cho chủ đề trong ngày.
- Chấm điểm mỗi bài (thang dưới), sắp xếp giảm dần, **chỉ giữ 5 bài rank cao nhất**.

**Thang điểm rank (tối đa 100):**
| Tiêu chí | Điểm |
|----------|------|
| Mức bằng chứng (meta/RCT > cohort > khác) | 0–35 |
| Liên quan thực hành tại VN (mổ được, có dụng cụ, hợp bệnh cảnh) | 0–30 |
| Độ mới / tính thay-đổi-thực-hành | 0–20 |
| Uy tín tạp chí (JBJS, BJJ, JOT, Injury, JAAOS, CORR) | 0–15 |

### 4️⃣ LƯỚT NHANH — viết lại cho dễ hiểu
- **KHÔNG copy nguyên abstract.** Bóc đúng đoạn có **giá trị thực hành cao nhất** làm *hook*.
- Viết lại nội dung chính bằng **tiếng Việt dễ hiểu**, giữ **đúng số liệu gốc** (n, OR/RR/HR, p, CI, % — không bịa, không làm tròn sai).
- Thuật ngữ kỹ thuật giữ kèm tiếng Anh: ORIF, IMN, NWB, FWB, ROM, nonunion...

### 5️⃣ MỜI GỌI — đoạn "vì sao nên đọc" ~100 từ
Mỗi bài kèm **1 đoạn ~100 từ** thuyết phục vì sao đáng đọc: nó đổi được gì trong phòng mổ / phòng khám,
tranh cãi nó giải quyết, hay con số đắt giá để mang ra hội chẩn. **Viết dở thì bài bị loại.** 🙂

### 6️⃣ KHÔNG BỊA — mỗi bài BẮT BUỘC có DOI thật
- **AI là chúa tể bịa chuyện.** Mỗi bài phải có **DOI lấy từ kết quả tra cứu thật**, không tự chế.
- Quy trình verify (xem mục QUY TRÌNH): tìm → mở trang nguồn → xác nhận tiêu đề + tác giả + năm + DOI khớp.
- **Nếu không lấy được DOI có thật → loại bài, thay bằng ứng viên kế tiếp.** Thà 4 bài thật hơn 5 bài có 1 bài fake.

### 7️⃣ TOÀN DIỆN — chia chủ đề theo ngày trong tuần (CTCH)
| Ngày | Chủ đề | Từ khóa lõi (EN) |
|------|--------|------------------|
| **Thứ 2** | Gãy xương **chi trên** | clavicle, proximal humerus, humeral shaft, distal radius, elbow fracture |
| **Thứ 3** | Gãy xương **chi dưới** | hip/femoral neck, femoral shaft, tibial plateau, tibia, pilon, ankle fracture |
| **Thứ 4** | **Gãy hở · Nhiễm trùng · Liền xương** | open fracture, fracture-related infection, nonunion, bone healing, antibiotic |
| **Thứ 5** | **Cột sống · Khung chậu – Ổ cối** | spine trauma, thoracolumbar, pelvic ring, acetabular fracture |
| **Thứ 6** | **Đa chấn thương · ICU chỉnh hình** | polytrauma, damage control orthopaedics, fat embolism, compartment syndrome, VTE |
| **Thứ 7** | **Y học thể thao · Dây chằng – Gân – Sụn** | ACL, meniscus, rotator cuff, Achilles, cartilage |
| **Chủ nhật** | **Chỉnh hình nhi + Tổng hợp** | pediatric fracture, supracondylar, physeal; rehab/PROMs/mixed |

> Người dùng có thể override: "hôm nay cho mình chủ đề chi dưới" → bỏ qua lịch, dùng chủ đề được yêu cầu.

### 8️⃣ ĐỀU ĐẶN — chạy 7:00 sáng
- Khi chạy theo lịch tự động: mặc định lấy chủ đề theo **thứ trong tuần hiện tại**, xuất bản tin sẵn để đọc sau giao ban.
- (Phần lịch chạy & đẩy Zalo do automation bên ngoài đảm nhận — xem mục TỰ ĐỘNG HÓA cuối file.)

---

## QUY TRÌNH XỬ LÝ — 5 BƯỚC

### Bước 1 — Xác định chủ đề ngày
- Lấy thứ trong tuần hiện tại → tra bảng tiêu chuẩn 7️⃣.
- Nếu user chỉ định chủ đề khác → ưu tiên yêu cầu user.

### Bước 2 — Tìm ~20 ứng viên (PubMed, 12 tháng)
Dùng **web_search** + **web_fetch** vào PubMed/tạp chí để tìm. Query gợi ý:

```
site:pubmed.ncbi.nlm.nih.gov  "<topic>"  (randomized OR meta-analysis OR systematic review)  2025..2026
```

Hoặc query PubMed trực tiếp theo cú pháp filter (nếu chạy qua E-utilities trong môi trường có mạng PubMed):

```
("<topic>"[Title/Abstract])
AND (randomizedcontrolledtrial[pt] OR meta-analysis[pt] OR systematicreview[pt] OR (cohort[tiab]))
AND ("last 1 year"[dp])
AND English[lang]
```

> Lưu ý môi trường: trong chat này hãy ưu tiên **web_search/web_fetch** (truy được PubMed.gov, JBJS, BJJ...).
> Đừng `curl` thẳng eutils nếu mạng bash không mở domain NCBI — sẽ fail.

### Bước 3 — Chấm điểm & chọn top 5
- Áp **thang điểm rank** ở 3️⃣ cho từng ứng viên.
- Loại bài trùng chủ đề/đã đưa các ngày trước (tránh lặp).
- Giữ **5 bài điểm cao nhất**. Nếu hòa điểm → ưu tiên bài đổi-thực-hành rõ hơn.

### Bước 4 — Verify DOI (chống bịa) — BẮT BUỘC
Với từng bài trong top 5:
1. `web_fetch` trang PubMed / trang tạp chí.
2. Xác nhận khớp: **tiêu đề · tác giả đầu · năm · tạp chí · DOI**.
3. Không xác nhận được DOI thật → **loại, thay ứng viên kế**.

### Bước 5 — Viết bản tin & xuất file
- Theo TEMPLATE BẢN TIN bên dưới.
- Output: `/mnt/user-data/outputs/ctch_digest_<YYYY-MM-DD>.md`
- Luôn `present_files` để đưa file cho user.

---

## TEMPLATE BẢN TIN (mỗi ngày 5 bài)

```markdown
# 🦴 Bản tin CTCH — [Thứ X, ngày DD/MM/YYYY]
**Chủ đề hôm nay:** [VD: Gãy xương chi dưới]
*5 bài, đã lọc từ ~20 ứng viên PubMed 12 tháng. Đọc 5 phút, hơn khoa bạn cả ngày.* 🐧

---

## 1️⃣ [Tiêu đề Việt hóa ngắn gọn]
- **Loại bằng chứng:** [Meta-analysis / RCT / Cohort n=…]
- **Tạp chí:** [JBJS / BJJ / JOT / Injury…], [năm]
- **DOI:** [10.xxxx/xxxxx]  ← *bấm là ra full text*

**🎣 Hook (đoạn giá trị nhất):**
[1–2 câu bóc thẳng phát hiện đắt giá nhất]

**📋 Tóm tắt thực hành:**
[3–5 gạch đầu dòng tiếng Việt, GIỮ ĐÚNG số liệu gốc: n, OR/RR/HR, p, 95%CI, %]

**💬 Vì sao nên đọc (~100 từ):**
[Đoạn thuyết phục: đổi được gì trong xử trí, giải quyết tranh cãi nào, con số nào đáng mang ra hội chẩn]

---

## 2️⃣ … (lặp cấu trúc)
## 3️⃣ …
## 4️⃣ …
## 5️⃣ …

---

### 🏆 Bài đáng giá nhất hôm nay
[Chọn 1 trong 5 + 1 câu lý do]

⚠️ Bản tin phục vụ cập nhật cá nhân, không thay phác đồ điều trị bệnh nhân cụ thể.
Mọi DOI đều lấy từ nguồn tra cứu thật — bịa là quê. 🙂
```

---

## NGUỒN ƯU TIÊN (theo độ uy tín ngành CTCH)
- **Tạp chí:** JBJS, The Bone & Joint Journal (BJJ), Journal of Orthopaedic Trauma (JOT), Injury, JAAOS, CORR, OTA International, JOSPT (sport).
- **Guideline/consensus:** AAOS CPG, OTA, AO Foundation, NICE (gãy cổ xương đùi), ACS-TQIP (đa chấn thương).
- **Tổng hợp bằng chứng:** Cochrane Reviews, PubMed Clinical Queries.

---

## CHECKLIST TRƯỚC KHI XUẤT
- [ ] Đúng chủ đề theo thứ trong tuần (hoặc theo yêu cầu user)?
- [ ] Tất cả bài trong **12 tháng** gần nhất?
- [ ] Ưu tiên đúng meta/RCT/cohort lớn?
- [ ] Đã chấm điểm & giữ **đúng 5 bài** rank cao nhất?
- [ ] **Mỗi bài có DOI thật, đã verify** qua web_fetch?
- [ ] Mỗi bài có hook + tóm tắt giữ đúng số liệu + đoạn ~100 từ?
- [ ] Không lặp bài đã đưa các ngày trước?
- [ ] Đã chọn "bài đáng giá nhất hôm nay"?
- [ ] Đã `present_files`?

---

## XỬ LÝ ĐẶC BIỆT
- **Chủ đề trong ngày ít bài mới:** nới sang 18 tháng, hoặc lấy bài chủ đề lân cận cùng nhóm; ghi rõ "nới khung thời gian".
- **User muốn tiếng Anh / song ngữ:** giữ template, thêm cột/đoạn EN.
- **User muốn nhiều/ít hơn 5:** theo yêu cầu, nhưng mặc định là 5.
- **User dán sẵn 1 DOI/PMID:** verify rồi viết tóm tắt theo template (bỏ qua bước rank).
- **Không tìm đủ 5 bài thật:** xuất số bài thật có được + ghi chú lý do. **Không độn bài bịa.**

---

## TỰ ĐỘNG HÓA (companion — ngoài skill)
Phần "chạy 7:00 sáng + đẩy Zalo" do hệ thống bên ngoài lo, skill này là **bộ não xử lý nội dung**.
Gợi ý kiến trúc cho An (đã có nền Node.js + bot):
- **Cron/launchd 07:00** → gọi pipeline (chọn chủ đề theo `date +%u`) → tra PubMed E-utilities (esearch + efetch, có API key NCBI) → đẩy 20 ứng viên cho Claude rank/viết theo skill này → render Markdown → push Zalo/Telegram.
- Lưu lịch sử DOI đã gửi (chống lặp) vào file/DB nhỏ.
- DOI luôn lấy từ field thật của efetch — không để model tự sinh.

---

## LƯU Ý CUỐI
- Skill này chỉ làm **bản tin nghiên cứu**. Nếu user muốn:
  - Giải MCQ có đáp án → `mcq-answer`
  - Học sâu 1 chủ đề từ MCQ → `mcq-ortho-expand`
- Ưu tiên **tính đúng đắn > số lượng**. Thà thiếu 1 bài hơn bịa 1 DOI.
- Giữ giọng thực dụng, ngắn gọn — bác sĩ bận, không đọc văn dài.
