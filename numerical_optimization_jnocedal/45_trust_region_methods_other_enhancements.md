# 4.5 Trust-Region Methods: Other Enhancements

📊 **Progress:** `5` Notes | `8` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Scaling** · Co giãn tỉ lệ |
| 1 | [Scaling — motivation and quadratic subproblem](#node-13h9yi0)<br><sub>Co giãn — động lực và bài toán con bậc hai</sub> |
| 2 | [Scaling — elliptical trust region with diagonal matrix D](#node-nzffto7)<br><sub>Co giãn — vùng tin cậy hình elip với ma trận đường chéo D</sub> |
| | **Algorithm 4.4 — generalized Cauchy point calculation** · Thuật toán 4.4 — tính điểm Cauchy tổng quát |
| 3 | [Algorithm 4.4 — motivation and Cauchy point review](#node-elmxe1e)<br><sub>Thuật toán 4.4 — động lực và ôn tập điểm Cauchy</sub> |
| | **Trust regions in other norms** · Vùng tin cậy theo các chuẩn khác |
| 4 | [Other norms — introduction](#node-zxn8eqb)<br><sub>Các chuẩn khác — mở đầu</sub> |

---

<a id="node-dpbrs26"></a>

> [!NOTE]
> 4.5 Trust-Region Methods: Other Enhancements

<br>

<a id="node-13h9yi0"></a>

## Scaling — motivation and quadratic subproblem
<sub>Co giãn — động lực và bài toán con bậc hai</sub>

<p align="center"><kbd><img src="assets/5xk4ijstogw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6y2mzuzhvil.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0eg8e9eyz1g.png" width="80%"></kbd></p>

> [!NOTE]
> 4.5 Trust-Region Method: Other Enhancements
>
> Đại ý là vầy: Giả sử mình dùng trust region method cho bài toán mà f là hàm quadraric. Thế thì, tại x0 (điểm màu đỏ) ta sẽ thực hiện bước đi đến đến x1. Như đã biết, để làm việc này, ta sẽ giải bài toán subproblem: minimize m(p) = f0 + g0Tp + (1/2)pB0p s.t ||p|| ≤ Δ với g0 gradient và B0 (có thể chọn là Hessian, giả sử trong trường hợp này ta chọn Hessian) tại x0.
>
> Thì như đã phân tích trước đây trong phần nói về phương pháp Dogleg. Nếu trust region mở rộng vô cùng, hoặc rất lớn, như đường màu cam, thì bài toán subproblem coi như bài toán unconstrained, và solution chính là minimizer của quadratic function m. Và vì đã nói f cũng là quadratic, nên m chính là xấp xỉ hoàn hảo cho f (và thực tế chỉ là đổi biến từ x sang p), nên ta sẽ đến minimizer của f luôn. Và như đã biết, mũi tên màu cam chính là Newton step. Đây là điều rất tốt, hội tụ chỉ trong vòng một nốt nhạc.
>
> Nhưng nếu trust region thu hẹp rất nhỏ (đường tròn màu xanh) thì bài toán subproblem sẽ cho ra p là vector xanh lá, chính là negative gradient. Và ta cũng đã biết, dùng cái này thì sẽ rất tệ, hội tụ rất lâu vì ta sẽ nhảy đi nhảy lại hai bên vách đá.
>
> Và **ĐÂY CHÍNH LÀ MINH HỌA CHO THẤY CÁI DỞ CỦA VIỆC DÙNG TRUST REGION TRÒN** (Spherical)
>
> Thay vào đó, nếu ta có thể xây dựng trust region cũng là hình elliptic dẹt sao đó nó tương ứng với cái sự dẹt của level set trong bài toán này. Để rồi ở phương vuông góc với contour plot, trục elipse hẹp, và ở phương song song với contour plot thì trục ellipse rộng. Khi đó, trust region sẽ là một sự hướng dẫn tự nhiên giúp ta không đi theo hướng leo lên vách đá mà đi theo hướng dẫn về đáy của thung lũng.
>
> Đây chính là điều trong sách nói, ngay cả khi modal Hessian Bk chính xác (như trong ví dụ này ta dùng Hessian) thì mk ước lượng rất tệ hàm f khi xét theo hướng "rapid change" và ước lượng đáng tin hơn khi xét theo hướng "slowly change". Mình hiểu ý này như vầy: Trong ví dụ mà mình vẽ hình, thì m approx f tốt ở mọi hướng. Nhưng phân tích trên giúp ta hiểu cái dở của trust region tròn. 
>
> Trong một tình huống khác, f không phải quadratic, giống như trong hình 4.1 trong sách. Thì có thể thấy với cái bán kính như vậy, thì **đi theo hướng vector màu đỏ, mk xấp xỉ tốt f** (biểu hiện là contour của f cũng tương đối tương ứng contour của m). **Nhưng theo hướng vector màu xanh thì m sẽ có thể xấp xỉ rất kém vì theo hướng này f thay đổi nhanh, rất có thể khác xa hàm m**. Do đó **nếu như dùng trust region tròn, vì m ko tự tin nên buộc phải dùng bán kính nhỏ, dẫn tới hướng được chọn là hướng steepest descent → hội tụ tệ.**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **88/100** · ✓ Move on
>
> Phân tích rất sâu sắc và chi tiết, đặc biệt trong việc liên hệ giữa các khái niệm và minh họa rõ ràng qua các hình vẽ. Cần làm rõ hơn sự khác biệt giữa mô hình xấp xỉ hoàn hảo cho hàm bậc hai và sự xấp xỉ kém theo hướng thay đổi nhanh cho hàm tổng quát, ngay cả khi dùng Hessian chính xác.

<br>

<a id="node-nzffto7"></a>

### Scaling — elliptical trust region with diagonal matrix D
<sub>Co giãn — vùng tin cậy hình elip với ma trận đường chéo D</sub>

<p align="center"><kbd><img src="assets/544y8ffne1m.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rd458yrpwpl.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì  đại ý là ta có thể có trust region elliptical bằng cách thay constraint ||p|| ≤ Δ bằng ||Dp|| ≤ Δ. Với D là một diagonal matrix. Là sao nhỉ?
>
> Để dễ hình dung lấy ví dụ trong 2D case tức x là R² vector. Trong đó hàm f rất nhạy cảm theo x1 và ít hơn theo x2. 
>
> Thì tại sao ||Dp|| ≤ Δ sẽ tạo trust region hình elip thay vì hình tròn: Gọi d1, d2 là diagonal entries:
>
> Dp = (d1p1, d2p2) 
>
> ⇨ ||Dp|| ≤ Δ ⇔ ||Dp||² ≤ Δ² 
>
> ⇔ (d1p1)² + (d2p2)² ≤ Δ²
>
> ⇔ (d1/Δ)²p1² + (d2/Δ)² p2² ≤ 1
>
> Đây là phương trình elips (có dạng ax² + by² ≤ c)
>
> Từ đó cho thấy. nếu ta di chuyển theo phương x1 (p2 = 0):
>
> (a) ⇔ (d1/Δ)²p1² ≤ 1
>
> ⇔ p1² ≤ 1/(d1/Δ)² = (Δ/d1)²
>
> ⇔ -Δ/d1 ≤ p1 ≤ Δ/d1
>
> Như vậy, nếu ta d1 lớn thì elips bị bóp ở phương x1 khiến p1 khi bị giới hạn này thì sẽ không thể lớn được dẫn tới hiệu quả là hạn chế đi theo phương x1 là phương khiến hàm f sensitive.
>
> Và lập luận tương tự sẽ thấy nếu d2 nhỏ, thì phạm vi cho phép của p2 là -Δ/d2 ≤ p2 ≤ Δ/d2 sẽ lớn, cho phép phạm vi theo hướng mà hàm f ít sensitive rộng hơn.
>
> Và chọn d thế nào (làm sao biết xi nào sensitive để mà cho dii đó lớn): Dùng đạo hàm cấp 2: ∂²/∂xi² f
>
> Tác giả cũng cho biết là cũng không cần phải cố gắng làm quá chính xác, không cần phải theo sát sự scaling của bài toán (ý là nếu f là cái thung lũng dẹt thì ta sẽ muốn trust region cũng dẹt, nhưng không nhất thiết phải làm quá, để y chang sự dẹt của bài toán) mà chỉ cần hòm hòm để cái trust region elliptic là được rồi.
>
> Một ý nữa là phần lớn các lí thuyết của chương này sẽ đều đúng nếu ta chỉ áp dụng sự chỉnh sửa nhỏ sao cho mỗi dii vẫn nằm trong một range định trước

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Bài làm rất xuất sắc. Sinh viên đã diễn giải rõ ràng cơ chế tạo vùng tin cậy elip bằng toán học và liên hệ chính xác với độ nhạy của hàm mục tiêu, thể hiện sự thấu hiểu sâu sắc. Tuy nhiên, có một lỗi đánh máy nhỏ ở cuối phần ghi chú (đihp[) cần được sửa chữa.

**🔗 See also:** [LM implementation — extension: ellipsoidal trust region and scaling](./103_algorithms_for_nonlinear_least_squares_problem.md#node-pbz00ng)

<br>

<a id="node-elmxe1e"></a>

#### Algorithm 4.4 — motivation and Cauchy point review
<sub>Thuật toán 4.4 — động lực và ôn tập điểm Cauchy</sub>

<p align="center"><kbd><img src="assets/vub6wbfz6p.png" width="80%"></kbd></p>

> [!NOTE]
> Algorithm 4.4 (Generalized Cauchy Point Calculation)
>
> Ôn lại chút về Cauchy Point: Đại khái là, ta nhớ bài toán subproblem là minimize mk(p) = fk + gkTp + (1/2)pᵀBkp s.t ||p|| ≤ Δ. Thì Cauchy point nằm trong bối cảnh là ta muốn p thỏa mãn điều kiện giúp giảm f một mức đủ để giúp sự hội tụ toàn cục (global convergence), và Cauchy point là một bước đi đủ tốt để làm tiêu chuẩn giúp so sánh. 
>
> Thế thì ý tưởng của Cauchy point, đó là ta coi hàm f như hàm bậc nhất, để rồi đi theo hướng dốc nhất tại điểm đang đứng, và xem thử trong phạm vi cho phép, thì bước đi là bao nhiêu xa thì giúp giảm m xuống thấp nhất. Khi đó sẽ có hai khả năng, là bước đi nằm trong phạm vi hoặc nằm ngay trên biên. Do đó ta thấy để tính Cauchy point cần hai bước:
>
> pks = argmin p ∈ R^n {fk + gkTp} s.t ||p|| ≤ Δ. thì đây chính là xấp xỉ hàm f bởi linear function: fk + gkTp (linear approx. tại xk của nó). Giải bài toán này sẽ ra pks = -gk (ý la hướng negative gradient, nhưng chiều dài sẽ là Δ) 
>
> Tất nhiên đây là bài toán ràng buộc bất đẳng thức, equivalent với minimize fk + gkTp s.t pᵀp - Δ² ≤ 0. Dùng KKT conditions:
>
> Stationary condition: Lagrangian: L(p, ν) = fk + gkTp + v(pᵀp - Δ²).
>
> = vpᵀp + gkTp + fk - vΔ²
>
> Tìm gradient ∇L theo phương pháp đã học trong MIT 18s096:
>
> dL = L(p+dp) - L(p) = v(p+dp)ᵀ(p+dp) + gkT(p+dp) - vpᵀp - gkTp
>
> = v(pᵀp+dpᵀp+pᵀdp+dpᵀdp) + gkT(p+dp) - vpᵀp - gkTp
>
> = vpᵀp+2vpᵀdp + gkTp + gkTdp - vpᵀp - gkTp
>
> = 2vpᵀdp + gkTdp  
>
> = (2vp + gk)ᵀdp  ⇨ ∇L = 2vp + gk
>
> ∇L = 0 ⇔ 2vp + gk = 0 ⇔ p = -gk/v
>
> Complenetary slackness: v(pᵀp - Δ²) = 0. Vì v khác 0 nên pᵀp - Δ² = 0 ⇔ ||p|| = Δ
>
> Vậy p = - (Δ/||gk||) gk, cũng là pks.
>
> Sau đó, giải tìm τk > 0 để minimize mk(τpks) = fk + gkT(τpks) + (1/2)(τpks)ᵀBk(τpks) (s.t ||τpks|| ≤ Δ
>
> ⇔ minimize mk(τpks) = fk + τgkTpks + (1/2)τ²pksTBkpks s.t |τ|||pks|| ≤ Δ
>
> Đây là bài toán tối ưu hàm đơn biến bậc hai có ràng buộc. Cách giải rất đơn giản: Tìm minimizer của g(τ) = mk(τpks):
>
> g'(τ) = gkTpks + pksTBkpks × τ
>
> g'(τ) = 0 
>
> ⇔ τ = - gkTpks / pksTBkpks 
>
> = - gkT[- (Δ/||gk||) gk] / [- (Δ/||gk||) gk]ᵀBk[- (Δ/||gk||) gk]
>
> = [(Δ/||gk||) gkTgk] / [(Δ/||gk||)² gkTBkgk]
>
> = [gkTgk] / [(Δ/||gk||) gkTBkgk] 
>
> = [gkTgk]||gk|| / [Δ gkTBkgk]
>
> = ||gk||^3 / (ΔgkTBkgk)
>
> → critical point τ* = ||gk||^3 / (ΔgkTBkgk)
>
> Đạo hàm cấp 2 tại critical point: g''(τ) = pksTBkpks = [- (Δ/||gk||) gk]ᵀBk[- (Δ/||gk||) gk]
>
> = (Δ/||gk||)² gkTBkgk 
>
> Nếu gkTBkgk ≤ 0 ⇨ g''(τ) ≤ 0 ⇨ τ* là maximum, và τ* < 0 (do gkTBkgk ≤ 0 → ||gk||^3 / (ΔgkTBkgk) ≤ 0). Như vậy khi τ đi từ 0 → inf (nhớ ràng bài toán chỉ xét τ từ 0 đến 1, thể hiện ta đi từ xk theo hướng vector pks và xa nhất là đụng hàng rào, ứng với step size |pks| = Δ) thì hàm số giảm liên tục (cái bát parabol úp xuống và ta đang đi trên sườn bên kia của bát). Do đó, nó đạt min khi đi xa nhất có thể, chính là đụng hàng rào. Nên ở ca này, τ* = 1.
>
> Nếu gkTBkgk > 0, thì hàm đạt cực tiểu tại τ*, khi đó nếu τ* < 1, tức ||gk||^3 / (ΔgkTBkgk) < 1 thì lấy giá trị τ* = ||gk||^3 / (ΔgkTBkgk), ngược lại, có nghĩa là điểm cực tiểu nằm ngoài region → τ* = 1.
>
> Vậy nên tổng hợp lại: 
>
> τ* = 1 nếu gkTBkgk ≤ 0 và
>
> τ* = min {1, ||gk||^3 / (ΔgkTBkgk)} nếu gkTBkgk > 0
>
> ====
>
> Quay lại đây, bây giờ constraint của bài toán minimize fk + gkTp là ||Dp|| ≤ Δ, chuyển sang equivalent problem với constraint ||Dp||² ≤ Δ
>
> Thử xem solution sẽ là gì. Tương tự, dùng KKT conditions thôi: 
>
> Stationary condition: Lagrangian : L(p, ν) = fk + gkTp + ν(||Dp||² - Δ²).
>
> = fk + gkTp + ν((Dp)ᵀ(Dp) - Δ²)
>
> = fk + gkTp + ν(pᵀDTDp - Δ²)
>
> = νpᵀDTDp + gkTp - νΔ² + fk
>
> Nhờ MIT 18s096 tìm gradient quá dễ, ∇L = 2νDTDp + gk 
>
> ∇L = 0 ⇔ 2νDTDp + gk = 0 ⇔ DTDp = -(1/2ν)gk 
>
> ⇔ p = -(1/2ν)(D²)⁻¹ gk
>
> ⇔ p = -(1/2ν)(D^-2) gk = pks 
>
> Complenetary slackness: ν(pᵀDTDp - Δ²) = 0. Vì ν khác 0 nên pᵀDTDp - Δ² = 0 
>
> ⇔ ||Dp|| = Δ 
>
> ⇔ ||D[-(1/2ν)(D^-2) gk]|| = Δ
>
> ⇔ ||D(-1/2ν)(D^-2) gk|| = Δ
>
> ⇔ |-1/2ν| ||D(D^-2) gk|| = Δ
>
> ⇔ (1/2ν) ||(D^-1)gk|| = Δ
>
> ⇔ (1/2ν) = Δ/||(D^-1)gk||
>
> Thay vào lại pks = -(Δ/||(D^-1)gk||)(D^-2) gk
>
> = -[Δ/||(D^-1)gk||] (D^-2) gk Đây chính là 4.60.
>
> Sau đó giải bài toán tìm τ* (Quay lại sau)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ❌ **65/100** · ✓ Move on
>
> Phần lớn các bước đạo hàm cho p_k^s (phương trình 4.60) là chính xác và có chiều sâu đáng khen ngợi. Tuy nhiên, bài phân tích của bạn chưa hoàn chỉnh vì bạn đã bỏ qua hoàn toàn việc đạo hàm cho bước nhảy \tau_k (phương trình 4.61), đây là một phần cốt yếu của Thuật toán 4.4.

**🔗 See also:** [Cauchy point — derivation of optimal scalar τ and final formula](./41_trust_region_methods_algorithms_based_on_the_cauchy_point.md#node-06f2kv1)

<br>

<a id="node-zxn8eqb"></a>

##### Other norms — introduction
<sub>Các chuẩn khác — mở đầu</sub>

<p align="center"><kbd><img src="assets/6ft6d7cf04j.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/fs634y5rw2a.png" width="80%"></kbd></p>

> [!NOTE]
> (QUAY LẠI SAU)

<br>

