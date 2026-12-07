# 10.2 Linear Least-Square Problem

📊 **Progress:** `9` Notes | `11` Screenshots | `8` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**9 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Linear least-squares problem formulation** · Thiết lập bài toán bình phương tối thiểu tuyến tính |
| 1 | [Problem formulation — definition and linear residual representation](#node-1ovdxo4)<br><sub>Thiết lập bài toán — định nghĩa và biểu diễn phần dư tuyến tính</sub> |
| | **Normal equations approach** · Phương pháp phương trình chuẩn |
| 2 | [Normal equations — solution via Cholesky factorization](#node-ceyn10w)<br><sub>Phương trình chuẩn — giải bằng phân rã Cholesky</sub> |
| | **QR factorization approach** · Phương pháp phân tích QR |
| 3 | [QR factorization — derivation of optimal solution](#node-4qw5hsw)<br><sub>Phân tích QR — suy dẫn nghiệm tối ưu</sub> |
| | **Singular value decomposition approach** · Phương pháp phân tích suy biến SVD |
| 4 | [SVD approach — motivation and geometric foundation](#node-jhu33ml)<br><sub>Phương pháp SVD — động lực và nền tảng hình học</sub> |
| 5 | [SVD approach — derivation of least-squares solution](#node-xupdku2)<br><sub>Phương pháp SVD — suy dẫn nghiệm bình phương tối thiểu</sub> |
| 6 | [SVD approach — sensitivity analysis via singular values](#node-2tsnkwj)<br><sub>Phương pháp SVD — phân tích độ nhạy qua các giá trị suy biến</sub> |
| | **Comparison of direct methods** · So sánh các phương pháp trực tiếp |
| 7 | [Method comparison — trade-offs between Cholesky and QR](#node-na2d7pw)<br><sub>So sánh phương pháp — đánh giá ưu nhược điểm giữa Cholesky và QR</sub> |
| | **SVD for rank-deficient problems** · SVD cho bài toán khuyết hạng |
| 8 | [Rank-deficient SVD — derivation of minimum-norm solution](#node-0hoe8tb)<br><sub>SVD khi khuyết hạng — suy dẫn nghiệm có chuẩn nhỏ nhất</sub> |
| | **Iterative methods for least squares** · Phương pháp lặp cho bình phương tối thiểu |
| 9 | [Iterative methods — conjugate gradient framework for large systems](#node-x7aktmm)<br><sub>Phương pháp lặp — áp dụng conjugate gradient cho hệ quy mô lớn</sub> |

---

<a id="node-r7vnce1"></a>

<br>

<a id="node-1ovdxo4"></a>

## Problem formulation — definition and linear residual representation
<sub>Thiết lập bài toán — định nghĩa và biểu diễn phần dư tuyến tính</sub>

<p align="center"><kbd><img src="assets/puzjzt1jeb.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì phần 10.1 ta đã làm quen với bài toán least-square, và trong đó đã nói về Φ(x, t) là hàm dùng để dự đoán y từ input t dựa trên giá trị tham số x. Vậy thì nay, gs cho biết, rất nhiều khi người ta dùng hàm Φ là hàm tuyến tính theo x, khi đó ta có bài toán least-square tuyến tính (đây chính là linear regression)
>
>
>
> Thế thì, vì Φ(x, t) là hàm tuyến tính, nó sẽ kéo theo residual rj(x) = Φ(x,tj) - yj cũng là hàm tuyến tính. Do đó, nếu xét hàm r(x) (còn nhớ, nó là hàm vector → vector, nhận vào vector x, trả ra vector các rj(x) = Φ(x,tj) - yj) thì nó cũng la hàm tuyến tính theo x. Và như vậy, nhớ lại một ý đã học trong MIT 18s096, khi gs Steve nói về đạo hàm của hàm vector → vector, thì ông nói rằng: khi nói về cách để tìm Jacobian, nguyên tắc là ta sẽ đi tìm một linear operator act on vector dx để có df. Thì với việc dx và df đều là vector, linear operator duy nhất biến vector dx thành vector df chính là phép nhân với một matrix, do đó đạo hàm cấp một của hàm vector → vector là matrix, gọi là Jacobian matrix.
>
>
>
> Như vậy, tuy không liên quan lắm nhưng mình hiểu rằng, ở đây gs Nocedal chính là dùng lập luận đó: nói rằng, vì r(x) là hàm tuyến tính của x, nên nhất định nó phải có dạng một linear operator act on vector x: Và như vậy chỉ có thể là có dạng một matrix nào đó nhân với vector x mà thôi, ta gọi nó là matrix J: r(x) = Jx - y là vậy.
>
>
>
> Cũng có thể hiểu cách khác, vì rj(x) là hàm tuyến tính với vector x, và rj(x) là scalar, nên để có một hàm tuyến tính tác dụng lên vector x, để ra scalar rj(x) thì trong số các hàm vector → scalar, thì chỉ có hàm dot product là hàm tuyến tính. Như vậy rj(x) phải là dot product của vector x với vector gì đó không phụ thuộc x. Ta gọi vector đó là uj, thì ta có rj(x) = ujTx - yj.
>
>
>
> Ở đây cần lưu ý một chút, mình đã nghe điều này nhiều lần trong các lớp AI, S.Boyd: Thật ra nếu nói chính xác, thì việc Φ(x, t) là hàm linear thì hàm residual rj(x) = Φ(x, tj) - yj PHẢI LÀ HÀM AFFINE, chứ không phải là hàm linear.
>
> Lí do, linear function nếu chặt chẽ, phải thỏa tính chất f(α x + β) = α f(x) + β. Nhưng ở đây ko thỏa: rj(α x + β) = Φ(αx + β, tj) - yj = α Φ(x, tj) + β - yj, và cái này khác α rj(x) + β (= α \[Φ(x, tj) - yj\] + β = α Φ(x, tj) - αyj + β). Nhưng người ta kiểu như coi như nó là hàm tuyến tính.
>
>
>
> Như vậy, với rj(x) = yjTx - yj, thì đặt uj làm các hàng của một matrix, gọi là J, thì ta cũng có r(x) = Jx - y.
>
>
>
> ---
>
>
>
> Như vậy, objective lúc này trở thành: f(x) = (1/2)r(x)ᵀr(x) = (1/2)(Jx - y)ᵀ(Jx - y) = (1/2)||Jx - y||².
>
>
>
> Thử xem ∇f và Hessian ∇²f là gì:
>
>
>
> Dùng kiến thức đã học trong MIT 18s096: ta sẽ tìm cách đưa df thành linear operator act on dx, khi đó sẽ thấy gradient ∇f:
>
>
>
> df = f(x + dx) - f(x) = (1/2)(J(x+dx) - y)ᵀ(J(x+dx) - y) - (1/2)(Jx - y)ᵀ(Jx - y)
>
>
>
> = (1/2) \[(J(x+dx) - y)ᵀ(J(x+dx) - y) - (Jx - y)ᵀ(Jx - y)\]
>
>
>
> = (1/2) \[(Jx + Jdx - y)ᵀ(Jx + Jdx - y) - (Jx - y)ᵀ(Jx - y)\]
>
>
>
> = (1/2) \[(xᵀJᵀ + dxᵀJᵀ - yᵀ)(Jx + Jdx - y) - (xᵀJᵀ - yᵀ)(Jx - y)\]
>
>
>
> = (1/2) \[xᵀJᵀJx + dxᵀJᵀJx - yᵀJx + xᵀJᵀJdx + dxᵀJᵀJdx - yᵀJdx - xᵀJᵀy - dxᵀJᵀy + yᵀy - (xᵀJᵀJx - yᵀJx - xᵀJᵀy + yᵀy)\]
>
>
>
> = (1/2) \[xᵀJᵀJx + dxᵀJᵀJx - yᵀJx + xᵀJᵀJdx + dxᵀJᵀJdx - yᵀJdx - xᵀJᵀy - dxᵀJᵀy + yᵀy - xᵀJᵀJx + yᵀJx + xᵀJᵀy - yᵀy\]
>
>
>
> Bỏ hết các term bậc 2, và cancel out hết ta còn:
>
>
>
> = (1/2) \[2xᵀJᵀJdx - 2yᵀJdx\]
>
>
>
> = (xᵀJᵀJ - yᵀJ)dx
>
>
>
> = \[(xᵀJᵀ - yᵀ)J\]dx
>
>
>
> Vậy tại đây ta có df = (xᵀJᵀJ - yᵀJ)dx
>
>
>
> ⇨ ∇f(x) = \[(xᵀJᵀ - yᵀ)J\]ᵀ = Jᵀ((xᵀJᵀ - yᵀ)ᵀ = **Jᵀ(Jx - y)** → đây **chính là công thức trong sách.**
>
>
>
> Còn Hessian, có hai cách làm, đưa df thành bilinear form của dx và dx' hoặc đưa d∇f về dạng linear operator act on dx.
>
>
>
> Dùng cách hai cho dễ:
>
>
>
> Xét d∇f(x) = ∇f(x + dx) - ∇f(x) = Jᵀ(J(x+dx) - y) - Jᵀ(Jx - y)
>
>
>
> = Jᵀ(Jx + Jdx - y) - Jᵀ(Jx - y)
>
>
>
> = JᵀJx + JᵀJdx - Jᵀy - JᵀJx + Jᵀy
>
>
>
> = JᵀJdx
>
>
>
> Tới đây ta đã có kết quả thể hiện d ∇f(x) ở dạng một linear operator act on dx, và vì với hàm ∇f(x) là vector → vector function, nên linear operator act on vector dx cho ra vector df chỉ có thể là một matrix. Và với kết quả trên thì **Jacobian chính là JᵀJ** (J transposed J, dĩ nhiên là matrix đối xứng)
>
>
>
> ---
>
>
>
> Tiếp, một ý cũng không khó hiểu: Ông nói hàm f(x) là convex (hàm lồi): Vì sao lồi?
>
>
>
> Nhờ ee364A, và Convex Optimization của S.Boyd, mình biết, để chứng minh hàm lồi thì có thể dựa vào định nghĩa: là hàm f muốn lồi thì nó phải thỏa: f(αx + (1-α)y) ≤ αf(x) + (1-α)f(y). Hoặc dùng các theorem: Điều kiện đủ cho hàm lồi bậc hai: đạo hàm cấp hai phải luôn không âm (Hessian luôn xác định bán dương).
>
>
>
> Ở đây ta dùng điều kiện đủ bậc hai, cho dễ dễ thấy, ta đã có Hessian là JᵀJ, thì như đã biết JᵀJ chắc chắn là positive semi definite: Chỉ cần xét quadratic form của nó (nhớ MIT 18.06 ta biết, chỉ cần chỉ ra quadratic form của nó luôn ko âm): zᵀJᵀJz = (Jᵀz)ᵀ(Jᵀz) = ||Jᵀz||², đây là bình phương của norm của vector Jᵀz, dĩ nhiên luôn không âm. Kết luận JᵀJ possitive semi definite ⇨ f là hàm lồi.
>
>
>
> ---
>
>
>
> Và cuối cùng, vì f là hàm lồi, bài toán minimize f, ko có constraint gì, dĩ nhiên là bài toán lồi (convex optimization problem). (nếu đúng, phải xét thêm domain là tập lồi nữa, nhưng domain ở đây là R^n, dĩ nhiên là tập lồi). Và lúc này, dùng một theorem nói rằng, khi x\* là điểm có gradient vanish, nó là local minimizer thì cũng sẽ là global minimizer luôn. (Ở đây có hai kiến thức lồng vào: x\* là có ∇f(x\*) = 0 → nó là critical point, nhưng với hàm lồi, thì chứng tỏ nó cũng là local minimizer do độ cong không âm kiến khi đi ra xa khỏi x\*, hàm chỉ có thể đi lên. Và cùng vì tính chất hàm lồi, đảm bảo không thể có vụ đi xuống lại, nên ko thể có local minimizer nào khác.
>
>
>
> Như vậy, chỉ cần giải điều kiện gradient vanish là đủ để tìm minimizer:
>
>
>
> Jᵀ(Jx\* - y) = 0 ⇔ JᵀJx = Jᵀy.
>
>
>
> Và đây, gs nói, cũng chính là normal equation.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú của bạn cực kỳ chi tiết, chính xác và thể hiện sự hiểu biết sâu sắc về từng khái niệm. Việc bạn tự mình chứng minh gradient và Hessian, cũng như giải thích tính lồi và phương trình chuẩn từ các nguyên tắc cơ bản, là rất ấn tượng.

<br>

<a id="node-ceyn10w"></a>

### Normal equations — solution via Cholesky factorization
<sub>Phương trình chuẩn — giải bằng phân rã Cholesky</sub>

<p align="center"><kbd><img src="assets/1s43hj2y20h.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/d2nowcb4udv.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì phần tiếp theo, gs sẽ mô tả sơ vài thuật toán chính giúp giải bài toán này.
>
>
>
> Thì cái đầu tiên đơn giản là giải cái normal equation này JᵀJx = Jᵀy, vì nghiệm của nó chính là solution của bài toán này. (Đây là lúc ta nhớ lúc trước có chỗ thấy người ta nói bài toán không có closed-form solution, thì mình hiểu rằng, tức là không phải bài toán nào cũng có solution thể hiện dưới dạng closed-form, ví dụ như ở đây, về cơ bản, là có thể, vì nhân hai vế cho JᵀJ⁻¹, ta sẽ có x = (JᵀJ)⁻¹Jᵀy. (với việc giả định J full column rank thì ta sẽ có JᵀJ invertible)
>
>
>
> Rồi, thế thì, để giải normal equation, đại khái thuật toán sẽ làm 3 bước:
>
>
>
> i) Tính toán ra matrix hệ số JᵀJ và vector Jᵀy
>
>
>
> ii) Phân tách matrix JᵀJ thành dạng tích của hai matrix tam giác thông qua phép phân rã Cholesky.
>
>
>
> iii) Giải lần lượt hai hệ phương trình tuyến tính với mà mỗi hệ đều có matrix hệ số là tam giác, khiến quá trình chỉ là back hay forward substitution.
>
>
>
> Thế thì trong bước 2, gs cho biết ta sẽ đảm bảo có thể phân tách được JᵀJ thành R'TR' (trong sách là R_bar) nếu m ≥ n và J full column rank. Thử phân tích xem vì sao?
>
>
>
> Nếu m ≥ n, thì tức là ta có matrix J cao ốm (nhiều hàng hơn cột), và full column rank tức mọi cột độc lập và khi đó JᵀJ sẽ full rank (chứng minh nhanh: Giả sử **A full rank nhưng AᵀA không fullrank** → tồn tại x khác 0 khiến AᵀAx = 0. A full rank thì Ax phải khác 0 khi x khác 0 do nullspace của A chỉ có {0}. Mà Aᵀ(Ax) = 0 ⇨ Ax nằm trong left nullspace C(Aᵀ), là orthogonal complement với column space C(A) (cặp orthogonal complemt còn lại là nullspace và rowspace). Nhưng với x khác 0 thì Ax do A full column rank, sẽ phải nằm trong C(A), là vector khác 0 trong C(A).Do đó không thể có chuyện nó là left nullspace vector được. Như vậy mâu thuẫn giả thiết. Nên AᵀA phải full rank. Vậy áp dụng vào đây, J full column rank thì JᵀJ full rank.
>
>
>
> Ngoài ra, vì JᵀJ là gram matrix, là matrix positive semi definite (check quadratic form uTJᵀJu = (Ju)ᵀJu = ||Ju||² ≥ 0 với mọi u), điều này đồng nghĩa mọi eigenvalue không âm, mà ở trên đã nói nó full rank, tức là không có eigenvalue bằng 0.
>
>
>
> Vậy, JᵀJ là matrix **xác định dương** (positive definite) → Thoả điều kiện tồn tại của Cholesky factorization.
>
>
>
> ---
>
>
>
> Tiếp, ông nói cách làm này cơ bản cũng tốt nhưng có nhược điểm chí mạng là condition number của JᵀJ = bình phương của condition number của J, mà relative error của solution lại thường là tỉ lệ thuận với condition number. Do đó, sai số của phương pháp này thường lớn hơn các phương pháp khác. Và hơn nữa, có thể khi J có condition number quá lớn (gọi là ill condition) thì thuật toán này còn có thể fail (do bước phân rã Cholesky fail do eigenvalue bằng 0 do lỗi làm tròn)
>
>
>
> Cùng phân tích chút xíu về đoạn này.
>
>
>
> Còn nhớ đã học trong MIT 18.06 condition number của matrix A được định nghĩa là tỉ lệ của stretching factor lớn nhất và nhỏ nhất của A: κ(A) = max_x (||Ax||/||x||) / min_x (||Ax||/||x||), và thật ra biến đổi chút cộng với định nghĩa của norm A là max_x ||Ax|| / ||x||, thì ta có κ(A) = ||A|| . ||A⁻¹||.
>
>
>
> Vậy thì ta thử giải thích vì sao sai số tương đối lại tỉ lệ thuận với condition number.
>
>
>
> Sai số nói đến ở đây, dĩ nhiên là sai số khi giải hệ, Ax = b (vì đang nói đến việc giải normal equation, có bản chất cũng chỉ là giải hệ tuyến tính với A là JᵀJ, b là Jᵀy).
>
>
>
> Thế thì, giả sử x là solution của hệ, ta có x thỏa Ax = b. Sai số phát sinh khi nào? → Là khi b bị vì lí do gì đó, thay đổi một khoảng Δb, trở thành b + Δb. Khi đó solution của hệ phải thay đổi, trở thành x + Δx. Và Δx là sai số tuyệt đối. Dễ thấy AΔx = Δb.
>
>
>
> Giả sử A invertible, ta có Δx = A⁻¹ Δb. ⇨ ||Δx|| = ||A⁻¹ Δb||, và cái này, là norm của vector kết qủa khi dùng A⁻¹ transform Δb, nên nó luôn nhỏ hơn việc lấy stretching factor lớn nhất đem stretch Δb: ||A⁻¹|| ||Δb|| ⇨ ||Δx|| = ||A⁻¹ Δb|| ≤ ||A⁻¹|| ||Δb||
>
>
>
> Tiếp, xét x thỏa Ax = b ⇨ ||b|| = ||Ax|| ≤ ||A|| ||x|| ⇨ 1/||x|| ≤ ||A||/||b||
>
>
>
> Nhân vế theo vế của ||Δx|| ≤ ||A⁻¹|| ||Δb|| và 1/||x|| ≤ ||A||/||b||, ta có:
>
>
>
> ||Δx|| / ||x|| ≤ ||A⁻¹|| ||Δb|| ||A|| / ||b|| = ||A⁻¹|| ||A|| (||Δb|| / ||b||)
>
>
>
> ⇔ relative error (=||Δx|| / ||x||) ≤ \[||A⁻¹|| ||A||\] × \[||Δb|| / ||b||\]
>
>
>
> Như vậy, **sai số tương đối ||Δx|| / ||x|| sẽ tỉ lệ thuận với ||A⁻¹|| ||A||** và **cả ||Δb|| / ||b||**, là biến động tương đối của b. Thì trong đó **||A⁻¹|| ||A|| chính là κ(A)**, nên giúp ta hiểu vì sao gs Nocedal nói "...Since the **relative error** in the computed solution of a problem is usually **proportional** to the **condition num-ber**.."
>
>
>
> ---
>
>
>
> Rồi, vì sao gs nói "the condition number of JᵀJ is the square of the condition number of J"?
>
>
>
> Để hiểu, ta sẽ quay lại định nghĩa của κ(A): tỉ lệ stretching factor lớn nhất / nhỏ nhất.
>
>
>
> Như đã nói stretching factor lớn nhất, chính là định nghĩa của norm A: ||A|| = max_x ||Ax|| / ||x||. Vậy thì ta sẽ thử mổ xẻ bài toán này: maximize_x ||Ax|| / ||x||. Đối mặt với bài toán tối ưu này, nhận thấy ||Ax|| / ||x|| là hàm không âm, và hàm quadratic thì đồng biến với input không âm, nên ta sẽ chuyển thành bài toán tương đương: maximize_x ||Ax||² / ||x||² = (Ax)ᵀ(Ax) / xᵀx = xᵀAᵀAx / xᵀx (cái này trong MIT 1806, sách thầy Strang mình biết gọi là Rayleint quotient).
>
>
>
> Tiếp, nhận ra AᵀA là Gram matrix, là matrix đối xứng, nên luôn tồn tại phép phân rã eigenvalue với bộ eigenvector vuông góc: (AᵀA) = Q Λ Qᵀ. ⇨ xᵀAᵀAx / xᵀx = xᵀQΛQᵀx / xᵀx. Bài toán trở thành maximize_x xᵀQΛQᵀx / xᵀx , đổi biến: Đặt y = Qᵀx ⇨ yᵀy = (xᵀQQᵀx) = xᵀx ta có bài toán maximize yᵀΛy / yᵀy
>
>
>
> Σi λmin(AᵀA) yi² ≤ yᵀΛy = Σi λi yi² ≤ Σi λmax(AᵀA) yi²
>
>
>
> ⇔ λmin(AᵀA) Σi yi² ≤ yᵀΛy = Σi λi yi² ≤ λmax(AᵀA) Σi yi²
>
>
>
> ⇔ λmin(AᵀA) ||y||² ≤ yᵀΛy = Σi λi yi² ≤ λmax(AᵀA) ||y||²
>
>
>
> ⇨ λmin(AᵀA) ≤ yᵀΛy / yᵀy = Σi λi yi² ≤ λmax(AᵀA)
>
>
>
> ⇨ yᵀΛy / yᵀy, cũng là ||Ax||² / ||x||² đạt max = λmax(AᵀA) và đạt min = λmin(AᵀA)
>
>
>
> ⇨ ||Ax|| / ||x|| đạt max = √ λmax(AᵀA) và đạt min = √λmin(AᵀA)
>
>
>
> Vậy κ(A) = √ λmax(AᵀA) / √λmin(AᵀA)
>
>
>
> Tiếp. Dùng quan hệ của eigenvalue của AᵀA và singular value của A:
>
>
>
> Ta biết, bất cứ matrix nào cũng có phép phân tách SVD: Có bản chất là: mapping một orthogonal basis của rowspace (đặt là các cột của matrix V) và orthogonal basis của columnspace (đặt là các cột của U): Avi = σiui, i = 1,2....⇨ AV = UΣ. Với việc V có các cột orthogonal: VVᵀ = I_r (r là rank) nhân hai vế cho Vᵀ, ta có A = U Σ Vᵀ.
>
>
>
> Xét AᵀA, áp cái SVD factorization của A vào: AᵀA = (U Σ Vᵀ)ᵀ (U Σ Vᵀ) = (V ΣT Uᵀ)(U Σ Vᵀ) = V ΣT UᵀU Σ Vᵀ = V ΣTΣ Vᵀ, và đây cũng chính là eigen-decomposition của AᵀA, giúp kết luận σ(A)² = λ(AᵀA) ⇨ σ(A) = √λ(AᵀA).
>
>
>
> Từ đó, κ(A) = √ λmax(AᵀA) / √λmin(AᵀA) = σmax(A) / σmin(A).
>
>
>
> Nếu áp dụng công thức này, thì κ(AᵀA) = √λmax(\[AᵀA\]ᵀ\[AᵀA\])/√λmin(\[AᵀA\]ᵀ\[AᵀA\])
>
>
>
> = √λmax(\[AᵀA AᵀA\])/√λmin(\[AᵀA AᵀA\])
>
>
>
> = √λmax(\[AᵀA\]²)/√λmin(\[AᵀA\]²)
>
>
>
> Ôn nhanh tính chất này giả sử u và λ là eigenvector/value của A: Au = λu ⇨ A²u = A λu = λ Au = λ² u ⇨ u cũng là eigenvector ứng với eigenvalue là λ², tức là eigenvalue của A² = \[eigenvalue tương ứng của A\]². Nếu A là matrix có eigenvalue không âm, ví dụ như matrix AᵀA, thì khi đó dễ thấy ta sẽ có thể nói, λmax(A²) = \[λmax(A)\]², và λmin(A²) = \[λmin(A)\]²
>
>
>
> Vậy λmax\[(AᵀA)²\] = \[λmax(AᵀA)\]² và λmin(\[AᵀA\]²) = \[λmin(AᵀA)\]²
>
>
>
> ⇨ √λmax(\[AᵀA\]²)/√λmin(\[AᵀA\]²) = λmax(AᵀA) / λmin(AᵀA)
>
>
>
> và cái này = \[√λmax(AᵀA) / √λmin(AᵀA)\]² = \[κ(A)\]²
>
>
>
> Vậy ta đã thấy κ(AᵀA) = \[κ(A)\]² ⇨ giúp hiểu vì sao gs nói "the condition number of JᵀJ is the square of the condition number of J"
>
>
>
> Vậy kết hợp hai ý: 
>
>
>
> i) sai số tương đối của hệ Ax = b sẽ tỉ lệ thuận với condition number của A, vậy sai số tương đối khi ta giải hệ normal equation JᵀJx = Jᵀy sẽ tỉ lệ thuận với condition number của JᵀJ.
>
>
>
> ii) mà condition number của JᵀJ lại là bình phương condition number của J, nên nếu J ill-condition, tức có condition number lớn → condition number của JᵀJ càng lớn bạo → sai số tương đối của việc giải hệ JᵀJx = Jᵀy, sẽ rất lớn. Đây chính là nhược điểm của cách làm thứ nhất này.
>
>
>
> ---
>
>
>
> Một ý cuối cùng, ông nói khi ill-condition, thì Cholesky có thể fail luôn do lỗi làm tròn số khiến đường chéo âm.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **99/100** · ✓ Move on
>
> Phân tích của bạn cực kỳ sâu sắc và chính xác, đặc biệt với các chứng minh toán học chi tiết về điều kiện tồn tại của Cholesky factorization và mối quan hệ của số điều kiện. Tiếp tục duy trì mức độ đào sâu kiến thức và khả năng kết nối các khái niệm toán học này.

**🔗 See also:** [Method comparison — trade-offs between Cholesky and QR](#node-na2d7pw)

<br>

<a id="node-4qw5hsw"></a>

#### QR factorization — derivation of optimal solution
<sub>Phân tích QR — suy dẫn nghiệm tối ưu</sub>

<p align="center"><kbd><img src="assets/cw2mpfqqjs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/j03hjavvtad.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp, ta sẽ nói về cách tiếp cận thứ hai của việc giải bài toán linear least square:
>
>
>
> Nhắc lại nhiệm vụ: minimize residual ||Jx - y||
>
>
>
> Thì QR factorization cho ta một cách làm: GỈA SỬ (BẰNG THUẬT TOÁN NÀO ĐÓ, TA CÓ THỂ FACᵀOR J THÀNH: J Π = \[Q1, Q2\] \[R; 0\], ta sẽ áp dụng cái này vào việc giải bài toán tối ưu:
>
>
>
> Objective là norm của vector Jx - y, thì vì Q là orthogonal matrix, nên Qᵀ cũng vậy, nên nó không thay đổi norm. Nên ta có thể chuyển thành bài toán equivalient với objective,:
>
>
>
> ⇔ minimize ||Qᵀ(Jx - y)||
>
>
>
> Dĩ nhiên, vì norm ko âm, nên again, ta có thể minimize squared norm:
>
>
>
> ⇔ minimize ||Qᵀ(Jx - y)||²
>
>
>
> Thay Qᵀ = \[Q1, Q2\]ᵀ = \[Q1ᵀ; Q2ᵀ\] và Jx = J Π ΠT x vào (vì Π là permutation matrix, nên Π ΠT = Π Πinv = I)
>
>
>
> Qᵀ(Jx - y) = \[Q1ᵀ; Q2ᵀ\](J Π ΠT x - y)
>
>
>
> = \[Q1ᵀ; Q2ᵀ\] J Π ΠT x - \[Q1ᵀ; Q2ᵀ\]y
>
>
>
> Thay J Π = \[Q1, Q2\] \[R; 0\]
>
>
>
> = \[Q1ᵀ; Q2ᵀ\] \[Q1, Q2\] \[R; 0\] ΠT x - \[Q1ᵀ; Q2ᵀ\]y
>
>
>
> = \[R; 0\] ΠT x - \[Q1ᵀ; Q2ᵀ\]y
>
>
>
> Vậy ||Qᵀ(Jx - y)||² = ||\[R; 0\] ΠT x - \[Q1ᵀ; Q2ᵀ\]y||² (đây là dấu bằng thứ 2)
>
>
>
> Tiếp, với argmented vector \[a;b\], ví dụ vector \[x1, x2, x3, x4\]ᵀ tách thành hai khúcp \[\[x1, x2\]; \[x3, x4\]\], thì norm của nó, tức ||\[x1, x2, x3, x4\]||² = x1² + x2² + x3² + x4² dĩ nhiên cũng là ||\[x1,x2\]||² + ||\[x3,x4\]||².
>
>
>
> Nên xét vector \[R; 0\] ΠT x - \[Q1ᵀ; Q2ᵀ\]y, nó cũng chính là hai vector này nối lại: \[RΠT x - Q1ᵀy\] và \[0 - Q2ᵀy\] 
>
>
>
> ⇨ ||\[R; 0\] ΠT x - \[Q1ᵀ; Q2ᵀ\]y||² 
>
>
>
> = ||\[RΠT x - Q1ᵀy\]||² + ||\[0 - Q2ᵀy\]||²
>
>
>
> = ||\[RΠT x - Q1ᵀy\]||² + ||\[Q2ᵀy\]||² → 10.18
>
>
>
> Và tới đây, vì biến tối ưu của bài toán này là x, term thứ hai chỉ là constant, nên bài toán tối ưu một lần nữa, equivalent với:
>
>
>
> minimize  ||\[RΠT x - Q1ᵀy\]||²
>
>
>
> Và nó là square norm của \[RΠT x - Q1ᵀy\] đó, nên nó nhỏ nhất khi nó bằng 0: RΠT x - Q1ᵀy = 0 ⇔ RΠT x = Q1ᵀy
>
>
>
> Vậy là bài toán trở thành giải hệ RΠT x = Q1ᵀy
>
>
>
> Bước 1: giải R z = Q1ᵀy, ra z, đây là hệ có matrix hệ số tam giác → chỉ là back-subsititution, tốn O(n²)
>
>
>
> Bước 2: Giải ΠT x = z, và hệ này matrix hệ số chỉ là permutation matrix, ⇨ x = Π z, chỉ là việc sắp xếp (hoán vị) lại các phần tử của z (ko tốn gì) (đây là ý mà gs Nocedal nói "perform triangular substitution to solve Rz = Q1ᵀy, then PERMUᵀE the component of z  to obtain x\*)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích cặn kẽ và chuẩn xác từng bước biến đổi đại số khối cũng như ý nghĩa hình học/thuật toán của phép phân rã QR có chọn cột (pivoting).
>
> **✓ Strengths**
> - Diễn giải chi tiết và rất trực quan lý do phân tách được norm thành hai thành phần độc lập thông qua phép ghép vector (block vector).
> - Hiểu rõ bản chất của ma trận hoán vị Pi (orthogonal, dễ nghịch đảo bằng chuyển vị) và cách khôi phục nghiệm x qua hai bước z = Pi^T x và x = Pi z.
> - Nắm chắc tính chất bất biến độ dài dưới phép biến đổi trực giao (orthogonal invariance).
>
> **💡 Deeper notes**
> - Để hệ Rz = Q_1^T y luôn giải được và có nghiệm duy nhất bằng phép thế ngược, ta ngầm giả định J có full column rank (hạng cột đầy đủ n), khi đó các phần tử trên đường chéo chính của R đều dương (khác 0).

**🔗 See also:** [QR factorization — derivation via Gram-Schmidt orthogonalization](./a1_matrix_factorizations_cholesky_lu_qr.md#node-1eq3gxk) · [Derivatives of f(x) — gradient and Hessian formulas (10.4)–(10.5)](./101_least_square_problem.md#node-rhbo48g) · [Derivatives of f(x) — residual vector and Jacobian matrix](./101_least_square_problem.md#node-woorrym) · [Rank-deficient SVD — derivation of minimum-norm solution](#node-0hoe8tb)

<br>

<a id="node-jhu33ml"></a>

##### SVD approach — motivation and geometric foundation
<sub>Phương pháp SVD — động lực và nền tảng hình học</sub>

<p align="center"><kbd><img src="assets/jcmlqdiq7y.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, các làm theo QR-based có ưu điểm là sai số tương đối chỉ tỉ lệ thuận với condition number của J chứ ko phải bình phương condition number, nên kết quả tính toán sẽ đáng tin cậy hơn so với phương pháp giải bằng cách giải normal equation.
>
>
>
> Tuy nhiên, có khi ta cần một cách làm mạnh mẽ hơn cũng như cho nhiều thông tin về độ nhạy cảm của nghiệm đối với sự thay đổi (pertubation) của data, thì phương pháp thứ 3, dựa trên SVD sẽ cho ta điều đó.
>
>
>
> Nhờ MIT 1806, mình hoàn toàn hiểu công thức 10.19 trong sách. Review nhanh: Trong bài về SVD, thầy Strang cho biết bản chất của bài toán chỉ là: Ta biết rằng, một vector khác không trong rowspace sẽ được map với một vector khác 0 trong column space bởi matrix A. Và một bộ basis của rowspace sẽ được map với một basis của column space. Và SVD bắt nguồn từ ý tưởng ta muốn tìm một bộ orthogonal basis của rowspace được map với một orthogonal basis của columnsspace.
>
>
>
> Vói vi, i=1,...r là orthogonal basis của rowspace, được map tương ứng với ui, i=1,...r là orthogonal basis của columnspace:
>
>
>
> Avi = σiui, i=1,2...r
>
>
>
> Đặt vi làm thành các cột của Vr, ui thành các cột của Ur, thì hệ các phương trình trên trở thành:
>
>
>
> AVr = UrΣr
>
>
>
> Σr là diagonal matrix (shape (m × r), có thể thể hiện ở dạng \[S; 0\] với S là diagonal matrix diag(σ1,...,σr), (r × r) và 0 là matrix zero shape (m-r × r)
>
>
>
> Rồi, tới đây, thử derive lại matrix chiếu lên C(A), đặt là P.
>
>
>
> chiếu b lên C(A) được p ⇨ p = linear combination của A's column: p = Ax, phần dư r = b - p sẽ vuông góc C(A) ⇨ ∈ left nullspace do hai subspace này orthogonal complement ⇨ Aᵀ(b - p) = 0 ⇔ Aᵀb = Aᵀp ⇔ Aᵀb = AᵀAx. Nếu A full column rank, thì AᵀA full rank ⇨ Aᵀb = AᵀAx ⇔ x = (AᵀA)⁻¹AᵀAb ⇨ p = Ax = A(AᵀA)⁻¹Aᵀb. Và như vậy matrix chiếu lên C(A) là P = A(AᵀA)⁻¹Aᵀ.
>
>
>
> Bây giờ, nếu thay A bằng Vr, cũng là một full column rank do đã nói các cột của V là basis của rowspace của A, ta sẽ có matrix chiếu lên C(V):
>
>
>
> Vr(VrTVr)⁻¹VrT = VrVrT (do các cột của Vr orthogonal (dĩ nhiên là cũng chuẩn hóa thành orthonormal) nên VrTVr = Ir)
>
>
>
> Như vậy VrVrT chính là matrix chiếu lên columnspace của V nhưng vì column của V là row của A nên đây cũng chính là matrix chiếu lên rowspace của A.
>
>
>
> Thế thì nếu chiếu một vector đã thuộc rowspace của A lên rowspace của A thì dĩ nhiên được chính nó: ⇨ VrVrT (A's row)ᵀ = (A's row)ᵀ
>
>
>
> (A's row là một row vector, nên phải transpose để có column vector)
>
>
>
> Gọi a1, a2,...am là các row của A, ta có VrVrT a1T = a1T, VVᵀ a2T = a2T,...
>
>
>
> gom lại dưới dạng matrix: VrVrT Aᵀ = Aᵀ
>
>
>
> Và tranpose hai vế ta có: (Aᵀ)ᵀ (VrVrT)ᵀ = (Aᵀ)ᵀ ⇔ A VrVrT = A.
>
>
>
> Vậy, điều này giải thích vì sao khi ta có AVr = UrΣr, nhân hai vế với VrT ta lại có A = Ur Σr VrT, là reduced SVD
>
>
>
> Và khi bổ sung thêm vào V một bộ orthogonal basis của rowspace, và vào U một bộ orthogonal basis của left nullspace, khi đó V, U sẽ là orthogonal matrix và Σ sẽ có là matrix m × m có dạng \[diag(σ1,..,σr), 0; 0, 0\]
>
>
>
> Vậy thì quay lại đây, ta sẽ hiểu rằng, dùng full SVD với J, ta có:
>
>
>
> J = U \[S; 0\] Vᵀ
>
>
>
> với U = \[U1, U2\] trong đó U1 là matrix các orthogonal basis của column space C(J), U2 là matrix các orthogonal basis của left nullspace N(Jᵀ)
>
>
>
> và V = \[V1, V2\], V1 là matrix các orthogonal basis của rowspace C(Jᵀ) và V2 là matrix các orthogonal basis của nullspace N(J)
>
>
>
> (viết Σ = \[S; 0\] là vì đáng lẽ ra phải là \[S, 0; 0, 0\] vì Σ có size m × m, S có size r × r. nhưng ở đây r = n, nên Σ = \[S; 0\])
>
>
>
> Một ý nữa đó là, JᵀJ = \[U \[S; 0\] Vᵀ\]ᵀ U \[S; 0\] Vᵀ
>
>
>
> = V \[S; 0\]ᵀ Uᵀ U \[S; 0\] Vᵀ
>
>
>
> = V \[S; 0\]ᵀ \[S; 0\] Vᵀ
>
>
>
> = V S² Vᵀ
>
>
>
> Và như đã biết cái vụ này từ MIT 1806, đó là, kết quả này cho thấy với JᵀJ, thì SVD cũng là eigendecomposition, nên eigenvector của JᵀJ chính là các cột của V, và eigenvalue của JᵀJ chính là các σi² (bình phương singular value của J)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bạn đã thể hiện sự hiểu biết rất sâu sắc và chính xác về Phân tích Giá trị Kỳ dị (SVD), mở rộng rõ ràng các khái niệm trong văn bản gốc. Việc liên hệ với kiến thức từ MIT 1806 giúp làm rõ bản chất công thức (10.19) một cách xuất sắc.

<br>

<a id="node-xupdku2"></a>

###### SVD approach — derivation of least-squares solution
<sub>Phương pháp SVD — suy dẫn nghiệm bình phương tối thiểu</sub>

<p align="center"><kbd><img src="assets/rtoctgp53v.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi thế thì dựa vào cái này, ta sẽ xây dựng phương pháp giải thứ 3 cho bài toán linear least square. Có lẽ nên ôn lại nhanh về bối cảnh:
>
>
>
> Xuất phát từ việc ta muốn giải bài toán minimize hàm error với error = Σi ri(x)². Gọi r(x) là hàm nhận vào x trả ra vector chứa các residual (hay còn gọi là error) ri(x), mà cụ thể cho dễ hiểu thì ví dụ ri(x) = Φ(x, ti) - yi với ti có thể là một vector hoặc scalar input, x là tham số cần điều chỉnh, yi là observed value (target variable). Khi đó, objective có thể thể hiện = ||r(x)||².
>
>
>
> Tiếp, khi hàm Φ(x,t) là hàm tuyến tính theo x, thì r(x) khi đó có thể thể hiện bởi Jx - y, dẫn đến bài toán có objective là ||Jx - y||²
>
>
>
> Nhớ lại cái phương pháp dựa trên QR factor ta đã nói rằng vì Q là orthogonal matrix nên nó ko làm thay đổi norm, nên có thể chuyển bài toán về tương đương minimize ||Q(Jx - y)||². Thì ở đây cũng vậy, ta dùng Uᵀ, cũng là orthogonal matrix (do U là orthogonal matrix: Chứng minh rất nhanh: U orthogonal ⇨ Uᵀ = U⁻¹ ⇨ (Uᵀ)ᵀ(Uᵀ) = UUᵀ = UU⁻¹ = I ⇨ Uᵀ cũng là orthogonal matrix)
>
>
>
> Nên ta sẽ có objective của bài toán tương đương là
>
>
>
> ||Uᵀ(Jx - y)||² = ||UᵀJx - Uᵀy||²
>
>
>
> Thay J = U \[S; 0\] Vᵀ
>
>
>
> ..= ||Uᵀ U \[S; 0\] Vᵀ x - Uᵀy||²
>
>
>
> = || \[S; 0\] Vᵀ x - Uᵀy||²
>
>
>
> U = \[U1, U2\] ⇨ Uᵀ = \[U1T; U2T\]
>
>
>
> ...= || \[S; 0\] Vᵀ x - \[U1T; U2T\]y||² 
>
>
>
> Dùng tính chất  ||\[a;b\]||² = ||a||² + ||b||² (\[a,b\] là vector tạo bởi việc ghép vector a và b chồng lên nhau)
>
>
>
> .. = ||S(Vᵀx) - U1Ty||² + ||\[0\]Vᵀx - \[U2T\]y||² 
>
>
>
> = ||S(Vᵀx) - U1Ty||² + ||\[U2T\]y||²  → 10.20
>
>
>
> Đến đây, tiếp tục chuyển thành bài toán tương đương với objective khác bằng cách bỏ đi hằng số: minimize ||S(Vᵀx) - U1Ty||², và cái này là hàm không âm, nên minimize khi nó bằng 0: S(Vᵀx) - U1Ty = 0
>
>
>
> ⇔ S(Vᵀx) = U1Ty
>
>
>
> ⇔ x = \[S(Vᵀ)\]⁻¹ U1Ty
>
>
>
> ⇔ x = (Vᵀ⁻¹ S⁻¹) U1Ty
>
>
>
> Vì V cũng là orthogonal matrix ⇨ Vᵀ = V⁻¹
>
>
>
> ⇔ x = V S⁻¹ U1Ty → chính là solution x\*
>
>
>
> Xem thử vì sao lại thể hiện ở dạng 10.21:
>
>
>
> Đầu tiên xem thử S⁻¹ U1Ty là gì:
>
>
>
> U1 là matrix có các cột là các singular vector ứng với singular value ko âm: u1,...un → U1Ty là vector có các phần tử là u1Ty, u2Ty,...
>
>
>
> S là diag(σ1, σ2,...σn) ⇨ S⁻¹ là diag(1/σ1, 1/σ2,...1/σn)
>
>
>
> ⇨ S⁻¹ U1Ty sẽ là vector có các phần tử là u1Ty/σ1, u2Ty/σ2,...unTy/σn.
>
>
>
> Và với góc nhìn nhân matrix với vector là linear combination các cột của matrix bởi hệ số là các phần tử của vector. nên matrix V nhân vector (S⁻¹ U1Ty) sẽ là linear combination của các cột của V, tức v1,...vn với các hệ số là các phần tử của S⁻¹ U1Ty, tức u1Ty/σ1, u2Ty/σ2,...unTy/σn.
>
>
>
> ⇨ V S⁻¹ U1Ty = ∑i=1:n (uiTy/σi) vi → 10.21

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Phần giải thích rất rõ ràng, chính xác và có chiều sâu, đặc biệt là cách bạn đã phân tích từng bước để chuyển đổi bài toán và đi đến công thức cuối cùng. Việc giải thích chi tiết các tính chất của ma trận trực giao và cách mở rộng công thức tổng là một điểm mạnh lớn, giúp người đọc dễ dàng hiểu được các phương trình trong hình ảnh.

**🔗 See also:** [Rank-deficient SVD — derivation of minimum-norm solution](#node-0hoe8tb)

<br>

<a id="node-2tsnkwj"></a>

###### SVD approach — sensitivity analysis via singular values
<sub>Phương pháp SVD — phân tích độ nhạy qua các giá trị suy biến</sub>

<p align="center"><kbd><img src="assets/5vt58wog9as.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì kết quả này cho ta nhận định như thế này: nếu một σi nào đó nhỏ, ví dụ i=2, thì 1/σ2 sẽ lớn. Vậy thì có nghĩa là, chỉ cần y thay đổi chút xíu, thì cũng làm u2Ty/σ2 thay đổi lớn → kéo theo solution x thay đổi lớn.
>
>
>
> Bên cạnh đó, nếu y không thay đổi nhưng matrix J thay đổi (thay đổi nhỏ, perturb thôi) thì cũng làm u2 thay đổi → cũng lại khiến kéo theo u2Ty/σ2 thay đổi lớn → x thay đổi lớn.
>
>
>
> Do đó mới nói một singular value σi nào đó của J mà nhỏ thì sẽ khiến solution rất nhạy cảm với biến động nhỏ (perturbation) của y (dữ liệu) hoặc J.
>
>
>
> Và gs cho biết thông tin này rất hữu ích khi ta có J nearly rank - deficit, tức là khi nó có σn/σ1 << 1. Ý này là sao?
>
>
>
> Ôn nhanh:
>
>
>
> ||Ax||² = (Ax)ᵀ(Ax) = xᵀAᵀAx
>
>
>
> Với AᵀA luôn đối xứng ⇨ luôn tồn tại đủ một bộ eigenvector độc lập, trong đó có thể chọn một bộ orthogonal để phân ra AᵀA thành Q Λ Qᵀ, với Λ là diagonal matrix chứa các eigenvalue của AᵀA.
>
>
>
> = xᵀ(Q Λ Qᵀ)x = (Qᵀx)ᵀ Λ (Qᵀx)
>
>
>
> = yᵀ Λ y (đặt y = Qᵀx, vì Q orthogonal ||y|| = ||x||)
>
>
>
> = Σi λi yi²
>
>
>
> Σi λmin yi² ≤ Σi λi yi² ≤ Σi λmax yi²
>
>
>
> ⇔ λmin Σi yi² ≤ Σi λi yi² ≤ λmax Σi yi²
>
>
>
> ⇔ λmin ≤ \[Σi λi yi²\] / Σi yi²≤ λmax
>
>
>
> ⇔ λmin ≤ ||Ax||² / ||y||²≤ λmax (thay lại Σi λi yi² = ||Ax||
>
>
>
> ⇔ λmin ≤ ||Ax||² / ||x||²≤ λmax (||y|| = ||x||)
>
>
>
> ⇔ √λmin ≤ ||Ax|| / ||x|| ≤ √λmax
>
>
>
> viết rõ hơn để nhấn mạnh λ đây là eigenvalue của AᵀA
>
>
>
> √λmin(AᵀA) ≤ ||Ax|| / ||x|| ≤ √λmax(AᵀA)
>
>
>
> Và cái này cũng chính là: ||A|| = max_x ||Ax|| / ||x|| = √λmax(AᵀA)
>
>
>
> Và ta cũng đã biết eigenvalue của AᵀA cũng chính là bình phương singular value của A
>
>
>
> nên √λmin(AᵀA) ≤ ||Ax|| / ||x|| ≤ √λmax cũng
>
>
>
> ⇔ σmin(A) ≤ ||Ax|| / ||x|| ≤ σmax(A)
>
>
>
> Thế thì, từ đây sẽ giúp ta hiểu điều trong sách nói:
>
>
>
> Khi σmin(A) / σmax(A) << 1 (khi thể hiện singular value của A là σ1,...σn thì người ta thường hàm ý sắp xếp theo giá trị nhỏ dần)
>
>
>
> điều này có nghĩa là, tỉ lệ của scale factor nhỏ nhất của A (tức σmin(A), hay cũng là min_x ||Ax|| / ||x||) so với scale factor lớn nhất của A (tức σmax(A), hay cũng là max_x ||Ax|| / ||x||) rất chênh lệch. Để rồi giả sử ta xét một matrix A cụ thể có σmax = 1, thì σmin sẽ rất nhỏ (≈ 0). Khi đó, nếu lấy u là argmin ||Ax||/||x|| thì ||Au|| = σmin ||u|| sẽ gần như là = 0, đồng nghĩa vector u gần như thuộc nullspace của A → Và như vậy A tồn tại nullspace vector → đây chính là rank-deficient

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài viết giải thích xuất sắc và chính xác về độ nhạy của công thức, đặc biệt là khi các giá trị σi nhỏ. Phần trình bày chi tiết và diễn giải rõ ràng về khái niệm "gần như thiếu hạng" dựa trên các giá trị kỳ dị đã nâng cao đáng kể sự hiểu biết về vấn đề.

<br>

<a id="node-na2d7pw"></a>

###### Method comparison — trade-offs between Cholesky and QR
<sub>So sánh phương pháp — đánh giá ưu nhược điểm giữa Cholesky và QR</sub>

<p align="center"><kbd><img src="assets/kxltmkd0njf.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy ở đây, ta sẽ đánh giá lại ưu nhược điểm của cả bai phương pháp như sau:
>
>
>
> Cách làm thứ nhất, giải normal equation JᵀJx = Jᵀy gồm 3 bước: tính JᵀJ, phân tách Cholesky thành L(Lᵀ), và giải hai hệ matrix tam giác Lu = Jᵀy, và Lᵀx = u.
>
>
>
> Cách này có ưu điểm nếu m >> n ⇨ J là matrix cao ốm, thì rõ ràng lưu trữ JᵀJ (shape n × n) sẽ ít tốn hơn J (shape m × n). Và thậm chí nếu J spares thì chi phí còn rẻ hơn.
>
>
>
> Nhưng nhược điểm là nếu J ill-condition hoặc rank-deficient.
>
>
>
> Nếu ill-condition tức κ(J) lớn ⇨ Cholesky factor có thể fail luôn khi singular value bằng 0 (nhớ ko, bình phương singular value của J chính là eigenvalue của JᵀJ, nếu singular value của J = 0 (ví dụ như xét J ill condition, tức có σmax / σmin << 1 và gỉa sử σmax = 1 thì **σmin ≈ 0** → λ(JᵀJ) tương ứng sẽ ≈ 0 → JᵀJ sẽ không positive definite khiến không thể phân rã Cholesky mà cụ thể là thuật toán phân rã Cholesky sẽ có bước chia cho 0 → tạch.
>
>
>
> Nếu rank-definite thì cũng vậy, trường hợp này là có nullspace vector của J → stretching factor nhỏ nhất = 0 → singular value **σmin(J) = 0** → cũng là λmin(JᵀJ) = 0 → y như trên.
>
>
>
> Do đó trong hai case này, ta phải thực hiện việc chỉnh sửa.
>
>
>
> ---
>
>
>
> Tíếp, với cái cách thứ 2 dựa trên QR factor
>
>
>
> i) Factor J thành: J Π = \[Q1, Q2\] \[R; 0\]
>
>
>
> bài toán trở thành giải hệ RΠΠT x = Q1ᵀy\
> \
> ii) giải R z = Q1ᵀy, ra z, đây là hệ có matrix hệ số tam giác →→ chỉ là back-subsititution, tốn O(n²)\
> \
> iii) Giải ΠΠT x = z, và hệ này matrix hệ số chỉ là permutation matrix, ⇨ x = ΠΠ z, chỉ là việc sắp xếp (hoán vị) lại các phần tử của z (ko tốn gì) (đây là ý mà gs Nocedal nói "perform triangular substitution to solve Rz = Q1ᵀy, then PERMUᵀE the component of z to obtain x\*)
>
>
>
> Thì ưu điểm là nó có sai số tương đối chỉ tỉ lệ thuận vào condition number của J, không phải của JᵀJ nên sai số tương đối của nó nhỏ hơn của cách một → độ chính xác của solution đáng tin cậy hơn

**🔗 See also:** [Normal equations — solution via Cholesky factorization](#node-ceyn10w)

<br>

<a id="node-0hoe8tb"></a>

###### Rank-deficient SVD — derivation of minimum-norm solution
<sub>SVD khi khuyết hạng — suy dẫn nghiệm có chuẩn nhỏ nhất</sub>

<p align="center"><kbd><img src="assets/f5anpbc48kg.png" width="80%"></kbd></p>

> [!NOTE]
> x\* = V S⁻¹ U1Ty = ∑i=1:n (uiTy/σi) vi
>
>
>
> khi J rank-deficient thì tức tồn tại ít nhất stretching factor σi = 0 (để khi đó tồn tại non-zero nullspace vector, hay rank < n)
>
>
>
> Tất nhiên lục này x\* không thể bằng ∑i=1:n (uiTy/σi) vi. Vậy ta sẽ bắt đầu tìm x\* lại từ bài toán minimize ||S(Vᵀx) - U1Ty||² (mà nếu J full column rank thì x\* có công thức trên)
>
>
>
> Xem xét ||S(Vᵀx) - U1Ty||²
>
>
>
> Với S, diagonal matrix các singular value của J, thì lúc này đường chéo sẽ tồn tại phần tử = 0
>
>
>
> Vᵀx = là vector có các phần tử là v1Tx, v2Tx,...vnTx. Nhân với S là diagonal matrix, ta sẽ có vector S(Vᵀx) có các phần tử là σ1v1Tx, σ2v2Tx,...
>
>
>
> Còn U1Ty là vector có các phần tử là u1Ty, u2Ty,...,unTy
>
>
>
> ⇨ S(Vᵀx) - U1Ty là vector có các phần tử là σ1v1Tx - u1Ty, σ2v2Tx - u2Ty, ...
>
>
>
> ⇨ ||S(Vᵀx) - U1Ty||² = ∑i (σiviᵀx - uiTy)²
>
>
>
> Tách ra thành hai group ứng với σi khác 0 và σi = 0
>
>
>
> ..= ∑i,σi≠0 (σiviᵀx - uiTy)² + ∑i,σi=0 (σiviᵀx - uiTy)² 
>
>
>
> = ∑i,σi≠0 (σiviᵀx - uiTy)² + ∑i,σi=0 (- uiTy)²
>
>
>
> = ∑i,σi≠0 (σiviᵀx - uiTy)² + ∑i,σi=0 (uiTy)²
>
>
>
> Rồi, tới đây, để minimize cái này, ta sẽ minimize term 1: và term 1 là tổng các bình phương, nên nó nhỏ nhất khi σiviᵀx - uiTy = 0 ∀i với σi ≠ 0
>
>
>
> ⇔ σiviᵀx = uiTy
>
>
>
> ⇔ viᵀx = uiTy/σi ∀i với σi ≠ 0
>
>
>
> Tới đây, vì x ∈ R^n, và V là orthogonal matrix chứa với các cột là orthogonal basis của R^n, nên x = linear combination của vi: x = Σi civi
>
>
>
> Và vì đây là orthogonal basis, nên tọa độ ci cũng chính là xᵀvi = viᵀx
>
>
>
> Với các i sao cho σi ≠ 0 ci = viᵀx = uiTy/σi, còn các i với σi = 0 thì ta ko có ràng buộc gỉ cả.
>
>
>
> Do đó solution x = Σi, σi≠0 (uiTy/σi)vi + Σi,σi=0 civi ta có thể thay ci bằng τi cho giống trong sách.
>
>
>
> Như vậy có nghĩa là, ta có vô số solution, vì có thể chọn tùy ý các τi.
>
>
>
> Và trong vô số solution này, ta có thể dùng cái có norm nhỏ nhất, dễ hiểu bằng cách chọn τi = 0.
>
>
>
> ---
>
>
>
> Thế thì đó là với rank deficient, khi có vài σi = 0 luôn. Nhưng nếu chỉ ill-condition, tức các σ nhỏ nhất của nó nhỏ hơn nhiều σmax. Thì đại khái là solution quay lại là công thức này ∑i=1:n (uiTy/σi) vi
>
>
>
> Lúc này rất dễ hiểu rằng, các hạng tử (uiTy/σi) vi ứng với σi rất nhỏ, sẽ rất sensitive với perturbation của y hay của J (ảnh hưởng tới U), kéo theo sự  sensitive của solution x\*. Thành ra người ta nói, nếu ta chấp nhận dùng nghiệm xấp xỉ (bằng cách bỏ đi các (uiTy/σi) ứng với σi nhỏ) thì ta sẽ có solution ít sensitive so với solution chính xác nhưng rất nhạy cảm như vừa nói.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Điểm mạnh: Bài viết rất chính xác và có chiều sâu, đặc biệt là phần dẫn giải chi tiết công thức x* cho trường hợp J thiếu hạng, giúp người đọc hiểu rõ bản chất. Điểm yếu: Bài viết rất tốt và không có điểm yếu rõ ràng nào cần cải thiện.

**🔗 See also:** [QR factorization — derivation of optimal solution](#node-4qw5hsw) · [SVD approach — derivation of least-squares solution](#node-xupdku2)

<br>

<a id="node-x7aktmm"></a>

###### Iterative methods — conjugate gradient framework for large systems
<sub>Phương pháp lặp — áp dụng conjugate gradient cho hệ quy mô lớn</sub>

<p align="center"><kbd><img src="assets/e8p6vhwoq8n.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì đại ý là gs nói rằng khi bài toán trở nên lớn thì sẽ hiệu quả hơn khi ta dùng các iterative technique, ví dụ conjugate gradient đã học trong phần trước.
>
>
>
>  Thử recall lại chút xíu về conjugate gradient:
>
>
>
> Điều đầu tiên còn nhớ, đó là, CG là một thuật toán chuyên trị việc giải hệ Ax = b. Và bản chất của nghiệm x\* của Ax = b chỉ là: Nó thỏa Ax\* - b = 0. Và khi nhìn nhận cái Ax - b như gradient của hàm số quadratic g(x) = (1/2)xᵀAx -bᵀx, thì việc tìm x\* thỏa Ax - b = 0 chính là tìm x khiến gradient ∇g(x) vanish, tức first order necessary condition. Thành ra, việc giải hệ Ax = b có thể được nhìn nhận như giải bài toán tối ưu: minimize g(x).
>
>
>
> Thế thì, đại ý của conjugate gradient là, bắt đầu từ một điểm x0, ta sẽ xuất hành theo hướng steepest descent, để đến được điểm tiếp theo (cụ thể thế nào thì đơn giản là vì đây chỉ là bài toán minimize hàm bậc hai đơn biến, nên có công thức closed-form). Sau đó, ta sẽ đi theo một con đường mà hướng đi ở bước đi hiện tại sẽ là conjugate vector với cái hướng trước đó (về hướng, còn step-size thì vẫn là dùng công thức close-form). Lí thuyết có thể chứng minh rằng, bằng cách này, ta sẽ tới được điểm optimal nhiều nhất là trong n bước.
>
>
>
> Và thông qua một số kĩ thuật, ta thậm chí có thể rút ngắn số bước (để về đích) hơn nữa.
>
>
>
> Nói chung ý tưởng thuật toán chỉ có vậy thôi. Các bước trong thuật toán 5.2 chỉ là phản ánh ý tưởng này.
>
>
>
> Và ở đây, thì JᵀJ đóng vai A, nếu xem lại thuật toán 5.2 ta sẽ thấy trong đó ta cần tính Apk, là nhân một matrix với vector. Vậy thì ở đây đại ý gs nói là, ta chỉ việc tính lần lượt Jpk và Jᵀ(Jpk) cũng như có thể có một số cách làm khác.
>
>
>
> Tóm lại. Về cơ bản, việc giải normal equation với bài toán lớn thì dùng conjugate gradient sẽ nhanh hơn, nhưng với bài toán nhỏ, thì dùng 3 phương pháp nói trên sẽ nhanh hơn.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **88/100** · ✓ Move on
>
> Bạn đã nắm vững các ý chính về việc sử dụng phương pháp gradient liên hợp (CG) cho các bài toán lớn và đặc biệt là cách triển khai tối ưu khi không cần hình thành ma trận JTJ trực tiếp. Phần giải thích sâu về nền tảng của CG cũng rất ấn tượng. Tuy nhiên, phần kết luận về "3 phương pháp nói trên" cho bài toán nhỏ không được đề cập trong đoạn văn bản gốc.

**🔗 See also:** [Theorem 5.3 — practical implementation algorithm of conjugate gradient](./51_linear_conjugate_gradient.md#node-jdgssae) · [Theorem 10.1 — algorithm: line search Gauss-Newton method](./103_algorithms_for_nonlinear_least_squares_problem.md#node-yq2hekh)

<br>

