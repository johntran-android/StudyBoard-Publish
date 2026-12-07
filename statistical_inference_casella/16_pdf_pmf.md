# 1.6 PDF & Pmf

📊 **Progress:** `4` Notes | `5` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Definition 1.6.1 — Probability mass function** · Định nghĩa 1.6.1 — Hàm khối xác suất |
| 1 | [Definition 1.6.1 — definition and application](#node-6k21kkz)<br><sub>Định nghĩa 1.6.1 — định nghĩa và ứng dụng</sub> |
| | **Continuous random variables** · Biến ngẫu nhiên liên tục |
| 2 | [Continuous random variables — proof that P(X = x) = 0](#node-29g5dq1)<br><sub>Biến ngẫu nhiên liên tục — chứng minh P(X = x) = 0</sub> |
| | **Theorem 1.6.5 — Valid PMF and PDF conditions** · Định lý 1.6.5 — Điều kiện hợp lệ của PMF và PDF |
| 3 | [Theorem 1.6.5 — necessary and sufficient conditions](#node-1qsxqre)<br><sub>Định lý 1.6.5 — điều kiện cần và đủ</sub> |
| | **Definition 1.6.3 — Probability density function** · Định nghĩa 1.6.3 — Hàm mật độ xác suất |
| 4 | [Definition 1.6.3 — definition and properties](#node-rm16ntz)<br><sub>Định nghĩa 1.6.3 — định nghĩa và tính chất</sub> |

---

<a id="node-05uz3pr"></a>

<br>

<a id="node-6k21kkz"></a>

## Definition 1.6.1 — definition and application
<sub>Định nghĩa 1.6.1 — định nghĩa và ứng dụng</sub>

<p align="center"><kbd><img src="assets/ecg4lhhwx3h.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9amvi7abyh.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là pmf và pdf là nói về "**point probability**" ý là **xác xuất tại một điểm**
> khác với cdf là **xác suất mà giá trị của random variable nằm trong
> khoảng** (từ -∞ đến x).
>
>
>
> Đầu tiên là **pmf**: theo định nghĩa nó **fX(x) = P(X = x)**.
>
>
>
> Nên ví dụ với **Geometric** distribution Geom(p) khi ta đã biết **P(X=x) =
> (1-p)^(x-1)p** khi x = 1,2... thì đó cũng là pmf của Geom(p).
>
>
>
> Ý sau khi nhắc đến bước nhảy là vì trong những bài trước ta đã thấy rằng
> **bước nhảy của cdf tại x** sẽ tương ứng với giá trị của P(X=x). Nên từ đó gs
> cho rằng ta có thể dùng pmf để tính xác suất trong một khoảng.
>
>
>
> Đại khái là vầy giả sử ta cần tính P(X ∈ [a, b]). Thì cái này sẽ bằng P(X ∈
> [-∞, b]) - P(X ∈ [-∞, a]) (cái này là vì dùng axiom 3 (probability of disjoint
> events thôi)
>
>
>
> Tức là bằng **F_X(b) - F_X(a)**, nhưng bữa trước đã thấy **khoảng chênh lệch**
> giữa hai cái cdf này **đúng bằng tổng các bước nhảy** của cdf **tại các giá trị
> của x trong đoạn này.**
>
>
>
> Do đó theo kết quả này ta có:
>
>
>
> **F_X(b) - F_X(a) = ∑ P(X = x) , x** ∈ **[a, b].**
>
>
>
> Vậy áp dụng cho Geom(p) distribution:
>
>
>
> P(X ∈ [a, b]) = ∑ P(X = x) , x ∈ [a, b]
>
>
>
> = **∑x** ∈ **[a:b] (1-p)^(1-x)p**
>
>
>
> Ta cũng có thể lập luận rằng:
>
>
>
> X ∈ [a, b] = ⋃i (X = i) i ∈ a:b
>
>
>
> Nên theo axiom 3:
>
>
>
> P(X ∈ [a, b]) = P(⋃i (X = i) i ∈ a:b)
>
>
>
> = ∑i=a:b P(X=i) = ∑i=a:b fX(i)
>
>
>
> Trường hợp đặc biệt:
>
>
>
> P(X ∈ (-∞, b]) = P(X ∈ (-∞, 0)) + P(X ∈ [0, b])
>
>
>
> = 0 + P(X ∈ [0, b]) = ∑k=0:b fX(k)
>
> ĐỊNH NGHĨA PMF

<br>

<a id="node-29g5dq1"></a>

### Continuous random variables — proof that P(X = x) = 0
<sub>Biến ngẫu nhiên liên tục — chứng minh P(X = x) = 0</sub>

<p align="center"><kbd><img src="assets/t21vy551gca.png" width="80%"></kbd></p>

> [!NOTE]
> Vài điểm đã học trong stat110.
>
>
>
> Đầu tiên là khi nói qua **continuous** random variable, thì
> ta sẽ có **pdf** thay cho pmf. Mình vẫn hay nghe với
> continuous random variable thì **P(X=x) = 0** mà chưa
> thấy một lập luận theo toán học nào cho việc này. Thì ở
> đây nó là như vầy:
>
>
>
> Xét event **(X = x)**, nó dĩ nhiên là subset của **(x ≤ X ≤ x +
> ϵ)** Theo một theorem đã học trong set theory: A ⊂ B =>
> P(A) ≤ P(B). Do đó **P(X = x) ≤ P(x ≤ X ≤ x + ϵ)**
>
>
>
> Và **P(x ≤ X ≤ x + ϵ) thì bằng F_X(x + ϵ) - F_X(x)**. Và vì điều
> này **đúng với mọi eps dương** nên nó **vẫn đúng khi eps
> vô cùng nhỏ**:
>
>
>
> P(X = x) ≤ lim ϵ -> 0+ [ F_X(x + ϵ) - F_X(x) ] và cái này bằng 0
>
>
>
> Vậy **P(X = x) ≤ 0** mà theo **axiom 1**, nó cũng **ko âm** vậy
> suy ra **P(X = x) = 0**
>
>
>
> ====
>
>
>
> Ngoài ra mấy cái kia biết hết rồi như d/dx F_X(x) =
> f_X(x) và F_X(x) = ∫-∞:x f_X(t)dt
>
>
>
> Cũng như là vì P(X = x) = 0 nên đối với continuous
> random variable thì xác suất X in khoảng hay đoạn
> không quan trọng
>
> Chứng minh với continuous random
> variable thì PMF P(X = x) = 0

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú nắm rất tốt ý tưởng dùng tính liên tục của hàm CDF để chứng minh P(X=x)=0 đối với biến ngẫu nhiên liên tục. Tuy nhiên, bạn đã nhầm lẫn về dấu mút của khoảng khi tính qua CDF so với chứng minh gốc trong tài liệu.
>
> **🟡 Minor issues**
>
> **1.** *"Xét event (X = x), nó dĩ nhiên là subset của (x ≤ X ≤ x + ϵ)... Và P(x ≤ X ≤ x + ϵ) thì bằng F_X(x + ϵ) - F_X(x)"*
>
> Theo định nghĩa CDF, $F_X(b) - F_X(a) = P(a < X \le b)$. Do đó $F_X(x + \epsilon) - F_X(x) = P(x < X \le x + \epsilon)$, khoảng này là nửa mở bên trái và không chứa điểm $X = x$. Nếu dùng khoảng đóng $[x, x + \epsilon]$ thì $P(x \le X \le x + \epsilon) = P(X = x) + P(x < X \le x + \epsilon)$, khiến lập luận bị vòng tròn. Trong giáo trình, tác giả chọn khoảng $(x - \epsilon, x]$ để mút $x$ có dấu '$\le$' (chứa điểm $x$) và $P(x - \epsilon < X \le x) = F_X(x) - F_X(x - \epsilon)$.
>
> **2.** *"Theo một theorem đã học trong set theory: A ⊂ B => P(A) ≤ P(B)"*
>
> Tính chất này là tính đơn điệu (monotonicity) của độ đo xác suất (probability theory), không phải một định lý đơn thuần của lý thuyết tập hợp (set theory).
>
>
> **✓ Strengths**
> - Nắm vững bản chất việc chặn xác suất $P(X = x)$ bởi một biến thiên của hàm CDF $F_X$ và cho giới hạn $\epsilon \to 0$.
> - Hiểu đúng hệ quả quan trọng của $P(X = x) = 0$: trong biến ngẫu nhiên liên tục, việc lấy dấu khoảng mở hay đoạn đóng không làm thay đổi xác suất tích phân.
>
> **💡 Deeper notes**
> - Chứng minh này dựa trực tiếp vào giả thiết $F_X$ liên tục tại $x$. Với biến ngẫu nhiên rời rạc hoặc hỗn hợp, $F_X$ có bước nhảy tại điểm có xác suất dương, do đó $\lim_{\epsilon \to 0^+} [F_X(x) - F_X(x - \epsilon)] = P(X = x) > 0$.

**🔗 See also:** [Accept/Reject algorithm — motivation via bounding box for Beta distribution](./56_generating_random_sample.md#node-aebauln) · [Example 10.3.2 — simulation of test statistic distribution](./103_hypothesis_testing.md#node-goitpzx)

<br>

<a id="node-1qsxqre"></a>

#### Theorem 1.6.5 — necessary and sufficient conditions
<sub>Định lý 1.6.5 — điều kiện cần và đủ</sub>

<p align="center"><kbd><img src="assets/jjph0u7inq.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ về pdf.
>
>
>
> Sau đó là một theorem đã học trong stat110: để trở thành valid
> pmf/pdf thì function cần thỏa điều kiện là
>
>
>
> 1) ko âm
>
>
>
> 2) tổng các possible values = 1 (với pmf thì là tổng ∑xi fX(xi) = 1.
>
>
>
> Với pdf thì là tích phân
>
> QUAY LẠI SAU

<br>

<a id="node-rm16ntz"></a>

##### Definition 1.6.3 — definition and properties
<sub>Định nghĩa 1.6.3 — định nghĩa và tính chất</sub>

<p align="center"><kbd><img src="assets/qd45nt1omzh.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **0/100** · ✗ Fix first
>
> Ghi chú hiện chưa có bất kỳ nội dung hoặc phân tích nào liên quan đến tài liệu, bạn chỉ mới để lại lời nhắc sẽ quay lại sau.
>
> **🔴 Critical issues**
>
> **1.** *"QUAY LẠI SAU"*
>
> Chưa có nội dung ghi chú hay xử lý kiến thức nào từ tài liệu được thực hiện.
>
>
> **💡 Deeper notes**
> - Tài liệu đề cập đến việc chuẩn hóa một hàm không âm có tích phân hữu hạn thành pdf, cùng với trường hợp ngoại lệ (tính liên tục tuyệt đối / absolutely continuous) khi hàm phân phối F_X(x) liên tục nhưng không khả vi (ví dụ: hàm Cantor).

<br>

