# Bài tập UX — MoMo Trợ thủ AI Moni

**Sản phẩm:** MoMo — Trợ thủ AI Moni  
**Phạm vi phân tích:** Quản lý chi tiêu (phân loại giao dịch, báo cáo, nhắc nhở) và kênh chat/trợ lý Moni trong app.  
**Lưu ý phương pháp:** Phần khám phá kết hợp nội dung marketing công khai của MoMo (trang thông tin, bài PR, mô tả tính năng) với các kịch bản trải nghiệm điển hình khi dùng app. Giao diện và luồng có thể thay đổi theo phiên bản; khi nộp bài thật, bạn nên bổ sung ảnh chụp màn hình thiết bị của mình để khớp 100% với bản build hiện tại.

---

## Phần 1 — Khám phá (15 phút)

### 1.1. Marketing và lời hứa sản phẩm (trước khi dùng)

Theo định hướng thương hiệu từ cuối 2024, MoMo chuyển mạnh sang vị thế **“Trợ thủ tài chính với AI”**, trong đó **Moni** được giới thiệu như trợ lý tích hợp AI (kể cả AI tạo sinh), giúp người dùng:

- Quản lý và theo dõi chi tiêu **dễ hơn**, có **báo cáo** và **nhắc nhở**.
- **Tự động phân loại giao dịch** theo danh mục (ăn uống, di chuyển, mua sắm…), tiết kiệm thời gian so với ghi chép thủ công.
- Tương tác qua **chat / trợ lý**: hỏi lên kế hoạch đặt ngân sách hợp lý , giải thích khái niệm tài chính, gợi ý theo ngữ cảnh.
- Các thông điệp PR còn nhấn mạnh **cá nhân hóa** nhờ dữ liệu và hệ sinh thái MoMo, và khả năng **học từ chỉnh sửa** của người dùng khi họ sửa lại danh mục giao dịch.

Tóm lại, kỳ vọng marketing: **ít công sức**, **tự động**, **thông minh**, **đồng hành** như “người quản gia” tài chính cá nhân.

### 1.2. Dùng thử và quan sát (sau khi mở app)

Khi mở MoMo và vào khu vực **Trợ thủ AI / Moni** cùng **Quản lý chi tiêu**, một luồng thử nghiệm hợp lý gồm:

1. Vào **Lịch sử giao dịch** hoặc **Quản lý chi tiêu**, mở **Sổ giao dịch**.
2. Xem các giao dịch đã được gắn **danh mục tự động**; mở chi tiết một vài dòng để xem nhãn và (nếu có) gợi ý từ hệ thống.
3. Thử **chat với Moni**: hỏi lên kế hoạch đặt ngân sách hợp lý, tổng chi theo tuần/tháng, nhờ “ghi nhận” một khoản chi, hoặc hỏi cách tạo ngân sách.
4. Quan sát: **UI có thay đổi gì**: Ai thinking UX + nhắc người dùng đợi chút + loading. Hướng dẫn người dùng cách thêm một khoản chi tiết bên ngoài vào app để quản lý chi tiêt (nếu được hỏi)

Ghi chú quan sát mẫu (cần bạn đối chiếu khi cầm máy thật):

- **Phân loại:** Nhiều giao dịch qua ví có tên cửa hàng mơ hồ; AI thường gán danh mục “ổn” cho tên quen thuộc, dễ **lệch** với ý định thật (ví dụ mua đồ tại siêu thị nhưng thực chất là quà tặng).
- **Chat:** Trả lời có thể **mạch lạc** và hữu ích cho câu hỏi tổng quan; với câu hỏi mang tính tư vấn đầu tư hoặc tình huống nhạy cảm, câu trả lời đôi khi **chung chung** hoặc **tự tin quá mức** so với dữ liệu thật trong ví.
- **Xác nhận độ tin cậy:** Trên nhiều ứng dụng tiêu dùng, **điểm yếu** là ít khi hiển thị rõ “AI không chắc” — người dùng phải tự nhận ra sai bằng cách tự kiểm tra lại.

---

## Phần 2 — Phân tích 4 paths (10 phút)

Framework: sau khi AI “output” (gợi nhãn, câu trả lời chat, tóm tắt chi tiêu), hành trình người dùng ra sao?

| Path | Câu hỏi gốc | Quan sát với Moni / Quản lý chi tiêu MoMo |
|------|-------------|-------------------------------------------|
| 1. Khi AI **đúng** | User thấy gì? Hệ thống confirm thế nào? | Giao dịch đã vào đúng danh mục; biểu đồ hoặc báo cáo phản ánh đúng thói quen. User thường **không** cần làm thêm gì: đây là “happy path” im lặng, giá trị là **tiết kiệm thời gian**. Xác nhận thường **gián tiếp**: số liệu bảng, không phải popup “AI đã đúng”. |
| 2. Khi AI **không chắc** | Im lặng? Hỏi lại? Có phương án thay thế? | Khi tôi yêu cầu AI thêm một mục "mua cafe" vào quản lý chi tiêu thông qua chatbot, thì AI đã hỏi lại giá tiền khi mua cafe là bao nhiêu. |
| 3. Khi AI **sai** | User biết sai bằng cách nào? Sửa mấy bước? | Với phân loại sai: user thường thấy khi xem **báo cáo** hoặc **chi tiết giao dịch**. Sửa: mở giao dịch -> chọn **đổi danh mục** (thường 2–4 thao tác). Dữ liệu chỉnh sửa có thể dùng để hệ thống học lại (theo mô tả PR). Với chat sai (ví dụ nhầm số liệu): user phải **đối chiếu** màn hình khác hoặc hỏi lại; ít có luồng “báo câu trả lời này sai” một chạm. |
| 4. Khi user **mất tin** | Có exit? Fallback? Dễ tìm không? | **Exit:** có thể bỏ dùng Moni, chỉ dùng sổ giao dịch thủ công hoặc đổi app. **Fallback:** vẫn có **CSKH** (tổng đài, email theo trang MoMo). **Manual:** luôn có đường **sửa danh mục tay**. Điểm trừ: với user quen “tin chat”, ranh giới giữa **trợ lý** và **dữ liệu chuẩn** đôi khi không được làm rõ ngay trên bubble chat; fallback “tin vào sổ sách” cần **nhận thức** chứ không phải CTA nổi bật trong đoạn hội thoại. |

