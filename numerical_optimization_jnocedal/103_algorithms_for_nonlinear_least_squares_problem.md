# 10.3 Algorithms for nonlinear least-squares problem

📊 **Progress:** `14` Notes | `23` Screenshots | `10` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**18 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **The Gauss-Newton method** · Phương pháp Gauss-Newton |
| 1 | [Gauss-Newton — motivation: linear versus nonlinear least-squares](#node-76os6gb)<br><sub>Gauss-Newton — động lực: bình phương tối thiểu tuyến tính và phi tuyến</sub> |
| 2 | [Gauss-Newton — derivation: hessian approximation](#node-2yk17h9)<br><sub>Gauss-Newton — dẫn xuất: xấp xỉ ma trận Hessian</sub> |
| 3 | [Gauss-Newton — property: descent direction](#node-ztr7qli)<br><sub>Gauss-Newton — tính chất: hướng giảm</sub> |
| 4 | [Gauss-Newton — definition: step as a linear least-squares problem](#node-fwg1upb)<br><sub>Gauss-Newton — định nghĩa: bước lặp dưới dạng bài toán bình phương tối thiểu tuyến tính</sub> |
| 5 | [Gauss-Newton — method: efficient accumulation for m n](#node-xco4cxp)<br><sub>Gauss-Newton — cách tính: cộng dồn hiệu quả khi m n</sub> |
| 6 | [Gauss-Newton — motivation: minimizing the linearized residual model](#node-z30uszf)<br><sub>Gauss-Newton — động lực: cực tiểu hóa mô hình phần dư tuyến tính hóa</sub> |
| | **Theorem 10.1 — Convergence of the Gauss-Newton method** · Định lý 10.1 — Sự hội tụ của phương pháp Gauss-Newton |
| 7 | [Theorem 10.1 — context: convergence behavior of Gauss-Newton](#node-2f8rzim)<br><sub>Định lý 10.1 — bối cảnh: đặc tính hội tụ của Gauss-Newton</sub> |
| 8 | [Theorem 10.1 — statement: rate of convergence](#node-p7l4kri)<br><sub>Định lý 10.1 — phát biểu: tốc độ hội tụ</sub> |
| 9 | [Theorem 10.1 — algorithm: line search Gauss-Newton method](#node-yq2hekh)<br><sub>Định lý 10.1 — thuật toán: phương pháp Gauss-Newton tìm kiếm theo đường</sub> |
| | **Lemma 10.2 — Levenberg-Marquardt subproblem** · Bổ đề 10.2 — Bài toán con Levenberg-Marquardt |
| 10 | [Lemma 10.2 — motivation: handling rank-deficient Jacobians](#node-fj4b7z2)<br><sub>Bổ đề 10.2 — động lực: xử lý ma trận Jacobi thiếu hạng</sub> |
| 11 | [Lemma 10.2 — statement: trust-region subproblem optimality conditions](#node-za3zjv6)<br><sub>Bổ đề 10.2 — phát biểu: điều kiện tối ưu bài toán con vùng tin cậy</sub> |
| 12 | [Lemma 10.2 — proof: application of Theorem 4.1](#node-1z7vmo9)<br><sub>Bổ đề 10.2 — chứng minh: áp dụng Định lý 4.1</sub> |
| | **Implementation of the Levenberg-Marquardt method** · Triển khai phương pháp Levenberg-Marquardt |
| 13 | [LM implementation — method: root-finding Newton for parameter λ](#node-gb1ww4r)<br><sub>Triển khai LM — phương pháp: tìm nghiệm Newton cho tham số λ</sub> |
| 14 | [LM implementation — computation: QR factorization approach](#node-yf11h74)<br><sub>Triển khai LM — tính toán: tiếp cận bằng phân tích QR</sub> |
| 15 | [LM implementation — extension: ellipsoidal trust region and scaling](#node-pbz00ng)<br><sub>Triển khai LM — mở rộng: vùng tin cậy ellipsoid và định cỡ</sub> |
| | **Large-scale nonlinear least-squares** · Bài toán bình phương tối thiểu phi tuyến quy mô lớn |
| 16 | [Large-scale problems — algorithm: CG-Steihaug with Gauss-Newton approximation](#node-9nrimbz)<br><sub>Bài toán quy mô lớn — thuật toán: CG-Steihaug với xấp xỉ Gauss-Newton</sub> |
| | **Convergence of the Levenberg-Marquardt method** · Sự hội tụ của phương pháp Levenberg-Marquardt |
| 17 | [LM convergence — overview: global and local convergence properties](#node-mqcb3ri)<br><sub>Sự hội tụ LM — tổng quan: tính chất hội tụ toàn cục và cục bộ</sub> |
| | **Methods for large-residual problems** · Phương pháp cho bài toán phần dư lớn |
| 18 | [Large-residual problems — introduction: motivation and alternative methods](#node-ggaazzm)<br><sub>Bài toán phần dư lớn — mở đầu: động lực và các phương pháp thay thế</sub> |

---

<a id="node-i8zrnvn"></a>

<br>

<a id="node-76os6gb"></a>

## Gauss-Newton — motivation: linear versus nonlinear least-squares
<sub>Gauss-Newton — động lực: bình phương tối thiểu tuyến tính và phi tuyến</sub>

<p align="center"><kbd><img src="assets/pzzx6l3uiv9.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên vẫn là nói về việc giải bài toán least-square: minimize f(x) = Σi ri(x)² (10.1)
>
>
>
> Còn nhớ trong 10.2, khi nói rằng hàm Φ(x, ti) là hàm tuyến tính theo x, dẫn đến ri(x) = Φ(x, ti) - yi cũng là linear (đúng hơn là affine) function theo x, thì khi đó hàm vector x → vector r(x) = \[r1(x), r2(x),..\] có thể được thể hiện bởi: r(x) = Jx - y, để rồi Σi ri(x)² có thể được thể hiện bởi ||Jx - y||². Lúc này bài toán được gọi là linear least-square.
>
>
>
> Thế thì mình cần hiểu, **không phải là vì hàm objective là hàm tuyến tính theo x**. Không hề, vì **ngay cả khi r(x) là linear thì objective vốn là r(x)ᵀr(x), vẫn là hàm non-linear theo x**. Ta chỉ gọi là **linear least square bởi vì r(x) là linear function của x mà thôi**, và khi không có điều này, thì dĩ nhiên bài toán là non-linear least square.
>
>
>
> Rồi, thế thì, ở phần trước (10.2) với việc hàm r(x) tuyến tính, dẫn đến bài toán được đơn giản hóa, khiến việc giải ra nghiệm chỉ là giải normal equation, nói cách khác, ta có closed form solution từ ta có thể giải theo cách direct (dùng Cholesky factorization, QR factor based method, hoặc SVD based method) method - mà cơ bản chỉ là dùng đại số tuyến tính để giải, (trừ bài toán lớn thì dùng Conjugate gradient - mới là thuật toán tối ưu)
>
>
>
> Qua phần này, ta phải quay lại thực tế, là bài toán không đơn giản như 10.2, tuy nhiên, ở phần mở màn của chapter này, gs Nocedal đã nói rằng, bài toán least square mang vài đặc điểm thuận lợi hơn các bài toán khác, mà ta có thể khai thác. Cụ thể, là **gradient và Hessian cuả nó trong nhiều trường hợp là dễ tính** (ít tốn kém), thì đây chính là lúc ta nói về chuyện này. (có nghĩa cần hiểu bức tranh là, ở 10.2, ta chưa cần khai thác đặc điểm này, đơn giản là vì với bài toán linear least square, mọi chuyện được đơn giản hóa hơn nhiều, để rồi bây giờ mới nói về việc khai thác đặc điểm "**free Hessian**" của bài toán least-square.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện tư duy kết nối mạch lạc và hiểu rất sâu sắc bản chất khác nhau giữa linear và nonlinear least-squares, đồng thời nắm bắt chính xác ý đồ khai thác cấu trúc gradient/Hessian của thuật toán Gauss–Newton.
>
> **✓ Strengths**
> - Nhận định rất chuẩn xác rằng 'linear least-squares' bắt nguồn từ việc các hàm thặng dư r_i(x) là tuyến tính (affine) theo x, chứ không phải do hàm mục tiêu f(x) là tuyến tính (thực chất f(x) là hàm bậc hai/quadratic).
> - Tóm lược chính xác các phương pháp giải đại số tuyến tính của bài toán linear least-squares từ mục 10.2 để tạo bàn đạp bước sang nonlinear least-squares.
> - Nắm bắt đúng trọng tâm của phần 10.3: khai thác cấu trúc đặc biệt của gradient và Hessian để xấp xỉ độ cong bậc hai (Hessian) chỉ bằng đạo hàm bậc một (Jacobian).
>
> **💡 Deeper notes**
> - Theo quy ước chuẩn trong giáo trình Nocedal & Wright, hàm mục tiêu thường có thêm hệ số 1/2: f(x) = 1/2 * Σ r_i(x)^2 để triệt tiêu số 2 khi lấy gradient.
> - Thuật ngữ 'free Hessian' là một cách hiểu trực quan rất hay cho Gauss–Newton: ta xấp xỉ Hessian xấp xỉ bằng J(x)^T J(x), tức là có được thông tin độ cong bậc hai mà hoàn toàn không cần tính các ma trận đạo hàm bậc hai ∇^2 r_i(x).

**🔗 See also:** [Problem formulation — definition and objective function](./101_least_square_problem.md#node-ot9v1dc) · [Derivatives of f(x) — structure and cost of the Hessian](./101_least_square_problem.md#node-4tij0lf)

<br>

<a id="node-2yk17h9"></a>

### Gauss-Newton — derivation: hessian approximation
<sub>Gauss-Newton — dẫn xuất: xấp xỉ ma trận Hessian</sub>

<p align="center"><kbd><img src="assets/70f36icox8w.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì trước tiên nên nhắc lại công thức của gradient và Hessian của objective mà trong 10.1 mình đã tự derive:
>
>
>
> ∇f(x) = J(x)ᵀr(x) (10.4)
>
>
>
> ∇²f(x) = J(x)ᵀJ(x) + Σi {∇²ri(x) ri(x)} (10.5)
>
>
>
> Thế thì đại khái lập luận là như sau: Như đã nói nhiều lần trong các chapter trước, cũng như trong Convex Optimization S.Boyd, ta đã thấy rằng, với các cách tiếp cận iterative để giải bài toán tối ưu, thì cơ bản đều có cùng một bản chất: Ta bắt đầu từ điểm nào đó, và tìm cách di chuyển dần đến minimizer của hàm mục tiêu. Và việc đánh giá một thuật toán tối ưu hiệu quả nhiều hay ít chỉ xoay quanh một vấn đề: Chi phí. Chi phí ở đây, có thể hiểu bao gồm tính khả thi đạt được sự hội tụ về minimizer cũng như chi phí tính toán và thời gian để đạt được. Thuật toán hiệu qủa sẽ thể hiện ở chỗ hội tụ nhanh cũng như chi phí tính toán các bước thấp.
>
> \
> Và Newton method được chứng minh là có tốc độ hội tụ nhanh, như đã học bên Conv Opt, khi bước vào Newton phase (đủ gần minimizer) thì tốc độ hội tụ sẽ là quadratic (gọi là quadratic convergence)
>
>
>
> Vấn đề là, để có Newton direction, ta sẽ phải có Hessian. Ôn lại nhanh Newton direction:
>
>
>
> Ý tưởng rất đơn giản: tại điểm đang đứng, ví dụ gọi là x0, ta sẽ coi như hàm số là hàm bậc hai: f(x) ≈ f(x0) + ∇f(x0)ᵀ(x - x0) + (1/2)(x-x0)ᵀ ∇²f(x0)(x-x0). Đặt đây là hàm g(p) = f(x0) + ∇f(x0)ᵀp + (1/2)pᵀ∇²f(x0)p (p = x - x0). Câu chuyện tiếp theo sẽ là, tìm minimizer của hàm quadratic g(p), bằng closed-form solution:
>
>
>
> ∇g(p) = 0 ⇔ ∇²f(x0)p + ∇f(x0) = 0 (đây là cái mà gs gọi là standard Newton equation ∇²f(xk)p = - ∇f(xk))
>
>
>
> ⇔ p = - \[∇²f(x0)\]⁻¹ ∇f(x0)
>
>
>
> Đây chính là Newton direction (Newton step), có nghĩa là từ x0 chỉ cần phóng theo p ta sẽ tới x0 - \[∇²f(x0)\]⁻¹ ∇f(x0) chính là điểm sẽ minimize hàm g(p).
>
>
>
> Như vậy, có thể thấy để có được Newton Step, ta sẽ cần gradient và Hessian tại xk.
>
>
>
> Và việc tính Hessian quá tốn kém chính là trở ngại của việc dùng Newton method.
>
>
>
> Thế thì, trong bài toán Least Square, gs nói có 2 đặc điểm:
>
>
>
> i) Đầu tiên, dễ thấy là Hessian có hai term, thì một term là J(x)ᵀJ(x), thì term trong nhiều trường hợp, sẽ lấn át (dominant) term thứ hai, khiến cho việc bỏ đi term thứ hai không gây ra sai lệch nhiều, hay nói cách khác, chỉ dùng term thứ nhất cũng có thể xấp xỉ tốt Hessian, dẫn đến thuật toán này (gọi là Gauss-Newton) sẽ vẫn đạt tốt độ hội tụ nhanh như Newton thứ thiệt.
>
>
>
> ii) Và ý thứ hai đó là, việc tính gradient J(x)ᵀr(x) rồi thì tính thêm cái cục J(x)ᵀJ(x) sẽ không tốn thêm mấy (là vì đã tính ra J(x) phục vụ cho việc tính gradient rồi thì tính J(x)ᵀJ(x) chỉ là nhân matrix matrix, không tốn thêm gì nhiều)
>
>
>
> Tóm lại, vì hai đặc điểm này, nên ta dùng J(x)ᵀJ(x) thay cho ∇²f(x), để rồi Newton equation (giúp giải tìm Newton step) sẽ là:
>
>
>
> J(xk)ᵀJ(xk)p = - J(xk)ᵀrk
>
>
>
> hay viết gọn là JkᵀJk p = - Jkᵀrk
>
>
>
> Một ý cuối đó là, cái vụ term J(x)ᵀJ(x) dominate term thứ hai thường xuất hiện trong các bài toán mà residual nhỏ, hoặc chúng là hàm gần tuyến tính, và đây là những yếu tố xuất hiện nhiều trong cái bài toán thực tế, giúp cho việc dùng Gauss Newton sẽ có tác dụng.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc bản chất và động lực của phương pháp Gauss–Newton từ góc nhìn tối ưu hóa, liên hệ chuẩn xác giữa xấp xỉ Hessian và việc tiết kiệm chi phí đạo hàm bậc hai.
>
> **🟡 Minor issues**
>
> **1.** *"f(x) ≈ f(x0) + ∇f(x0)(x - x0) + (1/2)(x-x0)ᵀ ∇^2f(x0)(x-x0)"*
>
> Ký hiệu tích vô hướng giữa gradient và vector bước dịch chuyển nên viết rõ là ∇f(x₀)ᵀ(x - x₀) hoặc ∇f(x₀)ᵀp để chuẩn xác về mặt kích thước ma trận/vector.
>
> **2.** *"p = - [∇^2f(x0)]inv ∇f(x0)"*
>
> Bước nghịch đảo này ngầm giả định ma trận Hessian (hoặc sau này là JₖᵀJₖ) khả nghịch (Jₖ có full column rank). Trên thực tế khi JₖᵀJₖ suy biến, cần dùng giả nghịch đảo hoặc các kỹ thuật regularization (như Levenberg–Marquardt).
>
>
> **✓ Strengths**
> - Hiểu rất rõ và giải thích trực quan tại sao Gauss–Newton tiết kiệm chi phí: Jacobian J đã được tính khi tìm gradient nên tạo JᵀJ không cần tính thêm đạo hàm bậc hai.
> - Nắm chuẩn điều kiện để số hạng thứ nhất áp đảo số hạng thứ hai: khi phần dư r_j nhỏ hoặc các hàm r_j gần như affine.
> - Liên hệ tốt với tư duy tổng quát về Newton step và mô hình xấp xỉ bậc hai từ Convex Optimization.
>
> **💡 Deeper notes**
> - Sách gốc nhấn mạnh Gauss–Newton thường được kết hợp với line search (hoặc trust-region) để đảm bảo tính hội tụ toàn cục khi bước khởi tạo còn xa nghiệm tối ưu.
> - Tốc độ hội tụ của Gauss–Newton phụ thuộc vào độ lớn của phần dư tại nghiệm: nếu r(x*) = 0 (zero-residual), tốc độ hội tụ là bậc hai (quadratic) giống hệt Newton; nếu r(x*) ≠ 0 nhưng nhỏ, tốc độ hội tụ là tuyến tính (linear) với hệ số co nhỏ.

**🔗 See also:** [Derivatives of f(x) — structure and cost of the Hessian](./101_least_square_problem.md#node-4tij0lf)

<br>

<a id="node-ztr7qli"></a>

#### Gauss-Newton — property: descent direction
<sub>Gauss-Newton — tính chất: hướng giảm</sub>

<p align="center"><kbd><img src="assets/z8or3vouf7s.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại khái là nói về một ưu điểm nữa của Gauss-Newton. Có lẽ nên ôn nhanh, Gauss-Newton là gì:
>
> Bối cảnh là ta muốn quay lại đối mặt với bài toán least-square trong trường hợp residual là non-linear function, mà trước đó, trong 10.2, khi ta xét case residual r(x) là linear function, để rồi có dạng Jx - y, khiến việc giải bài toán minimize ||r(x)||² trở thành bài toán giải hệ phương trình tuyến tính (normal equation, JᵀJx = Jᵀb) và từ đó có thể dùng các thuật toán đại số tuyến tính đơn thuần như Cholesky factorization giải normal equation, QR factorization based method và SVD based method. Trừ trường hợp bài toán có quy mô lớn thì ta sẽ dùng Conjugate Gradient method - là thuật toán chuyên trị việc giải tìm nghiệm của hệ Ax = b.
>
> Thì nay, không còn sự tiện lợi đó, ta mới lại xét một đặc điểm của bài toán least square mà gs đề cập ở phần đầu chương 10, cũng như vừa nhắc lại ở note trước, đó là, bài toán này có gradient của hàm objective ∇f(x) = J(x)ᵀr(x) và Hessian = J(x)ᵀJ(x) + một term thứ hai.
>
>  Thế thì, đặc điểm tốt của bài toán least square đó là, gs nói đại ý là đa số trường hợp thực tế cái term thứ hai của Hessian chính xác rất không đáng kể so với term thứ nhất J(x)ᵀJ(x), khiến việc ta dùng J(x)ᵀJ(x) để xấp xỉ cho Hessian là chấp nhận được. Và như vậy, dự trên sự thật là đằng nào thì ta cũng sẽ có J(x), nên ta sẽ có luôn Hessian xấp xỉ J(x)ᵀJ(x), và vì nó tốt (phần lớn là xấp xỉ tốt cho Hessian thật) nên mới nói là ta có Hessian miễn phí, từ đó có thể dùng thuật toán Newton để giải bài toán này. Nhưng vì không hẵn là Newton thật (vì chỉ khi dùng Hessian thật, thì mới là Newton step thật), nên mới gọi là Gauss Newton. Dĩ nhiên, dùng J(x)ᵀJ(x) thay cho Hessian ∇²f(x) thì ta không gọi là Newton step pk_N (= -\[∇²f(x)\]⁻¹ ∇f(x)) nữa mà gọi là Gauss-Newton step pk_GN = -(JkᵀJk)⁻¹ Jkᵀr.
>
> (và được biết thì Gauss cũng chính với Gaussen distribution của xác suất, hay khử Gauss của đại số tuyến tính)
>
> Vậy thì quay lại đây, tiếp nối hai ưu điểm ở trên (free Hessian, và J(x)ᵀJ(x) xấp xỉ tốt Hessian) thì ở đây nói về ưu điểm thứ ba: Là khi Jk full rank thì ∇fk = Jkᵀrk khác 0 và pk_GN (Gauss-Newton step) trở thành descent direction.
>
> Ôn lại thế nào gọi là descent direction: Đơn giản là hướng đi giúp ta đi xuống, thể hiện bởi directional derivative ≤ 0: ∇f(x)ᵀp ≤ 0. Giúp cho khi đi ra khỏi x một đoạn nhỏ, theo theo hướng p này, xét hàm g(t) = f(x) giới hạn theo phương p: g(t) = f(x + tp). g'(t) = ∇f(x+tp)ᵀp, và g'(t)|t=0 = ∇f(x)ᵀp, với việc p là descent direction thì g'(t)|t=0 ≤ 0. Nên nếu đi ra khỏi x một đoạn nhỏ theo hướng p, thì theo linear approx g(t) ≈ g(0) + g'(0)t sẽ &lt; g(0) ⇨ giá trị hàm giảm xuống, nên mới gọi là descent direction (chú ý, và steepest descent - độ dốc lớn nhất,  chính là -∇f(x))
>
> Vậy quay lại đây, xét directional derivative wrt hướng Gauss-Newton: ∇fkTpkGN
>
>
>
> Dùng pkGN = -(JkᵀJk)⁻¹ ∇fk ⇨ ∇fk = -JkᵀJk pkGN
>
> ⇨ ∇fkTpkGN = (-JkᵀJk pkGN)ᵀpkGN
>
> = (-(JkᵀJk)pkGN)ᵀpkGN
>
> = -(pkGN)ᵀ(JkᵀJk)ᵀpkGN
>
> = -(pkGN)ᵀJkᵀJkpkGN
>
> = -(JkpkGN)ᵀ(JkpkGN)
>
> = - ||JkpkGN||² và đây là negative square norm, nên đương nhiên ≤ 0 cho thấy pkGN là descent direction.
>
>
>
> ---
>
> Thêm nữa dấu bằng xảy ra khi Jk pkGN = 0
>
>
>
> Mà đã nói Jk full column rank, thì như nhờ MIT 180, ta biết khi đó các cột của J độc lập, nullspace chỉ có vector zero. Vậy Jk pkGN = 0 ⇔ pkGN = 0, cho thấy lúc này ta sẽ không đi đâu nữa
>
> Đồng thời, thế pkGN = 0 vào (JkᵀJk)pkGN = ∇fk, thì cũng cho thấy ∇fk = 0, tức là tại điểm mà Jk pkGN = 0 thì cũng chính là stationary point

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu bài sâu sắc và tự biến đổi chi tiết các bước đại số tuyến tính từ tài liệu. Bạn chỉ cần lưu ý định nghĩa chặt chẽ của 'hướng giảm' (descent direction) là tích vô hướng phải thực sự âm (< 0) chứ không phải ≤ 0.
>
> **🟡 Minor issues**
>
> **1.** *"thể hiện bởi directional derivative ≤ 0: ∇f(x)ᵀp ≤ 0... linear approx g(t) ≈ g(0) + g'(0)t sẽ < g(0)"*
>
> Định nghĩa chuẩn của hướng giảm (descent direction) trong tối ưu hóa đòi hỏi đạo hàm theo hướng phải âm thực sự: $\nabla f(x)^T p < 0$. Nếu tích vô hướng bằng 0 thì xấp xỉ tuyến tính không đảm bảo giá trị hàm giảm ($g'(0)t = 0$), do đó không thể coi là hướng giảm. Đây cũng chính là lý do giáo trình nêu điều kiện $\nabla f_k \neq 0$ để bất đẳng thức trở thành ngặt (< 0).
>
> **2.** *"Là khi Jk full rank thì ∇fk = Jkᵀrk khác 0 và pk_GN (Gauss-Newton step) trở thành descent direction"*
>
> Cách diễn đạt có thể gây hiểu nhầm rằng '$J_k$ full rank kéo theo $\nabla f_k \neq 0$'. Thực tế trong giáo trình, '$J_k$ có full rank' và '$\nabla f_k \neq 0$' là hai giả thiết đồng thời đi kèm nhau.
>
>
> **✓ Strengths**
> - Tóm tắt rất mạch lạc bối cảnh và trực giác về 'free Hessian' của Gauss-Newton so với Newton thuần túy.
> - Tự triển khai tường minh từng bước nhân ma trận trong đạo hàm theo hướng để dẫn ra dạng trừ bình phương chuẩn -||J_k p_k^{GN}||² ≤ 0.
> - Vận dụng tốt kiến thức đại số tuyến tính (nullspace, full column rank) để giải thích khi nào dấu đẳng thức xảy ra và mối liên hệ với điểm dừng (stationary point).
>
> **💡 Deeper notes**
> - Khi $J_k$ có full column rank ($m \ge n$), ma trận $J_k^T J_k$ là ma trận đối xứng xác định dương (symmetric positive definite), đảm bảo luôn khả nghịch và bước Gauss-Newton $p_k^{GN}$ luôn tồn tại duy nhất.

<br>

<a id="node-fwg1upb"></a>

##### Gauss-Newton — definition: step as a linear least-squares problem
<sub>Gauss-Newton — định nghĩa: bước lặp dưới dạng bài toán bình phương tối thiểu tuyến tính</sub>

<p align="center"><kbd><img src="assets/k5tk99f3q6g.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại chút xíu, nói một cách ngắn gọn thì Gauss Newton method là khi ta dùng JkᵀJk (vốn chỉ là phần thứ nhất trong công thức của Hessian = ∇²fk = JkᵀJk + term thứ 2) để xấp xỉ Hessian, và đây là một ưu điểm của bài toán least square vì thực tế thường cho phép xấp xỉ này, và cũng như là nhờ vậy, việc có Hessian trở nên không tốn kém mấy. Và như vậy, công thức Newton step trở thành công thức Gauss Newton: pkGN = -(JkᵀJk)⁻¹ Jkᵀr, là solution của (JkᵀJk) pkGN = -Jkᵀr → Công thức này chính là 10.23,
>
> Vậy thì ở đây ta sẽ nhớ lại bài toán linear least square: Nói một cách ngắn gọn, là khi residual r(x) là tuyến tính (tí quay lại chỗ này), để rồi có dạng r(x) = Jx - y. Khi đó objective là (1/2)||r(x)||² = (1/2)(Jx - y)ᵀ(Jx - y) = (1/2)(xᵀJᵀ - yᵀ)(Jx - y) = (1/2)xᵀJᵀJx - (1/2)yᵀJx - (1/2)xᵀJᵀy + (1/2)yᵀy = (1/2)xᵀJᵀJx - yᵀJx + (1/2)yᵀy. Và gradient lúc này là JᵀJx-Jᵀy và Hessian là JᵀJ.
>
> Lúc này bài toán minimize hàm ||r(x)||², là bài toán tối ưu hàm quadratic, có closed form solution: là nghiệm của phương trình normal equation: JᵀJx - Jᵀy = 0 ⇔ JᵀJx = Jᵀy → đây là 10.14.
>
> Vậy thì so sánh 10.23 (JkᵀJk) pkGN = Jkᵀr, giúp giải ra Gauss Newton step, với 10.14, JᵀJx = Jᵀy giúp giải ra solution của bài toán linear least square, ta thấy có sự tương đồng. Nên dễ thấy việc tìm pkGN chính là giải một bài toán linear least square khác.
>
> Do đó nếu JᵀJx = Jᵀy normal equation của bài toán minimize (1/2)||Jx - y||² thì (JkᵀJk) pkGN = -Jkᵀrk chính là normal equation của bài toán minimize (1/2)||Jk p - (-rk)||² = (1/2)||Jkp + rk||² → Đây là 10.26
>
> Nói thêm chút về điểm (1) ở trên: Trong bối cảnh Nocedal, người ta chỉ tập trung vào vấn đề tối ưu hóa, nên chỉ đặt ra vấn đề là ta muốn minimize hàm f(x) = Σi ri(x)² = ||r(x)||² với r(x) = \[r1(x), ...rn(x)\] và ri(x) là residual function theo x, x là biến tối ưu. Và khi hàm ri(x) là hàm tuyến tính theo x, kéo theo r(x) cũng vậy, để lúc này r(x) có thể thể hiện bởi Jx - y, ta có bài toán linear least square.
>
> Thì trong Bishop, mình hiểu rõ hơn. Đó là khi ta muốn xây dựng prediction function y(w,x) với x là input vector và w là vector adjustable parameter, để rồi error, hay residual r = t - y(w, x). Và ta chỉ quan tâm đến nó như hàm của w, nên ta ghi r(w). Và với các cặp xi, ti khác nhau, ta có các ri(w). Đây chính là tương ứng với ri(x) ở trên. Và với bài toán machine learning, ta muốn tìm w để minimize sum square error: Σ ri(w)² = Σi \[y(w, xi) - ti\]².
>
> Rồi, lại nói tiếp, y(w,x), thì ta cũng biết, người ta sẽ có thể dùng hàm basis để tạo các non-linearity của input, y(w,x) = wTφ(x) với w = (w0, w1,...wM-1), Φ(x) = \[1, Φ1(x), Φ2(x),...\]. Lúc này y(w,x) tuy là hàm phi tuyến đối với x, nhưng vẫn tuyến tính đối với w. Và như vậy ri(w) = wTΦi(x) - ti. Và nếu đặt matrix Φ (gọi là design matrix) có các hàng là Φ(x1), thì vector r(w) = ΦTw - t, để rồi, ||r(w)||² = ||ΦTw - t||². Đây chính là tương ứng với ||Jx - y||² trong Nocedal.
>
> Nói chung viết ra như vậy để thấy sự liên hệ giữa Bishop và Nocedal.
>
> Vậy thì quay lại đây, khi đã nhận định rằng Gauss Newton step pkGN là nghiệm của bài toán linear least square có objective (1/2)||Jkp + rk|| rồi, thì ta có thể dùng các phương phải giải của linear least square để tính pkGN...

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu sâu sắc khi tự suy diễn lại phương trình pháp tuyến (normal equations) và liên hệ chặt chẽ giữa cách biểu diễn của Nocedal với mô hình hồi quy tuyến tính trong giáo trình Bishop. Có một vài lỗi nhầm dấu và chuyển vị ma trận nhỏ cần chỉnh lại cho chuẩn xác.
>
> **🟡 Minor issues**
>
> **1.** *"Vậy thì so sánh 10.23 (JkᵀJk) pkGN = Jkᵀr, giúp giải ra Gauss Newton step"*
>
> Sơ suất viết thiếu dấu trừ ở vế phải (phải là -Jkᵀrk). Mặc dù các đoạn trước và sau bạn đều viết đúng dạng -(JkᵀJk)⁻¹ Jkᵀrk, nhưng cần sửa lại ở vị trí này để nhất quán.
>
> **2.** *"Và nếu đặt matrix Φ (gọi là design matrix) có các hàng là Φ(x1), thì vector r(w) = ΦTw - t"*
>
> Nếu ma trận thiết kế Φ có các hàng là vector đặc trưng của từng điểm dữ liệu, thì vector dự đoán là Φw, do đó vector phần dư phải là r(w) = Φw - t chứ không phải Φᵀw - t (Φᵀw sẽ bị lệch chiều không gian nếu số mẫu N khác số chiều đặc trưng M).
>
>
> **✓ Strengths**
> - Tự triển khai tường minh bài toán linear least-squares và chỉ ra chính xác vì sao bước Gauss-Newton pkGN thực chất là nghiệm của bài toán bình phương tối thiểu tuyến tính.
> - Khả năng kết nối kiến thức rất tốt giữa góc nhìn tối ưu hóa giải tích (Nocedal) và mô hình hóa học máy (Bishop).
>
> **💡 Deeper notes**
> - Một lợi ích cực kỳ quan trọng của việc chuyển về bài toán (10.26) và giải qua QR/SVD thay vì giải trực tiếp phương trình pháp tuyến (10.23) là số điều kiện (condition number): giải qua QR trên Jk chỉ chịu số điều kiện κ(Jk), trong khi nhân trực tiếp JkᵀJk làm số điều kiện bị bình phương lên thành κ(Jk)², dễ dẫn đến mất ổn định số học khi ma trận gần suy biến.
> - Ở câu cuối cùng, biểu thức norm thiếu số mũ 2: (1/2)||Jkp + rk||².

<br>

<a id="node-xco4cxp"></a>

###### Gauss-Newton — method: efficient accumulation for m n
<sub>Gauss-Newton — cách tính: cộng dồn hiệu quả khi m n</sub>

<p align="center"><kbd><img src="assets/o2nfcubz7yd.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này có thể hiểu như vầy, đại ý là khi ta có m &gt;&gt; n nhiều, thì khi đó, việc tính và lưu trữ J (kích thước m × n) là không không ngoan, bởi vì dù gì việc tính Gauss Newton step chỉ cần JᵀJ và Jᵀr thôi, và JᵀJ có shape (n × m) (m × n) = (n × n) và Jᵀr chỉ là (n × m) (m × 1) = (n × 1), tức là sẽ có kích thước nhỏ hơn nhiều.
>
> Vậy thì ta hiểu 10.27 thế này:
>
> Theo góc nhìn thứ 4 trong việc nhân hai matrix của thầy Strang MIT 18.06, thì JᵀJ chính là tổng các rank 1 matrix tạo bởi các outer product của \[cột j của Jᵀ\] và \[hàng j của J\] với j = 1,2,...m. Mà cột j của Jᵀ chính là hàng j của J, và là chính là vector chứa các partial derivative của ri đối vối x: ∇rj. Vậy nên JᵀJ = Σj=1:m ∇rj(∇rj)ᵀ.
>
> Từ đó mới mở ra cách tính JᵀJ theo lối iterative: cho chạy vòng lặp từ 1 tới m, và tính và cộng dồn ∇rj(∇rj)ᵀ.
>
> Tương tự, Jᵀr, theo góc nhìn thứ hai của việc nhân matrix với vector, là linear combination các cột của Jᵀ, cũng là các hàng của J, là ∇rj với hệ số là các phần tử của r: Jᵀr = Σj=1:m rj(∇rj). Từ đó cho phép ta tính cái này theo kiểu cộng dồn tương tự.
>
> Nói chung là, chỉ là đừng có dại mà tính J làm gì khi chỉ cần JᵀJ và Jᵀr.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã giải thích rất trực quan bản chất đại số tuyến tính của công thức (10.27) thông qua góc nhìn tích ngoài (outer product) và tổ hợp tuyến tính.
>
> **🟡 Minor issues**
>
> **1.** *"ri đối vối x: ∇rj"*
>
> Lỗi chính tả nhỏ (gõ nhầm ri thay vì rj và 'vối' thay vì 'với'); không ảnh hưởng đến hiểu biết toán học.
>
>
> **✓ Strengths**
> - Áp dụng chính xác 4 góc nhìn nhân ma trận của Gilbert Strang để diễn giải tổng tích ngoài ma trận hạng 1.
> - Hiểu rõ động lực giảm thiểu bộ nhớ từ O(mn) xuống O(n²) khi m >> n trong các bài toán bình phương tối thiểu phi tuyến.
> - Tự sửa đúng chỉ số lấy tổng j từ 1 đến m (trong khi sách gốc có lỗi in ấn viết i = 1 nhưng biến chạy là j).
>
> **💡 Deeper notes**
> - Dù việc tính trực tiếp JᵀJ và giải hệ phương trình chuẩn tiết kiệm bộ nhớ, nó có thể làm tăng số điều kiện (condition number) lên bình phương: cond(JᵀJ) = (cond(J))², gây kém ổn định số học so với phương pháp phân tích QR trực tiếp trên J nếu J được lưu trữ.

<br>

<a id="node-z30uszf"></a>

###### Gauss-Newton — motivation: minimizing the linearized residual model
<sub>Gauss-Newton — động lực: cực tiểu hóa mô hình phần dư tuyến tính hóa</sub>

<p align="center"><kbd><img src="assets/vv323iv2jda.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại khái là:
>
>  Còn nhớ, bài toán least square là bài toán tối ưu trong đó ta minimize f(x) =(1/2) Σj rj(x)² = ||r(x)||² = r(x)ᵀr(x).
>
> Và với cái này, ta đã chứng minh ∇f(x) = J(x)ᵀr(x) và Hessian ∇²f(x) là J(x)ᵀJ(x) + Σj=1:m rj(x) ∇²rj(x)
>
> Và sau đó, ta mới lập luận rằng, trong bài toán least square thực tế, nhiều khi residual nhỏ, khiến có cái term thứ hai của Hessian không đáng kể so với JᵀJ, cũng như là khi đến gần solution thì term này cũng nhỏ. Do đó, ta có thể lấy JᵀJ làm xấp xỉ tốt, cho Hessian. Mà dù gì thì ta cũng sẽ tính gradient J để tính Jᵀr, nên chỉ việc tính JᵀJ cũng không khó, và ta gọi đây là free Hessian. Từ đó, việc dùng JᵀJ thay cho Hessian chính xác trong việc tính Newton step giúp ta có Gauss Newton method. Mà việc giải tìm pkNG là tìm nghiệm của hệ (JkᵀJk)pkGN = - Jkᵀrk thì chính là giải điều kiện tối ưu cần bậc nhất của bài toán optimization: minimize (1/2) ||Jkp + rk||²
>
> Thế thì ở đây ta nhìn thêm góc nhìn khác: là ta xét hàm r(x), và thay nó bằng xấp xỉ tuyến tính của nó:
>
> r(xk + p) ≈ r(xk) + \[d/dx r(xk)\] p = r(xk) + Jkp
>
> Để rồi, thay vì dùng objective là squared norm của r(xk + p), ta dùng hàm xấp xỉ: r(xk) + Jkp
>
> = f(xk + p) = (1/2) ||r(xk + p)||² ≈ (1/2) ||r(xk) + Jkp||²
>
> = (1/2) ||Jkp + rk||²
>
> Ý nghĩa là: r(x) phi tuyến → f(x) phi tuyến bậc cao
>
> nhưng thay r(x) bằng hàm tuyến tính xấp xỉ nó, thì f(x) trở thành hàm bậc hai. Và hàm bậc hai thì có closed form minimizer. Và như vậy cho phép ta có bước nhảy tới đó, đó chính là Gauss Newton step.
>
> Và cái này thì thật ra cũng chỉ là: dùng hàm g xấp xỉ bậc hai của hàm f và đi giải bài toán minimize hàm g, là bài toán minimize hàm bậc hai, có closed form minimizer. Vốn dĩ cũng là cách ta giải các bài toán tối ưu đầu giờ thôi.
>
> Có nghĩa là, nó cũng y như việc ta giải bài toán minimize hàm f(x) = r(x)ᵀr(x) bằng Newton method: Ta cũng sẽ tại mỗi iteration, đặt ra subproblem: minimize hàm g(p) = xấp xỉ bậc hai của hàm f tại điểm đang đứng, và giải tìm Newton step p để nhảy đến minimizer của g. Thì trong bài toán này, newton step của g chính là Gauss Newton step pkGN.
>
>  Cuối cùng, gs cho biết, tuy là là tính Newton step (Gauss Newton step), mà theo lý mà nói ta có thể xài unit step factor (tức là nhảy ngay đến điểm tiếp theo bởi hướng và độ dài của Newton step). Tuy nhiên các thuật toán áp dùng Gauss Newton sẽ thường cũng chỉ dùng pkGN làm search direction, và sẽ đi tìm step size phù hợp, có thể là Armijo hay Wolfe condition đã bàn ở chap 3.

<br>

<a id="node-2f8rzim"></a>

###### Theorem 10.1 — context: convergence behavior of Gauss-Newton
<sub>Định lý 10.1 — bối cảnh: đặc tính hội tụ của Gauss-Newton</sub>

<p align="center"><kbd><img src="assets/ex7z6vl63or.png" width="80%"></kbd></p>

<br>

<a id="node-p7l4kri"></a>

###### Theorem 10.1 — statement: rate of convergence
<sub>Định lý 10.1 — phát biểu: tốc độ hội tụ</sub>

<p align="center"><kbd><img src="assets/x62bhlf48p.png" width="80%"></kbd></p>

<br>

<a id="node-yq2hekh"></a>

###### Theorem 10.1 — algorithm: line search Gauss-Newton method
<sub>Định lý 10.1 — thuật toán: phương pháp Gauss-Newton tìm kiếm theo đường</sub>

<p align="center"><kbd><img src="assets/ue330300jqk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/x5zm6muxboc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ecbur3odqbs.png" width="80%"></kbd></p>

**🔗 See also:** [Iterative methods — conjugate gradient framework for large systems](./102_linear_least_square_problem.md#node-x7aktmm)

<br>

<a id="node-fj4b7z2"></a>

###### Lemma 10.2 — motivation: handling rank-deficient Jacobians
<sub>Bổ đề 10.2 — động lực: xử lý ma trận Jacobi thiếu hạng</sub>

<p align="center"><kbd><img src="assets/vwnfq8vvx57.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zpttmzyopx8.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý là nói rằng Gauss Newton có nhược điểm là sẽ bị vấn đề khi J bị (hoạc gần bị) rank-deficient. Hiểu ý này là sao:
>
> Rank deficient là khi matrix không full rank (cả full column rank), đồng nghĩa là các cột không độc lập, tồn tại non-zero nullspace vector.
>
> Thế thì như đã nói, phương pháp Gauss Newton sẽ chỉ giống Newton method nhưng thay vì dùng Hessian ∇²f(x) thì ta dùng JkᵀJk để xấp xỉ cho nó. Và Gauss Newton step là nghiệm của (JkᵀJk) pkGN = Jkᵀrk (tức ∇fk).
>
> Và để hệ có nghiệm để giải ra được pkGN, thì JkᵀJk phải full rank, invertible. Mà nhờ MIT 1806 mình đã biết rồi, matrix AᵀA và A có chung nullspace. Nên muốn AᵀA full rank thì A phải full column rank. Do đó, nếu Jk rank deficient thì JkᵀJk sẽ không full rank, non invertible → không tồn tại pkGN (tức là thuật toán giải hệ trên sẽ fail)
>
> Nhưng nếu Jk gần rank deficient, tức các cột gần phụ thuộc chứ chưa hẳn là phụ thuộc, thì lúc này JkᵀJk vẫn invertible, nhưng nó sẽ có eigenvalue rất nhỏ, khiến eigenvalue của JkᵀJk sẽ rất lớn và dẫn đến nếu vô tình Jkᵀrk gần trùng với hướng của eiegenvector thì (JkᵀJk)⁻¹ Jkᵀrk tức pkGN sẽ có độ dài khổng lồ → thuật toán bị phân kì và line search cũng không thể khắc phục được.
>
> ---
>
>  Vậy thì để hiểu cái Levenberg-Marquardt mình phải nhớ lại sự khác nhau giữa hai trường phái lớn của tối ưu: Line search và Trust Region.
>
> Với line search, cơ bản là ta tìm direction, sau đó tìm step size. Direction có thể là steepest descent direction hoặc Newton step direction, hoặc một descent direction nào đó. Và tìm step size thì có thể giải bài toán tìm optimal step size (gọi là exact line search) hoặc là dùng các thuật toán backtracking để tìm step size đủ tốt (ví dụ như các điều kiện Armijo, Wolfe)
>
> Còn trust region thì đi theo cách tiếp cận ngược lại: quy định step size trước (tức trust region) sau đó mới giải bài toán tìm direction trong phạm vi cho phép - sẽ là bài toán tối ưu có ràng buộc.
>
> Vậy thì, phải hiểu thế này: Mục tiêu cuối cùng là giảm hàm objective f(x) = ||r(x)||².
>
> Và để đạt được mục tiêu đó, với bài toán linear least square thì ta có closed form solution, và để tính ra solution, thì ta có thể dùng các thuật toán thuần túy là đại số tuyến tính (cholesky, QR, SVD factored based method) hoặc CG.
>
> Còn với non-linear least square, ta phải theo lối iterative: Iteratively giải các bài toán subproblem
>
> Và với bài toán subproblem, thì ta có thể đi theo hai cách line search hoặc trust region.
>
> Và nếu đi theo line search approach, thì đáng lẽ ta sẽ theo các các tiếp cận đã biết như steepest direction hay Newton direciton, rồi tính step size. Nhưng vì tính chất của bài toán least square có nhiều thuận lợi nên ta có thể dùng JᵀJ để xấp xỉ tốt cho Hessian, và như vậy, ta sẽ đi tính Gauss Newton direction, thay vì Newton direction. Rồi cũng tính step size và nhảy đến điểm tiếp theo, và cứ thế lặp lại.
>
> Và note trước đã cho mình góc nhìn để thấy sự khác và giống nhau của Gauss Newton và Newton:
>
> Ta đều muốn tìm p để minimize f(xk + p), và p này nếu tìm được sẽ cho ta xk + p là solution của bài táon. Nhưng điều này quá khó. Thành ra ta phải làm theo cách thức sau:
>
> Nếu ta thay f(xk + p) = ||r(xk + p)||² bởi xấp xỉ bậc nai của nó tại xk: g(p) và đi tìm p để minimize cái này → p này chính là Newton direction.
>
> Nếu ta thây f(xk + p), vốn là ||r(xk + p)||², bởi h(p) = ||r(xk) + ∇r(x)ᵀp||² = ||Jkp + rk||², tức thay r(xk + p) bởi hàm xấp xỉ tuyến tính của r tại xk. Và đi minimize h(p), thì p này chính là Gauss Newton direction.
>
> Thế thì nay, là nói về đi theo trust region approach:
>
> Thế thì với trust region, ta sẽ đặt ra bán kính tin cậy, và giải bài toán tìm p minimize hàm một hàm số xấp xỉ của f trong bán kính tinh cậy đó.
>
> Và hồi đầu đến giờ ta đều dùng hàm xấp xỉ bậc hai của f, tức à g nói trên, để có bài toán:
>
> minimize g(p) s.t ||p|| ≤ Δk, và đây là trust region Newton quen thuộc
>
> Nhưng với bài toán least square, tương tự, như ở line search, khi ta minimize h(p) thay vì g(p), và gọi nó là Gauss Newton direction, thì ở đây ta cũng có thể không dùng g, mà dùng h:
>
> minimize h(p) = ||Jkp + rk||² s.t ||p|| ≤ Δ, và đây chính là Levenberg - Marquardt
>
> và cái hàm này ||Jkp + rk||² thì trong note trước mình đã thấy nó là (1/2)pᵀJkᵀJkp + rkᵀJkp + (1/2)rkᵀrk → chính là 10.32
>
> mà đem so với g(p) = (1/2)pᵀJkᵀJkp + rkᵀJkp + (1/2)pᵀ(term 2)p + rkᵀrk
>
> thì đúng là chỉ khác ở chỗ: Hessian của người ta có 2 term, ta bỏ đi term 2, chỉ dùng term 2: JkᵀJk.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú thể hiện tư duy bản chất rất sắc bén và liên kết kiến thức tốt giữa Đại số tuyến tính (MIT 18.06) và Tối ưu hóa (Line Search vs Trust Region, Newton vs Gauss-Newton, LM). Một số điểm nhầm dấu và viết nhầm câu chữ toán học cần được chỉnh lại để hoàn thiện hơn.
>
> **🟡 Minor issues**
>
> **1.** *"(JkᵀJk) pkGN = Jkᵀrk (tức ∇fk)"*
>
> Thiếu dấu âm: hệ phương trình Gauss-Newton chính xác là (JkᵀJk) pkGN = -Jkᵀrk = -∇fk, vì bước tối ưu cần đi ngược hướng gradient để giảm hàm mục tiêu.
>
> **2.** *"nhưng nó sẽ có eigenvalue rất nhỏ, khiến eigenvalue của JkᵀJk sẽ rất lớn"*
>
> Lỗi viết nhầm: ý bạn là eigenvalue của nghịch đảo (JkᵀJk)⁻¹ sẽ rất lớn, dẫn đến độ dài bước nhảy p khổng lồ.
>
> **3.** *"không tồn tại pkGN (tức là thuật toán giải hệ trên sẽ fail)"*
>
> Về mặt đại số, do range(JkᵀJk) = range(Jkᵀ) nên hệ luôn tương thích (consistent). Khi rank-deficient, hệ có vô số nghiệm (không xác định duy nhất) chứ không hẳn là vô nghiệm; tuy nhiên thuật toán thực tế dùng phép nghịch đảo hoặc phân rã chuẩn sẽ thất bại.
>
> **4.** *"ta bỏ đi term 2, chỉ dùng term 2: JkᵀJk"*
>
> Lỗi nói nhịu: bạn viết lặp lại 'term 2' hai lần thay vì 'chỉ dùng term 1: JkᵀJk'.
>
>
> **✓ Strengths**
> - Giải thích rất trực quan và chính xác tại sao rank-deficient và ill-conditioning gây nguy hiểm cho phương pháp Gauss-Newton.
> - Phân biệt rành mạch, có hệ thống giữa hai trường phái Line Search và Trust Region.
> - Kết nối chính xác nguồn gốc hàm xấp xỉ của Levenberg-Marquardt từ việc tuyến tính hóa hàm phần dư r(x).
>
> **💡 Deeper notes**
> - Hàm mục tiêu chuẩn trong sách thường kèm hệ số 1/2: f(x) = (1/2)||r(x)||² để gradient triệt tiêu hệ số 2 thành ∇f = J^T r.
> - Về mặt tính toán, bài toán Trust Region spherical cho LM dẫn đến nghiệm dạng (J_k^T J_k + λ_k I) p = -J_k^T r_k (với λ_k ≥ 0 là nhân tử Lagrange), đóng vai trò chính quy hóa (damping) giúp ma trận luôn đối xứng xác định dương và khả nghịch ngay cả khi J_k suy biến.

<br>

<a id="node-za3zjv6"></a>

###### Lemma 10.2 — statement: trust-region subproblem optimality conditions
<sub>Bổ đề 10.2 — phát biểu: điều kiện tối ưu bài toán con vùng tin cậy</sub>

<p align="center"><kbd><img src="assets/2ssl2no9dw4.png" width="80%"></kbd></p>

> [!NOTE]
> Đây là dịp để ôn lại về theorem 4.1 của Trust Region method mà cũng là dịp để ôn lại kiến thức về KKT conditions đã học trong S.Boyd.
>
>
>
> Bài toán tổng quát là bài toán tối ưu có ràng buộc bất đẳng thức và ràng buộc đẳng thức:
>
>
>
> minimize f0(x) s.t fi(x) ≤ 0 i=1,2,... hj(x) = 0, j=1,2,...
>
>
>
> Nghiệm của bài toán này sẽ là x thỏa: thuộc domain của f0, f1, f2,...h1, h2,...(cái này gọi là ràng buộc ẩn (implicit constraint), thuộc feasible set (thỏa các constraint) và giúp hàm f0(x) có giá trị nhỏ nhất.
>
>
>
> Mình hiểu Lagrangian function là cách ta tích hợp constraint vào hàm objective L(x, λ, v) = f0(x) + Σi λifi(x) + Σj νjhj(x) và giới thiệu thêm constraint: λi ≥ 0, gọi là dual constraint.
>
>
>
> Thế thì lập luận tiếp theo như sau:
>
>
>
> Bằng cách minimize (over x) L(x, λ, ν), ta sẽ có function không phụ thuộc x, đặt là g(λ, ν), gọi là dual function:
>
>
>
> g(λ, ν) = inf_x L(x, λ, ν)
>
>
>
> Thế thì, vì định nghĩa của g, nên dĩ nhiên g(λ, ν) ≤ L(x, λ, ν) ∀x, và do đó, dĩ nhiên phải đúng với x \*(solution của bài toán đang tìm, là điểm thỏa constraint và minimize hàm f0(x)):
>
>
>
> g(λ, ν) ≤ L(x\*, λ, ν), và L(x\*, λ, ν) = f0(x\*) + Σi λifi(x\*) + Σj νjhj(x\*)
>
>
>
> Và hơn nữa, vì x phải thỏa constraint nên fi(x) ≤ 0, với λi ≥ 0 ∀i thì Σi λi fi(x\*) ≤ 0, hj(x\*) = 0 ∀j ⇨ Σj νj hj(x) = 0
>
>
>
> Do đó:
>
>
>
> g(λ, ν) ≤ L(x\*, λ, ν) = f0(x\*) + Σi λifi(x\*) + Σj νjhj(x\*) ≤ f0(x\*), và cái này người ta đặt là p\*: primal optimal
>
>
>
> Tiếp theo, ta mới xét bài toán gọi λ và ν là nghiệm của bài toán maximize λ, ν g(λ, ν), khi đó ta có:
>
>
>
> g(λ, ν) ≤ g(λ\*, ν\*) ∀λ, ν, và 'cái này người ta gọi là d\*, dual optimal
>
>
>
> Thế thì, vì g(λ, ν) ≤ L(x\*, λ, ν) ∀λ, ν nên dĩ nhiên ta cũng có:
>
> g(λ\*, ν\*) ≤ L(x\*, λ\*, ν\*)
>
>
>
> Như vậy ta có quan hệ:
>
>
>
> g(λ, ν) ≤ g(λ\*, ν\*) = d\* ≤ L(x\*, λ\*, ν\*) = f0(x\*) + Σi λifi(x) + Σj νjhj(x) ≤ f0(x\*) = p\*
>
>
>
> Và p - d gọi là duality gap, trong bài toán lồi, nếu thỏa các điều kiện gọi là (quên tên rồi?) ví dụ Slater condition, thì ta sẽ d = p
>
> Và lúc này sẽ dẫn đến:
>
> g(λ, ν) ≤ g(λ\*, ν\*) = d = L(x, λ\*, ν\*) = f0(x\*) + Σi λifi(x) + Σj νjhj(x) = f0(x\*) = p \*
>
>
>
> Tức là, ta có hai dấu bằng xảy ra:
>
>
>
> Dấu bằng thứ nhất: f0(x\*) + Σi λifi(x) + Σj νjhj(x) = f0(x\*)
>
> Vốn dĩ Σj νjhj(x) đã bằng 0
>
>
>
> nên thực ra ta có f0(x\*) + Σi λifi(x) = f0(x\*), và điều này suy ra: Σi λifi(x) = 0. Đây gọi là complementary slackness condition:
>
>
>
> vì λi ≥ 0, nên điều kiện này đồng nghĩa: nếu fi(x) &lt; 0, thì λi = 0. nếu λi &gt; 0 thì fi(x\*) = 0.
>
>
>
> Dấu bằng thứ hai: g(λ\*, ν\*) = d = L(x, λ\*, ν\*) = f0(x\*) + Σi λifi(x) + Σj νjhj(x): Để dễ hiểu hơn, ta nhớ lại rằng định nghĩa của dual function g là:
>
>
>
> g(λ, ν) = inf_x L(x, λ, ν). Và do định nghĩa này nên g(λ, v) ≤ L(x, λ, ν) ∀x, λ, ν. Và thay λ\*, ν \* vào (vì như đã nói, nó đúng với mọi λ, ν mà) ta có:
>
>
>
> g(λ\*, ν\*) ≤ L(x, λ\*, ν\*) ∀x
>
>
>
> Vậy mà với x\* và có dấu bằng xảy ra, g(λ\*, ν\*) = L(x\*, λ\*, ν\*) thì có nghĩa là: L(x\*, λ\*, ν\*) = inf_x L(x\*, λ\*, ν\*), và như vậy có nghĩa là:
>
>
>
> x\* chính là minimizer của L(x, λ\*, ν\*).
>
>
>
> Và vì vậy, gradient d/dx L(x, λ\*, ν\*)|x=x\*phải = 0, đây là stationary condition:
>
>
>
> ∇\_x L(x, λ\*, ν\*) = 0.
>
>
>
> Cuối cùng, ta kể thêm các điều kiện như:
>
>
>
> i) dual constraint λi\* ≥ 0
>
>
>
> ii) primal constraint fi(x) ≤ 0 i=1,2.., hj(x) = 0 j=1,2,...
>
>
>
> Tổng hợp lại chính là KKT conditions:
>
>
>
> Stationary condition: ∇\_x L(x, λ\*, ν\*) = 0.
>
>
>
> Complementary slackness condition: Σi λi fi(x) = 0
>
>
>
> Dual constraint: λi\* ≥ 0, i=1,2...
>
>
>
> Primal constraint: fi(x) ≤ 0 i=1,2.., hj(x) = 0 j=1,2,...
>
>
>
> Với bài toán lồi, KKT condition là điều kiện đủ để kết luận optimal, còn với bài toàn bình thường thì nó là điều kiện cần.
>
>
>
> ---
>
>
>
>  Với việc đã ôn lại KKT conditions, ta sẽ hiểu cái Lemma 10.2:
>
>
>
> Bài toán tối ưu đặt ra là minimize over p {||Jp + r||²} s.t ||p|| ≤ Δ, và lemma nói rằng pLM là solution nếu như nó thỏa: là feasible point (tức thỏa constraint), và tồn tại scalar λ không âm sao cho (JᵀJ + λI) pLM = -Jᵀr và λ(Δ - ||pLM||) = 0.
>
>
>
> Thử liên hệ nó với KKT conditions:
>
>
>
> Đầu tiên bài toán minimize over p {||Jp + r||²} s.t ||p|| ≤ Δ equivalent với
>
>
>
> minimize over p {||Jp + r||²} s.t (1/2)||p||² ≤ (1/2)Δ². Lí do là vì constraint ||p|| ≤ Δ (a) tương đương (1/2)||p||² ≤ (1/2) Δ² (b), vì Δ không âm. Do đó việc p thỏa thì cũng thỏa (a).
>
>
>
> Stationary condition của KKT ta ôn ở trên nói rằng: ∇\_x L(x, λ\*, ν\*) = 0.
>
>
>
> Vậy ở đây, hàm cần tối ưu là f0(p) = ||Jp + r||² (biến tối ưu là p). Và bài toán toán này có một inequality condition f1(p) = (1/2)(||p||² - Δ²) ≤ 0. Nên Lagrangian function là:
>
>
>
> L(p, λ) = f0(p) + λf1(p) = ||Jp + r||² + (λ/2)(||p||² - Δ²)
>
>
>
> Khi đó gradient của L đối với p là:
>
>
>
> ∇\_p L(p, λ) = d/dp \[||Jp + r||² + (λ/2)(||p||² - Δ²)\]
>
>
>
> = d/dp \[||Jp + r||²\] + d/dp \[(λ/2)(||p||² - Δ²)\]
>
>
>
> = d/dp \[||Jp + r||²\] + (λ/2) d/dp (||p||²) 
>
>
>
> ||Jp + r||² = (Jp + r)ᵀ(Jp + r) = (pᵀJᵀ + rT)(Jp + r) = pᵀJᵀJp + rTJp + pᵀJᵀr + rTr
>
>
>
> = pᵀJᵀJp + 2rTJp + rTr
>
>
>
> và ta biết gradient của hàm f(x) = (1/2)xᵀPx + Qᵀx + r sẽ là Pᵀx + q.
>
>
>
> Nên ở đây, ∇\_p \[pᵀJᵀJp + 2rTJp + rTr\] = 2 ∇\_p \[(1/2)pᵀJᵀJp + rTJp + (1/2)rTr\] = 2 (JᵀJ p + Jᵀr)
>
>
>
> Còn d/dp (||p||²)  = d/dp pᵀp là gì?
>
>
>
> Làm theo lối MIT 18s096 đã học: tìm cách đửa d(||p||²) về dạng linear operator act on dp
>
>
>
> d(||p||²) = d(pᵀp) = (p+dp)ᵀ(p+dp) - pᵀp = (pᵀ+dpᵀ)(p+dp) - pᵀp = pᵀp+dpᵀp+pᵀdp+dpᵀdp - pᵀp
>
>
>
> = 2pᵀdp + dpᵀdp
>
>
>
> = 2pᵀdp (bỏ đi term bậc cao dpᵀdp)
>
>
>
> Như vậy, tại đây ta có dot product của 2p và dp, chính là linear operator act on dp, nên ⇒ ∇(pᵀp) = 2p
>
>
>
> Vậy: ∇\_p L(p, λ) = 2 (JᵀJ p + Jᵀr) + (λ/2)2p
>
>
>
> Và stationary condition: ∇\_p L(p, λ) = 0 ⇔ 2 (JᵀJ p + Jᵀr) + λp = 0
>
>
>
> ⇔ JᵀJ p + Jᵀr + λp = 0
>
>
>
> ⇔ JᵀJ p + (λ/2)p = -Jᵀr
>
>
>
> ⇔ JᵀJ p + (λ/2)p = -Jᵀr
>
>
>
> ⇔ (JᵀJ + (λ/2)I)p = -Jᵀr
>
>
>
> vì λ chỉ là constant (Lagrange multiplier) nên có thể đặt λ mới = λ/2, để có
>
>
>
> (JᵀJ + (λI)p = -Jᵀr
>
>
>
> → đây chính là 10.34a
>
>
>
> Còn complementary slackness sẽ cho ra 10.34b:
>
>
>
> Công thức của complementary slackness condition: Σi λ\*i fi(x\*) = 0, áp dụng vào đây, chính là:
>
>
>
> λ\*(||p\*||² - Δ²) = 0
>
>
>
> ⇔ λ\*(||p\*|| - Δ)(||p\*|| + Δ) = 0
>
>
>
> ⇔ λ\*(||p\*|| - Δ) = 0 → đây chính là 10.34b, ở đây tự hiểu p\* chính là pLM, và λ chính là λ\*, là dual variable.
>
>
>
> Như vậy việc mình biết KKT condition, giúp thấy rõ hai cái điều kiện 10.34a và 10.34b chỉ là KKT conditions thôi.
>
>
>
> ---
>
>
>
> Tuy vậy, một điểm cần hiểu: Việc biết KKT giúp mình hiểu các điều kiện 10.34 a,b ở đâu ra, cũng như là trong theorem 4.1 nói về điều kiện nghiệm của subproblem. Tuy nhiên lập luận trên không phải chứng minh. Nó chỉ giúp mình liên hệ với kiến thức KKT đã học bên Convex Optim của Boyd. Còn để chứng minh theorem 4.1 thì trong sách đã có nói.
>
>
>
> Và bổ đề này thật ra cũng chỉ là từ theorem 4.1 mà thôi, note kế tiếp ta sẽ chỉ ra rằng bổ đề 10.2 chỉ là áp dụng theorem 4.1.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Tuyệt vời. Bạn đã trình bày một cách chi tiết và chính xác mối liên hệ giữa điều kiện KKT và Lemma 10.2, với các bước suy luận toán học rõ ràng và dễ hiểu, thể hiện sự nắm vững kiến thức vững chắc.

**🔗 See also:** [Theorem 4.1 — statement and complementary slackness analysis](./40_trust_region_methods_outline_of_the_trust_region_approach.md#node-6p1mgzb) · [LM implementation — method: root-finding Newton for parameter λ](#node-gb1ww4r)

<br>

<a id="node-1z7vmo9"></a>

###### Lemma 10.2 — proof: application of Theorem 4.1
<sub>Bổ đề 10.2 — chứng minh: áp dụng Định lý 4.1</sub>

<p align="center"><kbd><img src="assets/8ezvxa04l96.png" width="80%"></kbd></p>

> [!NOTE]
> Phần chứng minh đơn giản chỉ là chỉ ra rằng ở đầy đều thỏa các điều kiện của theorem 4.1
>
>
>
> Theorem 4.1 nói rằng: Cho bài toán minimize over p {m(p) = f + gᵀp + (1/2)pᵀBp} s.t ||p|| ≤ Δ, thì p\* là global solution if and only if p\* feasible và có λ ≥ 0 sao cho:
>
>
>
> (B + λI) p\* = -g (4.8a)
>
>
>
> λ(Δ - ||p||) = 0 (4.8b)
>
>
>
> (B + λI) ⪰ 0 (4.8c)
>
>
>
> Lemma 10.2 nói rằng cho bài toán minimize ||Jp + r||² s.t ||p|| ≤ Δ if and only if pLM feasible và tồn tại scalar λ ≥ 0 thỏa:
>
>
>
> (JᵀJ + λI) pLM = -Jᵀr (10.34a)
>
>
>
> λ(Δ - ||pLM||) = 0 (10.34b)
>
>
>
> Vậy thì chứng mình 10.2 rất đơn giản: Chỉ là dựa vào theorem 4.1:
>
>
>
> Bài toán minimize ||Jp + r||² s.t ||p|| ≤ Δ chính là minimize f + gᵀp + (1/2)pᵀBp s.t ||p|| ≤ Δ với B = JᵀJ, g = Jᵀr, f = rTr. Nên theo theorem 4.1, nếu pLM feasible và tồn tại λ ≥ 0 thỏa 4.8a,b,c thì pLM sẽ chính là solution.
>
>
>
> Mà 4.8a: (B + λI) p\* = -g, thay B = JᵀJ, g = Jᵀr sẽ thành: (JᵀJ + λI) p\* = -Jᵀr → đây chính là điều kiện 10.34a
>
>
>
> Còn 4.8b: λ(Δ - ||p||) = 0 cũng chính là 10.34b
>
>
>
> Còn 4.8c: Chính là vì B = JᵀJ, đã ⪰ 0, nên chỉ cần λ ≥ 0 thì B + λI đã tự động ⪰, nên không cần nêu ra điều kiện tương ứng với 4.8c nữa.
>
>
>
> ---
>
>
>
>
>
> Một điểm cần là rõ, là vì sao gs nói 10.33 ((JᵀJ + (λI)p = -Jᵀr) lại chỉ là normal equation của bài toán linear least-square 10.35: minimize over p {(1/2) square norm của Up + q với U = \[J; I√λ\] và q = \[r; 0\].
>
>
>
> Normal equation của bài toán least square minimize f(x) = (1/2) ||Ax - b||² thật ra chỉ chính là cái first order optimality condition ∇f(x) = 0 thôi có khỉ gì đâu.
>
>
>
> ∇f = (1/2) d/dx (Ax - b)ᵀ(Ax - b) =  (1/2) d/dx (xᵀAᵀ - bᵀ)(Ax - b)
>
>
>
> = (1/2) d/dx (xᵀAᵀAx - bᵀAx - xᵀAᵀb + bᵀb)
>
>
>
> = d/dx \[(1/2)xᵀAᵀAx - bᵀAx - xᵀAᵀb + (1/2)bᵀb)
>
>
>
> = d/dx \[(1/2)xᵀAᵀAx - bᵀAx + (1/2)bᵀb)
>
>
>
> = AᵀAx - Aᵀb
>
>
>
> Và first order optimality condition: AᵀAx - Aᵀb ⇔ AᵀAx = Aᵀb, đây chính là normal equation.
>
>
>
> Nên ở đây nếu ta thay A = \[J; I√λ\] và b = -\[r;0\] và x = p thì ta có:
>
>
>
> \[J; I√λ\]ᵀ\[J; I√λ\]p = -\[J; I√λ\]ᵀ\[r;0\]
>
>
>
> ⇔ \[JᵀJ + √λ (ITI) √λ\]p = -\[Jᵀr + √λ IT0\]
>
>
>
> ⇔ (JᵀJ + λI)p = -Jᵀr → chính là 10.33

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài phân tích của bạn rất sâu sắc, đặc biệt là phần chứng minh chi tiết việc phương trình (10.33) là phương trình chuẩn (normal equation) của bài toán bình phương tối thiểu (10.35). Cách bạn diễn giải và dẫn ra công thức là rất chính xác, thể hiện sự hiểu biết vững chắc về lý thuyết, mặc dù có thể làm rõ hơn một chút các bước trung gian khi lấy đạo hàm của biểu thức ||Ax - b||^2 để đạt độ chặt chẽ tuyệt đối.

**🔗 See also:** [Theorem 4.1 — statement and complementary slackness analysis](./40_trust_region_methods_outline_of_the_trust_region_approach.md#node-6p1mgzb)

<br>

<a id="node-gb1ww4r"></a>

###### LM implementation — method: root-finding Newton for parameter λ
<sub>Triển khai LM — phương pháp: tìm nghiệm Newton cho tham số λ</sub>

<p align="center"><kbd><img src="assets/i80shtmymeq.png" width="80%"></kbd></p>

> [!NOTE]
> Để hiểu đoạn này, ôn nhanh chút xíu về thuật toán giải bài toán này:
>
>
>
> Từ Lemma 10.2 (hay xa hơn là định lý 4.1) nói điều kiện cần và đủ để p\* làm nghiệm của bài toán minimize over p {m(p) = (1/2)pᵀBp + gᵀp + f} là tồn tại λ ≥ 0 thỏa (a) (B + λI)p\* = -g ; (b) λ(||p|| - Δ) = 0; (c) B + λI ⪰ 0 (c), sẽ dẫn ta đến cách giải bài toán subproblem đại ý như sau:
>
>
>
> p\* và λ phải thỏa (b) nên nếu ||p|| = Δ thì λ &gt; 0 và ngược lại nếu ||p|| khác Δ thì λ = 0.
>
>
>
> Nên đầu tiên thử λ = 0, xem B có ⪰ 0, và p = -B⁻¹ có ≤ Δ không, nếu thỏa thì chốt nghiệm.
>
>
>
> Nếu trường hợp trên không thỏa, thì (yêu cầu đặt ra là phải tìm) λ &gt; 0, và (B + λI)p\* = -g với ||p\*|| = Δ.
>
>
>
> Cách giải: Từ (B + λI)p = -g ⇒ p là hàm theo λ, kí hiệu p(λ). Và giải ||p(λ)|| = Δ tìm λ và ta sẽ giải bằng root finding Newton method: Bắt đầu từ λ0, thuật toán sẽ tuần tự tính λ mới, bao gồm các bước:
>
>
>
> Factorize B + λI thành RᵀR, giải RᵀR p = - g ra p và giải Rᵀq = p cho ra q. Từ đó ráp vào công thức tính λ mới. Các công thức này chỉ là xuất phát từ phương pháp root finding Newton, áp dụng cho bài toán 1/||p|| = 1/Δ, là phương trình tương đương ||p|| = Δ, nhưng thuận lợi hơn vì tránh được các trường hợp khiến hệ khó hội tụ.
>
>
>
> Cần nhấn mạnh rằng: Việc ta giải tìm λ sao cho ||p(λ)|| = Δ với (B + λI)p = -g bằng root finding Newton thực chất chính là lặp lại các bước Factor, tính p, tính q, tính λ mới và check điều kiện dừng nào đó.
>
>
>
> Một điểm có thể cần chú ý: Cần phải có cơ chế để đảm bảo λ sinh ra luôn &gt; -λ1 (gọi λ1 là λmin(B)) để đảm bảo bước factor thành công. Và vì đây là thuật toán iterative nên sẽ có điều kiện dừng nào đó khi đã tính được λ thỏa điều kiện ||p(λ)|| = Δ (có thể không bằng chính xác, nhưng ||p(λ)|| ≈ Δ để xấp xỉ tốt cũng được).
>
>
>
> Nói chung là tới đây sẽ có hai trường hợp.
>
>
>
> Trường hợp 1: Giải ra λ ok (từ thuật toán iterative ở trên)
>
>
>
> Trường hợp 2: Thuật toán iterative tìm λ bằng root finding không finish. Thì lúc này ta đã rơi vào the hard case. Tuy vậy, trong sách cũng không nói đầy đủ để biết khi nào thì ta sẽ biết cần tính theo the hard case, theo thảo luận, thì ta tạm hiểu là sẽ có cách để biết khi nào cần dừng thuật toán root finding và tính theo the hard case. Lúc này chỉ đơn giản là ta cho λ = -λ1, và đi giải tìm τ giúp ||p(-λ1) + τz|| = Δ với z là nullspace vector, theo công thức của phần the hard case.
>
>
>
> ---
>
>
>
> Quay lại nội dung của screenshot này. Tác giả nói cái vụ safeguard cho thuật toán trong trường hợp này sẽ dễ: Chỉ cần đảm bảo λ^(l) (ý nói λ tính trong chu trình root finding) dương là được. Có thể hiểu ý này, vì cái vụ safeguard đại ý là khi generate λ, phải check và có cơ chế can thiệp để khiến λ luôn &gt; -λ1 (- λmin(B)) vì như vậy B + λI mới ≻ 0 và từ đó việc factoring B + λI thành RᵀR mới thành công. Và lí do là B trong bài toán L-M = JᵀJ, vốn đã ⪰ 0, nên chỉ cần λ^(l) dương thì chắc chắc B + λ^(l)I ≻ 0.
>
>
>
>
>
> Rồi, cũng vì B có cấu trúc đặc biệt (=JᵀJ) nên ta không cần phải refactor B + λI từ đầu mỗi vòng lặp (của chu trình tìm λ). Mà thay vào đó, ta có thể dùng một kĩ thuật khác:
>
>
>
> \[R\_λ; 0\] = (Q\_λ)ᵀ \[J; (√λ)I\]
>
>
>
> Mình sẽ nói tiếp trong note sau, nhưng đại ý là: Bản chất của việc phân tách Cholesky đối với matrix B + λI mà ta muốn làm, cũng chỉ là tìm ra matrix R sao cho B + λI = RᵀR, hay kí hiệu (R\_λ)ᵀ(R\_λ) để ý nói kết quả này tương ứng với một λ cụ thể (vì trong chu trình lặp để tìm λ thỏa ||p(λ)|| = Δ thì mỗi bước ta sẽ đều phải factor B + λI)
>
>
>
> Thế thì ta có thể chỉ ra rằng, cái matrix R\_λ cần tìm nói trên, thực ra, cũng chính là matrix R\_λ trong kết qủa phân tách QR đối với matrix sau đây: A = \[J; (√λ)I\].
>
>
>
> Chính vì vậy, thay vì đi phân tách Cholesky matrix B + λI, ta có thể phân tách QR đối với matrix A này, để tìm ra R\_λ.
>
>
>
> Và nói thêm chút xíu về đại ý của phần sau như sau:
>
>
>
> Như đã nói, mỗi vòng lặp trong chu trình, ta sẽ đều phải làm việc phân tách này. Thế mà giả sử tại vòng lặp (5) thì A5 = \[J; (√λ5) I\] thì nó chỉ khác cái matrix A4 của vòng lặp trước đó, = \[J; (√λ4) I \] ở cái matrix khối (√λ4) I mà thôi.
>
>
>
> Do đó, nếu như cứ mỗi vòng lặp ta lại phải xách cái A mới chỉ khác cái cụm ở dưới đi phân tách QR thì phí quá. Thành ra người ta mới nghĩ cách để bớt phí.
>
>
>
> Và đại ý là có giải pháp sau đây:
>
>
>
> A có hai cục chồng lên nhau là J và (√λ)I với sự thay đổi sau mỗi vòng chỉ là λ, vậy thì ta sẽ đem tách QR đối với cục J trước. Giả sử gọi kết quả là J = Q \[R; 0\]. 
>
>
>
> Khi đó A = \[J; (√λ) I\] = \[ Q \[R; 0\]; (√λ) I \]
>
>
>
> và cái kết quả này đại ý là tương đương \[matrix trực giao\] \[R; 0; (√λ) I\]
>
>
>
> Và tới đây đã coi như sắp ra kết quả rồi: (vì nhớ không, mục đích chỉ là tìm ra R\_λ trong A = \[matrix trực giao Q\] \[R\_λ; 0\]
>
>
>
> Ta mới dùng một kĩ thuật gọi là Given, hiểu nôm na là, dùng một matrix X nào đó để có:
>
>
>
> \[matrix X\] \[R; 0; (√λ) I\] = \[R\_λ; 0; 0\]
>
>
>
> khi đó ta sẽ có được R\_λ.
>
>
>
> Trong sách, matrix X này chính là \[Q^\_λ\]ᵀ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, thể hiện sự hiểu biết sâu sắc và chính xác về mặt toán học lẫn thuật toán, đặc biệt là phần giải thích về Givens rotations và cơ chế safeguard. Điểm nhỏ cần lưu ý là thuật ngữ chính xác là phép xoay Givens (Givens rotations) chứ không phải Given.

**🔗 See also:** [Algorithm 4.1 — statement and step-acceptance mechanism](./40_trust_region_methods_outline_of_the_trust_region_approach.md#node-c4gu30d) · [Lemma 10.2 — statement: trust-region subproblem optimality conditions](#node-za3zjv6) · [The hard case — analysis when q₁ᵀg = 0](./43_trust_region_methods_iterative_solution_of_the_subproblem.md#node-ty435bj)

<br>

<a id="node-yf11h74"></a>

###### LM implementation — computation: QR factorization approach
<sub>Triển khai LM — tính toán: tiếp cận bằng phân tích QR</sub>

<p align="center"><kbd><img src="assets/5t6ozcj6qrw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bfsc0wwcwg.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, như đã nói sơ ở note trước về việc trong Levenberg-Marquardt, ta sẽ không cần dùng Cholesky factorization trong chu trình giải tìm λ theo root finding Newton method.
>
>
>
> (Active recall nhanh: L-M là cách ta giải bài toán minimize non-linear least square theo các tiếp cận Trust Region. Mà theo đó, thì thuật toán sẽ bao gồm việc lặp đi lặp lại chu trình tính bán kính tin cậy, và giải bài toán subproblem: minimize hàm xấp xỉ bậc hai của objective tại điểm đang đứng với ràng buộc là bước đi p có chuẩn không quá bán kính tin cậy. Và dựa vào 3 điều kiện tạm gọi tắt là Stationary, Complementary slackness, và "Bán xác định dương" - mà ta sẽ có thuật toán để giải bài toán subproblem bao gồm 2 bước: cho λ = 0 và kiểm tra tính bán xác định dương và chuẩn của p nhỏ hơn Δ. Hoặc λ sẽ dương và norm p phải bằng Δ, khi đó ta sẽ dùng chu trình root finding Newton để giải 1/||p(λ)|| = 1/Δ, vốn dĩ là bài toán tương đương của ||p(λ)|| = Δ, nhưng ổn định hơn. Và khi chu trình này không thành công trong việc tìm λ thỏa điều kiện, thì tức là ta đã rơi vào the hard case, khi đó ta sẽ cho λ = -λ1 (tức -λmin(B)), tìm nullspace vector z của matrix B, và theo công thức để tính τ khiến ||p(-λ1) + τz|| = Δ.
>
>
>
> Và trong chu trình root findind Newton để giải λ, ta sẽ làm các bước trong mỗi vòng lặp (cho đến khi hội tụ về λ là nghiệm của ||p(λ)|| = Δ:
>
>
>
> (Có thể chỉnh sửa để B + λ^(l)I xác định dương) → Cholesky factor B + λI thành (Rᵀ)R → .. → tính λ kế tiếp: λ^(l+1))
>
>
>
> Kết thúc active recall)
>
>
>
> Như vậy, với bức tranh toàn cảnh đó, ta sẽ hiểu là mỗi vòng lặp trong chu trình tính λ mới, ta sẽ đều phải Cholesky factor matrix B + λI.
>
>
>
> Tuy nhiên trong bài toán least square, với B = JᵀJ, thì ta có một đặc điểm đặc biệt:
>
>
>
> Đó là, nếu ta đi QR factor matrix A = \[J; (√λ)I\] để có: \[J; (√λ)I\] = Q\[R; 0\]. Thì cái matrix R này chính là matrix R khi ta Cholesky factor matrix JᵀJ + λI. Việc chứng minh không khó:
>
>
>
> AᵀA = \[J; (√λ)I\]ᵀ \[J; (√λ)I\] = \[Jᵀ, (√λ)I\] \[J; (√λ)I\] = JᵀJ + λI
>
>
>
> mà A = \[J; (√λ)I\] = Q\[R; 0\]
>
>
>
> ⇒ AᵀA = {Q\[R; 0\]}TQ\[R; 0\] = \[R; 0\]ᵀQᵀQ\[R; 0\] = \[Rᵀ, 0\] \[R; 0\] = RᵀR
>
>
>
> Vậy AᵀA = JᵀJ + λI = RᵀR. Và điều này cho thấy R trong A = Q\[R; 0\] cũng chính là R trong JᵀJ + λI = RᵀR.
>
>
>
> Đến đây ta sẽ gọi A là A\_λ để ám chỉ \[J, √λ\] với λ khác nhau. Và ta sẽ gọi R cần tìm (kết quả factor) là R\_λ
>
>
>
> Vậy thì câu chuyển tại mỗi vòng lặp của chu trình, thay vì Cholesky factor matrix JᵀJ + λI, ta sẽ QR factor matrix A\_λ = \[J, (√λ)I\].
>
>
>
> Tuy nhiên, với các λ khác nhau thì các A\_λ chỉ khác nhau cái block (√λ)I ở dưới. Do đó, có thể tiết kiệm chi phí tính toán hơn nữa bằng cách sau:
>
>
>
> QR factor cái cục J trước: J = Q_J \[R; 0\], chú ý, R này là R của QR factor của riêng thằng J, ta có thể gọi là R_J
>
>
>
> Khi đó A\_λ = \[Q_J\[R_J; 0\], (√λ)I\]
>
>
>
> Mục đích của QR factor matrix A\_λ là tách nó thành:
>
>
>
> A\_λ = \[matrix trực giao Q\_λ\] \[R\_λ; 0\].
>
>
>
> Nhân \[(Q_J)ᵀ, 0; 0, I\] vào bên phải matrix A\_λ = \[J; (√λ)I\]
>
>
>
> \[(Q_J)ᵀ, 0; 0, I\] A\_λ = \[(Q_J)ᵀ, 0; 0, I\] \[J; (√λ)I\]
>
>
>
> = \[(Q_J)ᵀJ; (√λ)I\]
>
>
>
> và vì J = (Q_J) \[R_J; 0\] nên (Q_J)ᵀJ = (Q_J)ᵀ(Q_J) \[R_J; 0\] = \[R_J; 0\]
>
>
>
> nên \[(Q_J)ᵀJ; (√λ)I\] = \[\[R_J; 0\]; (√λ)I\]
>
>
>
> = \[R_J; 0; (√λ)I\]
>
>
>
> Và như vậy chỉ việc nhân \[(Q_J)ᵀ, 0; 0, I\] vào bên phải matrix A\_λ ta đã có \[R_J; 0; (√λ)I\]
>
>
>
> Và bằng kĩ thuật gọi là Given Rotation, ta sẽ có \[R\_λ; 0\], là kết quả của QR factor matrix A\_λ: A\_λ = \[matrix trực giao Q\] \[R\_λ; 0\]
>
>
>
> ---
>
>
>
> Nói cách khác, thay vì chạy thuật toán QR factor đối với A\_λ (mà làm vậy thì chả có rẻ hơn tí nào so với việc chạy thuật toán Cholesky factor đối với JᵀJ + λI,) ta sẽ làm như sau:
>
>
>
> QR factor J để có Q_J và R_J.
>
>
>
> Hình thành matrix \[(Q_J)ᵀ, 0; 0, I\] và lấy nó với A\_λ, sẽ được kết quả \[R_J; 0; (√λ)I\]
>
>
>
> Chạy thuật toán Given, (rẻ), để từ \[R_J; 0; (√λ)I\] ta sẽ có được \[R\_λ; 0\] → đây chính là đã có R\_λ của Cholesky factor JᵀJ + λI = (R\_λ)ᵀ R\_λ nhưng rẻ hơn nhiều.
>
>
>
> Thế thì, cái thuật toán Given Rotation, thực chất chỉ là nhân một matrix trực giao khác, tức là:
>
>
>
> (Q^\_λ)ᵀ \[R_J; 0; (√λ)I\] = \[R\_λ; 0\]
>
>
>
> (mà cụ thể nó làm gì có thể nghiên cứu sau, chỉ cần hiểu sơ là nó biến \[R_J; 0; (√λ)I\] thông qua matrix (Q^\_λ)ᵀ, kết qủa ta được matrix tam giác \[R\_λ; 0\])
>
>
>
> ---
>
>
>
> Như vậy, tóm tắt lại, quá trình để có matrix R\_λ, kết quả của Cholesky factor matrix (B + λI) = (R\_λ)ᵀ R\_λ, thì ta QR factor matrix A\_λ = \[J; (√λ)I\] nhưng nhờ cấu trúc đặc biệt trong đó các matrix A\_λ chỉ khác nhau cái cục bên dưới, nên ta sẽ làm hai bước:
>
>
>
> i) Chạy chu trình QR factor J trước: J = Q_J \[R_J; 0\]
>
>
>
> iia) Hình thành matrix \[(Q_J)ᵀ, 0; 0, I\] và lấy nó với A\_λ, sẽ được kết quả \[R_J; 0; (√λ)I\]
>
>
>
> iib) Chạy thuật toán Given Rotation: Lấy Q^\_λ nhân với \[R_J; 0; (√λ)I\] để được \[R\_λ; 0\]
>
>
>
> Và gộp iia), iib) ta có:
>
>
>
> (Q^\_λ)ᵀ \[(Q_J)ᵀ, 0; 0, I\] A\_λ = \[R\_λ; 0\]
>
>
>
> ⇔ A\_λ = {(Q^\_λ)ᵀ \[(Q_J)ᵀ, 0; 0, I\]}T \[R\_λ; 0\]
>
>
>
> ⇒ matrix Q\_λ giúp QR factor A\_λ: A\_λ = Q\_λ \[R\_λ; 0\] chính là {Q^\_λ \[(Q_J)ᵀ, 0; 0, I\]}T
>
>
>
> Q\_λ = {(Q^\_λ)ᵀ \[(Q_J)ᵀ, 0; 0, I\]}T
>
>
>
> = \[(Q_J)ᵀ, 0; 0, I\]ᵀ ((Q^\_λ)ᵀ)ᵀ
>
>
>
> = \[Q_J, 0; 0, I\] Q^\_λ
>
>
>
> → Q\_λ = \[Q_J, 0; 0, I\] Q^\_λ

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú của bạn rất xuất sắc, giải thích rõ ràng tư duy toán học và lý do phương pháp kết hợp Householder và Givens giúp tối ưu hóa chi phí tính toán. Bạn chỉ cần lưu ý đính chính lỗi diễn đạt thành 'nhân vào bên trái' (thay vì bên phải) và viết đúng thuật ngữ phép biến đổi 'Givens'.

<br>

<a id="node-pbz00ng"></a>

###### LM implementation — extension: ellipsoidal trust region and scaling
<sub>Triển khai LM — mở rộng: vùng tin cậy ellipsoid và định cỡ</sub>

<p align="center"><kbd><img src="assets/spd3w870hm.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/42qjg6unylx.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý là nói về việc, bài toán least-square thường bị tính chất gọi là poorly scaled.
>
>
>
> Trong chap 4, ta đã bàn về nhược điểm của Trust Region method khi rơi vào trường hợp như vậy. Đại ý là, ví dụ như khi hàm số quá nhạy theo biến này nhưng ít nhạy theo biến khác. Ví dụ như hình dung ta có một hàm bậc hai hai biến, mà chỉ cần nhích chút xíu ở biến thứ nhất, hàm sẽ thay đổi rất nhanh, trong khi đó ở biến thứ hai thì ngược lại, hàm thay đổi rất chậm. Trong tình huống này, đại ý là, nếu ta dùng trust region hình tròn, với một bán kính nào đó, thì kiểu như ở hướng có độ nhạy cao thì trust region là quá rộng trong khi ở hướng còn lại thì lại quá hẹp. Nói chung dẫn đến là thuật toán không hiệu quả. Từ đó, người ta mới dùng matrix D, để thay vì dùng ràng buộc ||p|| ≤ Δ, thì nay dùng ràng buộc ||Dp|| ≤ Δ. Và với matrix D được chọn phù hợp, cái vùng tin cậy sẽ trở thành hình ellipse sao cho chiều dài của nó tương ứng với hướng ít nhạy và chiều ốm của nó ứng với hướng nhạy. Như vậy, cái hình dạng trust region này sẽ cho phép thuật toán tìm ra hướng p theo chiều ít nhạy - vốn dĩ sẽ là hướng đi tốt (vì đi theo hướng nhạy, thì thuật toán sẽ xảy ra tình trạng leo qua leo lại giữa hai bên vách đá, khiến chậm hội tụ về đáy)
>
>
>
> Vậy thì ở đây cũng vậy, bài toán subproblem sẽ dùng constraint ||Dk p|| ≤ Δk thay vì ||p|| ≤ Δk
>
>
>
> Khi đó điều kiện (B + λI) pLM = -g
>
>
>
> từ (JkᵀJk + λI) pLM_k = -Jkᵀrk 
>
>
>
> trở thành (JkᵀJk + λ Dk²) pLM_k = -Jkᵀrk 
>
>
>
> và nó tương đương bài toán
>
>
>
> minimize ||\[Jk; √λ Dk\]p + \[rk; 0\]||²
>
>
>
> Khúc dưới hiểu sơ sơ. Quay lại sau.

**🔗 See also:** [Scaling — elliptical trust region with diagonal matrix D](./45_trust_region_methods_other_enhancements.md#node-nzffto7)

<br>

<a id="node-9nrimbz"></a>

###### Large-scale problems — algorithm: CG-Steihaug with Gauss-Newton approximation
<sub>Bài toán quy mô lớn — thuật toán: CG-Steihaug với xấp xỉ Gauss-Newton</sub>

<p align="center"><kbd><img src="assets/kgz30pugc7r.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng là khi bài toán non-linear least square lớn, bắt buộc phải dùng CG, (gọi là CG Steihaug) và vài đặc điểm của least square cũng đem đến vài thuận lợi khi dùng CG.
>
>
>
> (nói chung gs cũng chỉ lướt sơ, muốn hiểu rõ phải đào sâu thêm khi thực hành)

<br>

<a id="node-mqcb3ri"></a>

###### LM convergence — overview: global and local convergence properties
<sub>Sự hội tụ LM — tổng quan: tính chất hội tụ toàn cục và cục bộ</sub>

<p align="center"><kbd><img src="assets/9cada89y3rk.png" width="80%"></kbd></p>

> [!NOTE]
> Bỏ qua, quay lại sau

<br>

<a id="node-ggaazzm"></a>

###### Large-residual problems — introduction: motivation and alternative methods
<sub>Bài toán phần dư lớn — mở đầu: động lực và các phương pháp thay thế</sub>

<p align="center"><kbd><img src="assets/it3wqofppq.png" width="80%"></kbd></p>

<br>

