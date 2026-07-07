# Phân tích & Lựa chọn  
## Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting

---

## 1. Đáp án lựa chọn: **Phương án C**

Phương án đúng là **C**.

Phương án C thể hiện đúng tư duy **Iterative Prompting** vì người dùng không bỏ cuộc, không bắt đầu lại một cách ngẫu nhiên, mà tiếp tục làm việc trên chính kết quả AI đã trả về. Người dùng đánh giá kết quả, chỉ ra điểm chưa đạt yêu cầu và đưa thêm chỉ dẫn cụ thể để AI cải thiện câu trả lời.

---

## 2. Vì sao phương án C đúng với quy trình Iterative Prompting?

Iterative Prompting là kỹ thuật đặt prompt theo hướng lặp lại và cải tiến dần. Thay vì kỳ vọng AI đưa ra kết quả hoàn hảo ngay từ lần đầu, người dùng cần biết cách phản hồi, sửa hướng và bổ sung yêu cầu để AI tối ưu kết quả.

Quy trình này gồm 3 bước chính:

---

### 2.1. Đánh giá kết quả AI trả về

Ở lượt đầu tiên, AI sinh ra hàm kiểm tra số nguyên tố bằng cách duyệt từ `2` đến `n - 1`.

Cách làm này vẫn có thể đúng về mặt logic, nhưng chưa tối ưu về hiệu năng. Với số nhỏ, chương trình có thể chạy bình thường. Tuy nhiên, với số lớn, vòng lặp chạy quá nhiều lần nên thời gian xử lý chậm.

Ví dụ, nếu kiểm tra số `1_000_000_007`, thuật toán duyệt đến `n - 1` sẽ phải kiểm tra gần một tỷ lần lặp. Đây là cách làm kém hiệu quả.

---

### 2.2. Nhận diện lỗi hoặc điểm chưa tối ưu

Phương án C chỉ rõ vấn đề:

> Vòng lặp chạy đến `n - 1` quá chậm đối với số lớn.

Đây là bước rất quan trọng trong Iterative Prompting. Người dùng không chỉ nói chung chung như “code chưa tốt” hoặc “sửa lại đi”, mà chỉ ra chính xác phần cần cải thiện.

Lỗi ở đây không phải lỗi cú pháp, mà là lỗi về hiệu năng thuật toán. Thuật toán ban đầu có độ phức tạp gần tương đương **O(n)**, vì phải duyệt qua rất nhiều số từ `2` đến `n - 1`.

---

### 2.3. Tinh chỉnh prompt bằng chỉ dẫn cụ thể

Phương án C tiếp tục đưa ra hướng sửa rõ ràng:

> Yêu cầu sửa vòng lặp chỉ chạy đến căn bậc hai của `n` để giảm độ phức tạp thuật toán từ `O(n)` xuống `O(sqrt(n))`.

Đây là phần thể hiện rõ nhất tư duy Prompt lặp. Người dùng không chỉ yêu cầu AI “làm tốt hơn”, mà cung cấp luôn tiêu chí tối ưu cụ thể:

- Chỉ duyệt từ `2` đến `Math.sqrt(n)`.
- Giảm số lần lặp.
- Tối ưu độ phức tạp từ `O(n)` xuống `O(sqrt(n))`.

Lý do chỉ cần kiểm tra đến căn bậc hai của `n` là vì nếu `n` có một ước số lớn hơn căn bậc hai, thì chắc chắn nó cũng có một ước số nhỏ hơn hoặc bằng căn bậc hai. Vì vậy, không cần duyệt đến `n - 1`.

---

## 3. Ví dụ prompt phản hồi tối ưu theo phương án C

```text
Code bạn viết đã đúng về mặt logic cơ bản, nhưng chưa tối ưu hiệu năng vì vòng lặp đang chạy từ 2 đến n - 1. Cách này có độ phức tạp O(n) và sẽ rất chậm khi kiểm tra các số lớn.

Hãy tối ưu lại hàm kiểm tra số nguyên tố bằng cách chỉ duyệt từ 2 đến căn bậc hai của n, sử dụng Math.sqrt(n), để giảm độ phức tạp xuống O(sqrt(n)).

Vui lòng giải thích ngắn gọn vì sao chỉ cần kiểm tra đến căn bậc hai của n và cung cấp lại mã Java đã tối ưu.
```

Prompt phản hồi này tốt vì vừa đánh giá kết quả cũ, vừa chỉ ra lỗi, vừa đưa yêu cầu chỉnh sửa cụ thể.

---

## 4. Vì sao phương án A không hiệu quả?

Phương án A:

> Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

Phương án này không đúng với tư duy Iterative Prompting vì người dùng dừng quá trình tương tác ngay khi AI trả lời chưa đạt.

Trong thực tế, AI có thể đưa ra kết quả ban đầu chưa tối ưu nếu prompt chưa đủ rõ. Điều quan trọng là người dùng cần biết cách phản hồi để AI cải thiện câu trả lời.

Phương án A không hiệu quả vì:

- Không đánh giá và phản hồi lại kết quả AI.
- Không chỉ ra lỗi cụ thể trong thuật toán.
- Không tận dụng khả năng sửa đổi theo yêu cầu của AI.
- Làm mất cơ hội cải thiện kết quả thông qua prompt lặp.

Hệ quả là người dùng phải tự làm lại toàn bộ, trong khi chỉ cần một prompt tinh chỉnh tốt là AI có thể sửa đúng hướng.

---

## 5. Vì sao phương án B không hiệu quả?

Phương án B:

> Tiếp tục mở một phiên chat mới từ đầu và dán lại prompt ban đầu nhưng đổi từ viết hoa, hy vọng AI sẽ tự hiểu và trả về kết quả khác tốt hơn.

Phương án này cũng không đúng với Iterative Prompting vì người dùng không cung cấp thông tin mới có giá trị. Việc mở chat mới và viết hoa prompt không giúp AI hiểu rõ hơn yêu cầu tối ưu thuật toán.

Phương án B không hiệu quả vì:

- Làm mất ngữ cảnh từ lượt trả lời trước.
- Không chỉ ra đoạn code cũ sai hoặc chưa tối ưu ở đâu.
- Không nêu rõ cần chuyển từ duyệt đến `n - 1` sang duyệt đến `Math.sqrt(n)`.
- Không đưa tiêu chí cải thiện cụ thể về độ phức tạp thuật toán.

Hệ quả là AI có thể tiếp tục trả về cùng một kiểu code chưa tối ưu, vì prompt ban đầu vẫn không thay đổi về nội dung cốt lõi.

---

## 6. Kết luận

Phương án **C** là lựa chọn đúng nhất vì thể hiện đầy đủ quy trình **Iterative Prompting**:

- **Đánh giá:** Nhận ra code AI trả về chạy được nhưng chưa tối ưu.
- **Nhận diện lỗi:** Chỉ rõ vòng lặp từ `2` đến `n - 1` quá chậm với số lớn.
- **Tinh chỉnh:** Yêu cầu sửa thuật toán chỉ duyệt đến `Math.sqrt(n)` để giảm độ phức tạp từ `O(n)` xuống `O(sqrt(n))`.

Trong khi đó, phương án A là bỏ cuộc quá sớm, còn phương án B chỉ lặp lại prompt cũ mà không bổ sung thông tin quan trọng. Vì vậy, cả A và B đều không mang lại hiệu quả thực tế bằng phương án C.
