---
name: Listening Lab — Nhiễu sang Tín hiệu
description: Hệ thống nhận diện "Nhiễu → tín hiệu" cho website đồ án Kỹ năng mềm Nhóm 06 (ĐH KHTN – ĐHQG-HCM) và phim ngắn mockumentary "Chiến Thần Đọc Vị".
colors:
  signal-ground: "#0d1114"
  signal-surface: "#141a1f"
  signal-surface-hover: "#1c242b"
  signal-paper: "#f1f3f2"
  paper-surface: "#ffffff"
  paper-subtle: "#e6eae9"
  ink: "#14191c"
  ink-hover: "#232c31"
  ink-secondary: "#435054"
  ink-on-dark: "#f2f4f2"
  ink-muted-dark: "#9da8a6"
  signal-accent: "#c44312"
  signal-accent-deep: "#9e340c"
  signal-text: "#b83e0e"
  signal-bright: "#f06d3b"
  signal-teal: "#2a726f"
  signal-ready: "#5eead4"
  poster-amber: "#e5d0b1"
  logo-navy: "#1e293b"
  logo-orange: "#f97316"
  logo-teal: "#0d9488"
typography:
  display:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: 700
    lineHeight: 1.06
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "2.375rem"
    fontWeight: 600
    lineHeight: 1.14
    letterSpacing: "-0.02em"
  subheadline:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "1.625rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.015em"
  title:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 600
    lineHeight: 1.28
    letterSpacing: "-0.01em"
  title-compact:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "Be Vietnam Pro, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 500
    lineHeight: 1.55
    letterSpacing: "0em"
  body:
    fontFamily: "Be Vietnam Pro, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0em"
  caption:
    fontFamily: "Be Vietnam Pro, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "0em"
  meta:
    fontFamily: "Be Vietnam Pro, system-ui, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.45
    letterSpacing: "0em"
  label:
    fontFamily: "Be Vietnam Pro, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: "0.02em"
rounded:
  none: "0px"
  sm: "4px"
  md: "8px"
  lg: "12px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  section: "72px"
components:
  button-primary:
    backgroundColor: "{colors.signal-accent}"
    textColor: "{colors.paper-surface}"
    rounded: "{rounded.md}"
    padding: "0 20px"
  button-primary-hover:
    backgroundColor: "{colors.signal-accent-deep}"
  button-secondary-dark:
    backgroundColor: "{colors.signal-surface}"
    textColor: "{colors.ink-on-dark}"
    rounded: "{rounded.md}"
    padding: "0 20px"
  button-secondary-light:
    backgroundColor: "{colors.paper-surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "0 20px"
---

## Overview

**Creative North Star: "Nhiễu → Tín hiệu"** — Bề mặt mở màn mang độ nhiễu của định kiến ("Tôi biết thừa bạn định nói gì rồi"), trước khi tách lớp nhiễu để lộ câu chuyện thật của Nhóm 06 trên nền giấy xám lạnh sắc nét. Thiết kế xuất phát từ bảng màu xám bão, đen sâu và ánh hoàng hôn hổ phách của bộ poster *Chiến Thần Đọc Vị*, tuyệt đối tránh nền kem mặc định, bố cục card đồng dạng và ẩn dụ âm nhạc sến.

**Key Characteristics:**
- **Hai cực sáng/tối phân vai rõ:** Nền tối sâu (`#0d1114`) giữ sân khấu đầu trang cho poster phim ngắn và công tắc bộ lọc; nền giấy lạnh (`#f1f3f2`) và bề mặt trắng (`#ffffff`) gánh phần đọc dài, lịch sản xuất và bảng phân công.
- **Một khoảnh khắc tương tác chủ đạo:** Công tắc **“Chế độ bộ lọc định kiến”** (tắt/bật lớp suy diễn để đối chiếu giữa câu giả định mơ hồ và thực tế làm việc 10 tuần), có trạng thái tĩnh rõ chữ và tôn trọng `prefers-reduced-motion`.
- **Chỉ hai họ chữ hỗ trợ đầy đủ tiếng Việt:** `Bricolage Grotesque` giữ vai trò giọng nói tiêu đề sắc nét; `Be Vietnam Pro` gánh toàn bộ nội dung đọc và số liệu bảng với `tabular-nums`.

