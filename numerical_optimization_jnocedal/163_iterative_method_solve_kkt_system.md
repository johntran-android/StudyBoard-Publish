# 16.3 Iterative method solve KKT system

📊 **Progress:** `6` Notes | `19` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**6 note · 4 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Section 16.3 — Iterative solution of the KKT system** · Mục 16.3 — Phương pháp lặp giải hệ KKT | |
| 1 | [Section 16.3 — motivation: indefinite KKT matrix and iterative approaches](#node-fyrr63y)<br><sub>Mục 16.3 — động lực: tính không xác định dương của hệ KKT và hướng tiếp cận</sub> |  |
| | **CG applied to the reduced system** · Áp dụng CG cho hệ thu gọn | |
| 2 | [Reduced CG — derivation: null-space formulation for x_z](#node-3dvcjcc)<br><sub>CG hệ thu gọn — thiết lập: biểu diễn bài toán theo không gian hạt nhân cho x_z</sub> | [▶ Video 1](https://www.youtube.com/watch?v=tsJJKkj2SoU)<br><sub>Làm sao dùng thuật toán CG giải hệ thu gọn của QP?</sub> |
| 3 | [The Projected CG Method](#node-jo0nhtl) | [▶ Video 2](https://www.youtube.com/watch?v=5bPRwGjoTIs)<br><sub>Làm sao projected CG tìm x mà không cần ma trận Z?</sub> |
| 4 | [Properties of Algorithm 16.2](#node-v2r666w) |  |
| 5 | [Normal Equations Projection Approach](#node-9cs67rr) | [▶ Video 3](https://www.youtube.com/watch?v=KLadjw4g5PM)<br><sub>Làm sao cập nhật vector g mà không cần ma trận Z?</sub> |
| 6 | [Augmented System Approach](#node-nix77j5) | [▶ Video 4](https://www.youtube.com/watch?v=tXpG4aCe6wE)<br><sub>Làm sao cập nhật vectơ g mà không cần ma trận Z?</sub> |

---

<a id="node-6st1h4j"></a>

<br>

<a id="node-fyrr63y"></a>

## Section 16.3 — motivation: indefinite KKT matrix and iterative approaches
<sub>Mục 16.3 — động lực: tính không xác định dương của hệ KKT và hướng tiếp cận</sub>

<p align="center"><kbd><img src="assets/wosfmfrflbc.png" width="80%"></kbd></p>

> [!NOTE]
> Phần này đại ý là ta sẽ nói về việc dùng thuật toán tối ưu để giải hệ KKT.
>
>
>
> Tác giả cho biết thuật toán CG đã học ở 5.1 không phù hợp để giải hệ KKT, lí do là vì hệ này có thể không xác định dương (như đã biết CG giải hệ Ax = b quy mô lớn với A xác định dương)
>
>
>
> Các giải pháp tốt hơn (nếu muốn giải hệ KKT theo iterative solution) là Krylov methods. Còn ở đây ta sẽ nói về việc dùng CG để giải hệ reduced KKT

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác ý chính của đoạn văn: CG tiêu chuẩn không dùng trực tiếp cho toàn bộ hệ KKT vì tính không xác định dương, và giải pháp là dùng Krylov methods hoặc áp dụng CG cho hệ rút gọn (reduced system).
>
> **✓ Strengths**
> - Hiểu chính xác lý do CG tiêu chuẩn không áp dụng trực tiếp được cho toàn bộ hệ KKT (hệ có tính không xác định dương).
> - Nắm đúng định hướng giải quyết: sử dụng các phương pháp Krylov cho hệ tổng quát hoặc áp dụng CG lên hệ rút gọn từ không gian null (reduced system).
>
> **💡 Deeper notes**
> - Về mặt thuật ngữ, iterative methods ở đây là các phương pháp lặp giải hệ phương trình tuyến tính (như Krylov subspaces, GMRES, QMR, LSQR), dù CG có thể diễn giải dưới dạng tối ưu hàm bậc hai.
> - Điều kiện tiên quyết để áp dụng CG lên hệ rút gọn là ma trận rút gọn Hessian $Z^T G Z$ phải xác định dương (positive definite).

<br>

<a id="node-3dvcjcc"></a>

### Reduced CG — derivation: null-space formulation for x_z
<sub>CG hệ thu gọn — thiết lập: biểu diễn bài toán theo không gian hạt nhân cho x_z</sub>

> ▶ **Video 1/4** bắt đầu ở note này (note 2/6) · [Video 2 ↓](#node-jo0nhtl) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/3eyrevo0caa.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/tlpfc7qym5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iar5zl7tkl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/az257uzapdf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1b909xqzchs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/pxgs1beezr.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu phần này thế nào?
>
>
>
> Đại khái là vầy: Từ phần trước ta đã biết rằng, nếu tìm được matrix Y sao cho các cột của nó cùng với các cột của Z, (cũng là nullspace vector của A) tạo ra một basis của Rⁿ. khi đó, mọi Rⁿ vector (gồm cả x\*) sẽ đều có thể được thể hiện bởi linear combination các basis vector này: thể hiện bởi: x\* = \[Y|Z\] \[x_y; x_z\] = Y x\*\_y + Z x\*\_z
>
>
>
> x = Y x_y + Z x_z
>
>
>
> Từ đó, áp điều kiện của x\* (thỏa Ax = b) vào, ta có một quan hệ ràng buộc của x_y và x_z:
>
>
>
> A(Y x_y + Z x_z) = b ⇔ AY x_y + AZ x_z = b ⇔ AY x_y = b ⇔ x_y = (AY)⁻¹ b
>
>
>
> (do rank (A) = rank (A\[Y|Z\]) = rank(\[AY|AZ\]) = rank(\[AY|0\]) = rank(AY))
>
>
>
> Thay x = Y x_y + Z x_z, bài toán QP: minimize_x (1/2)xᵀGx + xᵀc s.t Ax = b trở thành:
>
>
>
> minimize_x_z (1/2)(Y x_y + Z x_z)ᵀG(Y x_y + Z x_z) + (Y x_y + Z x_z)ᵀc
>
>
>
> Biển đổi tí xíu: (1/2)(x_yᵀYᵀ + x_zᵀZᵀ)G(Y x_y + Z x_z) + (x_yᵀYᵀ + x_zᵀZᵀ)c
>
>
>
> = (1/2)(x_yᵀYᵀG + x_zᵀZᵀG)(Y x_y + Z x_z) + x_yᵀYᵀc + x_zᵀZᵀc
>
>
>
> = (1/2)(x_yᵀYᵀGY x_y + x_zᵀZᵀGY x_y + x_yᵀYᵀGZ x_z + x_zᵀZᵀGZ x_z) + x_yᵀYᵀc + x_zᵀZᵀc
>
>
>
> = (1/2)(x_yᵀYᵀGY x_y + 2x_yᵀYᵀGZ x_z + x_zᵀZᵀGZ x_z) + x_yᵀYᵀc + x_zᵀZᵀc
>
>
>
> = (1/2)(x_yᵀYᵀGY x_y) + x_yᵀYᵀGZ x_z + (1/2)x_zᵀZᵀGZ x_z + x_yᵀYᵀc + x_zᵀZᵀc
>
>
>
> = (1/2)x_zᵀZᵀGZ x_z + x_yᵀYᵀGZ x_z + cᵀZx_z + (1/2)(x_yᵀYᵀGY x_y) + x_yᵀYᵀc
>
>
>
> = (1/2)x_zᵀZᵀGZ x_z + (x_yᵀYᵀGZ + cᵀZ)x_z + const
>
>
>
> = (1/2)x_zᵀZᵀGZ x_z + (ZᵀGYx_y + Zᵀc)ᵀx_z + const
>
>
>
> Đặt cz = ZᵀGYx_y + Zᵀc
>
>
>
> = (1/2)x_zᵀZᵀGZ x_z + (cz)ᵀx_z + const
>
>
>
> và bỏ hằng số, ta có bài toán tương đương:
>
>
>
> minimize (theo x_z) (1/2)x_zᵀZᵀGZ x_z + czᵀx_z
>
>
>
> ---
>
>
>
> Với ZᵀGZ xác định dương thì hàm mục tiêu là hàm bậc hai lồi ngặt, điểm dừng cũng là minimizer.
>
>
>
> Gradient = 0 ⇔ (ZᵀGZ) x_z = -cz
>
>
>
> ⇔ x_z = -(ZᵀGZ)⁻¹ cz do ZᵀGZ xác định dương nên cũng non-singular
>
>
>
> tuy nhiên vì hệ lớn nên ta dùng CG để giải.
>
>
>
> ---
>
>
>
> Ôn nhanh thuật toán Preconditioned CG: (Trong mấy ý thôi)
>
>
>
> a) Đổi biến, cũng là đổi tọa độ từ e's sang cơ sở là các cột của C⁻¹ của một matrix C. với CᵀC = M, là matrix gọi là preconditioner. Ở đây M chính là W_zz
>
>
>
> b) Cơ bản vẫn là thuật toán practical CG (không phải CG sơ bộ), chỉ là trong không gian basis mới, và trong đó, bài toán minimize hàm bậc hai có Hessian là C⁻ᵀAC⁻¹ là matrix có phân bố trị riêng tốt hơn giúp CG converge nhanh hơn.
>
>
>
> c) Tuy nhiên trong quá trình thuật toán tuy đi con đường nhanh, nhưng vẫn tính ra thẳng tọa độ basis e's.
>
>
>
> Trên cơ sở đó có thể hiểu 16.1 như sau:
>
>
>
> Bắt đầu từ xz_0:
>
>
>
> Tính rz, gz, dz:
>
>
>
> Trong vòng lặp:
>
>
>
> Tính α: đây là sải bước theo hướng conjugate, theo công thức này cơ bản là ta đi xuống thấp nhất theo hướng đang đi (minimize hàm bậc hai đơn biến - là hàm mục tiêu như giới hạn trong hướng đang có)
>
>
>
> Cập nhật xz: đi theo hướng liên hợp hiện tại, với sải bước α để tới điểm tiếp theo.
>
>
>
> Tính rz: rz chính là residual, đây chỉ là bước cần thiết để dùng trong việc tính conjugate direction tiếp theo.
>
>
>
> Tính gz (này tương đương với giải tìm y_k+1 trong thuật toán 5.3)
>
>
>
> tính β và dz chính là tính ra hướng liên hợp tiếp theo
>
>
>
> ---
>
>
>
> Đoạn cuối ý là: như đã nói ở trên, mục đích của preconditioning là đổi biến để chuyển sang hệ trục cơ sở là cột của C⁻¹ (là matrix mà CᵀC = M, với M là preconditioner matrix, được chọn sao cho trong cơ sở đó matrix Hessian C⁻ᵀAC⁻¹ (A ở đây là, ko phải A của hệ Ax=b trong ràng buộc của QP) = ZᵀGZ) có phân bố trị riêng tốt, ví dụ như co thành các cụm, hoặc khoảng cách giữa λmin và λmax nhỏ lại, cũng chính là khiến condition number nhỏ lại)
>
>
>
> Nếu lí tưởng thì C⁻ᵀAC⁻¹ = I, cũng chính là chọn C sao cho: C⁻ᵀA = C ⇔ A = CᵀC = M. ⇒ Lí tưởng là chọn preconditioner là A luôn
>
>
>
> Thế thì nếu chọn M xác định dương, thì tồn tại \[M^(1/2)\] nên M = \[M^(1/2)\] \[M^(1/2)\], đồng nghĩa C chính là M^(1/2)
>
>
>
> Từ đó ở đây, ta hiểu vì sao nói chọn Wzz (tức MO) sao cho Hessian (Wzz^(-1/2))⁻ᵀ(ZᵀGZ)Wzz^(-1/2) có trị riêng phân bố tốt.
>
>
>
> Và dĩ nhiên tốt nhất thì là Wzz (tức M) = ZᵀGZ (tức A)
>
>
>
> Nhưng dĩ nhiên chọn M = A thì nói làm gì, vì khi đó trong thuật toán, cái bước giải y0: My0 = r0, và với M = A thì hệ này là Ay0 = r0, có khác nào giải hệ Ax = b (vì bản chất là giải hệ này quá lớn nên mới dùng thuật toán CG)
>
>
>
> Do đó người ta mới chọn Wz sao cho nó có dạng ZᵀHZ
>
>
>
> (quay lại đọc phần cưới của 5.1 sẽ hiểu)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=tsJJKkj2SoU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **96/100** · ✓ Move on
>
> Ghi chú rất xuất sắc: tự biến đổi đại số tường minh từng bước ra bài toán rút gọn và diễn giải trực giác thuật toán Preconditioned CG cực kỳ rõ ràng, chính xác.
>
> **✓ Strengths**
> - Tự khai triển chi tiết biểu thức mục tiêu của QP để dẫn xuất chính xác hệ số cz và ma trận Hessian rút gọn Z^T G Z.
> - Nắm vững bản chất đại số tuyến tính của việc phân rã không gian nghiệm qua ma trận cơ sở [Y | Z].
> - Tóm tắt ngắn gọn nhưng rất bản chất về cơ chế đổi biến và vai trò của preconditioner trong Preconditioned CG.
>
> **💡 Deeper notes**
> - Bước gộp hai số hạng chéo x_z^T Z^T G Y x_y + x_y^T Y^T G Z x_z = 2 x_y^T Y^T G Z x_z ngầm sử dụng tính đối xứng của G (G = G^T) và tính chất vô hướng của tích ma trận.
> - Về mặt tính toán thực tế, ta không tìm ma trận nghịch đảo (AY)^(-1) mà giải hệ phương trình AY x_y = b thông qua các phép phân rã (như QR hoặc LU của Y) để tiết kiệm chi phí và ổn định số học như sách đã nhắc ở chương 15.

**🔗 See also:** [Problem formulation — definition and assumptions](./161_equality_constrained_quadratic_programs.md#node-twtaw8f) · [Preconditioning — derivation of the preconditioned CG algorithm](./51_linear_conjugate_gradient.md#node-f79h1dw)

<br>

<a id="node-jo0nhtl"></a>

#### The Projected CG Method

> ▶ **Video 2/4** bắt đầu ở note này (note 3/6) · [↑ Video 1](#node-3dvcjcc) · [Video 3 ↓](#node-9cs67rr) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/6oy1ysmis3q.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ybhkeytplfp.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nvjad8y38i.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/okj846xn0pp.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, với thuật toán 16.1. Sau khi chạy xong, ta có x_z (tức x_z\*).
>
>
>
> Nhưng x\* = Y x_y\* + Z x_z\* với x_y\* là nghiệm của 16.22.
>
>
>
> Do đó, ta sẽ cần nhân Z với x_z\* và tính theo công thức trên để có x\*, vì đây mới là nghiệm của bài toán QP (nhớ lại: dùng CG giải tìm x_z thật ra là đang giải bài toán unconstrain problem có được khi dùng cách thể hiện x = Yx_y + Z x_z và thế vào Ax = b để có quan hệ ràng buộc giữa x_y và x_z giúp x (= Y x_y + Z x_z) feasible, cái này hóa ra chính là x_y phải thỏa 16.22, từ đó bài toán chỉ là tìm x_z để minimize f(\[x_y; x_z\]) - là minimize hàm bậc 2 với Hessian là ZᵀGZ, vốn dĩ đảm bảo đối xứng xác định dương nên có thể dùng CG để giải.
>
>
>
> Vậy thì, như nói ở trên, giải ra x_z (tức x_z\* hoặc cũng có thể hiểu là solution đủ tốt, ko nhất thiết là x_z\*) bằng CG, ta cần nhân với Z để có Z x_z\*, thì bước này yêu cầu có Z. Thế nhưng có thể tiết kiệm hơn, bằng cách vẫn dùng thuật toán 16.1, nhưng biến đổi tí xíu để ngay trong quá trình, nó đã tính ra sẵn chuỗi {x} = Y x_y + Z {x_z} luôn và trong đó, ta sẽ ko cần matrix Z một cách tường minh.
>
>
>
> Vậy thì lập luận như sau, cứ bám vào 16.1:
>
>
>
> Thay Chọn initial x_z
>
>
>
> bằng Chọn initial x thỏa Ax = b
>
>
>
> ---
>
>
>
> Thay r_z = ZᵀGZx_z + c_z
>
>
>
> bằng r = Gx + c
>
>
>
> Xét r_z = ZᵀGZx_z + Z ᵀ GY x_y + Zᵀc
>
>
>
> = ZᵀG(Zx_z + Y x_y) + Zᵀc
>
>
>
> = ZᵀGx + Zᵀc
>
>
>
> = Zᵀ(Gx + c) = Zᵀr
>
>
>
> Vậy r_z = Zᵀr
>
>
>
> ---
>
>
>
> Thay g_z = Wzz⁻¹ r_z
>
>
>
> bằng g = ZWzz⁻¹ Zᵀr = Pr
>
>
>
> ---
>
>
>
> Thay d_z = -g_z ⇔ Zd_z = -Zg_z
>
>
>
> bằng d = -g
>
>
>
> ---
>
>
>
> Thay 16.25a: α = r_zᵀg_z / d_zᵀZᵀGZd_z
>
>
>
> bằng α = rᵀZg_z / dᵀGd = rᵀg / dᵀGd
>
>
>
> ---
>
>
>
> 16.25b: x_z⁺ = x_z + α d_z
>
>
>
> ⇔ Y x_y + Zx_z⁺ = Y x_y + Z(x_z + α d_z)
>
>
>
> ⇔ x⁺ = x + α Zd_z = x + αd (đặt d = Zd_z)
>
>
>
> Vậy, thay x_z⁺ = x_z + α d_z
>
>
>
> bằng x⁺ = x + αd
>
>
>
> ---
>
>
>
> Thay 16.25c: r_z⁺ = r_z + α ZᵀGZd_z
>
>
>
> r⁺ = Gx⁺ + c = G(x + αd) + c
>
>
>
> ⇔ r⁺ = r + αGd
>
>
>
> bằng r⁺ = r + αGd
>
>
>
> ---
>
>
>
> Thay 16.25d: g_z⁺ = Wzz⁻¹ r_z⁺
>
>
>
> bằng g⁺ = ZWzz⁻¹ Zᵀr⁺ = Pr⁺
>
>
>
> ---
>
>
>
> Thay 16.25e: β = (r_z⁺)ᵀg_z⁺/r_zᵀg_z
>
>
>
> (Zᵀr⁺)ᵀg_z⁺ / (Zᵀr)ᵀg_z
>
>
>
> = r⁺ᵀg⁺ / rᵀg
>
>
>
> bằng r⁺ᵀg⁺ / rᵀg
>
>
>
> ---
>
> Thay 16.25f: d_z⁺ = - g_z⁺ + β d_z
>
>
>
> Zd_z⁺ = - Zg_z⁺ + βZ d_z
>
>
>
> bằng d⁺ = - g⁺ + βd
>
>
>
> ---
>
>
>
> Thay 16.25g:
>
>
>
> g_z := g_z⁺
>
>
>
> r_z := r_z⁺
>
>
>
> bằng g := g⁺, r := r⁺

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=5bPRwGjoTIs)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã biến đổi và chứng minh từng bước một cách rất logic và chính xác từ Thuật toán 16.1 sang Thuật toán 16.2 (Projected CG).
>
> **🟡 Minor issues**
>
> **1.** *"bằng g = ZWzz⁻¹ Zᵀr = Pr"*
>
> Nên chú thích rõ sự tương ứng $W_{zz} = Z^T H Z$ theo công thức (16.27) để thấy rõ ma trận chiếu có trọng số $P = Z(Z^T H Z)^{-1}Z^T$ tương đương với $Z W_{zz}^{-1} Z^T$.
>
>
> **✓ Strengths**
> - Hiểu rất rõ bản chất của phép đổi biến không gian con $x = Yx_y + Zx_z$ để chuyển bài toán QP có ràng buộc đẳng thức về không ràng buộc.
> - Tự biến đổi chi tiết và chính xác từng bước lặp từ biến trong không gian rút gọn ($x_z, r_z, g_z, d_z$) sang không gian gốc ($x, r, g, d$).
> - Chứng minh chặt chẽ mối liên hệ $r_z = Z^T r$ bằng cách phân tích tường minh số hạng $c_z = Z^T(c + GYx_y)$.
>
> **💡 Deeper notes**
> - Trong thực tế, phép nhân $g = Pr$ không tính trực tiếp bằng cách nhân với $Z$ và $Z^T$ mà thường giải thông qua hệ KKT phụ (hoặc hệ ma trận khối) tương đương để hoàn toàn tránh việc xây dựng tường minh cơ sở $Z$.

<br>

<a id="node-v2r666w"></a>

##### Properties of Algorithm 16.2

<p align="center"><kbd><img src="assets/dsmb2qp74v.png" width="80%"></kbd></p>

> [!NOTE]
> Quay lại sau

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **0/100** · ✗ Fix first
>
> Ghi chú hiện chưa có bất kỳ nội dung nào về mặt kiến thức để đánh giá. Bạn hãy hoàn thiện phần tóm tắt hoặc ghi chép trước khi tiếp tục.
>
> **🔴 Critical issues**
>
> **1.** *"Quay lại sau"*
>
> Chưa có nội dung ghi chép hay xử lý kiến thức nào từ tài liệu tham khảo.
>

<br>

<a id="node-9cs67rr"></a>

###### Normal Equations Projection Approach

> ▶ **Video 3/4** bắt đầu ở note này (note 5/6) · [↑ Video 2](#node-jo0nhtl) · [Video 4 ↓](#node-nix77j5) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/b7vck135dzv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7ohxw9qnyn5.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, trong 16.2, ta đã loại bỏ hết nhu cầu cần tính toán với Z, trừ một chỗ: Matrix P. Cụ thể là ta cần dùng P = Z(ZᵀHZ)⁻¹Zᵀ trong bước update g⁺: g⁺ := Pr⁺
>
>
>
> Thế thì, đại ý là, dù công thức P được xây dựng có dính Z, nhưng ta ko cần tính tường minh P, mà có thể tính ra P r⁺.
>
>
>
> Để thấy rõ, ta sẽ xét trường hợp dùng H = 𝐈 (vốn là theo note trước, có thể dùng matrix diag(|Gii|) hoặc I):
>
>
>
> khi đó,  P = Z(ZᵀHZ)⁻¹Zᵀ (trong sách kí hiệu P_I) sẽ bằng:
>
>
>
> P = Z(ZᵀHZ)⁻¹Zᵀ = Z(ZᵀZ)⁻¹Zᵀ
>
>
>
> Từ 1806 đã hiểu, matrix chiếu lên C(A) là A(AᵀA)⁻¹Aᵀ. Nên P = Z(ZᵀZ)⁻¹Zᵀ chính là matrix chiếu lên C(Z), mà Z là nullspace basis matrix của A, nên dĩ nhiên C(Z) chính là N(A) ⇒ P = Z(ZᵀZ)⁻¹Zᵀ là matrix chiếu lên N(A).
>
>
>
> Và cũng đã học trong bài 16 MIT 1806: Nếu P là matrix chiếu lên subspace thì I - P là matrix chiếu lên orthogonal complement subspace của subspace đó.
>
>
>
> Mà N(A) với rowspace C(Aᵀ) là cặp bù trực giao, nên ta nếu ta có P là matrix chiếu lên C(Aᵀ) thì I - P là matrix chiếu lên N(A), từ đó ko cần dùng công thức Z(ZᵀZ)⁻¹Zᵀ:
>
>
>
> Và matrix chiếu lên C(Aᵀ) là Aᵀ(AAᵀ)⁻¹A, nên P_I = Z(ZᵀZ)⁻¹Zᵀ = I - Aᵀ(AAᵀ)⁻¹A
>
>
>
> Vậy, bước tính g⁺ có thể tính bởi:
>
>
>
> g⁺ := Pr⁺ = (I - Aᵀ(AAᵀ)⁻¹A)r⁺ = r⁺ - Aᵀ(AAᵀ)⁻¹Ar⁺
>
>
>
> ---
>
>
>
> Và với cái này, ta sẽ tính như sau:
>
>
>
> Đặt v⁺ = (AAᵀ)⁻¹Ar⁺, ⇔ (AAᵀ)v⁺ = Ar⁺.
>
>
>
> (từ đó g⁺ := r⁺ - Aᵀv⁺)
>
>
>
> Vậy, để có v⁺, đầu tiên ta giải hệ (AAᵀ)v⁺ = Ar⁺, dùng Cholesky factor.
>
>
>
> Giải xong, có v⁺, ta mới thế vào công thức g⁺ := r⁺ - Aᵀv⁺, để update g⁺.
>
>
>
> Có thể thấy hoàn toàn chẳng đụng gì đến matrix Z. Cách này gọi là normal equation approach.

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=KLadjw4g5PM)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, kết nối kiến thức đại số tuyến tính về không gian bù trực giao để giải thích công thức phép chiếu một cách trực quan, mạch lạc và chính xác.
>
> **✓ Strengths**
> - Giải thích rất sáng rõ bản chất hình học của P_I bằng quan hệ bù trực giao giữa N(A) và C(A^T) từ kiến thức nền tảng MIT 18.06.
> - Trình bày chuẩn xác quy trình giải hệ chuẩn tắc (AA^T)v^+ = Ar^+ bằng phân tích Cholesky để tính g^+ mà không cần tìm cơ sở Z.
>
> **💡 Deeper notes**
> - Biểu thức phép chiếu A^T(AA^T)^(-1)A và việc giải hệ bằng Cholesky ngầm giả định ma trận ràng buộc A có đủ hạng hàng (full row rank) để AA^T khả nghịch và đối xứng xác định dương.

<br>

<a id="node-nix77j5"></a>

###### Augmented System Approach

> ▶ **Video 4/4** bắt đầu ở note này (note 6/6) · [↑ Video 3](#node-9cs67rr) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/7ohxw9qnyn5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wv2e68y0i3r.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/e9zff8yo7x.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mj6bbhhmzx.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/w4i6btbasg.png" width="80%"></kbd></p>

> [!NOTE]
> Nhắc lại mục tiêu: tìm cách tính g⁺ trong bước 16.28
>
>
>
> g⁺ := P r⁺
>
>
>
> = Z(ZᵀHZ)⁻¹Zᵀ r⁺
>
>
>
> Có vài điểm cần làm rõ: 16.34, 16.32, 16.33 ở đâu ra.
>
>
>
> ---
>
>
>
> Vì sao khi zᵀHz ≠ 0 với moị z khác 0 sao cho Az = 0 thì g⁺ là nghiệm của 16.34:
>
>
>
> g⁺ := Pr⁺ = Z(ZᵀHZ)⁻¹Zᵀ r⁺
>
>
>
> Đặt w = (ZᵀHZ)⁻¹Zᵀ r⁺
>
>
>
> g⁺ = Zw ⇒ g⁺ ∈ N(A) ⇒ Ag⁺ = 0 ⇒ phương trình 2 của 16.34
>
>
>
> Tiếp, từ g⁺ = Zw, nhân hai vế cho ZᵀH: ZᵀHg⁺ = ZᵀHZw
>
>
>
> ⇔ ZᵀHg⁺ = ZᵀHZ(ZᵀHZ)⁻¹Zᵀr⁺
>
>
>
> ⇔ ZᵀHg⁺ = Zᵀr⁺
>
>
>
> ⇔ ZᵀHg⁺ - Zᵀr⁺ = 0
>
>
>
> ⇔ Zᵀ(Hg⁺ - r⁺) = 0
>
>
>
> ⇔ Zᵀ(r⁺-Hg⁺) = 0
>
>
>
> ⇒ r⁺-Hg⁺ ∈ N(B) (đặt B = Zᵀ)
>
>
>
> B: orthogonal complement: N(B) & C(Bᵀ)
>
>
>
> ⇒ r⁺-Hg⁺ ⊥ C(Bᵀ) = C(Z)
>
>
>
> Z là có các cột là basis N(A)
>
>
>
> C(Z) = N(A) ⇒ r⁺-Hg⁺ ⊥ N(A) ⇒ r⁺-Hg⁺ ∈ C(Aᵀ)
>
>
>
> ⇒ r⁺-Hg⁺ ∈ subspace vuông góc với nullspace N(A), chính là rowspace C(Aᵀ) do dó tồn tại v⁺ sao cho r⁺-Hg⁺ = Aᵀv⁺
>
>
>
> ⇔ Hg⁺ + Aᵀv⁺ = r⁺ ⇒ đây là phương trình (1) của 16.34.
>
>
>
> Do đó ta có hệ: \[H Aᵀ; A 0\] \[g⁺, v⁺\]ᵀ = \[r⁺, 0\]ᵀ
>
>
>
> ---
>
>
>
> Dĩ nhiên cũng từ đó cho H = I ta có 16.32
>
>
>
> \[I Aᵀ; A 0\] \[g⁺, v⁺\]ᵀ = \[r⁺, 0\]ᵀ
>
>
>
> ---
>
>
>
> Từ 16.34:
>
>
>
> (1) Hg⁺ + Aᵀv⁺ = r⁺
>
>
>
> (2) Ag⁺ = 0
>
>
>
> (1) ⇒ Hg⁺ = - Aᵀv⁺ + r⁺
>
>
>
> ⇒ g⁺ = H⁻¹(-Aᵀv⁺ + r⁺) (4)
>
>
>
> ⇔ g⁺= H⁻¹r⁺ - H⁻¹Aᵀv⁺ (\*)
>
>
>
> Thế vào (2): Ag⁺ = 0 ⇔ A(H⁻¹r⁺ - H⁻¹Aᵀv⁺) = 0
>
>
>
> ⇔ AH⁻¹r⁺ = AH⁻¹Aᵀv⁺ (3)
>
>
>
> ⇔ (AH⁻¹Aᵀ)⁻¹AH⁻¹r⁺ = v⁺
>
>
>
> Thay v⁺ vào (\*) ta có:
>
>
>
> g⁺= H⁻¹r⁺ - H⁻¹Aᵀv⁺
>
>
>
> = H⁻¹r⁺ - H⁻¹Aᵀ(AH⁻¹Aᵀ)⁻¹AH⁻¹r⁺
>
>
>
> = H⁻¹(r⁺ - Aᵀ(AH⁻¹Aᵀ)⁻¹AH⁻¹)r⁺
>
>
>
> = H⁻¹\[I - Aᵀ(AH⁻¹Aᵀ)⁻¹AH⁻¹\]r⁺
>
>
>
> Vậy P = H⁻¹\[I - Aᵀ(AH⁻¹Aᵀ)⁻¹AH⁻¹\], chính là 16.33
>
>
>
> ---
>
>
>
> Chia các case sau:
>
>
>
> 1. H tổng quát: H⁻¹ đắt hoặc H không khả nghịch:
>
>
>
> ta giải 16.34 \[H Aᵀ; A 0\] \[g⁺, v⁺\]ᵀ = \[r⁺, 0\]ᵀ dùng sym indefinite factor
>
>
>
> sẵn factor \[H Aᵀ; A 0\] xong, ta dùng nó để giải \[H Aᵀ; A 0\] \[x0; y0\] = \[0, b\] (5) luôn thì ta có dc x0
>
>
>
> 2. H⁻¹ rẻ, ví dụ H xác định dương đơn giản:
>
>
>
> Giải (3) AH⁻¹Aᵀv⁺ = AH⁻¹r⁺ ra v⁺ và thế vào (4) g⁺ = H⁻¹(-Aᵀv⁺ + r⁺) ra g⁺
>
>
>
> bằng cách Cholesky factor AH⁻¹Aᵀ nếu nó thưa và đối xứng xác định dương
>
>
>
> và với (5) cũng tương tự:
>
>
>
> (5a) Hx0 + Aᵀy0 = 0 ⇒ x0 = -H⁻¹ Aᵀy0.
>
>
>
> Thế vào (5b): Ax0 = b ta có A(-H⁻¹ Aᵀy0) = b ⇔ AH⁻¹Aᵀy0 = -b. Và ta tận dụng bộ factor Cholesky của AH⁻¹Aᵀ ở trên để giải hệ này để có y0, thay vào x0 = -H⁻¹ Aᵀ y0 để có x0.
>
>
>
> 3. Nếu chọn H = I thì H⁻¹ miễn phí.
>
>
>
> 3a) Nếu làm theo case 2: (3) trở thành Ar⁺ = AAᵀv⁺, ta sẽ Cholesky factor AAᵀ (chính là case 2 ở trên thôi) để có v⁺ và thế vào (4) (lúc này là g⁺ = -Aᵀv⁺ + r⁺) để ra g⁺
>
>
>
> 3b) Nếu làm theo case 1: giải 16.32 \[I Aᵀ; A 0\] \[g⁺, v⁺\]ᵀ = \[r⁺, 0\]ᵀ
>
>
>
> ta sẽ sym indefinite factor \[I Aᵀ; A 0\] để giải \[I Aᵀ; A 0\] \[g⁺, v⁺\]ᵀ = \[r⁺, 0\]ᵀ
>
>
>
> ---
>
>
>
> Tận dụng tìm x0 nếu là 3a:
>
>
>
> \[H Aᵀ; A 0\] \[x0; y0\] = \[0, b\] lúc này là \[I Aᵀ; A 0\] \[x0; y0\] = \[0, b\], trong đó:
>
>
>
> phương trình 1: x0 + Aᵀy0 = 0 ⇔ x0 = -Aᵀy0.
>
>
>
> phương trình 2: Ax0 = b ⇔ -AAᵀy0 = b ⇔ AAᵀy0 = -b. Và ta sẽ tận dụng bộ Cholesky factor của AAᵀ ở trên để giải tìm y0 và lắp vào để có x0.
>
>
>
> ---
>
>
>
> Tìm x0 nếu là 3b:
>
>
>
> Chỉ việc tận dụng kết quả factor factor, \[I Aᵀ; A 0\] để giải \[I Aᵀ; A 0\] \[x0, y0\]ᵀ = \[0, b\]ᵀ để ra được \[x0, y0\] và lấy x0 (vứt y0)

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=tXpG4aCe6wE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã chứng minh rất chặt chẽ nguồn gốc của hệ tăng cường (16.34) thông qua không gian bù vuông góc N(A)⊥ = C(Aᵀ), đồng thời rút ra (16.33) và phân loại các chiến lược tính toán rất rõ ràng.
>
> **✓ Strengths**
> - Chứng minh chặt chẽ việc tồn tại nhân tử Lagrange v⁺ trong (16.34) bằng định lý cơ bản của đại số tuyến tính: ker(Zᵀ) = col(Z)⊥ = ker(A)⊥ = col(Aᵀ).
> - Biến đổi đại số chính xác từ hệ (16.34) để suy ra dạng tường minh của toán tử chiếu P trong (16.33) qua phép khử khối (Schur complement).
> - Phân loại các trường hợp tính toán (Case 1, 2, 3) rất thực tế và chính xác, chỉ ra rõ cách tái sử dụng phép phân tích ma trận (factorization) để giải nghiệm khởi đầu x₀ với chi phí một lần giải hệ tam giác (backsolve).
>
> **💡 Deeper notes**
> - Để ma trận AAᵀ hoặc AH⁻¹Aᵀ khả nghịch (và có thể phân tích Cholesky trong Case 2 & 3a), ma trận ràng buộc A cần có đủ hạng hàng (full row rank).
> - Lưu ý tránh nhầm lẫn ký hiệu: chữ 'P' trong toán tử chiếu g⁺ = Pr⁺ và chữ 'P' trong phân tích hoán vị của hệ không xác định PᵀKP = LBLᵀ ở hình viết tay mang hai ý nghĩa khác nhau.

**🔗 See also:** [Full KKT factorization — symmetric indefinite factorization](./162_direct_solution_of_kkt_system.md#node-yspkro0)

<br>