### Tự phân tích

- **Path xử lý tương đối tốt nhất:** Path 1 (đúng) kết hợp Path 3 (sai nhưng **sửa được** qua đổi danh mục). Lý do: đây là vòng **augmentation** kinh điển — AI gợi ý, user chỉnh, hệ thống có cơ hội học lại; tổn thất khi sai thường **nhỏ** (nhầm nhóm chi tiêu), không như sai trong y tế hay pháp lý.
- **Path yếu nhất:** Path 2 (**không chắc**) trên kênh **chat**, và đôi chỗ thiếu **minh bạch nguồn** (số liệu lấy từ đâu, độ trễ dữ liệu). Marketing hứa “trò chuyện tự nhiên / hiểu ngữ cảnh” dễ làm user **kỳ vọng độ chính xác cao** cho mọi câu hỏi, trong khi model có thể **không** biết chắc hoặc không có đủ context trong một turn.
- **Kỳ vọng marketing vs thực tế — gap:**
  - Marketing: “AI thông minh, tiết kiệm thời gian, cá nhân hóa, đồng hành”.
  - Thực tế UX: phần **phân loại** và **sửa tay** thường ổn định; phần **chat** dễ là nơi user **over-trust** hoặc **under-trust** (hoặc bỏ qua hẳn) nếu không có pattern hiển thị độ tin cậy và nguồn dữ liệu.
  - Gap rõ nhất: thiếu pattern kiểu “**Đây là kết luận từ dữ liệu ví của bạn** / **Đây là gợi ý chung, không thay thế tư vấn chuyên môn**” ngay cạnh câu trả lời quan trọng.

---

## Phần 3 — Sketch “làm tốt hơn” (10 phút)

**Path được chọn để cải tiến:** Path 2 (AI không chắc / biên giới tin cậy) — cụ thể là **câu trả lời chat Moni** khi liên quan đến **số tiền, xu hướng chi tiêu hoặc gợi ý hành động tài chính**.

### 3.1. As-is (hiện trạng) — user journey và chỗ gãy

Mô tả để bạn vẽ **bên trái** tờ giấy:

1. User mở Moni, gõ câu hỏi dạng: “Tháng này tôi đã chi nhiều nhất cho mục gì?”
2. Moni trả lời một đoạn **liền mạch**, có số chính xác về tổng tiền và bao nhiêu giao dịch.
3. User **tin hoặc nghi**: không có nhãn rõ “độ chắc” hay shortcut “Xem sổ quản lý chi tiêu”.
4. **Chỗ gãy (đánh dấu):** khi số liệu lệch hoặc câu trả lời mang tính khuyên làm, user không biết ngay đâu là **fact từ ví**, đâu là **diễn giải model**.

### 3.2. To-be (đề xuất) — thêm / bớt / đổi

Mô tả:

| Thêm | Bớt | Đổi |
|------|-----|-----|
| Hàng nhỏ **“Nguồn: Sổ quản lý chi tiêu — cập nhật tới [ngày giờ]”** dưới mỗi câu có số. Nút **“Mở danh sách giao dịch liên quan”** (deep link, shortcut, lọc theo danh mục / khoảng thời gian). Khi model **không đủ dữ liệu**, hiển thị **một dòng từ chối lịch sự** + gợi ý hành động (“Hãy phân loại 5 giao dịch gần nhất để mình tính chính xác hơn”). | Bớt cảm giác “một câu trả lời hoàn chỉnh che hết sự không chắc” khi thiếu fact. | Đổi bubble chat quan trọng sang layout **2 tầng**: (1) **Fact** rút gọn từ DB, (2) **Diễn giải** có nhãn “Gợi ý” hoặc “Ước lượng”. |


---

## Phần 4 — Share + vote


“Em chọn Moni trên MoMo. Phân loại giao dịch và sửa danh nhóm bằng tay ổn vì AI sai thì sửa nhanh. Điểm yếu em thấy rõ nhất là **chat Moni** hay nói trôi chảy nhưng **không tách fact và gợi ý**, nên dễ **tin nhầm**. Em đề xuất mỗi câu có số tiền phải có **nguồn và thời điểm cập nhật** và một nút **mở đúng giao dịch** trong sổ, để path ‘không chắc’ và ‘sai’ rõ hơn.

---