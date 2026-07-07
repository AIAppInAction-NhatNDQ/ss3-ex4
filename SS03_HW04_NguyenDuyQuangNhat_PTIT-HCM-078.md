# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

## Đáp án lựa chọn: **C**

---

## Phân tích chi tiết tại sao phương án C thể hiện đúng tư duy Iterative Prompting

Phương án C thể hiện đúng quy trình **Iterative Prompting** (Đánh giá → Nhận diện lỗi → Tinh chỉnh):

| Bước | Nội dung trong phương án C | Giải thích |
|---|---|---|
| **1. Đánh giá (Evaluate)** | "Vòng lặp chạy đến n-1 quá chậm đối với số lớn" | Xác định chính xác điểm yếu hiệu năng trong code AI vừa sinh. |
| **2. Nhận diện lỗi (Identify)** | Chỉ ra cụ thể vấn đề: vòng lặp duyệt toàn bộ từ 2 đến n-1 gây độ phức tạp O(n). | Nhận diện chính xác gốc rễ của sự chậm chạp. |
| **3. Tinh chỉnh (Refine)** | "Yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của n để giảm độ phức tạp từ O(n) xuống O(sqrt(n))" | Đưa ra chỉ dẫn cụ thể, có thể đo lường được (độ phức tạp). |

Ba đặc điểm quan trọng của Iterative Prompting mà phương án C đáp ứng:
- **Giữ nguyên phiên chat cũ**: Duy trì ngữ cảnh, AI nhớ code đã sinh và lịch sử hội thoại.
- **Phản hồi mang tính xây dựng**: Chỉ ra điểm chưa tốt + đề xuất giải pháp cụ thể.
- **Chỉ dẫn có căn cứ kỹ thuật**: Cung cấp thông số thuật toán (O(n) → O(sqrt(n))) và kỹ thuật (dùng Math.sqrt(n)).

---

## Phân tích tại sao hai phương án kia không mang lại hiệu quả thực tế

### Phương án A: Bỏ cuộc và tự viết lại code tối ưu bằng tay

- **Sai bản chất ý tưởng của Iterative Prompting**: Kỹ thuật Prompt lặp là tận dụng AI để tinh chỉnh dần, không phải từ bỏ khi gặp kết quả chưa tốt.
- **Lãng phí thời gian**: Người dùng đã mất thời gian viết prompt ban đầu và chờ AI phản hồi, việc bỏ cuộc khiến công sức đó trở nên vô ích.
- **Chưa tận dụng khả năng học của AI**: AI có thể cải thiện nếu được chỉ dẫn đúng, đặc biệt khi vấn đề được chỉ ra rõ ràng trong cùng phiên chat.
- **Phản ánh tư duy "từ bỏ" hơn là "kiên nhẫn tinh chỉnh"**: Không phù hợp với quy trình làm việc chuyên nghiệp với AI.

### Phương án B: Mở phiên chat mới và dán lại prompt với chữ viết hoa

- **Mất ngữ cảnh hoàn toàn**: AI không nhớ code lần trước đã sinh, phải bắt đầu lại từ đầu, lãng phí tài nguyên.
- **Thay đổi format chữ không thay đổi logic**: Viết hoa hay không viết hoa không làm thay đổi cách AI hiểu yêu cầu. AI vẫn sẽ sinh code đệ quy O(n) y hệt như lần đầu.
- **Không cung cấp thông tin mới**: Prompt không chứa bất kỳ chỉ dẫn bổ sung hay phản hồi nào về lần chạy trước, AI không có cơ sở để cải thiện.
- **Nguyên lý "cùng một prompt, cùng một kết quả"**: Không có sự thay đổi về nội dung, kết quả sẽ gần như giống hệt lần trước (deterministic với cùng tham số).

---

## Kết luận

**Phương án C** là lựa chọn duy nhất thể hiện đúng tư duy Iterative Prompting: giữ nguyên phiên chat → đánh giá kết quả → nhận diện vấn đề cụ thể → đưa ra chỉ dẫn tinh chỉnh có căn cứ kỹ thuật → nhận được code tối ưu hơn. Đây là quy trình làm việc chuyên nghiệp và hiệu quả cao nhất khi cộng tác với AI.