## Colors

Bảng màu neo vào cặp tương phản đen sâu — xám bão từ poster chính thức, thay hoàn toàn tông kem ấm cũ:

- **Primary (Điểm nhấn Tín hiệu):** `signal-accent` (`#c44312`) cho nút hành động chính với chữ trắng đạt tỷ lệ tương phản 5.05:1 (`WCAG AA`), `signal-accent-deep` (`#9e340c`) cho trạng thái hover/active, và `signal-bright` (`#f06d3b`) cho nhấn chữ hoặc viền trạng thái trên nền tối.
- **Secondary (Xám bão & Ánh hoàng hôn từ Poster):** `signal-teal` (`#2a726f`) dùng cho chỉ dấu trạng thái sản xuất/hồ sơ đạt chuẩn tương phản trên nền sáng; `poster-amber` (`#e5d0b1`) chỉ xuất hiện tiết chế làm điểm sáng trích dẫn hoặc chú thích trên nền tối `signal-ground`.
- **Neutral Surfaces & Ink:** `signal-ground` (`#0d1114`) và `signal-surface` (`#141a1f`) dành cho Hero, bộ lọc định kiến và Footer; `signal-paper` (`#f1f3f2`), `paper-surface` (`#ffffff`) và `paper-subtle` (`#e6eae9`) phân lớp nội dung sáng bằng đường kẻ hairline `1px` thay vì bóng đổ nặng. Chữ chính dùng `ink` (`#14191c`) hoặc `ink-on-dark` (`#f2f4f2`), chữ phụ dùng `ink-secondary` (`#435054`) hoặc `ink-muted-dark` (`#9da8a6`).

**The Contrast & Ground Rule.** Nền sáng phải giữ sắc xám lạnh (`#f1f3f2`), không dùng be/kem; mọi cặp chữ-nền kể cả chú thích phụ đều đạt tối thiểu 4.5:1.

## Typography

Hệ chữ dùng đúng 2 font web hỗ trợ chuẩn dấu tiếng Việt: `Bricolage Grotesque` (600, 700) cho tiêu đề và `Be Vietnam Pro` (400, 500, 600) cho văn bản, nhãn điều hướng và bảng số liệu (`font-variant-numeric: tabular-nums`).

**The Clear Hierarchy Rule.** Mọi bậc chữ liền kề chênh cỡ ít nhất `1.25:1`: Display `h1` (40px–64px) dẫn mạnh trước `h2` (28px–38px), `h3` (20px–22px), thân bài `1rem` (16px) có bề rộng đọc tối đa 62ch–70ch, và nhãn kỹ thuật `0.75rem` (12px).

**The No-Kicker Rule.** Tuyệt đối không đặt eyebrow chip hay dòng chữ hoa nhỏ phía trên tiêu đề. Mỗi `h1` và `h2` tự đứng vững bằng cỡ chữ, trọng lượng và khoảng thở bên trên (`margin-block-start` luôn lớn hơn `margin-block-end`).

## Layout

Khung chứa chuẩn tối đa `72rem` (1152px) với lề co giãn `clamp(1rem, 3vw, 1.5rem)`. Nhịp trang thay đổi có chủ đích giữa phần thoáng (Hero 2 cột bất đối xứng, trích dẫn thông điệp cốt lõi rộng rãi) và phần dữ liệu gọn dày (bảng lịch sản xuất 10 tuần, bảng phân công credit 6 thành viên, bảng cơ cấu điểm 5 đầu mục).

**The Break-the-Template Rule.** Không dựng hàng 4 ô số liệu ở Hero, không dùng lưới 3 card đánh số `01/02/03`, không dùng timeline 5 bước đánh số và không dùng lưới 6 card thành viên giống hệt nhau. Lộ trình 10 tuần trình bày dạng **lịch sản xuất theo giai đoạn**; thành viên trình bày dạng **bảng phân công & credit đoàn phim** giữ nguyên link hồ sơ từng người; thư viện ảnh sắp xếp so le giữ nguyên tỉ lệ gốc ảnh lớn và poster.

