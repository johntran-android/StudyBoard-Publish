# 🛠 Sắp quay: từ công thức tới code

Mỗi bài dưới đây lấy một kết quả đã học trong sách, viết lại bằng numpy với **dữ liệu giả biết trước đáp án**, rồi kiểm xem code có ra đúng điều đã chứng minh không. Học xong một công thức, tự cài được nó mới là hiểu.

> **Luật của danh sách này:** bài tập CS229 là việc chính. Mạch code tối đa **một video mỗi tuần**, chỉ quay bài dính với thứ vừa học hoặc bài tập sắp cần, không quay cho đủ số. Cứ vài bài dữ liệu giả lại có **một bài dữ liệu thật**: tự đặt câu hỏi, tự làm sạch, tự chọn cách đo.

## 🎯 Đích đến: hai project đỉnh

Mạch code và bài tập assignment là giàn giáo. Đích đến là hai project tự huấn luyện, tự đánh giá, quay thành chuỗi video giải thích mọi quyết định bằng lý thuyết, làm tuần tự, không song song, không mở project hai khi project một chưa khép vòng.

**Project 1 — Mô hình ngôn ngữ.** Reproduce một mô hình nhỏ có đáp án kiểm chứng (loss, perplexity), rồi biến thể tự chọn: dữ liệu tiếng Việt, bộ đánh giá tự thiết kế trước khi huấn luyện. Kết thúc bằng báo cáo đánh giá trung thực: loss, perplexity, ví dụ sinh ra, điểm gãy. Quay từng bước, giải thích mọi quyết định: tokenizer, learning rate, kiến trúc, cách đo.

**Project 2 — Mô hình diffusion.** Reproduce DDPM quy mô nhỏ, rồi biến thể tự chọn. Đánh giá bằng FID cộng kiểm tra định tính có kỷ luật. Quay từng bước, giải thích lịch nhiễu, quá trình Markov và suy luận Bayes đứng sau nó.

Bayes không phải project thứ ba; nó là sợi chỉ chạy xuyên qua cả hai, trong cách đánh giá và giải thích.

Thứ tự đi tới đích: assignment CS229, CS231n, CS224n là đường vào (khoảng hai tháng), mạch code một video mỗi tuần là cầu nối, bài dữ liệu thật đầu tiên ngay sau bài normal equation. Đẳng cấp của hai project này không nằm ở tên mô hình, mà ở cách làm: tự làm thật trên dữ liệu thật, hỏng thật, đo thật, và giải thích được mọi thứ bằng lý thuyết đã học. Xong cả hai là lưng vốn để đời, như cày xong Bishop và Casella.

## ▶ Bắt đầu ở đây: 5 bài

