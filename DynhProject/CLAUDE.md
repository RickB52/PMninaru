# CLAUDE.md — PM Learning Website

## Tổng quan dự án / プロジェクト概要

**Tên dự án:** PM Path — Lộ trình trở thành Project Manager  
**Mục tiêu:** Xây dựng trang web học tập song ngữ (Tiếng Việt & Tiếng Nhật) tổng hợp kiến thức, lộ trình, và tài liệu để trở thành một Project Manager chuyên nghiệp, hướng tới chứng chỉ **PMP (Project Management Professional)**.

**Đối tượng người dùng:**
- Người mới bắt đầu tìm hiểu về PM (phase 1)
- Người đã có kinh nghiệm, muốn nâng cao và thi chứng chỉ (phase 2)
- Đặc biệt phù hợp với người đang làm Comtor/Phiên dịch muốn chuyển sang PM

---

## Ngôn ngữ / 言語

- **Ngôn ngữ chính:** Tiếng Việt (🇻🇳)
- **Ngôn ngữ phụ:** Tiếng Nhật (🇯🇵)
- Mọi nội dung quan trọng cần có bản song ngữ Việt–Nhật
- Không ưu tiên tiếng Anh trong giao diện người dùng (chỉ dùng cho thuật ngữ kỹ thuật PM khi cần thiết)

---

## Tech Stack

| Thành phần | Công nghệ |
|---|---|
| Markup | HTML5 (semantic) |
| Styling | CSS3 (Custom Properties, Flexbox, Grid) |
| Logic | Vanilla JavaScript (ES6+) |
| Font | Google Fonts (Inter, Noto Sans JP) |
| Icons | Font Awesome hoặc SVG thuần |
| Hosting | GitHub Pages (miễn phí) |

> Không dùng framework (React, Vue, Angular) ở giai đoạn đầu để giữ đơn giản và dễ bảo trì.

---

## Design System / Nguyên tắc thiết kế

### Phong cách
- **Tối giản** (Minimalist): Mỗi trang chỉ có một mục đích rõ ràng
- **Hiện đại**: Dùng khoảng trắng (whitespace) nhiều, card-based layout
- **Tươi sáng & Inspiring**: Màu sắc tạo cảm hứng học tập, không tối tăm

### Bảng màu chủ đạo
```css
:root {
  --color-primary:     #4F46E5; /* Indigo — màu chính, trust & intellect */
  --color-secondary:   #06B6D4; /* Cyan — accent, fresh & modern */
  --color-success:     #10B981; /* Emerald — hoàn thành, tiến độ */
  --color-warning:     #F59E0B; /* Amber — chú ý, highlight */
  --color-background:  #F8FAFC; /* Slate 50 — nền sáng */
  --color-surface:     #FFFFFF; /* Card/surface trắng */
  --color-text:        #1E293B; /* Slate 800 — chữ chính */
  --color-text-muted:  #64748B; /* Slate 500 — chữ phụ */
}
```

### Typography
```css
/* Tiếng Việt + Latin */
font-family: 'Inter', sans-serif;

/* Tiếng Nhật */
font-family: 'Noto Sans JP', sans-serif;
```

### Spacing Scale
- Dùng bội số của 4px: 4, 8, 12, 16, 24, 32, 48, 64px
- Border radius: 8px (card), 12px (button lớn), 999px (badge/pill)

### Nguyên tắc UI
1. Mobile-first responsive design
2. Mỗi card phải có: icon + tiêu đề + mô tả ngắn + CTA
3. Progress indicator rõ ràng (người học biết mình đang ở đâu)
4. Màu sắc phân biệt level: Beginner (xanh lá) → Intermediate (cam) → Advanced (tím)

---

## Cấu trúc dự án / Project Structure

```
DynhProject/
├── index.html              # Trang chủ — Landing page
├── roadmap.html            # Lộ trình học tập tổng thể
├── lessons/
│   ├── index.html          # Danh sách bài học
│   ├── beginner/           # Bài học cơ bản
│   └── advanced/           # Bài học nâng cao
├── certifications/
│   ├── index.html          # Tổng quan các chứng chỉ
│   ├── pmp.html            # Chi tiết chứng chỉ PMP
│   ├── capm.html           # Chi tiết chứng chỉ CAPM
│   └── psm.html            # Chi tiết chứng chỉ PSM (Scrum)
├── resources/
│   └── index.html          # Tài nguyên, sách, khóa học tham khảo
├── assets/
│   ├── css/
│   │   ├── main.css        # Global styles, design tokens
│   │   ├── components.css  # Reusable components (card, button, nav)
│   │   └── pages/          # Page-specific styles
│   ├── js/
│   │   ├── main.js         # Global JS (nav, theme, language toggle)
│   │   ├── progress.js     # Theo dõi tiến độ học tập (localStorage)
│   │   └── data/           # JSON data (lessons, roadmap)
│   └── images/
└── CLAUDE.md               # File này
```

---

## Nội dung chính cần xây dựng / Core Content

### Phase 1 — Beginner (Người mới bắt đầu)

**Module 1: PM là gì?**
- PM là gì và làm gì hằng ngày?
- Sự khác biệt giữa PM và Comtor/BA/PO
- Tại sao nên trở thành PM?