## Elevation & Depth

Bề mặt tách lớp bằng chuyển sắc xám lạnh (`signal-paper` → `paper-surface` → `paper-subtle`) kết hợp viền `1px` sắc nét thay cho bóng mờ dày. Khi phần tử nổi bật cần độ sâu (modal ảnh/poster hoặc hộp hội thoại), dùng bóng khuếch tán mảnh có độ dịch chuyển đứng rõ ràng, tuyệt đối không dùng vầng sáng (glow) hay `border-left` dày trên khung bo góc.

## Shapes

Bo góc tiết chế để giữ chất hồ sơ điện ảnh nghiêm túc pha hài đen: `none` (`0px`) cho dải băng hoặc bảng phân công kẻ dòng ngang; `sm` (`4px`) cho thẻ giai đoạn hoặc phím dấu hiệu; `md` (`8px`) cho nút bấm và khung tương tác; `lg` (`12px`) cho khung poster/video lớn. Tuyệt đối không lồng card trong card.

## Components

- **Header Navigation:** Thanh đơn `64px` trên nền tối mờ trùng `signal-ground`, gồm dấu ấn Listening Lab + 5 liên kết trang (`Trang chủ`, `Thành viên`, `Quy chế nhóm`, `Thương hiệu`, `Sản phẩm`), tự gom vào nút Menu dùng native Popover API ở màn hình hẹp. Không lặp nút CTA dư thừa trên header.
- **Filter Switch (Nhiễu → Tín hiệu):** Công tắc chuyển đổi hai trạng thái thực tế (`role="switch"` + `aria-checked`) so sánh trực diện giữa "đọc vị định kiến" và "tín hiệu thật" của dự án, chuyển mượt qua `opacity` / `filter` dưới `@media (prefers-reduced-motion: no-preference)`.
- **Production Schedule & Crew Credits Rows:** Hàng dữ liệu kẻ đường hairline ngang `1px`, cột cố định gọn bằng `tabular-nums`, phản hồi hover rõ ràng trên nền sáng mà không đóng khung từng dòng thành card con.
- **Gallery Stagger Grid & Light-Dismiss Dialog:** Khung ảnh hậu trường kích thước không đồng đều (ảnh mở máy lớn dẫn nhịp, ảnh bàn kịch bản/hành lang kề bên, poster giữ khung dọc/ngang chuẩn), mở `<dialog closedby="any">` xem chi tiết với fallback pointer ngoài khung cho Safari.

## Do's and Don'ts

### Do:
- **Do** giữ nguyên toàn bộ sự thật dự án (6 thành viên, MSSV, cơ cấu điểm 30/30/20/10/10, 5 trang + 6 hồ sơ cá nhân, ảnh hậu trường và video 17s thật).
- **Do** chỉnh màu chữ chọn văn bản (`::selection`), con trỏ nhập (`caret-color`), đường gạch chân liên kết (`text-underline-offset: 0.2em`) và thanh cuộn khớp bảng màu `signal-accent` / `signal-ground`.
- **Do** viết copy thẳng thắn, cụ thể, có chất tự giễu nhẹ đúng giọng mockumentary *Chiến Thần Đọc Vị*.

### Don'ts:
- **Don't** dùng gradient tím/xanh, glow, emoji thay icon, eyebrow chip, nhãn `01/02/03` trang trí, chữ serif nghiêng ở hero, `border-left` màu làm điểm nhấn hoặc card lồng card.
- **Don't** dùng font `Inter`, nền `#F7F4EE`, hoặc lặp lại ẩn dụ âm nhạc (“một nhịp chung”, “một tần số”, “bản hòa âm”, “nốt nhạc”).
- **Don't** thêm framework CSS/JS nặng hay thay thế ảnh/video thật bằng hình minh họa chung chung.
