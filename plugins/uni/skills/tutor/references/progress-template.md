# Mẫu tiến độ học tập

## Mẫu mục lục — `syllabus_progress/README.md`

```markdown
# Tiến độ học tập — mục lục

Mỗi môn một file `syllabus_progress/<môn>.md` (tên kebab-case không dấu).

| Môn | File | Cập nhật gần nhất |
| --- | --- | --- |
| Đại số tuyến tính | [dai-so-tuyen-tinh.md](dai-so-tuyen-tinh.md) | YYYY-MM-DD |
```

## Mẫu file môn — `syllabus_progress/<môn>.md`

```markdown
# <Tên môn>

## Định lý / khái niệm đã chứng minh được

| Định lý / khái niệm | Phát biểu | Ngày | Bằng chứng |
| --- | --- | --- | --- |
| Định lý giá trị trung bình | $f$ liên tục trên $[a,b]$, khả vi trên $(a,b)$ $\Rightarrow \exists c \in (a,b): f'(c) = \frac{f(b)-f(a)}{b-a}$ | YYYY-MM-DD | Tự giải thích được qua hình cát tuyến song song tiếp tuyến; áp dụng đúng cho $f(x) = x^3$ |

## Dạng bài đã giải thông thạo

| Dạng bài | Phương pháp cốt lõi | Số bài tự giải | Lần gần nhất |
| --- | --- | --- | --- |
| PTVP tách biến | Đưa về $g(y)\,dy = h(x)\,dx$ rồi tích phân hai vế | 3 | YYYY-MM-DD |

## Lỗi tư duy cần ôn lại

| Mô hình sai | Ví dụ | Phát hiện | Trạng thái |
| --- | --- | --- | --- |
| Coi $\frac{d}{dx} f(g(x)) = f'(g(x))$, quên nhân $g'(x)$ | Tính $\frac{d}{dx}\sin(x^2) = \cos(x^2)$ | YYYY-MM-DD | cần ôn |
| ... | ... | YYYY-MM-DD | đã khắc phục (YYYY-MM-DD) — làm đúng $\frac{d}{dx} e^{3x}$ ở buổi sau |

## Nhật ký buổi học

### YYYY-MM-DD
- Đã học: ...
- Bước / lời giải được mở khóa: ... (hoặc "không")
- Dừng ở: ...
- Buổi sau: ...
```
