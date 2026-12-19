# 16.2 Direct solution of KKT system

📊 **Progress:** `6` Notes | `16` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**6 note · 4 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Theorem 16.3 — Inertia of the KKT matrix** · Định lý 16.3 — Quán tính của ma trận KKT | |
| 1 | [Theorem 16.3 — inertia and indefiniteness of the KKT matrix](#node-2efo5ov)<br><sub>Định lý 16.3 — quán tính và tính không xác định của ma trận KKT</sub> | [▶ Video 1](https://www.youtube.com/watch?v=rqNag5i113c)<br><sub>Tại sao Z^T G Z được gọi là Reduced Hessian?</sub> |
| | **Factoring the full KKT system** · Phân tích toàn bộ hệ KKT | |
| 2 | [Full KKT factorization — LU factorization and its drawbacks](#node-6f6qfnq)<br><sub>Phân tích hệ KKT đầy đủ — phân tích LU và nhược điểm</sub> |  |
| 3 | [Full KKT factorization — symmetric indefinite factorization](#node-yspkro0)<br><sub>Phân tích hệ KKT đầy đủ — phân tích ma trận đối xứng không xác định</sub> |  |
| | **Schur-complement method** · Phương pháp phần bù Schur | |
| 4 | [Schur-complement method — block elimination and system derivation](#node-h3g4pek)<br><sub>Phương pháp phần bù Schur — phép khử khối và thiết lập hệ phương trình</sub> | [▶ Video 2](https://www.youtube.com/watch?v=4pAJlcx-stw)<br><sub>Schur-Complement Method</sub> |
| | **Null-space method** · Phương pháp không gian không | |
| 5 | [Null-space method — step decomposition using null-space basis](#node-ph9ro56)<br><sub>Phương pháp không gian không — phân tích bước tìm kiếm bằng cơ sở null-space</sub> | [▶ Video 3](https://youtu.be/otwKnGhj1vE) · [▶ Video 4](https://www.youtube.com/watch?v=pia4HYygkUo)<br><sub>Tại sao rank(AB) = rank(A) khi ma trận B khả nghịch?</sub><br><sub>Làm sao dùng phương pháp null-space để giải hệ KKT?</sub> |
| 6 | [Null-space method — example 16.3 and comparison of methods](#node-9ex7ukk)<br><sub>Phương pháp không gian không — ví dụ 16.3 và so sánh các phương pháp</sub> |  |

---

<a id="node-bstsx53"></a>

<br>

<a id="node-2efo5ov"></a>

## Theorem 16.3 — inertia and indefiniteness of the KKT matrix
<sub>Định lý 16.3 — quán tính và tính không xác định của ma trận KKT</sub>

> ▶ **Video 1/4** bắt đầu ở note này (note 1/6) · [Video 2 ↓](#node-h3g4pek) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/jmhwjlkw2f.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1ys79wd7bdk.png" width="80%"></kbd></p>

> [!NOTE]
> Qua đây ta sẽ học về một phương pháp hiệu quả để giải hệ KKT (nhắc nhanh: Là hệ phản ánh KKT conditions, điều kiện cần bậc nhất, mà nếu có thể yếu tố reduced Hessian ZᵀGZ xác định dương thì nghiệm của hệ cũng là nghiệm duy nhất và cũng sẽ thỏa điều kiện đủ bậc hai để trở thành nghiệm duy nhất của bài toán QP luôn, do đó nếu có các yếu tố đó, giải hệ sẽ có ngay nghiệm bài toán QP).
>
>
>
> Thế thì đầu tiên là một theorem nói rằng: Nếu matrix A (m × n), m ≥ 1 full row rank thì matrix KKT indefinite.
>
>
>
> Theorem đại khái là nói inertia(K) = inertia(reduced Hessian) + (m, m, 0)
>
>
>
> Nên nếu reduced Hessian xác định dương, mà nó là matrix có kích thước n-m × n-m, nên sẽ có n-m trị riêng dương, inertia = (n-m,0,0). Kết quả là K sẽ có inertia = (n, m, 0), mà có trị riêng cả âm cả dương thì tức là K không xác định.
>
>
>
> Nói thêm tí về reduced Hessian: ZᵀGZ:
>
>
>
> Ta biết G là Hessian của objective. Vì sao ZᵀGZ gọi là reduced Hessian?
>
>
>
> QP: minimize f(x) = (1/2) xᵀGx + cᵀx s.t Ax = b (A full rank, rank = m)
>
>
>
> ∇²f(x) = G: Hessian
>
>
>
> Lấy ví dụ x = \[x1, x2\]ᵀ là R² vector:
>
>
>
> ∇f(x) = \[∂f/∂x1, ∂f/∂x2\]ᵀ = \[độ dốc theo phương x1, độ dốc theo phương x2\]
>
>
>
> = \[slop x1, slope x2\]
>
>
>
> ∇²f(x) = \[∂²f/∂x1², ∂²f/∂x1x2; ∂²f/∂x1x2, ∂²f/∂x2²\]
>
>
>
> = \[curvature x1, curvature x1x2; curvature x2x1, curvature x2\]
>
>
>
> Xét dᵀ∇²f(x)d, hay \[d1,d2\]ᵀ\[∂²f/∂x1², ∂²f/∂x1x2; ∂²f/∂x1x2, ∂²f/∂x2²\]\[d1,d2\]
>
>
>
> = \[d1, d2\]\[∂²f/∂x1² d1 + ∂²f/∂x1x2 d2; ∂²f/∂x1x2 d1 + ∂²f/∂x2² d2\]
>
>
>
> = \[d1, d2\]\[cur_x1 d1 + cur_x1x2 d2; cur_x2x1 d1 + cur_x2 d2\]
>
>
>
> = cur_x1 d1² + cur_x1x2 d1d2 + cur_x2x1 d1d2 + cur_x2 d2²
>
>
>
> d = (1,0): dᵀ∇²f(x)d = cur_x1: độ cong tại theo phương x1 tại x
>
>
>
> d = (0,1): dᵀ∇²f(x)d = cur_x2: độ cong tại theo phương x2 tại x
>
>
>
> d = (1,1): dᵀ∇²f(x)d = cur_x1 + 2 curx1x2 + cur_x2: độ cong tại theo phương x1 & x2 tại x.
>
>
>
> ---
>
>
>
> Vậy thì giờ xét matrix G' = ZᵀGZ:
>
>
>
> Vì Z là matrix có các cột là basis của nullspace N(A) nên: d = Zu luôn là vector thuộc N(A) với mọi u bất kì.
>
>
>
> Điều này có nghĩa là, với u bất kì, uᵀ(ZᵀGZ)u sẽ sẽ luôn cho thông tin độ cong theo hướng nullspace vector d = Zu, ta không thể có thông tin độ cong theo hướng khác.
>
>
>
> Ví dụ như ở đây để dễ hình dung, giả sử ta có matrix A = \[1,1; 2,2\] (chỉ là minh họa để dễ hình dung nullspace, còn theorem thì A phải full row rank) basis C(Aᵀ) = {(1,1)ᵀ}, basis N(A) = {(1,-1)ᵀ}
>
>
>
> Khi đó Z = (1,-1)ᵀ (matrix có 1 cột)
>
>
>
> với mọi d, Zu ví dụ u = 2, 2Z sẽ là vector trong nullspace, và (2Z)ᵀG(2Z) sẽ cho ra thông tin độ cong theo hướng vector (2,-2).
>
>
>
> Chính vì vậy, chữ reduce hiểu như là: Ta giảm từ matrix G cho phép có thông tin độ cong trong không gian biến số ban đầu: R², dimension = 2, xuống còn chỉ cho thông tin độ con trong nullspace: N(A), dimension = 1.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=rqNag5i113c)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, không chỉ nắm đúng định lý về inertia của ma trận KKT mà còn xây dựng trực giác hình học rất chuẩn xác về reduced Hessian và không gian nullspace.
>
> **✓ Strengths**
> - Hiểu và diễn giải chính xác công thức định lý 16.3: inertia(K) = inertia(ZᵀGZ) + (m, m, 0) và hệ quả khi ZᵀGZ xác định dương thì inertia(K) = (n, m, 0).
> - Trực giác về reduced Hessian rất rõ ràng: giải thích cặn kẽ vì sao phép chiếu ZᵀGZ tương đương với việc thu hẹp thông tin độ cong về các hướng khả dĩ trong nullspace N(A).
> - Có ý thức phản biện tốt khi tự lưu ý rằng ví dụ minh họa nullspace không thỏa điều kiện full row rank của định lý.
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ tối ưu hóa, các vector d = Zu trong N(A) còn được gọi là các hướng khả dĩ (feasible directions) đối với ràng buộc đẳng thức tuyến tính Ax = b, do A(x + d) = Ax + Ad = b + 0 = b.
> - Một lỗi chính tả nhỏ không ảnh hưởng bản chất: 'độ con trong nullspace' (độ cong) và 'slop x1' (slope).

<br>

<a id="node-6f6qfnq"></a>

### Full KKT factorization — LU factorization and its drawbacks
<sub>Phân tích hệ KKT đầy đủ — phân tích LU và nhược điểm</sub>

<p align="center"><kbd><img src="assets/vhx7zodxyy.png" width="80%"></kbd></p>

> [!NOTE]
> Một cách làm để giải hệ KKT là: factor matrix thành tích matrix tam giác rồi backsub.
>
>
>
> Vì KKT là là matrix không xác định, nên không dùng Cholesky factorization (vì đòi hỏi xác định dương)
>
>
>
> Hoặc khử Gauss (với pivoting): Đưa matrix K về dạng U: Khi đó hệ KKT sẽ trở thành giải hệ LUx=Py: Giải Lu=Py rồi giải Ux = u là hai hệ phương trình mà matrix hệ số là tam giác, việc giải chỉ là thế: forward-substitution và backward-substitution.
>
>
>
> Có điều nếu dùng khử Gauss, ta sẽ bỏ lãng phí việc K là matrix đối xứng, ý nói, có thể dùng cách khử Gauss, nhưng có thể có cách khác tốt hơn

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chính xác, hiểu rõ bản chất của việc phân tích ma trận tam giác, lý do không dùng được Cholesky và nhược điểm bỏ qua tính đối xứng của phép khử Gauss.
>
> **✓ Strengths**
> - Hiểu chính xác điều kiện áp dụng Cholesky (đòi hỏi xác định dương) và lý do ma trận KKT không thỏa mãn (không xác định / indefinite).
> - Trình bày chuẩn xác quy trình giải hệ phương trình thông qua phân tích LU có pivoting kết hợp forward/backward substitution.
> - Nắm rõ nhược điểm chính của việc khử Gauss thông thường đối với hệ KKT là không tận dụng được tính đối xứng của ma trận.
>
> **💡 Deeper notes**
> - Để vừa giải quyết tính không xác định (indefiniteness) vừa tận dụng tính đối xứng, phương pháp phổ biến trong thực tế là phân tích đối xứng không xác định (symmetric indefinite factorization, dạng LDL^T với pivoting kiểu Bunch-Parlett hoặc Bunch-Kaufman).

<br>

<a id="node-yspkro0"></a>

#### Full KKT factorization — symmetric indefinite factorization
<sub>Phân tích hệ KKT đầy đủ — phân tích ma trận đối xứng không xác định</sub>

<p align="center"><kbd><img src="assets/rf5uxfmonb.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/20rknu10zpx.png" width="80%"></kbd></p>

> [!NOTE]
> Cách làm hiệu quả hơn là dùng symmetric indefinite factorization.
>
>
>
> ---
>
>
>
> Ôn nhanh KKT system:
>
>
>
> minimize_x: (1/2)xᵀGx + cᵀx s.t Ax = b
>
>
>
> Lagrangian: L(x, λ) = (1/2)xᵀGx + cᵀx - λᵀ(Ax - b)
>
>
>
> Stationary conditions: ∇\_x L(x, λ) = 0
>
>
>
> ⇔ Gx + c - Aᵀλ = 0
>
>
>
> Thay x = x0 + p: G(x0 + p) + c - Aᵀλ = 0 ⇔ Gp - Aᵀλ = -Gx0 - c
>
>
>
> ⇔ Gp - Aᵀλ = -g0 (g(x) = Gx + c), g0 = g(x0), chính là ∇φ(x0))
>
>
>
> ⇔ G(-p) + Aᵀλ = g0
>
>
>
> Và Ax = b ⇔ Ax0 + Ap = b ⇔ Ap + 0λ = -Ax0+b ⇔ Ap + 0λ = -r0
>
>
>
> với r0 = r(x0) = Ax0 - b
>
>
>
> ⇔ A(-p) + 0λ = r0
>
>
>
> nên hệ KKT là: G(-p) + Aᵀλ = g0; A(-p) + 0λ = r0
>
>
>
> thể hiện bởi \[G, Aᵀ; A, 0\] \[-p, λ\]ᵀ = \[g0, r0\] (trong sách là \[g, h\]
>
>
>
> matrix KKT là \[G, Aᵀ; A, 0\]
>
>
>
> ---
>
>
>
> Hệ cần giải: K\[-p; λ\*\] = \[g; h\]
>
>
>
> đặt z = \[-p; λ\*\], ta có Kz = \[g; h\] (1)
>
>
>
> Bước 1 Factor K: Pᵀ K P = L B Lᵀ
>
>
>
> ⇔ K = P L B Lᵀ Pᵀ
>
>
>
> (1) ⇔ (P L B Lᵀ Pᵀ) z = \[g; h\]
>
>
>
> ⇔ L B Lᵀ Pᵀ z = Pᵀ\[g; h\]
>
>
>
> Bước 2 solve:
>
>
>
> Giải: Ly = Pᵀ\[g; h\] → giải hệ matrix tam giác dưới bằng backsolve ra y
>
>
>
> Giải: B ẑ = y → giải hệ với matrix khối B, ra ẑ
>
>
>
> Giải Lᵀz̄ = ẑ → giải hệ matrix tam giác trên ra z̄  
>
>
>
> Giải Pᵀz = z̄ ⇔ z = P z̄
>
>
>
> Trong quá trình trên nhân với P (trong bước Pᵀ\[g; h\], hay P z̄) chỉ là đổi chỗ phần tử vector, nên không tốn gì.
>
>
>
> B ẑ = y với B là block diagonal matrix các block 1 × 1, 2 × 2 nên cũng ko tốn kém lắm.
>
>
>
> Chỉ có bước Ly = Pᵀ\[g; h\], là giải hệ với matrix tam giác dưới,
>
>
>
> và Lᵀ z̄ = ẑ là hệ tam giác trên
>
>
>
> cả hai lần lượt là quá trình forward / backward substitution, tốn kém hơn.
>
>
>
> Nói chung , cách làm này tương đối là hiệu quả với nhiều bài toán.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu rõ bản chất đại số tuyến tính đằng sau thuật toán. Bạn thậm chí còn chuẩn hóa lại hệ ký hiệu biến trung gian một cách mạch lạc và chính xác hơn cả ký hiệu hơi luộm thuộm trong sách gốc.
>
> **✓ Strengths**
> - Tự suy dẫn lại hệ KKT từ bài toán QP có ràng buộc đẳng thức để làm rõ nguồn gốc vector vế phải [g; h] và vector ẩn [-p; λ*].
> - Thiết lập lại các bước thế xuôi/ngược (forward/backward substitution) bằng biến trung gian rất logic, khắc phục sự nhập nhằng ký hiệu trong tài liệu gốc.
> - Nắm chuẩn chi phí tính toán tương đối của từng bước: hoán vị P và giải hệ khối B là rất rẻ, các bước thế tam giác L và Lᵀ tốn kém hơn nhưng vẫn rẻ hơn bước phân tích ban đầu.
>
> **💡 Deeper notes**
> - Tính đối xứng của K giúp phân tích LBLᵀ chỉ tốn khoảng một nửa chi phí tính toán so với phép khử Gauss (LU factorization) thông thường.
> - Vai trò kép của ma trận hoán vị P là vừa đảm bảo ổn định số học (numerical stability), vừa duy trì độ thưa (sparsity). Khi các heuristic chọn P không giữ được độ thưa, hiện tượng fill-in sẽ làm L bị đặc (dense), dẫn đến chi phí tăng cao.

**🔗 See also:** [KKT system — matrix formulation](./161_equality_constrained_quadratic_programs.md#node-feah6f9) · [Augmented System Approach](./163_iterative_method_solve_kkt_system.md#node-nix77j5)

<br>

<a id="node-h3g4pek"></a>

##### Schur-complement method — block elimination and system derivation
<sub>Phương pháp phần bù Schur — phép khử khối và thiết lập hệ phương trình</sub>

> ▶ **Video 2/4** bắt đầu ở note này (note 4/6) · [↑ Video 1](#node-2efo5ov) · [Video 3 ↓](#node-ph9ro56) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/mhx9jxv9hlj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/byolgubazga.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9brq6t96iyr.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/p31bi0a3b5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/o7t97im0ssh.png" width="80%"></kbd></p>

> [!NOTE]
> Gặp lại một cái đã thấy trong Boyd:
>
>
>
> Cái này nhìn vậy chứ đơn giản thôi:
>
>
>
> Ta đang muốn giải: \[G, Aᵀ; A, 0\]\[-p; λ\] = \[g, h\]
>
>
>
> ---
>
>
>
> (Ôn nhanh: Objective: (1/2) xᵀGx + cᵀx s.t Ax = b. L(x, λ) = (1/2) xᵀGx + cᵀx - λᵀ(Ax - b).
>
>
>
> Stationary condition:
>
>
>
> ∇\_x L = 0 ⇔ GBx\* + c - Aᵀλ = 0 ⇔ Gx\* - Aᵀλ = -c ⇔ Gx + Gp - Aᵀλ = -c
>
>
>
> ⇔ Gp - Aᵀλ = -c-Gx ⇔ G(-p) + Aᵀλ = Gx+c (1)
>
>
>
> Và Ax\* = b ⇔ Ax + Ap = b ⇔ Ap = b-Ax ⇔ A(-p) = Ax-b (2).
>
>
>
> Từ (1),(2): ta có hệ KKT, với g = Gx + c, h = Ax - b.)
>
>
>
> ---
>
>
>
> Thế thì nếu G xác định dương, có thể giải theo kiểu sau: Về cơ bản ý tưởng chỉ y chang như có hệ hai phương trình hai ẩn, ta khử hệ số để giải, mà cái này cũng chính là khử Gauss, nên có thể nói đây là khử Gauss với matrix khối.
>
>
>
> \[G, Aᵀ; A, 0\]\[-p; λ\] = \[g, h\]
>
>
>
> "Khử K21": Thay hàng 2 bằng: Hàng 2 - AG⁻¹ × Hàng 1 (trở thành \[A, AG⁻¹Aᵀ\]) → trở thành \[0, -AG⁻¹Aᵀ\].
>
>
>
> Và đơn giản là cái -AG⁻¹Aᵀ này được gọi là Schur complement của G.
>
>
>
> Có thể thấy để làm vậy G phải khả nghịch.
>
>
>
> Khi đó về cơ bản ta đã đưa K về dạng "U" (matrix tam giác trên giống như khử Gauss đưa A về row echelon form U vậy)
>
>
>
> Đương nhiên ở "bên kia" cũng trở thành h - AG⁻¹g để hệ phương trình cần giải là:
>
>
>
> \[G, Aᵀ; 0, -AG⁻¹Aᵀ\] \[-p; λ\] = \[g; h - AG⁻¹g\]
>
>
>
> Ta sẽ làm động tác tương tự như back substitution: Tính λ và thế ngược vào phương trình trên để có p (trong sách gọi là backsolve)
>
>
>
> Tức là giải phương trình hai để có λ: -AG⁻¹Aᵀ λ = h - AG⁻¹g
>
> ⇔ AG⁻¹Aᵀλ = AG⁻¹g - h
>
>
>
> Giải ra λ\* thì thế vào tính ra p: G(-p) + Aᵀλ\* = g ⇔ Gp = Aᵀλ\* - g.
>
>
>
> ---
>
>
>
> Nói chung là y như giải hệ bằng khử Gauss.
>
>
>
> Và cái này sẽ hữu ích khi G well condition,hoặc dễ invert (để tính G⁻¹ không tốn kém)
>
>
>
> Hoặc biết G⁻¹ một cách tường minh rồi, giống như chap 6 học quasi Newton đã biết có vụ này.
>
>
>
> Hoặc số ràng buộc đẳng thức nhỏ

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=4pAJlcx-stw)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu bản chất sâu sắc khi liên hệ phương pháp phần bù Schur với phép khử Gauss trên ma trận khối và kỹ thuật thế ngược (backsolve). Các bước biến đổi KKT đều hoàn toàn chính xác.
>
> **✓ Strengths**
> - Tự dẫn xuất lại hệ KKT từ bài toán QP một cách rất rõ ràng và chuẩn xác theo biến ẩn p.
> - Nắm đúng bản chất đại số tuyến tính: phương pháp Schur-complement chính là phép khử Gauss trên khối ma trận (block Gaussian elimination).
> - Tóm tắt chuẩn xác các trường hợp thực tế mà phương pháp này phát huy hiệu quả cao nhất (G dễ đảo, Quasi-Newton, số ràng buộc m nhỏ).
>
> **💡 Deeper notes**
> - Quy ước dấu của Schur complement: Trong đại số tuyến tính nói chung, phần bù Schur của khối G trong ma trận K là 0 - A G⁻¹ Aᵀ = -A G⁻¹ Aᵀ (đúng như bạn viết). Tuy nhiên trong sách Nocedal & Wright, tác giả gọi trực tiếp ma trận đối xứng xác định dương A G⁻¹ Aᵀ là phần bù Schur (bỏ dấu trừ) để tiện giải hệ đối xứng xác định dương.
> - Điều kiện khả nghịch của hệ Schur: Để ma trận A G⁻¹ Aᵀ thực sự đối xứng xác định dương (và khả nghịch), ngoài điều kiện G xác định dương, cần thêm giả thiết A có đủ hạng hàng (full row rank - các ràng buộc độc lập tuyến tính).

<br>

<a id="node-ph9ro56"></a>

###### Null-space method — step decomposition using null-space basis
<sub>Phương pháp không gian không — phân tích bước tìm kiếm bằng cơ sở null-space</sub>

> ▶ **Video 3–4/4** bắt đầu ở note này (note 5/6) · [↑ Video 2](#node-h3g4pek) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/drsohijcx4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6x9c7agsodv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wbpev76x61e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/u8i4dh9xd4.png" width="80%"></kbd></p>

> [!NOTE]
> Để hiểu đoạn này cần recall lại: p luôn có thể thể thể hiện bởi = Y py + Z pz với Y là matrix bất kì nào giúp \[Y|Z\] là non-singular (do tạo basis của Rⁿ)
>
>
>
> Có nghĩa là, nếu ta kiếm được matrix Y như vậy, và Z là nullspace basis matrix, thì có thể thay p trong hệ KKT bởi = Y py + Z pz. Từ đó đi giải py và pz.
>
>
>
> Trước tiên nên ôn lại cách thử reduced (variable elimination) này:
>
>
>
> bài toán minimize f(x) s.t Ax = b
>
>
>
> A full row rank, tìm được Y sao cho \[Y|Z\] non-singular với Z là nullspace basis matrix
>
>
>
> Do các cột của \[Y|Z\] sẽ tạo basis của Rⁿ nên mọi x ∈ Rⁿ đều thể hiện bởi \[Y|Z\] \[x_y; x_z\] = Y x_y + Z x_z.
>
>
>
> Cho x thỏa Ax = b, ta có A(Y x_y + Z x_z) = b ⇔ AY x_y + AZ x_z = b
>
>
>
> ⇔ AY x_y = b (do AZ x_z = 0)
>
>
>
> ⇔ x_y = (AY)⁻¹ b (do AY là matrix rank m, size m × m nên non-singular. Và lí do là vì \[AY|0\] = A\[Y|Z\], là matrix rank m (A) nhân matrix non singular \[Y|Z\] nên vẫn ra rank m, mà A\[Y|Z\] = \[AY|0\], nên cái này rank m thì AY phải rank m)
>
>
>
> Từ đó x = Y (AY)⁻¹ b + Z x_z sẽ luôn feasible, giúp chuyển bài toán về minimize_x_z f(Y (AY)⁻¹ b + Z x_z)
>
>
>
> ---
>
>
>
> Vậy ở đây: nếu có matrix Y sao cho \[Y|Z\] non singular. Thì p, là Rⁿ vector (do p = x\* - x) cũng sẽ luôn thể hiện bởi bộ basis này: p = Y p_y + Z p_z. Lắp vào 16.5 (hệ KKT):
>
>
>
> G(-Y p_y - Z p_z) + Aᵀ λ\* = g (phương trình 1)
>
>
>
> A(-Y p_y - Z p_z) = h (phương trình 2)
>
>
>
> ⇔ -AY p_y - AZ p_z = h
>
>
>
> ⇔ -AY p_y = h
>
>
>
> ⇔ p_y = -(AY)⁻¹h (như giải thích ở trên AY non-singular)
>
>
>
> Thế vô 16.5 phương trình 1:
>
>
>
> G(-Y p_y - Z p_z) + Aᵀ λ\* = g
>
>
>
> ⇔ -GY p_y - GZ p_z + Aᵀ λ\* = g
>
>
>
> ⇔ -ZᵀGY p_y - ZᵀGZ p_z + ZᵀAᵀ λ\* = Zᵀg (nhân hai vế cho Zᵀ)
>
>
>
> ⇔ -ZᵀGY p_y - Zᵀg = ZᵀGZ p_z
>
>
>
> Giải hệ này dùng Cholesky factor matrix ZᵀGZ, vì nó xác định dương (vì sao? vì đây là assumption - tức là giả định ta có cái này thì sẽ xài nullspace method) để gỉaỉ ra p_z.
>
>
>
> Từ đó, ta đã có p_y và p_z. nên tính ra p = Y x_y + Z x_z
>
>
>
> ---
>
>
>
> Cuối cùng,  khi đã có p\*
>
>
>
>  với phương trình 1: G(-p\*) + Aᵀ λ\* = g, nhân hai vế cho Yᵀ:
>
>
>
> \-YᵀGp\* + YᵀAᵀ λ\* = Yᵀg
>
>
>
> ⇔ YᵀAᵀ λ\* = Yᵀg + YᵀGp\*
>
>
>
> giải ra λ\*. 
>
>
>
>
>
> ---
>
>
>
> Vì sao A \[Y|Z\] thì rank vẫn = m. Nhân matrix full rank không đổi rank?
>
>
>
> Tổng quát hơn, ôn bài toán đại số tuýến tính: Vì sao rank (AB) = rank A nếu B full rank (non-singular / invertible)?
>
>
>
> B full rank (non-singular / invertible) , tức B⁻¹ tồn tại.
>
>
>
> ABB⁻¹ = A
>
>
>
> C(AB) ⊆ C(A): u ∈ C(AB) ⇒ u = Σi α (AB)i = Σi α (Σj bij Aj) = Σi,j αbij Aj ⇒ u ∈ C(A)
>
>
>
> C(ABB⁻¹) ⊆ C(AB) ⇔ C(A) ⊆ C(AB): Chứng minh hoàn toàn tương tự.
>
>
>
> Vậy C(AB) ≡ C(A). nên rank AB = rank A. 
>
>
>
> ---

📹 Video 1: [Tại sao rank(AB) = rank(A) khi ma trận B khả nghịch?](https://youtu.be/otwKnGhj1vE)

📹 Video 2: [Làm sao dùng phương pháp null-space để giải hệ KKT?](https://www.youtube.com/watch?v=pia4HYygkUo)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, nắm vững bản chất việc phân rã không gian qua ma trận cơ sở [Y|Z] và tự chứng minh chặt chẽ bổ đề đại số tuyến tính rank(AB) = rank(A) khi B khả nghịch.
>
> **✓ Strengths**
> - Hiểu chính xác cơ chế biểu diễn vector p thông qua cơ sở kết hợp của không gian con triệt tiêu và phần bù [Y|Z].
> - Chứng minh đúng đắn và súc tích tính bất biến của rank khi nhân với ma trận khả nghịch thông qua quan hệ không gian cột C(AB) = C(A).
>
> **💡 Deeper notes**
> - Từ rank(A[Y | Z]) = rank([AY | 0]) = m, do phần bù là ma trận 0 kích thước m × (n-m), ta suy ra trực tiếp ma trận vuông AY (kích thước m × m) có đúng rank m, chứng minh AY khả nghịch.

**🔗 See also:** [KKT system — matrix formulation](./161_equality_constrained_quadratic_programs.md#node-feah6f9) · [General reduction — null space decomposition of feasible points](./153_elimination_of_variables.md#node-oyz2ue4)

<br>

<a id="node-9ex7ukk"></a>

###### Null-space method — example 16.3 and comparison of methods
<sub>Phương pháp không gian không — ví dụ 16.3 và so sánh các phương pháp</sub>

<p align="center"><kbd><img src="assets/e4lhqftz9vo.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/z5o8sdawh0e.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng là một ví dụ và vài nhận định về lợi hại của hai phương pháp nullspace so với Schur complement.
>
>
>
> Nullspace nhìn chung là hiệu quả nếu n-m nhỏ (đồng nghĩa rank của A cao)
>
>
>
> Tuy nhiên nhược điểm của nó là phải có matrix nullspace basis Z, mà nếu A lớn và thưa thì tính ra Z có thể rất tốn kém.
>
>
>
> Tiếp cũng khó có quy tắc nào để kết luận hai phương pháp cái nào tốt hơn.
>
>
>
> Nhưng nhìn chung khi G xác định dương và việc tính A G⁻¹ Aᵀ không quá tốn thì prefer Schur Complement, còn lại thì prefer nullspace method.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chuẩn xác các ý cốt lõi từ sách về việc so sánh ưu nhược điểm giữa phương pháp null-space và Schur-complement.
>
> **✓ Strengths**
> - Nắm rất đúng điều kiện phương pháp null-space hiệu quả khi số bậc tự do n - m nhỏ.
> - Tóm tắt chuẩn xác tiêu chí ưu tiên Schur-complement khi G xác định dương và A G⁻¹ Aᵀ tính toán khả thi/rẻ.
>
> **💡 Deeper notes**
> - Một nhược điểm quan trọng khác của phương pháp null-space được nhắc trong giáo trình là ma trận Z không duy nhất; nếu không chọn Z có các cột trực chuẩn (orthonormal) thì bài toán rút gọn Z^T G Z có thể rơi vào tình trạng xấu điều kiện (ill-conditioned).

<br>

