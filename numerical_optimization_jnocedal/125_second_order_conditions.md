# 12.5  Second-Order Conditions

📊 **Progress:** `14` Notes | `26` Screenshots | `14` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**14 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| | **Critical cone** · Nón tới hạn | |
| 1 | [Critical cone — linearized feasible direction set](#node-169mbi2)<br><sub>Nón tới hạn — tập các hướng chấp nhận được tuyến tính hóa</sub> |  |
| 2 | [Critical cone — motivation from first-order conditions](#node-g3ykkko)<br><sub>Nón tới hạn — động lực từ điều kiện bậc nhất</sub> |  |
| 3 | [Critical cone — definition](#node-jebihq1)<br><sub>Nón tới hạn — định nghĩa</sub> |  |
| 4 | [Critical cone — orthogonality to objective gradient](#node-yaiknjh)<br><sub>Nón tới hạn — tính trực giao với gradient hàm mục tiêu</sub> |  |
| 5 | [Critical cone — geometric illustration](#node-d7g2kxg)<br><sub>Nón tới hạn — minh họa hình học</sub> |  |
| | **Theorem 12.5 — Second-order necessary conditions** · Định lý 12.5 — Điều kiện cần bậc hai | |
| 6 | [Theorem 12.5 — statement and intuition](#node-65rewas)<br><sub>Định lý 12.5 — phát biểu và trực giác</sub> |  |
| | **Theorem 12.6 — Second-order sufficient conditions** · Định lý 12.6 — Điều kiện đủ bậc hai | |
| 7 | [Theorem 12.6 — statement and motivation](#node-dxoyw3c)<br><sub>Định lý 12.6 — phát biểu và động lực</sub> |  |
| 8 | [Theorem 12.6 — proof (1/3): normalized critical cone](#node-o77d3vi)<br><sub>Định lý 12.6 — chứng minh (1/3): nón tới hạn chuẩn hóa</sub> |  |
| 9 | [Theorem 12.6 — proof (2/3): contradiction setup and limiting direction](#node-tn1n933)<br><sub>Định lý 12.6 — chứng minh (2/3): thiết lập phản chứng và hướng giới hạn</sub> |  |
| 10 | [Theorem 12.6 — proof (3/3): taylor expansion and contradiction](#node-g5d51xq)<br><sub>Định lý 12.6 — chứng minh (3/3): khai triển Taylor và mâu thuẫn</sub> |  |
| | **Example 12.8 — Second-order conditions for Example 12.2** · Ví dụ 12.8 — Điều kiện bậc hai cho Ví dụ 12.2 | |
| 11 | [Example 12.8 — verification of KKT and sufficiency](#node-hl4nx39)<br><sub>Ví dụ 12.8 — kiểm tra KKT và tính đủ</sub> |  |
| | **Example 12.9 — Nonconvex constrained optimization** · Ví dụ 12.9 — Tối ưu có ràng buộc không lồi | |
| 12 | [Example 12.9 — analysis of stationary points and sufficiency](#node-em6wh1p)<br><sub>Ví dụ 12.9 — phân tích điểm dừng và tính đủ</sub> |  |
| | **Second-order conditions and projected Hessians** · Điều kiện bậc hai và Hessian chiếu | |
| 13 | [Projected Hessians — practical verification via null space](#node-fe62xya)<br><sub>Hessian chiếu — kiểm tra thực tế qua không gian không</sub> | [▶ Video 1](https://youtu.be/oS8uhtEOI9w)<br><sub>Second-Order Conditions and Projected Hessians — Numerical Optimization_J.Nocedal</sub> |
| 14 | [Projected Hessians — null-space basis via QR factorization](#node-cok7zlx)<br><sub>Hessian chiếu — cơ sở không gian không qua phân rã QR</sub> |  |

---

<a id="node-8arnxqj"></a>

<br>

<a id="node-169mbi2"></a>

## Critical cone — linearized feasible direction set
<sub>Nón tới hạn — tập các hướng chấp nhận được tuyến tính hóa</sub>

<p align="center"><kbd><img src="assets/3ngeh3a6oni.png" width="80%"></kbd></p>

> [!NOTE]
> Cần biết một định nghĩa quan trọng: tập linearized feasible direction.
>
>
>
> Định nghĩa nói rằng, cho một feasible point x và active constraint set 𝒜(x), thì tập này define như sau:
>
>
>
> ℱ(x)= {d: dT∇ci(x) = 0 ∀ i ∈ ℰ và dT∇ci(x) ≥ 0  ∀ i ∈ 𝒜(x) ∩ ℐ}
>
>
>
> Hiểu tập này thế nào? Vì sao lại gọi là linearized feasible direction set.
>
>
>
> Đầu tiên, 𝒜(x\*) là gì, là active set, chứa các index i từ ℰ của các ràng buộc đẳng thức và i từ ℐ của các ràng buộc bất đẳng thức mà với các ràng buộc này thì chúng tại x đang active, tức ci(x\*) = 0 (mấy cái i khác mà ci(x\*) &gt; 0) thì khỏi tính vào. Thành ra 𝒜(x\*) = ℰ ∪ {i ∈ ℐ: ci(x\*) = 0}.
>
>
>
> Thế thì, như vậy 𝒜(x\*) ∩ ℐ thì lại chính là {i ∈ ℐ: ci(x\*) = 0}.
>
>
>
> Quay lại tập ℱ. Đầu tiên, có thể thấy nó chứa d sao cho ∇ci(x)ᵀd = 0 với i ∈ ℰ. 
>
>
>
> Hiểu thế này và ta sẽ thấy vì sao nó có tên gọi là linearized feasible direction set: Nói ngắn gọn là vì, nếu ta coi hàm số constraint như hàm tuyến tính, thì d trong tập ℱ(x) sẽ khiến x + d vẫn feasible.
>
>
>
> Cụ thể, gỉa sử ta có constraint c1(x) = 0, là với i = 1 ∈ ℰ. Thì vốn dĩ c1(x) có thể là hàm phi tuyến nào đó. Và xét x\* thỏa c1(x\*) = 0 và ta có vector s, thì c1(x\*+s) chưa chắc đã = 0, đồng nghĩa x\*+s không còn thỏa constraint này. 
>
>
>
> Tuy nhiên, ta tuyến tính hóa c1(x), thay constraint c1(x) = 0 bởi c^1(x) = 0, với c^1(x) = c1(x\*) + ∇c1(x\*)ᵀ(x-x\*). Khi đó, với x\* vẫn thỏa c1(x\*) = 0, và d ∈ ℱ(x\*) nên theo định nghĩa của ℱ, d sẽ thỏa ∇c1(x\*)ᵀd = 0. Ta sẽ có c^1(x+s) = c1(x\*) + ∇c1(x\*)ᵀ(x\*+s-x\*) = c1(x\*) + ∇c1(x\*)ᵀd = c1(x\*) + 0 = c1(x\*) và từ đó vẫn = 0.
>
>
>
> Như vậy, tuy d không phải là exact feasible direction (vì c1(x+s) không thỏa = 0) nhưng với c1 đã tuyến tính hóa, thì x+s vẫn thỏa cái constraint đã tuyến tính hóa.
>
>
>
> Tương tự, xét loại thứ hai: d: dT ∇c1(x) ≥ 0 với i ∈ 𝒜(x) ∩ ℐ, mà ở trên ta đã nói, đây chính là  {i ∈ ℐ: ci(x\*) = 0}, tập các index của ℐ mà  tại đó constraint đang active.
>
>
>
> Với d thuộc loại này, thì ví dụ ta có c2(x) ≥ 0 là một inequality constraint mà tại x\* đang active, tức c2(x\*) = 0. Tương tự, tuyến tính hóa c2(x). để thay vì dùng c2(x), ta dùng hàm c2^(x) có công thức c2(x\*) + ∇c2(x\*)(x-x\*). 
>
>
>
> Khi đó, với x\* thỏa c2(x) ≥ 0, nên c2(x\*) ≥ 0, thì d thỏa dT∇c1(x) ≥ 0 với mọi i ∈ 𝒜(x) ∩ I, sẽ chưa chắc khiến c2(x\* + d) cũng ≥ 0. Nhưng nếu ta tuyến tính hóa  c2, để thay c2 bởi c²(x) = c2(x\*) + ∇c2(x\*)ᵀ(x-x\*). Thì ta sẽ có sự thật rằng, c²(x\*) ≥ 0 thì d trên sẽ khién c²(x\*+d)  = c2(x\*) + ∇c2(x\*)ᵀd cũng chắc chắn ≥ 0 do d đã thỏa ∇c2(x\*)ᵀd ≥ 0.
>
>
>
> Như vậy, tóm lại, tập ℱ(x\*) nói ngắn gọn là: Nó không phải là tập chứa các feasible direction. Mà là chứa các direction mà khi ta coi các hàm constraint của 𝒜(x) là tuyến tính, thì direction d trong ℱ(x\*) sẽ khiến x\* + d vẫn feasible.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích rất rõ ràng và chính xác bản chất của việc tuyến tính hóa ràng buộc bằng khai triển Taylor bậc nhất. Bạn chỉ cần lưu ý một vài lỗi chính tả nhỏ ở phần công thức (như ghi thiếu dấu * ở x-x* và viết nhầm chỉ số c1, c2) để ghi chú hoàn hảo hơn.

**🔗 See also:** [Critical cone — definition](#node-jebihq1)

<br>

<a id="node-g3ykkko"></a>

### Critical cone — motivation from first-order conditions
<sub>Nón tới hạn — động lực từ điều kiện bậc nhất</sub>

<p align="center"><kbd><img src="assets/wsu2vl7s5s8.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên, tác giả nói khi một điểm x\* thỏa KKT, thì **đi từ x\* theo w nào với w lấy từ ℱ(x\*) cũng đều giúp tăng** hoặc (ít nhất là giữa nguyên) hàm first order approximation của objective. Thử gỉai thích vì sao lại nói như vậy:
>
>
>
> Để trả lời đầu tiên là cần ôn lại lập luận trực giác giúp ta xây dựng điều kiện KKT: Nói ngắn gọn, lập trực giác đó chính là: Để tìm ra ứng cử viên cho cho minimizer của bài toán ràng buộc, ta sẽ loại bỏ những điểm mà chắc chắn không thể là minimizer. Đó là những điểm mà khi đứng ở đó, ta vẫn có thể đi tiếp theo hướng d nào đó (với step size nhỏ) làm giảm thêm xấp xỉ bậc 1 của objective. (mà khi step size đủ nhỏ, việc giảm xạp xỉ bậc 1 của f đồng nghĩa sẽ giảm hàm f)
>
>
>
> Và chính lập luận này đã giúp xây dựng KKT:
>
>
>
> Ôn nhanh: Xét bài toán minimize f(x), có ràng buộc c1(x) ≥ 0.
>
>
>
> Xấp xỉ bậc 1 của f(x) tại điểm đang đứng: f(x + s) ≈ f(x) + ∇f(x)ᵀs (đặt là hàm f^(s))
>
>
>
> Nếu tại x tồn tại s khiến ∇f(x)ᵀs &lt; 0, dễ thấy chính là sẽ giúp giảm thêm xấp xỉ bậc 1 của f khi đi từ x theo hướng s. Về mặt hình học, s hợp với ∇f(x) góc tù.
>
>
>
> Ta sẽ thay ràng buộc gốc bằng bản tuyến tính hóa, vì giúp đơn giản hơn cũng như là dựa trên sự thật rằng, nếu tồn tại s khiến x+s thỏa ràng buộc tuyến tính hóa, thì có nghĩa là, chỉ cần khống chế độ dài của s để hủy vai trò của term bậc cao thì x+s cũng sẽ thỏa ràng buộc gốc.
>
>
>
> Xấp xỉ bậc 1 của c1(x): c1(x + s) ≈ c1(x) + ∇c1(x)ᵀs (đặt là c1^(s))
>
>
>
> Ràng buộc là c1(x) ≥ 0. Nếu ta thay nó bằng c1^(s), ràng buộc trở thành c1^(s) ≥ ⇔ c1(x) + ∇c1(x)ᵀs ≥ 0. Từ đó, nếu xét s là linearized feasible direction ℱ(x\*) theo định nghĩa là: Hướng mà nếu c1(x\*) = 0 thì s thỏa ∇c1(x\*) ≥ 0) thì khi đó, dù cho c1(x\*) = 0 hay c1(x\*) &gt; 0, thì c1^(s) = c1(x\*) + ∇c1(x\*)ᵀs sẽ đều ≥ 0 (dù chưa chắc c1(x+s) đã thỏa ≥) tức là luôn thỏa phiên bản đã linearized của ràng buộc c1(x).
>
>
>
> Như vậy nhiệm vụ để tìm các ứng cử viên là loại bỏ các điểm mà: Tại đó vẫn tồn tại s khiến x+s vẫn thỏa linearized constraint (vì như vậy bằng cách khống chế step size, x+s sẽ vẫn thỏa constraint) và giúp giảm linearized objective (và như vậy với việc khống chế step size, chắc chắn cũng giảm objective)
>
>
>
> Thế thì ta muốn xem thử khi nào thì không thể tồn tại s khiến x+s vẫn linearized feasible đồng thời khiến giảm xấp xỉ bậc của f.
>
>
>
> Xét case 1: Tại điểm đang đứng x, ràng buộc inactive: c1(x) &gt; 0. Khi đó để s + x vẫn (linearized) feasible, ta cần c^1(x + s) &gt; 0 ⇔ c^1(s) = c1(x) + ∇c1(x)ᵀs, với việc c1(x) đã &gt; 0 thì ∇c1(x)ᵀs có thể dương âm tùy ý, miễn là nếu âm thì đừng quá lớn để cục c1(x) dương còn đủ gánh cho nó. Như vậy s có thể có hướng bất kì. Và để tìm một điểm x không thể có s tạo với ∇f(x) góc tù thì chỉ có thể là tại x, ∇f(x) = 0.
>
>
>
> Xét case 2: Tại điểm đang đứng x, ràng buộc active: c1(x) = 0. Khi đó c1^(s) = c1(x) + ∇c1(x)ᵀs = ∇c1(x)ᵀs, và để thỏa linearized constraint (c1^(s) ≥ 0) thì ∇c1(x)ᵀs phải ≥ 0, điều này theo hn2h học, là s tạo góc nhọn hoặc vuông với ∇c1. Như vậy, để tìm một điểm x mà ko thể có s tạo góc nhọn hoặc vuông với ∇c1(x) đồng thời tạo góc tù với ∇f(x). Và dễ thấy điểm thỏa điều này chính là x mà tại đó ∇f(x) trùng hướng với ∇c1(x), và diễn đạt theo toán học, là x mà tại đó tồn tại λ khiến ∇f(x) = λ ∇c1(x).
>
>
>
> Tổng hợp hai case lại, thì ta có điều kiện để x trở thành ứng cử viên (ko bị loại bỏ, chứ chưa chắc là winner) là khi ràng buộc tại x active thì tại x tồn tại λ khiến ∇f(x) = λ ∇c1(x), còn khi ràng buộc tại x không active, thì ∇f(x) phải bằng 0. Và bằng cách thành lập hàm Lagrangian = f(x) - λ1c1(x), người ta thể hiện hai case này bởi hai điều kiện gọi là stationary và complement slackness:
>
>
>
> ∇\_x L(x\*, λ\*) = 0
>
>
>
> λ1\* c1(x\*) = 0
>
>
>
> Khi ràng buộc inactive, tức c1(x\*) &gt; 0 thì (2) khiến λ\* = 0, và (1) trở thành ∇f(x\*) = 0.
>
>
>
> Khi ràng buộc active, tức c1(x\*) = 0, thì (1) trở thành tồn tại λ1\* không âm khiến ∇f(x) = λ ∇c1(x\*).
>
>
>
> ---
>
>
>
> Và nhờ vậy ta sẽ hiểu vì sao cái đoạn đầu ở đây tác giả Nocedal lại nói rằng: Nếu tại x\* điều kiện KKT thỏa, thì khi đi theo hướng w từ ℱ(x\*) sẽ không làm giảm hàm xấp xỉ bậc một của hàm f(x): Thì bởi, theo điều kiện KKT mà ta vừa xây dựng lại ở trên, việc x\* thỏa KKT thì có nghĩa là tại x\* không thể tồn tại hướng mà vẫn thỏa linearized constraint và giảm linearized f. Và như vậy thì cũng đồng nghĩa là, nếu xét các hướng w thỏa linearized constraint (∈ ℱ(x\*)) thì x\* + w chỉ có thể làm tăng hoặc giữ nguyên linearized f chứ gì nữa.
>
>
>
> Nói chung là khúc này hơi khó hiểu, việc derive lại KKT cũng như phân tích giúp hiểu rõ cái ℱ là gì mới giúp hiểu đoạn này.
>
>
>
> ---
>
>
>
> Và như vậy, nếu x\* thỏa KKT, và di chuyển theo hướng w ∈ ℱ(x\*) khiến xấp xỉ bậc 1 của f tăng hoặc giữ nguyên thì x\* là ứng cử viên cho minimizer.
>
>
>
> Mình có thể thắc mắc: Tôi hiểu nếu x không thỏa KKT, tức là có thể đi tiếp để giảm xấp xỉ bậc 1, và như vậy chắc chắn là sẽ giảm f khi khống chế step size (để phòng trường hợp giống như trước mặt là dốc xuống nhưng xa hơn thì con đường dốc ngược lên lại) và cũng thỏa linearized constraint (again, điều này đồng nghĩa nếu khống chế step size thì nó sẽ thỏa constraint thật) thì như vậy rõ ràng x không thể là mininizer được.
>
>
>
> Nhưng liệu ta có bỏ xót điều gì, ví dụ như x nào đó không thỏa KKT, những vẫn có thể là minimizer không. Câu trả lời là có, nhưng rất hiếm, và chính cái điều kiện gọi là LICQ đã đảm bảo ràng với KKT, ta không bỏ xót ứng cử viên nào. Rõ ràng là với LICQ, thông qua cái lập luận trên, nếu x ko thỏa KKT thì chắc chắn nó không phải là minimizer, vì chỉ cần đi theo cái hướng s trong ℱ(x\*) một step size rất nhỏ, là sẽ giảm thêm f và vẫn feasible.
>
>
>
> Vậy, quay lại đây, ta đặt vấn đề: Thế thì trong các ứng cử viên đó, cần loại bỏ thêm, để có danh sách rút gọn (ví dụ vậy), thì loại bỏ theo tiêu chí gì.
>
>
>
> Câu trả lời là ta sẽ chia mấy thằng ứng cử viên x\* ra hai phe: Một là phe mà khi đi theo mọi hướng linearized feasible w bất kì nào đó, hàm linearized f luôn tăng. Và hai là phe mà tồn tại hướng linearized feasible w khiến hàm linearized f không tăng.
>
>
>
> Và ta sẽ tập trung vào phe thứ hai, vì trong đám này, rất có thể xảy ra tình trạng: Đi theo w không làm tăng linearized f, nhưng **sự thật lại đang giảm f**. Điều này khác với phe 1, vì phe 1 là theo mọi hướng linearized feasible direction w thì linearized f luôn tăng, mà như vậy thì chỉ cần khống chế step size thì nhất định f thật cũng tăng.
>
>
>
> Và do đó, người ta mới quan tâm về tập các linearized feasible direction (∈ ℱ(x\*)) khiến linearized f không tăng, mà điều này (linearized f không tăng) thể hiện bởi: ∇f(x\*)ᵀw = 0.
>
>
>
> Câu trong sách: "For the directions w ∈ F(x∗) for which wT∇f(x ∗) = 0, we cannot determine from first derivative information alone whether a move along this direction will increase or decrease the objective function f . Second-order conditions examine the second derivative terms in"
>
>
>
> chính là nói "với w linearized feasible direction, có tính chất khi linearized f không tăng thì TA KHÔNG BIẾT NÓ CÓ THẬT SỰ LÀM GIÚP f KHÔNG TĂNG HAY LÀ ĐANG LÀM GIẢM HÀM f.
>
>
>
> Và để check var cái đám candidate của phe 2, ta sẽ dùng đạo hàm cấp hai của Lagrangian. Vì nó sẽ cho ta biết, đi theo linearized feasible w khiến **linearized f** không tăng, nhưng **true f** thì giảm hay tăng. Và những hướng này (linearized feasible w khiến **linearized f** không tăng) người ta gọi là **undecided direction.**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú cực kỳ chi tiết, chính xác và thể hiện sự hiểu biết sâu sắc về mặt bản chất hình học lẫn đại số của điều kiện KKT và lý do cần đến điều kiện bậc hai. Bạn chỉ cần rà soát lại vài lỗi chính tả nhỏ (như 'hn2h học', 'gỉai thích') để bài viết hoàn hảo hơn.

<br>

<a id="node-jebihq1"></a>

#### Critical cone — definition
<sub>Nón tới hạn — định nghĩa</sub>

<p align="center"><kbd><img src="assets/7gm57itms5m.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, gs định nghĩa ra cái gọi là Critical Cone C(x\*, λ\*):
>
>
>
> Cùng phân tích để hiểu cái tập này vì khi không hiểu rõ các định nghĩa thì sẽ dễ dẫn tới confuse sau này.
>
>
>
> Thật ra chỉ cần hiểu 𝒞(x\*, λ\*) là tập con của ℱ(\*). Mà ℱ(x\*) đã phân tích chán chê để hiểu ngắn gọn, nó chứa các linearized feasible direction, tức các hướng mà x\* + w sẽ thỏa các linearized constraint. Để hiểu 𝒞, ta thử lướt lại quy trình xây dựng ℱ.
>
>
>
> Ví dụ có 3 ràng buộc c1(x) = 0, c2(x) ≥ 0, c3(x) ≥ 0
>
>
>
> Ta đi xây dựng ℱ(x\*), theo định nghĩa, nó chứa d đến từ 2 nhóm:
>
>
>
> Nhóm 1: d khiến ∇ci(x\*)ᵀd = 0 với i ∈ ℰ
>
>
>
> Dịch nghĩa: Tại x\*, xét các ràng buộc đẳng thức mà nó đang thỏa, ở đây vì x\* feasible nên dĩ nhiên c1(x\*) = 0. Ta đặt câu hỏi: Đi hướng d nào khiến c1^(d) = c1(x\*) + ∇c1(x\*)ᵀd vẫn bằng 0, lấy mấy cái d đó bỏ vào ℱ(x\*)
>
>
>
> Hình ảnh: Với dạng ràng buộc này, cơ bản là ta có 1 cái tường và phải đi trên các thành tường, không được quẹo đi đâu (vì c1(x) = 0, giống như tập x ∈ R² thỏa x1 + x2 = 0 trở thành 1 đường thẳng, x phải đi trên đó)
>
>
>
> Nhóm 2: d thỏa ∇ci(x\*)ᵀd ≥ 0 với i ∈ 𝒜(x\*) ∩ ℐ
>
>
>
> Dịch nghĩa: Tại x\*, trong c2 c3, cái nào đang active? Ví dụ c2 active c3 không active.
>
>
>
> Hình ảnh: Với dạng ràng buộc này, thì chúng quy định chỉ được đi lòng vòng trong phạm vi 1 một bên của một bức tường 
>
>
>
> Vậy thì ta sẽ xét c2 thôi, và đặt câu hỏi: với c2(x\*) = 0, thì đi hướng nào khiến c2^(d) = c2(x\*) + ∇c2(x\*)ᵀd vẫn lớn hơn hoặc 0.
>
>
>
> Và giả sử câu trả lời là d1, d2, d3 (trong đó giả sử d1,d2 kiến ∇c2(x\*)ᵀd &gt; 0, và d3 khiến ∇c2(x\*)ᵀd3 = 0) ta bỏ đám d1,d2,d3 này vào ℱ(x\*)
>
>
>
> HÌnh ảnh: Ta chỉ xét các ràng buộc nào mà tại điểm x\*, ta đang ở trạng thái đụng vách. Và xét các hướng men theo tường hoặc đi vào trong (còn mấy cái ràng buộc mà chưa đụng vách, thì dĩ nhiên có thể đi tùy ý nên không xét làm gì)
>
>
>
> ---
>
>
>
> Vậy thì, trong các d thuộc ℱ(x\*), ta chọn ra những thằng nào để có 𝒞(x\*, λ\*)?
>
>
>
> Nhóm 1 lấy hết.
>
>
>
> Nhóm 2: → Chính là nhìn vào case thứ 2: Nơi ta lấy cả d1,d2,d3. Thì với 𝒞 TA CHỈ LẤY CÁI d3.
>
>
>
> Tuy nhiên, 𝒞 làm thêm một bước nữa: Là nó xét λ. Nếu tại x\*, ràng buộc active = c2(x\*) = 0 = tức "đã chạm tường c2". Thì xem λ có dương không. Nếu dương, ta loại d1,d2. Chỉ lấy d3. Còn nếu λ = 0 thì lấy hết d1,d2,d3.
>
>
>
> Ý nghĩa của sự khác nhau:
>
>
>
> ℱ. Ràng buộc tại c2 active: c2(x\*) = 0: chọn hướng w tạo với ∇c2(x\*) góc nhọn hoặc vuông. Hình ảnh, với bức tường c2, tại x\* đã đụng vách, thì ta chỉ xét các hướng đi ngang men theo vách (tạo góc vuông với ∇c2) hoặc đi vô lại (tạo góc nhọn với ∇c2)
>
>
>
> 𝒞: Ràng buộc tại c2 active. HÌnh ảnh: với bức tường c2, tại x\* đã đụng vách. Thì xem λ, đại diện cho lực ép, nếu lực cản đang dương, thì ta chỉ xét hướng đi ngang men theo vách (tạo góc vuông với ∇c2). Còn lực cản đang = 0 thì cứ cho đi vô lại bên trong hay đi men theo vách đều được.
>
>
>
> Trong lập luận trên ta cần nhớ rằng, ví dụ nói constraint c2(x) ≥ 0, thì ∇c2 sẽ vuông góc với boudary c2(x) = 0 và HƯỚNG VÔ TRONG, vì sao? Vì đi theo ∇c2 sẽ tăng c2. Tại vách, c2(x) = 0. nếu đi ngược vô trong theo ∇c2 thì c2(x) mới tăng lên để c2(x) trở thành &gt; 0.
>
>
>
> Như vậy trong 𝒞(x\*, λ\*) sẽ khác ℱ ở chỗ:
>
>
>
> ℱ tìm trong c2,c3, cái nào active. Thì lấy hết d1,d2,d3 khiến ∇c2Td ≥ 0 sẽ có:
>
>
>
> 𝒞 thì tìm trong c2,c3, cái nào active (là c2), → check λ2. Nếu = 0 thì lấy hết d1,d2,d3 khiến ∇c2Td ≥ 0. Nhưng nếu dương thì chỉ lấy d3, là cái khiến ∇c2Td = 0
>
>
>
> Hình ảnh:
>
>
>
> ℱ: Hỏi (trong các constraint) cái nào đụng tường (bao gồm equality constraint, và active inequality constrain). Sau đó, lấy các hướng đi men tường với equality constraint, và đi ngang hoặc quay vô với active inequality constraint.
>
>
>
> 𝒞: Hỏi: (trong các constraint), cái nào đụng tường (bao gồm equality constraint, và active inequality constrain). Sau đó, lấy các hướng đi men tường với equality constraint. Còn với inequality constraint thì xem thử có đang bị dí ép mạnh vào tường ko. Nếu có thì chỉ được đi men tường. Còn không thì có thể đi ngang hoặc quay vô.
>
>
>
> Do đó trong 12.53:
>
>
>
> Dòng 1: Chính là xem các trường hợp đụng tường thuộc diện equality constraint, lấy hết hướng đi men tường (∇ci(x\*)ᵀw = 0)
>
>
>
> Dòng 2: Chính là xem các trường hợp đụng tường thuộc diện inequality constrain, và đang bị dí mạnh vào tường (λi\* &gt; 0). Với case này, ta chỉ được đi men theo tường (∇ci(x\*)ᵀw = 0)
>
>
>
> Dòng 3: Chính là xem các ca đụng tường thuộc diện inequality constraint nhưng không có lực ép, nên có thể đi men theo tường hoặc quay vô trong đều được.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú giải thích rất chính xác và trực quan về Critical Cone thông qua ví dụ cụ thể, đặc biệt là phần minh họa hình học và ý nghĩa vật lý của nhân tử Lagrange $\lambda^*$. Bài viết xuất sắc, không có điểm yếu nào đáng kể về mặt lý thuyết toán học tối ưu.

**🔗 See also:** [Critical cone — linearized feasible direction set](#node-169mbi2)

<br>

<a id="node-yaiknjh"></a>

##### Critical cone — orthogonality to objective gradient
<sub>Nón tới hạn — tính trực giao với gradient hàm mục tiêu</sub>

<p align="center"><kbd><img src="assets/fg8rk4kkrxb.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý là như sau:
>
>
>
> Tác giả nói với định nghĩa của 𝒞(x\*, λ\*) thì nếu w ∈ 𝒞(x\*, λ\*) thì λ\*i ∇ci(x\*)ᵀw = 0 ∀ i ∈ ℰ ∪ ℐ. Vì sao?
>
>
>
> (vì định nghĩa của 𝒞(x\*, λ\*) chứa: Hướng w khiến: 
>
>
>
> với equality constraint, thì ∇ci(x\*)ᵀw = 0
>
>
>
> với inequality constraint "đang bị ép dính tường λ\*i &gt; 0" thì ∇ci(x\*)ᵀw = 0
>
>
>
> với inequality constraint "chưa dính tường λ\*i = 0" thì ∇ci(x\*)ᵀw ≥ 0
>
>
>
> Vậy với mỗi constraint nói trên, ta đều có λ\*i × ∇ci(x\*)ᵀw có tính chất là ít nhất một thừa số = 0, nên λ\*i × ∇ci(x\*)ᵀw = 0 ∀ i ∈ ℰ ∪ ℐ.  (1)
>
>
>
> ---
>
>
>
> Và đoạn tiếp theo cũng dễ hiểu, đó là ta xét lại cái điều kiện stationary condition của KKT
>
>
>
> ∇\_x L(x\*, λ\*) = 0
>
>
>
> ⇔ ∇f(x\*) - Σi λ\*i ∇ci(x) = 0
>
>
>
> ⇔ ∇f(x\*) = Σi λ\*i ∇ci(x) 
>
>
>
> Nhân hai vế cho w ∈ 𝒞(x\*, λ\*)
>
>
>
> ⇔ wT∇f(x\*) = wT Σi λ\*i ∇ci(x\*) 
>
>
>
> ⇔ wT∇f(x\*) = Σi λ\*i wT∇ci(x\*) 
>
>
>
> Và với kết quả (1) thì điều kiện stationary trở thành wT∇f(x\*) = 0

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú của bạn cực kỳ xuất sắc, giải thích trực quan và chính xác bản chất của định nghĩa hình nón tới hạn (critical cone). Các bước biến đổi từ điều kiện tối ưu KKT (stationary) sang hệ thức cuối cùng được trình bày rất rõ ràng, chi tiết và dễ hiểu.

<br>

<a id="node-d7g2kxg"></a>

###### Critical cone — geometric illustration
<sub>Nón tới hạn — minh họa hình học</sub>

<p align="center"><kbd><img src="assets/lsxgj6zehga.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8ug8imrusoo.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng phân tích cái hình này để hiểu thêm lần nữa ℱ(x\*) - linearized feasible direction set khác 𝒞(x\*, λ\*) - critical cone thế nào:
>
>
>
> Đầu tiên, objective là f(x) = x1, ∇f(x) = (1,0)ᵀ.
>
>
>
> hình vẽ cho thấy -∇f hướng từ trái sang phải, mình cho là đang vẽ sai, đây là hướng của ∇f, nên -∇f phải ngược lại, đi từ phải sang trái.
>
>
>
> Ràng buộc inequality x2 ≥ 0, hình ảnh chính là x chỉ được nằm trong cái nửa mặt phẳng phía trên
>
>
>
> Ràng buộc c2(x) ≥ 0 ⇔ 1 - (x1 - 1)² - x2² ≥ 0, hình ảnh chính là x chỉ được nằm trong phạm vi hình tròn. Tính thử ∇c2: \[-2(x1-1), -2x2\]ᵀ ⇒ ∇c2(\[1,1\]) = (0,-2) chỉ vào trong (vector xanh dương)
>
>
>
> x\* là điểm nào: Theo lập luận trực giác của KKT, nó là điểm mà ko thể đi theo hướng nào tạo góc tù với ∇f(x\*) và tạo góc vuông hoặc nhọn với ∇ci(x\*)
>
>
>
> Hay tưởng tượng có lực đẩy của gió thổi từ phải sang trái, và ta bị ràng buộc đi trong phạm vi nửa bán cầu phía trên, thì ta sẽ bị đẩy đi đâu? Dễ thấy chính là điểm (0,0)
>
>
>
> Vậy ℱ(x\*) là gì:
>
>
>
> Theo định nghĩa, ta sẽ hỏi:
>
>
>
> Tại x\*, ràng buộc inequality nào đụng vách: Cả c1, và c2 đều đụng vách (nên 𝒜(x\*) = {1,2}, cả hai inequality constraint đều active tại x\*)
>
>
>
> Vậy thì đi hướng d nào sẽ có ∇c1(x\*)ᵀd và ∇c2(x\*)ᵀd ≥ 0:
>
>
>
> ∇c1(x\*) = (0,1)ᵀ (trên hình là vector tím)
>
>
>
> ∇c2(x\*) = \[-2(0-1), 0\]ᵀ = (2,0)ᵀ, mình vẽ vector xanh lục hướng vào tâm đường tròn)
>
>
>
> Vậy, d hợp với hai vector này góc nhọn hoặc vuông chính là mọi hướng trong góc phần tư ở trên bên phải
>
>
>
> Còn 𝒞(x\*, λ\*)?
>
>
>
> Ta phải xem tại x\*, dù đều bị dính vách, nhưng cái nào đang bị ép với lực dương?
>
>
>
> Dựa vào ∇\_x L(x\*, λ\*) = 0, ta giải tìm λ\*1, λ\*2:
>
>
>
> ∇f(x\*) - λ\*1 ∇c1(x\*) - λ\*2 ∇c2(x\*) = 0
>
>
>
> (1,0)ᵀ - λ\*1 (0,1)ᵀ - λ\*2 (2,0)ᵀ = 0
>
>
>
> ⇔ 1 - 2λ\*2 = 0 & 0 - λ\*1 = 0
>
>
>
> ⇒ λ\*2 = 1/2, λ\*1 = 0, tức λ\* = (0, 1/2)
>
>
>
> Như vậy, trong hai constraint dính tường, thì cái c2 là bị ép với lực dương. Do đó chỉ được đi men theo vách. Còn c1 thì dù dính tường nhưng chưa bị ép, thành ra đi vào trong cũng được.
>
>
>
> Do đó tại x\* = (0,0), theo constraint c2 ta chỉ có thể đi men vách tường tại x\* (theo hướng lên hoặc xuống). Nhưng theo constraint c1, thì trong hai hướng này ta chỉ có thể đi lên trên. Thành ra critical cone chính là cái vector c trong hình

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú có trực giác vật lý rất tốt và tính toán toán học hoàn toàn chính xác về các tập hợp và nhân tử Lagrange. Tuy nhiên, bạn đã nhìn nhầm hướng mũi tên $-\nabla f$ trong sách (thực tế nó hướng sang trái là đúng) và vẽ nhầm vector $\nabla c_1(x^*)$ thành hướng nằm ngang thay vì thẳng đứng lên trên.

<br>

<a id="node-65rewas"></a>

###### Theorem 12.5 — statement and intuition
<sub>Định lý 12.5 — phát biểu và trực giác</sub>

<p align="center"><kbd><img src="assets/iqq18q0oh89.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sf1sw97e0o.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/q23b4nzdzwm.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/w2npzmof8d9.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng tìm hiểu về định lý điều kiện cần bậc hai của bài toán tối ưu có ràng buộc.
>
>
>
> Đầu tiên, định lý này về đại ý nói rằng: Giả sử ta có x\* là điểm đã thỏa KKT (điều kiện cần bậc nhất), và điều kiện LICQ (tức constraint qualification) thỏa thì nếu xét hướng w thuộc critical cone, thì quadratic form của Hessian của Lagrangian tại x\*, tức wT \[∇²_xx ℒ(x\*, λ\*)\] w phải không âm.
>
>
>
> Vậy đầu tiên, mình có thể hiểu về mặt trực giác định lý này nói rằng: Xét các hướng của critical cone, là những hướng feasible mà xấp xỉ tuyến tính hàm f không tăng thì theo hướng đó, hàm Lagrangian tại x\* phải là **cong lên** (hay đúng hơn là **không được cong xuống**) nếu như x\* là minimizer.
>
>
>
> Để hiểu ý nghĩa của theorem này có lẽ nên ôn nhanh định nghĩa của critical cone 𝒞(x\*, λ\*) mà trong note trước mình đã có kết quả là w thuộc tập này sẽ thỏa wT∇f(x\*) = 0.
>
>
>
> Nói ngắn gọn thì critical cone 𝒞(x\*, λ\*) sẽ chứa các vector w thỏa hết các tiêu chí sau:
>
>
>
> Với các ràng buộc đẳng thức ci(x) = 0 i ∈ ℰ thì wT∇ci(x\*) = 0
>
>
>
> Với ràng buộc đẳng thức đang active tại x\*, tức ci(x\*) = 0, i ∈ ℐ thì xem có đang bị ép dính tường với lực dương hay khong (λ\*i &gt; 0), nếu có thì w sẽ thỏa wT∇ci(x\*) = 0. Còn nếu λ\*i = 0 thì thôi, w chỉ cần wT∇ci(x\*) ≥ 0.
>
>
>
> Để rồi với định nghĩa như vậy, xét một w ∈ 𝒞(x\*, λ\*), thì:
>
>
>
> với mọi ràng buộc đẳng thức i ∈ ℰ, wT∇ci(x\*) = 0, nên đương nhiên λi\* × wT∇ci(x\*) = 0
>
>
>
> và với mọi ràng buộc bất đẳng thức i ∈ ℐ thì λi\* × wT∇ci(x\*) = 0 do nếu active thì thừa số thứ hai bằng 0, mà không active thì λ\*i = 0
>
>
>
> Nên cộng vế theo vế ta sẽ có:, Σi∈ℰ∪ℐ \[λi\* × wT∇ci(x\*)\] = 0 ⇔ wT Σi (λi\* × ∇ci(x\*)) = 0
>
>
>
> Và điều kiện stationary mà x\* đang thỏa trở thành wT\[∇f(x\*) - Σi (λi\* × ∇ci(x\*))\] = 0 ⇔ wT∇f(x\*) - wT \[Σi (λi\* × ∇ci(x\*))\] = 0 ⇔ wT∇f(x\*) = 0
>
>
>
> và **Ý NGHĨA QUAN TRỌNG CỦA ĐIỀU NÀY** **LÀ NẾU TA ĐI THEO HƯỚNG** w, **TỪ** x\* **ĐỂ ĐẾN** x\*+w, **TA SẼ THẤY XẤP XỈ BẬC NHẤT CỦA F KHÔNG TĂNG**
>
>
>
> f(x\* + w) ≈ f(x\*) + ∇f(x\*)ᵀw = f(x\*) + 0 = f(x\*)
>
>
>
> **KHIẾN TA KHÔNG BIẾT RẰNG VỚI CÁC LIEARIZED FEASIBLE DIRECᵀION NÀY** (vì w thuộc 𝒞(x\*, λ\*) là tập con của linearized feasible direction ℱ(x\*)), **THÌ LIỆU RẰNG CÓ THỂ GIẢM HAY TĂNG HÀM F**.
>
>
>
> Chú ý là kết quả này cũng làm rõ khác nhau giữa linearized feasible direciton set ℱ(x\*) và critical cone 𝒞(x\*, λ\*):
>
>
>
> Bốc w từ ℱ(x\*), đi từ x\* theo hướng w thì sẽ dẫn đến hai trường hợp: một là xấp xỉ tuyến tính của f sẽ tăng và hai là xấp xỉ tuyến tính của f giữ nguyên.
>
>
>
> Trong khi đó, critical cone chỉ lấy w khiến xấp tuyến tính của f giữ nguyên, và vì xấp tuyến tính của f giữ nguyên thì ta không biết liệu là trong thực tế hàm f thật liệu có đang giảm hay đang tăng. Do đó mới lôi các hướng w này ra để mà xét riêng. Và critical cone 𝒞(x\*) là tập con của linearized feasible direction ℱ(x\*)
>
>
>
> Và đối với các hướng này, **cần đến đạo hàm bậc hai** để xét tới độ cong của Hessian hàm f (và ta sẽ thấy nó cũng là Hessian hàm Lagrangian) để xác định xem là hàm f sẽ tăng hay giảm, từ đó kết luận x\* có phải là minimizer không.
>
>
>
> ---
>
>
>
> Cùng tìm hiểu phần chứng minh:
>
>
>
> Ý tưởng của cách chứng minh là: Ta giả sử x\* là minimizer của bài toán. Sau đó xét việc ta đi từ x\* theo hướng w ∈ 𝒞(x\*, λ\*) sao cho đến được z vẫn feasible. Thì vì tính chất của critical cone nên sẽ khiến ta có kết quả là ℒ(zk, λ\*) = f(zk) - Σi λ\*i ci(zk) = f(zk)
>
>
>
> Và dùng xấp xỉ bậc hai của Lagrangian ta sẽ có kết quả là vì x\* là mininizer nên bắt buộc quadratic form của Hessian Lagrangian phải không âm.
>
>
>
> Đoạn khó nhất là hiểu được khúc gs nói về việc dùng kĩ thuật mà ông đã từng làm trong phần chứng minh bổ đề 12.2, với đại ý là ta CHỌN một chuỗi các giá trị tk dương và từ đó tạo nên chuỗi các điểm zk tiến dần về x, thể hiện bởi lim k → ∞ (zk - x\*) / tk = w hay zk - x\* = tk w + o(tk)
>
>
>
> Hiểu đại khái là: ta biết rằng w, chỉ là chỉ một hướng đi. Nếu từ x\*, đi theo hướng w, ta sẽ đến 1 điểm mới, nằm trên hướng w, nhưng cụ thể là tới đâu thì còn tùy vào step size, là scalar t: x\* + t × w. Vậy thì, tuy w là linearized feasible direction (thuộc critical cone cũng là thuộc ℱ) nhưng không có nghĩa là cứ đi theo hướng này là sẽ mãi feasible. Do đó, hiểu đại ý là, khi đi theo hướng w, step size t để đến x\* + tw, ta sẽ cần phải điều chỉnh, bẻ lái (đi thêm) để giữ trạng thái feasible và thể hiện cái điều đó bằng việc cộng thêm o(t): x\* + t w + \[điều chỉnh\] = z.
>
>
>
> Và ta hình dung trong ví dụ bữa trước nơi mà w ∈ 𝒞 là tia vuông góc với đường tròn tại x\* = (0,0). Thì hình dung rằng bắt đầu với t0, x\* + t0 w sẽ đưa ta ra khỏi đường tròn một khoảng tương đối lớn, điều này vi phạm yêu cầu feasible, và như vừa nói, ta sẽ cần bẻ lái (một mức kha khá) để có z0 vẫn feasible. Như vậy z0 - x\* = t0 w + \[bẻ lái\]\_0. Tiếp xét t1 nhỏ hơn, thì dễ thấy mức bẻ lái sẽ ít hơn, để có z1 gần x\* hơn. Tiếp tục vậy, với tk đủ nhỏ, thì mức bẻ lái rất nhỏ, và zk tiếp cận x\*.
>
>
>
> Quá trình này chính là hình ảnh của zk - x\* = tk w + \[mức bẻ lái = o(tk)\]: khi k càng lớn, mức bẻ lái ngày càng nhỏ, và zk ngày càng gần x\*.
>
>
>
> Xét ci(zk), khai triển Taylor = ci(x\*) + ∇ci(x\*)ᵀ(zk - x\*) + term bậc cao
>
>
>
> = ci(x\*) + ∇ci(x\*)ᵀ(tj w + o(tk)) + term bậc cao
>
>
>
> = ci(x\*) + ∇ci(x\*)ᵀ(tj w) + ∇ci(x\*)ᵀ o(tk) + term bậc cao
>
>
>
> = ci(x\*) + tj ∇ci(x\*)ᵀw + ∇ci(x\*)ᵀ o(tk) + term bậc cao
>
>
>
> Và nếu như ta có xem phần chứng minh bổ đề 12.2, ta sẽ thấy cách chọn chuỗi tk có đặc điểm là khi k càng lớn, zk càng gần x\* và mức bẻ lái càng nhỏ thì ∇ci(x\*)ᵀ o(tk) + term bậc cao → 0
>
>
>
> Giúp ta có: ci(zk) = ci(x\*) + tj ∇ci(x\*)ᵀw
>
>
>
> ⇔ ci(zk) = 0 + tj ∇ci(x\*)ᵀw (do constraint ci đang active tại x\*)
>
>
>
> Vậy ci(zk) = tj ∇ci(x\*)ᵀw
>
>
>
>
>
> ---
>
>
>
> Ta mới làm tiếp bằng cách xấp xỉ bậc 2 hàm Lagrangian quanh x\* (trong sách dùng khai triển Taylor nhưng mình thấy dùng xấp xỉ sẽ gọn hơn vì dù gì thì khi zk → x\* thì term bậc cao cũng sẽ có thể bỏ đi)
>
>
>
> ℒ(zk, λ\*) ≈ ℒ(x\*, λ\*) + ∇\_x ℒ(x\*, λ\*)(zk - x\*) + (1/2) (zk - x\*)ᵀ \[Hessian của ℒ tại x\*\] (zk - x\*)
>
>
>
> vì x\* đang giả định là minimizer dĩ nhiên nó phải thỏa KKT, nên ∇\_x ℒ(x\*, λ\*) = 0:
>
>
>
> ℒ(zk, λ\*) ≈ ℒ(x\*, λ\*) + (1/2) (zk - x\*)ᵀ \[Hessian của ℒ tại x\*\] (zk - x\*)
>
>
>
> Xét ℒ(zk, λ\*), nó sẽ bằng f(zk) - Σi λ\*i ci(zk) = f(zk) - Σi λ\*i tj ∇ci(x\*)ᵀw
>
>
>
> Và với tính chất của critical cone direction mình đã ôn lại lúc đầu thì Σi λ\*i tj ∇ci(x\*)ᵀw = 0 dẫn đến ℒ(zk, λ\*) = f(zk)
>
>
>
> Còn ℒ(x\*, λ\*) thì = f(x\*) - Σi λ\*i ci(x\*) mà với việc x\* thỏa KKT thì complementary condition của KKT đã buộc Σi λ\*i ci(x\*) = 0 rồi. Nên ta có ℒ(x\*, λ\*) thì = f(x\*)
>
>
>
> Vây ℒ(zk, λ\*) ≈ ℒ(x\*, λ\*) + (1/2) (zk - x\*)ᵀ \[Hessian của ℒ tại x\*\] (zk - x\*)
>
>
>
> trở thành
>
>
>
> f(zk) ≈ f(x\*) + (1/2) (zk - x\*)ᵀ \[Hessian của ℒ tại x\*\] (zk - x\*)
>
>
>
> Và với zk tiến tới rất gần x\*, ta có thể thay xấp xỉ bằng dấu bằng luôn (vì trong khai triển taylor, các term bậc 3 trở lên sẽ → 0)
>
>
>
> f(zk) = f(x\*) + (1/2) (zk - x\*)ᵀ \[Hessian của ℒ tại x\*\] (zk - x\*)
>
>
>
> Như vậy, tới đây, với việc từ ban đầu ta đã giả định x\* là minimizer của bài toán, thì f(x\*) phải ≤ f(zk), suy ra
>
>
>
> (1/2) (zk - x\*)ᵀ \[Hessian của ℒ tại x\*\] (zk - x\*) ≥ 0
>
>
>
> ⇔ (1/2) (tk w)ᵀ \[Hessian của ℒ tại x\*\] (tk w) ≥ 0
>
>
>
> ⇔ (1/2) (tk)² wT \[Hessian của ℒ tại x\*\] w ≥ 0
>
>
>
> ⇔ wT \[Hessian của ℒ tại x\*\] w ≥ 0. Tới đây ta đã chứng minh xong.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Bài viết thể hiện trực giác hình học xuất sắc, đặc biệt là cách giải thích dễ hiểu về việc điều chỉnh hướng đi ('bẻ lái') của chuỗi $z_k$. Tuy nhiên, có một chi tiết chưa chính xác khi khẳng định $c_i(z_k) = 0$, vì thực tế $c_i(z_k) = t_k 
abla c_i(x^*)^T w$ và nó chỉ triệt tiêu khi nhân với $\lambda_i^*$ trong biểu thức Lagrangian.

<br>

<a id="node-dxoyw3c"></a>

###### Theorem 12.6 — statement and motivation
<sub>Định lý 12.6 — phát biểu và động lực</sub>

<p align="center"><kbd><img src="assets/r7obdfsv2yg.png" width="80%"></kbd></p>

> [!NOTE]
> Tìm hiểu định lý điều kiện đủ bậc hai của bài toán tối ưu có ràng buộc.
>
>
>
> Đầu tiên, định lý này đại ý nói rằng, nếu ta có điểm x\* thỏa KKT (đã thỏa điểu kiện cần, là ứng cử viên cho solution) thì nếu như xét hướng w của critical cone, mà có đặc điểm là quadratic form của Hessian Lagragian tại x\* đều dương, thì x\* đích thị là strict minimizer (tức là solution của bài toán tối ưu).
>
>
>
> ---
>
>
>
> Trước khi cùng tìm hiểu phần chứng minh, ôn lại tí xíu về crtitical cone, cũng như active recall để có trực giác về toàn bộ quá trình liên kết giữa KKT, điều kiện cần bậc nhất và bậc hai, từ để có thể hình dung ý nghĩa của đặc điểm trên:
>
>
>
> Trước tiên nên nói về linearized feasible direction ℱ(x\*), là tập hợp các hướng đi (vector d) sao cho khi đi từ x\* đến x\* + d một step size nhỏ thì xấp xỉ tuyến tính của hàm constraint bằng không đối với constraint đẳng thức và không giảm đối với constraint bất đẳng thức để từ đó (với step size nhỏ thì) x\* + d vẫn feasible.
>
>
>
> Và việc x\* thỏa KKT thì theo lập luận trực giác bữa trước, tại x\*, không thể đi theo hướng linearized feasible nào để giảm f được. Mà về mặt toán học điều này cũng dễ thấy:
>
>
>
> x\* thỏa KKT, nên thỏa stationary conditon: ∇f(x\*) - Σi λi ∇ci(x\*) = 0 ⇔ ∇f(x\*) = Σi λi ∇ci(x\*)
>
>
>
> linearized f tại x\*+d = f(x\*) + ∇f(x\*)ᵀd = f(x\*) + \[Σi λi ∇ci(x\*)\]ᵀd
>
>
>
> = f(x\*) + Σi λi \[∇ci(x\*)ᵀd\]. 
>
>
>
> Và với việc d là linearized feasible như trên đã nói, đi từ x\* đến x\* + d không làm giảm hàm constraint, tức ∇ci(x\*)ᵀd ≥ 0 ∀i ∈ ℰ ∪ ℐ, và cùng với constraint λi ≥ 0, ta có 
>
>
>
> Vậy linearized f tại x\*+d = f(x\*) + Σi λi \[∇ci(x\*)ᵀd\] ≥ f(x\*).
>
>
>
> Như vậy nếu đi từ x\* một step size nhỏ theo hướng d ∈ ℱ(x\*), ta sẽ vẫn feasible, và chia ra hai trường hợp: i) là nếu linearized f tăng thì hàm f cũng sẽ tăng, điều này cho kết luận theo hướng này chắc chắn sẽ luôn đi lên cao hơn so với x\*. ii) nếu linearized f giữ nguyên, thì ta không kết luận được gì rằng f liệu có cũng giữ nguyên hay không. Vì vẫn có thể xảy ra rằng tuy linearized f giữ nguyên nhưng f thật ra đang giảm.
>
>
>
> Chính vì vậy, ta sẽ xét các hướng d ∈ ℱ mà theo hướng đó, linearized f không tăng: Tức f(x\*) + ∇f(x\*)ᵀd = f(x\*) ⇔ ∇f(x\*)ᵀd = 0. Đây chính là critical cone.
>
>
>
> Vậy thì điều kiện cần bậc hai hôm trước đã nhận định rằng, nếu như xét các hướng này mà độ cong âm, tức quadratic form của Hessian của Lagrangian tại x\* âm, thì ứng cử viên x\* (đã thỏa KKT) sẽ bị loại. Vì lúc này đạo hàm bậc hai cho thấy khi đi theo hướng critical cone w, hàm f xấp xỉ bậc hai giảm thêm f(x\*) + ∇f(x\*)ᵀd + (1/2) dT ∇²ℒ(x\*, λ) d &lt; f(x\*).
>
>
>
> Tóm gọn lại là các điều kiện bậc nhất bậc hai này giống như quá trình ta sàng lọc ứng cử viên để tìm nghiệm của bài toán vậy:
>
>
>
> Vòng một là tìm điểm thỏa KKT: là xét điểm bất kì x, và đi theo hướng linearized feasible, nếu có thể để giảm linearized f đồng nghĩa có thể vẫn feasible và giảm f được → nó chắc chắn không phải solution, loại nó ra khỏi danh sách.
>
>
>
> Vòng hai, trong danh sách các ứng cử viên x\* đã thỏa KKT, thì đi hướng critical cone, lúc này thì xấp xỉ bậc nhất của f giữ nguyên nên không cho biết là f thật sẽ giảm hay tăng, nên ta phải dùng độ cong, thể hiện qua quadratic form (1/2) dT ∇²ℒ(x\*, λ) d. âm. Nếu nó âm, tức là hàm f giảm → tiếp tục loại nó ra khỏi danh sách
>
>
>
> Vòng ba, danh sách các điểm thỏa KKT, thỏa điều kiện cần bậc hai, thì nếu dT ∇²ℒ(x\*, λ) d dương, theorem này cho phép kết luận luôn solution.
>
>
>
> ---
>
>
>
> Note sau mình sẽ tìm hiểu phần chứng minh

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, thể hiện sự hiểu biết sâu sắc và trực giác tốt về điều kiện tối ưu (KKT, nón tới hạn và điều kiện đủ bậc hai). Bạn nên lưu ý thêm ký hiệu chính xác của các ràng buộc đẳng thức và bất đẳng thức khi viết biểu thức Lagrangian để hoàn thiện hơn.

**🔗 See also:** [Example 16.2 — first-order conditions and gradient derivation](./161_equality_constrained_quadratic_programs.md#node-uskk83z)

<br>

<a id="node-o77d3vi"></a>

###### Theorem 12.6 — proof (1/3): normalized critical cone
<sub>Định lý 12.6 — chứng minh (1/3): nón tới hạn chuẩn hóa</sub>

<p align="center"><kbd><img src="assets/p0jeqmiss89.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn đầu tiên hiểu đại ý thế này: Vì định lý này nói rằng nếu x\* thỏa mãn với mọi critical cone direction d ≠ 0, thì dT ∇²\_xx ℒ(x\*, λ\*) d đều dương thì x\* chính là strict local solution. Nói cách khác, chỉ cần d khác 0, dù nhỏ (norm nhỏ) mấy thì quadratic form này cũng đều dương.
>
>
>
> Thế thì giả sử ta đi tìm cái quadratic form dương nhỏ nhất có thể, thì nó sẽ là bao nhiêu?
>
>
>
> Câu trả lời là không thể tìm được.
>
>
>
> Vì như đã nói trên, chỉ cần critical cone d có norm khác 0, là quadratic form sẽ dương. mà khác 0 thì có thể là bất cứ giá trị cực kì nhỏ, nhỏ ơi là nhỏ tiến dần về 0 (miễn chưa = 0). 
>
>
>
> Do đó, người ta mới không xét với toàn bộ critical cone nữa. mà giới hạn lại, tìm trong các vector có norm = 1 thôi.
>
>
>
> Và như vậy, vector trong 𝒞^ (trong sách là 𝒞 gạch trên đầu) đều có norm bằng 1, nên cơ bản là ta chỉ tìm trong các vector d có hướng khác nhau (norm bằng nhau) xem cái nào khiến quadratic form nhỏ nhất. Và nhất định là sẽ ra con số dương hữu hạn (hình dung giống như ta xoay 1 cái vector độ dài 1 cho đến khi quadratic form nhỏ nhất thì sẽ có lúc tìm được, chứ nếu vừa xoay vừa thu nhỏ lại thì trên lí thuyết là cứ thu nhỏ mãi mãi vẫn sẽ không dừng được (giống như trong nghịch lý Zenon: có vô số điểm giữa ta tới bức tường, nên trên lí thuyết có vô số vector khác 0 dù nhỏ cỡ nào)
>
>
>
> Và con số này chính là σ. Nên σ = giá trị quadratic form dT ∇²\_xx ℒ(x\*, λ\*) d với d ∈ 𝒞^.
>
>
>
> Vậy dĩ nhiên ta có: Với mọi d ∈ 𝒞^, dT ∇²\_xx ℒ(x\*, λ\*) d ≥ σ
>
>
>
> thì vì 𝒞^ chỉ là thay vì lấy hết từ 𝒞, ta chỉ lấy những cái có norm = 1 thôi. Nên đương nhiên nếu ta bốc w từ 𝒞, đem chia cho ||w||, để có w' = w / ||w||, thì w' cũng thuộc 𝒞 (vì nó trùng hướng với w), nhưng cũng là thành viên của 𝒞^ (vì norm của c' = || (w/||w||) || = ||w|| / ||w|| = 1)
>
>
>
> Vậy với mọi w ∈ 𝒞, w' = w/||w|| ∈ 𝒞^, nên w'T ∇²\_xx ℒ(x\*, λ\*) w' ≥ σ
>
>
>
> tương đương: (w/||w||)ᵀ ∇²\_xx ℒ(x\*, λ\*) (w/||w||) ≥ σ
>
>
>
> Tới đây, (w/||w||) là gì, nó là vector w chia number (scalar) ||w||, nên = vector w nhân (1/||w||)
>
>
>
> nên (w/||w||)ᵀ  = (w (1/||w||))ᵀ = (1/||w||)ᵀ wT = = (1/||w||) wT (scalar mà chuyển vị thì bằng chính nó)
>
>
>
> nên cái ở trên tương đương tiếp:  (1/||w||) wT ∇²\_xx ℒ(x\*, λ\*) (w) (1/||w||) ≥ σ 
>
>
>
> và cái scalar  (1/||w||) ở đuôi muốn chuyển đi đâu tùy ý
>
>
>
> ⇔ (1/||w||²) (w)ᵀ ∇²\_xx ℒ(x\*, λ\*) (w) ≥ σ 
>
>
>
> ⇔ (w)ᵀ ∇²\_xx ℒ(x\*, λ\*) (w) ≥ σ ||w||² → Ta có 12.66

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Bài viết giải thích cực kỳ trực quan, chính xác từ bản chất hình học (lý do chuẩn hóa norm bằng 1 để tránh giá trị tiến về 0) cho đến các bước biến đổi đại số chi tiết. Điểm cộng lớn là cách liên hệ thực tế và giải thích phân rã vector rất dễ hiểu cho người tự học.

<br>

<a id="node-tn1n933"></a>

###### Theorem 12.6 — proof (2/3): contradiction setup and limiting direction
<sub>Định lý 12.6 — chứng minh (2/3): thiết lập phản chứng và hướng giới hạn</sub>

<p align="center"><kbd><img src="assets/prg79jzms3.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/q3f46ga7lm.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/fgtbjjw1sl.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là gs cho rằng ta sẽ chứng minh điều sau đây: là với mọi feasible sequence {zk} approaching x\* thì luôn có đặc điểm: f(zk) ≥ f(x\*) + (σ/4)||zk - x\*||² (1)
>
>
>
> Là sao? Chuỗi điểm di chuyển sao cho luôn feasible và tiếp cận dần điểm x\* thì có thể hình dung đây là các con đường đi trong feasible set và hướng đến x\*. Và mình muốn kết luận rằng (1) vì như vậy cho thấy f(zk) luôn lớn hơn f(x\*), giúp kết luận x\* là strict local minimizer.
>
>
>
> Và để chứng minh cái này, sẽ dễ hơn nếu chứng minh phủ định của nó không thể xảy ra: Ta giả sử tồn tại một chuỗi {zk} thỏa f(zk) &lt; f(x\*) + (σ/4)||zk - x\*||² và chứng minh điều này dẫn đến mâu thuẫn.
>
>
>
> ---
>
>
>
> TIếp theo, đại khái là chưa có lập gì, chỉ là ông Nocedal làm động tác chuẩn bị: Đặt ra cái gọi là limiting direction d theo 12.68. Hiểu đại khái là: Như đã nói, ta có chuỗi điểm / quỹ đạo đi lòng vòng trong feasible set và hướng về x\*, thì dĩ nhiên zk sẽ tiến ngày càng sát x\*, thì ta sẽ hình dung như sau: Bắn tia laser từ x\* đến zk trên quỹ đạo này, thì khi zk chạy trên quỹ đạo, tia laser này kiểu như quay lòng vòng, nhưng khi zk tiến đến x\*, tia này sẽ ổn định dần và "converge" về một tia nằm cố định, và ta sẽ đặt cái vector d có độ dài unit là cái vector có hướng bởi tia laser cố định này. Có nghĩa là, ta chỉ đang định nghĩa, đặt tên cho một cái hướng nối x\* tới zk mà nó là kết quả của việc cái tia laser sẽ dần dần trở nên cố định khi zk tiến về x\*.
>
>
>
> Và theo bổ đề 12.2 cũng như định nghĩa của feasible direction ℱ(x\*) thì d là ∉ ℱ(x\*): ý này có thể hiểu là, về mặt trực giác, với d định nghĩa d sẽ là feasible direction tức là hướng mà khi đi từ x\*, sẽ giúp linearized ci (các constraint equality hoặc constraint inequality mà đang active tại x\*) không giảm.
>
>
>
> Cái này lập luận như sau: Đầu tiên nhớ lại định nghĩa của linearized feasible direction ℱ(x\*), là tập các hướng w sao cho: nếu đi theo hướng đó thì linearized equality constraint (linearized của ci(x) với i ∈ ℰ) và linearized inequality constraint mà đang active tại x\* (linearized của ci(x) với i ∈ ℐ, và ci(x\*) = 0) sẽ không đổi, và điều này thể hiện bởi với các i này thì ∇ci(x\*)ᵀw = 0 với i ∈ ℰ và ∇ci(x\*)ᵀw ≥ 0 với i ∈ 𝒜(x\*) ∩ ℐ. Nên để chứng minh d ở trên ∈ ℱ(x\*) ta cần chứng minh ∇ci(x\*)ᵀd = 0 với i ∈ ℰ và ∇ci(x\*)ᵀd ≥ 0 với i ∈ 𝒜(x\*) ∩ ℐ. (2)
>
>
>
> Thế thì ta đang gọi zk là feasible point, mà như vậy thì đương nhiên nó sẽ thỏa constraint, với equality constraint i ∈ ℰ thì ci(zk) = 0 và inequality constraint i ∈ ℐ thì ci(zk) ≥ 0. 
>
>
>
> Khai triển Taylor các hàm ci với i ∈ ℰ hoặc i ∈ 𝒜(x\*) ∩ ℐ, và evaluate tại zk:
>
>
>
> ci(zk) = ci(x\*) + ∇ci(x\*)ᵀ(zk-x\*) + o(||zk-x\*||) (o(||zk-x\*||) là tất cả các term bậc 2 trở lên)
>
>
>
> chia hai vế cho ||z-x\*||
>
>
>
> ci(z)/||z-x\*|| = ci(x\*)/||z-x\*|| + ∇ci(x\*)ᵀ(z-x\*)/||z-x\*|| + o(||z-x\*||)/||z-x\*||
>
>
>
> Nhận xét: 
>
>
>
> i) Hạng tử đầu tiên của vế phải, phải bằng 0, vì ta đang xét các hàm ci với i ∈ ℰ hoặc i ∈ 𝒜(x\*) ∩ ℐ, nên ci(x\*) = 0
>
>
>
> ii) Khi cho zk → x\* thì ||z-x\*|| → 0, nhưng o(||z-x\*||), chứa các term bậc cao của ||z-x\*|| sẽ còn tiến về 0 nhanh hơn, nên o(||z-x\*||)/||z-x\*|| → 0
>
>
>
> iii) Khi cho zk → x\*, thì ∇ci(x\*)ᵀ(z-x\*)/||z-x\*|| chính là trở thành ∇ci(x\*)ᵀd theo định nghĩa của d ở trên
>
>
>
> Vậy khi zk → x\*, vế phải trở thành ∇ci(x\*)ᵀd
>
>
>
> iv) Vì zk feasible nên với i ∈ ℰ, ci(zk) = 0 và với i ∈ 𝒜(x\*) ∩ ℐ thì ci(zk) ≥ 0, nên lim zk → x\* \[ci(z)/||z-x\*||\] cũng vậy
>
>
>
> Vậy ta có khi zk → x\* thì ∇ci(x\*)ᵀd = 0 và ∇ci(x\*)ᵀd ≥ 0 với mọi i ∈ 𝒜(x\*) ∩ ℐ.
>
>
>
> Và theo (2) thì ta kết luận d chính là ∈ ℱ(x\*)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Bài viết thể hiện tư duy trực giác hình học xuất sắc (hình ảnh tia laser) và trình bày chứng minh toán học rất chặt chẽ, chính xác. Tuy nhiên, có một lỗi gõ máy nhỏ ở phần giữa khi ghi nhầm thành 'd là ∉ ℱ(x*)', mặc dù các bước chứng minh chi tiết bên dưới của bạn vẫn đi đúng hướng và kết luận đúng là 'd ∈ ℱ(x*)'.

<br>

<a id="node-g5d51xq"></a>

###### Theorem 12.6 — proof (3/3): taylor expansion and contradiction
<sub>Định lý 12.6 — chứng minh (3/3): khai triển Taylor và mâu thuẫn</sub>

<p align="center"><kbd><img src="assets/67j4yr21tto.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5dr0wy5mj6j.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vro8e0x65ai.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/t3to7mman2.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, note này ta sẽ hoàn thành phần chứng minh. Ôn lại chút xíu:
>
>
>
> Cái ta đang cố chứng minh là điều kiện đủ bậc hai của nghiệm bài toán tối ưu có ràng buộc: minimize f(x) s.t ci(x) = 0 với i ∈ ℰ và ci(x) ≥ 0 với i ∈ ℐ.
>
>
>
> Định lý này nói rằng nếu x\* có đặc điểm là quadratic form của Hessian của hàm Lagrangian tại x\* luôn dương với mọi critical cone direction w (wT ∇²\_xx ℒ(x\*, λ\*)w &gt; 0 ∀ w ∈ 𝒞(x\*, λ\*)) thì x\* chính là strict local minimizer (tức là x\* feasible và xét trong mọi điểm lân cận x\* thì f(x\*) là nhỏ nhất)
>
>
>
> Để tiện cho lát nữa, ta lấy ví dụ ta có 3 ràng buộc với một ràng buộc đẳng thức c1(x) = 0 và hai ràng buộc bất đẳng thức c2(x) ≥ 0, c3(x) ≥ 0 mà trong đó tại x\* chỉ có c2 active, tức c2(x\*) = 0 và c3(x\*) &gt; 0. Theo đó thì ta có chính là ℰ= {1}, ℐ = {2,3}, 𝒜(x\*) tức active set = set chứa index của ràng buộc đẳng thức và ràng buộc bất đẳng thức đang active tại x\*, sẽ là {1, 2}.
>
>
>
> Trong hình minh họa, constraint c2 active tại x\* nên x\* điểm mày xanh nằm trên đường màu tím (chính là bounadary của tập c2(x) ≥ 0) còn constraint c3 không active tại x\* nên x\* nằm sâu bên trong đường màu cam. (chú ý, ràng buộc bất đẳng thức sẽ yêu cầu x phải nằm trong nửa không gian mà vector gradient hướng vào, phân chia bởi các boundary).
>
>
>
> Cũng để tiện cho phần lập luận ta nói sẵn: Vì x\* được cho đã thỏa KKT, nên nó đã thỏa các điều kiện sau:
>
>
>
> Tồn tại λ\*i ≥ 0 với mọi i ∈ ℐ
>
>
>
> ∇ℒ(x\*, λ\*) = 0
>
>
>
> Σi∈ℰ∪ℐ λ\*ici(x\*) = 0
>
>
>
>
>
> ---
>
>
>
>
>
> Thế thì để chứng minh ý tưởng tổng quát là vầy: Muốn chứng minh tại x\* (với đặc điểm đề bài cho) có f nhỏ nhất thì cũng giống như ta muốn chứng minh rằng, ta đang đứng trước là một cái thung lũng mà nơi thấp nhất là x\*.
>
>
>
> Vậy thì trước khi chứng minh điều này, note trước ta đã chuẩn bị chút xíu bằng lập luận rằng, dựa trên đề bài cho x\* có đặc điểm là với mọi critical cone direction w thì wT ∇²\_xx ℒ(x\*, λ\*)w đều &gt; 0 thì đương nhiên là, nếu xét mọi vector d trong critical cone có norm 1 (tức là chỉ khác nhau về hướng) thì nhất định phải có hướng nào đó mà dT ∇²\_xx ℒ(x\*, λ\*)d đạt giá trị nhỏ nhất, và ta đặt là σ. Điều này nôm na giống như việc ta soi thử xem khi đi về x\* từ các hướng khác nhau trong 360 hướng thì sẽ có một hướng mà theo hướng đó **mặt đất có độ cong nhỏ nhất**.
>
>
>
> Làm rõ thêm chút xíu chỗ này: Vì sao quadratic form dT ∇²\_xx ℒ(x\*, λ\*)d lại là **độ cong của mặt đất theo hướng d**: Hiểu thế này,
>
>
>
> Giả sử ta có hàm f(x) (hàm chung chung nào đó, ko ám chỉ hàm objective của bài toán này), là hàm đa biến (x là vector), thì bằng cách giới hạn hàm f theo một hướng p nào đó, tức là ta đặt ra hàm g(α) = f(x+αp), ta sẽ có hàm g là hàm đơn biến mà giá trị của nó sẽ là giá trị hàm f theo hướng vector p. Cái này giống y như f ban đầu là bề mặt đất nhấp nhô xung quanh chỗ ta đứng, còn g là ta xét sự nhấp nhô này khi đi trên một hướng duy nhất. Vậy thì độ dốc của hàm g thể hiện bởi đạo hàm của nó: g'(α) = d/dα g(α) = d/dα f(x+αp) = d/d(x+αp) f(x+αp) . d/dα (x+αp) (chain rule) = ∇f(x+αp)ᵀp. Và g'(α)|α=0, sẽ là độ dốc của hàm f theo phương p, tại điểm đang đứng (x) sẽ bằng ∇f(x+αp)ᵀp|α=0 = ∇f(x)ᵀp, đây chính là công thức của directional derivative của f theo hướng p.
>
>
>
> Còn độ cong? Ta xét đạo hàm của hàm g'(α), tức d/dα ∇f(x+αp)ᵀp = d/d(x+αp) ∇f(x+αp)ᵀp . d/dα(x+αp) = p∇²f(x+αp)ᵀp. Nên g''(α)|α=0 = p∇²f(x)ᵀp chính là đạo hàm của độ dốc = độ cong của hàm f theo hướng p tại x.
>
>
>
>
>
> ---
>
>
>
>
>
> Thế thì, theo logic thông thường để chứng minh x\* là điểm thấp nhất, thấp hơn mọi điểm trong lân cận của nó (strict local minimizer) thì có một cách đó là chứng minh **khi ta đi từ bất kì hướng nào hướng về** x\* **thì hàm f cũng sẽ giảm một khoảng tối thiểu cũng phải bằng mức quy định bởi độ cong nhỏ nhất** (1), và điều này thể hiện bởi:
>
>
>
> Với mọi chuỗi điểm {z1,..zk} với k đủ lớn (tức zk đủ gần x\*) thì:
>
>
>
> f(zk) ≥ f(x\*) + (σ/4)||zk-x\*||² (2)
>
>
>
> Vì sao (2) sẽ thể hiện (1)?
>
>
>
> Là vì (2) ⇔ f(zk)- f(x\*) ≥ (σ/4)||zk-x\*||² nói lên rằng, với zk nào, chênh lệch độ lớn của f giữa zk và x\* cũng luôn là một khoảng từ (σ/4)||zk-x\*||² trở lên
>
>
>
> Và nghiệm ra sẽ thấy, điều này cũng có nghĩa là giả sử **đứng ở x\*, nhìn về zk**, và **cho zk càng ra xa dần** khiến ||zk-x\*|| tăng dần thì **chênh lệch độ cao** này sẽ **TĂNG** **NHANH** theo bình phương của ||zk-x\*||. Ngược lại cho zk càng tới gần x\* dần dần khiến ||zk-x\*|| giảm dần thì chênh lệch độ cao này sẽ giảm nhanh.
>
>
>
> Và ghi nhớ hình ảnh này, vì tí nữa ta sẽ dùng nó để bác bỏ giả định.
>
>
>
> Tóm lại hiểu đại khái là (2) sẽ cho thấy x\* luôn thấp hơn zk với mọi zk trong lân cận x\*
>
>
>
> ---
>
>
>
> Rồi, để chứng minh ta dùng phản chứng, giả sử tồn tại {zk} mà không thỏa (2): f(zk) &lt; f(x\*) + (σ/4)||zk-x\*||² ⇔ f(zk) - f(x\*) &lt; (σ/4)||zk-x\*||²mang ý nghĩa là:
>
>
>
> (giống như ví von ở trên) **đứng từ x\* phóng tầm mắt ra nhìn về zk, và cho zk đi xa dần** (||zk-x\*|| tăng dần), thì **chênh lệch độ cao** (hàm f) giữa zk và x sẽ **TĂNG RẤT YẾU** (vì khi zk gần x\* thì ||zk-x\*||² sẽ rất nhỏ, và mức tăng hàm f lại còn phải bé hơn (σ/4)||zk-x\*||²). Và ta sẽ chỉ ra điều này vô lý. **(xxx)**
>
>
>
> ---
>
>
>
> Tiếp, để chuẩn bị, ta định nghĩa ra cái hướng d là cái hướng mà dù chuỗi zk chạy vòng vòng kiểu gì nhưng khi nó tiếp cận x\* thì cái hướng từ x\* đến zk sẽ được xác lập (xem lại note trước) Và ta cũng đã hiểu vì sao hướng d này sẽ là linearized feasible direction ℱ(x\*). Trong hình minh họa, d là vector màu xanh lá (hình dung từ x\* nhìn về zk, thì khi k từ 1,2,...thì hướng từ x tới zk sẽ quay qua quay lại nhưng dần ổn định khi zk tiến tới sát x\*)
>
>
>
> ---
>
>
>
> Thế thì vì zk feasible (đã nói chuỗi zk là chuỗi điểm feasible, tức là nó làm thành quỹ đạo chạy lòng vòng trong tập feasible, đồng nghĩa mọi điểm trên quỹ đạo đều thỏa constraint) nên nó thỏa constraint: ci(zk) = 0 với mọi i ∈ ℰ (constraint đẳng thức) và ci(zk) ≥ 0 với mọi i ∈ ℐ
>
>
>
> (trong hình mình minh họa một chuỗi {zk} (có thể có chuỗi khác tiếp cận x\* từ phía kia) chú ý, vì có ràng buộc đẳng thức, nên feasible point luôn phải nằm trên đường màu xanh c1(x) = 0, và luôn nằm trong nửa phần không gian (mà mũi tên ∇c2, ∇c3 chia vô) chia bởi đường màu cam và màu tím)
>
>
>
> Và λ\*i cũng luôn không âm (vì đây là ràng buộc phải thỏa của KKT, nói cách khác, vì x\* là điểm thỏa KKT, nên theo đó phải tồn tại λ\*i luôn không âm, và thỏa các điều kiện stationary, complementary của KKT) nên đương nhiên λ\*i ci(zk) cũng không âm và tổng Σi∈ℰ∪ℐ λ\*i ci(zk) cũng không âm: Σi∈ℰ∪ℐ λ\*i ci(zk) ≥ 0
>
>
>
> Mà Σi∈ℰ∪ℐ λ\*i ci(zk) đương nhiên có thể tách thành Σi∈𝒜(x\*) λ\*i ci(zk) + Σi∈ℐ∖𝒜(x\*) λ\*i ci(zk)
>
>
>
> (là sao? Là ta tách ra, thành cụm dính tới các inequality constraint + equality constraint đang active tại x\*, tức i∈𝒜(x\*) và cụm dính tới inequality constraint đang inactive tại x\*, tức ℐ∖𝒜(x\*) với ý nghĩa những i trong ℐ nhưng không trong 𝒜(x\*))
>
>
>
> Và theo complementary của KKT, với inequality constraint thì λ\*ici(x\*) = 0, nên nếu với i ∈ ℐ mà ci(x\*) &gt; 0 (inactive) thì λ\*i phải = 0
>
>
>
> ⇔ Σi∈ℰ∪ℐ λ\*i ci(zk) = Σi∈𝒜(x\*) λ\*i ci(zk) + Σi∈ℐ∖𝒜(x\*) 0 × ci(zk)
>
>
>
> ⇔ Σi∈ℰ∪ℐ λ\*i ci(zk) = Σi∈𝒜(x\*) λ\*i ci(zk)
>
>
>
> và dĩ nhiên Σi∈ℰ∪ℐ λ\*i ci(zk) ≥ 0 nên Σi∈𝒜(x\*) λ\*i ci(zk) ≥ 0
>
>
>
> Từ đó, khi ta xét hàm Lagrangian tại zk:
>
>
>
> Hàm Lagrangian có công thức ℒ(x, λ\*) = f(x) - Σi∈ℰ∪ℐ λ\*i ci(x), nên Lagrangian tại zk:
>
>
>
> ℒ(zk, λ\*) = f(zk) - Σi∈ℰ∪ℐ λ\*i ci(zk)
>
>
>
> Thay kết quả Σi∈ℰ∪ℐ λ\*i ci(zk) = Σi∈𝒜(x\*) λ\*i ci(zk)) ta có ở trên:
>
>
>
> ℒ(zk, λ\*) = f(zk) - Σi∈𝒜(x\*) λ\*i ci(zk)
>
>
>
> Và vì Σi∈𝒜(x\*) λ\*i ci(zk) ≥ 0 nên ℒ(zk, λ\*) ≤ f(zk) → 12.69
>
>
>
> Tức là trong bước này, cốt để chỉ ra rằng, cái chuỗi zk (mà ta đang giả sử là có tồn tại để tí nữa sẽ bị bác bỏ) sẽ có đặc điểm 12.69. Để dành đó tí xài.
>
>
>
> ---
>
>
>
> Tiếp, ta mới quay lại nói về thằng vector d ở trên, là cái mà ta đã chứng minh rằng nó là liearized feasible direction. Tuy nhiên ta còn muốn chứng minh nó phải là critical cone direction nữa.
>
>
>
> Ôn lại nhanh hai cái này khác nhau chỗ nào: Hiểu nôm na thôi, linearized feasible direction ℱ(x\*) là hướng mà đi từ x\* theo hướng đó, hoặc từ đâu đó theo hướng đó tới x\*, thì hàm xấp xỉ tuyến tính của các constraint tại x\* không đổi.
>
>
>
> Trong ví dụ về c1, c2, c3 ta đang lấy thì có nghĩa nếu d thuộc ℱ(x\*) thì sẽ có thể là:
>
>
>
> men theo vách c1 (tức ∇c1(x\*)ᵀw = 0) đồng thời men theo vách hoặc đi vào trong constraint c2,c3: ∇c2(x\*)ᵀw ≥ 0, ∇c3(x\*)ᵀw ≥ 0.
>
>
>
> Nhưng nếu w là critical cone direction thì nó chỉ được men theo vách c1 (∇c1(x\*)ᵀw = 0) + men theo vách c2 (∇c2(x\*)ᵀw = 0), và men theo vách hoặc đi vào trong với c3 (∇c1(x\*)ᵀw ≥ 0
>
>
>
> Vậy cách chứng minh d phải là critical cone direction ta phải chứng minh với mọi active constraint ci thì ∇ci(x\*)ᵀd đều phải bằng 0
>
>
>
> Ta mới giả sử d không phải là critical cone 𝒞\*(x\*, λ\*), thì **chắc chắn là tồn tại** một constrain nào đó **đang active** tại x\* (tức cj(x\*) = 0) nhưng ∇cj(x\*)ᵀd &gt; 0, tức d lại không men theo vách cái constraint đó, thể hiện bởi:
>
>
>
> Tồn tại j ∈ 𝒜(x\*) ∩ ℐ sao cho λ\*j &gt; 0 và ∇cj(x\*)ᵀd &gt; 0 
>
>
>
> (chú ý λ\*j &gt; 0 cũng đồng nghĩa là cj(x\*) = 0, vì điều kiện complementary)
>
>
>
> Điều này đồng nghĩa λ\*j ∇cj(x\*)ᵀd &gt; 0 (12.70)
>
>
>
> Khi đó, ta sẽ khai triển Taylor hàm cj này tại x\*, và evaluate nó taị zk:
>
>
>
> cj(zk) = cj(x\*) + ∇cj(x\*)ᵀ(zk-x\*) + o(||zk-x\*||)
>
>
>
> (o(||zk-x\*||) là gì? Chính là chỉ tổng term bậc 2 trở lên của zk-x\*, ví dụ gồm (zk-x\*)ᵀ∇²cj(x\*)(zk-x\*) + term bậc 3 + term bậc 4,...Và khi zk tiến về x\*, ||zk-x\*|| nhỏ lại thì mấy cái term bậc cao này teo nhỏ về 0 nhanh hơn cả ||zk-x\*||, nên ta kí hiệu nó bởi small-o notation, chữ O nhỏ. Và tí nữa có nhân thêm λ\*j thì cái cục này vẫn teo về 0 nhanh hơn ||zk-x\*||, nên vẫn ghi nó là o(||zk-x\*||))
>
>
>
> ⇒ λ\*j cj(zk) = λ\*jcj(x\*) + λ\*j∇cj(x\*)ᵀ(zk-x\*) + λ\*j o(||zk-x\*||)
>
>
>
> ⇔ λ\*j cj(zk) = λ\*jcj(x\*) + λ\*j∇cj(x\*)ᵀ(zk-x\*) + o(||zk-x\*||)
>
>
>
> Vì cj đang active tại x\* nên cj(x\*) = 0 ⇒ λ\*jcj(x\*) = 0
>
>
>
> ..⇔ λ\*j cj(zk) = 0 + λ\*j∇cj(x\*)ᵀ(zk-x\*) + o(||zk-x\*||)
>
>
>
> ..⇔ λ\*j cj(zk) = λ\*j∇cj(x\*)ᵀ(zk-x\*) + o(||zk-x\*||)
>
>
>
> Tới đây ta lôi kết quả 12.69 ở trên ra lại:
>
>
>
> (12.69): ℒ(zk, λ\*) = f(zk) - Σi∈𝒜(x\*) λ\*i ci(zk)
>
>
>
> ⇔ Σi∈𝒜(x\*) λ\*i ci(zk) = f(zk) - ℒ(zk, λ\*) (chuyển vế đổi dấu)
>
>
>
> Vì λ\*j cj(zk) **chỉ là một hạng tử trong tổng các hạng tử** Σi∈𝒜(x\*) λ\*i ci(zk), và các hạng tử khác **đều không âm** nên:
>
>
>
> Σi∈𝒜(x\*) λ\*i ci(zk) ≥ λ\*j cj(zk)
>
>
>
> ⇔ f(zk) - ℒ(zk, λ\*) ≥ λ\*j cj(zk)
>
>
>
> ⇔ f(zk) - λ\*j cj(zk) ≥ ℒ(zk, λ\*)
>
>
>
> ⇔ ℒ(zk, λ\*) ≤ f(zk) - λ\*j cj(zk)
>
>
>
> Thay λ\*j cj(zk) = λ\*j∇cj(x\*)ᵀ(zk-x\*) + o(||zk-x\*||) ở trên vào:
>
>
>
> ℒ(zk, λ\*) ≤ f(zk) - λ\*j∇cj(x\*)ᵀ(zk-x\*) - o(||zk-x\*||) → 12.71
>
>
>
> Để đây tí xài tiếp
>
>
>
> ---
>
>
>
> Tiếp, khai triển Taylor ℒ(zk, λ\*):
>
>
>
> ℒ(zk, λ\*) = f(x\*) + ∇ℒ(x\*, λ\*)ᵀ(zk-x\*) + O(||zk-x\*||²) (3)
>
>
>
> ---
>
> Dừng lại tí chỗ này:
>
>
>
> Sao lần này lại là O to (Big O)? → là vì ta đang nói về ||zk-x\*||².
>
>
>
> Là sao: Là vì hồi nãy là o(||zk-x\*||) là ta ám chỉ những thứ bậc 2 trở lên của ||zk-x\*||, có tính chất teo lại về 0 nhanh hơn cả ||zk-x\*|| khi ||zk-x\*|| teo về 0)
>
>
>
> Còn ở đây O(||zk-x\*||²) cũng chứ các term bậc 2,3... của ||zk-x\*||. Nhưng khi xét trên tương quan với ||zk-x\*||² thì khi ||zk-x\*||² nhỏ về 0, những term này, vì nó bao gồm term bậc 2 ((zk-x\*)ᵀ∇²cj(x\*)(zk-x\*)) nên nó cũng thu về 0 với tốc độ tương đương chứ không nhanh hơn.
>
>
>
> Nói tóm lại, là vì định nghĩa của o(t) là những thứ teo nhỏ về t nhanh hơn t, còn O(t) là những thứ đồng hạng với t. Thành ra với cùng một chuỗi (zk-x\*)ᵀ∇²cj(x\*)(zk-x\*) + term bậc 3 + term bậc 4...thì nó là o (small o) đối với (||zk-x\*||) nhưng là O (big o) với ||zk-x\*||²
>
>
>
> ---
>
>
>
> Quay lại (3), do x\* thỏa KKT, nên theo stationary thì ∇ℒ(x\*, λ\*) = 0
>
>
>
> nên ℒ(zk, λ\*) = f(x\*) + ∇ℒ(x\*, λ\*)ᵀ(zk-x\*) + O(||zk-x\*||²) 
>
>
>
> ⇔ ℒ(zk, λ\*) = f(x\*) + 0 + O(||zk-x\*||²) 
>
>
>
> ⇔ ℒ(zk, λ\*) = f(x\*) + O(||zk-x\*||²)
>
>
>
> ---
>
>
>
> Như vậy ta có:
>
>
>
> ℒ(zk, λ\*) = f(x\*) + O(||zk-x\*||²) 
>
>
>
> Kết hợp với 12.71 ở trên :
>
>
>
> ℒ(zk, λ\*) ≤ f(zk) - λ\*j∇cj(x\*)ᵀ(zk-x\*) - o(||zk-x\*||) (12.71)
>
>
>
> Giúp suy ra:
>
>
>
> f(zk) - λ\*j∇cj(x\*)ᵀ(zk-x\*) - o(||zk-x\*||) ≥ f(x\*) + O(||zk-x\*||²)
>
>
>
> ⇔ f(zk) ≥ f(x\*) + λ\*j∇cj(x\*)ᵀ(zk-x\*)+ O(||zk-x\*||²) + o(||zk-x\*||)
>
>
>
> Vứt cái O||zk-x\*|| bên phải đi đương nhiên vẫn không đổi dấu (vì nó không âm)
>
>
>
> ⇔ f(zk) ≥ f(x\*) + λ\*j∇cj(x\*)ᵀ(zk-x\*) + o(||zk-x\*||)
>
>
>
> Thay zk-x\* = ||zk-x\*|| d (vì sao, vì định nghĩa của d là vector norm 1 có hướng từ x\* tới zk dần ổn định khi zk tiếp cận x\*, nên hướng của d chính là hướng của zk-x\*, và vì nó có norm = 1 nên scale d lên bởi ||zk-x\*|| ta sẽ có vector zk-x\*)
>
>
>
> ⇔ f(zk) ≥ f(x\*) + λ\*j ∇cj(x\*)ᵀ (||zk-x\*|| d) + o(||zk-x\*||)
>
>
>
> và ||zk-x\*|| chỉ là một scalar, ta move tùy ý, đưa nó lên trước
>
>
>
> ⇔ f(zk) ≥ f(x\*) + ||zk-x\*|| λ\*j∇cj(x\*)ᵀd + o(||zk-x\*||)
>
>
>
> Tới đây, kết quả này nói lên điều gì: 
>
>
>
> Nói lên rằng: nếu ta giả sử d không ∈ critical cone, thì **khi nhìn mặt đường từ x\* tới zk** ta sẽ hấy **hàm số f phải tăng thêm một khoảng tỉ lệ tuyến tính với ||zk-x\*||, có nghĩa là MỨC TĂNG SẼ LỚN, tăng nhiều (y như nhìn lên thấy con dốc lên cao dần đều khi zk đi ra xa dần x\*)**
>
>
>
> Trong khi đó ta đang giả sử là zk thỏa f(zk) &lt; f(x\*) + (σ/4)||zk-x\*||², xem lại điểm **(xxx)** ở trên, ta đã nó điều này có nghĩa là **đứng từ x\* phóng tầm mắt ra nhìn về zk, và cho zk đi xa dần** (||zk-x\*|| tăng dần), thì **chênh lệch độ cao** (hàm f) giữa zk và x sẽ **TĂNG RẤT YẾU** (vì khi zk gần x\* thì ||zk-x\*||² sẽ rất nhỏ, và mức tăng hàm f lại còn phải bé hơn (σ/4)||zk-x\*||²)
>
>
>
> Như vậy giúp bác bỏ giả định d không thuộc critical cone 𝒞(x\*, λ\*)
>
>
>
> ---
>
>
>
> Vậy d thuộc critical cone 𝒞(x\*, λ\*), mà như vậy thì quadratic form theo điều ta đã làm ở lúc đầu là gọi σ là giá trị nhỏ nhất của wT ∇²\_xx ℒ(x\*, λ\*)w với mọi w ∈ 𝒞(x\*, λ\*) có norm = 1, nên nay d thuộc critical cone 𝒞(x\*, λ\*) ta có:
>
>
>
> dT ∇²\_xx ℒ(x\*, λ\*)d ≥ σ
>
>
>
> ---
>
>
>
> Tới đây lôi 12.69 ra lại:
>
>
>
> ℒ(zk, λ\*) = f(zk) - Σi∈𝒜(x\*) λ\*i ci(zk) ≤ f(zk)
>
>
>
> Khai triển ℒ(zk, λ\*):
>
>
>
> = f(x\*) + ∇ℒ(x\*, λ\*)ᵀ(zk-x\*) + (1/2)(zk-x\*)ᵀ∇²\_xx ℒ(x\*, λ\*)(zk-x\*) + o(||zk-x\*||²)
>
>
>
> (ở trên đã nói về o nhỏ o lớn, ở đây ta đang gom các term bậc 3,4,...của ||zk-x\*||. Khi ||zk-x\*||² (bậc 2) nhỏ lại, thì term bậc 3,4 dĩ nhiên teo nhỏ còn nhanh hơn ||zk-x\*||², nên đây là o nhỏ của cả ||zk-x\*|| và ||zk-x\*||²) 
>
>
>
> Tương tự ∇ℒ(x\*, λ\*)ᵀ(zk-x\*) = 0T(zk-x\*) do ∇ℒ(x\*, λ\*) = 0 vì x\* thỏa KKT
>
>
>
> = f(x\*) + 0 + (1/2)(zk-x\*)ᵀ∇²\_xx ℒ(x\*, λ\*)(zk-x\*) + o(||zk-x\*||²)
>
>
>
> = f(x\*) + (1/2)(zk-x\*)ᵀ∇²\_xx ℒ(x\*, λ\*)(zk-x\*) + o(||zk-x\*||²)
>
>
>
> Thay zk-x\* bằng ||zk-x\*||d
>
>
>
> = f(x\*) + (1/2) (||zk-x\*||d) T∇²\_xx ℒ(x\*, λ\*) (||zk-x\*||d) + o(||zk-x\*||²)
>
>
>
> Move scalar ||zk-x\*|| lên trước:
>
>
>
> = f(x\*) + (1/2) (||zk-x\*||²) dT∇²\_xx ℒ(x\*, λ\*)d + o(||zk-x\*||²)
>
>
>
> Viết lại: ℒ(zk, λ\*) = f(x\*) + (1/2) (||zk-x\*||²) dT∇²\_xx ℒ(x\*, λ\*)d + o(||zk-x\*||²)
>
>
>
> Tới đây dùng kết qủa dT ∇²\_xx ℒ(x\*, λ\*)d ≥ σ suy ra:
>
>
>
> ℒ(zk, λ\*) ≥ f(x\*) + (1/2)||zk-x\*||²σ + o(||zk-x\*||²)
>
>
>
> và kết hợp với kết quả 12.69: ℒ(zk, λ\*) ≤ f(zk), ta suy ra
>
>
>
> f(zk) ≥ f(x\*) + (1/2)||zk-x\*||² σ + o(||zk-x\*||²)
>
>
>
> f(zk) ≥ f(x\*) + (σ/2) ||zk-x\*||² + o(||zk-x\*||²)
>
>
>
> ---
>
>
>
> Rồi, tới đây, again, kết qủa này ⇔ f(zk) - f(x\*) ≥ (σ/2) ||zk-x\*||² + o(||zk-x\*||²) nói rằng:
>
>
>
> "khi nhìn từ x tới zk, cho zk xa dần đều thì mức tăng của hàm f (chênh lệch giữa f tai zk và tai x\*) sẽ tăng ít nhất là lớn hơn bình phương của σ||zk-x\*||² CHIA 2"
>
>
>
> và nó lại mâu thuẫn với giả sử lúc đầu là {zk} thỏa f(zk) &lt; f(x\*) + (σ/4)||zk-x\*||² lại nói mức tăng sẽ bé hơn cả σ||zk-x\*||² CHIA 4.
>
>
>
> Từ đó bác bỏ cái giả sử ban đầu này. 
>
>
>
> Như kết luận với mọi chuỗi feasible {zk} tiếp cận x\* thì luôn có đặc đỉêm:\
> \
> f(zk) ≥ f(x\*) + (σ/4)||zk-x\*||²
>
>
>
> và theo như đầu ghi chú ta nói, cái này giúp kết luận x\* luôn nhỏ hơn mọi điểm trong lân cận của nó, nên nó là strict local minimizer.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Note giải thích cực kỳ chi tiết, chính xác và có tư duy trực quan rất tốt về mặt hình học cũng như giải tích (đặc biệt là phần phân biệt o-nhỏ và O-lớn). Bạn nên tiếp tục phát huy cách tiếp cận kết hợp trực giác trực quan này cho các định lý phức tạp khác.

<br>

<a id="node-hl4nx39"></a>

###### Example 12.8 — verification of KKT and sufficiency
<sub>Ví dụ 12.8 — kiểm tra KKT và tính đủ</sub>

<p align="center"><kbd><img src="assets/06b5hgqvciy3.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi thì cái ví dụ này là quay lại cái ví dụ 12.2. Hàm objective là x1 + x2, có một cái inequality constraint, tức là có một ràng buộc bất đẳng thức. Cái tập ℰ là tập rỗng, có nghĩa là không có ràng buộc đẳng thức, chỉ có một ràng buộc bất đẳng thức.
>
>
>
> Thì ở đây người ta thiết lập cái hàm Lagrangian = (x1 + x2) - λ1(2 - x1² - x2²)
>
>
>
> ⇒ ∇\_x ℒ(x, λ) = \[1 + 2λ1x1, 1 + 2λ1x2\]ᵀ
>
>
>
> ∇\_xx ℒ(x, λ) = \[2λ1, 0; 0, 2λ2\]
>
>
>
> Thì cái điểm x\* = (-1, -1) nó thỏa cái KKT condition, gồm
>
>
>
> Stationary condition: ∇\_x ℒ(x\*, λ\*) = \[1 + 2(1/2)(-1), 1 + 2(1/2)(-1)\]ᵀ = \[0, 0\]ᵀ → thỏa.
>
>
>
> Complementary: λ\*c(x\*) = (1/2)\[2-(-1)²-(-1)²\] = (1/2) × 0 = 0 → thỏa.
>
>
>
> Ma trận Hessian của hàm Lagrangian:
>
>
>
> ∇\_xx ℒ(x\*, λ\*) =  \[2(1/2), 0; 0, 2(1/2)\] = I, đương nhiên nó sẽ là một cái ma trận xác định dương. 
>
>
>
> Lý do: ma trận đơn vị có determinant bằng 1, có tất cả các eigenvalue đều bằng 1, đều dương, cho nên nó là ma trận xác định dương. Và vì vậy, bất cứ vector nào thì quadratic form của cái ma trận Hessian sẽ đều dương, là điều chắc chắn. Và do đó là cái điểm x\* này nó cũng thỏa điều kiện đủ bậc hai. Và như vậy mình kết luận nó là một cái strict local solution của bài toán tối ưu.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, bạn đã tự giải chi tiết các bước mà sách giáo trình lược bớt như tính đạo hàm và kiểm tra điều kiện KKT. Có một lỗi gõ nhỏ ở ký hiệu ma trận Hessian tổng quát nhưng nhìn chung bạn nắm bản chất rất vững.
> ### Điểm mạnh
> - **Tự bù đắp các bước bị lược bỏ:** Sách chỉ ghi "it is easy to show that the KKT conditions are satisfied", nhưng bạn đã chủ động viết ra đạo hàm bậc 1, kiểm tra điều kiện dừng (Stationarity) và bù (Complementary slackness) rất rõ ràng.
> - **Hiểu sâu về đại số tuyến tính:** Bạn giải thích chuẩn xác tại sao ma trận đơn vị $I$ lại xác định dương thông qua giá trị riêng (eigenvalues) và dạng toàn phương (quadratic form).
> - **Hiểu đúng định lý:** Kết luận chính xác điểm $(-1, -1)^T$ là nghiệm cực tiểu địa phương ngặt (strict local solution) dựa trên điều kiện đủ bậc hai (Second-order sufficient conditions).
>
> ### Điểm cần cải thiện
> - **Lỗi ký hiệu nhỏ:** Trong biểu thức tổng quát của Hessian, bạn viết `∇_xx ℒ(x, λ) = [2λ1, 0; 0, 2λ2]`. Ở đây chỉ có một biến nhân tử $\lambda_1$, nên phần tử thứ hai phải là $2\lambda_1$ chứ không phải $2\lambda_2$.
> - **Điều kiện KKT còn thiếu:** Bạn đã kiểm tra tính dừng và tính bù, nhưng chưa nhắc đến tính khả thi nguyên thủy ($c_1(x^*) \ge 0$) và tính khả thi đối ngẫu ($\lambda_1^* \ge 0$).
>
> ### Gợi ý phát triển
> - Hãy ghi chú thêm chi tiết cuối của đoạn sách: vì sao bài toán này là **bài toán quy hoạch lồi** (convex programming)? Việc nhận diện tính lồi (hàm mục tiêu tuyến tính là lồi, ràng buộc lồi) sẽ giúp nâng kết luận từ nghiệm địa phương thành **nghiệm toàn cục (global solution)**.
>
> **⭐ Bonus points**
> - Tự triển khai chi tiết việc tính toán gradient và kiểm tra các điều kiện KKT mà sách giáo trình đã giản lược.
> - Giải thích bản chất tính xác định dương của ma trận đơn vị thông qua giá trị riêng (eigenvalues) và dạng toàn phương (quadratic form).

<br>

<a id="node-em6wh1p"></a>

###### Example 12.9 — analysis of stationary points and sufficiency
<sub>Ví dụ 12.9 — phân tích điểm dừng và tính đủ</sub>

<p align="center"><kbd><img src="assets/3nlzzw6u7e4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/r0t10lp7wtc.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ví dụ này, objective f(x) = -0.1(x1 - 4)² + x2² với một ràng buộc bất đẳng thức: x1² + x2² - 1 ≥ 0
>
>
>
> Với constraint này dễ thấy feasible set là vùng bên ngoài đường tròn bán kính 1 (có tính cái viền đường tròn), do đó hình dung thế này, vì feasible set là ở mọi điểm trong mặt phẳng miễn là "ở ngoài" đường tròn, thành ra ta di chuyển ra vô cực thì vẫn feasible. hàm f(x) thì nếu cố định x2 và cho khi x1 lớn vô cùng thì hàm sẽ giảm vô hạn, nên mới nói nó không bị chặn dưới (not bounded below)
>
>
>
> Như vậy đương nhiên không có global minimizer, nhưng có thể vẫn có local minimizer, ta sẽ tìm bằng KKT và điều kiện đủ bậc hai, trước tiên ta cần hàm Lagrangian:
>
>
>
> ℒ(x, λ) = f(x) - λ1c1(x)
>
>
>
> = -0.1(x1 - 4)² + x2² - λ1(x1² + x2² - 1)
>
>
>
> Gradient: ∇\_x ℒ(x, λ) (sẵn đây có thể nói vì sao lại là ∇\_x. À là vì đây là ta đang lấy đạo hàm riêng theo x, vì hàm Lagrangian là hàm của cả x và λ, nên ∇ℒ sẽ phải là lấy đạo hàm của cả x và λ, còn đây ta chỉ lấy đạo hàm theo x thôi, đương nhiên vì ℒ đối x là vector → scalar function, nên đạo hàm đối với x là gradient vector:
>
>
>
> ∇\_x ℒ(x, λ) = \[∂/∂x1 ℒ(x, λ), ∂/∂x2 ℒ(x, λ)\]ᵀ
>
>
>
> = \[-0.2(x1 - 4) - 2λ1x1, 2x2 - 2λ1x2\]ᵀ
>
>
>
> Với x\* = \[1,0\]ᵀ
>
>
>
> ∇\_x ℒ(x, λ)|x=x\*,λ = λ\*1
>
>
>
> = \[-0.2(1 - 4) - 2 × (0.3) × 1, 2 × 0 - 2 × (0.3) × 0\]ᵀ = \[0.6 -0.6, 0\]ᵀ = \[0, 0\]ᵀ.
>
>
>
> Như vậy đúng là x\* thỏa điều kiện stationary của KKT
>
>
>
> Còn λ\*1 c1(x\*) = (0.3) × (1² +0² - 1) = 0 nên đúng là λ\*1, x\* cũng thỏa complementary condition của KKT
>
>
>
> Bên cạnh đó việc λ\*1 = 0.3 &gt; 0 cũng cho thấy (mà bắt buộc) c1(x\*) = 0 mang ý nghĩa là constraint c1 đang active tại x\*, hình ảnh là x\* đang nằm ngay trên biên của constraint. Qủa thật với feasible set nói trên thì (1,0) đúng là nằm ngay trên đường tròn. Và cũng vì vậy mà 𝒜(x\*) = {1} (nhớ ko? active set là tập chứ các index của các equality constraint (đây không có) và inequality constraint đang active tại x\*, nếu không c1(x\*) khác 0, thì λ1\* phải = 0, và 𝒜(x\*) = ∅)
>
>
>
> Như vậy x\* là ứng cử viên cho local minimizer, nhưng chưa chốt được vì KKT chỉ là điều kiện cần.
>
>
>
> Xem xét điều kiện đủ ta cần Hessian của ℒ, again, cũng là đạo hàm của đạo hàm hàm ℒ theo x (chứ không phải là Hessian đầy đủ khi ta lấy đạo hàm theo cả λ)
>
>
>
> ∇²\_xx ℒ(x, λ), như đã biết, Hessian đơn giản là matrix đạo hàm cấp 2:
>
>
>
> = \[∂²ℒ/∂x1², ∂²ℒ/∂x2x1; ∂²ℒ/∂x2x1, ∂²ℒ/∂x2\]
>
>
>
> = \[-0.2 - 2λ1, 0; 0, 2 - 2λ1\]ᵀ
>
>
>
> Thế thì nhớ lại điều kiện đủ bậc 2: Đó là nếu ứng cử viên x\* thỏa: với mọi vector w ∈ critical cone 𝒞(x\*, λ\*) thì quadratic form wT ∇²\_xx ℒ(x, λ) w đều dương.
>
>
>
> Vậy cần xác định critical cone, còn nhớ định nghĩa của cái này, trước tiên nó là tập con của linearized feasible set ℱ.
>
>
>
> ℱ(x\*) ở đây là gì? Theo định nghĩa, nó là hướng di chuyển từ x\* sao cho linearized ci(x) không giảm. Vậy thì x\* = (1, 0)ᵀ tức là nằm ngay biên của feasible set. Nó có thể đi men theo biên (vuông góc ∇c1(x\*)) hoặc đi ra ngoài (hướng ra khỏi hình tròn).
>
>
>
> Nhưng với critical cone: Ta sẽ xem tại x\*, chọn hướng men theo biên của constraint đẳng thức (ở đây không có constraint đẳng thức) và men theo biên của constraint bất đẳng thức nào đang active. Vậy thì ở đây chỉ có một constraint bất đẳng thức, c1, cũng đang active, nên ta sẽ lấy hướng men theo biên của constraint này: Tức là vuông góc với ∇c1(x\*).
>
>
>
> Chính vì vậy, 𝒞(x\*, λ1\*) là vector (0, w2)ᵀ với mọi w2 ∈ R (và cũng là w2 × (0,1)ᵀ) vì w2 bằng mấy thì (0, w2)ᵀ ∇c1(x\*) = (0, w2)ᵀ(2,0) = 0 × 2 + w2 × 0 = 0.
>
>
>
> Thế thì, điều kiện đủ bậc hai nói nếu với mọi vector trong critical cone, quadratic form của Hessian tại x\* đều dương thì x\* chính là strict local minimizer. Check thử ta thấy nó = 1.4 w2² luôn &gt; 0 (với w2 khác 0), tức là quadratic form wᵀ ∇\_xx ℒ(x\*, λ1\*) w luôn &gt; 0 với moi w khác vector 0, theo định lí điều kiện đủ bậc 2, x\* là strict local minimizer.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **94/100** · ✓ Move on
>
> Ghi chú xuất sắc, thể hiện sự thấu hiểu tường tận từ điều kiện cần (KKT) đến điều kiện đủ bậc hai (SOSC) và trực giác hình học của nón tới hạn (critical cone).
> ### Điểm mạnh
> - **Trực giác hình học chuẩn xác:** Bạn giải thích rất tốt vì sao bài toán không có global minimum ($f \to -\infty$ khi $x_1 \to +\infty$) và vì sao điểm $(1, 0)$ lại nằm trên biên khả thi.
> - **Hiểu sâu bản chất các điều kiện:** Phân biệt rõ vai trò của KKT (điều kiện cần) và điều kiện bậc hai (điều kiện đủ); giải thích cặn kẽ tại sao chỉ lấy đạo hàm theo $x$ ($
> abla_x \mathcal{L}, \nabla^2_{xx} \mathcal{L}$) chứ không phải lấy trên toàn bộ vector biến $(x, \lambda)$.
> - **Nắm vững Critical Cone $\mathcal{C}(x^*, \lambda^*)$:** Nắm được lý do tại sao khi $\lambda_1^* = 0.3 > 0$ (nghiêm ngặt) thì hướng khả thi trong critical cone bắt buộc phải trực giao với $\nabla c_1(x^*)$ (đi men theo biên viền, $w^T \nabla c_1 = 0$).
>
> ### Điểm cần cải thiện & Tinh chỉnh
> - **Ký hiệu ma trận Hessian:** Bạn viết `[-0.2 - 2λ1, 0; 0, 2 - 2λ1]ᵀ` — ký hiệu chuyển vị $(\cdot)^T$ ở đây là thừa vì ma trận Hessian vốn đã là ma trận đối xứng $2 \times 2$.
> - **Điều kiện dấu của nhân tử Lagrange:** Nên ghi chú rõ quy ước dấu của Lagrangian $\mathcal{L}(x, \lambda) = f(x) - \lambda c(x)$ cho dạng $c(x) \ge 0$, đi kèm điều kiện $\lambda_1^* \ge 0$, để người đọc không bị nhầm lẫn với quy ước dùng dấu cộng $\mathcal{L} = f + \lambda c$ ở một số giáo trình khác.
>
> ### Gợi ý nâng cao
> - Hãy để ý rằng ma trận $\nabla^2_{xx}\mathcal{L}(x^*, \lambda^*) = \begin{bmatrix} -0.4 & 0 \\ 0 & 1.4 \end{bmatrix}$ có một giá trị riêng âm ($-0.4$) và một giá trị riêng dương ($1.4$) — tức là bản thân nó là ma trận bất định (indefinite). Điều kỳ diệu của tối ưu có ràng buộc là dù Hessian của Lagrangian bị bất định trong toàn không gian $\mathbb{R}^2$, nó vẫn **dương xác định trên Critical Cone** (hướng $w_1 = 0$). Nhấn mạnh điểm này sẽ làm nổi bật sức mạnh thực sự của điều kiện đủ bậc hai!
>
> **⭐ Bonus points**
> - Nhận diện chính xác cơ chế của Critical Cone khi nhân tử Lagrange $\lambda_1^* > 0$ buộc vector hướng phải trực giao hoàn toàn với gradient ràng buộc (đi men theo biên).
> - Phân tích rõ ràng xu hướng tiệm cận của hàm số ra vô cực theo phương $x_1$ để chứng minh hàm không bị chặn dưới trên miền khả thi.

<br>

<a id="node-fe62xya"></a>

###### Projected Hessians — practical verification via null space
<sub>Hessian chiếu — kiểm tra thực tế qua không gian không</sub>

> ▶ **Video 1/1** bắt đầu ở note này (note 13/14) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/y0ni60kah9a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6owoq6fdgt.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1w9cep6wjy4.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý đoạn này: Là một trường hợp mà ta có thể kiểm tra một điểm x\* có phải là local minimizer không bằng một cách dễ hơn so với việc check xem nó có thỏa điều kiện cần bậc hai và điều kiện đủ bậc hai.
>
>
>
> Điều kiện cần bậc hai nói rằng, nếu với mọi critical cone w, thì wᵀ∇²\_xx ℒ(x\*, λ\*)w đều không âm thì x\* là ứng cử viên của local minimizer (vẫn chỉ là ứng cử viên, vì thỏa cái này chưa đủ để kết luận x\* là minimizer, nó chỉ là vòng loại thứ hai, sau vòng loại thứ nhất là KKT)
>
>
>
> Điều kiện đủ bậc hai nói rằng, nếu với mọi critical cone w mà wᵀ∇²\_xx ℒ(x\*, λ\*)w dương, thì x\* nhất định là strict local minimizer.
>
>
>
> Vấn đề là, để kết luận một quadratic form (wᵀ∇²\_xx ℒ(x\*, λ\*)w) không âm với mọi w trong critical cone 𝒞(x\*, λ\*) mà critical cone nói chung thì hơi khó.
>
>
>
> Do đó người ta mới bàn tới một case khiến cho mọi chuyện trở nên dễ hơn nhiều: Đó là: Khi các critical cone w của 𝒞(x\*, λ\*) đều là thuộc dạng "Đi men theo vách". Là sao?
>
>
>
> Còn nhớ định nghĩa của critical cone 𝒞(x\*, λ\*): Là ta xét các hướng linearized feasible, w ∈ ℱ(x\*) sao cho:
>
> i) Men theo vách của constraint đẳng thức: wᵀ∇ci(x\*) = 0, i ∈ ℰ.
>
>
>
> ii) cũng men theo vách hoặc đi vào trong của constraint bất đẳng thức đang active tại x\* nhưng λ\*i = 0: wᵀ∇ci(x\*) ≥ 0, i ∈ ℐ.
>
>
>
> iii) men theo vách của constraint bất đẳng thức đang active tại x\* nhưng λ\*i &gt; 0: wᵀ∇ci(x\*) = 0, i ∈ ℐ
>
>
>
> Thế thì một trường hợp đặc biệt là: Tại x\*, các inequality constraint ci active lại đều có λ\*i dương thì thì w sẽ chỉ được men theo vách, tức wᵀ∇ci(x\*) = 0.
>
>
>
> Lúc này tại x\*, các hướng critical cone w sẽ chỉ là: vuông góc với constraint ci(x) i ∈ 𝒜(x\*)
>
>
>
> Khi đó, ta làm như sau: Lấy các gradient ∇ci(x\*), chuyển vị (quay ngang lại) và đặt vào thành các hàng của một matrix, gọi là matrix A(x\*) đi. Thì rõ ràng, vì với mọi cricical cone w, ∇ci(x\*)ᵀw = 0, nên với matrix A(x\*) cấu tạo như trên, thì A(x\*)w = 0, và cái này chính là đồng nghĩa w chính là null-space vector của A(x\*): w ∈ N(A(x\*)) (kí hiệu theo thầy Strang trong 18.06).
>
>
>
> Vậy với trường hợp đặc biệt này thì critical cone 𝒞(x\*, λ\*) chính là N(M), và giáo sư Nocedal viết trong sách : Null\[∇ci(x\*)ᵀ\] i∈𝒜(x\*) = Null(A(x\*)) chính là cùng một ý nghĩa đó. (chú ý, matrix A(x\*) với chữa A bình thường là matrix có các hàng là ∇ci(x\*)ᵀ, i∈𝒜(x\*) như trên, còn chữ A của active set là 𝒜(x\*), font chữ khác nhau)
>
>
>
> Thế thì như vậy, với việc critical cone 𝒞(x\*, λ\*) trong trường hợp đặc biệt này có dạng là nullspace của matrix A(x\*). Nên nếu ta tìm ra được một basis của nullspace này, đặt nó vào thành cột của một matrix Z, thì theo kiến thức đại số tuyến tính, với vector u bất kì nào, thì Zu với ý nghĩa là linear combination các cột của Z, cũng sẽ nằm trong column space của Z, tức nullspace của A(x\*), cũng là 𝒞(x\*, λ\*).
>
>
>
> Tóm lại, có nghĩa là, lúc này, ta lấy một vector u bất kì, rồi tính w = Zu, thì ta sẽ có một vector w thuộc 𝒞(x\*, λ\*).
>
>
>
> Từ đó, điều kiện cần bậc hai như đã biết là:
>
>
>
> ∀w ∈ 𝒞(x\*, λ\*), wᵀ∇²\_xx ℒ(x\*, λ\*)w ≥ 0
>
>
>
> sẽ trở thành tương đương với:
>
>
>
> (Zu)ᵀ∇²\_xx ℒ(x\*, λ\*)(Zu) ≥ 0 ∀u
>
>
>
> tương tự với điều kiện đủ bậc hai cũng vậy:
>
>
>
> ∀w ∈ 𝒞(x\*, λ\*), wᵀ∇²\_xx ℒ(x\*, λ\*)w &gt; 0 w≠0
>
>
>
> trở thành :
>
>
>
> (Zu)ᵀ∇²\_xx ℒ(x\*, λ\*)(Zu) &gt; 0 ∀u≠0
>
>
>
> ---
>
>
>
> Và (Zu)ᵀ∇²\_xx ℒ(x\*, λ\*)(Zu) ≥ 0 ⇔ uᵀ Zᵀ∇²\_xx ℒ(x\*, λ\*)Z u ≥ 0 ∀u, và như đã biết trong lớp đại số tuyến tính thì điều kiện này chính là đồng nghĩa: matrix Zᵀ∇²\_xx ℒ(x\*, λ\*)Z bán xác định dương (positive semi definite)
>
>
>
> Và như vậy việc check xem x\* có phải là thỏa điều kiện cần, hay đủ bậc hai không, sẽ trở thành các bước như sau:
>
>
>
> i) Đi tính matrix Z, là matrix có column space cũng chính là nullspace A(x\*), và như đã nói, ta muốn các cột của Z chứa một basis của nulllspace này, nên đương nhiên các cột của Z độc lập tuyến tính, và đủ số lượng để span nullspace này, do đó Z là matrix full column rank.
>
>
>
> ii) Dùng thuật toán để check tính xác định dương của matrix Zᵀ∇²\_xx ℒ(x\*, λ\*)Z
>
>
>
> ---
>
>
>
> Và đoạn cuối nói về cách tính matrix Z, có nhiều cách, nhưng một cách đó là: Dùng QR factorization đối với matrix A(x\*)ᵀ:
>
>
>
> A(x\*)ᵀ = Q \[R; 0\] = \[Q1, Q2\]\[R; 0\] = Q1 R + Q2 0 = Q1R (QR factorization thì xem lại trong appendix)
>
>
>
> Khi đó nếu R non-singular thì ta có Z = Q2.
>
>
>
> Là sao: Ta còn nhớ trong MIT 1806 đã học, QR factorization, tiêu biểu là Gram-Smidth là quá trình ta đi từ một bộ basis của column-space của matrix A, và dựng một bộ orthogonal-normal basis Q: A = QR.
>
>
>
> Vậy thì cứ hiểu là thuật toán nào đó sẽ cho ta kết quả phân tách cho là A(x\*)ᵀ = Q1R, thử xem vì sao Q2 lại là matrix Z cần tìm:
>
>
>
> Transpose hai vế: A(x\*) = RᵀQ1ᵀ
>
>
>
> Thử nhân vector w = Q2u với A(x\*): A(x\*)w = A(x\*)Q2u = RᵀQ1ᵀQ2u
>
>
>
> Mà Q = \[Q1, Q2\] là orthogonal matrix (đã nói quá trình QR factor là ta dựng một bộ orthogonal-normal basis của C(A) mà, tức Q là matrix có các cột vuông góc và unit norm), nên xét Q1ᵀQ2, là matrix có các phần tử ij là kết qủa của phép dot product của hàng i của Q1ᵀ và cột j của Q2, và đây đều là hai cột nào đó của Q, nên kết quả ra 0. Do đó Q1ᵀQ2 là matrix 0 (không phải số 0 nhé)
>
>
>
> Vậy A(x\*)w = A(x\*)Q2u = Rᵀ \[matrix 0\] u = 0, chứng tỏ Q2u chính là nullspace vector, và Q2 chính là matrix Z cần tìm.
>
>
>
> ---
>
>
>
> Còn nếu R singular thì dùng một phiên bản cải tiến tí xíu của cái này ta se có được Z.
>
>
>
> Nhưng nói chung là ý tưởng chính của phần này là giúp ta có thể có một cách check điều kiện cần / đủ bậc hai dễ hơn so với lý thuyết khái quát.
>
>
>
> Thế còn vì sao có vụ singular hay không singular?
>
>
>
> ---

📹 [Xem video trên YouTube](https://youtu.be/oS8uhtEOI9w)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải trực quan cách chuyển từ critical cone sang null space thông qua điều kiện strict complementarity, cũng như nguồn gốc của ma trận Z từ phân tích QR. Một vài chi tiết nhỏ về thuật ngữ và ký hiệu cần được chuẩn hóa lại.
>
> **🟡 Minor issues**
>
> **1.** *"vuông góc với constraint ci(x) i ∈ 𝒜(x*)"*
>
> Diễn đạt chưa chính xác về mặt toán học. Hướng w vuông góc với gradient của ràng buộc (∇ci(x*)), không phải vuông góc với hàm ràng buộc ci(x).
>
> **2.** *"critical cone 𝒞(x*, λ*) chính là N(M)"*
>
> Lỗi typo ký hiệu ma trận M thay vì N(A(x*)) như đang phân tích trong ngữ cảnh.
>
> **3.** *"đã nói quá trình QR factor là ta dựng một bộ orthogonal-normal basis của C(A) mà"*
>
> Ở đây đang thực hiện QR cho ma trận chuyển vị A(x*)^T, do đó Q1 là cơ sở trực chuẩn của Range(A(x*)^T) (tức Row space của A(x*)), còn Q2 là cơ sở trực chuẩn của Nullspace của A(x*). Ghi C(A) dễ gây hiểu nhầm sang column space của A.
>
>
> **✓ Strengths**
> - Hiểu rất rõ bản chất tại sao strict complementarity giúp critical cone biến từ một nón đa diện phức tạp thành một không gian con tuyến tính (null space).
> - Tự triển khai và chứng minh mạch lạc vì sao khối ma trận Q2 từ phép phân tích QR của A(x*)^T lại thỏa mãn A(x*)Q2 = 0 để làm ma trận Z.
> - Kết nối chính xác điều kiện dạng toàn phương trên critical cone với tính bán xác định dương của projected Hessian Z^T ∇²_xx L Z.
>
> **💡 Deeper notes**
> - Sách ghi 'slightly weaker but easier to verify' vì trong trường hợp tổng quát (khi vi phạm strict complementarity), critical cone là một nón hẹp hơn; việc xấp xỉ nó bằng một subspace chứa nó sẽ làm điều kiện đủ trở nên ngặt hơn và điều kiện cần yếu đi một chút.

<br>

<a id="node-cok7zlx"></a>

###### Projected Hessians — null-space basis via QR factorization
<sub>Hessian chiếu — cơ sở không gian không qua phân rã QR</sub>

<p align="center"><kbd><img src="assets/rtak1pjye2.png" width="80%"></kbd></p>

> [!NOTE]
> Để hiểu vì sao đoạn trước nói
>
>
>
> Ôn lại QR factor, với một dạng mình đã học trong MIT 18.06 Gram-Smidth:
>
>
>
> Ý tưởng là: Cho ta matrix A, ví dụ kích thước 3 × 2 với các cột a1, a2. Và giả sử a1, a2 độc lập. Ta muốn đi tạo một bộ orthogonal basis q1, q2 của C(A).
>
>
>
> Cách làm: Bước 1: cho q1 = a1, q1 trùng hướng a1. Và chuẩn hóa chiều dài nó: q1 = a1/||a1||, sẽ có length = 1.
>
>
>
> Bước 2: Chiếu a2 lên q1,lấy phần dư đem chuẩn hóa có q2:
>
>
>
> Chiếu của a2 lên a1, ta được vector trong span{q1}: q1x̂, phần dư là a2 - q1x̂ sẽ vuông góc với a1:
>
>
>
> q1ᵀ(a2 - q1x̂) = 0 ⇔ q1ᵀa2 = q1ᵀq1x̂ ⇔ x̂ = q1ᵀa2/q1ᵀq1 = x̂ = q1ᵀa2
>
>
>
> Vậy phần dư là (a2 - q1q1ᵀa2) = (𝐈 - q1q1ᵀ)a2.
>
>
>
> Đem chuẩn hóa và gán cho q2: q2 = (𝐈 - q1q1ᵀ)a2 / ||(𝐈 - q1q1ᵀ)a2||
>
>
>
> Nếu có a3, tương tự, ta lại chiếu a3 lên span{q1,q2} và lấy phần dư đem chuẩn hóa gán cho q3.
>
>
>
> Thế thì như vậy, A = QR thực chất chỉ là phản ánh liên hệ giữa các a1, a2 và q1, q2 thông qua matrix hệ số là R.
>
>
>
> Tuy nhiên, đó là reduced QR factor.
>
>
>
> Trong phiên bản đầy đủ, ta có thể bổ sung thêm q3, bằng cách tạo vector nằm ngoài C(A), và chiếu nó lên C(A) (cũng là span{q1, q2}), rồi lấy phần dư đem normalize và như vậy các cột của Q, sẽ đủ để span toàn bộ R³.
>
>
>
> Thế thì từ đó ta sẽ hiểu, xem xét Q = \[q1, q2 | q3\] = \[Q1 | Q2\] (tức Q1 có hai cột là q1 q2, Q2 có 1 cột là q3) ta sẽ thấy C(Q1) = C(A), còn C(Q2), chính là left nullspace của A, tức N(Aᵀ) (do đây là hai subspace orthogonal complement)
>
>
>
> Rồi, tới đây ta đã đủ để hiểu vì sao khi factor A(x\*)ᵀ = \[Q1 Q2\]\[R; 0\] thì lại gán Q2 cho Z, là matrix mà column space là nullspace của A(x\*)
>
>
>
> Dễ hiểu là, theo như ta vừa nói, thì các cột của Q1 chính là orthogonal basis của C(A(x\*)ᵀ) và các cột cột Q2 là orthogonal basis của left nullspace N(A(x\*)ᵀᵀ), và chính là N(A(x\*)) (A(x\*)ᵀᵀ = A(x\*)). Như vậy các cột của Q2 là orthogonal basis của nullspace của A(x\*). Nên gán nó cho Z là đúng rồi.
>
>
>
> ---
>
>
>
> Thế thì còn vụ R non-singular thì sao mà singular thì sao.
>
>
>
> R là gì, như đã nói, trong A = QR thì R chỉ là matrix chứa hệ số giúp liên hệ basis của C(A) và basis của Q.
>
>
>
> Ví dụ quy trình lập luận ở trên cho thấy giá trị của R như sau:
>
>
>
> Gán q1 bởi a1 / ||a1||. Tức là với A = QR, thì a1 (tức cột 1 của A) = ||a1|| × q1 + 0 × q2, và như vậy cột 1 của R là \[||a1||, 0\]ᵀ
>
>
>
> Để có q2, như ở trên ta có q2 = (𝐈 - q1q1ᵀ)a2 / ||(𝐈 - q1q1ᵀ)a2||
>
>
>
> ⇔ ||(𝐈 - q1q1ᵀ)a2|| q2 = (𝐈 - q1q1ᵀ)a2
>
>
>
> ⇔ ||(𝐈 - q1q1ᵀ)a2|| q2 = a2- q1q1ᵀa2
>
>
>
> ⇔ q1q1ᵀa2 + ||(𝐈 - q1q1ᵀ)a2|| q2 = a2
>
>
>
> ⇔ a2 = q1q1ᵀa2 + ||(𝐈 - q1q1ᵀ)a2|| q2
>
>
>
> ⇔ a2 = q1(q1ᵀa2) + ||(𝐈 - q1q1ᵀ)a2|| q2
>
>
>
> để ý (q1ᵀa2), là scalar (tích vô hướng hai vector), ta di chuyển tùy ý
>
>
>
> ⇔ a2 = (q1ᵀa2) q1 + ||(𝐈 - q1q1ᵀ)a2|| q2
>
>
>
> Vậy cột thứ 2 của R là \[q1ᵀa2, ||(𝐈 - q1q1ᵀ)a2||\]ᵀ
>
>
>
> Vậy matrix R có 2 cột là: \[||a1||, 0\]ᵀ và \[q1ᵀa2, ||(𝐈 - q1q1ᵀ)a2||\]ᵀ thì nghĩ xem nó là gì:
>
>
>
> Với R11, thì ||a|| chính là chiều dài của q1 (sau khi gán q1 = a1) trước đi đem chuẩn hóa.
>
>
>
> R22 = ||(𝐈 - q1q1ᵀ)a2|| cũng chính là chiều dài của phần dư: a2 - hình chiếu của a2 lên span{q1}, = q1q1ᵀa2) trước khi đem chuẩn hóa, và gán cho q2.
>
>
>
> Theo quy luật đó R33 cũng sẽ là chiều dài của phần dư (a3 - hình chiếu của a3 lên span{q1,q2} trước khi đem chuẩn hóa, và gán cho q3
>
>
>
> Vậy thì ta sẽ thấy thế này: Nếu R22 bằng 0 thì có ý nghĩa gì?
>
>
>
> Vì R22 là chiều dài phần dư của a2 sau khi trừ đi hình chiếu của a2 lên span{q1}, nên R22 CHỈ CÓ THỂ BẰNG 0 NẾU NHƯ SAU KHI CHIẾU a2 lên span {q1} (cũng là span {a1} THÌ KHÔNG CÒN PHẦN DƯ NÀO. VÀ ĐIỀU NÀY CHỈ CÓ THỂ XẢY RA KHI: a2 ĐÃ NẰM SẴN TRONG span{q1}. Mà điều này đồng nghĩa: a2 có thể được thể hiện bởi một linear combination nào đó của a1 (hay q1), tức a2 PHỤ THUỘC TUYẾN TÍNH a1.
>
>
>
> Tương tự, nếu R33 bằng 0, thì chỉ có thể giải thích bằng cách sau khi chiếu a3 lên span{q1, q2} (chú ý, cũng là span {a1, a2} thì chẳng còn dư gì, đồng nghĩa a3 đã nằm sẵn trong subspace này, và như vậy a3 phụ thuộc tuyến tính a1, a2.
>
>
>
> Rồi, một điểm nữa trước khi ta kết bài: Matrix R dễ thấy là matrix tam giác trên, theo MIT 1806 đã học, thì với triangular matrix, eigenvalue chính là nằm trên đường chéo.
>
>
>
> À, như vậy, nếu R non-singular, thì det R khác 0 ⇔ tích các eigenvalue khác 0 ⇔ mọi eigenvalue đều khác 0 ⇔ mọi phần tử trên đường chéo đều khác 0 và như lập luận ở trên, điều này chứng tỏ: KHÔNG CÓ VECᵀOR CỘT aj NÀO NẰM SẴN TRONG SUBSPACE SPAN BỞI {a1,...aj-1} tức các cột trước đó, Và dĩ nhiên cho thấy CÁC CỘT CỦA A ĐỀU ĐỘC LẬP
>
>
>
> Và ngược lại, nếu R singular, thì cho thấy các cột của A phụ thuộc.
>
>
>
> ---
>
>
>
> À như vậy áp dụng cái này, quay lại bài toán của ta: A(x\*)ᵀ = Q1 R ta sẽ hiểu rằng:
>
>
>
> Khi R non-singular, chính là cho thấy các cột của A(x\*)ᵀ độc lập mà A(x\*) là matrix mà các hàng là các gradient ∇ci(x\*), nên các cột của A(x\*)ᵀ chính là các ∇ci(x\*). Vậy điều này có nghĩa là các ∇ci(x\*) độc lập tuyến tính và ngược lại, thì cho thấy chúng phụ thuộc tuyến tính.
>
>
>
> Như vậy ta hiểu vì sao trong sách nói. (....is singular indicating that the active **constraint gradients** are **linearly dependent**), ..."

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải thích rất trực quan và chặt chẽ từ bản chất thuật toán Gram-Schmidt đến cấu trúc của ma trận tam giác R và các không gian con cơ bản. Bạn hoàn toàn nắm vững lý do tại sao Z = Q2 và ý nghĩa tính khả nghịch của R.
>
> **✓ Strengths**
> - Dẫn xuất chuẩn xác biểu diễn đại số của Gram-Schmidt để chứng minh các phần tử trên đường chéo R_ii chính là độ dài phần dư trước khi chuẩn hóa.
> - Liên hệ chính xác giữa bốn không gian con cơ bản: chỉ ra C(Q1) là không gian cột của A(x*)^T và C(Q2) là phần bù vuông góc, tức nullspace của A(x*), từ đó giải thích vì sao Z = Q2.
> - Lập luận logic từ tính chất định thức/eigenvalue của ma trận tam giác R để suy ra mối quan hệ tương đương giữa tính khả nghịch của R và tính độc lập tuyến tính của các gradient ràng buộc.
>
> **💡 Deeper notes**
> - Trong tính toán số thực tế (numerical linear algebra), phép phân tích QR thường dùng phản xạ Householder hoặc phép quay Givens thay vì Gram-Schmidt cổ điển để đảm bảo tính trực giao số học (loss of orthogonality).
> - Khi R bị suy biến (rank-deficient), thuật toán phân tích QR có hoán vị cột (column pivoting: A^T P = Q R) giúp dồn các cột độc lập tuyến tính lên trước, tách R thành dạng khối tam giác trên khả nghịch và khối bằng 0, từ đó vẫn xác định được ma trận Z cho nullspace.

**🔗 See also:** [General reduction — QR factorization for well-conditioned bases](./153_elimination_of_variables.md#node-nlqpdrl)

<br>