| # | Bài | Vì sao trước |
|---|---|---|
| 1 | [Tự kiểm chứng normal equation bằng numpy](#normal-eq) | Nối thẳng sáu video chương 1 CS229, và là nền cho bài dữ liệu thật đầu tiên. |
| 2 | [Tự viết batch gradient descent và SGD (quy tắc LMS)](#lms) | Cùng chương, thấy tận mắt batch và SGD hội tụ khác nhau. |
| 3 | [Nhiễu Gauss cho bình phương, nhiễu Laplace cho trị tuyệt đối](#gauss-laplace-noise) | Khép chương 1: chọn hàm mất mát là chọn giả định về nhiễu. |
| 4 | [CLT: n bao nhiêu thì đủ "chuông"? Và Cauchy thì không bao giờ](#clt-cauchy) | Thấy định lý giới hạn trung tâm đúng ở đâu và gãy ở đâu. |
| 5 | [Backprop cho mạng 2 tầng tanh, tự viết và tự kiểm](#backprop) | Tự viết backprop và kiểm gradient: bằng chứng nặng nhất cho phía học máy. |

**Bài dữ liệu thật đầu tiên:** làm xong bài 1 trên dữ liệu giả, chạy lại normal equation trên một bộ dữ liệu thật nhỏ, tự chọn câu hỏi, đo sai số trên phần dữ liệu để riêng.

## Kho chọn (không phải danh sách phải làm hết)

⭐ = 21 bài đáng chọn khi tới đúng chỗ trong sách.

**Cách đọc mỗi bài:** *Vì sao đáng làm* (điều làm video này hay) · *Code kiểm chứng* (làm gì) · *Chỗ dễ sai* (điểm nhấn của video).

[← Về trang chính](README.md) · [▶ Video bài giảng toán](https://studyboard.app/lectures/)

| Sách | Số bài | ⭐ |
|---|---|---|
| [CS229](#cs229) | 3 | 3 |
| [MIT 18.06](#mit-1806) | 3 | 0 |
| [Casella](#casella) | 28 | 5 |
| [Bishop](#bishop) | 26 | 6 |
| [Nocedal](#nocedal) | 24 | 7 |

## CS229

<a id="normal-eq"></a>

### ⬜ 1. Tự kiểm chứng normal equation bằng numpy ⭐

<a href="https://www.youtube.com/watch?v=joRr5-iQwSc"><img src="https://i.ytimg.com/vi/joRr5-iQwSc/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 1 Linear Regression · **Độ khó:** dễ  
**Nối từ video:** [Tại sao chiếu y lên không gian cột suy ra normal equation?](https://www.youtube.com/watch?v=joRr5-iQwSc) · [Làm sao dùng vi phân ma trận để tìm nghiệm normal equation?](https://www.youtube.com/watch?v=kcJ_nArR8b4)  
**Vì sao đáng làm:** Nối thẳng từ video chứng minh: người xem thấy công thức trên giấy chạy ra đúng số. 30 phút, 10 dòng code, hợp để mở màn loạt "công thức → code".  
**Code kiểm chứng:** Đặt trước θ = (2, −3), sinh X và y = Xθ + nhiễu, giải θ = (XᵀX)⁻¹Xᵀy rồi so với θ đặt trước và với np.linalg.lstsq.  
**Chỗ dễ sai:** Quên cột toàn số 1 thì θ lệch hẳn; np.linalg.inv và np.linalg.solve cho kết quả khác nhau khi XᵀX gần suy biến.

<br clear="right">

<a id="lms"></a>

### ⬜ 2. Tự viết batch gradient descent và SGD (quy tắc LMS) ⭐

<a href="https://www.youtube.com/watch?v=sqzGZXxg4dU"><img src="https://i.ytimg.com/vi/sqzGZXxg4dU/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 1 Linear Regression · **Độ khó:** dễ  
**Nối từ video:** [Làm sao suy ra quy tắc cập nhật LMS từ gradient descent?](https://www.youtube.com/watch?v=sqzGZXxg4dU) · [Vì sao Stochastic Gradient Descent nhanh hơn Batch Gradient Descent?](https://www.youtube.com/watch?v=7CkjGmaO5UA)  
**Vì sao đáng làm:** Đây là vòng lặp huấn luyện của mọi mô hình học sâu, viết tay một lần là hết sợ. Hình đường lỗi của batch so với SGD nói nhiều hơn một trang lý thuyết.  
**Code kiểm chứng:** Cài cả hai, vẽ hàm lỗi theo số lần cập nhật, xem cả hai về gần nghiệm normal equation.  
**Chỗ dễ sai:** Learning rate hơi lớn là phân kỳ; SGD không đứng yên ở đáy mà dao động quanh đó.

<br clear="right">

<a id="gauss-laplace-noise"></a>

### ⬜ 3. Nhiễu Gauss cho bình phương, nhiễu Laplace cho trị tuyệt đối ⭐

<a href="https://www.youtube.com/watch?v=gmMGJ9dlX0A"><img src="https://i.ytimg.com/vi/gmMGJ9dlX0A/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 1 Linear Regression · **Độ khó:** vừa  
**Nối từ video:** [Vì sao hồi quy tuyến tính dùng tổng bình phương sai số?](https://www.youtube.com/watch?v=gmMGJ9dlX0A) · [Tại sao cực tiểu tổng bình phương sai số tương đương MLE?](https://www.youtube.com/watch?v=9bqQuZJyQdk)  
**Vì sao đáng làm:** Trả lời bằng hình cho câu hỏi của video 1.3: "vì sao bình phương?". Một điểm ngoại lai kéo lệch cả đường là cảnh người xem nhớ lâu.  
**Code kiểm chứng:** Sinh dữ liệu với nhiễu Gauss rồi nhiễu Laplace, khớp bằng tổng bình phương và tổng trị tuyệt đối, so hai đường.  
**Chỗ dễ sai:** Thêm vài điểm ngoại lai: bình phương bị kéo lệch mạnh, trị tuyệt đối thì gần như không.

<br clear="right">

## MIT 18.06

<a id="proj-matrix"></a>

### ⬜ 4. Ma trận chiếu P: kiểm P² = P, Pᵀ = P bằng numpy

<a href="https://www.youtube.com/watch?v=GaugfLdPv3I"><img src="https://i.ytimg.com/vi/GaugfLdPv3I/mqdefault.jpg" width="240" align="right"></a>

**Mục:** Lecture 15–16 · **Độ khó:** dễ  
**Nối từ video:** [Làm sao tìm ma trận chiếu lên không gian cột C(A)?](https://www.youtube.com/watch?v=GaugfLdPv3I) · [Chiếu lên 1D subspace span{a}. Vì sao ma trận chiếu luôn đối xứng và có P² = P?](https://www.youtube.com/watch?v=N3lyFCha--0) · [Vì sao b ∈ C(A) thì Pb = b, b ⟂ C(A) thì Pb = 0, và I − P chiếu lên N(Aᵀ)?](https://www.youtube.com/watch?v=ZmxPWbZiJHs)  
**Vì sao đáng làm:** Mọi tính chất đã chứng minh trên bảng thành vài dòng kiểm tra có/không. Ngắn, chắc, hợp làm video 10 phút.  
**Code kiểm chứng:** Dựng P = A(AᵀA)⁻¹Aᵀ cho một A ngẫu nhiên, kiểm P² = P, Pᵀ = P, Pb = b khi b ∈ C(A) và (I − P)b vuông góc với C(A).  
**Chỗ dễ sai:** So số thực bằng == là sai: phải dùng np.allclose.

<br clear="right">

<a id="four-subspaces"></a>

### ⬜ 5. Bốn không gian con của một ma trận, tính bằng máy

<a href="https://www.youtube.com/watch?v=fdjo2Nbwk2E"><img src="https://i.ytimg.com/vi/fdjo2Nbwk2E/mqdefault.jpg" width="240" align="right"></a>

**Mục:** Lecture 10, 14 · **Độ khó:** vừa  
**Nối từ video:** [Tại sao Left Nullspace vuông góc với Column Space?](https://www.youtube.com/watch?v=fdjo2Nbwk2E) · [Tại sao row space và null space luôn trực giao với nhau?](https://www.youtube.com/watch?v=GomcsySSQCw) · [Tại sao ma trận khử E cho biết cơ sở Left Nullspace?](https://www.youtube.com/watch?v=x6hV9XYOkH8)  
**Vì sao đáng làm:** Bức tranh lớn nhất của 18.06 mà người học hay chỉ thuộc lòng. Thấy số chiều cộng lại đúng n và m trên máy làm nó thành thật.  
**Code kiểm chứng:** Dùng scipy.linalg.null_space và rank để lấy cơ sở của bốn không gian, kiểm số chiều r, n − r, m − r và tính vuông góc.  
**Chỗ dễ sai:** Rank tính bằng số thực phụ thuộc ngưỡng: một ma trận "gần" hạng thấp có thể ra rank đầy đủ.

<br clear="right">

<a id="ata-invertible"></a>

### ⬜ 6. Khi nào AᵀA khả nghịch: thử cột phụ thuộc

<a href="https://www.youtube.com/watch?v=gkxPk7hBGNE"><img src="https://i.ytimg.com/vi/gkxPk7hBGNE/mqdefault.jpg" width="240" align="right"></a>

**Mục:** Lecture 9, 14 · **Độ khó:** vừa  
**Nối từ video:** [Khi Ax=b vô nghiệm, điều kiện nào để A^T A khả nghịch?](https://www.youtube.com/watch?v=gkxPk7hBGNE) · [Tại Sao Rank = n Thì Không Có Biến Tự Do?](https://www.youtube.com/watch?v=NrYt3dlnowY)  
**Vì sao đáng làm:** Đa cộng tuyến là lỗi gặp thật khi làm hồi quy trên dữ liệu thật. Video cho thấy máy "im lặng sai", bài học đáng giá cho người làm dữ liệu.  
**Code kiểm chứng:** Cho A có hai cột gần trùng nhau, xem det, số điều kiện và nghiệm least squares thay đổi ra sao.  
**Chỗ dễ sai:** np.linalg.inv không báo lỗi mà trả về số khổng lồ: đọc số điều kiện trước khi tin nghiệm.

<br clear="right">

## Casella

<a id="birthday"></a>

### ⬜ 7. Bài toán ngày sinh: mô phỏng và công thức đếm

**Mục:** 1.2.3 Counting · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Kết quả phản trực giác (23 người đã quá 50%), mở đầu rất cuốn cho một loạt video xác suất bằng code.  
**Code kiểm chứng:** Mô phỏng xác suất có ít nhất hai người trùng sinh nhật theo số người, chồng lên công thức 1 − 365!/((365 − n)!·365ⁿ).  
**Chỗ dễ sai:** Tính 365! trực tiếp là tràn số: phải nhân dần từng thừa số, hoặc dùng log.

<br clear="right">

<a id="monty-hall"></a>

### ⬜ 8. Monty Hall: đổi cửa thắng 2/3, mô phỏng cho người không tin

**Mục:** 1.3 Conditional probability · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Nghịch lý nổi tiếng nhất của xác suất có điều kiện, ai xem cũng có ý kiến. Code chốt cuộc cãi trong vài giây.  
**Code kiểm chứng:** Mô phỏng 100.000 lượt chơi với hai chiến lược giữ và đổi, rồi giải thích lại bằng xác suất có điều kiện.  
**Chỗ dễ sai:** Code sai nếu người dẫn chương trình mở cửa ngẫu nhiên (có thể mở trúng xe): đó là một bài toán khác.

<br clear="right">

<a id="transform-pdf"></a>

### ⬜ 9. Tìm PDF của Y = X² rồi kiểm bằng histogram

<a href="https://www.youtube.com/watch?v=KRX39ibcBlE"><img src="https://i.ytimg.com/vi/KRX39ibcBlE/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 2.1 Distribution · **Độ khó:** dễ  
**Nối từ video:** [Làm sao tìm PDF của Y = X² từ hàm CDF?](https://www.youtube.com/watch?v=KRX39ibcBlE)  
**Vì sao đáng làm:** Phép biến đổi biến ngẫu nhiên là chỗ người học hay sai hệ số; histogram cho biết ngay mình sai hay đúng.  
**Code kiểm chứng:** Lấy mẫu X, tính Y = X², vẽ histogram chồng lên PDF tìm được từ CDF.  
**Chỗ dễ sai:** Quên nhân hai nhánh ±√y (hàm không đơn ánh) thì PDF chỉ còn một nửa diện tích.

<br clear="right">

<a id="markov-chebyshev"></a>

### ⬜ 10. Markov và Chebyshev: cận đúng nhưng lỏng tới đâu?

**Mục:** 3.6 Inequalities · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Cho người xem thấy "luôn đúng" khác "chính xác", và vì sao sau này cần CLT hay cận Chernoff.  
**Code kiểm chứng:** Với vài phân phối, so xác suất đuôi thật (mô phỏng) với cận Markov và Chebyshev.  
**Chỗ dễ sai:** Cận Chebyshev cho k ≤ 1 là vô dụng (lớn hơn 1): vẽ từ k > 1.

<br clear="right">

<a id="box-muller"></a>

### ⬜ 11. Box–Muller: biến hai số Uniform thành hai số Normal

**Mục:** 4.3 Bivariate transformation · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Đây là cách máy tính thật sinh số Gauss, và là ví dụ đẹp nhất của đổi biến hai chiều với Jacobian.  
**Code kiểm chứng:** Cài Box–Muller, kiểm histogram ra Normal và hai biến độc lập (tương quan ≈ 0).  
**Chỗ dễ sai:** log(0) khi U = 0: cần tránh U bằng đúng 0.

<br clear="right">

<a id="adam-eve"></a>

### ⬜ 12. Luật Adam và luật Eve bằng mô phỏng mô hình phân cấp

<a href="https://www.youtube.com/watch?v=OV40HUr1rCE"><img src="https://i.ytimg.com/vi/OV40HUr1rCE/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.4 Hierarchical models · **Độ khó:** vừa  
**Nối từ video:** [Làm sao chứng minh luật Adam E[X] = E[E[X|Y]]? (phần 1)](https://www.youtube.com/watch?v=OV40HUr1rCE) · [Làm sao chứng minh luật Eve Var(X) = E[Var(X|Y)] + Var(E[X|Y])?](https://www.youtube.com/watch?v=3NWxyJ2ZEG8)  
**Vì sao đáng làm:** Hai luật nền của mọi mô hình phân cấp và Bayes. Thấy phương sai tách làm hai phần trên số thật rất "đã".  
**Code kiểm chứng:** Mô phỏng mô hình hai tầng (ví dụ Y ~ Poisson(Λ), Λ ~ Gamma), kiểm E[Y] = E[E[Y|Λ]] và Var(Y) = E[Var(Y|Λ)] + Var(E[Y|Λ]).  
**Chỗ dễ sai:** Phương sai tổng luôn lớn hơn phương sai có điều kiện trung bình: nếu ra ngược là code sai.

<br clear="right">

<a id="zero-corr"></a>

### ⬜ 13. Tương quan bằng 0 mà vẫn phụ thuộc

**Mục:** 4.5 Covariance & correlation · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Hiểu lầm phổ biến nhất về tương quan, gặp trong cả tin tức lẫn phỏng vấn. Một hình là đủ thuyết phục.  
**Code kiểm chứng:** Lấy X đối xứng quanh 0, Y = X²: tương quan ≈ 0 nhưng Y được xác định hoàn toàn bởi X. Vẽ đám điểm.  
**Chỗ dễ sai:** Đừng chọn X lệch (ví dụ Uniform(0, 1)): khi đó tương quan khác 0 và mất ví dụ.

<br clear="right">

<a id="t-from-ratio"></a>

### ⬜ 14. Phân phối t sinh ra từ U/√(V/p): đuôi dày tới đâu

<a href="https://www.youtube.com/watch?v=rrOrZFTeyVE"><img src="https://i.ytimg.com/vi/rrOrZFTeyVE/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.3 Sampling from Normal · **Độ khó:** vừa  
**Nối từ video:** [Làm sao tìm hàm mật độ Student's t từ tỷ số U/√(V/p)?](https://www.youtube.com/watch?v=rrOrZFTeyVE) · [Làm sao suy ra pdf Student's t từ tỉ số U/√(V/p) (cont)?](https://www.youtube.com/watch?v=MRIIRaMOWAs)  
**Vì sao đáng làm:** Giải thích bằng hình vì sao mẫu nhỏ phải dùng t chứ không dùng z, câu hỏi người học thống kê nào cũng có.  
**Code kiểm chứng:** Mô phỏng tỉ số với U ~ N(0, 1), V ~ χ²ₚ, so với mật độ t của scipy và với Normal, nhìn kỹ phần đuôi.  
**Chỗ dễ sai:** Vẽ thang thường thì đuôi khác nhau không thấy: dùng thang log cho trục tung.

<br clear="right">

<a id="sample-mean"></a>

### ⬜ 15. Trung bình mẫu có phân phối N(μ, σ²/n): mô phỏng

<a href="https://www.youtube.com/watch?v=8oEGxDhqdME"><img src="https://i.ytimg.com/vi/8oEGxDhqdME/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.3 Sampling from Normal · **Độ khó:** dễ  
**Nối từ video:** [Vì Sao Trung Bình Mẫu Có Phân Phối Chuẩn N(μ, σ²/n)?](https://www.youtube.com/watch?v=8oEGxDhqdME) · [Chứng minh X,Y ~ normal độc lập thì X+Y cũng là normal](https://www.youtube.com/watch?v=ZqHWCkV8iG0)  
**Vì sao đáng làm:** Nền của mọi khoảng tin cậy và kiểm định. Thấy histogram co lại khi n tăng là hiểu "càng nhiều dữ liệu càng chắc".  
**Code kiểm chứng:** Lấy hàng nghìn mẫu cỡ n, vẽ histogram của trung bình mẫu chồng lên đường N(μ, σ²/n).  
**Chỗ dễ sai:** Phương sai giảm theo 1/n chứ không phải 1/√n: độ lệch chuẩn mới giảm theo 1/√n.

<br clear="right">

<a id="chi2-s2"></a>

### ⬜ 16. (n − 1)S²/σ² có phân phối χ² bậc n − 1

<a href="https://www.youtube.com/watch?v=V4s75gq78PI"><img src="https://i.ytimg.com/vi/V4s75gq78PI/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.3 Sampling from Normal · **Độ khó:** dễ  
**Nối từ video:** [Tại sao (n-1)S²/σ² lại có phân phối Chi-Square χ²_{n-1}?](https://www.youtube.com/watch?v=V4s75gq78PI)  
**Vì sao đáng làm:** Cho thấy vì sao "bậc tự do n − 1" chứ không phải n, chỗ nhiều người học thuộc mà không hiểu.  
**Code kiểm chứng:** Mô phỏng S² từ mẫu Normal, so histogram của (n − 1)S²/σ² với mật độ χ²ₙ₋₁ của scipy.  
**Chỗ dễ sai:** np.var mặc định chia cho n (ddof=0): phải dùng ddof=1, nếu không histogram lệch khỏi χ².

<br clear="right">

<a id="order-stat"></a>

### ⬜ 17. Max của n số Uniform có phân phối Beta(n, 1)

**Mục:** 5.4 Order statistics · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Thống kê thứ tự xuất hiện trong ước lượng θ của Uniform(0, θ) và trong đấu giá. Kết quả gọn, kiểm nhanh.  
**Code kiểm chứng:** Mô phỏng max và min của n biến Uniform, so với mật độ Beta(n, 1) và Beta(1, n).  
**Chỗ dễ sai:** Nhầm giữa thống kê thứ tự thứ k và giá trị thứ k trong mẫu chưa sắp xếp.

<br clear="right">

<a id="clt-cauchy"></a>

### ⬜ 18. CLT: n bao nhiêu thì đủ "chuông"? Và Cauchy thì không bao giờ ⭐

**Mục:** 5.5 Convergence concepts · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** CLT là định lý bị hiểu sai nhiều nhất ("n = 30 là đủ"). Cauchy là phản ví dụ làm người xem giật mình, nhớ mãi điều kiện phương sai hữu hạn.  
**Code kiểm chứng:** Vẽ phân phối của trung bình mẫu chuẩn hóa cho Exponential (lệch) với n = 1, 5, 30, 100; rồi làm lại với Cauchy.  
**Chỗ dễ sai:** Với Cauchy, trung bình mẫu không hội tụ: đừng tưởng code sai khi nó nhảy loạn.

<br clear="right">

<a id="sampling-methods"></a>

### ⬜ 19. Tự sinh mẫu: nghịch đảo CDF và accept–reject

**Mục:** 5.6 Generating a random sample · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Nền của Monte Carlo và MCMC sau này. Video cho thấy "máy tính tạo ra ngẫu nhiên có hình dạng" như thế nào.  
**Code kiểm chứng:** Sinh mẫu Exponential bằng nghịch đảo CDF từ Uniform; sinh mẫu Beta bằng accept–reject, đo tỉ lệ chấp nhận so với lý thuyết 1/M.  
**Chỗ dễ sai:** Chọn M quá nhỏ (đường bao không phủ hết mật độ) thì mẫu sai mà không báo lỗi.

<br clear="right">

<a id="mle-numeric"></a>

### ⬜ 20. MLE không có công thức: tự giải bằng Newton (phân phối Gamma) ⭐

<a href="https://www.youtube.com/watch?v=iy-3owjYDYI"><img src="https://i.ytimg.com/vi/iy-3owjYDYI/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 7.2 Methods of finding estimators · **Độ khó:** vừa  
**Nối từ video:** [Tại sao hàm likelihood là hàm của theta chứ không phải x?](https://www.youtube.com/watch?v=iy-3owjYDYI)  
**Vì sao đáng làm:** Hầu hết MLE ngoài đời phải giải số chứ không có công thức đẹp. Bài này nối Casella với Nocedal (Newton) trong một video.  
**Code kiểm chứng:** Sinh dữ liệu Gamma(α, β) biết trước tham số, viết log-likelihood, tìm α bằng Newton trên phương trình digamma, so với scipy.stats.gamma.fit.  
**Chỗ dễ sai:** Khởi đầu xa thì Newton nhảy ra α âm: dùng ước lượng moment làm điểm xuất phát.

<br clear="right">

<a id="mom-vs-mle"></a>

### ⬜ 21. Phương pháp moment hay MLE: cái nào sai số nhỏ hơn?

**Mục:** 7.2 Methods of finding estimators · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Ví dụ gọn nhất cho đánh đổi chệch–phương sai trong ước lượng, kết luận ngược với trực giác của nhiều người.  
**Code kiểm chứng:** Với Uniform(0, θ), so MSE mô phỏng của ước lượng moment 2X̄ và MLE max(Xᵢ) theo n.  
**Chỗ dễ sai:** MLE max(Xᵢ) chệch (luôn nhỏ hơn θ) nhưng MSE vẫn nhỏ hơn: không chệch không phải là tất cả.

<br clear="right">

<a id="bayes-vs-mle-mse"></a>

### ⬜ 22. Ước lượng Bayes và MLE cho p: không ai thắng ở mọi nơi

**Mục:** 7.3 Evaluating estimators · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Cho thấy vì sao cần khái niệm admissible và minimax, phần trừu tượng nhất của chương 7 thành một hình.  
**Code kiểm chứng:** Với Binomial(n, p), vẽ MSE của X/n và của ước lượng Bayes (prior Beta) theo p từ 0 tới 1.  
**Chỗ dễ sai:** Hai đường cắt nhau: đừng kết luận "Bayes tốt hơn" từ một giá trị p.

<br clear="right">

<a id="cramer-rao"></a>

### ⬜ 23. Cận Cramér–Rao: ước lượng nào chạm cận?

<a href="https://www.youtube.com/watch?v=-SLkW13UqYQ"><img src="https://i.ytimg.com/vi/-SLkW13UqYQ/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 7.3 Evaluating estimators · **Độ khó:** vừa  
**Nối từ video:** [Làm sao chứng minh bất đẳng thức Cramér-Rao bằng Cauchy-Schwarz?](https://www.youtube.com/watch?v=-SLkW13UqYQ) · [Ôn lại tí xíu về Best Unbiased Estimator, có Variance nhỏ nhất](https://www.youtube.com/watch?v=0QxT5Qi1RfE)  
**Vì sao đáng làm:** Đi tiếp từ video Cramér–Rao vừa quay: từ chứng minh bằng Cauchy–Schwarz tới con số đo được.  
**Code kiểm chứng:** Với Poisson(λ), tính phương sai mô phỏng của trung bình mẫu và so với cận 1/(n·I(λ)); thử thêm một ước lượng không hiệu quả.  
**Chỗ dễ sai:** Cận chỉ áp dụng cho ước lượng không chệch: ước lượng chệch có thể có phương sai thấp hơn cận.

<br clear="right">

<a id="rao-blackwell"></a>

### ⬜ 24. Rao–Blackwell: lấy kỳ vọng theo thống kê đủ để giảm phương sai

**Mục:** 7.3 Evaluating estimators · **Độ khó:** khó  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Định lý nghe trừu tượng nhưng code ra thấy phương sai giảm mạnh, rất thỏa mãn.  
**Code kiểm chứng:** Bắt đầu từ một ước lượng thô (ví dụ chỉ dùng X₁), điều kiện hóa theo ΣXᵢ, so phương sai trước và sau.  
**Chỗ dễ sai:** Phải điều kiện hóa theo thống kê đủ, nếu không ước lượng mới có thể còn phụ thuộc tham số chưa biết.

<br clear="right">

<a id="power-curve"></a>

### ⬜ 25. Kiểm định: vẽ đường lũy (power) và sai lầm loại I

**Mục:** 8.3 Evaluating tests · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** p-value và lũy là phần thống kê bị hiểu sai nhiều nhất. Một đường lũy cho thấy vì sao "không bác bỏ" khác "chấp nhận".  
**Code kiểm chứng:** Mô phỏng z-test một phía, đo tỉ lệ bác bỏ theo μ thật, so với công thức lũy; kiểm sai lầm loại I đúng bằng α.  
**Chỗ dễ sai:** Đổi n mà quên đổi ngưỡng bác bỏ thì α không còn đúng mức đặt ra.

<br clear="right">

<a id="ci-coverage"></a>

### ⬜ 26. 95% nghĩa là gì: vẽ 100 khoảng tin cậy ⭐

<a href="https://www.youtube.com/watch?v=DwlKo2-RcYc"><img src="https://i.ytimg.com/vi/DwlKo2-RcYc/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 9.2–9.3 Interval estimators · **Độ khó:** dễ  
**Nối từ video:** [Làm sao biến acceptance region A(θ0) thành confidence set C(X)?](https://www.youtube.com/watch?v=DwlKo2-RcYc) · [Thế nào là point estimation, confidence interval và hypothesis testing](https://www.youtube.com/watch?v=nC7WkJULeTs)  
**Vì sao đáng làm:** Hình kinh điển giải thích đúng nghĩa khoảng tin cậy. Ngắn, đẹp, ai học thống kê cũng cần xem một lần.  
**Code kiểm chứng:** Lặp 100 lần: sinh mẫu, tính khoảng tin cậy cho μ, vẽ các khoảng thành 100 vạch, tô đỏ vạch không chứa μ thật.  
**Chỗ dễ sai:** Câu "μ nằm trong khoảng này với xác suất 95%" là sai: hình cho thấy vì sao.

<br clear="right">

<a id="wald-score"></a>

### ⬜ 27. Khoảng tin cậy Wald và Score cho p: cái nào phủ đúng 95%?

<a href="https://www.youtube.com/watch?v=UO_2KJVR6fY"><img src="https://i.ytimg.com/vi/UO_2KJVR6fY/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 10.4 Interval estimation · **Độ khó:** vừa  
**Nối từ video:** [Tại sao nghịch đảo Score Test ra khoảng tin cậy cho p?](https://www.youtube.com/watch?v=UO_2KJVR6fY) · [Cách lập phương trình bậc hai tìm khoảng tin cậy Binomial Score?](https://www.youtube.com/watch?v=t5L8jQeG_nU)  
**Vì sao đáng làm:** Nối thẳng hai video đã quay, và cho thấy công thức "trong sách" có thể sai lệch thật trên dữ liệu.  
**Code kiểm chứng:** Mô phỏng tỉ lệ phủ thật của hai khoảng theo p từ 0.01 tới 0.5.  
**Chỗ dễ sai:** Wald phủ kém hẳn khi p gần 0 hoặc n nhỏ: đây là lý do có khoảng Score.

<br clear="right">

<a id="consistency"></a>

### ⬜ 28. Ước lượng nhất quán: nhìn nó hội tụ

<a href="https://www.youtube.com/watch?v=0VsNJwvCuyc"><img src="https://i.ytimg.com/vi/0VsNJwvCuyc/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 10.1 Point estimation · **Độ khó:** dễ  
**Nối từ video:** [Vì sao trung bình mẫu là ước lượng nhất quán của theta?](https://www.youtube.com/watch?v=0VsNJwvCuyc) · [Làm sao chứng minh ước lượng nhất quán thông qua phương sai và bias?](https://www.youtube.com/watch?v=poSnFMbZrPE)  
**Vì sao đáng làm:** Biến định nghĩa ε–n khô khan thành một chùm đường dồn về một điểm.  
**Code kiểm chứng:** Vẽ ước lượng theo cỡ mẫu n tăng dần cho nhiều lần chạy, thấy chúng dồn về θ thật.  
**Chỗ dễ sai:** Không chệch không có nghĩa là nhất quán, và ngược lại: dựng một ví dụ cho mỗi chiều.

<br clear="right">

<a id="delta-method"></a>

### ⬜ 29. Var(1/X̄) = ∞ mà phương pháp delta vẫn hữu hạn

<a href="https://www.youtube.com/watch?v=6VEx9tZ_djo"><img src="https://i.ytimg.com/vi/6VEx9tZ_djo/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 10.1 Point estimation · **Độ khó:** khó  
**Nối từ video:** [Phương sai giới hạn vs tiệm cận: vì sao Var(1/X̄) = ∞ mà phương pháp delta lại hữu hạn?](https://www.youtube.com/watch?v=6VEx9tZ_djo) · [Ví dụ 10.1.10: vì sao phương sai của Yn ra vô cùng mà phương sai tiệm cận vẫn bằng 1?](https://www.youtube.com/watch?v=lrqdnM_G9_Q) · [Tại sao [h(θ̂) - h(θ)] / √Var^(h(θ̂)) hội tụ về N(0,1)?](https://www.youtube.com/watch?v=beyWo5KCi6c)  
**Vì sao đáng làm:** Một nghịch lý thật của sách, phần lý thuyết đã có video. Video code là phần kết người xem cần.  
**Code kiểm chứng:** Mô phỏng 1/X̄: phương sai mẫu nhảy loạn khi chạy lại, nhưng phân phối của √n(1/X̄ − 1/μ) vẫn ra chuông như phương pháp delta.  
**Chỗ dễ sai:** Một lần chạy cho phương sai "bình thường" dễ làm tưởng là hữu hạn: phải chạy nhiều lần mới thấy.

<br clear="right">

<a id="bootstrap"></a>

### ⬜ 30. Bootstrap: sai số chuẩn không cần công thức ⭐

**Mục:** 10.1 Point estimation · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Công cụ dùng hằng ngày trong khoa học dữ liệu, mà ý tưởng thì đơn giản đến bất ngờ. Rất hợp làm video.  
**Code kiểm chứng:** Ước lượng sai số chuẩn của trung vị bằng bootstrap, so với mô phỏng từ phân phối thật và với phương pháp delta khi có.  
**Chỗ dễ sai:** Lấy mẫu lại không hoàn lại thì chỉ ra đúng mẫu cũ: bootstrap phải có hoàn lại.

<br clear="right">

<a id="robust-mean"></a>

### ⬜ 31. Trung bình, trung vị và Huber khi dữ liệu có ngoại lai

**Mục:** 10.2 Robustness · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Dữ liệu thật luôn bẩn. Bài này nối với hàm lỗi Huber dùng trong học máy.  
**Code kiểm chứng:** Thêm tỉ lệ ngoại lai tăng dần, so sai số của trung bình, trung vị và ước lượng Huber (M-estimator).  
**Chỗ dễ sai:** Ngưỡng của Huber phụ thuộc thang đo: chuẩn hóa dữ liệu trước.

<br clear="right">

<a id="anova-f"></a>

### ⬜ 32. ANOVA: thống kê F dưới giả thuyết không

<a href="https://www.youtube.com/watch?v=ecVQI3CJzPc"><img src="https://i.ytimg.com/vi/ecVQI3CJzPc/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 11.2 One-way ANOVA · **Độ khó:** vừa  
**Nối từ video:** [Vì sao thống kê ANOVA với S²_p tuân theo phân phối t bậc N-k?](https://www.youtube.com/watch?v=ecVQI3CJzPc) · [Vì sao Ȳi. có phân phối n(θi, σ²/ni) trong mô hình ANOVA?](https://www.youtube.com/watch?v=LLi-ShGm1AI)  
**Vì sao đáng làm:** Nối thẳng hai video ANOVA đã quay, và cho thấy F là "tỉ lệ biến thiên giữa nhóm trên trong nhóm".  
**Code kiểm chứng:** Mô phỏng k nhóm cùng trung bình, tính F, so histogram với phân phối F; rồi lệch một nhóm và xem F tăng.  
**Chỗ dễ sai:** Nhầm bậc tự do (k − 1, N − k) là histogram lệch ngay.

<br clear="right">

<a id="regression-bands"></a>

### ⬜ 33. Hồi quy tuyến tính đơn: dải tin cậy và dải dự đoán

<a href="https://www.youtube.com/watch?v=Gyi8uj3s0e4"><img src="https://i.ytimg.com/vi/Gyi8uj3s0e4/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 11.3 Simple linear regression · **Độ khó:** vừa  
**Nối từ video:** [Làm sao xây dựng khoảng tin cậy cho alpha + beta x0?](https://www.youtube.com/watch?v=Gyi8uj3s0e4) · [Vì sao miền chấp nhận tạo ra khoảng tin cậy cho beta?](https://www.youtube.com/watch?v=K8f2yncHnxg)  
**Vì sao đáng làm:** Hình mà mọi báo cáo hồi quy nên có. Cho thấy dải phình ra ở hai đầu vì sao.  
**Code kiểm chứng:** Vẽ đường hồi quy với dải tin cậy cho α + βx₀ và dải dự đoán cho một Y mới, kiểm tỉ lệ phủ bằng mô phỏng.  
**Chỗ dễ sai:** Dải dự đoán rộng hơn dải tin cậy: nhầm hai cái là đánh giá quá tự tin.

<br clear="right">

<a id="challenger"></a>

### ⬜ 34. Hồi quy logistic cho dữ liệu tàu Challenger, tự viết Newton ⭐

<a href="https://www.youtube.com/watch?v=ep2pXPzn1IQ"><img src="https://i.ytimg.com/vi/ep2pXPzn1IQ/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 12.3 Logistic regression · **Độ khó:** vừa  
**Nối từ video:** [Làm sao logistic regression dự đoán thảm họa tàu Challenger ở 31°F?](https://www.youtube.com/watch?v=ep2pXPzn1IQ) · [Xây dựng likelihood của Logistics Regression như thế nào? (phần 1)](https://www.youtube.com/watch?v=c7g727RW818) · [Vì sao MLE của Logistic Regression không tồn tại với extreme data?](https://www.youtube.com/watch?v=ciIfBvGwo9w)  
**Vì sao đáng làm:** Câu chuyện thật, có thảm họa thật, và một mô hình 2 tham số đủ để thấy rủi ro. Video vừa có toán vừa có câu chuyện.  
**Code kiểm chứng:** Tự viết Newton–Raphson cho log-likelihood, so với statsmodels, dự đoán xác suất hỏng ở 31°F.  
**Chỗ dễ sai:** Dữ liệu tách được hoàn toàn thì MLE không tồn tại: hệ số chạy ra vô cùng sau mỗi vòng lặp.

<br clear="right">

## Bishop

<a id="poly-fit"></a>

### ⬜ 35. Khớp đa thức bậc 0, 1, 3, 9: thấy quá khớp tận mắt ⭐

**Mục:** 1.1 Polynomial curve fitting · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Hình mở đầu của cả cuốn Bishop và của cả ngành học máy. Video này hợp làm cửa ngõ cho người mới.  
**Code kiểm chứng:** Sinh 10 điểm từ sin(2πx) + nhiễu, khớp đa thức bậc M, vẽ đường và lỗi RMS trên tập huấn luyện và tập kiểm tra theo M.  
**Chỗ dễ sai:** Bậc 9 với 10 điểm: XᵀX gần suy biến, dùng lstsq chứ không nghịch đảo trực tiếp.

<br clear="right">

<a id="ridge-lambda"></a>

### ⬜ 36. Regularization: quét ln λ và nhìn hệ số co lại

**Mục:** 1.1, 3.1.4 Regularized least squares · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Cho thấy một tham số λ điều khiển độ phức tạp, nối thẳng với các video weight decay và tiên nghiệm Gauss.  
**Code kiểm chứng:** Với đa thức bậc 9, giải ridge cho nhiều λ, vẽ lỗi kiểm tra theo ln λ và độ lớn hệ số.  
**Chỗ dễ sai:** Phạt luôn cả hệ số tự do w₀ thì đường bị kéo về 0: thường không phạt w₀.

<br clear="right">

<a id="curse-dim"></a>

### ⬜ 37. Lời nguyền số chiều: thể tích dồn ra vỏ cầu ⭐

**Mục:** 1.4 Curse of dimensionality · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Kết quả rất phản trực giác (gần hết thể tích nằm sát mặt), giải thích vì sao k-NN hỏng ở chiều cao. Video "wow" rất tốt.  
**Code kiểm chứng:** Lấy mẫu trong hình cầu D chiều, đo tỉ lệ điểm nằm trong lớp vỏ dày 1%; đo khoảng cách gần nhất và xa nhất giữa các điểm khi D tăng.  
**Chỗ dễ sai:** Lấy mẫu đều trong hình cầu không phải lấy mẫu đều trong hình lập phương rồi chuẩn hóa: dùng hướng Gauss và bán kính U^(1/D).

<br clear="right">

<a id="kl-entropy"></a>

### ⬜ 38. Entropy và KL: KL ≥ 0 và không đối xứng

**Mục:** 1.6 Information theory · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** KL nằm trong mọi hàm lỗi hiện đại (cross-entropy, VAE). Thấy nó không đối xứng giúp hiểu vì sao có "mode seeking" và "mass covering".  
**Code kiểm chứng:** Tính KL giữa hai Gauss bằng công thức và bằng Monte Carlo, đổi chỗ hai phân phối để thấy KL(p‖q) ≠ KL(q‖p).  
**Chỗ dễ sai:** Monte Carlo phải lấy mẫu từ p khi tính KL(p‖q): lấy nhầm phân phối là ra số sai.

<br clear="right">

<a id="beta-bernoulli"></a>

### ⬜ 39. Hậu nghiệm Beta của Bernoulli cập nhật theo dữ liệu

<a href="https://www.youtube.com/watch?v=bbf8qVhzBL8"><img src="https://i.ytimg.com/vi/bbf8qVhzBL8/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 2.1 Binary variables · **Độ khó:** dễ  
**Nối từ video:** [Tại sao phân phối hậu nghiệm của Bernoulli lại ra Beta?](https://www.youtube.com/watch?v=bbf8qVhzBL8) · [Vì sao dùng phân phối Beta liên hợp để ước lượng tham số mu?](https://www.youtube.com/watch?v=3p7bkNSwRJc)  
**Vì sao đáng làm:** Bayes ở dạng đơn giản nhất, nhìn được từng bước. Mở màn tốt cho mọi video Bayes sau.  
**Code kiểm chứng:** Tung đồng xu giả, vẽ hậu nghiệm Beta sau 0, 1, 5, 50 lần tung.  
**Chỗ dễ sai:** Prior Beta(1, 1) với 3 lần ngửa liền cho kết quả rất khác MLE = 1.

<br clear="right">

<a id="gauss-contours"></a>

### ⬜ 40. Đường đồng mức Gaussian là elip theo vectơ riêng

<a href="https://www.youtube.com/watch?v=EJiJJy2Vz2k"><img src="https://i.ytimg.com/vi/EJiJJy2Vz2k/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 2.3 Gaussian distribution · **Độ khó:** dễ  
**Nối từ video:** [Vì sao đường đồng mức Gaussian là hình elip theo eigenvector?](https://www.youtube.com/watch?v=EJiJJy2Vz2k) · [Làm sao phân rã trị riêng ma trận hiệp phương sai Gaussian?](https://www.youtube.com/watch?v=3E3zto9T59Y) · [Vì sao ma trận hiệp phương sai Gaussian luôn đối xứng?](https://www.youtube.com/watch?v=B_vTvxb-xfg)  
**Vì sao đáng làm:** Nối ba video Gaussian vừa quay, và là PCA thu nhỏ: hướng vectơ riêng là hướng dữ liệu trải ra.  
**Code kiểm chứng:** Lấy mẫu từ một Gauss 2 chiều, tính vectơ riêng của ma trận hiệp phương sai mẫu, vẽ chúng lên đám điểm.  
**Chỗ dễ sai:** np.linalg.eig không bảo đảm thứ tự và độ dài: với ma trận đối xứng dùng np.linalg.eigh.

<br clear="right">

<a id="conditional-gauss"></a>

### ⬜ 41. Gauss có điều kiện: kiểm công thức μ_(a|b) bằng mô phỏng

**Mục:** 2.3.1–2.3.3 Conditional & marginal Gaussian · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Công thức dài nhất chương 2 thành một lát cắt trên đám điểm. Đây là nền của Kalman filter và Gaussian process.  
**Code kiểm chứng:** Lấy mẫu Gauss 2 chiều, giữ các điểm có x_b gần một giá trị, so trung bình và phương sai của x_a với công thức.  
**Chỗ dễ sai:** Dải "gần" quá rộng làm lệch kết quả: thu hẹp dần để thấy hội tụ.

<br clear="right">

<a id="student-t-robust"></a>

### ⬜ 42. Khớp Gauss và Student t khi có ngoại lai

**Mục:** 2.3.7 Student t · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Cho thấy một lựa chọn phân phối thay đổi kết quả thế nào, nối với bài trị tuyệt đối và nhiễu Laplace của CS229.  
**Code kiểm chứng:** Thêm vài ngoại lai vào dữ liệu, khớp MLE của Gauss và của t (bằng scipy), vẽ hai mật độ như Hình 2.16.  
**Chỗ dễ sai:** MLE của t không có công thức: cần tối ưu số, khởi đầu từ trung vị.

<br clear="right">

<a id="gmm-em"></a>

### ⬜ 43. Hỗn hợp Gauss: sinh dữ liệu và tự viết EM

**Mục:** 2.3.9 Mixtures of Gaussians · **Độ khó:** khó  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Hoạt họa EM là một trong những hình đẹp nhất của học máy. Đi trước chương 9 nhưng chỉ cần kiến thức chương 2.  
**Code kiểm chứng:** Sinh dữ liệu từ 3 Gauss, tự viết EM, vẽ từng vòng lặp các elip di chuyển tới đúng chỗ, so log-likelihood tăng đều.  
**Chỗ dễ sai:** Một thành phần co lại quanh một điểm làm phương sai về 0 và likelihood ra vô cùng: thêm sàn cho phương sai.

<br clear="right">

<a id="kde-knn"></a>

### ⬜ 44. Ước lượng mật độ bằng kernel và k-NN: chọn h thế nào

**Mục:** 2.5 Non-parametric · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Cầu nối trực quan sang chệch–phương sai, và là thứ seaborn làm mỗi khi vẽ mật độ.  
**Code kiểm chứng:** Vẽ KDE với h nhỏ, vừa, lớn trên cùng một dữ liệu; làm tương tự với k của k-NN.  
**Chỗ dễ sai:** h quá nhỏ ra gai nhọn, quá lớn thì mượt mất cấu trúc: đây là chệch–phương sai lần nữa.

<br clear="right">

<a id="bias-variance"></a>

### ⬜ 45. Phân rã chệch–phương sai bằng 100 bộ dữ liệu ⭐

**Mục:** 3.2 Bias–variance decomposition · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Hình kinh điển giải thích quá khớp và thiếu khớp. Phần chứng minh đã có trong ghi chú, video code là mảnh còn lại.  
**Code kiểm chứng:** Sinh 100 bộ dữ liệu, khớp ridge với nhiều λ, tính bias², variance và lỗi kiểm tra như Hình 3.5–3.6.  
**Chỗ dễ sai:** Bias và variance tính trên x cố định rồi lấy trung bình theo x: lấy trung bình sai chiều là ra số vô nghĩa.

<br clear="right">

<a id="bayes-linreg-seq"></a>

### ⬜ 46. Hồi quy tuyến tính Bayes: hậu nghiệm co lại sau từng điểm

**Mục:** 3.3.1 Bayesian linear regression · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Một trong những hình đẹp nhất của Bishop, cho thấy Bayes "học dần". Rất hợp làm video có hoạt họa.  
**Code kiểm chứng:** Làm lại Hình 3.7: sau 0, 1, 2, 20 điểm, vẽ hậu nghiệm của (w₀, w₁) và các đường lấy mẫu từ hậu nghiệm.  
**Chỗ dễ sai:** Nhầm precision và covariance (S_N⁻¹ với S_N) là elip phình ra thay vì co lại.

<br clear="right">

<a id="predictive-band"></a>

### ⬜ 47. Phân phối dự đoán: dải bất định hẹp ở nơi có dữ liệu

**Mục:** 3.3.2 Predictive distribution · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Mô hình biết "mình không biết" ở đâu: ý tưởng nền của Gaussian process và học chủ động.  
**Code kiểm chứng:** Với cơ sở Gauss, vẽ trung bình dự đoán và dải ±σ khi có 1, 2, 4, 25 điểm.  
**Chỗ dễ sai:** Quên số hạng 1/β (nhiễu) thì dải về 0 ở nơi nhiều dữ liệu, sai.

<br clear="right">

<a id="evidence-alpha"></a>

### ⬜ 48. Chọn α, β bằng evidence thay cho cross-validation ⭐

<a href="https://www.youtube.com/watch?v=_IFymiaGRCQ"><img src="https://i.ytimg.com/vi/_IFymiaGRCQ/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 3.5 Evidence approximation · **Độ khó:** khó  
**Nối từ video:** [Làm Sao Xấp Xỉ Model Evidence Từ Normalizing Constant Z?](https://www.youtube.com/watch?v=_IFymiaGRCQ) · [Dùng xấp xỉ Laplace để tính model evidence như thế nào?](https://www.youtube.com/watch?v=zN8OKJaXohE)  
**Vì sao đáng làm:** Nối thẳng với các video model evidence đang quay ở 5.7.2: cùng ý tưởng nhưng trên mô hình tuyến tính, nơi mọi thứ ra đúng.  
**Code kiểm chứng:** Cài vòng lặp α = γ/(m_Nᵀm_N), β theo công thức 3.95, kiểm γ = Σλᵢ/(α + λᵢ); so α tìm được với cross-validation.  
**Chỗ dễ sai:** Trị riêng phải lấy của βΦᵀΦ chứ không phải ΦᵀΦ: thiếu β là γ sai.

<br clear="right">

<a id="perceptron"></a>

### ⬜ 49. Perceptron: hội tụ khi tách được, lắc mãi khi không

<a href="https://www.youtube.com/watch?v=PEL_sI4YGSg"><img src="https://i.ytimg.com/vi/PEL_sI4YGSg/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.1.7 Perceptron · **Độ khó:** dễ  
**Nối từ video:** [Tại sao không tối ưu Perceptron bằng số ca phân loại sai?](https://www.youtube.com/watch?v=PEL_sI4YGSg)  
**Vì sao đáng làm:** Thuật toán học máy đầu tiên trong lịch sử, 10 dòng code, có câu chuyện để kể.  
**Code kiểm chứng:** Cài perceptron, chạy trên dữ liệu tách được và không tách được, vẽ đường phân chia qua các vòng.  
**Chỗ dễ sai:** Thứ tự duyệt điểm thay đổi đường cuối cùng: kết quả không duy nhất.

<br clear="right">

<a id="fisher"></a>

### ⬜ 50. Fisher discriminant: w ∝ S_W⁻¹(m₂ − m₁)

<a href="https://www.youtube.com/watch?v=XWXHBKtAWK0"><img src="https://i.ytimg.com/vi/XWXHBKtAWK0/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.1.4 Fisher discriminant · **Độ khó:** vừa  
**Nối từ video:** [Vì sao hướng tối ưu w của Fisher là Sw⁻¹(m2 - m1)?](https://www.youtube.com/watch?v=XWXHBKtAWK0) · [Tại sao vectơ chiếu w phải song song với đường nối hai tâm?](https://www.youtube.com/watch?v=9rn2c18KCbI) · [Vì sao Least Squares lại cho cùng nghiệm w với Fisher Criterion?](https://www.youtube.com/watch?v=AxZbMJ3AD1E)  
**Vì sao đáng làm:** Hình chiếu lên hai hướng khác nhau nói rõ vì sao Fisher đúng, nối ba video đã quay.  
**Code kiểm chứng:** Sinh hai lớp Gauss, tính hướng Fisher, so với hướng nối hai tâm và với nghiệm least squares.  
**Chỗ dễ sai:** Hướng nối hai tâm trông hợp lý nhưng chồng lấn nhiều khi hai lớp có hiệp phương sai dẹt.

<br clear="right">

<a id="gda-vs-logistic"></a>

### ⬜ 51. Mô hình sinh (GDA) hay logistic: cùng dữ liệu, ai thắng? ⭐

<a href="https://www.youtube.com/watch?v=2Dy41xan6xg"><img src="https://i.ytimg.com/vi/2Dy41xan6xg/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.2 Generative models · **Độ khó:** vừa  
**Nối từ video:** [Vì sao ma trận hiệp phương sai chung Σ bằng S?](https://www.youtube.com/watch?v=2Dy41xan6xg) · [Tại sao nên giả định trực tiếp f(C|x) thay vì ước lượng f(x|C)?](https://www.youtube.com/watch?v=OMWS53GIrUI)  
**Vì sao đáng làm:** Trùng đúng một câu trong CS229 PS1, làm một lần dùng được hai nơi.  
**Code kiểm chứng:** Khớp GDA (chung Σ) và logistic trên dữ liệu Gauss rồi trên dữ liệu không Gauss, so độ chính xác theo cỡ dữ liệu.  
**Chỗ dễ sai:** GDA thắng khi giả định đúng và ít dữ liệu, thua khi giả định sai: đừng kết luận từ một bộ dữ liệu.

<br clear="right">

<a id="irls"></a>

### ⬜ 52. Logistic regression bằng IRLS

<a href="https://www.youtube.com/watch?v=OefUwDAl93Q"><img src="https://i.ytimg.com/vi/OefUwDAl93Q/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.3.3 IRLS · **Độ khó:** vừa  
**Nối từ video:** [Tại sao Newton-Raphson trong Logistic Regression lại ra Weighted Least Squares?](https://www.youtube.com/watch?v=OefUwDAl93Q) · [Vì sao nghiệm IRLS lại có dạng Weighted Least Squares?](https://www.youtube.com/watch?v=uW9swHIgaPw) · [Mẹo dùng vi phân vector để tìm ma trận Hessian của Logistic Regression chỉ trong 3 phút.](https://www.youtube.com/watch?v=FZ8WIyEcWwk)  
**Vì sao đáng làm:** Một chuỗi video IRLS đã có sẵn; video code biến chúng thành một thuật toán chạy được.  
**Code kiểm chứng:** Cài IRLS (Newton với ma trận trọng số R), so hệ số với sklearn khi tắt regularization.  
**Chỗ dễ sai:** Dữ liệu tách được thì ‖w‖ tăng mãi (video XzhGTA5AeNU): phải dừng sau số vòng cố định hoặc thêm prior.

<br clear="right">

<a id="newton-1step"></a>

### ⬜ 53. Newton giải hồi quy tuyến tính đúng một bước

<a href="https://www.youtube.com/watch?v=KQozp2d2dy8"><img src="https://i.ytimg.com/vi/KQozp2d2dy8/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.3.3 IRLS · **Độ khó:** dễ  
**Nối từ video:** [Vì sao Newton-Raphson giải Linear Regression chỉ trong đúng 1 bước?](https://www.youtube.com/watch?v=KQozp2d2dy8) · [Cách tự derive gradient và Hessian của hàm quadratic](https://www.youtube.com/watch?v=kI2yukn25aQ)  
**Vì sao đáng làm:** Video ngắn, kết quả "ma thuật" (một bước là xong), giải thích vì sao Newton mạnh với hàm bậc hai.  
**Code kiểm chứng:** Chạy một bước Newton từ một w bất kỳ, kiểm nó trùng nghiệm least squares.  
**Chỗ dễ sai:** Hessian XᵀX suy biến thì bước Newton không xác định, giống chỗ AᵀA ở MIT 18.06.

<br clear="right">

<a id="softmax-grad"></a>

### ⬜ 54. Kiểm đạo hàm softmax cross-entropy = y − t bằng sai phân

<a href="https://www.youtube.com/watch?v=x2nqrx_1N-g"><img src="https://i.ytimg.com/vi/x2nqrx_1N-g/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.3.4 Multiclass logistic · **Độ khó:** dễ  
**Nối từ video:** [Tại sao đạo hàm Softmax Cross-Entropy theo ak bằng yk - tk?](https://www.youtube.com/watch?v=x2nqrx_1N-g) · [Tại sao đạo hàm Softmax ∂yk/∂aj lại bằng yk(Ikj - yj)?](https://www.youtube.com/watch?v=RfrcgvaQmgU) · [Tại sao đạo hàm Cross-Entropy theo w_j bằng (y_nj - t_nj)Φ_n?](https://www.youtube.com/watch?v=SNbte9J7NL8)  
**Vì sao đáng làm:** Gradient check là kỹ năng cứu mạng khi tự viết mạng nơ-ron; mẹo trừ max là chi tiết mọi thư viện đều làm.  
**Code kiểm chứng:** Gradient check: so công thức y − t với đạo hàm số (E(a + h) − E(a − h))/2h.  
**Chỗ dễ sai:** Tính softmax ngây thơ thì tràn số với a lớn: trừ max(a) trước khi lấy mũ.

<br clear="right">

<a id="probit-outlier"></a>

### ⬜ 55. Probit hay logistic khi nhãn có ngoại lai

<a href="https://www.youtube.com/watch?v=YrNpRZMgk-4"><img src="https://i.ytimg.com/vi/YrNpRZMgk-4/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.3.5 Probit regression · **Độ khó:** vừa  
**Nối từ video:** [Vì sao Probit Regression nhạy cảm với Outlier hơn Logistic Regression?](https://www.youtube.com/watch?v=YrNpRZMgk-4) · [Tại sao λ² = π/8 khi xấp xỉ Sigmoid bằng Probit?](https://www.youtube.com/watch?v=pqzGU1xMTGo)  
**Vì sao đáng làm:** Hai video đã quay thành một thí nghiệm, và λ² = π/8 lần đầu được "đo" chứ không chỉ chứng minh.  
**Code kiểm chứng:** Khớp probit và logistic trên dữ liệu có vài nhãn bị lật, so đường quyết định; kiểm xấp xỉ σ(a) ≈ Φ(λa) với λ² = π/8.  
**Chỗ dễ sai:** Probit phạt điểm xa nặng hơn vì đuôi Gauss mỏng: đường bị kéo mạnh hơn logistic.

<br clear="right">

<a id="backprop"></a>

### ⬜ 56. Backprop cho mạng 2 tầng tanh, tự viết và tự kiểm ⭐

<a href="https://www.youtube.com/watch?v=ynakCCSkgh0"><img src="https://i.ytimg.com/vi/ynakCCSkgh0/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.3 Backpropagation · **Độ khó:** khó  
**Nối từ video:** [Cách Tính Đạo Hàm Backprop Trong Mạng 2 Layer Dùng Hàm Tanh?](https://www.youtube.com/watch?v=ynakCCSkgh0) · [Cách Suy Ra Công Thức Backpropagation 5.56 Bằng Vi Phân Toàn Phần?](https://www.youtube.com/watch?v=X3c2DARr8EM) · [Tại sao Backpropagation chỉ tốn O(W) còn Finite Difference tốn O(W^2)?](https://www.youtube.com/watch?v=vnhEb1jYjho)  
**Vì sao đáng làm:** Viết backprop từ đầu là bài "lột xác" của người học deep learning, và là bằng chứng code mạnh nhất cho kênh.  
**Code kiểm chứng:** Cài forward và backward, gradient check từng trọng số, rồi đo thời gian backprop O(W) so với sai phân O(W²).  
**Chỗ dễ sai:** Sai shape một chiều là gradient vẫn chạy mà sai: gradient check bắt được lỗi này.

<br clear="right">

<a id="gd-zigzag"></a>

### ⬜ 57. Gradient descent đi zíc zắc: vì trị riêng Hessian

<a href="https://www.youtube.com/watch?v=s0CUmjNqJO8"><img src="https://i.ytimg.com/vi/s0CUmjNqJO8/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.2.4 Gradient descent · **Độ khó:** dễ  
**Nối từ video:** [Vì sao hướng dốc nhất khiến Gradient Descent đi zíc zắc?](https://www.youtube.com/watch?v=s0CUmjNqJO8) · [Vì sao trị riêng Hessian H quyết định trục elip hàm lỗi E(w)?](https://www.youtube.com/watch?v=Vb8O7m3jSBQ) · [Vì sao ma trận H xác định dương khi mọi λi dương?](https://www.youtube.com/watch?v=7BRVYlKSOGk)  
**Vì sao đáng làm:** Hình giải thích vì sao cần momentum và Adam. Nối Bishop với Nocedal.  
**Code kiểm chứng:** Vẽ đường đồng mức của một hàm bậc hai có số điều kiện lớn, chồng đường đi của gradient descent.  
**Chỗ dễ sai:** Tăng learning rate để đi nhanh hơn thì phân kỳ theo trục dốc nhất.

<br clear="right">

<a id="hessian-approx"></a>

### ⬜ 58. Hessian của mạng nhỏ: chính xác, outer product và sai phân

<a href="https://www.youtube.com/watch?v=-wqvroqdiWs"><img src="https://i.ytimg.com/vi/-wqvroqdiWs/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.4 Hessian · **Độ khó:** khó  
**Nối từ video:** [Làm sao tính chính xác ma trận Hessian theo các trọng số? (phần 1)](https://www.youtube.com/watch?v=-wqvroqdiWs) · [Làm sao tính xấp xỉ ma trận Hessian cho hàm cross-entropy?](https://www.youtube.com/watch?v=1qi4xJ1oBss)  
**Vì sao đáng làm:** Hessian là thứ ít người dám tính; video cho thấy xấp xỉ nào dùng được khi nào.  
**Code kiểm chứng:** Với một mạng rất nhỏ, tính Hessian bằng sai phân của gradient, bằng xấp xỉ outer product, và so phần tử.  
**Chỗ dễ sai:** Outer product chỉ gần đúng khi mạng khớp tốt (yₙ − tₙ nhỏ): ở đầu huấn luyện nó lệch nhiều.

<br clear="right">

<a id="early-stopping"></a>

### ⬜ 59. Early stopping trông giống L2 regularization

<a href="https://www.youtube.com/watch?v=3O0cMGRgNJk"><img src="https://i.ytimg.com/vi/3O0cMGRgNJk/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.5.2 Early stopping · **Độ khó:** khó  
**Nối từ video:** [Tại sao early stopping lại tương đương với L2 regularization?](https://www.youtube.com/watch?v=3O0cMGRgNJk)  
**Vì sao đáng làm:** Cho thấy "dừng sớm" không phải mẹo vặt mà là regularization thật.  
**Code kiểm chứng:** Cho hồi quy tuyến tính chạy gradient descent, dừng sớm ở nhiều mốc, so trọng số với nghiệm ridge.  
**Chỗ dễ sai:** Giống chỉ gần đúng, theo các hướng trị riêng của Hessian, không phải bằng nhau.

<br clear="right">

<a id="laplace-z"></a>

### ⬜ 60. Xấp xỉ Laplace: so với tích phân số

<a href="https://www.youtube.com/watch?v=0uDZAp4dJl4"><img src="https://i.ytimg.com/vi/0uDZAp4dJl4/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 4.4 Laplace approximation · **Độ khó:** vừa  
**Nối từ video:** [Vì sao Taylor bậc hai của ln f(z) tạo ra Gaussian?](https://www.youtube.com/watch?v=0uDZAp4dJl4) · [Tại sao ma trận hiệp phương sai của xấp xỉ Laplace là A⁻¹?](https://www.youtube.com/watch?v=7rFrudmIrBk) · [Dùng xấp xỉ Laplace để tính model evidence như thế nào?](https://www.youtube.com/watch?v=zN8OKJaXohE) · [Làm Sao Xấp Xỉ Model Evidence Từ Normalizing Constant Z?](https://www.youtube.com/watch?v=_IFymiaGRCQ)  
**Vì sao đáng làm:** Kết thúc tự nhiên cho loạt video Laplace và model evidence vừa quay.  
**Code kiểm chứng:** Chọn một f(z) một chiều không phải Gauss, tính hằng số chuẩn hóa Z bằng tích phân số và bằng công thức Laplace.  
**Chỗ dễ sai:** Laplace tốt khi f có một đỉnh, gần đối xứng; với f lệch hẳn sai số lớn, cho người xem thấy.

<br clear="right">

## Nocedal

<a id="sd-newton-rosenbrock"></a>

### ⬜ 61. Steepest descent và Newton trên hàm Rosenbrock (bài tập 3.1 của sách) ⭐

**Mục:** 3.1–3.3 Line search · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Rosenbrock là "thung lũng chuối" nổi tiếng nhất của tối ưu. Một hình cho thấy cả hội tụ tuyến tính lẫn bậc hai, đúng những gì chương 3 chứng minh.  
**Code kiểm chứng:** Cài cả hai với backtracking line search, chạy từ (1.2, 1.2) và (−1.2, 1), vẽ đường đi trên đường đồng mức và log sai số theo vòng lặp.  
**Chỗ dễ sai:** Không có line search thì Newton có thể nhảy ra xa; điều kiện Armijo với c₁ quá lớn từ chối mọi bước.

<br clear="right">

<a id="wolfe"></a>

### ⬜ 62. Điều kiện Wolfe vẽ ra: bước nào được chấp nhận

**Mục:** 3.1 Step length · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Biến hai bất đẳng thức khó nhớ thành một hình, làm nền cho mọi bài tối ưu sau.  
**Code kiểm chứng:** Vẽ φ(α) = f(x + αp) cho một hướng p, tô vùng thỏa Armijo và vùng thỏa điều kiện độ cong, chạy thử thuật toán chọn bước.  
**Chỗ dễ sai:** Chỉ dùng Armijo (không có điều kiện độ cong) có thể chọn bước quá ngắn mãi.

<br clear="right">

<a id="conv-rates"></a>

### ⬜ 63. Đo bậc hội tụ từ dữ liệu: tuyến tính, siêu tuyến tính, bậc hai

**Mục:** 3.3 Rate of convergence · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Định nghĩa hội tụ bậc p trở thành một độ dốc đo được. Video ngắn mà rất "kỹ thuật".  
**Code kiểm chứng:** Ghi sai số eₖ của steepest descent, BFGS và Newton, vẽ log eₖ₊₁ theo log eₖ: độ dốc chính là bậc hội tụ.  
**Chỗ dễ sai:** Khi sai số chạm cỡ 1e-16 thì đồ thị phẳng ra vì làm tròn số: cắt bỏ phần đó.

<br clear="right">

<a id="hessian-mod"></a>

### ⬜ 64. Newton khi Hessian không xác định dương

**Mục:** 3.4 Newton with Hessian modification · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Giải thích vì sao Newton "thật" trong thư viện không phải Newton trong sách giáo khoa.  
**Code kiểm chứng:** Chạy Newton thuần trên hàm có điểm yên ngựa, thấy hướng đi lên; sửa bằng cộng τI hoặc modified Cholesky và chạy lại.  
**Chỗ dễ sai:** np.linalg.cholesky báo lỗi với ma trận không xác định dương: dùng chính lỗi đó để tăng τ.

<br clear="right">

<a id="dogleg"></a>

### ⬜ 65. Trust region với dogleg: vùng tin cậy co giãn ra sao

**Mục:** 4.1 Cauchy point & dogleg · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Cách nghĩ khác hẳn line search; hoạt họa vùng tin cậy co giãn rất trực quan.  
**Code kiểm chứng:** Cài dogleg với Hessian chính xác trên Rosenbrock, vẽ vòng tròn vùng tin cậy và tỉ số ρ qua từng vòng.  
**Chỗ dễ sai:** Cập nhật Δ sai (tăng khi ρ nhỏ) làm thuật toán lặp mãi tại chỗ.

<br clear="right">

<a id="tr-subproblem"></a>

### ⬜ 66. Giải bài toán con trust region chính xác bằng Newton trên λ

**Mục:** 4.3 Iterative solution of the subproblem · **Độ khó:** khó  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Bài khó nhất chương 4, chỗ mà ghi chú dừng ở lý thuyết. Làm được là hiểu thật.  
**Code kiểm chứng:** Tìm λ ≥ 0 sao cho ‖p(λ)‖ = Δ với p(λ) = −(B + λI)⁻¹g, dùng Newton trên 1/‖p(λ)‖; thử "hard case".  
**Chỗ dễ sai:** Newton trên ‖p(λ)‖ hội tụ chậm; chính vì vậy sách dùng 1/‖p(λ)‖.

<br clear="right">

<a id="cg"></a>

### ⬜ 67. Conjugate gradient trên ma trận Hilbert (bài tập 5.1 của sách) ⭐

<a href="https://www.youtube.com/watch?v=fuxN3Abpx2M"><img src="https://i.ytimg.com/vi/fuxN3Abpx2M/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.1 Linear CG · **Độ khó:** vừa  
**Nối từ video:** [Thuật toán 5.2 Practical Conjugate Gradient](https://www.youtube.com/watch?v=fuxN3Abpx2M) · [Vì sao phương pháp hướng liên hợp hội tụ sau tối đa n bước?](https://www.youtube.com/watch?v=V3qSJFNY3HM) · [Chứng minh theorem 5.3 (Conjugate Gradient)](https://www.youtube.com/watch?v=LqnLjjuFg2k)  
**Vì sao đáng làm:** Bài tập lập trình có sẵn trong sách, nối cả chuỗi video CG đã quay. Kết quả "vượt n bước" là bất ngờ đáng kể.  
**Code kiểm chứng:** Cài CG (Thuật toán 5.2), giải Ax = b với A là ma trận Hilbert cỡ 5, 8, 12, 20, đếm số vòng lặp tới sai số 1e-6.  
**Chỗ dễ sai:** Ma trận Hilbert có số điều kiện cực lớn: số vòng vượt xa n vì mất tính liên hợp do làm tròn.

<br clear="right">

<a id="cg-cluster"></a>

### ⬜ 68. CG nhanh khi trị riêng co cụm

<a href="https://www.youtube.com/watch?v=oXPpOjqmydk"><img src="https://i.ytimg.com/vi/oXPpOjqmydk/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.1 Linear CG · **Độ khó:** vừa  
**Nối từ video:** [Tại sao conjugate gradient hội tụ nhanh khi trị riêng co cụm?](https://www.youtube.com/watch?v=oXPpOjqmydk) · [Vì sao conjugate gradient chỉ mất r bước với r trị riêng?](https://www.youtube.com/watch?v=0ANvAfw43UE) · [Làm sao biểu diễn sai số conjugate gradient qua các trị riêng?](https://www.youtube.com/watch?v=c6gBFtYkgSk)  
**Vì sao đáng làm:** Biến hai định lý hội tụ thành một thí nghiệm mà ai cũng thấy được.  
**Code kiểm chứng:** Dựng A có r trị riêng khác nhau, thấy CG xong sau r bước; rồi rải trị riêng ra và xem nó chậm lại.  
**Chỗ dễ sai:** Số điều kiện không kể hết câu chuyện: cách trị riêng phân bố mới quyết định.

<br clear="right">

<a id="pcg"></a>

### ⬜ 69. Preconditioned CG và số điều kiện

<a href="https://www.youtube.com/watch?v=y32g58ig4uE"><img src="https://i.ytimg.com/vi/y32g58ig4uE/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 5.1 Preconditioning · **Độ khó:** khó  
**Nối từ video:** [Thuật toán Preconditioned CG](https://www.youtube.com/watch?v=y32g58ig4uE) · [Ôn lại condition number và tỷ số (√κ - 1)/(√κ + 1) đánh giá sai số conjugate gradient thế nào?](https://www.youtube.com/watch?v=h9LjOsBxP8s) · [Vì sao condition number bằng tỷ số giữa λ_max và λ_min? (phần 2)](https://www.youtube.com/watch?v=UaXk778wf-U)  
**Vì sao đáng làm:** Kỹ thuật dùng thật trong giải hệ lớn; video cho thấy một thay đổi nhỏ tiết kiệm hàng trăm vòng.  
**Code kiểm chứng:** So CG thường và CG có preconditioner đường chéo trên một A có số điều kiện lớn.  
**Chỗ dễ sai:** Preconditioner phải đối xứng xác định dương, nếu không thuật toán vỡ.

<br clear="right">

<a id="bfgs"></a>

### ⬜ 70. Tự viết BFGS và so với Newton, steepest descent ⭐

**Mục:** 6.1 BFGS · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** BFGS là thuật toán tối ưu chạy ngầm trong rất nhiều thư viện. Tự viết một lần là hiểu vì sao nó gần nhanh bằng Newton mà không cần Hessian.  
**Code kiểm chứng:** Cài BFGS với line search Wolfe trên Rosenbrock, so số vòng lặp và số lần tính gradient với hai phương pháp kia, đối chiếu scipy.  
**Chỗ dễ sai:** Chỉ dùng backtracking (không có điều kiện độ cong) có thể làm sᵀy ≤ 0 và ma trận BFGS hết xác định dương.

<br clear="right">

<a id="sr1"></a>

### ⬜ 71. SR1 so với BFGS: xấp xỉ Hessian sát hơn nhưng có thể không xác định dương

**Mục:** 6.2 SR1 · **Độ khó:** khó  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** So sánh hai công thức cập nhật bằng số liệu thay vì bằng lời, ghi chú chương 6 thành thí nghiệm.  
**Code kiểm chứng:** Theo dõi sai khác giữa ma trận xấp xỉ và Hessian thật qua các vòng cho SR1 và BFGS; cài quy tắc bỏ qua cập nhật.  
**Chỗ dễ sai:** Mẫu số (y − Bs)ᵀs gần 0 làm SR1 nổ: phải có quy tắc bỏ qua.

<br clear="right">

<a id="newton-cg"></a>

### ⬜ 72. Newton–CG: dùng CG giải hệ Newton, không cần lập Hessian

**Mục:** 7.1 Inexact Newton · **Độ khó:** khó  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Ý tưởng "tích Hessian–vectơ không cần Hessian" là nền của tối ưu bậc hai cho mạng nơ-ron.  
**Code kiểm chứng:** Giải bước Newton bằng CG chỉ với tích Hessian–vectơ (tính bằng sai phân của gradient), trên một hàm nhiều chiều.  
**Chỗ dễ sai:** Dừng CG quá chặt thì tốn công vô ích; quá lỏng thì mất tốc độ hội tụ: thử quy tắc dừng của sách.

<br clear="right">

<a id="lbfgs"></a>

### ⬜ 73. L-BFGS với vòng lặp hai bước (two-loop recursion)

**Mục:** 7.2 Limited-memory BFGS · **Độ khó:** khó  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Thuật toán được dùng thật để huấn luyện mô hình lớn khi không đủ bộ nhớ cho ma trận đầy đủ. Hai vòng lặp ngắn mà rất thông minh.  
**Code kiểm chứng:** Cài two-loop recursion, chạy với m = 3, 5, 20 cặp nhớ trên một hàm hàng nghìn chiều, so với scipy L-BFGS-B.  
**Chỗ dễ sai:** Thứ tự duyệt các cặp (s, y) trong hai vòng ngược nhau: đảo nhầm là hướng sai.

<br clear="right">

<a id="finite-diff-h"></a>

### ⬜ 74. Sai phân hữu hạn: chọn h bao nhiêu? Đồ thị chữ V ⭐

**Mục:** 8.1 Finite differences · **Độ khó:** dễ  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Hình chữ V là một trong những hình đẹp và bất ngờ nhất của tính toán số; ai làm gradient check cũng cần biết.  
**Code kiểm chứng:** Tính đạo hàm bằng sai phân tiến và sai phân trung tâm với h từ 1e-1 tới 1e-15, vẽ sai số log–log.  
**Chỗ dễ sai:** h càng nhỏ không càng tốt: dưới khoảng 1e-8 sai số làm tròn chiếm ưu thế và sai số tăng lại.

<br clear="right">

<a id="autodiff"></a>

### ⬜ 75. Tự viết vi phân tự động bằng số đối ngẫu (dual numbers) ⭐

**Mục:** 8.2 Automatic differentiation · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Khoảng 40 dòng code là hiểu PyTorch tính gradient bằng cách nào. Video rất hợp cho người học deep learning.  
**Code kiểm chứng:** Viết lớp Dual với phép cộng, nhân, sin, exp để có đạo hàm chính xác ở chế độ tiến; so với sai phân và với công thức.  
**Chỗ dễ sai:** Quên quy tắc tích cho phần đối ngẫu là đạo hàm sai mà không báo lỗi: kiểm bằng hàm biết đạo hàm.

<br clear="right">

<a id="lsq-qr-svd"></a>

### ⬜ 76. Least squares: normal equation, QR hay SVD? ⭐

**Mục:** 10.2 Linear least squares · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Trả lời câu hỏi còn treo sau video normal equation: vì sao thư viện thật không giải (XᵀX)⁻¹Xᵀy.  
**Code kiểm chứng:** Giải cùng một bài với ba cách trên ma trận có số điều kiện tăng dần, đo số chữ số đúng.  
**Chỗ dễ sai:** Normal equation bình phương số điều kiện: với cond = 1e8 nó mất gần hết chữ số, QR thì không.

<br clear="right">

<a id="gauss-newton-lm"></a>

### ⬜ 77. Gauss–Newton và Levenberg–Marquardt khớp đường cong mũ

**Mục:** 10.3 Nonlinear least squares · **Độ khó:** vừa  
**Nối từ:** ghi chú của mục này (chưa có video toán)  
**Vì sao đáng làm:** Bài toán khớp đường cong có ở mọi ngành, và là cầu nối giữa least squares và trust region.  
**Code kiểm chứng:** Khớp y = a·e^(bt) trên dữ liệu giả, cài Gauss–Newton và Levenberg–Marquardt, xuất phát gần và xa nghiệm.  
**Chỗ dễ sai:** Gauss–Newton phân kỳ khi xuất phát xa; Levenberg–Marquardt thì cứu được nhờ λ.

<br clear="right">

<a id="kkt-check"></a>

### ⬜ 78. Kiểm điều kiện KKT tại nghiệm máy tìm được

<a href="https://www.youtube.com/watch?v=wy_PaBOEbnY"><img src="https://i.ytimg.com/vi/wy_PaBOEbnY/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 12.3 First-order optimality · **Độ khó:** vừa  
**Nối từ video:** [Tại sao nhân tử Lagrange λ* = 0 khi ràng buộc không active?](https://www.youtube.com/watch?v=wy_PaBOEbnY)  
**Vì sao đáng làm:** Hình "gradient của hàm mục tiêu song song gradient ràng buộc" là trái tim của chương 12.  
**Code kiểm chứng:** Giải một bài 2 biến có ràng buộc bất đẳng thức bằng scipy (SLSQP), lấy nhân tử λ, kiểm bốn điều kiện KKT và vẽ ∇f cùng phương ∇c.  
**Chỗ dễ sai:** Ràng buộc không active thì λ phải bằng 0 (bù), nếu ra khác 0 là đọc nhầm nhân tử.

<br clear="right">

<a id="sensitivity"></a>

### ⬜ 79. Nhân tử Lagrange là "giá" của ràng buộc

<a href="https://www.youtube.com/watch?v=6g2qIzX9yO0"><img src="https://i.ytimg.com/vi/6g2qIzX9yO0/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 12.8 Lagrange multipliers & sensitivity · **Độ khó:** dễ  
**Nối từ video:** [Vì sao df/dε = -λ*||∇ci|| khi thay đổi ràng buộc ci(x)?](https://www.youtube.com/watch?v=6g2qIzX9yO0) · [Tại sao nhân tử Lagrange λ* = 0 khi ràng buộc không active?](https://www.youtube.com/watch?v=wy_PaBOEbnY)  
**Vì sao đáng làm:** Đây là ý nghĩa kinh tế của λ (giá bóng). Video gốc đã có, phần đo là kết thúc đẹp.  
**Code kiểm chứng:** Nới ràng buộc một lượng ε nhỏ, giải lại, đo Δf và so với −λε.  
**Chỗ dễ sai:** ε quá lớn thì xấp xỉ bậc nhất hỏng: vẽ theo nhiều ε.

<br clear="right">

<a id="lp-duality"></a>

### ⬜ 80. Đối ngẫu LP: giải primal và dual, kiểm hai giá trị bằng nhau

<a href="https://www.youtube.com/watch?v=j85JoFMH0F0"><img src="https://i.ytimg.com/vi/j85JoFMH0F0/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 12.9 Duality · **Độ khó:** vừa  
**Nối từ video:** [Tại sao bài toán đối ngẫu LP có ràng buộc ngầm A^T λ = c?](https://www.youtube.com/watch?v=j85JoFMH0F0) · [Tại sao q(λ) ≤ f(x) trong định lý Weak Duality?](https://www.youtube.com/watch?v=GtOATZjDGQs) · [Tại sao hàm dual objective q(λ) luôn concave và domain 𝒟 lồi?](https://www.youtube.com/watch?v=UGddFxbogXU)  
**Vì sao đáng làm:** Nối chuỗi video duality đã quay, và cho thấy cận dưới "luôn đúng" khép lại thành đẳng thức.  
**Code kiểm chứng:** Giải một LP nhỏ và bài đối ngẫu của nó bằng scipy.optimize.linprog, kiểm weak duality với điểm bất kỳ và strong duality tại nghiệm.  
**Chỗ dễ sai:** Viết bài đối ngẫu sai dấu ràng buộc là hai giá trị không gặp nhau: bài kiểm tự bắt lỗi.

<br clear="right">

<a id="least-norm"></a>

### ⬜ 81. Nghiệm chuẩn nhỏ nhất của Ax = b qua QR

<a href="https://www.youtube.com/watch?v=zjAzLlTsl44"><img src="https://i.ytimg.com/vi/zjAzLlTsl44/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 15.3 Elimination of variables · **Độ khó:** vừa  
**Nối từ video:** [Vì sao nghiệm Y(AY)⁻¹b từ phân rã QR là Least-Norm?](https://www.youtube.com/watch?v=zjAzLlTsl44) · [Phép chiếu Gram Schmidt và QR factor](https://www.youtube.com/watch?v=JyhO5lX_IZQ)  
**Vì sao đáng làm:** Ghép 18.06 (không gian null) với tối ưu có ràng buộc trong một bài.  
**Code kiểm chứng:** Với A nằm ngang, tính nghiệm least-norm bằng QR của Aᵀ, so với np.linalg.pinv và kiểm nó vuông góc với không gian null.  
**Chỗ dễ sai:** Lấy QR của A thay vì Aᵀ là ra sai chiều.

<br clear="right">

<a id="markowitz"></a>

### ⬜ 82. Danh mục đầu tư Markowitz: một bài QP có thật ⭐

<a href="https://www.youtube.com/watch?v=t6pKTKzIX_o"><img src="https://i.ytimg.com/vi/t6pKTKzIX_o/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 16.0 Quadratic programming · **Độ khó:** vừa  
**Nối từ video:** [Vì sao phương sai danh mục đầu tư là xᵀGx?](https://www.youtube.com/watch?v=t6pKTKzIX_o)  
**Vì sao đáng làm:** Ví dụ QP nổi tiếng nhất, có ý nghĩa ngoài đời. Hình đường biên hiệu quả rất đẹp.  
**Code kiểm chứng:** Sinh lợi suất giả cho 5 tài sản, giải QP cực tiểu xᵀGx với lợi suất mục tiêu, vẽ đường biên hiệu quả.  
**Chỗ dễ sai:** Quên ràng buộc tổng tỉ trọng bằng 1 thì nghiệm vô nghĩa.

<br clear="right">

<a id="kkt-qp"></a>

### ⬜ 83. Giải QP ràng buộc đẳng thức qua hệ KKT

<a href="https://www.youtube.com/watch?v=TYA0HbfhlHQ"><img src="https://i.ytimg.com/vi/TYA0HbfhlHQ/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 16.1–16.2 Equality-constrained QP · **Độ khó:** khó  
**Nối từ video:** [Vì sao ma trận KKT khả nghịch khi ZᵀGZ xác định dương?](https://www.youtube.com/watch?v=TYA0HbfhlHQ) · [Làm sao dùng phương pháp null-space để giải hệ KKT?](https://www.youtube.com/watch?v=pia4HYygkUo) · [Schur-Complement Method](https://www.youtube.com/watch?v=4pAJlcx-stw)  
**Vì sao đáng làm:** Biến cả chuỗi video chương 16 thành một bài giải có đáp số kiểm được.  
**Code kiểm chứng:** Dựng ma trận KKT, giải trực tiếp, so với cách null-space và với scipy.optimize.  
**Chỗ dễ sai:** Ma trận KKT không xác định dương: không dùng Cholesky cho nó.

<br clear="right">

<a id="projected-cg"></a>

### ⬜ 84. Projected CG giải QP mà không cần ma trận Z

<a href="https://www.youtube.com/watch?v=5bPRwGjoTIs"><img src="https://i.ytimg.com/vi/5bPRwGjoTIs/mqdefault.jpg" width="240" align="right"></a>

**Mục:** 16.3 Iterative methods for KKT · **Độ khó:** khó  
**Nối từ video:** [Làm sao projected CG tìm x mà không cần ma trận Z?](https://www.youtube.com/watch?v=5bPRwGjoTIs) · [Làm sao dùng thuật toán CG giải hệ thu gọn của QP?](https://www.youtube.com/watch?v=tsJJKkj2SoU)  
**Vì sao đáng làm:** Kết thúc tự nhiên cho phần CG và phần QP: hai mạch video gặp nhau.  
**Code kiểm chứng:** Cài projected CG với phép chiếu lên không gian null của A, so nghiệm với cách giải trực tiếp KKT.  
**Chỗ dễ sai:** Phép chiếu tính kém chính xác làm iterate trôi khỏi tập Ax = b: kiểm Ax − b sau mỗi bước.

<br clear="right">