**Module 2: Kiến thức nền tảng**
- 5 nhóm quy trình (Process Groups): Initiating → Planning → Executing → Monitoring & Controlling → Closing
- 10 lĩnh vực kiến thức (Knowledge Areas) theo PMBOK
- Waterfall vs Agile vs Hybrid

**Module 3: Kỹ năng mềm PM**
- Giao tiếp với stakeholder
- Quản lý xung đột
- Kỹ năng đàm phán

### Phase 2 — Intermediate

**Module 4: Công cụ PM**
- WBS (Work Breakdown Structure)
- Gantt Chart
- Risk Register
- RACI Matrix

**Module 5: Agile/Scrum**
- Scrum Framework
- Kanban
- Sprint Planning & Retrospective

### Phase 3 — Advanced / Certification Prep

**Module 6: Lộ trình thi PMP**
- Điều kiện dự thi PMP
- Cấu trúc đề thi PMP (180 câu, Predictive + Agile + Hybrid)
- Chiến lược ôn thi
- Ngân hàng câu hỏi thực hành

**Module 7: Các chứng chỉ liên quan**
- CAPM (Certified Associate in Project Management) — bước đệm cho PMP
- PSM I (Professional Scrum Master)
- PRINCE2 Foundation
- Google Project Management Certificate

---

## Lộ trình chứng chỉ / Certification Roadmap

```
[Bắt đầu]
    ↓
CAPM (không cần kinh nghiệm) ← điểm xuất phát lý tưởng
    ↓
PSM I (Scrum Master) — song song được
    ↓
Tích lũy 36-60 tháng kinh nghiệm PM
    ↓
PMP (đích cuối cùng) ✓
```

---

## Workflow tối ưu / Development Workflow

### Quy trình làm việc với Claude

```
1. PLAN   → Mô tả tính năng/trang cần làm
2. BUILD  → Claude viết code HTML/CSS/JS
3. REVIEW → Xem preview trong browser
4. REFINE → Điều chỉnh màu sắc, nội dung, layout
5. SHIP   → Lưu file, commit lên GitHub
```

### Thứ tự xây dựng trang (Priority)

| Ưu tiên | Trang | Lý do |
|---|---|---|
| 🔴 P1 | `index.html` | Landing page — ấn tượng đầu tiên |
| 🔴 P1 | `roadmap.html` | Lộ trình — giá trị cốt lõi |
| 🟡 P2 | `certifications/pmp.html` | Mục tiêu chính của user |
| 🟡 P2 | `lessons/index.html` | Danh sách bài học |
| 🟢 P3 | `resources/index.html` | Tài nguyên bổ sung |

### Quy tắc commit

```
feat: thêm tính năng mới
fix:  sửa lỗi
style: thay đổi CSS/UI
content: cập nhật nội dung bài học
```

---

## Các tính năng sẽ xây dựng / Features Roadmap

### MVP (Phiên bản đầu tiên)
- [x] Landing page đẹp với hero section
- [ ] Lộ trình học tập dạng visual (timeline/roadmap)
- [ ] Trang tổng quan chứng chỉ PMP
- [ ] Toggle ngôn ngữ Việt ↔ Nhật
- [ ] Responsive mobile

### Version 2
- [ ] Theo dõi tiến độ học (localStorage)
- [ ] Quiz / câu hỏi ôn tập đơn giản
- [ ] Dark mode
- [ ] Tìm kiếm bài học

### Version 3
- [ ] Flashcard ôn thi PMP
- [ ] Timer học tập Pomodoro
- [ ] Export lộ trình ra PDF

---

## Nguồn tài liệu tham khảo / References

- **PMBOK Guide 7th Edition** (PMI) — chuẩn kiến thức PM
- **PMI.org** — thông tin chứng chỉ PMP chính thức
- **Agile Practice Guide** (PMI + Agile Alliance)
- **Google Project Management Certificate** (Coursera) — beginner-friendly
- **PrepCast PM Exam Simulator** — luyện thi PMP
- **PM Study Circle** — tài liệu tiếng Anh free

---

## Ghi chú đặc biệt / Special Notes

1. **Ưu tiên tiếng Việt** trong mọi nội dung. Tiếng Nhật là bản song hành.
2. **Không phức tạp hóa** — user không phải developer, code phải dễ đọc và chỉnh sửa.
3. **Nội dung trước, tính năng sau** — thà có ít trang với nội dung tốt hơn nhiều trang trống.
4. **Luôn test trên mobile** trước khi báo hoàn thành.
5. **Lấy cảm hứng** từ các trang như: Notion, Linear, Duolingo (về UX), freeCodeCamp (về cấu trúc học).

## Quy tắc bắt buộc
- Sau mỗi thay đổi lớn, chụp screenshot và so sánh với design gốc, sau đó lưu vào folder `screenshots` trong folder `assets`.
- website phải mobile-friendly
- Mọi section phải có animation khi thao tác.
- Tạo dấu ấn cá nhân bằng cách thêm nick name của DynhNC5 trong các website. Ví dụ: Copyright DynhNC5@gmail.com ở góc dưới bên phải, hoặc có thể là một icon nhỏ ở cả header và footer. Cách thức phải đồng bộ giữa các website.