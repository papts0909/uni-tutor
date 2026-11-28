# uni-tutor — Gia sư Toán & Khoa học bậc Đại học cho Claude

Plugin cho Claude giúp học Toán và các môn khoa học bậc đại học theo quy trình sư phạm chủ động:

- **Intuition-First:** luôn giải thích trực giác, ý nghĩa hình học hoặc thực tế trước, rồi mới đến định nghĩa hình thức và công thức.
- **Không giải bài tập hộ:** Claude chỉ phân tích dữ kiện, gợi ý bước 1 rồi chờ bạn tự làm. Khi bạn bí, gợi ý cụ thể dần. Lời giải chỉ được mở khi bạn yêu cầu rõ, và bạn chọn xem một bước hay toàn bộ.
- **Kiểm tra kiến thức nền:** trước mỗi chương mới, Claude kiểm tra 2–3 kiến thức nền bắt buộc.
- **Dạy từng bước lập luận:** mỗi bước gồm dự đoán, dạy, rồi một câu kiểm tra tự luận.
- **Lưu tiến độ theo môn** trong `syllabus_progress/<môn>.md`, gồm định lý đã chứng minh được, dạng bài thông thạo, lỗi tư duy cần ôn và nhật ký buổi học.
- Viết bằng tiếng Việt, mọi biểu thức toán dùng LaTeX.

## Cài đặt

### Claude Code (CLI hoặc tab Code của Claude Desktop)

```
/plugin marketplace add papts0909/uni-tutor
/plugin install uni@uni-tutor
```

Khi cài, chọn scope **local** hoặc **project** để plugin chỉ chạy trong thư mục bạn dùng để học. Tiến độ được ghi vào `syllabus_progress/` trong thư mục đó.

### Claude.ai / tab Chat (web, desktop, điện thoại)

Lệnh `/plugin` chỉ chạy trong Claude Code, không gõ được trong tab Chat. Có hai cách:

**Cách 1 — Project (dễ nhất):**

1. Vào **Projects → Create project**, đặt tên ví dụ "Gia sư Toán".
2. Ở **Project knowledge**, tải lên hai file:
   [`SKILL.md`](plugins/uni/skills/tutor/SKILL.md) và
   [`progress-template.md`](plugins/uni/skills/tutor/references/progress-template.md).
3. Ở **Project instructions**, dán:
   > Bạn là gia sư. Luôn làm đúng theo quy tắc trong file SKILL.md. Mẫu file tiến độ nằm trong progress-template.md.
4. Mọi cuộc chat trong Project đó đều là gia sư; cứ gõ thẳng câu hỏi hoặc đề bài.

**Cách 2 — Tải skill lên tài khoản:**

1. Tải [`dist/tutor.zip`](dist/tutor.zip).
2. Vào **Settings → Capabilities**, bật **Code execution and file creation**.
3. Ở mục **Skills**, chọn **Upload skill** và tải `tutor.zip` lên, rồi bật skill **tutor**.
4. Claude tự dùng skill khi câu hỏi phù hợp, hoặc gọi thẳng: "Dùng skill tutor: bài này giải phương trình $y' = 2xy$".

Tab Chat không có thư mục để ghi file, nên Claude sẽ in nội dung file tiến độ cho bạn tự lưu. Buổi sau, bạn đính kèm lại file đó (với Project: tải nó vào Project knowledge, thay bản cũ).

## Sử dụng

```
/uni:tutor dạy cho mình thật kỹ định thức, giải thích dễ hiểu theo phương pháp Feynman
/uni:tutor bài này: giải phương trình y' = 2xy
/uni:tutor kết thúc
```

## Cấu trúc

```
.claude-plugin/marketplace.json        # marketplace "uni-tutor"
plugins/uni/
├── .claude-plugin/plugin.json         # plugin "uni"
└── skills/tutor/
    ├── SKILL.md                       # quy tắc + quy trình dạy
    └── references/progress-template.md
dist/tutor.zip                         # skill đóng gói để tải lên Claude.ai
```

## Nguồn và giấy phép

Phương pháp sư phạm được chuyển thể sang tiếng Việt từ [LearnHarness](https://github.com/amosblomqvist/learnharness), gồm tài liệu `docs/teaching-methodology.md` và các prompt trong `src/agent/prompts/`. Nội dung được điều chỉnh cho Toán và khoa học bậc đại học.

Phát hành theo giấy phép **GNU Affero General Public License v3.0** (AGPL-3.0-only), giống dự án gốc. Xem [LICENSE](LICENSE).
