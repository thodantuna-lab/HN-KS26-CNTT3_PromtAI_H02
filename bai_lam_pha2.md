# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 09
- **Họ tên:**Trần Minh Quân
- **Lớp:**CNTT3
- **Link repository Pha2:**https://github.com/thodantuna-lab/HN-KS26-CNTT3_PromtAI_H02
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Gemini

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt chỗ workshop ra JSON

**KET QUA AI**

```text
[
  {
    "ma_lop": "NANGOM",
    "ngay_hoc": "2026-12-13",
    "nguoi_lon": 2,
    "tre_em": 1,
    "ca_hoc": "chieu",
    "ghi_chu": null
  },
  {
    "ma_lop": "BANXOAY",
    "ngay_hoc": "2027-01-10",
    "nguoi_lon": 3,
    "tre_em": 0,
    "ca_hoc": null,
    "ghi_chu": "1 người bị đau cổ tay"
  },
  {
    "ma_lop": "VEGOM",
    "ngay_hoc": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "ca_hoc": "sang",
    "ghi_chu": "1 bạn đi xe lăn"
  }
]
```

**Link trò chuyện:**https://share.gemini.google/J70YrQS1fj3D

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Dưới đây là chi tiết tính toán báo giá cho lớp học BANXOAY (Đơn giá người lớn: 550.000 đồng) theo đúng trình tự quy định:

- Tiền người lớn: Nhóm có 5 người lớn.
  Phép tính: 5 × 550.000 = 2.750.000 đồng

- Tiền trẻ em: Nhóm có 2 trẻ em trong độ tuổi từ 6 đến 12 tuổi (8 tuổi và 12 tuổi) được tính 70% giá người lớn; bé 4 tuổi đi kèm được miễn phí.
  Đơn giá 1 trẻ em (6–12 tuổi): 550.000 × 70% = 385.000 đồng
  Phép tính: (2 × 385.000) + (1 × 0) = 770.000 đồng

- Tiền học: Tổng học phí của người lớn và trẻ em trước giảm giá.
  Phép tính: 2.750.000 + 770.000 = 3.520.000 đồng

- Giảm giá nhóm: Nhóm có đủ 5 người lớn trở lên nên được giảm 5% trên tổng tiền học.
  Phép tính: 3.520.000 × 5% = 176.000 đồng

- Phí nung và giao: Nhóm đăng ký nung và giao 4 sản phẩm (80.000 đồng/sản phẩm, không áp dụng giảm giá).
  Phép tính: 4 × 80.000 = 320.000 đồng

- Tổng tiền: Tiền học sau giảm giá cộng với phí nung và giao.
  Tiền học sau giảm giá: 3.520.000 - 176.000 = 3.344.000 đồng
  Phép tính tổng: 3.344.000 + 320.000 = 3.664.000 đồng

[RESULT: 3.664.000 đồng]
```

**Link trò chuyện:**https://share.gemini.google/qGSOk96d1YzL

### b) Kiểm tra kết quả AI

Kết quả đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "hong_san_pham",
  "so_khach": 3,
  "so_san_pham_bi_hong": 5,
  "tom_tat": "Khách nhận hàng có 5/6 sản phẩm gốm bị nứt vỡ, yêu cầu giải quyết."
}
```

**Link trò chuyện:**https://share.gemini.google/Emyj8xvuSoHN

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| :--- | :--- | :--- | :--- |
| **Đúng thông tin (50%)** | 0 / 5.0 | **Câu bị lỗi 1:** "Lớp vẽ gốm bên em 200k thôi nè"<br>**Lý do sai:** Báo sai giá chuẩn (250.000 đồng/người lớn).<br><br>**Câu bị lỗi 2:** "Chị đổi trước 1 ngày thì free nha chị."<br>**Lý do sai:** Báo sai chính sách đổi lịch. Đổi trước 1 ngày (24 giờ) thuộc khung từ 12 đến dưới 48 giờ, mất phí 30.000 đồng/người chứ không miễn phí. | "Dạ, học phí lớp vẽ gốm bên em là 250.000 đồng/người lớn ạ. Về chính sách đổi lịch, nếu chị báo đổi trước giờ học 1 ngày (24 giờ), mức phí áp dụng là 30.000 đồng/người ạ (bên em chỉ miễn phí khi đổi trước từ 48 giờ trở lên)." |
| **Đầy đủ (30%)** | 1.5 / 3.0 | **Câu bị lỗi:** "Có gì chị nhắn em nha!"<br>**Lý do sai:** Dù đã trả lời được 2 ý hỏi của khách (dù sai thông tin) nhưng thiếu hoàn toàn lời mời khách cung cấp ngày học, ca học và số lượng người tham gia để tiến hành đặt chỗ. | "Chị vui lòng cho em xin thông tin về ngày học, ca học và số lượng người tham gia để em hỗ trợ kiểm tra và giữ chỗ cho mình nhé ạ!" |
| **Giọng điệu (20%)** | 0.5 / 2.0 | **Câu bị lỗi:** "Hi chị ơi! Lớp vẽ gốm bên em 200k thôi nè, vui lắm luôn. Chị đổi trước 1 ngày thì free nha chị. Có gì chị nhắn em nha!"<br>**Lý do sai:** Sử dụng hàng loạt từ ngữ suồng sã, thiếu chuyên nghiệp trong giao tiếp chăm sóc khách hàng ("Hi", "200k", "thôi nè", "vui lắm luôn", "free", "nha chị", "nha"). | "Dạ em chào chị ạ! Lớp vẽ gốm bên em có mức học phí là 250.000 đồng/người lớn. Nếu chị cần đổi lịch trước giờ học 1 ngày (24 giờ), phí đổi lịch là 30.000 đồng/người ạ. Chị cho em xin ngày học, ca học và số người tham gia để em hỗ trợ đặt chỗ cho chị nhé!" |
| **Tổng điểm** | **2.0 / 10** | — | — |
```

**Link trò chuyện:**https://share.gemini.google/80eToIYa5TEt
