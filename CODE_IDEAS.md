# 🛠 Sắp quay: từ công thức tới code

Mỗi bài dưới đây lấy một kết quả đã chứng minh trong video toán, viết lại bằng numpy với **dữ liệu giả biết trước đáp án**, rồi kiểm xem code có ra đúng điều đã chứng minh không. Học xong một công thức, tự cài được nó mới là hiểu.

**Tiến độ: 0/27 đã quay** · Thứ tự đi theo lộ trình: CS229 trước, rồi MIT 18.06, Casella, Bishop, Nocedal.

[← Về trang chính](README.md) · [▶ Video bài giảng toán](https://studyboard.app/lectures/)

## CS229

### ⬜ 1. Tự kiểm chứng normal equation bằng numpy

<a href="https://www.youtube.com/watch?v=joRr5-iQwSc"><img src="https://i.ytimg.com/vi/joRr5-iQwSc/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao chiếu y lên không gian cột suy ra normal equation?](https://www.youtube.com/watch?v=joRr5-iQwSc) · [Làm sao dùng vi phân ma trận để tìm nghiệm normal equation?](https://www.youtube.com/watch?v=kcJ_nArR8b4)  
**Code kiểm chứng:** Đặt trước θ = (2, −3), sinh X và y = Xθ + nhiễu, giải θ = (XᵀX)⁻¹Xᵀy rồi so với θ đặt trước và với np.linalg.lstsq.  
**Chỗ dễ sai:** Quên cột toàn số 1 thì θ lệch hẳn; np.linalg.inv và np.linalg.solve cho kết quả khác nhau khi XᵀX gần suy biến.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 2. Tự viết batch gradient descent và SGD (quy tắc LMS)

<a href="https://www.youtube.com/watch?v=sqzGZXxg4dU"><img src="https://i.ytimg.com/vi/sqzGZXxg4dU/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Làm sao suy ra quy tắc cập nhật LMS từ gradient descent?](https://www.youtube.com/watch?v=sqzGZXxg4dU) · [Vì sao Stochastic Gradient Descent nhanh hơn Batch Gradient Descent?](https://www.youtube.com/watch?v=7CkjGmaO5UA)  
**Code kiểm chứng:** Cài cả hai, vẽ hàm lỗi theo số lần cập nhật, xem cả hai về gần nghiệm normal equation.  
**Chỗ dễ sai:** Learning rate hơi lớn là phân kỳ; SGD không đứng yên ở đáy mà dao động quanh đó.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 3. Nhiễu Gauss cho bình phương, nhiễu Laplace cho trị tuyệt đối

<a href="https://www.youtube.com/watch?v=gmMGJ9dlX0A"><img src="https://i.ytimg.com/vi/gmMGJ9dlX0A/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao hồi quy tuyến tính dùng tổng bình phương sai số?](https://www.youtube.com/watch?v=gmMGJ9dlX0A) · [Tại sao cực tiểu tổng bình phương sai số tương đương MLE?](https://www.youtube.com/watch?v=9bqQuZJyQdk)  
**Code kiểm chứng:** Sinh dữ liệu với nhiễu Gauss rồi nhiễu Laplace, khớp bằng tổng bình phương và tổng trị tuyệt đối, so hai đường.  
**Chỗ dễ sai:** Thêm vài điểm ngoại lai: bình phương bị kéo lệch mạnh, trị tuyệt đối thì gần như không.  
**Độ khó:** vừa

<br clear="right">

## MIT 18.06

### ⬜ 4. Ma trận chiếu P: kiểm P² = P, Pᵀ = P bằng numpy

<a href="https://www.youtube.com/watch?v=GaugfLdPv3I"><img src="https://i.ytimg.com/vi/GaugfLdPv3I/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Làm sao tìm ma trận chiếu lên không gian cột C(A)?](https://www.youtube.com/watch?v=GaugfLdPv3I) · [Chiếu lên 1D subspace span{a}. Vì sao ma trận chiếu luôn đối xứng và có P² = P?](https://www.youtube.com/watch?v=N3lyFCha--0) · [Vì sao b ∈ C(A) thì Pb = b, b ⟂ C(A) thì Pb = 0, và I − P chiếu lên N(Aᵀ)?](https://www.youtube.com/watch?v=ZmxPWbZiJHs)  
**Code kiểm chứng:** Dựng P = A(AᵀA)⁻¹Aᵀ cho một A ngẫu nhiên, kiểm P² = P, Pᵀ = P, Pb = b khi b ∈ C(A) và (I − P)b vuông góc với C(A).  
**Chỗ dễ sai:** So số thực bằng == là sai: phải dùng np.allclose.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 5. Bốn không gian con của một ma trận, tính bằng máy

<a href="https://www.youtube.com/watch?v=fdjo2Nbwk2E"><img src="https://i.ytimg.com/vi/fdjo2Nbwk2E/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao Left Nullspace vuông góc với Column Space?](https://www.youtube.com/watch?v=fdjo2Nbwk2E) · [Tại sao row space và null space luôn trực giao với nhau?](https://www.youtube.com/watch?v=GomcsySSQCw) · [Tại sao ma trận khử E cho biết cơ sở Left Nullspace?](https://www.youtube.com/watch?v=x6hV9XYOkH8)  
**Code kiểm chứng:** Dùng scipy.linalg.null_space và rank để lấy cơ sở của bốn không gian, kiểm số chiều r, n − r, m − r và tính vuông góc.  
**Chỗ dễ sai:** Rank tính bằng số thực phụ thuộc ngưỡng: một ma trận "gần" hạng thấp có thể ra rank đầy đủ.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 6. Khi nào AᵀA khả nghịch: thử cột phụ thuộc

<a href="https://www.youtube.com/watch?v=gkxPk7hBGNE"><img src="https://i.ytimg.com/vi/gkxPk7hBGNE/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Khi Ax=b vô nghiệm, điều kiện nào để A^T A khả nghịch?](https://www.youtube.com/watch?v=gkxPk7hBGNE) · [Tại Sao Rank = n Thì Không Có Biến Tự Do?](https://www.youtube.com/watch?v=NrYt3dlnowY)  
**Code kiểm chứng:** Cho A có hai cột gần trùng nhau, xem det, số điều kiện và nghiệm least squares thay đổi ra sao.  
**Chỗ dễ sai:** np.linalg.inv không báo lỗi mà trả về số khổng lồ: đọc số điều kiện trước khi tin nghiệm.  
**Độ khó:** vừa

<br clear="right">

## Casella

### ⬜ 7. Trung bình mẫu có phân phối N(μ, σ²/n): mô phỏng

<a href="https://www.youtube.com/watch?v=8oEGxDhqdME"><img src="https://i.ytimg.com/vi/8oEGxDhqdME/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì Sao Trung Bình Mẫu Có Phân Phối Chuẩn N(μ, σ²/n)?](https://www.youtube.com/watch?v=8oEGxDhqdME) · [Chứng minh X,Y ~ normal độc lập thì X+Y cũng là normal](https://www.youtube.com/watch?v=ZqHWCkV8iG0)  
**Code kiểm chứng:** Lấy hàng nghìn mẫu cỡ n, vẽ histogram của trung bình mẫu chồng lên đường N(μ, σ²/n).  
**Chỗ dễ sai:** Phương sai giảm theo 1/n chứ không phải 1/√n: độ lệch chuẩn mới giảm theo 1/√n.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 8. (n − 1)S²/σ² có phân phối χ² bậc n − 1

<a href="https://www.youtube.com/watch?v=V4s75gq78PI"><img src="https://i.ytimg.com/vi/V4s75gq78PI/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao (n-1)S²/σ² lại có phân phối Chi-Square χ²_{n-1}?](https://www.youtube.com/watch?v=V4s75gq78PI)  
**Code kiểm chứng:** Mô phỏng S² từ mẫu Normal, so histogram của (n − 1)S²/σ² với mật độ χ²ₙ₋₁ của scipy.  
**Chỗ dễ sai:** np.var mặc định chia cho n (ddof=0): phải dùng ddof=1, nếu không histogram lệch khỏi χ².  
**Độ khó:** dễ

<br clear="right">

### ⬜ 9. Cận Cramér–Rao: ước lượng nào chạm cận?

<a href="https://www.youtube.com/watch?v=-SLkW13UqYQ"><img src="https://i.ytimg.com/vi/-SLkW13UqYQ/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Làm sao chứng minh bất đẳng thức Cramér-Rao bằng Cauchy-Schwarz?](https://www.youtube.com/watch?v=-SLkW13UqYQ) · [Ôn lại tí xíu về Best Unbiased Estimator, có Variance nhỏ nhất](https://www.youtube.com/watch?v=0QxT5Qi1RfE)  
**Code kiểm chứng:** Với Poisson(λ), tính phương sai mô phỏng của trung bình mẫu và so với cận 1/(n·I(λ)); thử thêm một ước lượng không hiệu quả.  
**Chỗ dễ sai:** Cận chỉ áp dụng cho ước lượng không chệch: ước lượng chệch có thể có phương sai thấp hơn cận.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 10. Ước lượng nhất quán: nhìn nó hội tụ

<a href="https://www.youtube.com/watch?v=0VsNJwvCuyc"><img src="https://i.ytimg.com/vi/0VsNJwvCuyc/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao trung bình mẫu là ước lượng nhất quán của theta?](https://www.youtube.com/watch?v=0VsNJwvCuyc) · [Làm sao chứng minh ước lượng nhất quán thông qua phương sai và bias?](https://www.youtube.com/watch?v=poSnFMbZrPE)  
**Code kiểm chứng:** Vẽ ước lượng theo cỡ mẫu n tăng dần cho nhiều lần chạy, thấy chúng dồn về θ thật.  
**Chỗ dễ sai:** Không chệch không có nghĩa là nhất quán, và ngược lại: dựng một ví dụ cho mỗi chiều.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 11. Var(1/X̄) = ∞ mà phương pháp delta vẫn hữu hạn

<a href="https://www.youtube.com/watch?v=6VEx9tZ_djo"><img src="https://i.ytimg.com/vi/6VEx9tZ_djo/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Phương sai giới hạn vs tiệm cận: vì sao Var(1/X̄) = ∞ mà phương pháp delta lại hữu hạn?](https://www.youtube.com/watch?v=6VEx9tZ_djo) · [Ví dụ 10.1.10: vì sao phương sai của Yn ra vô cùng mà phương sai tiệm cận vẫn bằng 1?](https://www.youtube.com/watch?v=lrqdnM_G9_Q) · [Tại sao [h(θ̂) - h(θ)] / √Var^(h(θ̂)) hội tụ về N(0,1)?](https://www.youtube.com/watch?v=beyWo5KCi6c)  
**Code kiểm chứng:** Mô phỏng 1/X̄: phương sai mẫu nhảy loạn khi chạy lại, nhưng phân phối của √n(1/X̄ − 1/μ) vẫn ra chuông như phương pháp delta.  
**Chỗ dễ sai:** Một lần chạy cho phương sai "bình thường" dễ làm tưởng là hữu hạn: phải chạy nhiều lần mới thấy.  
**Độ khó:** khó

<br clear="right">

### ⬜ 12. Khoảng tin cậy Wald và Score cho p: cái nào phủ đúng 95%?

<a href="https://www.youtube.com/watch?v=UO_2KJVR6fY"><img src="https://i.ytimg.com/vi/UO_2KJVR6fY/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao nghịch đảo Score Test ra khoảng tin cậy cho p?](https://www.youtube.com/watch?v=UO_2KJVR6fY) · [Cách lập phương trình bậc hai tìm khoảng tin cậy Binomial Score?](https://www.youtube.com/watch?v=t5L8jQeG_nU)  
**Code kiểm chứng:** Mô phỏng tỉ lệ phủ thật của hai khoảng theo p từ 0.01 tới 0.5.  
**Chỗ dễ sai:** Wald phủ kém hẳn khi p gần 0 hoặc n nhỏ: đây là lý do có khoảng Score.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 13. Hồi quy logistic cho dữ liệu tàu Challenger, tự viết Newton

<a href="https://www.youtube.com/watch?v=ep2pXPzn1IQ"><img src="https://i.ytimg.com/vi/ep2pXPzn1IQ/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Làm sao logistic regression dự đoán thảm họa tàu Challenger ở 31°F?](https://www.youtube.com/watch?v=ep2pXPzn1IQ) · [Xây dựng likelihood của Logistics Regression như thế nào? (phần 1)](https://www.youtube.com/watch?v=c7g727RW818) · [Vì sao MLE của Logistic Regression không tồn tại với extreme data?](https://www.youtube.com/watch?v=ciIfBvGwo9w)  
**Code kiểm chứng:** Tự viết Newton–Raphson cho log-likelihood, so với statsmodels, dự đoán xác suất hỏng ở 31°F.  
**Chỗ dễ sai:** Dữ liệu tách được hoàn toàn thì MLE không tồn tại: hệ số chạy ra vô cùng sau mỗi vòng lặp.  
**Độ khó:** vừa

<br clear="right">

## Bishop

### ⬜ 14. Logistic regression bằng IRLS

<a href="https://www.youtube.com/watch?v=OefUwDAl93Q"><img src="https://i.ytimg.com/vi/OefUwDAl93Q/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao Newton-Raphson trong Logistic Regression lại ra Weighted Least Squares?](https://www.youtube.com/watch?v=OefUwDAl93Q) · [Vì sao nghiệm IRLS lại có dạng Weighted Least Squares?](https://www.youtube.com/watch?v=uW9swHIgaPw) · [Mẹo dùng vi phân vector để tìm ma trận Hessian của Logistic Regression chỉ trong 3 phút.](https://www.youtube.com/watch?v=FZ8WIyEcWwk)  
**Code kiểm chứng:** Cài IRLS (Newton với ma trận trọng số R), so hệ số với sklearn khi tắt regularization.  
**Chỗ dễ sai:** Dữ liệu tách được thì ‖w‖ tăng mãi (video XzhGTA5AeNU): phải dừng sau số vòng cố định hoặc thêm prior.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 15. Newton giải hồi quy tuyến tính đúng một bước

<a href="https://www.youtube.com/watch?v=KQozp2d2dy8"><img src="https://i.ytimg.com/vi/KQozp2d2dy8/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao Newton-Raphson giải Linear Regression chỉ trong đúng 1 bước?](https://www.youtube.com/watch?v=KQozp2d2dy8) · [Cách tự derive gradient và Hessian của hàm quadratic](https://www.youtube.com/watch?v=kI2yukn25aQ)  
**Code kiểm chứng:** Chạy một bước Newton từ một w bất kỳ, kiểm nó trùng nghiệm least squares.  
**Chỗ dễ sai:** Hessian XᵀX suy biến thì bước Newton không xác định, giống chỗ AᵀA ở MIT 18.06.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 16. Kiểm đạo hàm softmax cross-entropy = y − t bằng sai phân

<a href="https://www.youtube.com/watch?v=x2nqrx_1N-g"><img src="https://i.ytimg.com/vi/x2nqrx_1N-g/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao đạo hàm Softmax Cross-Entropy theo ak bằng yk - tk?](https://www.youtube.com/watch?v=x2nqrx_1N-g) · [Tại sao đạo hàm Softmax ∂yk/∂aj lại bằng yk(Ikj - yj)?](https://www.youtube.com/watch?v=RfrcgvaQmgU) · [Tại sao đạo hàm Cross-Entropy theo w_j bằng (y_nj - t_nj)Φ_n?](https://www.youtube.com/watch?v=SNbte9J7NL8)  
**Code kiểm chứng:** Gradient check: so công thức y − t với đạo hàm số (E(a + h) − E(a − h))/2h.  
**Chỗ dễ sai:** Tính softmax ngây thơ thì tràn số với a lớn: trừ max(a) trước khi lấy mũ.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 17. Backprop cho mạng 2 tầng tanh, tự viết và tự kiểm

<a href="https://www.youtube.com/watch?v=ynakCCSkgh0"><img src="https://i.ytimg.com/vi/ynakCCSkgh0/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Cách Tính Đạo Hàm Backprop Trong Mạng 2 Layer Dùng Hàm Tanh?](https://www.youtube.com/watch?v=ynakCCSkgh0) · [Cách Suy Ra Công Thức Backpropagation 5.56 Bằng Vi Phân Toàn Phần?](https://www.youtube.com/watch?v=X3c2DARr8EM) · [Tại sao Backpropagation chỉ tốn O(W) còn Finite Difference tốn O(W^2)?](https://www.youtube.com/watch?v=vnhEb1jYjho)  
**Code kiểm chứng:** Cài forward và backward, gradient check từng trọng số, rồi đo thời gian backprop O(W) so với sai phân O(W²).  
**Chỗ dễ sai:** Sai shape một chiều là gradient vẫn chạy mà sai: gradient check bắt được lỗi này.  
**Độ khó:** khó

<br clear="right">

### ⬜ 18. Gradient descent đi zíc zắc: vì trị riêng Hessian

<a href="https://www.youtube.com/watch?v=s0CUmjNqJO8"><img src="https://i.ytimg.com/vi/s0CUmjNqJO8/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao hướng dốc nhất khiến Gradient Descent đi zíc zắc?](https://www.youtube.com/watch?v=s0CUmjNqJO8) · [Vì sao trị riêng Hessian H quyết định trục elip hàm lỗi E(w)?](https://www.youtube.com/watch?v=Vb8O7m3jSBQ) · [Vì sao ma trận H xác định dương khi mọi λi dương?](https://www.youtube.com/watch?v=7BRVYlKSOGk)  
**Code kiểm chứng:** Vẽ đường đồng mức của một hàm bậc hai có số điều kiện lớn, chồng đường đi của gradient descent.  
**Chỗ dễ sai:** Tăng learning rate để đi nhanh hơn thì phân kỳ theo trục dốc nhất.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 19. Fisher discriminant: w ∝ S_W⁻¹(m₂ − m₁)

<a href="https://www.youtube.com/watch?v=XWXHBKtAWK0"><img src="https://i.ytimg.com/vi/XWXHBKtAWK0/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao hướng tối ưu w của Fisher là Sw⁻¹(m2 - m1)?](https://www.youtube.com/watch?v=XWXHBKtAWK0) · [Tại sao vectơ chiếu w phải song song với đường nối hai tâm?](https://www.youtube.com/watch?v=9rn2c18KCbI) · [Vì sao Least Squares lại cho cùng nghiệm w với Fisher Criterion?](https://www.youtube.com/watch?v=AxZbMJ3AD1E)  
**Code kiểm chứng:** Sinh hai lớp Gauss, tính hướng Fisher, so với hướng nối hai tâm và với nghiệm least squares.  
**Chỗ dễ sai:** Hướng nối hai tâm trông hợp lý nhưng chồng lấn nhiều khi hai lớp có hiệp phương sai dẹt.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 20. Hậu nghiệm Beta của Bernoulli cập nhật theo dữ liệu

<a href="https://www.youtube.com/watch?v=bbf8qVhzBL8"><img src="https://i.ytimg.com/vi/bbf8qVhzBL8/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao phân phối hậu nghiệm của Bernoulli lại ra Beta?](https://www.youtube.com/watch?v=bbf8qVhzBL8) · [Vì sao dùng phân phối Beta liên hợp để ước lượng tham số mu?](https://www.youtube.com/watch?v=3p7bkNSwRJc)  
**Code kiểm chứng:** Tung đồng xu giả, vẽ hậu nghiệm Beta sau 0, 1, 5, 50 lần tung.  
**Chỗ dễ sai:** Prior Beta(1, 1) với 3 lần ngửa liền cho kết quả rất khác MLE = 1.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 21. Đường đồng mức Gaussian là elip theo vectơ riêng

<a href="https://www.youtube.com/watch?v=EJiJJy2Vz2k"><img src="https://i.ytimg.com/vi/EJiJJy2Vz2k/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao đường đồng mức Gaussian là hình elip theo eigenvector?](https://www.youtube.com/watch?v=EJiJJy2Vz2k) · [Làm sao phân rã trị riêng ma trận hiệp phương sai Gaussian?](https://www.youtube.com/watch?v=3E3zto9T59Y) · [Vì sao ma trận hiệp phương sai Gaussian luôn đối xứng?](https://www.youtube.com/watch?v=B_vTvxb-xfg)  
**Code kiểm chứng:** Lấy mẫu từ một Gauss 2 chiều, tính vectơ riêng của ma trận hiệp phương sai mẫu, vẽ chúng lên đám điểm.  
**Chỗ dễ sai:** np.linalg.eig không bảo đảm thứ tự và độ dài: với ma trận đối xứng dùng np.linalg.eigh.  
**Độ khó:** dễ

<br clear="right">

### ⬜ 22. Xấp xỉ Laplace: so với tích phân số

<a href="https://www.youtube.com/watch?v=0uDZAp4dJl4"><img src="https://i.ytimg.com/vi/0uDZAp4dJl4/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao Taylor bậc hai của ln f(z) tạo ra Gaussian?](https://www.youtube.com/watch?v=0uDZAp4dJl4) · [Tại sao ma trận hiệp phương sai của xấp xỉ Laplace là A⁻¹?](https://www.youtube.com/watch?v=7rFrudmIrBk) · [Dùng xấp xỉ Laplace để tính model evidence như thế nào?](https://www.youtube.com/watch?v=zN8OKJaXohE) · [Làm Sao Xấp Xỉ Model Evidence Từ Normalizing Constant Z?](https://www.youtube.com/watch?v=_IFymiaGRCQ)  
**Code kiểm chứng:** Chọn một f(z) một chiều không phải Gauss, tính hằng số chuẩn hóa Z bằng tích phân số và bằng công thức Laplace.  
**Chỗ dễ sai:** Laplace tốt khi f có một đỉnh, gần đối xứng; với f lệch hẳn sai số lớn, cho người xem thấy.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 23. Early stopping trông giống L2 regularization

<a href="https://www.youtube.com/watch?v=3O0cMGRgNJk"><img src="https://i.ytimg.com/vi/3O0cMGRgNJk/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao early stopping lại tương đương với L2 regularization?](https://www.youtube.com/watch?v=3O0cMGRgNJk)  
**Code kiểm chứng:** Cho hồi quy tuyến tính chạy gradient descent, dừng sớm ở nhiều mốc, so trọng số với nghiệm ridge.  
**Chỗ dễ sai:** Giống chỉ gần đúng, theo các hướng trị riêng của Hessian, không phải bằng nhau.  
**Độ khó:** khó

<br clear="right">

## Nocedal

### ⬜ 24. Conjugate gradient tự viết: hội tụ tối đa n bước

<a href="https://www.youtube.com/watch?v=fuxN3Abpx2M"><img src="https://i.ytimg.com/vi/fuxN3Abpx2M/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Thuật toán 5.2 Practical Conjugate Gradient](https://www.youtube.com/watch?v=fuxN3Abpx2M) · [Vì sao phương pháp hướng liên hợp hội tụ sau tối đa n bước?](https://www.youtube.com/watch?v=V3qSJFNY3HM) · [Chứng minh theorem 5.3 (Conjugate Gradient)](https://www.youtube.com/watch?v=LqnLjjuFg2k)  
**Code kiểm chứng:** Cài CG cho Ax = b với A đối xứng xác định dương, đếm số bước, so với gradient descent.  
**Chỗ dễ sai:** Trên máy, số thực làm các hướng mất tính liên hợp: có khi cần hơn n bước.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 25. CG nhanh khi trị riêng co cụm

<a href="https://www.youtube.com/watch?v=oXPpOjqmydk"><img src="https://i.ytimg.com/vi/oXPpOjqmydk/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Tại sao conjugate gradient hội tụ nhanh khi trị riêng co cụm?](https://www.youtube.com/watch?v=oXPpOjqmydk) · [Vì sao conjugate gradient chỉ mất r bước với r trị riêng?](https://www.youtube.com/watch?v=0ANvAfw43UE) · [Làm sao biểu diễn sai số conjugate gradient qua các trị riêng?](https://www.youtube.com/watch?v=c6gBFtYkgSk)  
**Code kiểm chứng:** Dựng A có r trị riêng khác nhau, thấy CG xong sau r bước; rồi rải trị riêng ra và xem nó chậm lại.  
**Chỗ dễ sai:** Số điều kiện không kể hết câu chuyện: cách trị riêng phân bố mới quyết định.  
**Độ khó:** vừa

<br clear="right">

### ⬜ 26. Preconditioned CG và số điều kiện

<a href="https://www.youtube.com/watch?v=y32g58ig4uE"><img src="https://i.ytimg.com/vi/y32g58ig4uE/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Thuật toán Preconditioned CG](https://www.youtube.com/watch?v=y32g58ig4uE) · [Ôn lại condition number và tỷ số (√κ - 1)/(√κ + 1) đánh giá sai số conjugate gradient thế nào?](https://www.youtube.com/watch?v=h9LjOsBxP8s) · [Vì sao condition number bằng tỷ số giữa λ_max và λ_min? (phần 2)](https://www.youtube.com/watch?v=UaXk778wf-U)  
**Code kiểm chứng:** So CG thường và CG có preconditioner đường chéo trên một A có số điều kiện lớn.  
**Chỗ dễ sai:** Preconditioner phải đối xứng xác định dương, nếu không thuật toán vỡ.  
**Độ khó:** khó

<br clear="right">

### ⬜ 27. Giải QP ràng buộc đẳng thức qua hệ KKT

<a href="https://www.youtube.com/watch?v=TYA0HbfhlHQ"><img src="https://i.ytimg.com/vi/TYA0HbfhlHQ/mqdefault.jpg" width="260" align="right"></a>

**Nối từ:** [Vì sao ma trận KKT khả nghịch khi ZᵀGZ xác định dương?](https://www.youtube.com/watch?v=TYA0HbfhlHQ) · [Làm sao dùng phương pháp null-space để giải hệ KKT?](https://www.youtube.com/watch?v=pia4HYygkUo) · [Schur-Complement Method](https://www.youtube.com/watch?v=4pAJlcx-stw)  
**Code kiểm chứng:** Dựng ma trận KKT, giải trực tiếp, so với cách null-space và với scipy.optimize.  
**Chỗ dễ sai:** Ma trận KKT không xác định dương: không dùng Cholesky cho nó.  
**Độ khó:** khó

<br clear="right">

