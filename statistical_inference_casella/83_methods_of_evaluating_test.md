# 8.3 Methods Of Evaluating Test

📊 **Progress:** `53` Notes | `64` Screenshots | `7` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**54 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 54 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to evaluating tests** · Mở đầu về đánh giá kiểm định |
| 1 | [Introduction — motivation for evaluating test procedures](#node-htj9wfs)<br><sub>Mở đầu — động lực đánh giá các thủ tục kiểm định</sub> |
| | **Error probabilities and rejection regions** · Xác suất sai lầm và miền bác bỏ |
| 2 | [Error probabilities — type I and Type II errors via rejection regions](#node-qbi9ma9)<br><sub>Xác suất sai lầm — sai lầm loại I và loại II qua miền bác bỏ</sub> |
| | **Definition 8.3.1 — Power function** · Định nghĩa 8.3.1 — Hàm lực |
| 3 | [Definition 8.3.1 — definition and ideal behavior of power function](#node-bksfmes)<br><sub>Định nghĩa 8.3.1 — định nghĩa và dáng điệu lý tưởng của hàm lực</sub> |
| | **Example 8.3.2 — Binomial test power function** · Ví dụ 8.3.2 — Hàm lực kiểm định nhị thức |
| 4 | [Example 8.3.2 — power function for binomial testing](#node-qxpdaeg)<br><sub>Ví dụ 8.3.2 — hàm lực cho bài toán kiểm định nhị thức</sub> |
| | **Example 8.3.3 — Normal LRT power function** · Ví dụ 8.3.3 — Hàm lực của LRT phân phối chuẩn |
| 5 | [Example 8.3.3 — derivation of normal LRT statistic](#node-23bm9zy)<br><sub>Ví dụ 8.3.3 — thiết lập thống kê kiểm định LRT chuẩn</sub> |
| 6 | [Example 8.3.3 — deriving the power function using standard normal](#node-55xkcix)<br><sub>Ví dụ 8.3.3 — rút ra hàm lực dựa trên chuẩn tắc</sub> |
| | **Example 8.3.4 — Sample size determination** · Ví dụ 8.3.4 — Xác định cỡ mẫu |
| 7 | [Example 8.3.4 — motivation for choosing sample size via power](#node-xi0y2b7)<br><sub>Ví dụ 8.3.4 — động lực chọn cỡ mẫu qua hàm lực</sub> |
| 8 | [Example 8.3.4 — solving for threshold and sample size](#node-twddvnv)<br><sub>Ví dụ 8.3.4 — giải tìm ngưỡng c và cỡ mẫu n</sub> |
| 9 | [Example 8.3.4 — reading the standard normal Z-table](#node-rbze5n3)<br><sub>Ví dụ 8.3.4 — tra bảng giá trị phân phối chuẩn tắc Z</sub> |
| | **Definition 8.3.5 — Size and level of a test** · Định nghĩa 8.3.5 — Kích thước và mức kiểm định |
| 10 | [Definition 8.3.5 — definition of size α and level α tests](#node-zxo9ogt)<br><sub>Định nghĩa 8.3.5 — định nghĩa kiểm định kích thước α và mức α</sub> |
| 11 | [Definition 8.3.5 — rationale for prioritizing Type I error control](#node-njf27mc)<br><sub>Định nghĩa 8.3.5 — cơ sở ưu tiên kiểm soát sai lầm loại I</sub> |
| | **Example 8.3.6 — Size of normal LRT** · Ví dụ 8.3.6 — Kích thước của LRT chuẩn |
| 12 | [Example 8.3.6 — constructing a size α LRT](#node-8t9g9rt)<br><sub>Ví dụ 8.3.6 — xây dựng LRT có kích thước α</sub> |
| 13 | [Example 8.3.6 — simplification when null space is a singleton](#node-csqvj7r)<br><sub>Ví dụ 8.3.6 — sự đơn giản khi không gian giả thuyết không có một điểm</sub> |
| | **Cutoff points of distributions** · Điểm cắt của các phân phối |
| 14 | [Cutoff points — notation for standard critical values](#node-ib3olsc)<br><sub>Điểm cắt — ký hiệu các giá trị tới hạn chuẩn</sub> |
| | **Example 8.3.8 — Size of union-intersection test** · Ví dụ 8.3.8 — Kích thước kiểm định hợp-giao |
| 15 | [Example 8.3.8 — evaluating size for union-intersection test](#node-aruspge)<br><sub>Ví dụ 8.3.8 — đánh giá kích thước cho kiểm định hợp-giao</sub> |
| | **Definition 8.3.7 — Unbiased test** · Định nghĩa 8.3.7 — Kiểm định không chệch |
| 16 | [Definition 8.3.7 — definition of an unbiased test](#node-21ae20z)<br><sub>Định nghĩa 8.3.7 — định nghĩa kiểm định không chệch</sub> |
| | **Example 8.3.10 — Unbiased normal LRT** · Ví dụ 8.3.10 — LRT chuẩn không chệch |
| 17 | [Example 8.3.10 — proving the one-sided normal LRT is unbiased](#node-gca38ub)<br><sub>Ví dụ 8.3.10 — chứng minh LRT chuẩn một phía là không chệch</sub> |
| | **Most powerful tests introduction** · Mở đầu về kiểm định mạnh nhất |
| 18 | [UMP introduction — concept of uniformly most powerful tests](#node-i8kwc7p)<br><sub>Mở đầu UMP — khái niệm kiểm định mạnh nhất đều</sub> |
| | **Theorem 8.3.12 — Neyman-Pearson lemma** · Định lý 8.3.12 — Bổ đề Neyman-Pearson |
| 19 | [Theorem 8.3.12 — statement of Neyman-Pearson lemma](#node-00oute9)<br><sub>Định lý 8.3.12 — phát biểu bổ đề Neyman-Pearson</sub> |
| 20 | [Theorem 8.3.12 — proof (a): sufficiency of likelihood ratio rule](#node-jagupr6)<br><sub>Định lý 8.3.12 — chứng minh (a): tính đủ của quy tắc tỉ số khả năng</sub> |
| 21 | [Theorem 8.3.12 — proof (b): uniqueness of the UMP test](#node-lw0vn5b)<br><sub>Định lý 8.3.12 — chứng minh (b): tính duy nhất của kiểm định UMP</sub> |
| | **Corollary 8.3.13 — UMP test via sufficient statistic** · Hệ quả 8.3.13 — Kiểm định UMP qua thống kê đủ |
| 22 | [Corollary 8.3.13 — statement on tests based on sufficient statistics](#node-qawk1aq)<br><sub>Hệ quả 8.3.13 — phát biểu về kiểm định dựa trên thống kê đủ</sub> |
| 23 | [Corollary 8.3.13 — proof using Neyman factorization theorem](#node-de2hwk8)<br><sub>Hệ quả 8.3.13 — chứng minh bằng định lý phân rã Neyman</sub> |
| | **Example 8.3.14 — UMP binomial test** · Ví dụ 8.3.14 — Kiểm định UMP nhị thức |
| 24 | [Example 8.3.14 — applying Neyman-Pearson lemma to binomial model](#node-u1a707d)<br><sub>Ví dụ 8.3.14 — áp dụng bổ đề Neyman-Pearson cho mô hình nhị thức</sub> |
| | **Example 8.3.15 — UMP test for normal mean** · Ví dụ 8.3.15 — Kiểm định UMP cho trung bình chuẩn |
| 25 | [Example 8.3.15 — finding the UMP test for normal means](#node-kd3nfb2)<br><sub>Ví dụ 8.3.15 — tìm kiểm định UMP cho giá trị trung bình chuẩn</sub> |
| | **Composite hypotheses and UMP tests** · Giả thuyết phức hợp và kiểm định UMP |
| 26 | [Composite hypotheses — extension beyond simple hypotheses](#node-ibjxbz4)<br><sub>Giả thuyết phức hợp — mở rộng ra ngoài giả thuyết đơn</sub> |
| | **Definition 8.3.16 — Monotone likelihood ratio** · Định nghĩa 8.3.16 — Tỉ số hợp lý đơn điệu |
| 27 | [Definition 8.3.16 — definition of monotone likelihood ratio property](#node-czw18og)<br><sub>Định nghĩa 8.3.16 — định nghĩa tính chất tỉ số hợp lý đơn điệu</sub> |
| | **Theorem 8.3.17 — Karlin-Rubin theorem** · Định lý 8.3.17 — Định lý Karlin-Rubin |
| 28 | [Theorem 8.3.17 — proof sketch via Neyman-Pearson lemma](#node-r9it3lg)<br><sub>Định lý 8.3.17 — phác thảo chứng minh qua bổ đề Neyman-Pearson</sub> |
| | **Example 8.3.18 — Karlin-Rubin test for normal mean** · Ví dụ 8.3.18 — Kiểm định Karlin-Rubin cho trung bình chuẩn |
| 29 | [Example 8.3.18 — one-sided composite test for normal mean](#node-5yjxrsb)<br><sub>Ví dụ 8.3.18 — kiểm định phức hợp một phía cho trung bình chuẩn</sub> |
| | **Nonexistence of UMP tests** · Sự không tồn tại của kiểm định UMP |
| 30 | [Nonexistence of UMP — limitations and restriction to subclasses](#node-2p2a5ur)<br><sub>Không tồn tại UMP — giới hạn và việc thu hẹp lớp kiểm định</sub> |
| | **Example 8.3.19 — Two-sided normal test nonexistence** · Ví dụ 8.3.19 — Không tồn tại UMP chuẩn hai phía |
| 31 | [Example 8.3.19 — setup for two-sided hypothesis testing](#node-2k0efzk)<br><sub>Ví dụ 8.3.19 — thiết lập bài toán kiểm định giả thuyết hai phía</sub> |
| 32 | [Example 8.3.19 — proving no UMP level α test exists](#node-66jeahy)<br><sub>Ví dụ 8.3.19 — chứng minh không tồn tại kiểm định UMP mức α</sub> |
| | **Sizes of UIT and IUT introduction** · Mở đầu về kích thước UIT và IUT |
| 33 | [UIT and IUT sizes — motivation for bounding sizes](#node-ajkikjr)<br><sub>Kích thước UIT và IUT — động lực tìm chặn trên cho kích thước</sub> |
| | **Theorem 8.3.21 — Size and power of UIT** · Định lý 8.3.21 — Kích thước và lực của UIT |
| 34 | [Theorem 8.3.21 — rejection region of UIT based on LRTs](#node-oaiy187)<br><sub>Định lý 8.3.21 — miền bác bỏ của UIT xây dựng từ LRT</sub> |
| | **Example 8.3.22 — Two-sided LRT as a UIT** · Ví dụ 8.3.22 — LRT hai phía dưới dạng UIT |
| 35 | [Example 8.3.22 — equivalence of two one-sided t-tests to LRT](#node-27dn67w)<br><sub>Ví dụ 8.3.22 — sự tương đương giữa hai t-test một phía và LRT</sub> |
| | **Theorem 8.3.21 — Size and power of UIT** · Định lý 8.3.21 — Kích thước và lực của UIT |
| 36 | [Theorem 8.3.21 — comparing power of LRT and UIT](#node-ie7qjx1)<br><sub>Định lý 8.3.21 — so sánh hàm lực giữa LRT và UIT</sub> |
| | **Theorem 8.3.23 — Level of IUT** · Định lý 8.3.23 — Mức của IUT |
| 37 | [Theorem 8.3.23 — statement and proof of level upper bound](#node-ao26tgd)<br><sub>Định lý 8.3.23 — phát biểu và chứng minh chặn trên mức IUT</sub> |
| 38 | [Theorem 8.3.23 — practical comparison between UIT and IUT bounds](#node-h45l6rn)<br><sub>Định lý 8.3.23 — so sánh thực tiễn giữa các chặn của UIT và IUT</sub> |
| | **Theorem 8.3.24 — Size of IUT** · Định lý 8.3.24 — Kích thước của IUT |
| 39 | [Theorem 8.3.24 — conditions for an IUT to be size α](#node-1te0ejj)<br><sub>Định lý 8.3.24 — điều kiện để kiểm định IUT đạt kích thước α</sub> |
| | **Example 8.3.25 — Intersection-union bioequivalence test** · Ví dụ 8.3.25 — Kiểm định giao-hợp tương đương sinh học |
| 40 | [Example 8.3.25 — application of IUT in bioequivalence testing](#node-9tj4tij)<br><sub>Ví dụ 8.3.25 — áp dụng kiểm định IUT trong tương đương sinh học</sub> |
| | **Reporting test results and p-values** · Báo cáo kết quả kiểm định và p-value |
| 41 | [Reporting tests — fixed level reporting versus p-values](#node-mlq6voe)<br><sub>Báo cáo kiểm định — báo cáo theo mức cố định so với p-value</sub> |
| | **Definition 8.3.25 — Valid p-value** · Định nghĩa 8.3.25 — p-value hợp lệ |
| 42 | [Definition 8.3.25 — definition of test statistic p(X) and validity](#node-ymx7htu)<br><sub>Định nghĩa 8.3.25 — định nghĩa thống kê kiểm định p(X) và tính hợp lệ</sub> |
| | **Theorem 8.3.27 — Constructing valid p-values** · Định lý 8.3.27 — Xây dựng p-value hợp lệ |
| 43 | [Theorem 8.3.27 — statement on constructing valid p-values](#node-hqaq0hw)<br><sub>Định lý 8.3.27 — phát biểu phương pháp tạo p-value hợp lệ</sub> |
| 44 | [Theorem 8.3.27 — proof using probability integral transform](#node-aax4fpl)<br><sub>Định lý 8.3.27 — chứng minh bằng phép biến đổi tích phân xác suất</sub> |
| | **Example 8.3.28 — Two-sided normal test p-value** · Ví dụ 8.3.28 — p-value cho kiểm định chuẩn hai phía |
| 45 | [Example 8.3.28 — computing two-sided p-value for normal mean](#node-yn1ggv1)<br><sub>Ví dụ 8.3.28 — tính p-value hai phía cho trung bình chuẩn</sub> |
| | **Example 8.3.29 — One-sided normal test p-value** · Ví dụ 8.3.29 — p-value cho kiểm định chuẩn một phía |
| 46 | [Example 8.3.29 — LRT statistic and p-value for one-sided test](#node-678mezi)<br><sub>Ví dụ 8.3.29 — thống kê LRT và p-value cho kiểm định một phía</sub> |
| | **Conditioning on sufficient statistics for p-values** · Điều kiện hóa trên thống kê đủ để tìm p-value |
| 47 | [Conditional p-values — constructing p-values given a sufficient statistic](#node-e7v2aj1)<br><sub>p-value điều kiện — xây dựng p-value khi có thống kê đủ</sub> |
| | **Example 8.3.31 — Fisher's exact test** · Ví dụ 8.3.31 — Kiểm định chính xác Fisher |
| 48 | [Example 8.3.31 — formulating Fisher's exact test via conditioning](#node-29b2q27)<br><sub>Ví dụ 8.3.31 — thiết lập kiểm định chính xác Fisher qua điều kiện hóa</sub> |
| | **Loss function optimality in testing** · Tính tối ưu hàm tổn thất trong kiểm định |
| 49 | [Loss optimality — decision-theoretic framework for hypothesis testing](#node-7n5m9pk)<br><sub>Tối ưu tổn thất — khung lý thuyết quyết định cho kiểm định giả thuyết</sub> |
| 50 | [Loss optimality — definition of generalized 0-1 loss](#node-wm8y6m7)<br><sub>Tối ưu tổn thất — định nghĩa hàm tổn thất 0-1 tổng quát</sub> |
| 51 | [Loss optimality — calculating the risk function under 0-1 loss](#node-zzb4ycu)<br><sub>Tối ưu tổn thất — tính hàm rủi ro dưới hàm tổn thất 0-1</sub> |
| | **Example 8.3.32 — Risk function of normal UMP test** · Ví dụ 8.3.32 — Hàm rủi ro của kiểm định UMP chuẩn |
| 52 | [Example 8.3.32 — power derivation for the one-sided UMP test](#node-o7dx7qm)<br><sub>Ví dụ 8.3.32 — thiết lập lực cho kiểm định UMP một phía</sub> |
| 53 | [Example 8.3.32 — graph and behavior of the risk function](#node-n8tzfeq)<br><sub>Ví dụ 8.3.32 — đồ thị và đặc tính của hàm rủi ro</sub> |
| | **Distance-dependent loss functions** · Hàm tổn thất phụ thuộc khoảng cách |
| 54 | [Distance loss — accounting for magnitude of parameter discrepancy](#node-9giw7k8)<br><sub>Tổn thất khoảng cách — xét đến độ lệch tham số so với giả thuyết</sub> |

</details>

---

<a id="node-nxql2js"></a>

<br>

<a id="node-htj9wfs"></a>

## Introduction — motivation for evaluating test procedures
<sub>Mở đầu — động lực đánh giá các thủ tục kiểm định</sub>

<p align="center"><kbd><img src="assets/95h8tms6mxt.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái mình hiểu thế này: 8.2 chỉ mới nói về cách tìm / xây dựng cái
> decision rule, để quyết định reject hay ko reject H0. Mà công thức chung là
> ta sẽ dựa vào việc tính toán một statistic gọi là test statistic T(𝐱), để rồi
> đặt ra rule để mà reject H0 hay không dựa vào T(𝐱) này. Cụ thể là với
> LRT, ta sẽ tính LRT statistic λ(𝐗), và đặt rule: reject H0 nếu λ(𝐗) ≤ c.
> Hoặc với Bayes test, ta sẽ tính test  statistic là P(θ ∈ Θ0|𝐗), để rồi có thể
> đặt rule là: reject H0 khi P(θ ∈ Θ0|𝐗) ≤ c.
>
>
>
> Như vậy ta thấy, đầu tiên ta phải xây dựng test statistic. Nhưng sau đó phải
> đặt ra cái rule, để ra quyết định dựa trên giá trị của test statistic đó, mà trong
> hai case trên, chính là quyết định c là bao nhiêu.
>
>
>
> Thế thì, đại ý là ta có thể mắc sai lầm khi làm việc này. Và do đó, ta cần
> công cụ để mà đánh giá chất lượng của hypothesis test procedure.
>
>
>
> Và thường thường, người ta sẽ dùng cách tiếp cận là tính xác suất mắc sai
> lầm, và dùng nó để so sánh các hypothesis test và trong một số trường hợp
> có thể còn giúp chọn ra cái tốt nhất nữa.

<br>

<a id="node-qbi9ma9"></a>

### Error probabilities — type I and Type II errors via rejection regions
<sub>Xác suất sai lầm — sai lầm loại I và loại II qua miền bác bỏ</sub>

<p align="center"><kbd><img src="assets/3zs2scx37g4.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là một hypothesis test có thể mắc một trong hai loại sai
> sót: Type I Error:  là khi θ ∈ Θ0 nhưng test lại reject H0. Và Type I
> error là khi θ ∈ Θ0c nhưng test là accept H0.
>
>
>
> Thế thì khi θ ∈ Θ0, mà test cho kết luận reject H0 (Type I error), 
> thì tức là sao?
>
>
>
> → Thì có nghĩa observed value 𝐗 **nằm trong rejection region** của
> test.
>
>
>
> Như vậy có thể hiểu, việc (event) "Test mắc Type I error" chính
> là = (event) 𝐗 ∈ Rejection region R.
>
>
>
> ⇨ P(Type I error) = P_θ(𝐗 ∈ R)
>
>
>
> Ngược lại.
>
>
>
> Khi θ ∈ Θ0c, mà test cho kết luận accept H0, (Type II error), thì
> có nghĩa là, **x không nằm trong rejection region, cũng chính
> là nằm trong Rc** (complement của R)⇨ P(Type II error) = P_θ(𝐱 ∈ Rc) = 1 - P_θ(𝐱 ∈ R)
>
>
>
> ⇨ P_θ(𝐱 ∈ R) = 1 - P(Type II error)
>
>
>
> Kết luận:
>
>
>
> P_θ(𝐱 ∈ R) = P(Type I error) khi θ ∈ Θ0
>
>
>
> P_θ(𝐱 ∈ R) = 1 - P(Type II error) khi θ ∈ Θ0c

<br>

<a id="node-bksfmes"></a>

#### Definition 8.3.1 — definition and ideal behavior of power function
<sub>Định nghĩa 8.3.1 — định nghĩa và dáng điệu lý tưởng của hàm lực</sub>

<p align="center"><kbd><img src="assets/rrfjmun8ju8.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có định nghĩa của POWER FUNCTION CỦA MỘT HYPOTHESIS
> TEST với rejection region R:
>
>
>
> Nó được định nghĩa là một function theo θ: β(θ) = P_θ(𝐗 ∈ R).
>
>
>
> Vì sao nó là function theo θ? Đơn giản là vì đây là xác suất của event liên
> quan đến 𝐗, mà 𝐗 là random sample size n các rv X1,..Xn ~ f(xi|θ) nên dĩ
> nhiên đây phải là function theo θ.
>
>
>
> Thế thì như đã nói ở note trước: P_θ(𝐗 ∈ R) = Xác suất xảy ra Type I Error
> khi θ ∈ Θ0 và P_θ(𝐗 ∈ R) = 1 - Xác suất xảy ra Type II Error khi θ ∈ Θ0c
> nên ta muốn khi θ ∈ Θ0 thì β(θ) = 0 và khi θ ∈ Θ0c thì β(θ) = 1.
>
>
>
> Điều này cũng có nghĩa là, nếu ta có hàm β sao cho:
>
>
>
> β(θ) = 0 ∀ θ ∈ Θ0 và β(θ) = 1 ∀ θ ∈ Θ0c. Thì đó là hàm β lí tưởng.

**🔗 See also:** [Section 10.3.2 — construction of two-sided tests](./103_hypothesis_testing.md#node-sh74ft0)

<br>

<a id="node-qxpdaeg"></a>

##### Example 8.3.2 — power function for binomial testing
<sub>Ví dụ 8.3.2 — hàm lực cho bài toán kiểm định nhị thức</sub>

<p align="center"><kbd><img src="assets/0fmbrn8xdcq4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/i2agc1qbpcq.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, cho X ~ binomial (5, θ). Và xem xét hypothesis test giữa
> H0: θ ≤ 1/2 vs H1: θ > 1/2. Ở đây mình hiểu ta đang có một random sample
> size 1 ~ binomial(5, θ) (để có thể không khó hiểu khi dùng X thay vì 𝐗).
>
>
>
> Thế thì, tác giả cho là ta sẽ xem xét phép test đầu tiên: reject H0 khi và chỉ
> khi mọi "success" đều observed. Tức là sao? 
>
>
>
> Ta biết story của một random variable ~ binomial(n, p) là: tổng của các trial
> success trong n iid Bern(p) trials. Nên, event mọi success chính là X = n.
> Tức là ở đây test procedure là: reject H0 khi X = 5.
>
>
>
> Ôn lại một chút: Bản chất của bài toán hypothesis testing, là ta muốn xây
> dựng một rule, một decision function, giúp đưa ra quyết định reject hoặc 
> accept H0, dựa trên observed value của random sample. Để xây dựng rule,
> dựa trên observed value, dĩ nhiên ta sẽ tính toán một function nào đó của
> 𝐗, để rồi ra quyết định dựa trên đó, thì đó chính là testing statistic.Tuy nhiên
> sau đó ta phải đặt ra rule để chọn H0 hay H1 dựa trên test statistic. Thế thì
> ở đây, rule của phép thử đầu tiên: reject H0 khi X = 5. Thì test statistic chính
> là X (có thể coi như là identity function của X, T(X) = X), và cái rule chính là
> reject H0 khi T(X) = 5.
>
>
>
> Thế thì, dĩ nhiên dễ hiểu rằng, khi đặt ra rule, ta có thể có nhiều cách. Và
> mỗi cách sẽ có thể tốt hay tệ. Do đó để đánh giá, người ta sẽ tính toán xác 
> suất mà test rule mắc một trong hai sai lầm: Type I error và Type II error.
>
>
>
> Type I error là khi θ ∈ Θ0 nhưng test kết luận reject H0. Mà việc test reject
> H0 sẽ xảy ra khi random sample X có giá trị rơi vào rejection region, vì theo
> định nghĩa rejection region là tập R = {x: T(x) khiến H0 bị reject}. Vậy nên
> Type I error xảy ra khi θ ∈ Θ0 và x ∈ R. Nên xác suất Type I error xảy ra chính
> là P(x ∈ R), chú ý, ta sẽ không nói là P(θ ∈ Θ0, x ∈ R) vì đây không phải là 
> Bayesian approach, θ không phải là random variable, nên việc không biết θ 
> khiến không ích gì khi thể hiện như vậy. Thay vào đó, ta sẽ chỉ thể hiện là
> P(Type I error) = P_θ(X ∈ R)
>
>
>
> Type II error xảy ra khi θ ∈ Θ0c và test kết luận accept H0, việc này đồng
> nghĩa x không ∈ R. ⇨ P(Type II error) = P_θ(x not ∈ R) = 1 - P_θ(x ∈ R) 
>
>
>
> Vậy:
>
>
>
> P_θ(X ∈ R) = P(Type I error) khi θ ∈ Θ0
>
>
>
> P_θ(X ∈ R) = 1 - P(Type II error) khi θ ∈ Θ0c
>
>
>
> Từ đó ta định nghĩa ra β function: β(θ) = P_θ(x ∈ R) và muốn nó rất nhỏ khi
> θ ∈ Θ0 và rất lớn (≈ 1) khi θ ∈ Θ0c hay nói cách khác, ta muốn β(θ) ≈ 0 với
> mọi θ ∈ Θ0 và β(θ) ≈ 1 với mọi Θ0c
>
>
>
> Quay lại đây. Beta function là gì? Theo định nghĩa vừa nói, nó = P_θ(x ∈ R)
> và R của test rule này (reject H0 ⇔ X = 5), là {x: x = 5} nên:
>
>
>
> β(θ) = P_θ(X ∈ R) = P_θ(X = 5), áp dụng pmf của binomial: 
>
>
>
> P(X=k) = (n choose k)p^n(1-p)^(1-k), ta có
>
>
>
> β(θ) = (5 choose 5) θ^5(1-θ)^(5-5) = 1*θ^5*1 = θ^5.
>
>
>
> Và với θ ∈ [0,1] thì ta có đồ thị của hàm β(θ), (β1(θ)). 
>
>
>
> Nhận xét thấy khi θ tăng từ 0 đến 0.6, 0.7 thì β rất nhỏ, sau đó tăng lên nhanh
> đến 1. Có nghĩa là khi θ ≤ 1/2 (nhớ để ý Θ0 ở đây chính là [0, 1/2]) thì β(θ) rất 
> nhỏ → xác suất Type I error đều nhỏ, là điều tốt. Nhưng khi θ > 1/2 trong phần
> lớn θ từ 1/2 đến 1 thì β(θ) đều < 1 → Type II error lớn, ko tốt.
>
>
>
> Ta mới so sánh với một test rule khác: (nhắc lại, cùng test statistic, nhưng rule
> có thể có nhiều): reject H0 khi X = 5 hoặc 4 hoặc 3.
>
>
>
> β(θ) = P_θ(X ∈ R) = P_θ(X = 5 U X = 4 U X = 3), theo axiom 2, đây là ∪
> các disjoint event, = tổng xác suất từng event:
>
>
>
> = P_θ(X = 5) + P_θ(X = 4) + P_θ(X = 3)
>
>
>
> = θ^5 + (5 choose 4) θ⁴(1-θ)^(5-4) + (5 choose 3) θ³(1-θ)^(5-3)
>
>
>
> = θ^5 + (5 choose 4) θ⁴(1-θ) + (5 choose 3) θ³(1-θ)²
>
>
>
> Để rồi vẽ đồ thị cái hàm β này ra (β2) ta thấy:
>
>
>
> Đại khái là trong θ ∈ [0, 1/2] thì β(θ) không nhỏ trong phần lớn quãng đường
> so với β1, cho thấy Type I error của nó tệ hơn, nhưng bù lại, nó gần 1 hơn
> so với β1 trong đoạn θ ∈ [1/2, 1], cho thấy type II error tốt hơn (ý là nhỏ hơn)
>
>
>
> Và một kết luận quan trọng của tác giả: **TA PHẢI QUYẾT ĐỊNH CẤU TRÚC
> ERROR NÀO ĐỂ DÙNG**. HIểu đại khái là, tùy vào bài toán thực tế cụ thể,
> thì ta sẽ xem trong đó, ta ưu tiên loại error nào hơn, từ đó chọn test rule nào.
> Ví dụ, nếu trong thực tế, việc reject nhầm H0 gây hậu quả lớn hơn, tức Type
> I error cần được ưu tiên giảm thiểu hơn. Ta có thể dùng rule 1.

<br>

<a id="node-23bm9zy"></a>

###### Example 8.3.3 — derivation of normal LRT statistic
<sub>Ví dụ 8.3.3 — thiết lập thống kê kiểm định LRT chuẩn</sub>

<p align="center"><kbd><img src="assets/2fkquudhknn.png" width="80%"></kbd></p>

> [!NOTE]
> Cho X1,...Xn random sample ~ n(θ, σ²), với σ² đã biết. Xét một LRT testing 
> giữa H0: θ ≤ θ0 và H1: θ > θ0, với rule là: reject H0 khi (X̄ - θ0) / (σ/√n) > c.
> Với c là số dương bất kì.
>
>
>
> Làm rõ ý này:
>
>
>
> Nhớ lại thế nào là LRT (Likelihood Ratio Test), nó là phương pháp tạo test rule
> có dạng reject H0 khi λ(𝐗) ≤ c, với c ∈ [0,1] và 
>
>
>
> λ(𝐗) = sup_Θ0 L(θ|𝐱) / sup_Θ L(θ|𝐗)
>
>
>
> Mẫu số là likelihood function tại mle của θ, thử làm lại:
>
>
>
> Likelihood function: L(θ|𝐱) = f(𝐱|θ) = f(x|(θ,σ²))
>
>
>
> = Πi f(xi|(θ,σ²)) = Πi (1/√2πσ²) exp[-(xi-θ)²/2σ²] 
>
>
>
> Maximize L(θ|𝐱) sẽ equivalent maximize log L(θ|𝐱):
>
>
>
> = log [(1/√2πσ²)^n exp Σi [-(xi-θ)²/2σ²]] 
>
>
>
> = log [(1/√2πσ²)^n] + log exp Σi [-(xi-θ)²/2σ²]
>
>
>
> = n log (1/√2πσ²) + Σi [-(xi-θ)²/2σ²]
>
>
>
> ⇔ maximize Σi [-(xi-θ)²] / 2σ²
>
>
>
> ⇔ maximize - Σi(xi-θ)²
>
>
>
> ⇔ minimize g(θ) = Σi(xi-θ)² = 
>
>
>
> Điều kiện cần bậc 1: g'(θ) = 0 ⇔ d/dθ [Σi(xi-θ)²] = 0 ⇔ Σi d/dθ [(xi-θ)²] = 0
>
>
>
> ⇔ Σi d/d(xi-θ) [(xi-θ)²] . d/dθ (xi-θ) = 0
>
>
>
> ⇔ Σi 2(xi-θ) . (-1) = 0
>
>
>
> ⇔ - 2 Σi (xi-θ) = 0
>
>
>
> ⇔ Σixi - nθ = 0
>
>
>
> ⇔ θ = Σixi / n = x̄
>
>
>
> g''(θ) = d/dθ [-2Σi(xi-θ)] = -2 Σi d/dθ(xi-θ) = -2 Σi (-1) = 2n > 0 
>
>
>
> ⇨ x̄ minimizer của g ⇨ MLE của θ là X̄, 
>
>
>
> và L(x̄|𝐱) = 
>
>
>
> = (1/√2πσ²)^n exp Σi [-(xi-x̄)²/2σ²] 
>
>
>
> = (1/√2πσ²)^n exp (1/2σ²) Σi [-(xi-x̄)²] 
>
>
>
> Cũng giải bài toán đó, nhưng restrict trong θ ∈ Θ0, tức θ ≤ θ0
>
>
>
> Nếu x̄ ≤ θ0 thì tử số chính là L(x̄|𝐱)
>
>
>
> nếu θ0 < x̄ thì tử số chính là L(θ0|𝐱), lí do là vì hàm L(θ|𝐱) chỉ có một
> optimal là θ^mle = x̄, nên nếu θ0 < x̄ thì khi đồng nghĩa trong (-inf, θ0)
> hàm monotone increasing → đạt max tại θ0.
>
>
>
> Khi đó λ(𝐱) = L(θ0|𝐱) / L(x̄|𝐱) 
>
>
>
> = (1/√2πσ²)^n exp (1/2σ²) Σi [-(xi-θ0)²] / 1/√2πσ²)^n exp (1/2σ²) Σi [-(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-(xi-θ0)²] / exp (1/2σ²) Σi [-(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-(xi-θ0)²] - (1/2σ²) Σi [-(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi {[-(xi-θ0)²] - [-(xi-x̄)²]}
>
>
>
> = exp (1/2σ²) Σi [-(xi-θ0)² +(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-(xi-x̄-θ0+x̄)² +(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-[(xi-x̄)+(x̄-θ0)]² +(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-[(xi-x̄)²+2(xi-x̄)(x̄-θ0)+(x̄-θ0)²] +(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-(xi-x̄)²-2(xi-x̄)(x̄-θ0)-(x̄-θ0)²+(xi-x̄)²] 
>
>
>
> = exp (1/2σ²) Σi [-2(xi-x̄)(x̄-θ0)-(x̄-θ0)²]
>
>
>
> = exp (1/2σ²) [-2(x̄-θ0)Σi(xi-x̄)-Σi(x̄-θ0)²] 
>
>
>
> = exp (1/2σ²) [-2(x̄-θ0)(nx̄-nx̄)-n(x̄-θ0)²] 
>
>
>
> = exp (1/2σ²) [-n(x̄-θ0)²]
>
>
>
> = exp [-n(x̄-θ0)²/2σ²] 
>
>
>
> Tóm lại:
>
>
>
> λ(𝐱) = 1 khi x̄ ≤ θ0
>
>
>
> λ(𝐱) = exp [-n(x̄-θ0)²/2σ²] khi khi θ0 < x̄
>
>
>
> Vậy thì, test rule trở thành: 
>
>
>
> Khi x̄ ≤ θ0, luôn accept H0 do λ(x) = 1 > c ∀c ∈ [0,1]
>
>
>
> Khi θ0 < x̄, reject H0 khi exp [-n(x̄-θ0)²/2σ²] ≤ c
>
>
>
> ⇔ [-n(x̄-θ0)²/2σ²] ≤ log c
>
>
>
> ⇔ -(x̄-θ0)²/(2σ²/n) ≤ log c
>
>
>
> ⇔ -(x̄-θ0)²/2(σ/√n)² ≤ log c
>
>
>
> ⇔ (x̄-θ0)²/(σ/√n)² > -2log c
>
>
>
> ⇔ [(x̄-θ0)/(σ/√n)]² > -2log c (a)
>
>
>
> vì đang xét θ0 < x̄ ⇨ (x̄-θ0)/(σ/√n) dương 
>
>
>
> Với c ∈ [0,1] ⇨ log c < 0 → -2log c dương
>
>
>
> nên cho phép (a) 
>
>
>
> ⇔ (x̄-θ0)/(σ/√n) > -√2log(c)
>
>
>
> Đây chính là (x̄-θ0)/(σ/√n) > c'
>
>
>
> Như vậy LRT test của bài toán này chính là reject H0 khi (X̄-θ0)/(σ/√n) > c' như trong
> sách. (chú ý, c trong sách, là c' của mình, nên dĩ nhiên nó là số dương bất kì, không phải 
> là ∈ [0,1])

**🔗 See also:** [Example 8.3.4 — solving for threshold and sample size](#node-twddvnv)

<br>

<a id="node-55xkcix"></a>

###### Example 8.3.3 — deriving the power function using standard normal
<sub>Ví dụ 8.3.3 — rút ra hàm lực dựa trên chuẩn tắc</sub>

<p align="center"><kbd><img src="assets/v8dwh0ik3re.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/acy12een5pw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/62fic4h4zcb.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, power function β(θ) sẽ là gì?
>
>
>
> Theo định nghĩa, β(θ) = P_θ(𝐗 ∈ R), và Rejection region của test rule vừa
> tự derive lại là R = {𝐱: H0 bị reject} = {𝐱: (x̄-θ0)/(σ/√n) > c} (chuyển
> thành c cho giống sách, nhưng hiểu nó là c' trong phần derive của mình)
>
>
>
> ⇨ β(θ) = P_θ(𝐗 ∈ R) = P_θ((X̄-θ0)/(σ/√n) > c)
>
>
>
> (X̄-θ0)/(σ/√n) > c
>
>
>
> ⇔ X̄/(σ/√n) > c + θ0/(σ/√n)
>
>
>
> ⇔ (X̄-θ)/(σ/√n) > c + (θ0-θ)/(σ/√n)
>
>
>
> Đến đây nhớ lại kiến thức về location scale family. Được định nghĩa là,  Cho
> f(x) là pdf bất kì thì họ các pdf (1/σ)f((x-μ)/σ) được gọi là location-scale family
> với standard pdf f(x).
>
>
>
> Lại có theorem location scale (3.5.6) nói rằng: cho f là một pdf thì X ~ (1/σ)
> f((x-μ)/σ)  ⇔ tồn tại Z có pdf f(z) và X = σZ + μ (μ số thực bất kì và σ dương).
>
>
>
> Vậy theo theorem này:
>
>
>
> Nếu X là member có location μ và σ thì (X - μ)/σ là standard member
> (location 0, scale 1)
>
>
>
> Mà X̄ ta đã biết trong các phần trước (xem link) X̄ ~ n(θ, σ/√n)
>
>
>
> Do đó (X̄ - θ)/(σ/√n) (đặt là Z), chính là standard member của family, tức
> location 0, scale 1. Mà với normal, thì location chính là mean và scale param
> chính là standard deviation.
>
>
>
> Do đó Z =  (X̄ - θ)/(σ/√n) ~ n(0,1)
>
>
>
> ====
>
>
>
> Thử chứng minh lại theorem location scale (3.5.6):
>
>
>
> Chứng minh điều kiện cần: Khi X ~ (1/σ) f((x-μ)/σ) thì tồn tại Z có quan hệ
> với X bởi X = σZ + μ, và có pdf f(z)
>
>
>
> Có nghĩa là ta chỉ cần chứng minh Z = (X - μ)/σ là rv ~ f(z).
>
>
>
> Áp dụng transformation theorem:
>
>
>
> Cho Y = g(X) ta có theorem và g là hàm mapping 1-1: y = g(x) ⇔ g⁻¹(y) = x
>
>
>
> fY(y) = fX(x) |dx/dy|
>
>
>
> Áp dụng vào đây: Với x = g(z) = σz + μ ⇨ z = g⁻¹(x) = (x - μ)/σ
>
>
>
> fZ(z) = fX(x) |dx/dz|
>
>
>
> Jacobian: dx/dz: x = σz + μ ⇨ dx/dz = σ
>
>
>
> Trị tuyêt đối det của dx/dz = σ
>
>
>
> fZ(z) = fX(σz + μ) σ
>
>
>
> = [(1/σ) f((x-μ)/σ) |x=σz + μ] σ
>
>
>
> = [(1/σ) f((σz + μ-μ)/σ)] σ
>
>
>
> = f((σz + μ-μ)/σ)
>
>
>
> = f(σz/σ)
>
>
>
> = f(z) Chứng minh xong.
>
>
>
> Chứng minh điều kiện đủ: Z = (X - μ) / σ ~ f(z) thì X ~ fX(x) = (1/σ) f((x-μ)/σ)
>
>
>
> Lại áp dụng transformation:
>
>
>
> fX(x) = fZ(z) |dz/dx|
>
>
>
> = f(z) |1/σ|
>
>
>
> = f((x - μ)/σ) / σ
>
>
>
> Chứng minh xong.
>
>
>
> ====
>
>
>
> Vậy β(θ) = P_θ(Z > c + (θ0-θ)/(σ/√n))
>
>
>
> = 1 - P_θ(Z ≤ c + (θ0-θ)/(σ/√n))
>
>
>
> Và P_θ(Z ≤ a), chính là cdf của A, tại a, FZ(a) và với Z là standard normal, 
>
>
>
> ta có kí hiệu riêng cho cdf là Φ
>
>
>
> = 1 - Φ(c + (θ0-θ)/(σ/√n))
>
>
>
> Với θ chạy từ -inf tới inf thì c + (θ0-θ)/(σ/√n) sẽ chạy từ +inf → -inf
>
>
>
> ⇨ Φ(c + (θ0-θ)/(σ/√n)) chạy từ 1 → 0
>
>
>
> ⇨ - Φ(c + (θ0-θ)/(σ/√n)) chạy từ -1 → 0
>
>
>
> ⇨ 1 - Φ(c + (θ0-θ)/(σ/√n)) chạy từ 0 → 1
>
>
>
> Vậy β(θ) là hàm increasing

**🔗 See also:** [Theorem 3.5.6 — statement and proof via variable transformation](./35_location_and_scale_families.md#node-cs2rm3i) · [Theorem 5.2.7 — statement: MGF formula for sample mean](./52_of_random_variables_from_a_random_sample.md#node-c034x4w) · [Definition 3.5.5 — definition and combined geometric effect](./35_location_and_scale_families.md#node-zmiosz0) · [Example 8.3.10 — proving the one-sided normal LRT is unbiased](#node-gca38ub)

<br>

<a id="node-xi0y2b7"></a>

###### Example 8.3.4 — motivation for choosing sample size via power
<sub>Ví dụ 8.3.4 — động lực chọn cỡ mẫu qua hàm lực</sub>

<p align="center"><kbd><img src="assets/6kqd3g45j19.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo đại ý là thường thường, power function của một phép test sẽ phụ
> thuộc vào sample size n. Và khi n có thể được phép chọn, thì power function
> có thể giúp ta trả lời câu hỏi là nên chọn size của sample thế nào.

<br>

<a id="node-twddvnv"></a>

###### Example 8.3.4 — solving for threshold and sample size
<sub>Ví dụ 8.3.4 — giải tìm ngưỡng c và cỡ mẫu n</sub>

<p align="center"><kbd><img src="assets/u5sbim4uoe9.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp nối ví dụ trước đại khái là ta muốn làm sao đó để xác suất Type I Error chỉ
> lớn nhất là bằng 0.1 thôi (tức là P_θ(Type I error) ≤ 0.1) và xác suất Type II Error
> chỉ lớn nhất là .2 nếu θ > θ0 + σ. Và ví dụ này sẽ cho thấy cách để chọn c
> (ngưỡng) và n (sample size) để đạt mục tiêu này. Dùng test rule reject H0: θ ≤ θ0
> nếu (X̄ - θ0) / (σ/√n) > c.
>
>
>
> Trong note trước ta đã có power function:
>
>
>
> β(θ) = P_θ(Z > c + (θ0-θ)/(σ/√n))
>
>
>
> Dừng lại chút để ôn lại:
>
>
>
> Phần này bối cảnh là ta đang học cách để đánh giá các phép kiểm tra giả thuyết.
> Nói một cách ngắn gọn, một phép kiểm tra giả thuyết đơn giản bao gồm một test
> statistic, và một rule, để ra quyết định chọn giả thuyết nào. Vậy thì đã là ra quyết
> định, thì cách ra quyết định có thể sai, và ta sẽ muốn giảm thiểu sai lầm.Và ta
> làm vậy bằng cách tiếp cận theo hướng xác suất, tức là ta muốn giảm thiểu xác
> suất của việc mắc sai lầm (error).
>
>
>
> Thế thì việc ra quyết định chỉ có một trong hai. Nên sẽ có 2 loại sai lầm:  Khi
> reject H0 trong khi đáng lẽ phải accept (θ ∈ Θ0), gọi là Type I Error và accept H0
> trong khi phải reject (θ ∈ Θ0c), gọi là Type II Error.
>
>
>
> Thế thì, khi mà đã hình thành cái rule, thì tự nhiên ta sẽ có một thứ gọi là
> rejection region. Ý là, vì cái rule bản chất chỉ là một hàm số, nhận vào giá trị khả
> dĩ của random sample, và trả ra quyết định reject H0 hay accept H0. Nên hình
> dung ta lấy trong mọi possible value của random sample 𝐗 (range 𝐗) và
> ném vào function này để lựa ra những cái khiến kết quả là reject H0. Thì cái tập
> đó, gọi là rejection region R = {𝐱 ∈ range 𝐗: T(𝐱) khiến kết quả test là
> reject H0}
>
>
>
> Vậy thì, một event Type I Error xuất hiện khi giả sử H0 nên được accept, mà
> quan sát 𝐗 = 𝐱, mà T(𝐱) khiến H0 bị reject, hay cũng là 𝐱 ∈ R
>
>
>
> Viết lại:
>
>
>
> Khi H0 nên được accept, tức θ ∈ Θ0: Event Type I Error xảy ra nếu 𝐱 ∈R.
>
>
>
> Chú ý, nếu θ ∈ Θ0c. thì không có chuyện Type I Error xảy ra.
>
>
>
> Tương tự, event Type II Error xuất hiện khi H0 nên được reject (θ ∈ Θ0c) nhưng
> T(𝐱) lại khiến H0 được accept, tức 𝐱 không thuộc R.
>
>
>
> Viết lại:
>
>
>
> Khi θ ∈ Θ0c, Event Type II Error xảy ra khi x không thuộc R, điều này tương
> đương x thuộc Rc (complement của R).
>
>
>
> Như vậy việc tính xác suất của các sự kiện các error như sau:
>
>
>
> Khi θ ∈ Θ0, thì mới nói đến xác suất của Type I Error, và nó bằng:
>
>
>
> P(Type I Error) = P_θ(𝐗 ∈ R)
>
>
>
> ⇔ P_θ(𝐗 ∈ R) = P(Type I Error)
>
>
>
> Khi θ ∈ Θ0c, thì mới nói đến xác suất của Type II Error, và nó bằng:
>
>
>
> P(Type II Error) = P_θ(𝐗 ∈ Rc) = 1 - P_θ(𝐗 ∈ R)
>
>
>
> ⇔ P_θ(𝐗 ∈ R) = 1 - P(Type II Error)
>
>
>
> Như vậy: P_θ(X ∈ R) là xác xuất Type I Error khi θ ∈ Θ0, và là 1 - xác suất Type
> II Error khi θ ∈ Θ0c.
>
>
>
> ====
>
>
>
> Rồi, quay lại bài toán này: ta muốn xác suất Type I Error ≤ 0.1 và xác suất Type II
> Error ≤ 0.2 khi θ > θ0 + c. Là sao?
>
>
>
> Giả sử θ ∈ Θ0 ⇔ θ ≤ θ0, thì xác suất Type I error sẽ bằng P(x ∈ R)
>
>
>
> khi đó để xác suất Type I error ≤ 0.1
>
>
>
> ⇔ P_θ(x ∈ R) = β(θ) ≤ 0.1
>
>
>
> ⇔ P_θ(Z > c + (θ0-θ)/(σ/√n)) ≤ 0.1
>
>
>
> ⇔ 1 - P_θ(Z ≤ c + (θ0-θ)/(σ/√n)) ≤ 0.1
>
>
>
> ⇔ P_θ(Z ≤ c + (θ0-θ)/(σ/√n)) ≥ 0.9
>
>
>
> ⇔ Φ(c + (θ0-θ)/(σ/√n)) ≥ 0.9
>
>
>
> ⇔ ∫-inf:a f(z)dz ≥ 0.9, a = c + (θ0-θ)/(σ/√n)
>
>
>
> ⇔ ∫-inf:a (1/√2π) exp(-z²/2) ≥ 0.9
>
>
>
> ====
>
>
>
> Nhìn nhận lại, cái ta đang muốn làm là tìm c và n sao cho với mọi θ ≤ θ0 (∈ Θ0)
> thì P_θ(x ∈ R) = β(θ) đều ≤ 0.1.
>
>
>
> Và để giải cái inequality này thì sẽ khó.
>
>
>
> Tuy nhiên, có một chi tiết ở note trước nói rằng, β là strictly increasing function.
>
>
>
> Có nghĩa là khi θ chạy từ -inf → inf thì β(θ) chạy từ 0 → 1
>
>
>
> Nên khi xét θ từ -inf → θ0 thì dĩ nhiên β(θ) đạt max tại β(θ0).
>
>
>
> Vậy nên để tìm c và n sao cho β(θ) ≤ 0.1 ∀ θ ∈ (-inf, θ0] 
>
>
>
> ⇔ tìm c, n sao cho β(θ0) = 0.1.
>
>
>
> Hoàn toàn tương tự. Ta muốn xác suất Type II Error ≤ .2 khi θ ≥ θ0 + σ.
>
>
>
> Mà khi θ ∈ Θ0c, ⇔ θ ≥ θ0 thì β(θ) = 1 - Xác suất Type 2 Error
>
>
>
> ⇨ P(Type II Error) ≤ .2 ⇔ 1 - β(θ) ≤ .2
>
>
>
> ⇔ β(θ) ≥ .8
>
>
>
> Có nghĩa là ta muốn tìm n, c sao cho với mọi θ0 + σ ≤ θ thì .8 ≤ β(θ)
>
>
>
> Mà β increasing, nên khi θ0 + σ ≤ θ thì β(θ0 + σ) ≤ β(θ)
>
>
>
> Do đó, bài tóan tương đương tìm n, c sao cho β(θ0 + σ) = 0.8 là vậy. 
>
>
>
> Tóm lại: bài toán trở thành:
>
>
>
> Tìm c, n sao cho: β(θ0) = 0.1 và β(θ0 + σ) = 0.8. Tức là giải hệ phương trình.
>
>
>
> Dĩ nhiên n là số nguyên dương. c là số dương bất kì (nhớ, trong note trước,
> mình đã tự làm, thì đây chính là c', là số dương bất kì, ko, phải là c ∈ [0,1]
>
>
>
> Và khúc cuối đại khái là cách giải theo kiểu chọn và kiểm tra.
>
>
>
> Đầu tiên tìm c, n thỏa β(θ0) = 0.1 
>
>
>
> ⇔ P_θ(Z > c + (θ0-θ)/(σ/√n))|θ=θ0 = 0.1
>
>
>
> ⇔ P_θ(Z > c + (θ0-θ0)/(σ/√n)) = 0.1
>
>
>
> ⇔ 1 - P_θ(Z ≤ c) = 0.1
>
>
>
> ⇔ P_θ(Z ≤ c) = 0.9 
>
>
>
> ⇔ Φ(c) = 0.9 
>
>
>
> Vế trái là cdf của standard norm, đại khái là có một cái bảng tra (Z-table), để tìm c khiến
> diện tích phần bên trái = 0.9. Giá trị đó là 1.28. Dĩ nhiên cái này không phụ thuộc n,
> vì đây là cdf của standard normal Z tại c, không dính gì đến n. 
>
>
>
> Sau đó với c = 1.28, ta sẽ tìm n để thỏa phương trình sau:
>
>
>
> β(θ0 + σ) = 0.8
>
>
>
> ⇔ P_θ(Z > c + (θ0-θ)/(σ/√n))|θ=θ0+σ = 0.8
>
>
>
> ⇔ P_θ(Z > c + (θ0-θ0-σ)/(σ/√n)) = 0.8
>
>
>
> ⇔ P_θ(Z > c - 1/(1/√n)) = 0.8
>
>
>
> ⇔ P_θ(Z > c - √n) = 0.8
>
>
>
> ⇔ 1 - P_θ(Z ≤ c - √n) = 0.8
>
>
>
> ⇔ 1 - Φ(c - √n) = 0.8
>
>
>
> ⇔ Φ(c - √n) = 0.2
>
>
>
> Lại tra bảng, ta sẽ có c - √n ≈ -0.84 ⇔ √n = 1.28 + 0.84 = 2.12 ⇨ n = (2.12)² =4.494.
>
>
>
> Dĩ nhiên n phải là số nguyên, nên ta cho n = 5 ( khi đó β(θ0 + σ) > 0.8 một chút.
>
>
>
> Vậy c = 1.28, n = 5 cho ra một test rule đạt yêu cầu về xác suất của error như mong
> muốn.

**🔗 See also:** [Example 8.3.3 — derivation of normal LRT statistic](#node-23bm9zy)

<br>

<a id="node-rbze5n3"></a>

###### Example 8.3.4 — reading the standard normal Z-table
<sub>Ví dụ 8.3.4 — tra bảng giá trị phân phối chuẩn tắc Z</sub>

<p align="center"><kbd><img src="assets/qotv4r48bkd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4grcmoyoh7p.png" width="80%"></kbd></p>

> [!NOTE]
> Cách tra Z-table đại ý là tìm giá trị Φ(z) mong muốn. và cột dọc chính là phần
> nguyên và thập phân thứ nhất, hàng ngang là thập phân thứ hai. Cũng dễ
> hiểu

<br>

<a id="node-zxo9ogt"></a>

###### Definition 8.3.5 — definition of size α and level α tests
<sub>Định nghĩa 8.3.5 — định nghĩa kiểm định kích thước α và mức α</sub>

<p align="center"><kbd><img src="assets/zt6d7vg3jwg.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, như ví dụ vừa rồi ta đã thấy, nếu được chọn random sample
> size và c thì ta có thể có được mức error mong muốn. Nhưng, nếu như
> sample size cố định, thì thường sẽ không thể có cả hai loại error đều
> nhỏ (xác suất).
>
>
>
> Do đó, để tìm phép kiểm tra tốt, lúc này thường ta sẽ giới hạn các ứng
> cử viên sao cho chúng đều đạt một mức độ nào đó của Type I error,
> sau đó, ta sẽ tìm cái có error loại kia (Type II error) nhỏ nhất.
>
>
>
> Thế thì từ đó, ta có định nghĩa của size α test và level α test:
>
>
>
> Size α test theo định nghĩa, là một phép kiểm tra (hypothesis test) dựa
> trên power function β(θ) với β(θ) thỏa: sup_θ ∈ Θ0 β(θ) = α.
>
>
>
> Còn Level α test là phép kiểm tra dựa trên power function β với sup_θ
> ∈ Θ0 β(θ) ≤ α.
>
>
>
> Làm rõ vài ý: Còn nhớ power function, là function of θ, defined bởi β(θ)
> = P_θ(𝐗 ∈ R), để nếu θ ∈ Θ0 thì nó là xác suất Type 1 Error và khi θ
> ∈ Θ0c thì nó là 1 - Xác suất Type II Error.
>
>
>
> Tác giả nói thêm có nhiều sách không phân biệt hai loại này.Nhưng ở
> đây ta phân biệt để dễ hơn cho các bài toán phức tạp hoặc những
> trường hợp ta ko thể xây dựng size α test.
>
>
>
> Vậy thì mình hiểu ở đây rằng khi với một α có giá trị từ 0 đến 1, thì nếu
> phép kiểm tra có giá trị lớn nhất của β function khi search mọi θ trong
> Θ0 bằng α, thì được gọi là Size α test. Còn nếu giá trị này chỉ ≤ α thì nó
> gọi là Level α test.
>
>
>
> Vậy ví dụ α = 0.7. Thì một phép kiểm tra có sup_θ ∈ Θ0 P_θ(𝐗 ∈ R) = 0.7 
> thì nó gọi là Size 0.7 test. Còn nếu phép kiểm tra có sup_θ
> ∈ Θ0 P_θ(X ∈ R) ≤ 0.7 thì nó gọi Level 0.7 test
>
>
>
> Vậy thì nếu θ ∈ Θ0 thì với Size 0.7 test, thì xác suất type I error lớn nhất
> chỉ là 0.7. Còn Level 0.7 test sẽ có xác suất type I error lớn nhất cũng chỉ từ
> 0.7 trở xuống.
>
>
>
> Và giả sử ta có một đám các phương pháp test đều là Size 0.7 test thì ta có
> thể yên tâm là nếu θ ∈ Θ0, thì xác suất Type I error của chúng đều nhiều nhất
> chỉ là 0.7
>
>
>
> Nhớ lại, ta đang trong bối cảnh là muốn tìm / đánh giá các phương pháp
> test. Bằng cách vòng một là lọc ra những thằng nào có xác suất type I error
> đạt một mức độ nào đó của Type I error rồi trong đám đó, vòng 2 mới xem
> type II error thằng nào thấp nhất. 
>
>
>
> Vậy thì việc lọc ra những thằng có xác suất type I error cao nhất cũng chỉ
> đạt α = 0.7 chính là vòng 1. Vòng 2 ta sẽ xem trong đám này.cái nào có 
> xác suất type II error thấp nhất.
>
>
>
> Chú ý xác suất Type I hay Type II error đều là hàm theo θ, chứ ta ko biết.
> Nên nói cái nào có xác suất type II error thấp nhất, mình dự đoán chính là
> xem thử cái nào có upper bound thấp nhất. (Giống như cách vòng 1: Đám
> pass vòng 1 là đám có upper bound đều ≤ α). Hoặc, thậm chí ta sẽ tìm
> phép test có β(θ) nhỏ nhất trong đám β(θ) với mọi θ.
>
>
>
> Khi đó, ta sẽ làm đúng như ý tưởng: Lọc ra một đám có Type I error đạt tiêu
> chuẩn (lọc bằng upper bound) và trong đám đó tìm ra thằng tốt nhất

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác bản chất của size α test và level α test cùng lý do cần kiểm soát sai lầm loại I trước. Chỉ có một điểm nhầm lẫn nhỏ ở phần dự đoán cuối bài về việc tối thiểu hóa sai lầm loại II thông qua hàm lực kiểm định.
>
> **🟡 Minor issues**
>
> **1.** *"Hoặc, thậm chí ta sẽ tìm phép test có β(θ) nhỏ nhất trong đám β(θ) với mọi θ."*
>
> Trên miền đối thiết θ ∈ Θ₀ᶜ, hàm lực kiểm định β(θ) = 1 - P(Type II Error). Do đó, để xác suất sai lầm loại II nhỏ nhất, ta cần tìm phép kiểm định có β(θ) LỚN NHẤT (cực đại hóa power / lực kiểm định) trên miền đối thiết, chứ không phải tìm β(θ) nhỏ nhất.
>
>
> **✓ Strengths**
> - Phân biệt chính xác giữa size α test (sup bằng α) và level α test (sup nhỏ hơn hoặc bằng α).
> - Hiểu rõ mối quan hệ tập hợp: tập các level α test bao hàm tập các size α test.
> - Nắm đúng bản chất trực giác vì sao thực tế đôi khi phải chấp nhận level α test thay vì size α test (do mô hình phức tạp hoặc khó khăn tính toán).
> - Hiểu đúng chiến lược 2 vòng kiểm soát: vòng 1 chặn trên xác suất sai lầm loại I, vòng 2 tối ưu sai lầm loại II.
>
> **💡 Deeper notes**
> - Trong thực hành kiểm định, người ta thường chọn α rất nhỏ (như 0.05, 0.01) thay vì 0.7 để bảo vệ giả thuyết null H₀ một cách khắt khe.
> - Khái niệm tìm phép kiểm định làm cực đại hóa β(θ) với mọi θ ∈ Θ₀ᶜ trong lớp các kiểm định level α chính là định nghĩa của phép kiểm định mạnh nhất đều (Uniformly Most Powerful - UMP test) sẽ học ở các phần tiếp theo.

<br>

<a id="node-njf27mc"></a>

###### Definition 8.3.5 — rationale for prioritizing Type I error control
<sub>Định nghĩa 8.3.5 — cơ sở ưu tiên kiểm soát sai lầm loại I</sub>

<p align="center"><kbd><img src="assets/4orftegunjs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1thytqzm0ew.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này rất quan trọng: Đại ý là như vừa rồi ta đã hiểu định nghĩa của Type
> α  test và Level α test. Thì bằng cách chỉ định α nhỏ, điển hình là 0.1, hoặc 0.
> 01 để đại ý là vòng loại đầu tiên chỉ xét các phép test mà nếu như θ thật sự ∈
> Θ0, tức phải accept H0, thì xác suất mắc Type I error - (accept H1 thay vì
> H0) lớn nhất cũng chỉ bằng 0.01.
>
>
>
> Nói dễ hiểu hơn là: Bằng cách đạt α rất nhỏ, ta chỉ chọn những thằng test mà
> xác xuất mắc lỗi loại I của nó cao nhất cũng rất nhỏ.
>
>
>
> Thế thì dễ hiểu là việc chọn α rất nhỏ này, chỉ giúp ta lọc các phép test ứng
> cử bởi xác suất mắc lỗi loại I, chứ ko đánh giá gì đến xác suất mắc lỗi loại II.
> Thành ra, giáo sư mới nói, nếu làm theo cách tiếp cận này, thì ta phải thiết kế
> vấn đề sao cho cái lỗi loại I là dạng lỗi nghiêm trọng nhất cần phải tránh.
>
>
>
> Mình lấy ví dụ: Giả sử mình viết ra một quy trình kiểm tra để giúp khi mua
> tiền  cổ, thì ko bị mua phải tiền giả. Vậy thì, cái lỗi nguy hiểm nhất ta muốn
> tránh là bỏ một tỷ để mua một đồng tiền giả, nó nghiêm trọng hơn việc gặp
> đồng thật mà lại bỏ qua. Do đó ta muốn cái phương pháp kiểm tra của mình
> của mình, trong trường hợp đồng tiền là giả, thì nó xác suất mắc lỗi "giả mà
> bảo là thật" rất thấp, chỉ 0.01.Điều này cũng đồng nghĩa, giả sử đồng tiền là
> giả, thì xác suất phép test cho ra kết luận đừng mua sẽ là 99.99%.
>
>
>
> Tương tự, trong sách giáo sư lấy ví dụ experimenter có thể là đang muốn
> kiểm tra xem nghiên cứu của mình có đúng không. Ví dụ, loại thuốc mới thật
> sự tốt hơn thuốc cũ. Thì khi đó, họ nên thiết kế vấn đề test theo kiểu H0 là "
> thuốc mới không tốt hơn thuốc cũ", H1 à "thuốc mới tốt hơn thuốc cũ". Để khi
> đó, nếu H0 đúng thì xác suất mà phép kiểm tra mắc sai lầm rất nhỏ. Dĩ nhiên
> điều này đồng nghĩa, khi H0 đúng, thuốc là đồ bỏ, thì xác suất phép kiểm tra
> kết luận chọn H0 sẽ là 99.99 %.
>
>
>
> Mình hiểu là hoàn toàn ko nói đến case θ ∈ Θ0c, thì xác suất phép test chọn
> H1 thế nào.Hay trong ví dụ đi mua tiền cổ thì, chỉ đang là cái này giúp bảo vệ
> khỏi tình huống, đáng lẽ nên từ chối mua, vì tiền đó là giả, thì lại xách tiền đi
> mua. Chứ chưa hề nói đến việc, giả sử là tiền thật thì phép thử có phán là
> thật hay không.
>
>
>
> ====
>
>
>
> Và ý cuối, dễ hiểu thôi, là cái này nó giúp ta ít nhiều trong việc chọn test.
> Nhắc lại một chút: Định nghĩa của một hypothesis test, là một cái rule, mà
> trong đó ta sẽ tính toán giá trị của một test statistic (function của random
> sample) để rồi dựa vào một cái rule để quyết định H0 hay H1. Ví dụ như  với
> phương pháo likelihood ratio test, ta tính λ(𝐱), và quyết định reject H0 nếu
> λ(𝐱) ≤ c, và accept H0 nếu λ(𝐱) > c. Thế thì với c là số từ 0, tới 1. Thì ta
> CÓ VÔ SỐ PHÉP TEST. Vì mỗi một giá trị c, sẽ cho ta một cái rule có thể
> dùng để accept hay reject H0. Có nghĩa là, likelihood ratio testing method,
> chỉ đang giúp ta thu hẹp hơn chút xíu không gian các phép thử có thể dùng
> trên đời (để chỉ còn là các phép thử dùng likelihood ratio), nhưng nó vẫn là
> vô số cái.
>
>
>
> Thì nay, với α, ta có thể thu hẹp đáng kể các phép thử (tức là bằng cách
> chọn α ví dụ = 0.1, thì c sẽ phải nhỏ hơn mức sao đó)

<br>

<a id="node-8t9g9rt"></a>

###### Example 8.3.6 — constructing a size α LRT
<sub>Ví dụ 8.3.6 — xây dựng LRT có kích thước α</sub>

<p align="center"><kbd><img src="assets/2encuqk25kh.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn tập chút: Theo định nghĩa, size α test là một test mà trong trường hợp θ ∈ Θ0,
> (H0 nên được accept) thì xác suất mắc Type I error (reject H0 trong khi phải accept)
> cao nhất cũng chỉ bằng đúng α
>
>
>
> Cao nhất là sao? Là vì ta biết xác suất mắc Type I error, chính là bằng P_θ(𝐱 ∈ R)
> trong trường hợp θ ∈ Θ0, và đây là hàm theo θ, để rồi nói cao nhất chính là khi ta
> tìm trong mọi θ ∈ Θ0 để maximize hàm này, kết qủa được α là gía trị cao nhất của
> P_θ(x ∈ R): sup_θ ∈ Θ0 P_θ(𝐱 ∈ R) = α
>
>
>
> Vậy bối cảnh ở đây là gì? Là ta muốn tìm cách evaluate test. Mà trong điều kiện có
> thể chọn threshold c cũng như sample size, ta có thể thiết kế ra test có xác suất
> type I, II mong muốn. Nhưng nếu sample size fix, thì cách tiếp cận thường thấy là
> chọn test sao cho thỏa một điều kiện nào đó của Type I error. Sau đó sẽ tìm test có
> Type II error thấp nhất. Vậy thì size α test và level α test là hai khái niệm phục vụ
> điều này.
>
>
>
> Thế thì dễ hiểu, size α LRT, sẽ là một LRT (likelihood ratio test) có xác suất mắc
> Type I error cao nhất chỉ bằng α (dĩ nhiên là trong trường hợp θ ∈ Θ0)
>
>
>
> Nhớ lại LRT, nó work như sau: Reject H0 nếu λ(𝐱) ≤ c, với λ(𝐱)
>
>
>
> = sup_θ∈Θ0 L(θ|𝐱) / sup_θ∈Θ L(θ|𝐱)
>
>
>
> = L(θ^0|𝐱) / L(θ^|𝐱)
>
>
>
> Và do đó rejection region: R = {𝐱: λ(𝐱) ≤ c}
>
>
>
> Như vậy khi θ ∈ Θ0, P(Type I error) = P_θ(𝐱 ∈ R) = P_θ(λ(𝐗) ≤ c)
>
>
>
> Do đó theo định nghĩa của size α test, thì size α LRT sẽ là LRT có P_θ(λ(𝐗) ≤ c) =
> α như sách viết là vậy.
>
>
>
> Tác gỉa nói thêm, giá trị c quyết định thế nào thì tùy vào từng bài toán cụ thể.
>
>
>
> Ví dụ như trong ví dụ 8.2.2, Θ0 chỉ là singleton {θ0} và ta đã thấy rejection region là:
> R = {𝐱: |x̄-θ0| ≥ √[-2log(c)/n]}
>
>
>
> Để rồi P_θ(𝐗 ∈ R) = P_θ(|X̄-θ0| ≥ √[-2log(c)/n])
>
>
>
> = P_θ(|X̄-θ0| ≥ √[-2log(c)/n])
>
>
>
> = P_θ(X̄-θ0 ≥ √[-2log(c)/n] U X̄-θ0 ≤ -√[-2log(c)/n])
>
>
>
> = P_θ(X̄-θ0 ≥ √[-2log(c)/n]) + P(X̄-θ0 ≤ -√[-2log(c)/n])
>
>
>
> Nhớ rằng trong ví dụ này, σ = 1
>
>
>
> = P_θ((X̄-θ0)/(σ/√n) ≥ √[-2log(c)]) + P((X̄-θ0)/(σ/√n) ≤ -√[-2log(c)])
>
>
>
> = P_θ((X̄-θ0)/(σ/√n) ≥ √[-2log(c)]) + P((X̄-θ0)/(σ/√n) ≤ -√[-2log(c)])
>
>
>
> Với Z = √n (X̄ - θ0) ~ n(0,1) = (X̄ - θ)/(σ/√n) ~ n(0,1)
>
>
>
> ..= P_θ(Z ≥ √[-2log(c)]) + P(Z ≤ -√[-2log(c)])
>
>
>
> Do tính đối xứng của normal(0,1)
>
>
>
> = 2P_θ(Z ≥ √[-2log(c)])
>
>
>
> ⇨ P_θ(𝐗 ∈ R) = α
>
>
>
> ⇔ 2P_θ(Z ≥ √[-2log(c)]) = α
>
>
>
> ⇔ P_θ(Z ≥ √[-2log(c)]) = α/2
>
>
>
> và trong phần sau ta sẽ thấy nói về z_α/2, là kí hiệu để chỉ giá trị của Z khiến P(Z ≥
> z_α/2) = α/2
>
>
>
> Nên điểm z_α/2 lúc này chính là √[-2log(c)]
>
>
>
> để từ đó có thể hiểu vì sao trong sách nói test rule viết thành:
>
>
>
> Reject H0 nếu |X̄-θ0| ≥ √[-2log(c)/n]
>
>
>
> ⇔ Reject H0 nếu |X̄-θ0| ≥ √[-2log(c)]/√n
>
>
>
> ⇔ Reject H0 nếu |X̄-θ0| ≥ (z_α/2)/√n
>
>
>
> Thế thì, bằng cách chọn c sao cho √[-2log(c) là z_α/2
>
>
>
> ⇔ -2log(c) = (z_α/2)²
>
>
>
> ⇔ log(c) = -(z_α/2)²/2
>
>
>
> ⇔ c = exp[-(z_α/2)²/2], thì ta sẽ có một size α LRT
>
>
>
> Có ý này: Tác giả nói ko quan trọng ý là, ko cần phải tìm ra c cụ thể, mà chỉ cần
> define cái rule theo Z: Reject H0 nếu |X̄-θ0| ≥ (z_α/2)/√n (z_α/2 là thứ có thể tra
> bảng được, thì ta sẽ có một size α LRT)

**🔗 See also:** [Example 8.2.2 — setup](./82_method_of_finding_tests.md#node-kbapjux) · [Section 10.3.2 — role of asymptotic normality of MLE](./103_hypothesis_testing.md#node-l86tt7u)

<br>

<a id="node-csqvj7r"></a>

###### Example 8.3.6 — simplification when null space is a singleton
<sub>Ví dụ 8.3.6 — sự đơn giản khi không gian giả thuyết không có một điểm</sub>

<p align="center"><kbd><img src="assets/pcrp06lo81.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là trong ví dụ vừa rồi (8.2.2) thì Θ0 chỉ là một single point set, {θ0} nên
> cơ bản là khi xét tình huống θ ∈ Θ0 để có thể "nói về" Type I error, thì chỉ đơn
> giản là ta có θ = θ0. Từ đó, việc xây dựng size α test chỉ là tìm c sao cho sup_θ
> ∈ Θ0 P_θ(x ∈ R) = α
>
>
>
> ⇔ sup_θ∈Θ0 P_θ(λ(𝐗) ≤ c) = α
>
>
>
> ⇔ sup_θ∈Θ0 P_θ(L(θ^0|𝐗) / L(θ^|𝐗) ≤ c) = α
>
>
>
> (Nhớ, θ^0 là restricted on Θ0 MLE, và θ^ là unrestricted MLE)
>
>
>
> hay viết rõ ra:
>
>
>
> sup_θ∈Θ0 P_θ(sup_θ ∈ Θ0 L(θ|𝐗) / sup_θ∈Θ L(θ|𝐗) ≤ c) = α
>
>
>
> Dùng sự thật Θ0 = {θ0} thì lúc này, sup_θ∈Θ0 L(θ|𝐗) chỉ là L(θ0|𝐗)
>
>
>
> sup_θ∈Θ0 P_θ(sup_θ ∈ Θ0 L(θ|X) / sup_θ∈Θ L(θ|X) ≤ c)
>
>
>
> Và lúc này P cũng ko còn phụ thuộc θ:
>
>
>
> = sup_θ∈{θ0} P_θ(L(θ0|𝐗) / L(θ^|𝐗) ≤ c)
>
>
>
> = P_θ0(L(θ0|𝐗) / L(θ^|𝐗) ≤ c)
>
>
>
> Do đó sup_θ∈Θ0 P_θ(λ(𝐗) ≤ c) = α ⇔ P_θ0(L(θ0|𝐗) / L(θ^|𝐗) ≤ c)
>
>
>
> và ta giải ra như note vừa rồi.
>
>
>
> Ý CHÍNH MUỐN NHẤN MẠNH Ở ĐÂY LÀ: VÌ Θ0 CHỈ CÓ θ0, NÊN CÁI
> sup_θ∈Θ0 P_θ(..) TRỞ NÊN ĐƠN GIẢN, KHÔNG CÒN PHỤ THUỘC θ. GIÚP
> BÀI TOÁN TRÊN TRỞ NÊN DỄ.
>
>
>
> NHƯNG VỚI VÍ DỤ 8.2.3, Θ0 LÀ {θ ≤ θ0} khi đó vấn đề trở nên phức tạp hơn.
>
>
>
> Lúc này để tìm size α test, ta phải tìm: c sao cho:
>
>
>
> sup_θ≤θ0 P_θ(𝐗 ∈ R) = α . Và trong ví dụ này, rejection R là:
>
>
>
> reject region: {x: θ0 - log(c)/n ≤ x(1)}
>
>
>
> ⇨ sup_θ≤θ0 P_θ(𝐗 ∈ R) = α
>
>
>
> ⇔ sup_θ≤θ0 P_θ(θ0 - log(c)/n ≤ X(1)) = α
>
>
>
> ⇔ sup_θ≤θ0 P_θ(θ0 - log(c)/n ≤ X(1)) = α
>
>
>
> ⇔ sup_θ≤θ0 P_θ(X(1) ≥ θ0 - log(c)/n) = α
>
>
>
> Tới đây lập luận như sau: Trong ví dụ 8.2.3, X1,..Xn là random sample từ  một
> exponential location family f(x) = e^(-(x-θ))
>
>
>
> ⇨ nên X(1) (order statistic) cũng vậy.
>
>
>
> ⇨ θ là location parameter của X(1)
>
>
>
> Nên khi thay đổi θ trong (-inf, θ1) thì distribution của X(1) chỉ tịnh tiến để thay đổi
> location chứ hình dạng ko đổi.
>
>
>
> Rồi, P_θ(X(1) ≥ θ0 - log(c)/n), chính là diện tích của phần đồ thị pdf ở bên phải
> mức θ0 - log(c)/n). Cái này dễ hiểu.
>
>
>
> Nênn khi kéo đồ thị qua lại như trên vừa nói, thì diện tích này cũng sẽ thay đổi.
>
>
>
> Do đó bài toán đang là:
>
>
>
> Tìm c sao cho khi kéo đồ thị qua lại thì diện tích lớn nhất có thể đạt được cũng
> chỉ nhỏ hơn α.
>
>
>
> Vậy diện tích lớn nhất có thể có là bao nhiêu? khi nào?
>
>
>
> Vậy phải xem lại hình dạng của pdf. Nhưng thật ra cũng không cần, vì đã là pdf,
> thì tổng diện tích bằng 1, nên quy luật bất biến là càng kéo cái hình về bên trái
> một mức nào đó thì cái phần bên phải sẽ càng nhỏ lại. Điều này đúng với mọi
> pdf.
>
>
>
> Do đó, dù là distribution nào, thì cái diện tích phần bên phải sẽ lớn nhất khi ta
> KÉO ĐỒ THỊ HẾT CỠ VỀ BÊN PHẢI. CÓ NGHĨA LÀ, CHO θ ĐỤNG θ0.
>
>
>
> Khi đó ta sẽ có sup_θ≤θ0 P_θ(X(1) ≥ θ0 - log(c)/n) = P_θ0(X(1) ≥ θ0 - log(c)/n)
>
>
>
> Và đây cũng chính là chỗ tác giả nói P_θ(X(1) ≥ c) ≤ P_θ0(X(1) ≥ c) với mọi θ ≤
> θ0.
>
>
>
> Vậy bài toán trở thành tìm c để:
>
>
>
> P_θ0(X(1) ≥ θ0 - log(c)/n) = α
>
>
>
> (tất nhiên mình hiểu vế trái là tính bằng pdf của X(1) với θ = θ0)
>
>
>
> Theo link, trong 5.4.4 ta đã có một theorem nói vè pdf của order statistic:
>
>
>
> fX(j)(x) = [n!/(j-1)!(n-j)!] fX(x)[FX(x)]^j-1[1 - FX(x)]^n-j
>
>
>
> ⇨ fX(1)(x) = n!/0!(n-1)! fX(x)[FX(x)]^0[1 - FX(x)]^n-1
>
>
>
> = nfX(x)[1 - FX(x)]^n-1
>
>
>
> ⇨ fX(1) = ne^-(x-θ)[1 - ∫-inf:x e^-(t-θ)dt]^n-1
>
>
>
> Tính ∫-θ:x e^-(t-θ)dt
>
>
>
> = [Nguyên hàm của e^-(t-θ)]|-θ:x
>
>
>
> = [-e^-(t-θ)]|-θ:x
>
>
>
> = -e^-(x-θ) - (-e^-(θ-θ))
>
>
>
> = -e^-(x-θ) + 1
>
>
>
> = 1 - e^-(x-θ)
>
>
>
> ⇨ fX(1) = ne^-(x-θ)[1 - 1 + e^-(x-θ)]^n-1
>
>
>
> = ne^-(x-θ)[e^-(x-θ)]^n-1
>
>
>
> = n[e^-(x-θ)]^n
>
>
>
> = ne^-n(x-θ)
>
>
>
> ⇨ P_θ0(X(1) ≥ θ0 - log(c)/n)
>
>
>
> = ∫a:inf ne^-n(x-θ)dx,  với a = θ0 - log(c)/n
>
>
>
> = n∫a:inf e^-n(x-θ)dx,  với a = θ0 - log(c)/n
>
>
>
> = n[nguyên hàm của e^-n(x-θ)]|a:inf = α
>
>
>
> [nguyên hàm của e^-n(x-θ)] = -e^-n(x-θ)/n
>
>
>
> = n[-e^-n(x-θ)/n]|a:inf
>
>
>
> = [-e^-n(x-θ)]|a:inf
>
>
>
> = [-e^-n(inf-θ)+e^-n(a-θ)]
>
>
>
> = e^-n(a-θ)
>
>
>
> Viết lại P_θ0(X(1) ≥ θ0 - log(c)/n) = P_θ0(X(1) ≥ a) = e^-n(a-θ)
>
>
>
> Thay a = θ0 - log(c)/n,
>
>
>
> = e^-n(θ0 - log(c)/n - θ0)
>
>
>
> = e^-n(log(c)/n)
>
>
>
> = e^(log(c))
>
>
>
> = c
>
>
>
> Viết lại P_θ0(X(1) ≥ θ0 - log(c)/n) = c
>
>
>
> Vậy để P_θ0(X(1) ≥ θ0 - log(c)/n) = α
>
>
>
> ⇔ c = α
>
>
>
> Khi đó a = θ0 - log(α)/n sẽ là cái ngưỡng giúp P_θ0(X(1) ≥ a) = α để rồi ta có một
> size α test.
>
>
>
> Trong sách, mr Casella gọi nó là c do từ đầu ông dùng rule reject H0 nếu X(1) ≥
> c} còn mình thì dùng rule reject H0 nếu X(1) ≥ θ0 - log(c)/n derive ở bài trước.
>
>
>
> Tức là giống như ta đặt a = θ0 - log(c)/n, thì nó chính là c trong sách. Để rồi, cái
> c (trong sách)  khiến có size α test chính là cái a khiến có size α test, và a đó =
> θ0 - log(α)/n

**🔗 See also:** [Example 8.2.3 — likelihood function](./82_method_of_finding_tests.md#node-nl8sk1y) · [Theorem 5.4.4 — statement and proof via CDF](./54_order_statistic.md#node-1zc19ro)

<br>

<a id="node-ib3olsc"></a>

###### Cutoff points — notation for standard critical values
<sub>Điểm cắt — ký hiệu các giá trị tới hạn chuẩn</sub>

<p align="center"><kbd><img src="assets/37676qtd3dk.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ở note trước, có cái vụ P_θ(Z ≥ z_α/2) = α/2
>
>
>
> tức là z_α/2 là kí hiệu để chỉ một điểm (giá trị của Z) mà xác suất Z ≥ nó là α/2
>
>
>
> Tương tự z_α, là con số mà P(Z > z_α) = α 
>
>
>
> Thì đây là quy ước chung cũng dành cho các distribution khác.
>
>
>
> Ví dụ như ta có Tn-1 (Student t, bậc tự do n-1) thì tn-1,α/2 là con số mà  
> P(Tn-1 > tn-1,α/2) = α/2
>
>
>
> Hay với Chi-square_p random variable χ²_p, thì x²_p,1-α  là con số mà
> P(χ²_p > 1-α) > 1-α
>
>
>
>  Và chúng gọi là CUTOFF POINTS

<br>

<a id="node-aruspge"></a>

###### Example 8.3.8 — evaluating size for union-intersection test
<sub>Ví dụ 8.3.8 — đánh giá kích thước cho kiểm định hợp-giao</sub>

<p align="center"><kbd><img src="assets/s9p2acb6gm.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, nói về Size α union-intersection test. Dừng một chút, mình
> nên hiểu rằng xuất phát từ định nghĩa của size α test, là một test (mà định
> nghĩa của nó, nhắc lại, là một rule, tính toán một function nào đó của
> random sample, để có test statistic, và áp dụng cái rule nào đó để chọn H0
> hoặc H1) mà trong trường hợp θ ∈ Θ0, thì xác suất Type I Error cao nhất
> sup_θ∈Θ0 P_θ(𝐱 ∈ R) cũng chỉ bằng α.
>
>
>
> Vậy thì hồi nãy, khi test được dùng là thuộc loại likelihood ratio test, thì ta có
> size α LRT. Nên với Bayes test, ta sẽ có size α Bayes test. Hay ở đây, với
> union-intersection test thì ta có size α union-intersection test.
>
>
>
> Ôn lại về union-intersection, đại khái ideas của nó là vầy:
>
>
>
> Đó là khi Θ0 có thể được thể hiện bởi intersection của các Θ0_γ:
>
>
>
> Θ0 = ∩{γ∈Γ} Θ0_γ
>
>
>
> Và ta có các hypothesis test con: test giữa H0_γ: θ ∈ Θ0_γ vs H1_γ: θ ∈
> Θ0c_γ có rule: Reject H0_γ nếu x ∈ R_γ, R_γ, là rejection region con, được
> define cũng thông qua một test statistic "con" T_γ(𝐱) và cái threshold nào
> đó: R_γ = {𝐱: T_γ(𝐱) ∈ R_γ}
>
>
>
> Thì khi đó, ta có thể có rule của test gốc define bởi các rule của test con:
> Lập luận cũng dễ thôi: Nếu tất cả các H0_γ đều bị reject, thì tức là các test
> con đều kết luận θ not ∈ Θ0_γ  ∀γ. Thì khi đó cũng chính là kết luận "θ cũng
> sẽ not ∈ ∩{γ∈Γ} Θ0_γ.
>
>
>
> ⇔  kết luận Reject H0.
>
>
>
> Vậy nên rule gốc sẽ là: Reject H0 nếu một H0_γ bất kì bị reject.
>
>
>
> Và cũng chính là: chỉ cần 𝐱 ∈ R_γ với γ nào đó, thì x sẽ thuộc R của bài
> toán gốc,
>
>
>
> nên rejection region của bài toán gốc define R = U{γ∈Γ} R_γ, hay U{γ∈Γ}
> {x:T_γ(𝐱) ∈ R_γ}
>
>
>
> Và khi các rule "con" đều là: Reject H0_γ khi T_γ(x) > c, đồng nghĩa rejection
> region "con" là {𝐱: T_γ(𝐱) > c} thì rule "mẹ" sẽ là:
>
>
>
> Reject H0 khi T_γ(𝐱) > c với γ nào đó.
>
>
>
> Và rejection region "mẹ" sẽ là: {𝐱: T_γ(𝐱) > c, for some γ} và điều này dễ thấy
> chính là tương đương với {𝐱: sup_γ∈Γ T_γ(𝐱) > c} → test statistic của test "mẹ"
> là sup_γ∈Γ T_γ(𝐗)
>
>
>
> ====
>
>
>
> Thế thì trong ví dụ 8.2.8, mình đã đi đến kết luận:
>
>
>
> H0 bị reject khi H0L bị reject hoặc H0U bị reject
>
>
>
> ⇔ (X̄ - μ0) / (S/√n) ≥ tL hoặc (X̄ - μ0) / (S/√n) ≤ tU, 
>
>
>
> Tức T_γ1(𝐗) chính là (X̄ - μ0) / (S/√n), và cái rule là reject H0L khi T_γ1(𝐗) ≥ tL
>
>
>
> Và T_γ2(𝐗) chính là (X̄ - μ0) / (S/√n), và cái rule là reject H0U khi T_γ2(𝐗) ≤ tU
>
>
>
> Dẽ hiểu test statistic của bài toán gốc cũng là T(𝐗) = (X̄ - μ0) / (S/√n)
> và rule của bài toán mẹ là: reject H0 khi T(x) ≤ tU hoặc T(x) ≥ tL
>
>
>
> ====
>
>
>
> Vậy thì, quay lại bài toán này, tìm size α union-intersection test, áp định nghĩa
> vào: Khi θ ∈ Θ0 thì xác suất Type I Error lớn nhất phải = α.
>
>
>
> ⇔ sup_θ∈Θ0 P_θ(𝐗 ∈ R) = α
>
>
>
> ⇔ sup_θ∈Θ0 P_θ(T(𝐗) ≤ tU or T(𝐗) ≥ tL) = α
>
>
>
> ⇔ sup_θ∈Θ0 [P_θ((X̄ - μ0) / (S/√n) ≤ tU or (X̄ - μ0) / (S/√n) ≥ tL)] = α
>
>
>
> (đây là cái tác giả viết trong sách)
>
>
>
> =====
>
>
>
> Tiếp theo. Đại khái là ta nhớ về định nghĩa của Student's t distribution. Nó được
> định nghĩa là distribution của (X̄ - μ) / (S/√n) của một normal(μ, σ²) random
> sample.Tức là, lấy random sample X1,...Xn ~ normal(μ, σ). Thì random variable
> tạo bởi sample  mean X̄ và sample variance S theo công thức trên sẽ có distri
> được đặt cho cái tên là Student's t.
>
>
>
> Thế thì ở đây cần nhớ trong ví dụ 8.2.8 thì H0: μ = μ0 vs H1: μ khác μ0.
>
>
>
> Cũng chính là nói Θ0: θ = (μ, σ²) sao cho μ = μ0. Và Θ0c là {(μ, σ²): μ khác μ0}
>
>
>
> Nên khi ta đang xét sup_θ∈Θ0 ..thì cũng là đang xét mọi (μ, σ²): μ = μ0.
>
>
>
> Và khi đó ta đang có μ0 chính là true mean của population (X̄ - μ0) / (S/√n)
> (chỗ này có thể hơi khó hiểu, nhưng chỉ cần hiểu đơn giản là, khi ta đang tìm
> trong Θ0 = {(μ, σ²) sao cho μ = μ0} thì (X̄ - μ0) / (S/√n) dĩ nhiên chính là
> (X̄ - μ) / (S/√n), và do đó, nó là một Student's t với n-1, kí hiệu t_n-1 statistic.
>
>
>
> Kí hiệu Student's t statistic đó là T_n-1(X) = (X̄ - μ0) / (S/√n)
>
>
>
> ⇨ sup_θ∈Θ0 [P_θ((X̄ - μ0) / (S/√n) ≤ tU or (X̄ - μ0) / (S/√n) ≥ tL)] = α
>
>
>
> ⇔ sup_θ∈Θ0 [P_θ(T_n-1 ≤ tU or T_n-1 ≥ tL)] = α
>
>
>
> Lúc này, sup không còn ý nghĩa gì nữa. Vì T_n-1 không phụ thuộc σ² mà nó
> chỉ phụ thuộc bậc tự do (xem link để thấy, lúc chap 5 mình cũng đã derive pdf
> của nó rồi)
>
>
>
> ⇔ P_θ(T_n-1 ≤ tU or T_n-1 ≥ tL) = α
>
>
>
> Dĩ nhiên, trong equation này, cái ta cần là tìm tU, tL sao cho thỏa cái này thì
> ta sẽ có một size α union-intersection test.
>
>
>
> Và yêu cầu chỉ là tìm tU, tL chứ ko phải tìm hết mọi nghiệm
> nên ta chỉ việc có thể chọn nghiệm để thỏa phương trình.
>
>
>
> Vậy đầu tiên ta có thể chọn tU, tL sao cho event trên là union của hai disjoint event
> Tức tU ≤ tL, khi đó theo Axiom 2, phương trình tương đương:
>
>
>
>  P_θ(T_n-1 ≤ tU) + P_θ(T_n-1 ≥ tL) = α 
>
>
>
> ⇔ 1- P_θ(T_n-1 > tU) + P_θ(T_n-1 ≥ tL) = α 
>
>
>
> Rồi, tới đây, nếu chọn tU = t_n-1,1-α1, là con số mà hồi nãy mình vừa học,
> để chỉ con số mà khiến P_θ(T_n-1 > t_n-1,1-α1) = 1-α1
>
>
>
> và chọn tL là t_n-1,α2, là con số mà P_θ(T_n-1 ≥ α2) = α2
>
>
>
> Và chọn α1, α2 sao cho α1 + α2 = α 
>
>
>
> Thì khi đó vế trái sẽ là: 1 - (1 - α1) + α2 = α1 + α2 = α, thỏa phương trình.
>
>
>
> Kết luận: Mọi tU, tL sao cho tU = t_n-1,1-α1, tL = t_n-1,α2, α1+α2 = α đều sẽ tạo ra
> một size α union-intersection test. Tức là test mà trong trường hợp θ ∈ Θ0 thì chúng 
> đều có xác súất Type I Error = α.
>
>
>
> Và thường thường người ta chọn tL = -tU = t_n-1, α/2

**🔗 See also:** [Example 8.2.8 — combining tests and LRT equivalence](./82_method_of_finding_tests.md#node-qo5rly2) · [t distribution — definition and PDF of Student's t distribution](./53_sampling_from_the_normal_distribution.md#node-isdevob) · [Example 8.2.8 — one-sided component test](./82_method_of_finding_tests.md#node-ouhenhy) · [t distribution — moments and non-existence of MGF](./53_sampling_from_the_normal_distribution.md#node-ouu5cht)

<br>

<a id="node-21ae20z"></a>

###### Definition 8.3.7 — definition of an unbiased test
<sub>Định nghĩa 8.3.7 — định nghĩa kiểm định không chệch</sub>

<p align="center"><kbd><img src="assets/ixwaj4i2tkj.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại ý là giáo sư cho biết bên cạnh α level, còn có những đặc điểm khác
> của một test mà ta cũng có thể quan tâm. Dừng lại một chút để nhớ lại rằng, α
> level, ý là ta muốn xây dựng, tìm kiếm, đánh giá các phép kiểm tra giả thuyết (nói
> gọn là test) dựa trên xác suất mắc Type I error, trong bối cảnh là ta muốn chọn ra,
> tìm ra test tốt nhất. Thế thì ở đây, tạm hiểu là còn có những " cái kiểu" khác để
> đánh giá test nữa.
>
>
>
> Cụ thể ta sẽ học thế nào là một unbiased test. Được định nghĩa là, nếu cái test đó,
> nó thiên về (more likely) việc đưa ra kết luận reject H0 khi θ ∈ Θ0c hơn là đưa ra
> kết luận này khi θ ∈ Θ0. Hay, định nghĩa chính thức là, nếu một test có hàm power
> β(θ) có tính chất rằng khi evaluate tại θ' đến từ Θ0c thì luôn lớn hơn hoặc bằng β
> tại θ'' từ Θ0.
>
>
>
> Là sao nhỉ? Cần nhẩm lại các khái niệm để ôn tập lại (bạn nào đọc đến chỗ này
> thì đây chính là lúc ta lôi kiến thức ra một cách chủ động, giúp hiểu và nhớ lâu):
> Thứ nhất, nhớ lại β function là cái gì. Theo định nghĩa, nó là xác suất mà ta reject
> H0. Reject H0 là sao? À là vì định nghĩa của một hypothesis test, đơn giản chỉ là
> ta muốn tạo ra một cái rule, có bản chất là một decision function, nhận vào một bộ
> giá trị quan sát được của random sample 𝐗, và nhả ra kết quả H0 hay H1.(hay
> reject H0 hay accept H0), và cụ thể thì ta sẽ dùng một cái function nào đó áp lên,
> tính toán lên cái random sample 𝐗, để có một statistic T(𝐗), đó chính là test
> statistic, sau đó ta sẽ so sánh với một ngưỡng (threshold) nào đó, để mà ra quyết
> định H0 hay H1, đó chính là rule. Và tổng hợp lại, thì define cái rule sẽ bao gồm từ
> lúc ta quyết định dùng function nào và dùng cái ngưỡng nào.
>
>
>
> Thế thì quay lại đây, sau khi ta đã xây dựng được decision function, thì với một giá
> trị 𝐱 của 𝐗 thì thì ta sẽ có một quyết định reject hau accept H0. Vậy nếu ném
> vào mọi giá trị khả dĩ của **X (**∀𝐱 ∈ Range 𝐗), ta sẽ chia không gian ra làm
> hai, và tập các giá trị 𝐱 khiến H0 bị reject tạo thành Rejection Region {𝐱:
> T(𝐱) khiến reject H0}. Do đó sự kiện H0 bị reject, chính là sự kiện observed
> value 𝐱 của 𝐗 bị rơi vào rejection region. Nên xác suất H0 bị reject chính là
> xác suất 𝐗 ∈ R. P(Reject H0) = P_θ(𝐗 ∈ R).
>
>
>
> Tới đây, ta mới nói đến việc đánh giá chất lượng của một test. Dĩ nhiên ta sẽ
> muốn test làm đúng, không mắc sai sót. Mà sai sót thì chỉ có hai loại thôi: Khi
> đáng ra phải accept H0 thì lại đi reject H0. Đây chính là Type I error: Xảy ra khi θ
> thật sự ∈ Θ0, nhưng H0 bị reject, tức 𝐱 ∈ R. Do đó xác suất Type I error chính
> là xác suất x ∈ R khi θ ∈ Θ0. Ngược lại, khi đáng ra phải reject H0 thì lại đi accept
> nó.Đây chính là Type II error, xảy ra khi θ ∈ Θ0c, nhưng x lại thuộc Rc. ⇨ Xác
> suất Type II error = P_θ(𝐱 ∈ Rc) khi θ ∈ θ0c. Và cái này thì bằng 1 - P_θ(𝐱 ∈
> R) Do đó mới nói khi P_θ(X ∈ R) sẽ là xác suất Type I error khi θ ∈ Θ0 và 1 - xác
> suất Type II error  khi θ ∈ Θ0c. Và cái P_θ(𝐗 ∈ R) chính là define cho power
> function β(θ). Vì sao nó lại phụ thuộc θ? Thì bởi vì 𝐗 là random sample, cũng là
> random variable, theo định nghĩa là một iid các random variable X1,...Xn ~
> population distribution có tham số θ. Nên dĩ nhiên xác suất của event liên quan
> đến X phải phụ thuộc θ.
>
>
>
> Thế thì, một test hoàn hảo, dĩ nhiên là phải có xác suất Type I error bằng 0 khi θ ∈
> Θ0 và xác suất Type II error bằng 0 khi θ ∈ Θ0c. Cụ thể là, nếu H0 là nhận định
> bệnh nhân không có bệnh, H1 là bệnh nhân có bệnh. Thì một test tốt là test làm
> việc như sau: khi bệnh nhân không có bệnh (θ ∈ Θ0, H0  phải được accept) thì
> phải cho ra xác suất reject H0 / accept H1 / phán bệnh nhân có bệnh / β(θ) phải
> bằng 0. Còn khi người ta có bệnh, thì phải cho ra xác suất accept H0 / phán bệnh
> nhân không có bệnh = 0, cũng chính là β(θ) = 1.
>
>
>
> Nhưng đời không như là mơ, do đó phần lớn ta sẽ làm theo chíến lược:  Vòng 1,
> tuyển chọn các test mà khi H0 nên được accept, θ ∈ Θ0 thì xác suất Type 1 error
> (tức reject H0) cao nhất trong mọi θ ∈ Θ0 chỉ bằng α nào đó (ví dụ 0.01, rất nhỏ).
> Để rồi nếu xài môt trong đám này, và thông qua các thiết kế chọn H0, H1 sao cho
> Type I error là cái loại sai sót nghiêm trọng nhất, thì  hệ quả sẽ là, xác suất mà khi
> mắc Type I error = phải accept H0 mà ta lại reject nó sẽ rất thấp. Trong ví dụ bệnh
> nhân, thì xác suất mà ta kết luận người đó có bệnh trong khi họ thực sự khỏe
> mạnh sẽ rất thấp.
>
>
>
> Sau đó, sang vòng 2 ta sẽ tìm test có xác suất Type II error thấp nhất.
>
>
>
> Thế thì cần nhắc lại bức tranh toàn cảnh để thấy tại sao ta cần unbiased test:
>
>
>
> Nhớ lại: β(θ) = defined là P_θ(𝐗 ∈ R)
>
>
>
> và nó = xác suất Type I error khi (a): H0 phải được accept, θ ∈ Θ0
>
>
>
> = 1 - xác suất Type II error khi (b): H0 phải bị reject, θ ∈ Θ0c
>
>
>
> ⇨ khi (a) xảy ra, β(θ) nhỏ → Xác suất [reject H0], lúc này chính là [**MẮC Type I
> error] NHỎ → TỐT!**
>
>
>
> **NHƯNG**, khi (b) xảy ra, thì β(nhỏ), có nghĩa xác suất [reject H0], lúc này chính
> là **[QUYẾT ĐỊNH ĐÚNG], CŨNG NHỎ → KHÔNG TỐT!!!**
>
>
>
> Lấy ví dụ bệnh nhân: Giả sử ta có cái test thuộc lại size α test, α = 0.01 như trên.
> Thì khi người ta không bệnh, dựa vào test này xác suất bác sĩ phán ổng có bệnh
> sẽ rất nhỏ. Nhưng nếu lỡ ổng có bệnh, thì β cũng vẫn nhỏ, → bác sĩ cũng phán
> ổng ko có bệnh → tiêu đời.
>
>
>
> Do đó, ta mới cần một test bị lệch để khi (a) xảy ra (H0 phải bị accept, θ ∈ Θ0, ông
> đó ko có bệnh) thì  β NHỎ == xác suất phán ổng có bệnh, để rồi mắc Type I error
> NHỎ.
>
>
>
> NHƯNG nếu (b) xảy ra (H0 phải bị reject, θ ∈ Θ0c, ông đó có bệnh) thì β PHẢI
> LỚN == xác suất phán ổng có bệnh (là quyết định đúng) LỚN.
>
>
>
> Do đó ta mới có cái định nghĩa của **UNBIASED TEST,** là β tính với θ'' từ trường
> hợp (a) (θ'' ∈ Θ0)  thì luôn NHỎ HƠN β tính với θ' từ trường hợp (b) (θ' ∈ Θ0c)
>
>
>
> Cái chữ **unbiased**, phải hiểu thế này: Không lệch, unbiased là khi cái test nó
> work một cách công tâm: Nếu ko bệnh thì nói ko bệnh (β nhỏ) còn có bệnh thì nói
> có bệnh (β lớn). Như vậy mới là unbiased. Ngược lại, biased là khi có bệnh hay
> không có bệnh cũng cho β nhỏ hết.

**🔗 See also:** [Theorem 9.2.2 — duality between testing and interval estimation](./92_methods_of_finding_interval_estimators.md#node-qofmyhz)

<br>

<a id="node-gca38ub"></a>

###### Example 8.3.10 — proving the one-sided normal LRT is unbiased
<sub>Ví dụ 8.3.10 — chứng minh LRT chuẩn một phía là không chệch</sub>

<p align="center"><kbd><img src="assets/co4yil0kekb.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, kế thừa từ ví dụ 8.3.3, nói về một test (thuộc loại likelihood
> ratio test, LRT), kiểm tra hai giả thuyết: H0: θ ∈ Θ0 ⇔ θ ≤ θ0 vs H1: θ ∈ Θ0c
> ⇔ θ > θ0. test này có β function:
>
>
>
> β(θ) = P_θ(Z > c + (θ0 - θ)/ (σ/√n)) , Z ~ n(0,1)
>
>
>
> (nên nhớ, nó vẫn là hàm theo θ)
>
>
>
> Vậy ở đây vì sao nó là unbiased test.
>
>
>
> Theo định nghĩa thôi, ta cần chỉ ra rằng β có tính chất là giá trị của nó với θ'
> đến từ Θ0c luôn lớn hơn giá trị của nó tại θ'' đến từ Θ0. Tức là, β(θ) với θ ≤
> θ0 luôn ≤ β(θ) với θ0 < θ.
>
>
>
> Nhìn kĩ hàm β, dễ thấy nó là diện tích của phần đồ thị bên phải của pdf của Z,
> standard normal. Khi θ chạy từ -inf → inf, thì -θ chạy từ inf → -inf khiến cả cái
> cụm c + (θ0 - θ)/ (σ/√n) cũng vậy.
>
>
>
> Mà cái cụm này chính là cái ngưỡng để bắt đầu tính diện tích nói trên. Nên
> việc nó chạy từ inf → -inf khi θ chạy từ -inf → inf có nghĩa là diện tích của
> phần nói trên sẽ TĂNG DẦN LIÊN TỤC. Do đó mới nói hàm β là increasing
> function.
>
>
>
> (lập luận vậy dễ hơn nhiều so với việc ráp pdf của Z vào và tính đạo hàm,
> chứng minh nó luôn không âm)
>
>
>
> Vậy hàm β(θ) luôn đơn điệu tăng thì dĩ nhiên là tại θ'' ∈ (-inf, θ0] = Θ0   thì dĩ
> nhiên luôn nhỏ hơn tại θ' ∈ (θ0, inf) = Θ0c → thỏa định nghĩa của unbiased
> test

**🔗 See also:** [Example 8.3.3 — deriving the power function using standard normal](#node-55xkcix)

<br>

<a id="node-i8kwc7p"></a>

###### UMP introduction — concept of uniformly most powerful tests
<sub>Mở đầu UMP — khái niệm kiểm định mạnh nhất đều</sub>

<p align="center"><kbd><img src="assets/59zcba057bt.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7m7kruny6g3.png" width="80%"></kbd></p>

> [!NOTE]
> Qua phần 8.3.2 Đại khái là bữa giờ mình đã thấy nhiều loại hypothesis test.
> Một số loại thì có tác dụng kiểm soát xác suất xảy ra Type I error, điển hình là
> level α test hoặc size α test. Nhớ lại định nghĩa của nó là loại test mà nếu
> trong trường hợp H0 nên được accept, θ ∈ Θ0 thì xác suất Type I Error  lớn
> nhất (khi xét mọi θ ∈ Θ0) chỉ bằng α (size α test) hoặc ≤ α (level α test).
>
>
>
> Nhờ đó, nếu ta xét một tập hợp các test thuộc loại size hay level α test, với α
> ví dụ như 0.01 thì cơ bản là ta đang xét những test làm tốt trong việc kiểm
> soát xác suất Type I error.
>
>
>
> Để rồi, khi xét trong đám này (class này), nếu cái nào mà khi H0 nên được
> reject, tức θ ∈ Θ0c, thì nó có xác suất xảy ra Type II Error thấp nhất đám. Khi
> đó, nó chính là cái có thể ứng cử cho việc trở thành the best test.
>
>
>
> Thế thì, nên nhớ, vì β(θ) được define là P_θ(𝐗 ∈ R), tức cũng là P_θ(reject
> H0|𝐗) nên khi H0 nên được accept, thì ta muốn cái xác suất này rất nhỏ ⇔
> β(θ) rất nhỏ.
>
>
>
> Nhưng, khi H0 nên được reject, thì ta muốn xác suất này lớn. Do đó, đại khái
> là khi xét trong một class / đám các test, gọi tập này là C. Thì một test mà với
> mọi θ ∈ Θ0c thì β(θ) của nó đều lớn hơn β(θ) của bất kì test nào khác trong C
> (mà trong sách, ta gọi là β') thì khi đó, test đó coi như là tốt nhất (uniformly
> most powerful UMP) trong class C.
>
>
>
> Tất nhiên dễ hiểu class C phải là class các test đã kiểm soát được Type I Error
> ví dụ như đều là các size α test hay level α test. Thì khi đó qua đây việc so 
> sánh β cái nào lớn tức xác suất reject H0 khi thực sự H0 nên được reject mới 
> có ích. Chứ nếu một cái test vớ vẩn luôn cho β = 1, tức luôn reject H0 đương
> nhiên sẽ chả bao giờ bị Type II Error nhưng khi đáng lí phải accept H0 thì 
> xác suất nó mắc Type I Error cũng là 100%
>
>
>
> Vậy nên khi ta có một class các Level α test, và ta tìm ra thằng tốt nhất trong
> đó Uniformly Most Powerfull (thằng có xác suất Type II Error thấp nhất) thì
> nó được gọi là **UMP level α test.**

**🔗 See also:** [Example 8.3.32 — power derivation for the one-sided UMP test](#node-o7dx7qm) · [Section 10.3.2 — construction of two-sided tests](./103_hypothesis_testing.md#node-sh74ft0)

<br>

<a id="node-00oute9"></a>

###### Theorem 8.3.12 — statement of Neyman-Pearson lemma
<sub>Định lý 8.3.12 — phát biểu bổ đề Neyman-Pearson</sub>

<p align="center"><kbd><img src="assets/ronb8nvg2mh.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem cực quan trọng
>
>
>
> Đại khái nói là xem xét test giữa hai giả thuyết H0: θ = θ0 vs H1: θ = θ1. Dùng một test có rejection region R như vầy. Hiểu đại ý cái test này sẽ reject H0 nếu likelihood của θ1 lớn hơn likelihood của θ0 nhân với factor nào đó.
>
>
>
> và cho α = P\_θ0(𝐗 ∈ R). Dừng lại chỗ này tí xíu, ta còn nhớ, hàm β(θ) được định nghĩa là hàm theo θ, define bởi xác suất reject H0: β(θ) = P\_θ(𝐗 ∈ R) Để rồi theo định nghĩa của size α test, là test mà sup\_θ∈Θ0 P\_θ(𝐗 ∈ R) = α Vậy ở đây, với việc Θ0 chỉ có {θ0}, thì sup\_θ∈Θ0 P\_θ(X ∈ R) cũng chính là sup\_θ∈{θ0} P\_θ(𝐗 ∈ R) = P\_θ0(𝐗 ∈ R).
>
>
>
> Nên cho α = P\_θ0(𝐗 ∈ R), thì chính là nói test này là một size α test
>
>
>
> Vậy thì theorem này nói rằng: Điều kiện đủ để một test thỏa 8.3.1 và 8.3.2 sẽ đều là UMP level α test.
>
>
>
> Hiểu cái này thế nào? Đầu tiên như đã hiểu ở trên, thỏa 8.3.2 thì đây đương nhiên là một size α test. Thế còn thỏa 8.3.1, mình đã thấy rằng đây chính là nói về test dùng likelihood để ra quyết định. Thì thực ra có thể viết lại chút xíu để thấy cái test này có rule như sau:
>
>
>
> reject H0 nếu f(𝐱|θ1)/f(𝐱|θ0) &gt; k, mà đây cũng chính là L(θ1|𝐱)/L(θ0|𝐱) &gt; k ⇔ L(θ0|𝐱)/L(θ1|𝐱) &lt; 1/k
>
>
>
> Nhớ lại định nghĩa của likelihood ratio test, có rule như sau:
>
>
>
> reject H0 nếu λ(𝐱) = L(θ^0|𝐱)/L(θ^|𝐱) = sup\_θ∈Θ0 L(θ|𝐱) / sup\_θ∈Θ L(θ|𝐱) ≤ c
>
>
>
> Thế thì ở đây không hoàn toàn chính xác là likelihood ratio, nhưng rất gần giống ở ý tưởng. Với LRT, việc reject H0 nếu λ(𝐱) &lt; c có ý nghĩa là khi quan sát thấy data 𝐗 = 𝐱, thì mức độ hợp lí lớn nhất có được khi tìm kiếm θ từ Θ0 chỉ bằng phần nhỏ độ hợp lí lớn nhất khi tìm kiếm θ từ toàn bộ Θ, chứng tỏ Θ0 không đủ tin cậy, nên ta reject H0: θ ∈ Θ0.
>
>
>
> Còn ở đây, ta reject H0 khi độ hợp lí của θ0 (cũng là sup\_θ∈Θ0 L(θ|𝐱)) chỉ bằng một phần nhỏ của độ hợp lí của θ1 (cũng là sup\_θ∈Θ0c L(θ|𝐱)). Nói cách khác khi độ hợp lí của θ0 nhỏ hơn độ hợp lí của θ1 thì reject H0, thế thôi.
>
>
>
> Nhưng nếu suy nghĩ chút ta sẽ thấy thật ra là giống nhau:
>
>
>
> Cụ thể là trong trường hợp này, Θ = {θ0, θ1}. Nên sup\_θ∈Θ L(θ|𝐱) sẽ chỉ là L(θ0|𝐱) hoặc L(θ1|𝐱). ⇨ nếu dùng LRT, thì cái rule sẽ là:
>
>
>
> reject H0 khi λ(𝐱) = L(θ0|𝐱) / max(L(θ0|𝐱), L(θ1|𝐱) ≤ c
>
>
>
> Mà khi L(θ|𝐱) = L(θ0|𝐱) thì λ(𝐱) = 1, không thể ≤ c với c &lt; 1.
>
>
>
> Nên điều kiện reject H0 chính là L(θ0|𝐱) / L(θ1|𝐱) ≤ c thì nếu coi c = 1/k thì đây ta sẽ thấy điều kiện 8.3.1 chính là likelihood ratio thôi.
>
>
>
> Còn điều kiện cần, nó nói là nếu test thỏa 8.3.1 và 8.3.2 với k &gt; 0 thì mọi UMP level α test sẽ đều là size α test.
>
>
>
> Để hiểu cái này cần nhớ level α test là gì và size α test là gì. Nói ngắn gọn, level α test là cái test mà khi sup\_θ∈Θ0 β(θ) ≤ α, còn size α test là test mà sup\_θ∈Θ0 β(θ) = α. Và ý nghĩa của nó phản ánh trong chữ level (đẳng cấp) và kích thước (size). Lấy α = 0.1 đi. Thì level 0.1 test, là test có đẳng cấp 0.1 mà đẳng cấp, thì ám chỉ một tầng lớp. Tức là có nhiều, và đám test này đều có xác suất Type I Error sup\_θ∈Θ0 β(θ) dưới 0.1. Và nói vậy thì giá trị này của chúng (sup\_θ∈Θ0 β(θ)) có thể = 0.05, 0.01,...Thì nếu bằng 0.05, thì nó là một Size 0. 05 test. Nếu nó bằng 0.01 thì nó là một Size 0.01 test.
>
>
>
> Vậy cái thằng Size 0.1 test có thể thấy cũng là một Level 0.1 test, và nó là thằng TỆ nhất khi xét khía cạnh xác suất mắc lỗi loại 1 (vì xác suất cao nhất) ĐỂ Ý Ý NÀY, TÍ NỮA QUAY LẠI.
>
>
>
> Nhìn lại 8.3.1, nó là cái rule (giúp quyết định reject/accept H0), dĩ nhiên bản thân một cái test cơ bản chỉ là cái rule mà thôi.
>
>
>
> Còn 8.3.2 nói về cái trần: Nếu một cái test thỏa 8.3.1, có nghĩa nó là size α test, có xác suất mắc Type I Error (trong trường hợp H0 cần được accept) cao nhất bằng đúng α. Và như vừa nói ở trên **NÓ LÀ CÁI TỆ NHẤT TRONG ĐÁM LEVEL α TEST** nếu xét khả năng mắc lỗi loại I.
>
>
>
> Vậy từ đây ta mới xem điều kiện cần nói gì?
>
>
>
> Ý thứ nhất nó nói: Nếu tồn tại một test thỏa 8.3.1, tức là có cái rule như vậy, và thỏa 8.3.2 tức là là một size α test. thì khi đó MỌI UMP LEVEL α TEST ĐỀU LÀ SIZE α TEST: Có nghĩa là sao?
>
>
>
> Chính là nói rằng: NẾU SO SÁNH ĐÁM LEVEL α TEST THEO TIÊU CHUẨN XÁC SUẤT MẮC TYPE II ERROR. THÌ **CÁI THẰNG TỐT NHẤT LẠI CHÍNH LÀ CÁI THẰNG TỆ NHẤT Ở TRÊN, THẰNG SIZE α TEST**. HAY CHƯA!
>
>
>
> Vì sao theorem phải nói về cái vụ tồn tại (existed). Là vì trong phần định nghĩa size / level α test, tác giả có nói, không phải lúc nào cũng tồn tại size α test.
>
>
>
> Thế còn ý sau, nói là, mọi UMP level α test đều có cùng cái rule 8.3.1. THÌ CHÍNH LÀ KHẲNG ĐỊNH RẰNG: **CÁI THẰNG SIZE α TEST TỆ NHẤT Ở KHÍA CẠNH TYPE 1, TỐT NHẤT Ở KHÍA CẠNH TYPE II, LÀ ĐỘC NHẤT.**
>
>
>
> Hiểu nôm na cái theorem này thế này: Ta có một biên độ mạo hiểm cho sai sót loại I. Lấy ví dụ H0 vs H1 là khi người ta chào mời một đồng tiền cổ, H0: tiền giả, đừng mua. H1: tiền thật nên mua, không mua. Thì mình sẽ cho một biên độ rủi ro ra quyết định sai loại 1: Đồng xu là giả, đáng ra phải không mua mà lại đi mua (reject H0), cao nhất là 0.3. Thì cái test (phương pháp test xu) có khả năng mắc sai lầm mua nhầm cao nhất chính là cái Size 0.3 test, là cái tệ nhất theo tiêu chí này trong đám level 0.3 test. Mấy cái test khác, chắc cú hơn, thận trọng hơn, ví dụ như có xác suất mua đồ giả cao nhất chỉ là 0.1 chẳng hạn.
>
>
>
> Tuy nhiên, theorem này nói rằng, trong đám này, thì cái thằng Size 0.3 test lại chính là thằng tốt nhất khi xét cái lỗi Type II: Đồ thật mà lại bỏ qua.
>
>
>
> Do đó, để tìm thằng tốt nhất toàn cục: Thì ta phải **mạo hiểm hết mức có thể trong biên độ rủi ro (loại I) cho phép**, để c**hấp nhận là thằng test dễ mua phải đồ giả nhất nhưng cũng là thằng ít bị miss đồ thật nhất.**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết trực giác rất xuất sắc về Bổ đề Neyman–Pearson, đặc biệt là mối liên hệ với Likelihood Ratio Test và triết lý đánh đổi giữa sai lầm loại I và loại II.
>
> **🟡 Minor issues**
>
> **1.** *"CÁI THẰNG SIZE α TEST TỆ NHẤT Ở KHÍA CẠNH TYPE 1, TỐT NHẤT Ở KHÍA CẠNH TYPE II, LÀ ĐỘC NHẤT."*
>
> Tính duy nhất ở đây chỉ mang tính 'hầu chắc chắn' (almost everywhere). Bổ đề nêu rõ: 'except perhaps on a set A satisfying P_θ0(X ∈ A) = P_θ1(X ∈ A) = 0', tức là trên tập có xác suất bằng 0 dưới cả hai giả thuyết, miền bác bỏ có thể khác nhau mà vẫn là UMP test.
>
> **2.** *"reject H0 nếu f(𝐱|θ1)/f(𝐱|θ0) > k, mà đây cũng chính là L(θ1|𝐱)/L(θ0|𝐱) > k"*
>
> Công thức gốc viết dạng nhân f(x|θ1) > k f(x|θ0) để tránh trường hợp chia cho 0 khi mẫu số bằng 0. Ngoài ra, việc bỏ qua trường hợp dấu bằng f(x|θ1) = k f(x|θ0) (điểm biên) là một lược giản; với biến ngẫu nhiên rời rạc, điểm biên này quyết định việc có tìm được size α chính xác mà không cần randomized test hay không.
>
>
> **✓ Strengths**
> - Liên hệ và chứng minh rất chuẩn xác rằng quy tắc kiểm định tỉ số likelihood trong bổ đề Neyman–Pearson tương đương với LRT khi không gian tham số chỉ gồm hai điểm {θ0, θ1}.
> - Nắm rất vững bản chất vì sao mọi UMP level α test lại phải là size α test: sử dụng hết 'ngân sách' sai lầm loại I cho phép (đạt mức α) để tối đa hóa power (giảm thiểu sai lầm loại II).
>
> **💡 Deeper notes**
> - Điều kiện k > 0 trong tính tất yếu (Necessity): Nếu k = 0, kiểm định sẽ luôn reject H0 ngoại trừ khi f(x|θ1) = 0, khi đó α có thể bằng 1 hoặc bài toán trở nên tầm thường.
> - Đối với các phân phối rời rạc, do hàm phân phối tích lũy nhảy bậc, thường không tồn tại test phi ngẫu nhiên (non-randomized test) thỏa mãn chính xác P_θ0(X ∈ R) = α, đó là lý do định lý cần tiền đề 'If there exists a test...'.

<br>

<a id="node-jagupr6"></a>

###### Theorem 8.3.12 — proof (a): sufficiency of likelihood ratio rule
<sub>Định lý 8.3.12 — chứng minh (a): tính đủ của quy tắc tỉ số khả năng</sub>

<p align="center"><kbd><img src="assets/5wfjfnl5dy2.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng tìm hiểu phần chứng minh, ý a):
>
>
>
> Đầu tiên, gs lưu ý ta thấy rằng bất kì cái test nào thỏa 8. 3.2 thì chính là **size α test**, cái này thì trong note trước mình đã tự thấy rồi, nói ngắn gọn là vì trong theorem này chỉ đang nói về hypothesis H0: θ = θ0, tức Θ0 chỉ là set có 1 elements: {θ0}. Mà theo định nghĩa của size α test, nó là test mà sup\_θ∈Θ0 β(θ) = α, thì ở đây dĩ nhiên sup\_θ∈Θ0 β(θ) chính là β(θ0), hay P\_θ0(𝐗 ∈ R) (vì đây là định nghĩa của hàm power function β).
>
>
>
> Tiếp theo, tác giả đề nghị ta đặt một indicator function gọi là test function: mang giá trị bằng 1 khi 𝐱 ∈ R và 0 khi 𝐱 ∈ Rc. Nói nó là indicator function the rejection region hoàn toàn dễ hiểu. Nhớ lại khái niệm indicator function, mình đã gặp hồi học Stat110: Indicator function of even A, kí hiệu I_A, thì khi A xảy ra nó bằng 1, ngược lại nó bằng 0. Thì ở đây event A có thể xem như là event 𝐱 ∈ R.
>
>
>
> Tiếp, đặt Φ(𝐱) là test function của cái test thỏa 8.3.1 và 8.3.2. Và Φ'(x) là test function của bất kì level α test nào. Và cho β(θ), β'(θ) là power function tương ứng với test Φ và test Φ'.
>
>
>
> Thế thì vì hàm Φ', hay Φ đều chỉ có giá trị là 0 hoặc 1. Nên
>
>
>
> \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] ≥ 0 với mọi 𝐱. Vì sao nhỉ?
>
>
>
> Là vì đã nói Φ và Φ' đều là cái test thỏa 8.3.1, tức là nó đều có rule là: reject H0 nếu f(𝐱|θ1) &gt; kf(𝐱|θ0) và accept H0 nếu f(𝐱|θ1) &lt; kf(𝐱|θ0)
>
>
>
> Vậy xét hai trường hợp:
>
>
>
> i) f(𝐱|θ1\] &gt; kf(𝐱|θ0) → test Φ sẽ reject H0, 𝐱∈R → hàm indicator Φ(𝐱) = I\_(𝐱∈R) = 1
>
>
>
> Lúc này Φ(𝐱) - Φ'(𝐱) = 1 - Φ'(𝐱) ≥ 0 vì Φ'(𝐱) cũng chỉ bằng 1 hoặc 0. Và f(𝐱|θ1\] &gt; kf(𝐱|θ0) ⇨ f(𝐱|θ1\] - kf(𝐱|θ0) ≥ 0 ⇨ \[Φ(𝐱) - Φ' (𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] ≥ 0
>
>
>
> ii) f(𝐱|θ1\] &lt; kf(𝐱|θ0) → test Φ sẽ accept H0, 𝐱 ∈ Rc → hàm indicator Φ(𝐱) = I\_(𝐱∈Rc) = 0.
>
>
>
> Lúc này Φ(𝐱) - Φ'(𝐱) = 0 - Φ'(𝐱) ≤ 0. Và f(𝐱|θ1\] &lt; kf(𝐱|θ0) → f(x|θ1\] - kf(x|θ0) &lt; 0
>
>
>
> ⇨ \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] ≥ 0
>
>
>
> Tóm lại trong cả hai trường hợp thì \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] luôn ≥ 0
>
>
>
> Và do đó khi tích phân trên toàn miền R^n, nó cũng phải ≥ 0:
>
>
>
> ∫ \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] d𝐱 ≥ 0
>
>
>
> Triển khai ra:
>
>
>
> ⇔ ∫ \[Φ(𝐱)f(𝐱|θ1\] - Φ'(𝐱)f(𝐱|θ1\] - Φ(𝐱)kf(𝐱|θ0) + Φ' (𝐱)kf(𝐱|θ0)\]dx ≥ 0
>
>
>
> ⇔ ∫Φ(𝐱)f(𝐱|θ1d𝐱 - ∫Φ'(𝐱)f(𝐱|θ1d𝐱 - ∫Φ(𝐱)kf(𝐱|θ0)d𝐱 - ∫Φ' (𝐱)kf(𝐱|θ0)d𝐱 ≥ 0
>
>
>
> ⇔ ∫Φ(𝐱)f(𝐱|θ1d𝐱 - ∫Φ'(𝐱)f(𝐱|θ1d𝐱 - k\[ ∫Φ(𝐱)f(𝐱|θ0)d𝐱 - ∫Φ' (𝐱)f(𝐱|θ0)d𝐱\] ≥ 0
>
>
>
> ====
>
>
>
> Xét ∫Φ(𝐱)f(𝐱|θ0)d𝐱:
>
>
>
> Đây là tích phân trên toàn miền của 𝐱. Dĩ nhiên ta có thể tách làm hai:
>
>
>
> ∫\_R Φ(𝐱)f(𝐱|θ0)**dx** + ∫\_Rc Φ(𝐱)f(𝐱|θ0)**dx**
>
>
>
> = ∫\_R 1 \* f(𝐱|θ0)d𝐱 + ∫\_Rc 0\* f(𝐱|θ0)**dx** | khi 𝐱 ∈ R → Φ(𝐱) = 1, khi 𝐱 ∈ Rc → Φ(𝐱) = 0
>
>
>
> = ∫\_R f(𝐱|θ0)d𝐱
>
>
>
> Và đây dĩ nhiên chính là P\_θ0(𝐗 ∈ R), hay β(θ0)
>
>
>
> Mà β(θ) được định nghĩa là P\_θ(𝐗 ∈ R), để ý nghĩa là θ ∈ Θ0 thì đây chính là xác suất mắc Type I error.
>
>
>
> Và ở đây, Θ0 = {θ0} ⇨ P\_θ0(𝐗 ∈ R), = β(θ0) CHÍNH LÀ **XÁC SUẤT MẮC LỖI LOẠI I.**
>
>
>
> ====
>
>
>
> Còn ∫Φ(𝐱)f(𝐱|θ1)**dx**, tương tự
>
>
>
> = ∫\_R 1 \* f(𝐱|θ1)**dx** + ∫\_Rc 0 \* f(𝐱|θ1)**dx**
>
>
>
> = ∫\_R f(𝐱|θ1)**dx**
>
>
>
> = P\_θ1(𝐗 ∈ R) = β(θ1)
>
>
>
> Thế thì lại nó lại ý nghĩa của P\_θ(𝐗 ∈ R), hay β(θ) chính là 1 - Xác suất mắc type II error khi θ ∈ Θ0c. Hay nói cách khác, nó chính là **xác suất đưa ra quyết định đúng: chọn H1 khi thật sự nên chọn H1**. Và trong bối cảnh này được gọi là power, mà ta gọi nó là năng lực bắt đúng bệnh.
>
>
>
> Vậy thì vì Θ0c trong trường hợp này là {θ1}, nên khi θ = θ1, thì chính là θ ∈ Θ0c đã xảy ra, nên như trên vừa nói, P\_θ1(X ∈ R), hay β(θ1) chính là power.
>
>
>
> ====
>
>
>
> Vậy quay lại đây, ta đang có:
>
>
>
> ∫Φ(𝐱)f(𝐱|θ1d𝐱 - ∫Φ'(𝐱)f(𝐱|θ1d𝐱 - k\[ ∫Φ(𝐱)f(𝐱|θ0)d𝐱 - ∫Φ' (𝐱)f(𝐱|θ0)d𝐱\] ≥ 0
>
>
>
> ⇔ β(θ1) - β'(θ1) - k\[β(θ0) - β'(θ0)\] ≥ 0
>
>
>
> ⇔ β(θ1) - β'(θ1) ≥ k\[β(θ0) - β'(θ0)\]
>
>
>
> Rồi, lập luận như sau:
>
>
>
> Vì đã nói ở trên, ta đang xét test Φ là một size α test, nên β(θ0), như đã nói, chính là sup\_θ∈Θ0 β(θ), và theo định nghĩa của size α test, cái này bằng α.
>
>
>
> Còn Φ' là một test bất kì thuộc loại level α test, mà theo định nghĩa, sup\_θ∈Θ0 β'(θ) ≤ α. Nên ở đây sup\_θ∈Θ0 β'(θ) = β'(θ0) ≤ α.
>
>
>
> Như vậy \[β(θ0) - β'(θ0)\] ≥ 0, cộng với k dương, ta có hạng tử k\[β(θ0) - β' (θ0)\] là một số không âm.
>
>
>
> Như vậy ta có β(θ1) - β'(θ1) ≥ k\[β(θ0) - β'(θ0)\] ≥ 0
>
>
>
> ⇨ β(θ1) - β'(θ1) ≥ 0
>
>
>
> ⇔ β(θ1) ≥ β'(θ1)
>
>
>
> Kết luận này cho thấy test Φ, một size α test, mà lại thỏa β(θ1) ≥ β'(θ1) với mọi β' là power của level α test bất kì.
>
>
>
> mà β(θ1) ≥ β'(θ1) thì cũng chính là β(θ) ≥ β'(θ) ∀ θ ∈ Θ0c (trong trường hợp này = {θ1})
>
>
>
> Vậy chiếu theo định nghĩa 8.3.11 về uniform most powerful UMP class C test, thì cho ta kết luận: Φ chính là UMP level α test (vì class C ở đây là mọi level α test).
>
>
>
> Hay nói đầy đủ: size α test Φ chính là UMP level α test.
>
>
>
> Nói nôm na dân dã: Trong đám level α test, xét theo xác suất mắc lỗi loại 1, thì thằng Φ, một size α test, là thằng tệ nhất. Nhưng xét theo xác suất mắc lỗi loại 2, thì nó lại là thằng ít tệ nhất, nói cách khác, nó là thằng có năng lực cao nhất trong việc chọn đúng H1 khi θ ∈ Θ0c.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu sâu sắc về bản chất của chứng minh bổ đề Neyman-Pearson và trực giác toán thống kê phía sau. Có một hạt sạn nhỏ do viết nhầm rằng cả Φ và Φ' đều thỏa (8.3.1), dù ngay sau đó bạn đã lập luận trường hợp hoàn toàn chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"Là vì đã nói Φ và Φ' đều là cái test thỏa 8.3.1, tức là nó đều có rule là: reject H0 nếu f(𝐱|θ1) > kf(𝐱|θ0)..."*
>
> Đây là một lỗi diễn đạt/nhầm lẫn nhỏ: chỉ có test Φ là thỏa điều kiện (8.3.1) của Neyman-Pearson, còn Φ' là một test level α bất kỳ (chứ Φ' không nhất thiết tuân theo quy tắc tỷ số likelihood ratio này). Dù vậy, ngay ở các dòng phân tích trường hợp i) và ii) bên dưới, bạn đã lập luận đúng (chỉ dùng tính chất 0 ≤ Φ' ≤ 1).
>
>
> **✓ Strengths**
> - Khai triển tích phân và giải thích cặn kẽ mối liên hệ giữa tích phân test function với xác suất lỗi loại I và Power rất mạch lạc, chuẩn xác.
> - Trực giác ở đoạn kết bài ('tệ nhất về lỗi loại 1 vì chạm trần α, nhưng ít tệ nhất về lỗi loại 2 / power cao nhất') thể hiện tư duy bản chất rất sắc bén.
>
> **💡 Deeper notes**
> - Trường hợp biên f(𝐱|θ1) = k f(𝐱|θ0): khi dấu bằng xảy ra, hiệu f(𝐱|θ1) - k f(𝐱|θ0) = 0 nên tích [Φ(𝐱) - Φ'(𝐱)][...] hiển nhiên bằng 0, do đó bất đẳng thức luôn đúng trên toàn bộ không gian mẫu.
> - Trong bối cảnh tổng quát của kiểm định ngẫu nhiên hóa (randomized test), test function Φ'(𝐱) có thể nhận giá trị thực bất kỳ trong đoạn [0, 1] thay vì chỉ {0, 1}; khi đó 1 - Φ'(𝐱) ≥ 0 và 0 - Φ'(𝐱) ≤ 0 vẫn hoàn toàn giữ nguyên.

<br>

<a id="node-lw0vn5b"></a>

###### Theorem 8.3.12 — proof (b): uniqueness of the UMP test
<sub>Định lý 8.3.12 — chứng minh (b): tính duy nhất của kiểm định UMP</sub>

<p align="center"><kbd><img src="assets/wo2c3o10xf.png" width="80%"></kbd></p>

> [!NOTE]
> Chứng minh ý b) điều kiện cần: Đại ý của ý này là, thằng UMP level α test phải là độc nhất. Có nghĩa nếu có cái test nào khác cũng tự xưng là UMP level test, thì nó cũng phải y chang cái Φ. Ví dụ giả sử ta gọi Φ' là cái test cũng là một UMP level test. Thì ta sẽ chứng minh rejection region của nó cũng y hệt của Φ, điều này đồng nghĩa indicator function Φ(𝐱) = Φ'(𝐱) với mọi 𝐱, có thể cho phép chúng khác nhau trên những giá trị x không thuộc support 𝐗, tức là những giá trị không thể xảy ra của random sample 𝐗
>
>
>
> Thế thì chứng minh như sau: Vì ta đang giả sử Φ' cũng là một UMP level α test, nên theo định nghĩa của UMP level α test, β'(θ) ≥ β''(θ) ∀ θ ∈ Θ0c với β'' là β function của một test bất kì trong level α test class.
>
>
>
> Với việc Θ0c = {θ1} ⇨ cái trên ⇔ β'(θ) ≥ β''(θ) với θ = θ1 ⇔ β'(θ1) ≥ β'' (θ1)
>
>
>
> Trong đó có cả β(θ1), tức là β của Φ, tức là β'(θ1) ≥ β(θ1)
>
>
>
> Mà ta cũng có Φ đang là UMP level α test, nên β(θ1) ≥ β''(θ1) bao gồm cả β' (θ1): β(θ1) ≥ β'(θ1)
>
>
>
> Vậy chúng phải bằng nhau β(θ1) = β'(θ1).
>
>
>
> Rồi, hồi nãy ta đã có kết quả này:
>
>
>
> β(θ1) - β'(θ1) - k\[β(θ0) - β'(θ0)\] ≥ 0 với β' là power của level α test bất kì thì ở đây khi β' đặt cho UMP level α test Φ' thì bất đẳng thức này vẫn đúng.
>
>
>
> Với việc β(θ1) = β'(θ1) bất đẳng thức này trở thành:
>
>
>
> k\[β(θ0) - β'(θ0)\] ≥ 0
>
>
>
> ⇔ \[β(θ0) - β'(θ0)\] ≤ 0
>
>
>
> ⇔ β(θ0) ≤ β'(θ0)
>
>
>
> Và β(θ0) như đã nói nãy giờ, nó là sup\_θ∈Θ0={θ0} β(θ) = α, nên ta có:
>
>
>
> ⇔ α ≤ β'(θ0) (1)
>
>
>
> Tới đây nhìn lại lại việc ta đang giả sử Φ' cũng là một UMP level α test
>
>
>
> thì trước hết nó là một level α test
>
>
>
> ⇨ sup\_θ∈Θ0 β'(θ) (= sup\_θ∈{θ0} β'(θ) = β'(θ0)) ≤ α
>
>
>
> Vậy β'(θ0)) ≤ α (2)
>
>
>
> từ (1) và (2) ⇨ β'(θ0)) = α giúp kết luận:
>
>
>
> Φ' cũng phải là một size α test.
>
>
>
> Và β'(θ0)) = β(θ0))
>
>
>
> cũng như là cái inequality β(θ1) - β'(θ1) - k\[β(θ0) - β'(θ0)\] ≥ 0
>
>
>
> trở thành 0 = 0 tức là vế trái, β(θ1) - β'(θ1) - k\[β(θ0) - β'(θ0)\], = 0
>
>
>
> mà vế trái ta nhớ có xuất thân là ∫ \[Φ(x) - Φ'(x)\]\[f(x|θ1\] - kf(x|θ0)\] dx
>
>
>
> Nên ∫ \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] dx = 0
>
>
>
> Mà \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] ≥ 0
>
>
>
> nên cái tích phân bằng 0 suy ra \[Φ(𝐱) - Φ'(𝐱)\]\[f(𝐱|θ1\] - kf(𝐱|θ0)\] = 0
>
>
>
> ⇔ Φ(𝐱) = Φ'(𝐱) hoặc f(𝐱|θ1\] = kf(𝐱|θ0)
>
>
>
> Vậy Φ(𝐱) = Φ'(𝐱) với mọi 𝐱
>
>
>
> hoặc có thể khác nhau tại những 𝐱 thỏa 𝐱 ∈ {𝐱: f(𝐱|θ1) = kf(𝐱|θ0)}
>
>
>
> Mà cái tập này thực chất là gì: nó là tập các điểm 𝐱 mà tại đó pdf f(𝐱|θ1) = kf(𝐱|θ0), và trong trường hợp đang chứng minh với hàm liên tục thì tập này có xác suất = 0 (là tập A nói đến trong sách). Do đó, kết luận là Φ(x) = Φ' (x) tại mọi x trừ x thuộc tập A là tập có xác suất bằng 0. Thì theo lí thuyết toán học, điều này coi như hai hàm Φ và Φ' là một

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **92/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu biết rất sâu sắc và mạch lạc về bước chứng minh tính duy nhất (uniqueness) của kiểm định UMP trong Bổ đề Neyman-Pearson. Lập luận từ bất đẳng thức đến tích phân bằng 0 được diễn giải trực quan và chính xác.
>
> **🟡 Minor issues**
>
> **1.** *"hoặc có thể khác nhau tại những 𝐱 thỏa 𝐱 ∈ {𝐱: f(𝐱|θ1) = kf(𝐱|θ0)} Mà cái tập này thực chất là gì: nó là tập các điểm 𝐱 mà tại đó pdf f(𝐱|θ1) = kf(𝐱|θ0), và trong trường hợp đang chứng minh với hàm liên tục thì tập này có xác suất = 0 (là tập A nói đến trong sách)."*
>
> Đồng nhất tập A với tập biên {x: f(x|θ1) = k f(x|θ0)} là chưa hoàn toàn chính xác về mặt định nghĩa. Trong bổ đề Neyman-Pearson, điều kiện (8.3.1) vốn dĩ cho phép kiểm định nhận giá trị tùy ý trên biên {f(x|θ1) = k f(x|θ0)}. Tập A ở đây là tập độ đo 0 (xác suất bằng 0) mà tại đó Φ'(x) có thể vi phạm hẳn quy tắc phân định bên ngoài biên (tức là tính chất 'hầu chắc chắn' trong giải tích thực).
>
>
> **✓ Strengths**
> - Giải thích rất rõ ràng lý do β(θ1) = β'(θ1) xuất phát từ định nghĩa UMP của cả hai kiểm định.
> - Biến đổi và kẹp giá trị để suy ra β'(θ0) = α (kiểm định kích thước size α) rất chính xác và logic.
> - Hiểu đúng bản chất tích phân của một hàm không âm bằng 0 thì hàm dưới dấu tích phân phải triệt tiêu hầu khắp nơi.
>
> **💡 Deeper notes**
> - Trong lý thuyết độ đo, việc tích phân ∫ g(x) dx = 0 với g(x) ≥ 0 chỉ suy ra g(x) = 0 hầu khắp nơi (almost everywhere) đối với độ đo Lebesgue/xác suất, do đó sách đưa thêm tập A thỏa ∫_A f(x|θi) dx = 0 để bảo toàn tính chặt chẽ.

<br>

<a id="node-qawk1aq"></a>

###### Corollary 8.3.13 — statement on tests based on sufficient statistics
<sub>Hệ quả 8.3.13 — phát biểu về kiểm định dựa trên thống kê đủ</sub>

<p align="center"><kbd><img src="assets/igl290n2x9g.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu về bổ đề này đại ý như sau, nó kết nối bổ đề Neyman-Pearson với
> sufficiency. Xét bài toán kiểm định giả thuyết như ở theorem trước, tức là ta
> kiểm tra giữa hai giả thuyết đơn giản H0: θ ∈ Θ0 = {θ0} vs H1: θ ∈ Θ0c  =
> {θ1}.
>
>
>
> Và T(𝐗) là sufficient statistic của θ, và g(t|θi) là pdf/pmf của T.
>
>
>
> Bổ đề này nói rằng mọi test dựa vào T với rejection region S sẽ đều là
> UMP level α test, nếu nó thỏa mãn:
>
>
>
> t ∈ S nếu g(t|θ1) > kg(t|θ0) và t ∈ Sc nếu g(t|θ1) < kg(t|θ0)
>
>
>
> và α = P_θ0(T ∈ S)
>
>
>
> Thế thì mình hiểu test dựa vào T là sao?
>
>
>
> Mình hiểu thế này: Như đã biết, test thực chất chỉ là một cái rule, và cái
> rule này dựa vào giá trị có được từ việc áp một một hàm số lên giá trị của
> random sample 𝐗, rồi dùng cái tiêu chí nào đó, để đưa ra quyết định, ví
> dụ như so với một ngưỡng nào đó. Thì apply hàm số lên random sample
> cho ta một statistic, đó chính là test statistic.Và khi đã define ra cái rule, thì
> nó sẽ chia sample space của random sample thành hai phần: Rejection
> region R và complement của nó  Rc. Trong đó R = {x: test statistic khiến H0
> bị reject}.
>
>
>
> Vậy thì ở đây, chỉ đơn giản là cái test statistic đó là một sufficient statistic T
> thôi. và tương tự như test rule sẽ chia sample space ra thành R và Rc, thì
> nó cũng chia sample space của T thành S và Sc, S là tập những giá trị t =
> T(𝐱) của T, khiến cho theo test rule thì H0 bị reject.
>
>
>
> Còn nhớ theorem vừa rồi, nó nói rằng, nếu một test thỏa hai điều kiện: có
> rule tuân theo 8.3.1 và thỏa 8.3.2 = là một size α test thì nó sẽ chính là một
> UMP level α test, và là duy nhất.

**🔗 See also:** [Example 8.3.15 — finding the UMP test for normal means](#node-kd3nfb2)

<br>

<a id="node-de2hwk8"></a>

###### Corollary 8.3.13 — proof using Neyman factorization theorem
<sub>Hệ quả 8.3.13 — chứng minh bằng định lý phân rã Neyman</sub>

<p align="center"><kbd><img src="assets/81j8iq4vong.png" width="80%"></kbd></p>

> [!NOTE]
> Chứng minh đại khái là như vầy: Mình sẽ tìm cách cho thấy test thỏa điều
> kiện của bổ đề này nêu lên cũng sẽ thỏa điều kiện 8.3.1 và 8.3.2, để rồi
> theo bổ đề Neiman-Pearson, cái test này đích thị là một UMP α test.
>
>
>
> Thế thì test này có rule là:
>
>
>
> reject H0, cũng là có rejection region S chứa t khi g(t|θ1) > kg(t|θ0)
>
>
>
> và accept H0, cũng là region region S không chứa t khi g(t|θ1) < kg(t|θ0)
>
>
>
> trong đó như đã nói, g là pdf/pmf của sufficient statistic T.
>
>
>
> Mà trong những chương trước, ta đã biết một theorem gọi là Factorization
> Theorem, nói đại ý là nếu chỉ ra một statistic T có tính chất là pdf của 𝐗
> có thể được factor thành g(T(𝐱)|θ)h(𝐱), tức là tích của một hàm có
> phụ thuộc θ nhưng  chỉ phụ thuộc 𝐱 thông qua T(𝐱) và một hàm không
> âm và không phụ thuộc θ thì khi đó T(𝐗) chính là một sufficient statistic
> (điều kiện cần và đủ)
>
>
>
> Như vậy, ở đây vì T là sufficient statistic, nên kiểu gì cũng chỉ có thể factor
> f(𝐱|θ) thành g(t|θ)h(𝐱), tức là tồn tại hàm h(𝐱) để có cái này
>
>
>
> Vì nó không âm, nên ta có thể nhân h(𝐱) vào hai vế của hai cái điều kiện
> (a1) (a2) để có  cái rule tương đương:
>
>
>
> reject H0, t ∈ S khi g(t|θ1)h(𝐱) > kg(t|θ0)h(𝐱) ⇔ f(𝐱|θ1) > kf(𝐱|θ0)
>
>
>
> và accept H0, t ∈ Sc khi g(t|θ1)h(𝐱) < kg(t|θ0)h(𝐱) ⇔ f(𝐱|θ1) <
> kf(𝐱|θ0)
>
>
>
> thì đây cũng chính là 8.3.1 vì t ∈ S thì cũng là X ∈ R thôi, đều là reject H0
>
>
>
> Tiếp, điều kiện của test này (theo T) cũng có:
>
>
>
> α = P_θ0(T ∈ S)
>
>
>
> Mà P_θ0(T ∈ S) cũng bằng P_θ0(𝐗 ∈ R) vì đã nói trên t ∈ S thì cũng là x ∈ R
>
>
>
> Nên ta cũng có P_θ0(𝐗 ∈ R) = α  → Đây là 8.3.2
>
>
>
> Vậy kết luận test thỏa Neyman-Pearson lemma ⇨ Thỏa điều kiện để nó là
> một unique UMP level α

<br>

<a id="node-u1a707d"></a>

###### Example 8.3.14 — applying Neyman-Pearson lemma to binomial model
<sub>Ví dụ 8.3.14 — áp dụng bổ đề Neyman-Pearson cho mô hình nhị thức</sub>

<p align="center"><kbd><img src="assets/oircqkeh7sa.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, UMP binomial test. Cho X ~ binomial(2, θ) và ta muốn test giữa
> hai giả thuyết H0: θ = 1/2 vs H1: θ = 3/4.
>
>
>
> Có lẽ cần recall lại chút xíu về bổ đề Neyman-Pearson. Nó nói rằng trong bài
> toán hypo testing giữa hai simple hypothesis: H0: θ ∈ Θ0 ={θ0} và H1: θ ∈ Θ0c
> = {θ1}. Nếu ta xét các test có rule như sau:
>
>
>
> reject H0 nếu kf(𝐱|θ0) < f(𝐱|θ1) và accept H0 nếu kf(𝐱|θ0) > f(𝐱|θ1)
>
>
>
> và α = P_θ0(𝐗 ∈ R)
>
>
>
> thì nó chính là UMP level α test độc nhất.
>
>
>
> Vậy thì, mình nên hiểu rằng, thực chất cái bổ đề này đưa ra nhận định về rằng
> khi nào thì ta có một UMP size α test.
>
>
>
> Vậy thì ở đây. θ0 = 1/2, θ1 = 3/4.
>
>
>
> Xem thử f(𝐱|θ) là gì:
>
>
>
> Còn nhớ công thức pmf của binomial (n,p): f(k|n,p) = (n choose k) p^k
> (1-p)^(n-k)
>
>
>
> ⇨ pdf của binomial(2, θ): f(x|θ) = (2 choose x) θ^x (1-θ)^(2-x)
>
>
>
> X ~ binomial(2, θ) thì range of X = {0,1,2}
>
>
>
> f(0|θ1)/f(0|θ0) = (2 choose 0) θ1^0 (1-θ1)^(2-0) / (2 choose 0) θ0^0 (1-θ0)^(2-0)
>
>
>
> = 1 * 1 * (1-θ1)² /  1 * 1 * (1-θ0)² = (1-θ1) / (1-θ0)
>
>
>
> = (1-3/4)² / (1-1/2)² =  (1/4)² / (1/2)² = **1/4**
>
>
>
> f(1|θ1)/f(1|θ0) = (2 choose 1) θ1^1 (1-θ1)^(2-1) / (2 choose 1) θ0^1 (1-θ0)^(2-1)
>
>
>
> = (θ1/θ0) (1-θ1)/(1-θ0) = (3/4 / 1/2) (1 - 3/4) / (1 - 1/2) = (3/2) (1/4) / (1/2) =
> (3/2)(1/2) = **3/4**
>
>
>
> f(2|θ1)/f(2|θ0) = (2 choose 2) θ1² (1-θ1)^(2-2) / (2 choose 2) θ0² (1-θ0)^(2-2)
>
>
>
> = (θ1/θ0)² = (3/4 / 1/2)² = (3/2)² = **9/4**
>
>
>
> ====
>
>
>
> Rồi thế thì,
>
>
>
> Cái ý thứ nhất trong bổ đề thực chất là define cái test rule, cũng chính là tạo ra
> cách chia sample space thành R và Rc
>
>
>
> reject kf0(x|θ0) < f(x|θ1) for some k > 0 ⇔ k < f(x|θ1) / f(x|θ0)
>
>
>
> Mà với x = 0, tỉ số này là **1/4**, x = 1, là **3/4** và x = 2 là **9/4**
>
>
>
> Vậy thì với các giá trị k khác nhau, ta sẽ tạo ra các ngưỡng / các cách chia R,
> Rc khác nhau:
>
>
>
> i) Nếu **k < 1/4**
>
>
>
> ⇨ k < f(x|θ1) / f(x|θ0) **VỚI MỌI x** = 0,1,2
>
>
>
> ⇨ test dùng rule {reject H0 khi k < f(x|θ1) / f(x|θ0)} sẽ reject H0 VỚI MỌI x = 0,
> 1,2
>
>
>
> CŨNG CHÍNH LÀ X ∈ R ∀x=0,1,2
>
>
>
> CŨNG CHÍNH LÀ R = SUPPORT X
>
>
>
> Khi đó, P_θ0(X ∈ R) DĨ NHIÊN LÀ 1
>
>
>
> Kết luận nếu k < 1/4 thì cái test có rule:
>
>
>
> reject H0 nếu k < f(x|θ1) / f(x|θ0) ∀x=1,2,3,
>
>
>
> HOẶC NÓI ĐƠN GIẢN HƠN LÀ
>
>
>
> CÁI TEST MÀ REJECT H0 VỚI MỌI X,
>
>
>
> HAY
>
>
>
> CÁI TEST LUÔN REJECT H0
>
>
>
> sẽ là **UMP LEVEL 1 test.**
>
>
>
> Và có thể thấy, nếu cái test có rule như vậy thì khi H0 đáng ra phải được
> accept (θ ∈ Θ0) thì cái test này chắc chắn sẽ mắc lỗi loại I, hay, xác suất mắc
> lỗi loại I là 100%. Thì nếu soi chiếu với định nghĩa của size α test, là test mà
> sup_θ∈Θ0 P_θ(X ∈ R) = α thì ta sẽ thấy khớp.
>
>
>
> ii) Nếu 1/4 < k < 3/4:
>
>
>
> ⇨ k < f(x|θ1) / f(x|θ0) với mọi x = 1,2
>
>
>
> ⇨ test reject H0 khi k < f(x|θ1) / f(x|θ0) sẽ là test reject H0 KHI X = 1,2
>
>
>
> CŨNG LÀ X ∈ R ∀x=1,2, hay R = {1, 2}
>
>
>
> P_θ0(X ∈ R) = P_θ0(X = 1 or X = 2) = P_θ0(X = 1) + P_θ0(X = 2)
>
>
>
> = (2 choose 1) θ0^1 (1- θ0)^(2-1) + (2 choose 2) θ0² (1-θ0)^(2-2)
>
>
>
> = 2 θ0 (1-θ0) + θ0²
>
>
>
> = 2 (1/2) (1-1/2) + (1/2)²
>
>
>
> = 1/2 + 1/4 = 3/4
>
>
>
> Kết luận, nếu 1/4 < k < 3/4 thì cái test có rule reject H0 nếu x = 1,2 sẽ là 
> **UMP level 3/4 test.**
>
>
>
>
>
>
>
> iii) nếu 3/4 < k < 9/4 thì k < f(x|θ1)/f(x|θ0) sẽ xảy ra khi x = 2 ⇔ X ∈ R khi X = 2
>
>
>
> P_θ0(X ∈ R) = P_θ0(X = 2) = (2 choose 2) θ0² (1- θ0)^(2-2) = 1/4.
>
>
>
> Kết luận, nếu 3/4 < k < 9/4 thì test có rule là reject H0 khi X = 2 sẽ là UMP level
> 1/4 test
>
>
>
> iv) nếu 9/4 < k thì k < f(x|θ1)/f(x|θ0) sẽ không xảy ra với x nào ⇨ X ∈ R = rỗng
>
>
>
> hay nói cách khác, test này luôn accept H0.
>
>
>
> ⇨ P_θ0(X ∈ R) = 0
>
>
>
> Kết luận: nếu 9/4 < k thì test reject H0 "với không có x nào" / cũng là test luôn
> accept H0 ∀x sẽ là UMP level 0 test.
>
>
>
> Và đây là loại test mà khi H0 nên được accept, thì nó chắc chắn sẽ không mắc
> lỗi loại I, hay xác suất mắc lỗi loại I là = 0
>
>
>
> ====
>
>
>
> Nếu k = 3/4 thì k < f(x|θ1) / f(x|θ0) với x = 2, cũng là R = {2}
>
>
>
> P_θ0(X ∈ R) = P_θ0(X = 2) = 1/4
>
>
>
> Tức là k = 3/4 thì test reject H0 khi X = 2 (vì tại X = 2 thì k < tỉ lệ f(x|θ1)/f(x|θ0) =
> 9/4
>
>
>
> Và test cũng sẽ accept H0 tại X = 0 (vì tại X = 0, tỉ lệ này = 1/4 < 3/4)
>
>
>
> Nhưng nếu X = 1 thì ta sẽ **ko biết phải reject hay accept H0** vì tại đó tỉ lệ = 3/4
> không lớn hơn cũng không bé hơn k.
>
>
>
> Nhưng **nếu ta accept H0 khi X = 1**, thì lúc này R = {2} ⇨ ta **vẫn có UMP level
> 1/4 test**
>
>
>
> Nếu r**eject H0 khi X = 1**, thì lúc này R = {1,2} ⇨ **ta sẽ có UMP level 3/4 test.**

<br>

<a id="node-kd3nfb2"></a>

###### Example 8.3.15 — finding the UMP test for normal means
<sub>Ví dụ 8.3.15 — tìm kiểm định UMP cho giá trị trung bình chuẩn</sub>

<p align="center"><kbd><img src="assets/u3m9jgzb22e.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, X1,...Xn là random sample ~ n(θ, σ²) với σ² đã biết.
>
>
>
> Sample mean X̄ là sufficient statist cho θ (cái này những chapter trước đã biết
> rồi)
>
>
>
> Ta mới xét bài toán kiểm tra gỉa thuyết giữa H0: θ = θ0, vs H1: θ = θ1 với θ0 > θ1.
>
>
>
> Dừng lại chút ôn lại bổ đề 8.3.13, đại ý nó nói rằng: cái test có rule như sau:
> reject H0 nếu g(t|θ1) > kg(t|θ0) và accept H0 nếu ngược lại. Và có α = P_θ0(T ∈
> S) thì chính là một UMP level α test.
>
>
>
> Ở đây ta xem thử g(t|θ1)/g(t|θ0) > k sẽ trông như thế nào:
>
>
>
> g(t|θ) là pdf của T, ở đây là T(X) = X̄.
>
>
>
> Ở đây X̄, như đã biết, có distribution là normal(μ, σ²/n), hay  normal(θ, σ²/n)
>
>
>
> ⇨ g(t|θ) = 1/√(2πσ²/n) exp[-(t-θ)²/(2σ²/n)]
>
>
>
> = √n/√(2πσ²) exp[-n(t-θ)²/2σ²]
>
>
>
> ⇨ g(t|θ1) / g(t|θ0)
>
>
>
> = √n/√(2πσ²) exp[-n(t-θ1)²/2σ²] / √n/√(2πσ²) exp[-n(t-θ0)²/2σ²]
>
>
>
> = exp[-n(t-θ1)²/2σ²] / exp[-n(t-θ0)²/2σ²]
>
>
>
> = exp[-n(t-θ1)²/2σ² + n(t-θ0)²/2σ²]
>
>
>
> = exp[-n((t-θ1)² - (t-θ0)²) / 2σ²]
>
>
>
> ⇨ k < g(t|θ1) / g(t|θ0)
>
>
>
> ⇔ k < exp[-n[(t-θ1)² - (t-θ0)²] / 2σ²]
>
>
>
> ⇔ log k < -n((t-θ1)² - (t-θ0)²) / 2σ²
>
>
>
> ⇔ 2σ² log k < -n((t-θ1)² - (t-θ0)²)
>
>
>
> ⇔ 2σ² (log k) / n < -((t-θ1)² - (t-θ0)²)
>
>
>
> ⇔ 2σ² (log k) / n < -(t²+θ1²-2θ1t -(t²+θ0²-2θ0t))
>
>
>
> ⇔ 2σ² (log k) / n < -(t²+θ1²-2θ1t -t²-θ0²+2θ0t)
>
>
>
> ⇔ 2σ² (log k) / n < -t²-θ1²+2θ1t +t²+θ0²-2θ0t
>
>
>
> ⇔ 2σ² (log k) / n < -θ1²+2θ1t+θ0²-2θ0t
>
>
>
> ⇔ 2σ² (log k) / n < θ0²-θ1² + 2θ1t - 2θ0t
>
>
>
> ⇔ 2σ² (log k) / n < θ0²-θ1² + 2t(θ1 - θ0)
>
>
>
> ⇔ 2σ² (log k) / n  - θ0² + θ1² < 2t(θ1 - θ0)
>
>
>
> Vì θ0 > θ1 ⇨ θ1 - θ0 < 0
>
>
>
> .. ⇔ [2σ² (log k) / n  - θ0² + θ1²] / 2(θ1 - θ0) > t
>
>
>
> Hay x̄ < [2σ² (log k) / n  - θ0² + θ1²] / 2(θ1 - θ0) như sách viết.
>
>
>
> Rồi. Thế thì như vậy là sao?
>
>
>
> Trả lời: Như vậy có nghĩa là, cái rule: reject H0 khi kg(t|θ0) < g(t|θ1) hay cũng là
> reject H0 khi k < g(t|θ1) / g(t|θ0) trở thành:
>
>
>
> reject H0 khi x̄ < [2σ² (log k) / n  - θ0² + θ1²] / 2(θ1 - θ0), đặt là c(k) là
> constant có giá trị khác nhay khi k thay đổi
>
>
>
> Và cũng chính là rejection region S = (-inf, c)
>
>
>
> Với k chạy từ 0 → inf thì
>
>
>
> ⇨ log k chạy từ -inf → inf
>
>
>
> ⇨ [2σ² (log k) / n  - θ0² + θ1²] chạy từ -inf → inf
>
>
>
> ⇨ c = [2σ² (log k) / n  - θ0² + θ1²] / 2(θ1 - θ0) chạy từ inf → -inf
>
>
>
> Vậy thì Hệ quả 8.3.13 nói cho ta biết rằng
>
>
>
> cái test reject H0 khi k < g(t|θ1) / g(t|θ0) và accept H1 khi k > g(t|θ1) / g(t|θ0)
>
>
>
> đồng thời với α = P_θ0(T ∈ S) chính là UMP level α test.
>
>
>
> Thì áp dụng vào đây, cái test mà có rule là reject H0 khi X̄ < c và đạt α =
> P_θ0(X̄ < c) cũng sẽ là một UMP level α test.
>
>
>
> Để rồi nếu như ta có α cho trước. Thì ta sẽ tính ra c:
>
>
>
> α = P_θ0(T < c)
>
>
>
> hay P_θ0(T < c) = α với T ~ n(θ0, σ²/n)
>
>
>
> Đến đây lặp lại lập luận:
>
>
>
> T < c ⇔ T - θ0 < c - θ0 ⇔ (T - θ0)/(σ/√n) < (c - θ0)/(σ/√n)
>
>
>
> ⇨ P_θ0(T < c) = P_θ0(Z < (c - θ0)/(σ/√n)) với Z = (T - θ0)/(σ/√n)
>
>
>
> (vì bản chất P_θ0(T < c) chỉ là P({s∈Ω: T(s) < c})
>
>
>
> Mà ta có T < c ⇔ Z = (T - θ0)/(σ/√n) < (c - θ0)/(σ/√n)
>
>
>
> ⇨ T(s) < c ⇔ Z(s) = (T(s) - θ0)/(σ/√n) < (c - θ0)/(σ/√n)
>
>
>
> ⇨  P({s∈Ω: T(s) < c}) =  P({s∈Ω: Z(s) = (T(s) - θ0)/(σ/√n) < (c - θ0)/(σ/√n)})
>
>
>
> = P(Z < (c - θ0)/(σ/√n))
>
>
>
> Rồi, mà T là một n(θ, σ²/n), và và normal là một location scale family có location
> chính là mean, và scale chính là standard deviation.
>
>
>
> Nên theo một theorem đã học ta biết rằng (T - location) / scale = (T - θ)/(σ/√n)
> phải là một random variable thuộc standard member của family. Tức là,
> distribution của Z = (T - θ)/(σ/√n) chính là  thành viên của family ứng với location
> 0, scale 1. Và như đã nói, với normal thì location = mean, scale = std nên ta kết
> luận Z ~ n(0,1)
>
>
>
> Và với Z ~ n(0,1) thì
>
>
>
> P(Z < (c - θ0)/(σ/√n)) = Φ((c - θ0)/(σ/√n))
>
>
>
> Vậy phương trình cần giải là
>
>
>
> P(Z < (c - θ0)/(σ/√n)) = α
>
>
>
> ⇔ (c - θ0)/(σ/√n) = -z_α
>
>
>
> (Đã học cái vụ này z_α là con số mà P(Z > z_α) = α, nói dễ hiểu z_α là con số mà
> phần diện tích bên phải = α
>
>
>
> từ đó nhờ tính đối xứng -z_α là con số mà P(Z < -z_α), tức phần diện tích bên trái
> = α)
>
>
>
> ⇔ c - θ0 = -z_α(σ/√n)
>
>
>
> ⇔ c = -z_α(σ/√n) + θ0. XONG!
>
>
>
> Và có nghĩa là, cái test UMP level α test sẽ là cái mà có rule là reject H0 nếu x̄
> < c  với c = -z_α(σ/√n) + θ0

**🔗 See also:** [Theorem 3.5.6 — statement and proof via variable transformation](./35_location_and_scale_families.md#node-cs2rm3i) · [Corollary 8.3.13 — statement on tests based on sufficient statistics](#node-qawk1aq) · [Theorem 9.3.5 — example: UMA lower bound for normal mean](./93_methods_of_evaluating_interval_estimators.md#node-xumc7wb)

<br>

<a id="node-ibjxbz4"></a>

###### Composite hypotheses — extension beyond simple hypotheses
<sub>Giả thuyết phức hợp — mở rộng ra ngoài giả thuyết đơn</sub>

<p align="center"><kbd><img src="assets/civzfkewmoo.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại ý nói là cái bổ đề Neyman-Pearson chỉ nói về các
> hypothesis đơn giản. Là sao, là vì ta nhớ nó xét bối cảnh ta có H0: θ = θ0
> vs H1: θ = θ1 và hai hypothesis này, gọi là đơn giản, vì subset Θ0 và Θ0c
> chỉ là tập có một phần tử.
>
>
>
> Nhưng thực tế, ta sẽ gặp hypothesis mà state / tuyên bố rằng θ ∈ subset
> có vô số phần tử. Ví dụ H: θ ≥ θ0, hay H: θ < θ0 (H ko ghi 0 hay 1, ám chỉ
> là giả thuyết chung chung). Và đây gọi là **ONE-SIZED HYPOTHESIS.**
>
>
>
> Hoặc là H: θ ≠ θ0, gọi là **TWO-SIZED HYPOTHESIS**.
>
>
>
> Thế thì. Những hypothesis phức tạp này gọi là **COMPOSITE** hypothesis.
>
>
>
> Rồi. Nhớ lại định nghĩa của Uniformly Most Powerful level α test, hay nói
> khái quát hơn là Unform Most Powerful class C test (nôm na là thằng
> mạnh nhất của đám test thuộc lớp C) được định nghĩa là thằng có power
> function β(θ) lớn  hơn mọi powerful β'(θ) của mọi thằng khác trong class
> với mọi θ ∈ Θ0c.
>
>
>
> Nghĩa là, nếu lấy một thằng bất kì trong class C, và gọi power function của
> nó là β'(θ) thì nếu 1 thằng trong class C có β(θ) ≥ β(θ) với mọi θ ∈ Θ0c thì
> nó chính là thằng mạnh nhất.
>
>
>
> Như vậy, đại ý ở đây nói là, với simple hypothesis, Θ0c như đã nói chỉ
> chứa có mỗi một cái à.
>
>
>
> Nên với case này, để chứ minh một test là trùm chỉ việc chứng minh β của
> nó lớn hơn mấy thằng khác tại phần tử θ duy nhất của Θ0c
>
>
>
> Nhưng qua case phức tạp, thì ta phải chứng minh nó lớn hơn β của mấy
> thằng khác **TẠI MỌI θ TRONG Θ0c**. ví dụ, với β(θ) ≥ β'(θ) ∀ θ > θ0
>
>
>
> Do đó, ta sẽ cần một công cụ mới, cho phép deal với bài toán này.

<br>

<a id="node-czw18og"></a>

###### Definition 8.3.16 — definition of monotone likelihood ratio property
<sub>Định nghĩa 8.3.16 — định nghĩa tính chất tỉ số hợp lý đơn điệu</sub>

<p align="center"><kbd><img src="assets/uxcwxihnj6c.png" width="80%"></kbd></p>

> [!NOTE]
> Một định nghĩa quan trọng chuẩn bị mở đường cho theorem tiếp theo.
>
>
>
> Đại khái là định nghiã về một tính chất được gọi là tính đơn điệu của 
> tỉ số likelihood. (monotone likelihood ratio)
>
>
>
> Đó là: Một HỌ CÁC PDF/PMF {g(t|θ): θ ∈ Θ} của một univariate random
> variable T với tham số θ giá trị thực, SẼ ĐƯỢC GỌI LÀ MONOTONE
> LIKELIHOOD RATION nếu như với mọi θ2 > θ1 thì tỉ số giữa:
>
>
>
> g(t|θ2) / g(t|θ1), là một hàm monotone của t trong tập {t: g(t|θ1) > 0 or
> g(t|θ2) > 0}
>
>
>
> Gs nói thêm rằng các họ pdf phổ biến như normal, Poison, Binomial hoặc
> nói chung là họ expontial có dạng khái quát g(t|θ) = h(t)c(θ)exp(w(θ)t) với
> w(θ) là hàm non-decreasing thì đều là có tính chất MLR này
>
>
>
> Nói chung, định nghĩa thì phải nhớ thôi. Không có gì để nói nhiều

<br>

<a id="node-r9it3lg"></a>

###### Theorem 8.3.17 — proof sketch via Neyman-Pearson lemma
<sub>Định lý 8.3.17 — phác thảo chứng minh qua bổ đề Neyman-Pearson</sub>

<p align="center"><kbd><img src="assets/2yj2tu41x9c.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu phần chứng minh ngắn gọn như sau:
>
>
>
> 1) N-P nói: nếu để test: H0: θ = θ0 vs H1: θ = θ1 (θ0 < θ1), mà ta dùng test có
> rule: reject H0 khi f(𝐱|θ1)/f(𝐱|θ0) > k thì nó chính là UMP level α test với α là
> size của cái test đó (ump of it's size)
>
>
>
> 2) Nếu có sufficient statistic T, mà pdf/pmf family {g(t|θ)} của nó MLR
>
>
>
> khi đó, cái test rule f(𝐱|θ1)/f(𝐱|θ0) > k
>
>
>
> theo factorization theorem (do T sufficient), sẽ tương đương
>
>
>
> g(t(𝐱)|θ1)h(𝐱) / g(t(x)|θ0)h(𝐱) > k
>
>
>
> ⇔ g(t|θ1) / g(t|θ0) > k
>
>
>
> Và đây chính là G(t) = L(θ1|t)/L(θ0|t), là hàm likelihood ratio, và chính là cái hàm
> mà giả thiết nói rằng NÓ MONOTONE (khi nói pdf/pmf family của T {g(t|θ): θ ∈ Θ}
> có tính monotone likelihood ratio MLR
>
>
>
> À vậy thì nó monotone thì dĩ nhiên G(t) > k sẽ tương đương t > cái gì đó. (đặt là
> t0)
>
>
>
> vậy:
>
>
>
> ..⇔ t > t0.
>
>
>
> Bởi vậy test rule f(𝐱|θ1)/f(𝐱|θ0) > k  tương đương T > t0
>
>
>
> 3) Rồi, như vậy là, vì N-P nói với bài toán test H0: θ = θ0 vs H1: θ = θ1, thì cái test
> có rule reject f(𝐱|θ1)/f(𝐱|θ0) > k là trùm (UMP of it's size), mà cái rule này y
> hệt cái rule T > t0 hay nói cách khác cái test có rule reject H0 nếu T > t0 cũng là
> cái test y hệt. Vậy ta có thể nói trong bài toán này test reject H0 khi T > t0 là ump
> of it's size.
>
>
>
> (of it size có nghĩa là size của nó bao nhiêu thì nó là UMP trong đám test có level
> = cái size đó, dễ thấy size của nó là α = P_θ0(T > t0))
>
>
>
> 4) Vấn đề là:
>
>
>
> Kết luận test có rule: reject H0 khi T > con số t0 nào đó là ump of it's size của  bài
> toán testing H0: θ = θ0 vs H1: θ = θ1, lại KHÔNG HỀ PHỤ THUỘC θ1, và cả θ0
>
>
>
> Điều này có nghĩa là dù θ1 BẰNG BAO NHIÊU, thì cái test có rule này luôn là
> UMP of it's size.
>
>
>
> và lôi định nghĩa của ump ra: UMP test of class C là test có β(θ) ≥ β'(θ) ∀ θ ∈ Θ0c
>
>
>
> thì ở đây có nghĩa là:
>
>
>
> dù θ1 bằng bao nhiêu, thì β(θ1) của test T's sẽ luôn ≥ β'(θ1) của các test bất kì
> nào khác trong class là các test level α = P_θ0(T > t0)
>
>
>
> Do đó, bây giờ ta xét bài toán test H0: θ = θ0 vs H1: θ0 < θ thì:
>
>
>
> Trong đoạn chứng minh trên, sau khi ta chứng minh voi mọi θ1 > θ0, thì test T đều
> là UMP level α của bài toán H0: θ = θ0 vs H1: θ = θ1, thì tức là nó là cái có power
> mạnh nhất trong tập các test có P_θ0(reject H0) ≤ α.
>
>
>
> Và tập này là tập cố định vì nó  ko phụ thuộc θ1, đặt là tập X Do đó nếu ta xét bài
> toán H0: θ = θ0 vs H1: θ0 < θ thì  khi level level α test của bài toán này, nó cũng
> chính là tập X. Mà trong các test thuộc tập  X, power của test T luôn mạnh hơn
> power của chúng tại mọi θ > θ0. Cho nên mới đủ  cơ sở để dựa theo định nghĩa
> mà nói test T là UMP level α của bài toán này.
>
>
>
> 5) Giờ qua xét bài toán test H0: θ ≤ θ0 vs H1: θ0 < θ.
>
>
>
> Thì nếu xét đám level α CỦA BÀI TOÁN NÀY, thì (α là số cố định P_θ0(T > t0)
>
>
>
> Câu hỏi đầu tiên là test T có thuộc đám level α test của bài toán này không?
>
>
>
> Câu hỏi thứ hai là test T có β mạnh hơn β của các test trong đám này tại mọi điểm
> θ  > θ0 không.
>
>
>
> Trả lời câu đầu: Ta đã đặt α là P_θ0(T > t0). Nhưng để nói test T thuộc tập level α
> test của bài toán này thì phải chứng minh sup_θ≤θ0 P_θ(test T reject H0) ≤ α
>
>
>
> ⇔ sup_θ≤θ0 P_θ(T > t0) ≤ α
>
>
>
> ĐẾN ĐÂY, PHẢI DÙNG TÍNH MLR LẦN THỨ HAI: Đại khái là có thể chứng minh
> nếu có tính MLR thì cái hàm P_θ(T > t0), tức β(θ) cũng là monotone increasing
>
>
>
> Từ đó sup_θ≤θ0 P_θ(T > t0) = P_θ0(T > t0).
>
>
>
> Và với việc α là con số mà ta đặt cho P_θ0(T > t0)
>
>
>
> thì dĩ nhiên ta có: α ≤ α và như vậy TEST T ĐÃ THÕA ĐIỀU KIỆN là một  LEVEL α
> test CỦA BÀI TOÁN NÀY.
>
>
>
> Trả lời câu hỏi thứ hai: Ta sẽ thấy tập level α test của BÀI TOÁN NÀY LÀ CON
> CỦA đám level α CỦA BÀI TOÁN test H0: θ = θ0 vs H1: θ0 < θ. Vì sao?
>
>
>
> Vì định nghĩa của level α test: là test có sup_θ∈Θ0 P_θ(reject H0) ≤ α
>
>
>
> nên tập level α ở bài toán ii) là tập A = {các test có sup_θ≤θ0 P_θ(reject H0) ≤ α
>
>
>
> còn tập level α ở bài toán i) là tập B = {các test có  sup_θ=θ0 P_θ(reject H0) ≤ α}
>
>
>
> xét test u thuộc A ⇨ P_θ(test u reject H0) ≤ α với mọi theta ≤ θ0
>
>
>
> ⇨ P_θ0(test u reject H0) ≤ α ⇨ u thuộc B
>
>
>
> Vậy A ⊂ B nên nếu test T đã mạnh hơn mọi test trong B thì dĩ nhiên nó là cũng
> mạnh hơn mọi test trong A
>
>
>
> ⇨ kết luận trong bài toán ii) test T cũng là UMP of level α = P_θ0(T > t0)
>
>
>
> Chứng minh xong Karlin Rubin

**🔗 See also:** [Example 9.2.5 — UMP test based on sufficient statistic T](./92_methods_of_finding_interval_estimators.md#node-lbufvmo)

<br>

<a id="node-5yjxrsb"></a>

###### Example 8.3.18 — one-sided composite test for normal mean
<sub>Ví dụ 8.3.18 — kiểm định phức hợp một phía cho trung bình chuẩn</sub>

<p align="center"><kbd><img src="assets/h81szfjplz.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này, xét bài toán test giữa hai giả thuyết H'0: θ ≥ θ0 vs H'1: θ <
> θ0 Sử dụng cái test có rule: reject H'0 khi X̄ < - σz_α/√n + θ0.
>
>
>
> Nhớ lại ở example 8.3.15, trong đó ta xét bài toán test giữa H1: θ=θ1vs H0:
> θ=θ0 với θ1 < θ0 và đã đi đến kết luận cái test có rule trên chính là UMP
> level α test.
>
>
>
> Dĩ nhiên, đó là bài toán với các simple hypothesis.
>
>
>
> Rồi, nhớ lại theorem Karlin-Rubin nói gì? Nó nói là nếu ta xét bài toán
> testing giữa hai composite hypothesis: H0: θ ≤ θ0 vs H1: θ0 < θ , và ta có
> một cái test dựa trên (test statistic) T là một sufficient statistic có cái rule có
> dạng là: Reject H0 khi T > t0 với α = P_θ0(T > t0) và hơn nữa, họ pdf của
> nó lại có tính chất monotone likelihood  ratio (MLR). Thì khi đó, theorem
> Karlin-Rubin cho rằng nó đích thị là UMP level α test của bài toán.
>
>
>
> Và tương tự, thì nếu xét test giữa H1: θ < θ0 vs H0: θ0 ≤ θ thì nếu test có
> dạng reject H0 khi T < t0 thì nó chính là UMP level α test với α = P_θ0(T <
> t0)
>
>
>
> À, thế thì, trong ví dụ này, ta đang test giữa H'1: θ < θ0 vs H'0: θ0 ≤ θ khớp
> với case trên. Vậy thử xem cái test dựa vào X̄ có thỏa các điều kiện của
> Karlin-Rubin  để tuyên bố nó là UMP level α không.
>
>
>
> Tiếp theo, liệu cái test này có cái rule là reject H0 khi T < t0 và α = P_θ0(T <
> t0) hay không?
>
>
>
> → Cái test đang xét có rule là: Reject H'0 nếu X̄ < -σz_α / √n + θ0. nên
> -σz_α / √n + θ0  chính là đóng vai t0.
>
>
>
> Tiếp theo, T ở đây là X̄ thì là như đã biết, nó là sufficient statistic. Vậy
> distribution của nó có tính monotone likelihood ratio không. Gs yêu cầu làm
> bài tập, nhưng mình còn nhớ distribution của X̄ là normal(μ, σ²/n), mà
> trong lúc nói về MLR, gs cũng nói các distribution phổ biến như normal,
> poisson, expo đều có tính MLR. Biết vậy đủ rồi.
>
>
>
> Vậy đến đây có thể kết luận test này chính là UMP level α test của bài toán
>
>
>
> với α = P_θ0(T < t0), hay ở đây α = P_θ0(X̄ < -σz_α / √n + θ0)
>
>
>
> Ở đây có sự trùng hợp có thể gây hơi confuse:
>
>
>
> Thật ra ta hỉêu thế này:
>
>
>
> Karma-Rubin nói rằng khi xét bài toán test giữa H1: θ < θ0 vs H0: θ0 ≤ θ0,
> thì test dựa vào sufficient statistic T: reject H0 khi T < t0 và T có pdf có tính
> MRT thì theorem này kết luận nó là UMP level α test, với α = P_θ0(T < t0).
>
>
>
> Thì câu kết luận cũng có thể nói là đây là UMP level γ test với γ = P_θ0(T <
> t0).
>
>
>
> Có nghĩa là, α, γ ở đây chỉ là cái giá trị của P_θ0(T < t0) thôi. Chứ ko phải
> là test phải thỏa điều kiện gì liên quan đến α cả. Chẳng qua là nếu cho 
> trước α thì ta sẽ tính ra t0.
>
>
>
> Hay nói cách khác ta kết luận là đây là UMP level P_θ0(T < t0) test cũng
> được
>
>
>
> Vậy ở đây, cái test đang xét đích thì là UMP level P_θ0(X̄ < -σz_α / √n +
> θ0) test
>
>
>
> Nhưng mà P_θ0(X̄ < -σz_α / √n + θ0), thì để ý trong đó có dính chữ α.
>
>
>
> thì đó cũng là giá trị của cái cái cụm này α = P_θ0(X̄ < -σz_α / √n + θ0)
>
>
>
> Thật vậy:
>
>
>
> Lập luận từ gốc thử cho vui:
>
>
>
> P_θ0(X̄ < -σz_α / √n + θ0) có bản chất là P_θ0({s∈Ω: X̄(s) < -σz_α /
> √n + θ0})
>
>
>
> Xét X̄(s) < -σz_α / √n + θ0
>
>
>
> ⇔ X̄(s) - θ0 < -σz_α / √n
>
>
>
> ⇔ √n(X̄(s) - θ0) < -σz_α
>
>
>
> ⇔ √n(X̄(s) - θ0)/σ < -z_α
>
>
>
> ⇨ P_θ0({s∈Ω: X̄(s) < -σz_α / √n + θ0})
>
>
>
> = P_θ0({s∈Ω: √n(X̄(s) - θ0)/σ < -z_α})
>
>
>
> = P_θ0({s∈Ω: [√n(X̄ - θ0)/σ](s) < -z_α})
>
>
>
> = P_θ0({s∈Ω: [(X̄ - θ0)/(σ/√n)](s) < -z_α})
>
>
>
> = P_θ0({s∈Ω: Z(s) < -z_α}) với Z = (X̄ - θ0)/(σ/√n)
>
>
>
> = P_θ0(Z < -z_α)
>
>
>
> Với X̄ ~ normal(θ, σ²/n) và ở đây đang làm việc với P_θ0(...) tức là ta
> được dùng θ0 cho θ: X̄ ~ normal(θ0, σ²/n) thì theo location scale family
> theorem, Z = (X̄ - θ0) / (σ/√n) sẽ có distribution là standard member của
> family, tức location = 0, scale = 1. Và với normal thì ta biết location cũng là
> mean và scale cũng là standard deviation. Do đó suy ra Z ~ normal(0, 1)
>
>
>
> ⇨ P_θ0(Z < -z_α) chính là diện tích phần bên trái của mốc -z_α, theo định
> nghĩa của z_α thì nó đúng là α.
>
>
>
> Gốc rễ đại khái là cái xác suất này có giá trị chính là diện tích của cái phần
> đồ thị pdf của normal(0,1). Và trong đó, người ta gọi cái mốc mà dựa vào
> đó, phần diện tích bên trái của đồ thị bằng α là -z_α. Cũng như cái mốc mà
> dựa vào đó mà phần diện tích bên phải của đồ thị bằng α là z_α.

<br>

<a id="node-2p2a5ur"></a>

###### Nonexistence of UMP — limitations and restriction to subclasses
<sub>Không tồn tại UMP — giới hạn và việc thu hẹp lớp kiểm định</sub>

<p align="center"><kbd><img src="assets/ng90fhxdx1c.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, đại khái là tác giả nói rằng dù phần lớn các experimenter sẽ đều
> dùng UMP level α test nếu có. (vì nó là cái tốt nhất mà tội gì ko dùng) nhưng
> không phải lúc nào cũng có UMP level α test. Vì có khi tập các level α test
> quá lớn, dẫn đến không có cái nào mà power function của nó lớn hơn power
> function của mọi các khác trong class ở mọi θ ∈ Θ0c.
>
>
>
> Do đó, cách tiếp cận tiếp theo là, ta sẽ tìm / chọn một subset nào đó của level
> α test và đi tìm thằng mạnh nhất trong đó.
>
>
>
> Điều này khiến ta nhớ lại (reminiscent) về chap 7: Nhớ lại lúc đó ta học về
> estimator, với vài loại điển hình như MOM (method of moment estiamator),
> MLE (maximum likelihood estimator), Bayes estimator. Sau đó cũng muốn
> evaluate chúng để tìm ra best estimator.
>
>
>
> Tất nhiên, việc tìm cái tốt nhất bắt đầu bằng việc đưa ra thước đó. Thì  MSE
> là một trong số thước đo đó.
>
>
>
> Còn nhớ MSE của một estimator W(𝐗) là function của θ: define bởi:
>
>
>
> MSE_θ(W(𝐗)) = E_θ[W(𝐗) - θ]²
>
>
>
> Nhớ công thức Var(X) = EX² - (EX)²
>
>
>
> ⇨ Var_θ[W(𝐗) - θ] = E_θ[W(𝐗) - θ]² - [E_θ(W(𝐗) - θ)]²
>
>
>
> ⇔ Var_θ[W(𝐗)] = MSE_θ[W(𝐗)] - [E_θ(W(𝐗) - θ)]²
>
>
>
> ⇔ Var_θ[W(𝐗)] + [E_θ(W(𝐗) - θ)]² = MSE_θ[W(𝐗)]
>
>
>
> ⇔  MSE_θ[W(𝐗)] = Var_θ[W(𝐗)] + [E_θ(W(𝐗) - θ)]²
>
>
>
> Và E_θ(W(𝐗) - θ) chính là định nghĩa của Bias của W(𝐗), là hàm theo θ
> define bởi Bias_θ(W(𝐗)) = E_θ(W(𝐗) - θ)
>
>
>
> Vậy MSE_θ(W(𝐗)) = Var_θ[W(𝐗)] + Bias(W(𝐗))²
>
>
>
> Thế rồi, đại khái là với thước đo MSE này, một estimator tốt thì nó phải có
> variance nhỏ và cả bias nhỏ. Vậy thì việc tìm kiếm trong không gian các
> estimator rất lớn (do estimator được định nghĩa chỉ là any function of sample
> W(𝐗)) sẽ khó tìm ra thằng tốt nhất.
>
>
>
> Do đó, mới dẫn đến cách tiếp cận là: Tìm trong không gian con, các estimator
> có bias = 0, gọi là unbiased estimator. Và tìm cái tốt nhất,trong đó, cũng là cái
> có variance thấp nhất.
>
>
>
> Vậy thì quay lại đây cũng vậy, ta cũng sẽ thu hẹp phạm vi tìm kiếm trong
> subset **CÁC UNBIASED TEST**. Và sẽ cho thấy là có khi cách làm này sẽ
> dẫn đến best test.

**🔗 See also:** [MSE & bias — identity: decomposition of MSE into variance and bias](./73_methods_of_evaluating_estimators.md#node-55e9imf)

<br>

<a id="node-2k0efzk"></a>

###### Example 8.3.19 — setup for two-sided hypothesis testing
<sub>Ví dụ 8.3.19 — thiết lập bài toán kiểm định giả thuyết hai phía</sub>

<p align="center"><kbd><img src="assets/uxtlhwbhmn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9nyzlw2toav.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này thầy Ca sẽ minh họa nhận định là **không phải lúc nào cũng có
> thể tồn tại UMP level α test**. Xét X1,...Xn là iid n(θ, σ²) với σ² đã biết.
> Xem xét test giữa hai hypo: H0: θ = θ0 vs H1: θ ≠ θ0. Cho trước giá trị α,
> thì ông nói **bất kì test nào thỏa P_θ0(reject H0) ≤ α thì đều là level α
> test**.
>
>
>
> Là sao?
>
>
>
> Thì dựa vào **định nghĩa của level α test** thôi. Nhớ lại, một test gọi là
> level α test khi sup_θ∈Θ0 P_θ(𝐗 ∈ R) ≤ α, với β(θ) được define là
> P_θ(𝐗 ∈ R) thì đây cũng là  sup_θ∈Θ0 β(θ) ≤ α. Cái này có ý nghĩa là
> gì? Đó là, khi H0 nên được accept (vì θ  thật sự nằm trong Θ0) thì xác suất
> mắc lỗi loại I (reject  H0) lớn nhất không vượt  quá α (xác suất mắc lỗi loại
> 1, được định nghĩa là P(reject H0) khi mà đáng lí phải accept H0)
>
>
>
> Còn khi test có xác suất mắc lỗi loại I lớn nhất với mọi θ ∈ Θ0 **bằng đúng
> α thì test này gọi là Size α test**. Dĩ nhiên nó **cũng là một level α test**, và
> chính xác hơn thì nó là cái thằng tệ nhất trong đám level α test vì khả năng
> mắc lỗi loại I của nó là cao nhất.
>
>
>
> Cần để ý, vì cái sup. cho nên giả sử test A là một size α test, test B là một
> level α test hay cụ thể B là một level α' test, với α' < α
>
>
>
> thì khi đó cũng không hẳn là xác suất mắc lỗi loại I của test A luôn cao hơn
> của  test B. Mà chỉ có nghĩa là:
>
>
>
> sup_θ∈Θ0 P_θ(Type I error của test A) = α > sup_θ∈Θ0 P_θ(Type I error
> của test B) = α'
>
>
>
> Có nghĩa là có thể với θ nào đó thì  P_θ(Type I error của test A) vẫn có thể
> < P_θ(Type I error của test B) nhưng khi tìm hết trong Θ0 để ra giá trị lớn
> nhất, thì nó lớn hơn.
>
>
>
> ====
>
>
>
> Rồi, quay lại đây, Θ0 chỉ là single point set: {θ0}, nên sup_θ∈Θ0 P_θ(reject
> H0) cũng bằng P_θ0(reject H0). Nên đương nhiên test có P_θ0(reject H0)
> ≤ α chính  là test có sup_θ∈Θ0 P_θ(reject H0) ≤ α, là một level α test.
>
>
>
> ====
>
>
>
> Tiếp, giáo sư nói t**heo phân tích của ví dụ 8.3.18** thì trong mọi test thỏa
> 8.
> 3. 6 (tức là **mọi level α test**) thì cái test có rule sau:
>
>
>
> Reject H0 khi X̄ < -σz_α/√n + θ0
>
>
>
> ..sẽ là cái có **highest possible power at θ1**.
>
>
>
> Là sao nhỉ?
>
>
>
> Là vì từ ví dụ 8.3.18 vừa rồi, với bài toán bài toán H'0: θ ≥ θ0 vs H'1: θ <
> θ0 thì ta đã **dựa vào Karlin - Rubin để nói cái test trên là UMP level α
> test**.
>
>
>
> Mà theo định nghĩa của **UMP class C test**: nếu gọi β là power của UMP
> test, β'  là power của cái test khác bất kì trong class C thì **β(θ) ≥ β'(θ)**
> **tại mọi điểm θ**  ∈ **Θ0c .**
>
>
>
> À vậy thì ở đây θ1 < θ0 **chính là một điểm trong Θ0c** (vì Θ0c là {θ: θ <
> θ0}), và ta đang có cái UMP level α test, nên theo định nghĩa thì β của nó
> tại θ1 phải **lớn hơn β' của mọi cái level α test tại θ1** là đúng rồi.
>
>
>
> -----
>
>
>
> Rồi, thế thì gs mới gọi nó (cái UMP level α test, có cái rule reject H0 khi
> X̄ < ...) là **Test 1**.
>
>
>
> Gs nói tiếp "Hơn nữa, **điều kiện cần** của **N-P lemma** nói rằng **bất kì
> level α test nào khác cũng có power tại θ1 bằng power của Test 1 tại θ1**
> thì **nó cũng phải có cùng rejection region với Test 1** trừ những điểm
> thuộc cái tập A mà xác suất xảy ra bằng 0". Là sao?
>
>
>
> Để trả lời câu hỏi này ta cần **ôn lại bổ đề Neyman - Pearson**: Nó có hai
> điểm đại ý như sau: Xét bài toán kiểm tra giữa hai **simple hypothesis**:
>
>
>
> H0: θ=θ0 vs H1: θ=θ1
>
>
>
> 1) Điều kiện 8.3.1 và 8.3.2 là **điều kiện đủ** để kết luận UMP level α test.
> Tức là nếu một test có rule (cũng là rejection region):
>
>
>
> (8.3.1) Reject H0 khi f(𝐱|θ1) > kf(𝐱|θ0)
>
>
>
> (8.3.2) là một size α test, thể hiện bởi **sup_θ**∈**Θ0={θ0} P_θ(reject H0)**
> = **P_θ0(reject H0) = α** thì ta kết luận nó là **UMP level α test**.
>
>
>
> 2) Ngược lại, nếu như **TỒN TẠI** một cái test thỏa 8.3.1 và 8.3.2 thì khi
> đó.
>
>
>
> **Bất kì cái test là UMP level α test** thì **sẽ đều có size α** (tức là nó là
> một size α test), và sẽ **đều có cái rule 8.3.1
>
>
>
> Điều này có một điểm mình có thể chưa để ý:**
>
>
>
> Theo định nghĩa, UMP level α là cái mà với mọi θ ∈ Θ0c, β(θ) ≥ β'(θ) của
> bất kì thằng test nào khác trong class level α. Mà ở đây Θ0c = {θ1} nên
> thằng UMP level α test là thằng có β(θ1) ≥ β'(θ1) của bất kì thằng nào
> khác.
>
>
>
> Do đó, bổ đề Neyman-Pearson trong ý điều kiện cần thực chất cũng là nói:
> À, giả sử ta đã có một thằng UMP level α, thì **nếu cái test nào đó mà
> power tại θ1 cũng bằng power của thằng UMP level α tại θ1** thì nó
> (**cũng chính là  đang tuyên bố nó là một UMP level α khác**) và như vậy
> thì chắc chắn nó phải có size α và cũng có cái rule 8.3.1, tức là nó cũng
> phải y chang thằng UMP level α kia.
>
>
>
> Nên ở đây, ta nhớ bài toán ban đầu là **kiểm tra giữa H0: θ=θ0 vs H1:
> θ≠θ0**.
>
>
>
> Vốn dĩ là bài toán **composite** hypothesis. Sau đó bằng cách **xét θ1<θ0.**
>  Thì thật ra **ý tác giả là ta chuyển qua xét bài toán simple vs simple**:
>
>
>
> H'0: θ=θ0 vs H'1: θ = θ1.
>
>
>
> Và lập luận rằng, à N-P nói rằng UMP level α phải unique, nên giả sử có
> Test 1 là một cái UMP level α test rồi, mà sau đó lại có thằng test khác
> (Test 1b) có β tại θ1 cũng bằng β tại θ1 của Test 1, mà **điều này thì cũng
> chính là nó đang tuyên bố nó (Test 1b) cũng là UMP level α test** đây, thì
> N-P sẽ **cho ta quyền phán** rằng: **Test 1b cũng phải có chung rule với
> Test 1**, mà chung rule thì tức là **chung rejection region** đó.
>
>
>
> Thế thì nếu quay lại bài toán gốc ta xét Test 1b, và cho rằng nó cũng muốn
> cạnh tranh với Test 1 làm UMP, thì như vậy β1b(θ1) của nó phải bằng
> β1(θ1), mà như trên vừa nói dựa vào N-P trong bài toán simple vs simple
> thì nó phải có chung rule với Test 1. Nên **không thể nào có cái ứng viên
> nào khác Test 1 cho chức UMP của bài toán gốc** vì **nếu xuất hiện một
> cái thì khi xét bài toán simple, ngay lập tức nó đang tự xưng cũng là UMP
> của bài toán đó, thì sẽ bị N-P dập ngay, khẳng định ngay nó không khác gì
> Test 1**.
>
>
>
> Do đó giúp ta hiểu câu sau khi gs nói "**Do đó nếu tồn tại một UMP level α
> test trong bài toán này thì nó phải chính là Test 1**"
>
>
>
> → Câu này **đồng nghĩa**: **ứng cử viên duy nhất cho UMP level α test**
> chỉ có thể là Test 1. Nên phần sau, **nếu ta chứng minh Test 1 không phải
> UMP thì ta sẽ chứng minh xong rằng bài toán này không có UMP level α
> test**.
>
>
>
> Có thể thấy cách làm vừa rồi: Ta mượn điều kiện cần của N-L để khẳng
> định tính unique của UMP level α test trong bài toán simple vs simple. Và
> từ đó giúp khẳng định thằng Test 1 là ứng cử viên duy nhất cho UMP của
> bài toán composite gốc.
>
>
>
> ====
>
>
>
> Xét Test 2 có rule: reject H0 nếu X̄ > σz_α/√n + θ0. Gs nói nó **cũng là
> level α test**. Vì sao?
>
>
>
> → Thử xem P_θ0(𝐗 ∈ R) có ≤ α không (theo định nghĩa của level α test)
>
>
>
> Và Test 2 cũng là test dựa trên sufficient statistic:
>
>
>
> P_θ0(𝐗 ∈ R) = P_θ0(T ∈ S) = P_θ0(X̄ > σz_α/√n + θ0)
>
>
>
> = P_θ0(√n(X̄ - θ0)/σ > z_α)
>
>
>
> = P_θ0(Z > z_α) với X = √n(X̄ - θ0)/σ, như đã biết, ~normal(0,1)
>
>
>
> = α. 
>
>
>
> ⇨ Test 2 là Size α test, đương nhiên cũng là level α test
>
>
>
> Gọi βi là power của Test i, ta tính power của Test 2 tại θ2:
>
>
>
> β2(θ2) = P_θ2(X̄ > σ z_α / √n + θ0)
>
>
>
> = P_θ2(X̄ - θ2 > σ z_α / √n + θ0 - θ2)
>
>
>
> = P_θ2((X̄ - θ2) / (σ/√n) > (σ z_α / √n + θ0 - θ2) / (σ/√n))
>
>
>
> = P_θ2((X̄ - θ2) / (σ/√n) > (σ z_α / √n) / (σ/√n) + (θ0 - θ2) / (σ/√n)))
>
>
>
> = P_θ2((X̄ - θ2) / (σ/√n) > z_α + (θ0 - θ2) / (σ/√n)))
>
>
>
> = P(Z > z_α + (θ0 - θ2) / (σ/√n)))
>
>
>
> Như đã biết, với việc đang xét θ = θ2, thì (X̄ - θ2) / (σ/√n) chính là một
> standard normal Z. Nếu không hiểu có thể hiểu vầy:
>
>
>
> X̄ là sample mean của random sample X1,...Xn ~ n(θ, σ²). Ta đã
> chứng minh X̄ sẽ có distribution là n(θ, σ²/n). Và theo normal là một
> thành viên thuộc location scale distribution, với sự đặc biệt là mean θ
> cũng là location và std σ cũng là scale. Rồi, theo một theorem ta biết (X̄
> \- location) / scale, tức (X̄ - θ) / (σ/√n) sẽ chính là một rv của standard
> member, có location 0, scale 1, đồng nghĩa với normal, thì nó chính là
> normal mean 0, variance 1, tức normal(0,1). Thế thì ở đây ta đang tính
> P_θ2((X̄ - θ2 / ....) thì thật ra có nghĩa là ta đang tính P_θ((X̄ - θ) / ....
> ) |θ=θ2
>
>
>
> = P_θ((X̄ - θ) / (σ/√n) > z_α + (θ0 - θ) / (σ/√n))) | θ = θ2
>
>
>
> Khi đó bên trong (X̄ - θ) / (σ/√n), như trên vừa nói, là một standard
> normal rv Z thôi:
>
>
>
> .. = P(Z > z_α + (θ0 - θ) / (σ/√n))) | θ = θ2
>
>
>
> Và vì đang evaluate tại θ2 nên thế θ2 vô, và không còn "_θ" chỗ P_θ(..)
> nữa:
>
>
>
> .. = P(Z > z_α + (θ0 - θ2) / (σ/√n)))
>
>
>
> Tới đây, cái này là diện tích phần đồ thị của pdf hàm n(0,1) ở bên phải mốc
> c = z_α + (θ0 - θ2) / (σ/√n))
>
>
>
> mà θ0 < θ2 ⇨ (θ0 - θ2) / (σ/√n) < 0. Vậy bỏ cái này đi để chỉ còn z_α thì
> tức là ta dịch cái ngưỡng tăng lên về bên phải
>
>
>
> Điều này đồng nghĩa thu nhỏ diện tích vùng bên phải cái ngưỡng lại
>
>
>
> Vậy P(Z > z_α + (θ0 - θ2) / (σ/√n))) > P(Z > z_α)
>
>
>
> Tiếp, xét cái này: P_θ(Z > z_α), do tính đối xứng, nó chính là P_θ(Z < -z_α)
>
>
>
> P(Z > z_α) = P_θ(Z < -z_α)
>
>
>
> Lập luận tương tự, vì (θ0 - θ2) / (σ/√n) < 0, nên nếu cộng thêm vào cái này,
> thì tức là ta đang đẩy cái ngưỡng về phái trái → làm thu hẹp diện tích
>
>
>
> ⇨ P_θ(Z < -z_α) > P_θ(Z < -z_α + (θ0 - θ2) / (σ/√n) < 0)
>
>
>
> Bung Z ra lại thành X̄ - θ / (σ/√n), thêm lại "_θ" chỗ P_θ(..)
>
>
>
> P(Z < -z_α + (θ0 - θ2) / (σ/√n) < 0)
>
>
>
> = P_θ([X̄ - θ / (σ/√n)] < -z_α + (θ0 - θ2) / (σ/√n) < 0))|θ=θ2
>
>
>
> = P_θ([X̄ - θ / (σ/√n)] < -z_α + (θ0 - θ2) / (σ/√n) < 0)))|θ=θ2
>
>
>
> = P_θ2(X̄ < - σ z_α / √n  + θ0)
>
>
>
> Và cái này chính là = P_θ2(reject H0 của Test 1) hay β tại θ2 của Test 1
>
>
>
> với việc gọi βi là power function của Test i
>
>
>
> thì đây là = β1(θ2).
>
>
>
> Tới đây viết lại để thấy ta đang có gì, một chuỗi ">", "=" nãy giờ chính là:
>
>
>
> β2(θ2) > β1(θ2).
>
>
>
> À, như vậy là **TEST 2 LẠI CÓ POWER LỚN HƠN TEST 1 TẠI MỘT
> ĐIỂM θ2 THUỘC Θ0c!**
>
>
>
> NHƯ VẬY **ĐỦ KẾT LUẬN TEST 1 KHÔNG PHẢI LÀ UMP LEVEL α
> TEST.** 
>
>
>
> **SUY RA BÀI TOÁN NÀY KHÔNG CÓ UMP LEVEL α TEST.**

<br>

<a id="node-66jeahy"></a>

###### Example 8.3.19 — proving no UMP level α test exists
<sub>Ví dụ 8.3.19 — chứng minh không tồn tại kiểm định UMP mức α</sub>

<p align="center"><kbd><img src="assets/ndqrlln8b1.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/s33j30imc2h.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ôn lại tí xíu ví dụ trước, trong bài toán H0:θ∈{θ0} vs H1:θ≠θ0. Gs đã
> dẫn dắt chúng ta chứng minh bài toán này không có UMP level α test. Lướt
> sơ lại cách làm của ông: Ông xét bài toán simple vs simple H'0:θ=θ1 vs H'
> 1:θ=θ0 với θ1 < θ0, trong bài toán này, dựa vào ví dụ trước đó, ta đã biết
> UMP level α test là Test 1: Reject H0 khi X̄ < -σz_α/√n + θ0.
>
>
>
> Rồi ta mới lập luận rằng giả sử có Test 1b cũng muốn làm ứng viên cho
> UMP của bài toán composite gốc, thì dĩ nhiên nó phải thỏa a) cũng là level α
> test và b) có β1b(θ) không kém hơn β1(θ) với mọi θ∈Θ0c={θ:θ≠θ0}. Và như
> vậy với θ1 < θ0 (tức là thuộc Θ0c) thì β1b(θ1) phải bằng β1(θ1). Nhưng mà
> nếu vậy, thì khi soi chiếu theo bài toán simple vs simple: H'0:θ=θ1 vs H'
> 1:θ=θ0 mà thằng Test 1 đang làm UMP, thì nếu cho Test 1b tham gia, thì với
> việc nó có β1b(θ1) = β1(θ1), thì cũng chính là nó đang tuyên bố mình cũng
> là UMP level α test. Lúc này bổ đề Neyman-Pearson ngay lập tức phán
> quyết rằng cái rule của Test 1b phải bằng y chang rule của Test 1 → Chúng
> là một. Và như vậy sẽ chẳng có ứng viên nào khác cho chức UMP của bài
> toán gốc composite cả. Để rồi sau đó ta xét Test 2, và chứng minh rằng tại
> một giá trị θ∈Θ0c thì β2 của Test 2 lớn hơn β1 của Test 1. Suy ra cái thằng
> ứng cử viên duy nhất này không phải là UMP, vậy bài toán không có UMP
> level α test.
>
>
>
> Rồi, thế thì cũng không khó để thấy Test 1, là thằng size α test có β1 mạnh 
> nhất trong nửa đầu của Θ0c: θ < θ0. Vì sao?
>
>
>
> Vì nó là UMP level α của MỌI bài toán simple vs simple H'0:θ=θ1 vs H'1:θ=θ0
> trong đó θ1 < θ0. Nên dĩ nhiên với mọi θ1 < θ0 thì β1(θ1) ≥ βi(θ1) của mọi
> thằng βi khác trong class level α. 
>
>
>
> Và tương tự Test 2, cũng là size α test có β2 mạnh nhất trong nửa sau
> của Θ0c: θ0 < θ. Vì cũng dễ chứng minh (dựa vào Karlin-Rubin) để cho thấy
> nó là UMP level α của MỌI bài toán simple vs simple H'0:θ=θ0 vs H'1:θ=θ2
> trong đó θ2 > θ0. Nên dĩ nhiên với mọi θ < θ2 thì β2(θ2) ≥ βi(θ2) của mọi 
> thằng βi khác trong class level α. 
>
>
>
> Do đó trong nửa đầu của Θ0c: θ<θ0, đồ thị β1 là cao nhất. Và trong nửa 
> sau của Θ0c: θ0<θ thì đồ thị của β2 là cao nhất.
>
>
>
> Nhưng vì sao qua bên nửa sau thì β1 thấp tè vậy? Thật ra ta có thể không
> cần quan tâm, mà chỉ cần biết bên nửa đó β2 mới là trùm. Và ngược lại qua
> nửa đầu thì β2 thấp tè, β1 mới là trùm.
>
>
>
> Thế rồi, xét β3 có rule: reject H0 khi X̄ > σz_α/2/√n + θ0 hoặc 
> X̄ < σz_α/2/√n + θ0, đồ thị của nó là chữ U nét đứt, nằm thấp hơn đồ thị
> của β1 và β2 một chút. Nhưng bù lại: cả hai nửa của Θ0c, thì nó đều cao.
> Như vậy, tuy nó ko phải là UMP level α của bài toán composite, nhưng nó có
> thể coi là một test khá tốt.
>
>
>
> Như vậy: β1 làm tốt trong việc Accept H1 (reject H0) khi thật sự θ < θ0
> nhưng rất tệ trong việc Accept H1 khi θ > θ0
>
>
>
> và β2 làm tốt trong việc Accept H1 khi thật sự θ0 < θ0 nhưng rất tệ trong việc
> này khi θ < θ0
>
>
>
> Thì β3 là tốt trong cả hai case θ < θ0 or θ0 < θ
>
>
>
>  Cuối cùng, size của β cũng là α . Cái này dễ thấy thôi, xét 
>
>
>
> sup_{θ∈Θ0} P_θ(reject H0) 
>
>
>
> = sup_{θ∈{θ0}} P_θ(reject H0) 
>
>
>
> = P_θ0(reject H0) 
>
>
>
> = P_θ0(X̄ > σz_α/2/√n + θ0 or X̄ < -σz_α/2/√n + θ0)
>
>
>
> = P_θ0(√n(X̄ - θ0)/σ > z_α/2 or √n(X̄ - θ0)/σ < -z_α/2)
>
>
>
> = P(Z > z_α/2 or Z < -z_α/2) với Z ~ n(0,1)
>
>
>
> = P(Z > z_α/2) + P(Z < -z_α/2) (axiom 2)
>
>
>
> = α/2 + α/2 = α

**🔗 See also:** [Unbiased confidence sets — example for normal mean](./93_methods_of_evaluating_interval_estimators.md#node-d8pc9jk)

<br>

<a id="node-ajkikjr"></a>

###### UIT and IUT sizes — motivation for bounding sizes
<sub>Kích thước UIT và IUT — động lực tìm chặn trên cho kích thước</sub>

<p align="center"><kbd><img src="assets/34irc6lwbvs.png" width="80%"></kbd></p>

> [!NOTE]
> Qua phần này, mở đầu gs nói đại khái là nhờ việc xây dựng đơn giản nên
> size của union-intersection và intersection-union test thường được chặn
> trên bởi size của các test khác. Điều này sẽ hữu ích khi ta cần một level α
> test. Tuy  nhiên việc tính size của UIT hay IUT quá khó. Trong phần này ta
> sẽ thảo luận về những cái chặn trên này.
>
>
>
> Ôn lại chút về UIT và IUT.
>
>
>
> Union-Intersection Test (UIT) là sao?
>
>
>
> Đó là khi ta có bối cảnh một bài toán hypothesis testing gốc: H0: θ∈Θ0 vs
> H1: θ∈Θ0c có đặc điểm là Θ0 = ∩{γ∈Γ} Θγ. Và với mỗi γ ta có bài toán con:
> Test giữa H0γ: θ∈Θγ vs H1γ: θ∈Θγc bằng test có rule: Reject H0γ nếu
> T_γ(𝐗) ∈ R_γ
>
>
>
> Khi đó, ta có thể có một test của bài toán gốc tạo bởi các test của bài toán
> con.
>
>
>
> Reject H0 khi T_γ(𝐗) ∈ R_γ for some γ.
>
>
>
> Tức là khi một trong các bài toán con có kết luận reject H0: θ không thuộc
> Θγ thì cũng đồng nghĩa rằng ta đã kết luận θ không thuộc Θ0. 
>
>
>
> Đây chính là một test có tên là Intersection-Union Test
>
>
>
> Cũng là rejection region của bài toán gốc sẽ là U{γ∈Γ} R_γ
>
>
>
> Còn Intersection-Union Test (UIT):
>
>
>
> Khi bối cảnh Θ = U{γ∈Γ} Θγ. Và với mỗi γ ta có bài toán con:  Test giữa
> H0γ: θ∈Θγ vs H1γ: θ∈Θγc bằng test có rule: Reject H0γ nếu T_γ(X) ∈ R_γ
>
>
>
> Thì test rule của bài toán gốc:
>
>
>
> Reject H0 khi T_γ(𝐗) ∈ R for all γ
>
>
>
> Tức là khi tất cả các bài toán con đều có kết luận reject H0: θ kkhông thuộc
> Θ γ  thì chính là lúc ta kết luận θ không thuộc Θ0
>
>
>
> ⇨ Rejection region: ∩{γ∈Γ} R_γ
>
>
>
> ====
>
>
>
> Tiếp, sắp tới sẽ nhắc đến LRT, nên ôn lại luôn:
>
>
>
> LRT là một loại test (mà test thì chỉ là cái rule, dùng một hàm nào đó áp lên
> sample và áp cái rule đó vô để mà ra kết luận reject hay không reject H0 thế 
> thôi), sử dụng test statistic là hàm likelihood ratio:
>
>
>
> λ(𝐗) = sup_θ∈Θ0 L(θ|𝐗) / sup_θ∈Θ L(θ|𝐗), cũng là tỉ số giữa restricted on Θ0
> maximum likelihood và unrestricted / real maximum likelihood.
>
>
>
> Và cái rule của LRT là: reject H0 nếu λ(𝐗) < c với c là ngưỡng nào đó từ 0 đến 1
>
>
>
> Đây chính là một test có tên là Union-Intersection Test

<br>

<a id="node-oaiy187"></a>

###### Theorem 8.3.21 — rejection region of UIT based on LRTs
<sub>Định lý 8.3.21 — miền bác bỏ của UIT xây dựng từ LRT</sub>

<p align="center"><kbd><img src="assets/rpzqj7jbljp.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bv08qlim645.png" width="80%"></kbd></p>

> [!NOTE]
> Qua theorem 8.3.21. Nói rằng, xét bài toán hypo test giữa H0: θ∈Θ0 vs  H1:
> θ∈Θ0c với Θ0 = ∩{γ∈Γ} Θγ. Đặt T(𝐱) = inf_{γ∈Γ} λ_γ(𝐱) và xây dựng
> một UIT (Union-Intersection Test) có rejection region:
>
>
>
> R = {𝐱: λγ(𝐱) < c for some γ ∈ Γ} = {𝐱: T(𝐱) < c}
>
>
>
> Dừng lại chút, để hiểu vì sao ta có R trên:
>
>
>
> Như đã ôn lại ở note trước, với việc ta có các test của các bài toán test con
> H0γ: θ∈Θγ vs H1γ: θ ∈ Θγc với rejection region Rγ, hay {x: Tγ(x) ∈ Rγ} thì ta
> có thể xây dựng test rule cho bài toán H0: θ∈Θ0 vs H1: θ∈Θ0c với
> Θ0=∩{γ∈Γ} Θγ như sau: reject H0 khi reject H0γ for some γ, cũng đồng
> nghĩa là rejection region là U{γ} Rγ.
>
>
>
> Thế thì ở đây, các test cho bài toán con là: reject H0γ nếu λγ(𝐱) < c, cũng
> dẫn đến Rγ là {x: λγ(𝐱) < c}.
>
>
>
> ⇨ UIT test sẽ có rule là: reject H0 nếu λγ(𝐱) < c for some γ ∈ Γ. Thế thì
> nếu đặt T(𝐱) = inf_γ λγ(𝐱), tức là **cái nhỏ nhất** trong đám λγ(𝐱) thì
> khi tồn tại  một thằng nào đó nhỏ hơn c thì T(𝐱) đương nhiên cũng < c
>
>
>
> Cho nên dĩ nhiên cái rule trên cũng tương đương: reject H0 nếu T(𝐱) < c
>
>
>
> Và rejection region {𝐱: λ(𝐱) < c for some γ ∈ Γ } tương đương tập {𝐱:
> T(𝐱) < c}
>
>
>
> ====
>
>
>
> Rồi, vậy theorem này nói gì: Cho một LRT test bình thường với test statistic
> λ(𝐗)
>
>
>
> a) T(𝐱) > λ(𝐱) với mọi 𝐱
>
>
>
> Chứng minh ý này cũng không khó, lập luận như sau:
>
>
>
> Đầu tiên T(𝐱) là inf_γ∈Γ λγ(𝐱), vậy nếu chứng minh mọi λγ(𝐱) đều
> lớn hơn λ(𝐱) thì ta sẽ suy ra T(𝐱) > λ(𝐱).
>
>
>
> λγ(𝐱) là gì: nó là sup_θ∈Θγ L(θ|𝐱) / sup_θ∈Θ L(θ|𝐱)
>
>
>
> còn λ(𝐱)? → nó là  sup_θ∈Θ0 L(θ|𝐱) / sup_θ∈Θ L(θ|𝐱)
>
>
>
> Hai thằng khác nhau chỗ nào? → Khác nhau cái tử số, cụ thể hơn là không
> gian mà ta tìm kiếp θ để maximize cái likelihood.
>
>
>
> Thế thì, với λ(𝐱) thì không gian đó là Θ0. còn với λγ thì không gian đó là
> Θγ Và ta lại có Θ0 = ∩{γ∈Γ} Θγ thì có nghĩa là Θ0 LÀ TẬP CON CỦA Θγ.
>
>
>
> Do đó, lẽ dĩ nhiên khi tìm trong không gian lớn Θγ, kết quả ít nhất phải bằng
> hoặc hơn không gian nhỏ Θ0.
>
>
>
> Do đó tử số của λγ phải lớn hơn hoặc bằng tử số của λ
>
>
>
> ⇨ λγ(𝐱) ≥ λ(𝐱) ⇨ inf_γ∈Γ λγ(𝐱) > λ(𝐱) ⇔ T(𝐱) ≥ λ(𝐱) ∀**x
>
>
>
> Vì sao điều này đúng với mọi x? Là vì lập luận trên hoàn toàn không phụ
> thuộc x, nên x bằng bao nhiêu nó cũng phải đúng.
>
>
>
> →** Chứng minh xong a
>
>
>
> b) βT(θ) và βλ(θ) là power functions của các test dựa trên T và λ, thì khi đó
> βT(θ) ≤ βλ(θ) với mọi θ ∈ Θ
>
>
>
> Chứng minh: nhờ a) ta có T(𝐱) ≥ λ(𝐱) ∀𝐱
>
>
>
> Nên nếu T(𝐱) < c ⇨ λ(𝐱) cũng phải < c
>
>
>
> Rồi, dĩ nhiên dễ thấy chúng là rejection region của test T và test λ (ý là test
> reject H0 nếu T < c, và test reject H0 nếu λ < c)
>
>
>
> Thế thì nhớ lại power function β của một test được định nghĩa là β(θ) =
> P_θ(𝐗 ∈ R) để rồi nếu θ ∈ Θ0 (tức là H0 nên được accept) thì β(θ) chính
> là xác suất test reject H0, nên cũng là xác suất mắc Type I error. Còn khi θ ∈
> Θ0c (tức H1 nên được accept) thì β(θ) chính là xác suất test reject H0 /
> accept H1, nên cũng là xác suất làm đúng.
>
>
>
> Vậy βT(θ) = P_θ(𝐗 ∈ {𝐱: T(𝐱) < c}), cách viết khác P_θ(T(𝐗) < c)
>
>
>
> và βλ(θ) = P_θ(𝐗 ∈ {𝐱: λ(𝐱) < c}) = P_θ(λ(𝐗) < c)
>
>
>
> Vậy ta cần chứng minh P_θ(T(𝐗) < c) ≤ P_θ(λ(𝐗) < c)
>
>
>
> Xét P_θ(T(𝐗) < c), theo lí thuyết xác suất thì về bản chất, nó chỉ là P_θ({s
> ∈ Ω: T(𝐗){s} < c})
>
>
>
> Xét s' ∈ {s ∈ Ω: T(𝐗){s} < c}, ta có T(𝐗){s'} < c
>
>
>
> Mà λ(𝐱) ≤ T(𝐱) ∀**x ⇨** T(𝐗){s'} < c ⇨ λ(𝐗){s'} < c
>
>
>
> Từ đó suy ra s' cũng thuộc {s ∈ Ω: λ(𝐗){s} < c}
>
>
>
> Như vậy {s ∈ Ω: T(𝐗){s} < c} ⊂ {s ∈ Ω: λ(𝐗){s} < c}
>
>
>
> Và theo lý thuyết tập hợp: nếu A ⊂ B thì P(A) ≤ P(B)
>
>
>
> Vậy P_θ({s ∈ Ω: T(𝐗){s} < c}) ≤ P_θ({s ∈ Ω: λ(𝐗){s} < c})
>
>
>
> hay P_θ(T(𝐗) < c) ≤ P_θ(λ(𝐗) < c)
>
>
>
> chính là βT(θ) ≤ βλ(θ) → Chứng minh xong b)
>
>
>
> ====
>
>
>
> c) Ý cuối cùng của theorem nói nếu LRT là một leval α test thì UIT cũng vậy
>
>
>
> Chứng minh: Nếu LRT là level α test, theo định nghĩa tức là ta có:
>
>
>
> sup_θ∈Θ0 P(reject H0) ≤ α
>
>
>
> ⇔ sup_θ∈Θ0 P(λ(𝐗) ≤ c) ≤ α
>
>
>
> Mà từ b) ta đã có  P_θ(T(𝐗) < c) ≤ P_θ(λ(𝐗) < c) đúng với mọi θ
>
>
>
> ⇨ sup_θ∈Θ0 P_θ(T(𝐗) < c) ≤ sup_θ∈Θ0 P_θ(λ(𝐗) < c)
>
>
>
> Và như vậy ta có:
>
>
>
> sup_θ∈Θ0 P_θ(T(𝐗) < c) ≤ sup_θ∈Θ0 P_θ(λ(𝐗) < c) ≤ α
>
>
>
> ⇨ sup_θ∈Θ0 P_θ(T(𝐗) < c) ≤ α
>
>
>
> Kết quả này đủ kết luận test có rule reject H0 nếu T(𝐗) < c chính là level α
> test

**🔗 See also:** [Definition 8.2.1 — definition](./82_method_of_finding_tests.md#node-b3cjkf1)

<br>

<a id="node-27dn67w"></a>

###### Example 8.3.22 — equivalence of two one-sided t-tests to LRT
<sub>Ví dụ 8.3.22 — sự tương đương giữa hai t-test một phía và LRT</sub>

<p align="center"><kbd><img src="assets/rssyqb7qnl.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng xem ý nào là sao. Ví dụ này gs nói trong một số tình huống T(𝐱) = λ(𝐱) 
> khi đó UIT được xây dựng từ các LRTs đơn lẻ sẽ y như cái LRT tổng quát. 
>
>
>
> Và trong ví dụ 8.2.8 (Xem lại theo link) mình đã hiểu cái ý mà ở đây gs nhắc lại:
>
> "khi đi đó UIT sẽ được xây dựng từ 2 cái one-sided t tests sẽ tương đương với
> một cái two-sided LRT"
>
>
>
> Xem phần note của ví dụ 8.3.28, mình đã tự tay xây dựng two-side LRT

**🔗 See also:** [Example 8.2.8 — one-sided component test](./82_method_of_finding_tests.md#node-ouhenhy) · [Example 8.3.28 — computing two-sided p-value for normal mean](#node-yn1ggv1)

<br>

<a id="node-ie7qjx1"></a>

###### Theorem 8.3.21 — comparing power of LRT and UIT
<sub>Định lý 8.3.21 — so sánh hàm lực giữa LRT và UIT</sub>

<p align="center"><kbd><img src="assets/mank77sms4s.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này dễ hiểu thôi, trong Theorem 8.3.21 vừa rồi ta vừa chứng minh, ý
> b) của nó nói là nếu gọi βT và βλ là power function của cái test dựa trên T
> (mà trong bối cảnh nãy giờ, là cái UIT, Union Intersection Test) và power
> của LRT (Likelihood Ratio Test) thì với mọi θ ∈ Θ: βT(θ) ≤ βλ(θ), nên gs mới
> nói LRT uniformly more powerful hơn UIT (vì nó mạnh hơn ở mọi θ ∈ Θ).
> Vậy thì vì sao ta lại không dùng LRT mà lại phải nhắc đến UIT làm gì.
>
>
>
> Câu trả lời đơn giản, và cũng dể hiểu là: Mình đã biết power function β(θ),
> define bởi P_θ(X ∈ R) hay P_θ(reject H0) sẽ mang hai ý nghĩa khác nhau
> tùy theo θ  thật sự nằm đâu (trong Θ0 hay Θ0c):
>
>
>
> Nếu θ ∈ Θ0 thì P_θ(reject H0) chính là Xác suất mắc Type I Error.
>
>
>
> Nếu θ ∈ Θ0c thì P_θ(reject H0) chính là xác suất làm đúng (accept H1, vì
> thật sự H1 nên được accept). Cũng là 1 - Xác suất mắc lỗi loại II
>
>
>
> Vậy thì chuyện β của LRT mạnh hơn UIT chỉ có ích trong khi H1 nên được
> accept khi đó, LRT có xác suất làm đúng cao hơn (Xác suất lỗi loại II thấp
> hơn)
>
>
>
> Chứ đổi lại, khi H0 nên được accept thì UIT sẽ có xác suất mắc lỗi loại I sẽ
> thấp hơn.
>
>
>
> Một lợi ích khác, là khi dùng LRT, nếu kết luận là reject H0 (tức λ(𝐱) < c, thì 
> dựa vào đó, ta chỉ biết vậy
>
>
>
> Trong khi đó, nếu dùng UIT, nếu nó kết luận reject H0, thì ta có thể đi sâu
> hơn để xem thử cái H0γ nào bị reject, từ đó RÕ RÀNG LÀ GIÚP CÓ THÊM 
> THÔNG TIN

<br>

<a id="node-ao26tgd"></a>

###### Theorem 8.3.23 — statement and proof of level upper bound
<sub>Định lý 8.3.23 — phát biểu và chứng minh chặn trên mức IUT</sub>

<p align="center"><kbd><img src="assets/im465bxwzs.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là một theorem nói về size của IUT: Nếu gọi α_γ là size của các test 
> của H0γ với rejection region Rγ. Khi đó IUT có reject region R = ∩{γ∈Γ} R_γ 
> sẽ là một level alpha test với α = sup_{γ∈Γ} α_γ. Tức IUT sẽ có level bằng giá 
> trị lớn nhất của các α_γ.
>
>
>
> Chứng minh cũng dễ hiểu:
>
>
>
> Theo định nghĩa của level α test là test có sup_θ∈Θ0 P_θ(𝐗 ∈ R) ≤ α. Vậy để
> chứng minh theorem này ta sẽ chứng minh sup_θ∈Θ0 P_θ(𝐗 ∈ R) ≤ sup_γ {αγ} 
>
>
>
> Cũng là chứng minh P_θ(𝐗 ∈ R) ≤ sup_γ {αγ} 
>
>
>
> Xét P_θ(𝐗 ∈ R), với R của IUT: R = ∩γ Rγ 
>
>
>
> P_θ(𝐗 ∈ R) = P_θ(𝐗 ∈ ∩γ Rγ)
>
>
>
> mà cái này về bản chất là P_θ({s ∈ Ω: 𝐗(s) ∈ ∩γ Rγ})
>
>
>
> Xét event X(**s**) ∈ ∩γ Rγ thì đương nhiên suy ra X(**s**) ∈ Rγ ∀γ 
>
>
>
> Vậy xét s ∈ {s ∈ Ω: 𝐗(s) ∈ ∩γ Rγ} ⇨ s ∈ {s ∈ Ω: 𝐗(s) ∈ Rγ} ∀γ
>
>
>
>  ⇨ {s ∈ Ω: 𝐗(s) ∈ ∩γ Rγ} ⊂ {s ∈ Ω: 𝐗(s) ∈ Rγ} ∀γ
>
>
>
> ⇨ P({s ∈ Ω: 𝐗(s) ∈ ∩γ Rγ}) ≤ P({s ∈ Ω: 𝐗(s) ∈ Rγ})
>
>
>
> ⇔ P_θ(𝐗 ∈ R) = P_θ(𝐗 ∈ ∩γ Rγ) ≤ P_θ(𝐗 ∈Rγ) ∀γ
>
>
>
> Và P_θ(𝐗 ∈ Rγ) dĩ nhiên ≤ sup_θ∈Θ  P_θ(𝐗 ∈ Rγ)
>
>
>
> Và vì các test of H0γ có size αγ nên sup_θ∈Θ  P_θ(𝐗 ∈ Rγ) = αγ  
>
>
>
> Vậy P_θ(𝐗 ∈ R) = P_θ(𝐗 ∈ ∩γ Rγ) ≤ P_θ(𝐗 ∈ Rγ) ≤ sup_θ∈Θ P_θ(𝐗 ∈ Rγ) = αγ 
>
>
>
> ⇨ P_θ(𝐗 ∈ R) ≤ αγ với mọi γ 
>
>
>
> ⇨ Và α với giá trị = sup_γ∈Γ αγ thì đương nhiên: αγ ≤ α 
>
>
>
> Vậy P_θ(𝐗 ∈ R) ≤ αγ ≤ α với mọi γ    
>
>
>
> Chứng minh xong.

<br>

<a id="node-h45l6rn"></a>

###### Theorem 8.3.23 — practical comparison between UIT and IUT bounds
<sub>Định lý 8.3.23 — so sánh thực tiễn giữa các chặn của UIT và IUT</sub>

<p align="center"><kbd><img src="assets/x6wqv7xkcu.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, so sánh hai theorem 8.3.21. Review chút xíu
>
>
>
> 8.3.21 nói rằng ta có một UIT (Union Intersection Test) được xây dựng
> theo kĩ thuật Union Intersection từ các test của các bài toán con, và chúng
> thuộc loại LRT dựa trên các test statistic λ_γ(𝐱) và xét thêm cái LRT của
> bài toán đó. Thì ý c của theorem nói rằng nếu LRT là level α test thì level
> của UIT cũng là α 
>
>
>
> Còn theorem 8.3.23 nói rằng: với IUT thì level của nó là level lớn nhất của
> các test của các bài toán con.
>
>
>
> Như vậy ở đây gs nói cái chặn trên về kích thước của IUT cho bởi 8.3.23
> thì cơ bản là hữu ích hơn chặn trên về kích thước của UIT cho bởi 8.3.21
> là vì trong 8.3.21 như vừa ôn lại có thể thấy ta phải dựa vào level của LRT
> Ý là, ví dụ như nếu biết level của LRT là 0.3 thì mới suy ra level của UIT
> cũng là 0.3. Mà với LRT thì gs nói không phải lúc nào cũng dễ tìm level hay 
> size
>
>
>
> Trong khi đó, với 8.3.23 thì không quy định các test con phải là loại gì, nên
> cơ bản là sẽ dễ tìm size hơn từ đó giúp chặn trên cho size của IUT.
>
>
>
> Rồi, một ý nữa cũng dễ hiểu đó là dù theorem 8.3.23 có cho biết level của
> IUT là level lớn nhất của đám test: α = sup_{γ∈Γ} α_γ nhưng dĩ nhiên mình
> đã biết một test có level α thì size của nó có thể nhỏ hơn α nhiều. Vì sao?
>
>
>
> → Vì định nghĩa một level α test là cái có sup_θ∈Θ0 P_θ(reject H0) ≤ α 
>
>
>
> còn định nghĩa của một size ω test là cái có sup_θ∈Θ0 P_θ(reject H0) = ω 
>
>
>
> Vậy giả sử một test có size 0.01, thì nó cũng là level 0.1 / 0.2 / 0.9.... test
>
>
>
> Thế thì kết thúc phần này, ta sẽ học một theorem quy định rằng khi nào một
> IUT test sẽ có size chính xác là α = sup_{γ∈Γ} α_γ
>
>
>
> Và để qua luôn p-values. mình sẽ tạm bỏ qua Theorem này, quay lại sau

<br>

<a id="node-1te0ejj"></a>

###### Theorem 8.3.24 — conditions for an IUT to be size α
<sub>Định lý 8.3.24 — điều kiện để kiểm định IUT đạt kích thước α</sub>

<p align="center"><kbd><img src="assets/fg2esotmdav.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-9tj4tij"></a>

###### Example 8.3.25 — application of IUT in bioequivalence testing
<sub>Ví dụ 8.3.25 — áp dụng kiểm định IUT trong tương đương sinh học</sub>

<p align="center"><kbd><img src="assets/ka1zzifw36.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-mlq6voe"></a>

###### Reporting tests — fixed level reporting versus p-values
<sub>Báo cáo kiểm định — báo cáo theo mức cố định so với p-value</sub>

<p align="center"><kbd><img src="assets/d6vlxp39m2.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, đầu tiên giáo sư Casella nói rằng, đại khái là sau khi đã thực hiện một
> hypothesis testing, thì ta phải CÔNG BỐ KẾT LUẬN THEO MỘT CÁCH
> THỨC NÀO ĐÓ MANG TÍNH CHẤT THỐNG KÊ. 
>
>
>
> Một cách làm là thông báo kết quả của test: reject hay accept H0 CÙNG VỚI
> GIÁ TRỊ SIZE α CỦA TEST.
>
>
>
> Ví dụ như ta kết luận reject H0 và cái test được dùng có size 0.1. Thế thì ông
> nói cách này, giả sử ta reject H0 mà α nhỏ thì còn thuyết phục (convincing)
> nhưng nếu α lớn thì ko thuyết phục cho lắm. Vì sao?
>
>
>
> Dễ hiểu là vì size của test theo định nghĩa là sup_θ∈Θ0 P(𝐗 ∈ R), hay nói
> và nó mang ý nghĩa là xác xuất mắc lỗi loại một cao nhất có thể có, lỗi loại 1 là
> lỗi reject H0 trong khi đáng ra phải accept H0. Nên dĩ nhiên nếu α thấp, thì
> việc cái test reject H0 sẽ có xác suất kết luận sai thấp hơn là khi được kết luận
> từ một cái test có α cao.
>
>
>
> Và phần này ta sẽ học cách report thứ hai, thông qua một TEST STATISTIC
> ĐẶC BIỆT, là p-value.

<br>

<a id="node-ymx7htu"></a>

###### Definition 8.3.25 — definition of test statistic p(X) and validity
<sub>Định nghĩa 8.3.25 — định nghĩa thống kê kiểm định p(X) và tính hợp lệ</sub>

<p align="center"><kbd><img src="assets/5j82nayxmrs.png" width="80%"></kbd></p>

> [!NOTE]
> Đây là lần chính thức được học về p-value đầu tiên (trước đây đã từng gặp
> nó trong cuốn Introduction To Statistical Learning của Tibshirani). Nó được
> định nghĩa là: Nó là một **TEST STATISTIC**, thỏa mãn giá trị chỉ nằm trong
> [0,1]. Và p(𝐗) **NHỎ SẼ CHO BẰNG CHỨNG RẰNG H1 ĐÚNG**.
>
>
>
> Và một p-value VALID chính là cái mà:
>
>
>
> ∀θ ∈ Θ0, và ∀α ∈ [0,1] thì P_θ(p(𝐗) ≤ α) ≤ α.
>
>
>
> Dừng lại chút, hãy để ý việc p-value là một **TEST STATISTIC.** Còn nhớ
> định nghĩa của statistic là một random variable được tạo ra bởi kết qủa áp
> dụng một function lên random sample 𝐗. nên ta mới thấy kí hiệu p(𝐗).
>
>
>
> Còn nữa, việc nó được gọi là **TEST STATISTIC**, mà cái này trong các
> phần trước lần đầu tiên ta được nghe là khi nói về định nghĩa của một test
> tham gia bài toán hypothesis testing. Một test, đơn giản chỉ là cái rule, mà
> dựa vào giá trị của một hàm nào đó áp lên random variable 𝐗 T(𝐗) và
> theo cái rule nào đó để đưa ra quyết định reject hay accept H0. Và cái
> statistic đó gọi là test statistic. Ví dụ nếu ta dùng test statistic là hàm số sau
> đây:
>
>
>
> λ(u) = sup_θ∈Θ0 L(θ|**u**) / sup_θ∈Θ L(θ|**u**) thì nó chính là LRT statistic.
>
>
>
> Thế thì do đó dễ hiểu khi tác giả nói ta có thể dùng cái statistic này để tạo
> một cái test: reject H0 khi p(𝐱) < threshold nào đó là giá trị từ 0 đến 1.
>
>
>
> Và nếu dùng luôn α cho threshold đó thì ngay lập tức vì tính chất
>
>
>
> P_θ(p(𝐗) ≤ α) ≤ α thì
>
>
>
> ⇨ P_θ(p(𝐗) ≤ α) ≤ α ⇨ sup_θ ∈ Θ0 P_θ(p(𝐗) ≤ α) ≤ α ⇨ Ta có ngay
> một  level α test.
>
>
>
> Và một kết qủa quan trọng của cái này đó là: Đại khái là ta có thể chọn một
> giá trị α mà mình đánh giá là phù hợp cho bài toán đang làm, từ đó chỉ việc
> đưa ra quyết định dựa trên việc so sánh p(𝐱) với α. Ý là, giả sử trong một
> bài toán hypothesis testing cụ thể nào đó, ví dụ H0: Các features không quan
> hệ nào với target vs H1: Các feature có tương quan với target. Và  trong bài
> toán này ta cho rằng α = 0.1%, tức 0.001 là được, mang ý nghĩa là nếu thật
> sự nên accept H0, thì xác suất mắc Type I error của cái test sẽ nhiều nhất là
> 0.1%. Cụ thể là nếu thật sự các feature không có tương quan gì với target thì
> xác suất ta kết luận ngược lại (và mắc Type một error) chỉ là nhiều nhất là 0.
> 1%
>
>
>
> Và ta sẽ có cái level 0.001 test ngay bằng cách dùng cái test dựa trên
> p-value:
>
>
>
> Reject H0 nếu p(𝐗) ≤ 0.001
>
>
>
> Hơn nữa, giáo sư nói, với p-value test, thì p-value càng nhỏ thì bằng chứng
> cho thấy nên reject H0 càng mạnh, là sao: À thì là vì **TRONG ĐỊNH NGHĨA
> CỦA p-VALUE CÓ NÓI**: p(𝐗) **MÀ CÀNG NHỎ THÌ CHO BẰNG CHỨNG 
> RẰNG H1 LÀ ĐÚNG**.
>
>
>
> Và cuối cùng, gs nói p-values sẽ cho phép report cái test theo một thang đo
> liên tục, thay vì chỉ là hai quyết định rời rạc: reject H0 hay accept H0. (ý là, ta
> có thể có trạng thái reject H0 với sự tự tin thấp vs reject H0 với sự tự tin cao)
>
>
>
> Dĩ nhiên chưa nói gì về cách tạo ra một p(𝐗) valid, tiếp theo sẽ làm việc này

<br>

<a id="node-hqaq0hw"></a>

###### Theorem 8.3.27 — statement on constructing valid p-values
<sub>Định lý 8.3.27 — phát biểu phương pháp tạo p-value hợp lệ</sub>

<p align="center"><kbd><img src="assets/ijciwxghjp.png" width="80%"></kbd></p>

> [!NOTE]
> Theorem quan trọng về cách để có một p-values valid: Cho W(𝐗) là một test
> statistic sao cho giá trị của W càng lớn thì càng củng cố bằng chứng là H1 là
> đúng. Ta define hàm p(x) sao cho, với mỗi sample point 𝐱:
>
>
>
> p(𝐱) = sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(𝐱)). Khi đó p(𝐗) là một valid
> p-values.
>
>
>
> Hiểu sơ về cái cách define này:
>
>
>
> p(𝐗) là một statistic, theo định nghĩa, là một function của random sample
> 𝐗. Nên ta hiểu, define p(𝐗) là define ra một function. Và đã define một
> function, thì việc cần làm là define xem kết quả của function là gì khi đưa input
> bất kì vào, tức là ta cần define xem với input 𝐱 ∈range 𝐗 đưa vô thì
> p(𝐱) trả ra  là cái giống gì.
>
>
>
> Thế thì theo định nghĩa này, cái hàm đó là hàm gì:
>
>
>
> → Chính là hàm p(**u**) = sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(**u**))
>
>
>
> Hay phân rã ra từng bước
>
>
>
> Đầu tiên với input u, ta tính ra giá trị fixed W(**u**), có thể đặt là w
>
>
>
> Với việc W(𝐗) là một random variable, P_θ(W(𝐗) ≥ W(**u**)) chính là giá
> trị xác suất của event W(𝐗) ≥ W(**u**) dựa trên phân phối xác suất của
> W(𝐗) đang có tham số là θ. Nói cách khác, nếu ta có pdf của W(𝐗), cộng
> với  giá trị fixed của θ, ta có thể tính ra xác xuất của event này, giả sử gọi nó là
> h_θ(**u**)
>
>
>
> Bước tiếp theo là lặp lại với các θ khác trong Θ0 và tìm ra cái lớn nhất:
>
>
>
> sup_θ∈Θ0 h_θ(**u**).
>
>
>
> Và đó chính là hàm p(**u**), p(**u**) = sup_θ∈Θ0 h_θ(**u**)
>
>
>
> Từ đó giả sử áp cái hàm này lên random variable 𝐗 để có statistic p(𝐗):
>
>
>
> p(𝐗) = sup_θ∈Θ0 h_θ(𝐗) = sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(**u**)) | u=𝐗
>
>
>
> Thì phân tích từng bước cái lõi bên trong sẽ là:
>
>
>
> p(𝐱): Với một possible value 𝐱 của 𝐗, ta sẽ có W(𝐱), dùng nó là
> threshold để tính  xác suất của event W ≥ W(𝐱) hay W(𝐗) ≥ W(𝐱) với
> phân phối xác suất của W(𝐗) có tham số bởi θ.
>
>
>
> (W(𝐗) chỉ là kí hiệu của một random variable xuất phát từ 𝐗, nhấn mạnh,
> nó là chỉ là random variable, và ta đang đánh giá xác suất của một event của
> random variable này)
>
>
>
> Cuối cùng, giải bài toán tối ưu, đi tìm trong hết θ ∈ Θ0, để cho ra các tham số
> khác nhau của distribution của W, khiến cái giá trị xác suất của event này lớn
> nhất.
>
>
>
> Thì khi đó chính là một possible value p(𝐱) của cái random variable p(𝐗)
>
>
>
> Và dĩ nhiên với các giá trị khác nhau của 𝐗 thì qua chu trình này, ta có các
> giá trị khác nhau p(𝐱), từ đó giúp hiểu cái định nghĩa của p(𝐗) là sao

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích rất rõ ràng và chính xác bản chất toán học của việc định nghĩa thống kê p(X) từ hàm p(x). Bạn đã phân tích mạch lạc sự khác biệt giữa biến ngẫu nhiên và giá trị quan sát.
>
> **✓ Strengths**
> - Phân biệt rất chuẩn xác giữa biến ngẫu nhiên X, giá trị quan sát x (hoặc u), và việc áp hàm p(·) lên biến ngẫu nhiên X để tạo thành thống kê p(X).
> - Phân rã từng bước tính toán (tính thống kê mẫu, tính xác suất vượt ngưỡng theo tham số θ, lấy supremum trên không gian giả thuyết không Θ0) rất trực quan và đúng đắn.
>
> **💡 Deeper notes**
> - Trong thực tế, khái niệm 'valid p-value' mang ý nghĩa kỹ thuật chuẩn là P_θ(p(X) ≤ α) ≤ α với mọi α ∈ (0, 1) và mọi θ ∈ Θ0; việc lấy supremum trên Θ0 chính là mấu chốt để chặn trên xác suất sai lầm loại I này.
> - Khái niệm supremum (sup) là cận trên đúng, bao hàm cả trường hợp giá trị lớn nhất không đạt được (không có max trong không gian mở), dù về mặt trực giác có thể coi như một bài toán tối ưu hóa.

<br>

<a id="node-aax4fpl"></a>

###### Theorem 8.3.27 — proof using probability integral transform
<sub>Định lý 8.3.27 — chứng minh bằng phép biến đổi tích phân xác suất</sub>

<p align="center"><kbd><img src="assets/06ygjmxc6yo2.png" width="80%"></kbd></p>

> [!NOTE]
> Cùng tìm hiểu phần chứng minh:
>
>
>
> Lấy một giá trị θ nào đó trong Θ0, và đặt F_θ(w) là hàm cdf của -W(𝐗) (hay
> W nếu không thích ghi là W(𝐗), miễn là nhớ rằng nó là một statistic, một
> random variable có được nhờ áp hàm nào đó lên random sample 𝐗)
>
>
>
> Rồi, theo định nghĩa mà ta đã giải mã vừa rồi, thì p(𝐱) thật ra là sup_θ ∈ θ0
> h_θ(𝐱) với h_θ(𝐱) = P_θ(W ≥ W(**u**)) | **u**=𝐱.ở đây đơn giản là nếu ta dùng chữ p thay cho h luôn cũng được thì ta ghi
> thành ra giống trong sách:
>
>
>
> p(𝐱) = sup_θ∈Θ0 p_θ(𝐱)
>
>
>
> Rồi, xét hàm p_θ(𝐱) = P_θ(W(𝐗) ≥ W(**u**)) | **u**=𝐱
>
>
>
> Vì W(𝐗) ≥ W(**u**) ⇔ -W(𝐗) ≤ W(**u**)
>
>
>
> ⇨ P_θ(W(𝐗) ≥ W(**u**))|**u**=𝐱 =P_θ(-W(𝐗) ≤ -W(**u**))|**u**=𝐱
>
>
>
> Và với việc đã gọi F_θ(w) là cdf của W, hay W(𝐗) nên P_θ(-W(𝐗) ≤
> -W(**u**))|**u**=𝐱
>
>
>
> chính là F_θ(-W(**u**)) |**u**=𝐱
>
>
>
> tới đây ko còn dính kí hiệu W(𝐗) nên viết như sau cho gọn= F_θ(-W(𝐱))
>
>
>
> Rồi: Thế thì ta có p_θ(𝐱) = F_θ(-W(𝐱))
>
>
>
> Vậy nếu áp cái hàm này lên **X, thì dĩ nhiên ta sẽ có một random variable** p(𝐗):
>
>
>
> p_θ(𝐗) = F_θ(-W(𝐗))
>
>
>
> Với -W(𝐗), là một random variable có cdf là F_θ(w) thì việc áp cái hàm cdf
> của nó lên chính nó ta sẽ có một random variable thuộc phân phối uniform (0,1)
>
>
>
> Do đó, p_θ(𝐗) CHÍNH LÀ MỘT UNIFORM(0,1) random variable nếu 𝐗 là
> biến liên tục (Còn nếu xét 𝐗 là discrete random variable thì như sách nói ta
> sẽ có cái gọi  stochastically greater than or equal uniform(0,1), nhưng nói
> chung là cứ hiểu p_θ(𝐗) sẽ là rv uniform(0,1))
>
>
>
> Mà như vậy thì giả sử ta muốn xét cdf của nó tại α: tức P_θ(p(𝐗) ≤ α) , thì
> dĩ  nhiên chính là α. Vì cdf của unform rv tại a ∈ [0,1] chính là a.
>
>
>
> Rồi, như vậy thì đến đây ra có gì:
>
>
>
> p_θ(𝐗) là uniform(0,1) random variables
>
>
>
> p(𝐗) = sup_θ∈Θ0 p_θ(𝐗)
>
>
>
> đồng nghĩa p(𝐱) ≥ p_θ(𝐱) với mọi **x
>
>
>
> NÊN NẾU BÂY GIỜ TA XÉT RANDOM VARIABLE p(X) = sup_θ**∈**Θ0
> p_θ(X)** (với tư cách là random variable sinh ra khi app cái hàm g(u) =
> sup_θ∈Θ0 u lên p_θ(𝐗)):
>
>
>
> và đi xét xác suất của event này: p(𝐗) ≤ α thì chú ý rằng việc p(𝐗) không
> còn dính chữ θ ở dưới như p_θ(𝐗) chỉ là vì định nghĩa của nó là sup_θ ∈
> Θ0 p_θ(𝐗), để rồi cái công thức của cái hàm p(𝐗) sẽ không còn phụ
> thuộc θ, NHƯNG PHÂN PHỐI XÁC SUẤT CỦA NÓ, VẪN PHỤ THUỘC θ. 
>
>
>
> Nên khi ghi xác suất của event p(𝐗) ≤ α thì vẫn có θ dưới chữ P
>
>
>
> P_θ(p(𝐗) ≤ α)
>
>
>
> Và lôi lí thuyết xác suất ra để thấy cái này có bản chất là:
>
>
>
> P_θ({s ∈ Ω: p(𝐗){s} ≤ α})
>
>
>
> Hay cũng là P_θ({𝐱 ∈ range 𝐗: p(𝐱) ≤ α})
>
>
>
> Xét p(𝐱) ≤ α. Vì ta có p_θ(𝐱) ≤ p(𝐱) ∀𝐱 ∈ range 𝐗. Nên:
>
>
>
> nếu 𝐱 thỏa p(𝐱) ≤ α thì nó cũng thỏa p_θ(𝐱) ≤ α.
>
>
>
> Hay nói cách khác:
>
>
>
> Nếu 𝐱 ∈ {𝐱: p(𝐱) ≤ α} ⇨ 𝐱 ∈ {𝐱: p_θ(𝐱) ≤ α}
>
>
>
> ⇨ {𝐱: p(𝐱) ≤ α} ⊂ {𝐱: p_θ(𝐱) ≤ α}
>
>
>
> ⇨ P_θ({𝐱: p(𝐱) ≤ α}) ≤ P_θ({𝐱: p_θ(𝐱) ≤ α})
>
>
>
> ⇔ P_θ(p(𝐗) ≤ α) ≤ P_θ(p_θ(𝐗) ≤ α),
>
>
>
> và như ở trên ta đã có P_θ(p_θ(𝐗) ≤ α) ≤ α
>
>
>
> ⇨ P_θ(p(𝐗) ≤ α) ≤ α
>
>
>
> Và vì lập luận bắt đầu với θ bất kì trong Θ0, nên kết quả này đúng với mọi θ ∈
> Θ0
>
>
>
> Vậy ta kết luận:
>
>
>
> p(𝐗) có công thức định nghĩa như trên sẽ là một statistic thỏa tính chất
>
>
>
> P_θ(p(𝐗) ≤ α) ≤ α với mọi θ ∈ Θ0, với mọi α trong [0,1].
>
>
>
> Do đó, theo định nghĩa của p-value, nó chính là một valid p-value

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú giải thích chứng minh rất chi tiết, mạch lạc và thể hiện sự hiểu sâu sắc về bản chất biến ngẫu nhiên, ánh xạ tập hợp và phân phối xác suất. Có một vài lỗi gõ phím nhỏ (typo) không làm ảnh hưởng đến tính đúng đắn chung.
>
> **🟡 Minor issues**
>
> **1.** *"Vì W(𝐗) ≥ W(u) ⇔ -W(𝐗) ≤ W(u)"*
>
> Lỗi gõ phím (typo) thiếu dấu âm ở vế phải (đúng ra phải là -W(u)), tuy nhiên dòng ngay phía dưới bạn đã viết lại chính xác là -W(u).
>
> **2.** *"Và với việc đã gọi F_θ(w) là cdf của W, hay W(𝐗)"*
>
> Diễn đạt nhầm một chút về ký hiệu: F_θ(w) là cdf của -W(𝐗) chứ không phải của W(𝐗), dù đoạn sau bạn vẫn áp dụng đúng cho -W(𝐗).
>
>
> **✓ Strengths**
> - Giải thích rất sắc bén lý do tại sao hàm p(𝐗) không phụ thuộc θ nhưng khi tính xác suất vẫn phải dùng P_θ (do phân phối của 𝐗 vẫn phụ thuộc vào tham số thực θ).
> - Chứng minh bất đẳng thức xác suất chặt chẽ thông qua quan hệ bao hàm của các tập biến cố: {𝐱: p(𝐱) ≤ α} ⊂ {𝐱: p_θ(𝐱) ≤ α}.
> - Nắm vững ứng dụng của Probability Integral Transformation (biến ngẫu nhiên liên tục cho phân phối chuẩn Uniform(0,1), còn tổng quát/rời rạc thì stochastically greater than or equal).
>
> **💡 Deeper notes**
> - Đối với biến ngẫu nhiên rời rạc, F_θ(-W(𝐗)) có các bước nhảy (jumps) khiến phân phối của nó bị 'stochastically larger' hơn Uniform(0,1), tức là P(p_θ(𝐗) ≤ α) ≤ α thay vì dấu bằng tuyệt đối.

<br>

<a id="node-yn1ggv1"></a>

###### Example 8.3.28 — computing two-sided p-value for normal mean
<sub>Ví dụ 8.3.28 — tính p-value hai phía cho trung bình chuẩn</sub>

<p align="center"><kbd><img src="assets/mxmsg14fxbr.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại tí: Hôm qua mình đã học về p-value, được định nghĩa là một statistic đặc biệt thỏa tính chất là
> P_θ(p(𝐗) ≤ α) ≤ α ∀θ ∈ Θ0 và ∀α ∈ [0,1]. Để rồi, bằng cách dùng nó để xây dựng một test: reject H0
> khi p(𝐗) ≤ α thì ngay lập tức ta có một level α test. Điều này giúp đại khái là ta có thể chủ động tạo
> một test có level cho trước
>
>
>
> Sau đó, theorem vừa rồi cho ta cách để xây dựng một valid p-values. Đó là nếu W(𝐗) là test statistic
> sao cho giá trị lớn của nó minh chứng cho việc H1 đúng thì p(𝐱) = sup_θ ∈ Θ0 P_θ(W(𝐗) ≥
> W(𝐱)) thì p(𝐗) là một valid p-values.
>
>
>
> Vậy thì tác gia cho rằng, để chứng minh tính valid, thì việc gỉai bài toán tối ưu (sup) trong theorem trên
> ko phải lúc nào cũng dễ nhưng ta sẽ xem  hai ví dụ mà việc này không khó.
>
>
>
> Đầu tiên cho X1,...Xn là random sample từ n(μ, σ²). Xét bài toán test giữa H0: μ = μ0 vs H1: μ ≠ μ0.
> gs nói trong ví dụ 8.39 thì LRT sẽ reject H0 khi W(𝐗) = |X̄ - μ0| / (S/√n) mang giá trị lớn. Đây là
> nội dung của bài tập 8.38.
>
>
>
> Vậy thì phải giải bài này rồi mới tính tiếp: Làm rõ vì sao gs nói vậy. (Còn nhớ đại khái là trong phần
> trước, mình đã xây dựng UIT cho bài toán này, và gs cũng đã nói là nếu dùng LRT thì cũng sẽ ra cùng
> kết quả.)
>
>
>
> Vậy thì cơ bản nhiệm vụ là đi xây dựng LRT:
>
>
>
> Theo định nghĩa: LRT có rule là reject H0 khi λ(𝐱) ≤ c for some c ∈ [0,1] với λ(𝐱) = L(θ^0|𝐱) /
> L(θ^|𝐱) = sup_θ∈Θ0 L(θ|𝐱) / sup_θ∈Θ L(θ|𝐱)
>
>
>
> sup_θ∈Θ L(θ|𝐱) là gì ? → Chính là MLE: maximum likelihood estimator, mà estimator là gì, là một
> function của 𝐗, nên đây là MLE evaluate tại observed value 𝐗 = 𝐱.
>
>
>
> Còn sup_θ∈Θ0 L(θ|𝐱)? → Chính là MLE. cũng là maximum likelihood estimator nhưng hơi thiếu
> chính xác, chính xác là restricted on Θ0 MLE, evaluate tại 𝐱
>
>
>
> Ở bài toán này Θ0 = {(μ, σ): μ = μ0}
>
>
>
> = sup_σ² L((μ0,σ²)|𝐱) / sup_μ,σ²∈R∈Θ L((μ,σ²)|𝐱)
>
>
>
> Rồi, thế thì nhớ lại L((μ,σ²)|𝐱) là gì? → Nó là likelihood function, có định nghĩa là L(θ|𝐱) = f(𝐱|θ)
>
>
>
> → L((μ,σ²)|𝐱) = f(𝐱|(μ,σ²))
>
>
>
> Theo tính iid:
>
>
>
> = Πi=1:n f(xi|(μ,σ²))
>
>
>
> = Πi=1:n (1/σ√2π) exp{-(xi-μ)²/2σ²}
>
>
>
> = (1/σ√2π)^n Πi=1:n exp{-(xi-μ)²/2σ²}
>
>
>
> = 1/(2πσ²)^(n/2) exp { Σi[-(xi-μ)²/2σ²] }
>
>
>
> = 1/(2πσ²)^(n/2) exp { Σi[-(xi-μ)²]/2σ² }
>
>
>
> Rồi, như vậy bài toán đặt ra là giải hai bài toán tối ưu:
>
>
>
> maximize (1/σ√2π)^n Πi=1:n exp{-(xi-μ)²/2σ²} over mọi (μ, σ²) để tìm MLE, mà cái này thì đã làm
> rồi, để có MLE là:
>
>
>
> (θ, σ²)^_mle = (X̄, n^-1 Σi (Xi - X̄)²)
>
>
>
> L(θ^mle|𝐱) = 1/(2πσ²)^(n/2) exp { Σi[-(xi-μ)²]/2σ² } | (μ, σ²) = (θ, σ²)^_mle
>
>
>
> = 1/(2πσ²)^(n/2) exp { Σi[-(xi-x̄)²]/2(n^-1)Σi(xi-x̄)² } | σ² = (σ²)^
>
>
>
> = 1/(2πσ²)^(n/2) exp { nΣi[-(xi-x̄)²]/2Σi(xi-x̄)² } | σ² = (σ²)^ (lộn n lên)
>
>
>
> = 1/(2πσ²)^(n/2) exp { -nΣi(xi-x̄)²/2Σi(xi-x̄)² } | σ² = (σ²)^
>
>
>
> = 1/(2πσ²)^(n/2) exp {-n/2} | σ² = (σ²)^
>
>
>
> Bài toán thứ hai cần giải để có restricted MLE:
>
>
>
> maximize (1/σ√2π)^n Πi=1:n exp{-(xi-μ0)²/2σ²} over mọi σ²
>
>
>
> ⇔ maximize (1/σ√2π)^n exp Σi{-(xi-μ0)²/2σ²} over mọi σ²
>
>
>
> equivalent: maximize log {(1/σ√2π)^n Πi=1:n exp{-(xi-μ0)²/2σ²}} over mọi σ²
>
>
>
> Xét hàm log {(1/σ√2π)^n exp Σi{-(xi-μ0)²/2σ²}}
>
>
>
> = log [(1/√2πσ²)^n] + log exp Σi{-(xi-μ0)²/2σ²}}
>
>
>
> = n log (1/√2πσ²) + Σi{-(xi-μ0)²/2σ²}
>
>
>
> = - n log (√2πσ²) + Σi{-(xi-μ0)²/2σ²}
>
>
>
> = - n log [(√2π) (σ²)^1/2] + Σi{-(xi-μ0)²/2σ²}
>
>
>
> = - n log (√2π) - n log (σ²)^1/2 + Σi{-(xi-μ0)²/2σ²}
>
>
>
> = - n log (√2π) - n/2 log (σ²) + Σi{-(xi-μ0)²/2σ²}
>
>
>
> Chuyển thành bài toán equivalent tiếp:
>
>
>
> maximize {- n/2 log (σ²) - Σi[(xi-μ0)²]/2σ²}
>
>
>
> gọi hàm objective là h(σ²), tính h'(σ²):
>
>
>
> h'(σ²) = d/dσ²[- n/2 log (σ²)] + d/dσ²[- Σi[(xi-μ0)²]/2σ²]
>
>
>
> = - (n/2) d/dσ²[log (σ²)] - (1/2)Σi[(xi-μ0)²] d/dσ²[1/σ²]
>
>
>
> = - (n/2) (1/σ²) - (1/2)Σi[(xi-μ0)²] [-1/σ²]²
>
>
>
> = - (n/2) (1/σ²) + (1/2) Σi[(xi-μ0)²] / (σ²)²
>
>
>
> Điều kiện cần tối ưu bậc nhất: h'(σ²) = 0
>
>
>
> ⇔ - (n/2) (1/σ²) + (1/2) Σi[(xi-μ0)²] / (σ²)² = 0
>
>
>
> ⇔ (1/2) Σi[(xi-μ0)²] / (σ²)² = (n/2) (1/σ²)
>
>
>
> ⇔ Σi[(xi-μ0)²] / (σ²)² = n (1/σ²)
>
>
>
> ⇔ Σi[(xi-μ0)²] / (σ²) = n
>
>
>
> ⇔ Σi[(xi-μ0)²] / n = σ²
>
>
>
> Vậy (σ²)^ = Σi[(xi-μ0)²] / n,
>
>
>
> và restricted (μ, σ²)^_mle, hay
>
>
>
> hay còn kí hiệu với thêm số 0 để chỉ "restricted": (μ, σ²)^0_mle
>
>
>
> hay  (μ^0, (σ²)^0) = (μ0, Σi[(Xi-μ0)²] / n)
>
>
>
> Thế vào để có Likelihood tại đó:
>
>
>
> (1/σ√2π)^n exp Σi{-(xi-μ0)²/2σ²} | σ² = (σ²)^0
>
>
>
> = 1/(2πσ²)^(n/2) exp Σi{-(xi-μ0)²/2σ²} | σ² = (σ²)^0
>
>
>
> = (2πσ²)^(-n/2) exp {Σi-(xi-μ0)²/2σ²} | σ² = (σ²)^0
>
>
>
> = (2πσ²)^(-n/2) exp {Σi-(xi-μ0)²/2[Σi[(xi-μ0)²]/n]} | σ² = (σ²)^0
>
>
>
> = (2πσ²)^(-n/2) exp {nΣi-(xi-μ0)²/2[Σi(xi-μ0)²]} | σ² = (σ²)^0
>
>
>
> = (2πσ²)^(-n/2) exp {-nΣi(xi-μ0)²/2[Σi(xi-μ0)²]} | σ² = (σ²)^0
>
>
>
> = (2πσ²)^(-n/2) exp {-n/2} | σ² = (σ²)^0
>
>
>
> Tất nhiên mục đích của mình là lấy hai cái đó chia nhau để có LRT test statistic λ(𝐗).
>
>
>
> λ(𝐱) = [(2πσ²)^(-n/2) exp {-n/2} | σ² = (σ²)^0] / [1/(2πσ²)^(n/2) exp {-n/2} | σ² = (σ²)^]
>
>
>
> = [(2πσ²)^(-n/2) | σ² = (σ²)^0] / [(2πσ²)^(-n/2) | σ² = (σ²)^]
>
>
>
> = [(σ²)^0 / (σ²)^]^(-n/2)
>
>
>
> = [ (Σi[(xi-μ0)²] / n) / (n^-1 Σi(xi-x̄)²) ]^(-n/2)
>
>
>
> = { Σi (xi-μ0)² / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { Σi (xi-x̄+x̄-μ0)² / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { Σi [(xi-x̄)² + 2(xi-x̄)(x̄-μ0) + (x̄-μ0)²] / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { [Σi (xi-x̄)² + 2Σi(xi-x̄)(x̄-μ0) + Σi(x̄-μ0)²] / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { [Σi(xi-x̄)² + 2(Σixi-nx̄)(x̄-μ0) + Σi(x̄-μ0)²] / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { [Σi(xi-x̄)² + 2(nx̄-nx̄)(x̄-μ0) + Σi(x̄-μ0)²] / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { [Σi(xi-x̄)² + Σi(x̄-μ0)²] / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { 1 + Σi(x̄-μ0)² / Σi(xi-x̄)² }^(-n/2)
>
>
>
> = { 1 + n(x̄-μ0)² / Σi(xi-x̄)² }^(-n/2)
>
>
>
> Dùng S² = (1/n-1) Σi(Xi-X̄)² ⇨ (n-1)S² = Σi(Xi-X̄)²
>
>
>
> .. = {1 + n(x̄-μ0)² / (n-1)s² }^(-n/2)
>
>
>
> = {1 + n(x̄-μ0)² / (n-1)s² }^(-n/2)
>
>
>
> = {1 + (x̄-μ0)² / [s²(n-1)/n] }^(-n/2)
>
>
>
> = {1 + [1/(n-1)] [(x̄-μ0)² / (s²/n)] }^(-n/2)
>
>
>
> = {1 + [1/(n-1)] [(x̄-μ0) / (s/√n)]² }^(-n/2)
>
>
>
> Vậy LRT test statistic λ(𝐗):
>
>
>
> λ(𝐗) = {1 + [1/(n-1)] [(X̄-μ0) / (S/√n)]² }^(-n/2)
>
>
>
> Và ta nhận ra (X̄-μ0) / (S/√n) chính là một T-statistic Tn-1
>
>
>
> ⇨ λ(𝐗) = {1 + [1/(n-1)] [Tn-1(𝐗)]² }^(-n/2)
>
>
>
> Và LRT sẽ là:
>
>
>
> reject H0 nếu λ(𝐗) ≤ c for some c in [0,1]
>
>
>
> ⇔ {1 + [1/(n-1)] [Tn-1(𝐗)]² }^(-n/2) ≤ c
>
>
>
> ⇔ 1 / {1 + [1/(n-1)] [Tn-1(𝐗)]² }^(n/2) ≤ c
>
>
>
> ⇔ 1/c ≤ {1 + [1/(n-1)] [Tn-1(𝐗)]² }^(n/2)
>
>
>
> Lũy thừa mũ 2/n hai vế
>
>
>
> ⇔ (1/c)²/n ≤ 1 + [1/(n-1)] [Tn-1(𝐗)]²
>
>
>
> ⇔ (1/c)²/n - 1 ≤ [1/(n-1)] [Tn-1(𝐗)]²
>
>
>
> ⇔ [(1/c)²/n - 1](n-1) ≤  [Tn-1(𝐗)]²
>
>
>
> ⇔ √{[(1/c)²/n - 1](n-1)} ≤ |Tn-1(𝐗)|
>
>
>
> Đặt vế trái là t
>
>
>
> ⇔ t ≤ |Tn-1(𝐗)|
>
>
>
> Như vậy LRT test reject H0, cũng là là accept H1 khi |Tn-1(𝐗)| = |(X̄-μ0) / (S/√n)| lớn hơn t nào đó
>
>
>
> Điều này cũng đồng nghĩa |Tn-1(𝐗)| càng lớn thì càng thấy rõ phải reject H0.
>
>
>
> ====
>
>
>
> Nhớ lại chút ta đang muốn làm gì? 
>
>
>
> Ta đang muốn tìm p-values, và dựa theo theorem nói rằng nếu ta có một statistic W(𝐗) mà giá trị của
> nó càng lớn thì càng cung cấp bằng chứng khiến accept H1 thì khi đó p(𝐱) = sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(𝐱))
> chính là một valid p-values
>
>
>
> Vậy thì Ở đây, ta đã có W(𝐗) như vậy, chính là |Tn-1(𝐗)|, bởi ta vừa kết luận xong rằng nó càng lớn thì
> càng reject H0.
>
>
>
> Vậy thì từ đó thử tìm p(𝐱) = sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(𝐱)) thì ta sẽ có p-values valid
>
>
>
> Tức là lại giải bài toán tối ưu: maximize θ∈Θ0 P_θ(W(𝐗) ≥ W(𝐱))
>
>
>
> tức là maximize over (μ, σ²) ∈ {(μ, σ²): μ = μ0} P_(μ, σ²)(|Tn-1(𝐗)| ≥ |Tn-1(𝐱)|)
>
>
>
> cũng là 
>
>
>
> maximize over σ² ∈ R P_(μ0, σ²)(|Tn-1(𝐗)| ≥ |Tn-1(𝐱)|)
>
>
>
> Đến đây lập luận như sau: cái hàm objective của bài toán này là xác suất của một event của random variable
> sau đây: |Tn-1(𝐗)|, vấn đề là, T-statistic có phân phối xác suất không phụ thuộc σ², hay μ. Do đó xác suất này
> đối với σ² là hằng số.Nói cách khác, objective function của bài toán tối ưu này là constant function
>
>
>
> nên giá trị lớn nhất của nó vẫn là chính nó.
>
>
>
> ⇨ sup_σ² P_(μ0, σ²)(|Tn-1(X)| ≥ |Tn-1(x)|) = P_(μ0, σ²)(|Tn-1(𝐗)| ≥ |Tn-1(𝐱)|) 
>
>
>
> Và đó chính là p-values:
>
>
>
> p(𝐱) = P_(μ0, σ²)(|Tn-1(𝐗)| ≥ |Tn-1(𝐱)|) 
>
>
>
> Tất nhiên, triển khai ra tí ta sẽ có công thức trong sách:
>
>
>
> = P_(μ0, σ²)(Tn-1(𝐗) ≥ |Tn-1(x)| or Tn-1(X) ≤ -|Tn-1(𝐱)|)
>
>
>
> = 2P_(μ0, σ²)(Tn-1(𝐗) ≥ |Tn-1(𝐱)|) (do tính đối xứng của phân phối student t)
>
>
>
> = 2P_(μ0, σ²)(Tn-1(X) ≥ |(x̄-μ0) / (s/√n)|)
>
>
>
> Hay p(𝐗) = 2P_(μ0, σ²)(Tn-1 ≥ |(X̄-μ0) / (S/√n)|)

**🔗 See also:** [Example 8.3.22 — equivalence of two one-sided t-tests to LRT](#node-27dn67w) · [Example 8.2.8 — combining tests and LRT equivalence](./82_method_of_finding_tests.md#node-qo5rly2)

<br>

<a id="node-678mezi"></a>

###### Example 8.3.29 — LRT statistic and p-value for one-sided test
<sub>Ví dụ 8.3.29 — thống kê LRT và p-value cho kiểm định một phía</sub>

<p align="center"><kbd><img src="assets/escjbgjeid5.png" width="80%"></kbd></p>

> [!NOTE]
> Làm tiếp ví dụ này, cơ bản việc phải làm cũng là xây dựng LRT test statistic. vẫn là đi tìm tỉ số giữa
> restricted likelihood / unrestricted likelihood:
>
>
>
> Dưới mẫu số vẫn vậy, likelihood function tại unrestricted mle:
>
>
>
> L(μ^,(σ²)^|x) = 1/(2πσ²)^(n/2) exp {-n/2} | σ²=(σ²)^
>
>
>
> Chỉ khác với ví dụ vừa rồi ở chỗ, tử số ta sẽ tìm:
>
>
>
> L((μ, σ²)^0|𝐱) = sup_(μ≤μ0,σ) L(μ,σ²|𝐱)
>
>
>
> maximize (1/σ√2π)^n exp Σi{-(xi-μ)²/2σ²} over mọi σ² ∈ R, μ ≤ μ0
>
>
>
> equivalent: maximize log {(1/σ√2π)^n Πi=1:n exp{-(xi-μ)²/2σ²}} over mọi σ², μ ≤ μ0
>
>
>
> Xét hàm log {(1/σ√2π)^n exp Σi{-(xi-μ)²/2σ²}}
>
>
>
> = log [(1/√2πσ²)^n] + log exp Σi{-(xi-μ)²/2σ²}}
>
>
>
> = n log (1/√2πσ²) + Σi{-(xi-μ)²/2σ²}
>
>
>
> = - n log (√2πσ²) + Σi{-(xi-μ)²/2σ²}
>
>
>
> = - n log [(√2π) (σ²)^1/2] + Σi{-(xi-μ)²/2σ²}
>
>
>
> = - n log (√2π) - n log (σ²)^1/2 + Σi{-(xi-μ)²/2σ²}
>
>
>
> = - n log (√2π) - n/2 log (σ²) + Σi{-(xi-μ)²/2σ²}
>
>
>
> Chuyển thành bài toán equivalent tiếp:
>
>
>
> maximize {- n/2 log (σ²) - Σi[(xi-μ)²]/2σ²}
>
>
>
> gọi hàm objective là h(μ, σ²), tính ∂h/∂μ, và ∂h/∂σ²
>
>
>
> ∂h/∂σ² = d/dσ²[- n/2 log (σ²)] + d/dσ²[- Σi[(xi-μ)²]/2σ²]
>
>
>
> = - (n/2) d/dσ²[log (σ²)] - (1/2)Σi[(xi-μ)²] d/dσ²[1/σ²]
>
>
>
> = - (n/2) (1/σ²) - (1/2)Σi[(xi-μ)²] [-1/σ²]²
>
>
>
> = - (n/2) (1/σ²) + (1/2) Σi[(xi-μ)²] / (σ²)²
>
>
>
> Điều kiện cần tối ưu bậc nhất: ∂h/∂σ² = 0
>
>
>
> ⇔ - (n/2) (1/σ²) + (1/2) Σi[(xi-μ)²] / (σ²)² = 0
>
>
>
> ⇔ (1/2) Σi[(xi-μ)²] / (σ²)² = (n/2) (1/σ²)
>
>
>
> ⇔ Σi[(xi-μ)²] / (σ²)² = n (1/σ²)
>
>
>
> ⇔ Σi[(xi-μ)²] / (σ²) = n
>
>
>
> ⇔ Σi[(xi-μ)²] / n = σ²
>
>
>
> -----
>
>
>
> ∂h/∂μ = 0
>
>
>
> ⇔ ∂/∂μ [- n/2 log (σ²)] + ∂/∂μ Σi{-(xi-μ)²/2σ²} = 0
>
>
>
> ⇔ ∂/∂μ Σi{-(xi-μ)²/2σ²} = 0
>
>
>
> ⇔ -(1/2σ²) Σi [∂/∂μ (xi-μ)²] = 0
>
>
>
> ⇔ Σi [2(xi-μ)(-1)] = 0
>
>
>
> ⇔ Σi (xi-μ) = 0
>
>
>
> ⇔ Σi xi = nμ
>
>
>
> ⇔ x̄ = μ
>
>
>
> Với constraint μ ≤ μ0: Và dựa vào thực tế hàm đạt cục đại duy nhất tại x̄, nên:
>
>
>
> Nếu x̄ < μ0 thì khi đi từ -inf → μ0, hàm sẽ đạt max tại x̄
>
>
>
> Nếu μ0 < x̄ thì khi đi từ -inf → μ0, hàm sẽ đạt max tại μ0.
>
>
>
> Vậy μ^ = x̄ hoặc μ0 tùy thuộc x̄ < μ0 hay μ0 < x̄
>
>
>
> Và (σ²)^ = Σi (Xi-X̄)² / n hoặc Σi (Xi-μ0)² / n tương ứng.
>
>
>
> Thế vào để tính likelihood tại đó:
>
>
>
> L((μ^0, (σ²)^0)|𝐱) = (1/√2πσ²)^n exp Σi{-(xi-μ)²/2σ²} | (μ, σ²) = (μ^0, (σ²)^0)
>
>
>
> = (1/√2πσ²)^n exp Σi{-(xi-x̄)²/2σ²} | σ² = (σ²)^0
>
>
>
> = (1/√2πσ²)^n exp - [ Σi (xi-x̄)² ] /2σ²} | σ² = (σ²)^0
>
>
>
> = (1/√2πσ²)^n exp - [ Σi (xi-x̄)² ] /2 [Σi (xi-x̄)² / n] } | σ² = (σ²)^0
>
>
>
> = (1/√2πσ²)^n exp (-n/2) | σ² = (σ²)^0
>
>
>
> = 1/(2πσ²)^n/2 exp (-n/2) | σ² = (σ²)^0
>
>
>
> Như vậy:
>
>
>
> λ(𝐱) = [1/(2πσ²)^(n/2) exp (-n/2) | σ² = (σ²)^0] / [1/(2πσ²)^(n/2) exp {-n/2} | σ²=(σ²)^]
>
>
>
> = [(1/2π(σ²)^0)^(n/2) exp (-n/2)] / [1/(2π(σ²)^)^(n/2) exp {-n/2}]
>
>
>
> = [(2π(σ²)^0)^(-n/2) exp (-n/2)] / [(2π(σ²)^)^(-n/2) exp {-n/2}]
>
>
>
> = [((σ²)^0)^(-n/2) ] / [((σ²)^)^(-n/2)]
>
>
>
> = [(σ²)^0 / (σ²)^)]^(-n/2)
>
>
>
> Nếu x̄ < μ0
>
>
>
> λ(𝐱) = [[Σi (xi-x̄)² / n] / n^-1 Σi(xi-x̄)²]^(-n/2) = 1
>
>
>
> Nếu μ0 < x̄
>
>
>
> λ(𝐱) = [Σi(xi-μ0)² / Σi(xi-x̄)²]^(-n/2)
>
>
>
> Và LRT là: reject H0 khi λ(𝐱) ≤ c for c ∈ [0,1]
>
>
>
> Và đồng nghĩa:
>
>
>
> khi x̄ < μ0: λ(𝐗) luôn = 1, event λ(𝐗) ≤ c không thỏa nếu c < 1, tức là ta sẽ không bao  giờ
> reject H0 = không bao giờ accept H1 (vì khi đó mle nằm trong Θ0 = {(μ,σ²): μ < μ0}
>
>
>
> khi μ0 < x̄: reject H0 khi  λ(𝐗) ≤ c
>
>
>
> ⇔ [Σi(xi-μ0)² / Σi(xi-x̄)²]^(-n/2) ≤ c
>
>
>
> ⇔ 1/[Σi(xi-μ0)² / Σi(xi-x̄)²]^(n/2) ≤ c
>
>
>
> ⇔ 1/c ≤ [Σi(xi-μ0)² / Σi(xi-x̄)²]^(n/2)
>
>
>
> ⇔ (1/c)^(2/n) ≤ [Σi(xi-μ0)² / Σi(xi-x̄)²]
>
>
>
> ⇔ (1/c)^(2/n) ≤ [Σi(xi-μ0)² / [(n-1)S²/n]]
>
>
>
> ⇔ (1/c)^(2/n) ≤ [Σi(xi-μ0) / (S/√n)]² / (n-1)
>
>
>
> ⇔ (n-1)/c^(2/n) ≤ [Σi(xi-μ0) / (S/√n)]²
>
>
>
> ⇔ (n-1)/c^(2/n) ≤ [(Σixi-nμ0) / (S/√n)]²
>
>
>
> ⇔ (n-1)/c^(2/n) ≤ [n (x̄-μ0) / (S/√n)]²
>
>
>
> ⇔ (n-1)/n²c^(2/n) ≤ [(x̄-μ0) / (S/√n)]²
>
>
>
> Vì đang xét μ0 < x̄ →  (x̄-μ0) / (S/√n) > 0
>
>
>
> ..⇔ √[(n-1)/n²c^(2/n)] ≤ (x̄-μ0) / (S/√n)
>
>
>
> Đặt vế trái là c', ta có LRT test rule khi μ0 < x̄:
>
>
>
> reject H0 khi (x̄-μ0) / (S/√n) > c'
>
>
>
> Nếu đặt W(𝐗) = (X̄-μ0) / (S/√n) thì chính là ta đang có một statistic W(𝐗) mà khi nó càng
> lớn thì càng cung cấp evidence cho việc reject H0 / accept H1.
>
>
>
> (Chú ý rằng nó không phải là T-statistic, vì công thức phải là (X̄-μ) / S/√n cơ)
>
>
>
> Rồi, theo theorem 8.3.27, khi nào mà ta đã có W(𝐗) là statistic mà càng lớn càng cung cấp bằng
> chứng để reject H0 / accept H1 thì ta có thể xây dựng valid p-values bằng cách:
>
>
>
> p(𝐱) = sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(𝐱))
>
>
>
> = sup_{(μ, σ²):μ≤μ0} P_(μ, σ²)((X̄-μ0) / (S/√n) ≥ W(𝐱))
>
>
>
> Xét event (X̄-μ0) / (S/√n) ≥ W(𝐱)
>
>
>
> ⇔ (X̄-μ+μ-μ0) / (S/√n) ≥ W(x)
>
>
>
> ⇔ (X̄-μ) / (S/√n) + (μ-μ0) / (S/√n) ≥ W(x)
>
>
>
> ⇔ Tn-1(𝐗) ≥ W(x) - (μ-μ0) / (S/√n)
>
>
>
> ⇔ Tn-1(𝐗) ≥ W(x) + (μ0-μ) / (S/√n)
>
>
>
> Nên p(𝐱) = sup_{(μ, σ²):μ≤μ0} P_(μ, σ²)(Tn-1(𝐗) ≥ W(𝐱) + (μ0-μ) / (S/√n))
>
>
>
> Và objective function ở đây là xác suất của một event liên quan đến T-statistic, mà phân phối của nó
> không phụ thuộc μ, σ², mà chỉ phụ thuộc n, nên trong bài toán tối ưu theo hai biến này, nó là
> constant nên ta bỏ đi subscript của P.
>
>
>
> Chú ý là chưa bỏ cái sup vì vẫn còn dính (μ0-μ) / (s/√n) có phụ thuộc μ
>
>
>
> ⇨ p(𝐱) = sup_{(μ, σ²):μ≤μ0} P(Tn-1(𝐗) ≥ W(𝐱) + (μ0-μ) / (s/√n))
>
>
>
> Vì đang xét trong các μ ≤ μ0 ⇨ μ0 - μ ≥ 0 ⇨ (μ0-μ) / (s/√n) ≥ 0
>
>
>
> Do đó P(Tn-1(𝐗) ≥ W(𝐱) + (μ0-μ) / (S/√n)) ≤ P(Tn-1(𝐗) ≥ W(𝐱))
>
>
>
> điều này là do diện tích của phần bên phải đồ thị hàm pdf của T-statistic từ mốc W(x) + a trở đi với a
> dương thì luôn nhỏ hơn diện tích phần bên phải đồ thị từ mốc W(x) trở đi
>
>
>
> Vậy p(𝐱) = sup_{(μ, σ²):μ≤μ0} P(Tn-1(𝐗) ≥ W(𝐱) + (μ0-μ) / (s/√n)) = P(Tn-1(𝐗) ≥
> W(𝐱))
>
>
>
> Viết lại: p(𝐱) = P(Tn-1(X) ≥ W(𝐱)) = P(Tn-1(𝐗) ≥ (x̄-μ0) / (s/√n))
>
>
>
> hay p(𝐗) = P(Tn-1(X) ≥ (X̄-μ0) / (S/√n))

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **68/100** · ✗ Fix first
>
> Bạn nắm rất tốt ý tưởng tổng thể từ việc tìm MLE có ràng buộc, thiết lập tỉ số LRT cho đến chặn trên xác suất để tính p-value. Tuy nhiên, bước biến đổi đại số từ tổng bình phương sang bình phương của tổng là một lỗi toán học nghiêm trọng làm sai lệch phép dẫn xuất phân phối kiểm định.
>
> **🔴 Critical issues**
>
> **1.** *"⇔ (1/c)^(2/n) ≤ [Σi(xi-μ0)² / [(n-1)S²/n]]

⇔ (1/c)^(2/n) ≤ [Σi(xi-μ0) / (S/√n)]² / (n-1)"*
>
> Lỗi biến đổi sai bản chất: Bạn đã đồng nhất tổng các bình phương với bình phương của một tổng, tức là coi $\sum (x_i - \mu_0)^2 = [\sum (x_i - \mu_0)]^2$. Biến đổi đúng phải dựa trên phân tích đại số $\sum (x_i - \mu_0)^2 = \sum (x_i - \bar{x})^2 + n(\bar{x} - \mu_0)^2 = (n-1)S^2 + n(\bar{x} - \mu_0)^2$, từ đó tỉ số mới là $1 + \frac{1}{n-1} W(x)^2$.
>
>
> **🟡 Minor issues**
>
> **1.** *"⇨ p(𝐱) = sup_{(μ, σ²):μ≤μ0} P(Tn-1(𝐗) ≥ W(𝐱) + (μ0-μ) / (s/√n))"*
>
> Trong biểu thức xác suất, mẫu số phải là biến ngẫu nhiên $S$ (viết hoa), không phải giá trị quan sát $s$ (viết thường). Sách gốc nhấn mạnh $(\mu_0 - \mu)/(S/\sqrt{n})$ là một biến ngẫu nhiên không âm, do đó biến cố con dẫn đến bất đẳng thức xác suất theo tính chất đơn điệu của độ đo xác suất, chứ không đơn thuần là dịch chuyển một mốc hằng số $a$ cố định trên trục số.
>
> **2.** *"= - (n/2) (1/σ²) - (1/2)Σi[(xi-μ)²] [-1/σ²]²"*
>
> Lỗi ký hiệu đạo hàm: Đạo hàm của $1/\sigma^2$ theo $\sigma^2$ là $-1/(\sigma^2)^2$, viết $[-1/\sigma^2]^2$ dễ gây hiểu nhầm thành $(-1/\sigma^2)^2 = +1/(\sigma^2)^4$.
>
>
> **✓ Strengths**
> - Tự lực giải chi tiết bài toán tối ưu có ràng buộc để tìm restricted MLE thay vì chỉ trích dẫn kết quả có sẵn.
> - Hiểu chính xác lý do LRT không bác bỏ $H_0$ khi $\bar{x} < \mu_0$ (tỉ số likelihood đạt giá trị 1).
> - Nắm vững logic chuẩn hóa để đưa về thống kê $T_{n-1}$ khi tính supremum của xác suất dưới $H_0$.
>
> **💡 Deeper notes**
> - Bất đẳng thức $P(T_{n-1} \ge W(x) + Y) \le P(T_{n-1} \ge W(x))$ với $Y = (\mu_0 - \mu)/(S/\sqrt{n}) \ge 0$ luôn đúng cho mọi biến ngẫu nhiên $Y \ge 0$ hầu chắc chắn, vì biến cố $\{T_{n-1} \ge W(x) + Y\} \subseteq \{T_{n-1} \ge W(x)\}$.

<br>

<a id="node-e7v2aj1"></a>

###### Conditional p-values — constructing p-values given a sufficient statistic
<sub>p-value điều kiện — xây dựng p-value khi có thống kê đủ</sub>

<p align="center"><kbd><img src="assets/ka1ajflr28g.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là nói về một phương pháp định nghĩa p-value, dựa trên một sufficient statistic. Cho
> S(𝐗) là một sufficient statistic, của model {f(𝐱|θ): θ ∈ Θ0}.
>
>
>
> Dừng lại để recall về định nghĩa của sufficient statistic: T(𝐗) được gọi là sufficient statistic
> nếu conditional distribution của random sample 𝐗, conditioned on T(𝐗), không còn phụ
> thuộc param θ nữa.
>
>
>
> Như đã nói, giả sử ta có W(𝐗) là statistic mà giá trị của nó càng lớn thì càng cung cấp bằng
> chứng cho việc accept H1. Và theorem (8.3.27) hồi nãy sẽ cho phép ta nói p(𝐱) =
> sup_θ∈Θ0 P_θ(W(𝐗) ≥ W(𝐱)) là một valid p-values
>
>
>
> Chứng minh cực nhanh:
>
>
>
> Chọn một giá trị fixed θ ∈ Θ0:
>
>
>
> Đặt hàm p_θ(𝐱) = P_θ(-W ≤ -W(𝐱))
>
>
>
> Nếu gọi F_θ(w) là cdf của -W, thì theo định nghĩa của cdf, F_θ(w) = P_θ(-W ≤ w)
>
>
>
> ⇨ p_θ(x) với định nghĩa trên chính là F_θ(-W(𝐱))
>
>
>
> Lấy cái hàm này ap lên **X, ta được một rv:** p_θ(𝐗) = F_θ(-W(𝐗)) hay F_θ(-W)) thì theo
> PIT: với θ đã biết, fixed, thì P_θ(-W ≤ w) là cdf của distribution sinh ra  W(𝐗) → p_θ(𝐗) là
> uniform.
>
>
>
> Nhấn mạnh: biết, fixed, θ, thì P_θ(-W(𝐗) ≤ -w) chính là cdf của rv W(𝐗) nên cái hàm
> p_θ(𝐱) với định nghĩa là P_θ(-W(𝐗) ≤ -w) chính là cdf của W, nên lấy cái hàm này áp lên
> chính W(𝐗) thì ta phải có uniform.
>
>
>
> Và cần nhấn mạnh lần nữa, trong những lập luận trên, ta cho rằng / xét một giá trị fixed, đã
> biết của θ, tức là p_θ(𝐗), tuy dính đến θ nhưng phải coi như đã biết θ. Và khi đó p_θ(𝐗)
> mới là hàm áp lên random sample **X nên là statistic.**
>
>
>
> Rồi, lúc này, xét P(p_θ(𝐗) ≤ α), và về kí hiệu phải có thêm θ để chỉ cái này cũng sẽ đang
> dựa trên giá trị θ fixed ở trong p_θ: P_θ(p_θ(𝐗) ≤ α). Thì lúc này vì p_θ(𝐗) là uniform
> (tạm bỏ qua cái vụ stochastic) nên ta sẽ có kết quả này sẽ ≤ α:
>
>
>
> P_θ(p_θ(𝐗) ≤ α) ≤ α
>
>
>
> Rồi, đến đây, vì ta bắt đầu lập luận với một giá trị θ fix nhưng bất kì trong Θ0, (và chú ý cái
> chính là yếu tố fix, còn Θ0, hay Θ0c thì LẬP LUẬN TRÊN VẪN ĐÚNG) nên dĩ nhiên nếu ta lấy
> max thì nó vẫn đúng, tức là:
>
>
>
> Tiếp, ta mới xét p(𝐗) = sup_θ'∈Θ0 p_θ'(𝐗).
>
>
>
> Lúc này chú ý, p(𝐗) là một rv không phụ thuộc θ gì nữa. So với p_θ(𝐗) sẽ là một statistic
> (uniform) với giả định là gắn với một giá trị θ cụ thể kìa. còn p(𝐗) vì cái sup nên nó đã hoàn
> toàn không còn dính gì tới θ nữa rồi.
>
>
>
> Và dùng lập luận xác suất ta chứng minh P_θ(p(𝐗) ≤ α) cũng ≤ α (chú ý, tuy p(𝐗) không
> dính đến θ, nhưng cái ta đang xét là xác suất của một event liên quan tới nó mà distribution
> của nó, vẫn sẽ phụ thuộc giá trị thật của θ, nên vẫn có θ subscript P)
>
>
>
> Và cho dù là θ có bằng bao nhiêu để làm tham số cho distribution của p(𝐗) thì điều này vẫn
> đúng, cũng chính là ∀ θ ∈ Θ0 P_θ(p(**X)** ≤ α). Vậy **p(X) là valid p-valus**
>
>
>
> -----
>
>
>
> Rồi, qua đây, ta tiếp cận cách khác, dựa trên việc ta có S
>
>
>
> Đặt p(𝐱) = P(W(𝐗) ≥ W(𝐱)|S=S(𝐱))
>
>
>
> Phân tích kí hiệu: Đây là xác suất của event liên quan đến rv W(𝐗), đáng lẽ phải phụ thuộc
> θ: P_θ(W(𝐗) ≥ W(x)|S=S(𝐱)), nhưng vì event này DỰA TRÊN MỘT  STATISTIC S LÀ
> SUFFICIENT TRÊN NULL MODEL, nên nếu chỉ xét event này trên  null model thì phân phối
> dựa trên S của random sample X, sẽ không còn dính đến θ, dẫn đến phân phối của W(X) cũng
> vậy.
>
>
>
> Như vậy có nghĩa là nếu xét một giá trị θ ∈ Θ0 thì:
>
>
>
> P_θ(W(𝐗) ≥ W(𝐱)|S=S(𝐱)) = P(W(𝐗) ≥ W(𝐱)|S=S(𝐱)), và ta có một hàm ko
> dính tới θ, mà ta đặt là p(𝐱)
>
>
>
> Vậy thì vẫn là đang giả sử XÉT MỘT θ CỤ THỂ (fixed) nào đó trong Θ0 thì cái hàm F_θ(w)
> định nghĩa bởi P_θ(-W(𝐗) ≤ -w) sẽ là cdf của -W(𝐗).
>
>
>
> Giờ có thêm vụ dựa trên S=S(𝐱), thì nó vẫn là cdf của -W(𝐗): F_θ,s(-w) = P_θ(-W(𝐗)
> ≤ -w|S=S(𝐱)=s) nhưng như trên đã nói, nó giúp công thức sẽ không còn dính đến θ nữa:
>
>
>
> F_s(-w) = P(-W(𝐗) ≤ -w|S=S(𝐱)=**s**)
>
>
>
> → p(𝐱) = F_s(-w) (vẫn ngầm hiểu là ta đang xét một θ cụ thể)
>
>
>
> Rồi mới áp cái hàm này lên 𝐗: p(𝐗), tức F_s(-W(𝐗)) thì ta có gì:
>
>
>
> Vẫn đang là xét một θ cụ thể, để với θ đó F_θ,s(-w) = P_θ(-W(𝐗) ≤ -w|S=s) là cdf của phân
> phối sinh ra W(𝐗), nên nay áp nó lên rv W(𝐗) thì theo PIT, ta sẽ có một uniform
>
>
>
> → p(𝐗) (mà thật ra là p_θ(𝐗) nhưng chẳng qua nhờ S mà drop θ) sẽ chính là uniform
>
>
>
> ⇨ P_θ(p(𝐗) ≤ α|S=s) ≤ α (nhắc lại, dù p(𝐗) là unform, nhưng phải hiểu là vẫn đang giả
> định xét một fixed θ nên phải có θ dưới P)
>
>
>
> Sau đó ta mới lập luận:
>
>
>
> P_θ(p(𝐗) ≤ α|S=s) ≤ α
>
>
>
> ⇔ P_θ(p(𝐗) ≤ α|S=s)P_θ(S=s) ≤ α P_θ(S=s)
>
>
>
> Và cái này đúng với mọi possible value s của S:
>
>
>
> với mọi s ∈ range S: P_θ(p(𝐗) ≤ α|S=s)P_θ(S=s) ≤ α P_θ(S=s)
>
>
>
> Cộng vế theo vế:
>
>
>
> Σs P_θ(p(𝐗) ≤ α|S=s)P_θ(S=s) ≤ Σs α P_θ(S=s)
>
>
>
> ⇔ Σs P_θ(p(X) ≤ α, S=s) ≤ α Σs P_θ(S=s) = α
>
>
>
> ⇔ P_θ(p(𝐗) ≤ α) ≤  α (i)
>
>
>
> Và đang dựa trên việc xét một θ fix nào đó, nhưng mà dù có là bao nhiêu thì vẫn đúng và dĩ
> nhiên là với mọi θ ∈ Θ0 cũng đúng
>
>
>
> Vậy với mọi θ ∈ Θ0:  P_θ(p(𝐗) ≤ α) ≤  α  → p(𝐗) valid p-value.
>
>
>
> Thì cái mấu chốt là, sở dĩ đang xét θ cụ thể nhưng p(𝐗) có thể không dính tới θ là vì thằng
> S. Khiến cho  khi xét giá trị θ cụ thể ở đâu trong Θ0, nơi S sufficient thì cái hàm mà ta đặt cho
> p(𝐗), là P_θ(-W(𝐗) ≤ -w|S=s) mới không còn dính tới θ.
>
>
>
> Chứ giả sử ta xét θ cụ thể nhưng nằm trong Θ0c, nơi đó S ko sufficient thì cái hàm này
> P_θ(-W(𝐗) ≤ -w|S=s) SẼ VẪN PHẢI DÍNH θ
>
>
>
> LÚC NÀY, VỚI θ CỤ THỂ ĐÓ, THÌ TA VẪN CÓ CDF CỦA W. F_θ,s(-w) và đem áp lên
> -W(𝐗) thì ta vẫn có uniform: F_θ,s(-W(𝐗))
>
>
>
> Hay p_θ(𝐗) = F_θ,s(-W(𝐗)) sẽ vẫn là uniform
>
>
>
> và P_θ(p_θ(𝐗) ≤ α|S=s) sẽ vẫn ≤ α (1)
>
>
>
> Nhưng rồi nếu muốn làm tiếp, ta phải xét cái sup, chứ nếu không không thể có một p(𝐗) rũ
> bõ θ đi được.
>
>
>
> ====
>
>
>
> Rồi, vậy thì tại sao nếu dùng S sufficient trên full model thì ta có cái test có β thấp mà nếu S
> chỉ sufficient trên null model thì test sẽ không bị vậy.
>
>
>
> β là P_θ(reject H0)
>
>
>
> Nếu S sufficient trên cả Θ0c thì lập luận tiếp (1):
>
>
>
> Xét θ fix trong Θ0c. nơi S cũng sufficient thì (1) thành:
>
>
>
> P_θ(p(𝐗) ≤ α|S=s) sẽ vẫn ≤ α
>
>
>
> Và như vậy cái p(𝐗) mà ta đặt bởi P_θ(-W(𝐗) ≤ -w|S=s) sẽ có tính chất này trên cả Θ0
> và Θ0c
>
>
>
> nên nếu dùng nó làm test: reject H0 khi p(X) ≤ α thì P_θ(reject H0) sẽ ≤ α cho dù θ ∈ Θ0 HAY
> Θ1 → CHÍNH LÀ POWER THẤP (POWER LÀ CHỈ CÁI P_θ(reject H0) khi Θ ∈ Θ0C
>
>
>
> CÒN NGƯỢC LẠI, KHI S CHỈ SUFFICIENT TRÊN NULL MODEL. THÌ CÁI (1) CHẢ THỂ NÀO
> BỎ CÁI θ CỦA p_θ(𝐗) đi ĐỂ MÀ XUẤT HIỆN CÁI THĂNG p(𝐗) CẢ. CÓ NGHĨA LÀ LẬP
> LUẬN "UNIFORM" VẪN ĐÚNG, NHƯNG TA KHÔNG CÓ QUYỀN BỎ ĐI θ TRONG p_θ(𝐗)
> ĐỂ MÀ CÓ CÁI p(𝐗). NÊN ĐIỀU ĐÓ CÓ NGHĨA LÀ:
>
>
>
> LÚC NÀY P_θ(p(𝐗) ≤ α|S=s) HOÀN TOÀN CÓ THỂ > α
>
>
>
> NHẮC LẠI NHÉ: với θ cụ thể thuộc H1, thì ta VẪN CÓ
>
>
>
> P_θ(p_θ(𝐗) ≤ α|S=s) ≤ α với p_θ(𝐗) = F_θ,s(W(𝐗)) (ii)
>
>
>
> **NHƯNG!!!**
>
>
>
> P_θ(p(𝐗) ≤ α|S=s) với p(𝐗) CÓ CÁI **CÔNG THỨC KHÔNG CÒN DÍNH TỚI θ** NHỜ S
> THÌ **HOÀN TOÀN CÓ QUYÈN > α**
>
>
>
> NÊN CÁI RẮC RỐI Ở CHỖ NÀY ĐÂY: p(𝐗) với p_θ(𝐗) là **HOÀN TOÀN KHÁC NHAU**
>
>
>
> p(𝐗) cũng là cái mà ta có của F_θ,s(W(X)) hay P_θ(W=w|S=s)|w=W(𝐗) NHƯNG MÀ LÀ
> KHI TA XÉT θ CỤ THỂ TRONG Θ0, NƠI ĐÓ S SUFFICIENT NÊN GIÚP DROP HẾT θ
>
>
>
> (kiểu như, giả sử nó là F_θ,s(W(X)) = X² / θ nhưng nhờ s nó chỉ còn X²)
>
>
>
> còn TRONG KHI ĐÓ
>
>
>
> p_θ(𝐗) trong (ii) cũng là cái mà ta có của F_θ,s(W(𝐗))  hay P_θ(W=w|S=s)|w=W(𝐗)
> NHƯNG MÀ LÀ KHI TA VÌ TA XÉT θ CỤ THỂ TRONG Θ1, NƠI ĐÓ S KHÔNG SUFFICIENT
> NÊN KHÔNG ĐƯỢC DROP θ
>
>
>
> (kiểu như, giả sử nó là F_θ,s(W(X)) = X² / θ thì vẫn phải để yên
>
>
>
> nên X²/ θ HOÀN TOÀN KHÁC X²)

**🔗 See also:** [Definition 6.2.1 — formal statement](./62_the_sufficient_principle.md#node-aog81op)

<br>

<a id="node-29b2q27"></a>

###### Example 8.3.31 — formulating Fisher's exact test via conditioning
<sub>Ví dụ 8.3.31 — thiết lập kiểm định chính xác Fisher qua điều kiện hóa</sub>

<p align="center"><kbd><img src="assets/5sz5kd8ia6r.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ nổi tiêng **Fisher's Exact Test**:
>
>
>
> Cho S1, và S2 là independent observation, S1 ~ binomial(n1, p1), S2 ~ binomial(n2,
> p2).
>
>
>
> Bài toán đặt ra là kiểm tra giữa hai hypothesis: H0: p1 = p2 vs H1: p1 > p2 và ta sẽ đi
> xây dựng p-value. Theo cách làm lí thuyết vừa rồi.
>
>
>
> Thế thì đại khái là theo lí thuyết, nếu ta có một statistic S(X) là sufficient trên null
> model thì bằng cách dùng một test statistic W(X) có tính chất "giá trị càng lớn thì càng
> cho thấy bằng chứng nên reject H0 / accept H1", ta có thể xây dựng p(𝐗) = P(W ≥
> W(𝐗) | S = S(𝐱)) và nó chính là một valid p-value.
>
>
>
> Ở đây, đầu tiên phải chỉ ra đâu là statistic có tính sufficient trên null model.
>
>
>
> Trước tiên phải nhớ lại Factorization theorem, nói rằng nếu pdf/pmf của random
> sample **X có thể được factored thành tích của một hàm của X không phụ  thuộc θ và
> một hàm còn phụ thuộc θ và X nhưng chỉ phụ thuộc X thông qua một function T(x). thì
> T(X) chính là sufficient statistic.**
>
>
>
> Câu hỏi đầu tiên, ở đây (S1, S2) có phải là random sample không?
>
>
>
> → Nhớ lại định nghĩa của random sample size n: là bộ các random variable X1,..Xn là
> kết qủa quan sát một yếu tố ngẫu nhiên nào đó, mà quá trình lấy quan sát được thực
> hiện  sao cho chúng độc lập nhau (independent), và đều có chung một distribution
> (identically distributed)
>
>
>
> Theo đó thì mình nghĩ S1, S2 chỉ gọi là một random sample size n=2 nếu  n1=n2,
> p1=p2. vì như vậy mới thỏa "identically distributed"
>
>
>
> **TUY NHIÊN, FACTORIZATION THEOREM CHỈ YÊU CẦU TA CÓ MỘT SAMPLE X,
> CHỨ KHÔNG CẦN PHẢI LÀ RANDOM SAMPLE X**.
>
>
>
> Có nghĩa là nếu chỉ ra rằng joint pdf/pmf random variable vector **S** = (S1, S2) có
> thể factored như trên thì vẫn áp dụng được để tìm sufficient statistic.
>
>
>
> Vậy xét joint pdf của S1,S2:
>
>
>
> f(s1,s2|n1,p1,n2,p2), vì S1 và S2 independent, nên joint pdf = tích marginal pdf:
>
>
>
> = f(s1|n1,p1) f(s2|n2,p2)
>
>
>
> = (n1 choose s1)p1^s1(1-p1)^(n1-s1) (n2 choose s2)p2^s2(1-p2)^(n2-s2)
>
>
>
> = p1^s1(1-p1)^(n1-s1) p2^s2(1-p2)^(n2-s2) (n1 choose s1)(n2 choose s2)
>
>
>
> Rồi, tới đây, nhớ là ta muốn tìm một sufficient statistic trên null model. Tức là sao, tức
> là khi xét trường hợp H0 đúng. tức p1 = p2.
>
>
>
> Có nghĩa là ta sẽ giả sử H0 đúng, θ ∈ Θ0 để có p1 = p2 = p
>
>
>
> lúc này:
>
>
>
> f(s1,s2|n1,p1,n2,p2) = f(s1,s2|n1,n2,p)
>
>
>
> = p^s1(1-p)^(n1-s1) p^s2(1-p)^(n2-s2) (n1 choose s1)(n2 choose s2)
>
>
>
> = p^(s1+s2) (1-p)^(n1-s1+n2-s2) (n1 choose s1)(n2 choose s2)
>
>
>
> = p^(s1+s2) (1-p)^[n1+n2-(s1+s2)] (n1 choose s1)(n2 choose s2)
>
>
>
> Và nếu đặt h(s1,s2) = (n1 choose s1)(n2 choose s2), đây là function của **X (**s1, s2)
> không phụ thuộc θ (p)
>
>
>
> và g(T(s1,s2)|n1,n2,p) = p^(s1+s2) (1-p)^[n1+n2-(s1+s2)], đây là function của s1,s2,
> n1,n2,p nhưng chỉ phụ thuộc s1,s2 thông qua T(s1,s2) = s1+s2.
>
>
>
> Vậy theo factorization theorem: T(S1+S2) = S1 + S2 chính là sufficient statistic, và
> đang xét trên null model nên ta có S1 + S2 là sufficient statistic trên null model.
>
>
>
> Nói thêm, nó có sufficient trên full model không?
>
>
>
> Câu trả lời là, nếu xét trên H1, thì p1 khác p2, nên ta sẽ không có cái vụ gom lại mà
> chỉ vẫn là = p1^s1(1-p1)^(n1-s1) p2^s2(1-p2)^(n2-s2) (n1 choose s1)(n2 choose s2)
>
>
>
> Nếu xét hàm p1^s1(1-p1)^(n1-s1) p2^s2(1-p2)^(n2-s2) (n1 choose s1)(n2 choose s2)
>
>
>
> Thì chẳng thể hiện cái trên thành dạng g(T(s1+s2)|n1,n2,p1,p2)
>
>
>
> Do đó, S1+S2 không phải là sufficient trong full model mà chỉ trong null model.
>
>
>
> Rồi, nhiệm vụ tiếp theo là chỉ ra cái test statistic W(S1,S2) nào đó mà dựa trên S1+S2
> = s (tức là giá trị cụ thể của sufficient statistic T(S1,S2) = S1+S2) thì khi  nó càng lớn
> thì càng cung cấp bằng chứng cho H1: p1 > p2.
>
>
>
> Câu trả lời chính là S1.(hay W(S1,S2) = S1). Vì sao?
>
>
>
> Là vì khi dựa trên giá trị cụ thể T(S1,S2) = S1+S2 = s thì rõ ràng là S1 mà càng lớn thì
> càng cho thấy rằng p1 > p2, tức là nên accept H1.
>
>
>
> Như vậy theo lý thuyết vừa rồi nói rằng:
>
>
>
> p(s1,s2) = P(W ≥ W(s1,s2) | T(S1,S2) = s)
>
>
>
> = P(S1 ≥ s1 | T = s)
>
>
>
> chính là valid **p-value function**
>
>
>
> tức là p-value statistic là ÁP CÁI FUNCTION NÀY LÊN S1, S2
>
>
>
> Chia ra 2 bước cho bớt lú
>
>
>
> BƯỚC 1) Ta lấy CÁI **HÀM SỐ** p(s1, s2) = P(S1 > s1|S1+S2=s):
>
>
>
> GÍA TRỊ CỦA NÓ LÀ **XÁC SUẤT CỦA SỰ KIỆN S1 ≥ s1 DỰA TRÊN QUAN SÁT** T
> = s.
>
>
>
> **giá trị** của xác suất này dĩ nhiên sẽ **phụ thuộc s1 đưa vào**, cũng như là **bản
> thân phân phối của S1**.
>
>
>
> Và gs nói dựa trên T = s, thì **phân phối của S1 này  thật sự sẽ là một
> hypergeometric**, và distribution của nó HOÀN TOÀN KHÔNG PHỤ THUỘC p nữa,
> MINH CHỨNG CHO VIỆC **DỰA TRÊN T(S1+S2) THÌ p(s1,s2) KHÔNG CÒN DÍNH
> TỚI p**
>
>
>
> Để rồi xác suất của event S1 ≥ s1 dựa trên T = s sẽ tính như sau:
>
>
>
> ta sẽ đơn giản là **tính tổng của pmf tại các giá trị khả dĩ của S1 mà ≥ s1**:
>
>
>
> P(S1 ≥ s1|T=s) Σ{u ∈ range S1, u ≥ s1} f(u|T=s)
>
>
>
> BƯỚC 2) Áp lên (S1,S2): để có P(S1 ≥ s1 | T = s) | s1=S1,s2=S2
>
>
>
> chính là Σ{u ∈ range S1, u ≥ S1} f(u|T=S1+S2),
>
>
>
> đây chính là **p-value Statistic**: p(S1,S2) = Σ{u ∈ range S1, u ≥ S1} f(u|T=S1+S2),

**🔗 See also:** [Theorem 6.2.6 — statement and necessary condition proof](./62_the_sufficient_principle.md#node-dyi91g8)

<br>

<a id="node-7n5m9pk"></a>

###### Loss optimality — decision-theoretic framework for hypothesis testing
<sub>Tối ưu tổn thất — khung lý thuyết quyết định cho kiểm định giả thuyết</sub>

<p align="center"><kbd><img src="assets/z6ij0ou3erp.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là ở đây nói rằng bên cạnh việc dùng power function để so sánh các
> hypothesis test, thì cũng có thể dùng một công cụ khác: decision  theoretic
> analysis, hay ngắn gọn là loss function, đã được nhắc đến ở phần 7.3.4
>
>
>
> Nhớ lại trong phần đó, ta trong bối cảnh muốn đánh giá một point estimator
> thì đại khái là khi đó gs đã dạy ta vài thứ về các khái niệm liên quan đến
> decision theory. như action space, như loss function.
>
>
>
> Còn nhớ đại khái là trong bài toán point estimation, thì có thể coi action space
> là không gian các point estimation, mà một point estimation - hành động đưa
> ra dự đoán về θ, chính là một hành động trong action space.
>
>
>
> Và từ đó, ta có khái niệm loss function, kí hiệu L(θ, δ(𝐗)) được xây dựng
> để  phản ảnh mức độ sai khác của action (point estimation) và target (true
> value của θ)
>
>
>
> Sau đó, ta có khái niệm risk function, được định nghĩa là R(θ,δ) = E_θ[L(θ,
> δ(𝐗)] để rồi đại khái là ta có thể đánh giá estimator theo tiêu chí risk
> function.
>
>
>
> Vậy thì quay lại đây, trong bài toán hypothesis testing, thì đại khái là ta có thể
> dễ thấy là chỉ có hai action trong action space: accept hoặc reject H0. Để rồi
> ta kí hiệu A = {a0, a1} với a0 là hành động accept H0, a1 là hành động accept
> H1.
>
>
>
> Đặt δ(𝐱) là decision rule nhận vào các giá trị khả dĩ của 𝐗 và trả ra một
> trong hai output là a0 hoặc a1 (cái này mình hiểu chỉ là cách thể hiện của test
> rule, vì thực chất cái test cũng chỉ là một decision function, dựa vào giá trị của
> 𝐗 mà đưa ra kết luận accept hay reject H0)
>
>
>
> Từ đó, gọi tập {x: δ(𝐱) = a0} là acceptance region và {x: δ(𝐱) = a1} là
> rejection  region. (hoàn toàn không có gì mới, vì rejection region mình thấy
> bữa giờ cũng chỉ là {𝐱: reject H0}
>
>
>
> Rồi, thế thì, như đã nói ở trên, loss function sẽ là hàm L(θ, δ(𝐗)) phản ánh
> sai khác của action và target. Mà trong bài toán này, action chỉ là một trong hai
> {a0, a1} nên ta sẽ thấy loss function cũng chỉ là mang trong hai giá trị sau
>
>
>
> L(θ, a0) và 
>
>
>
> L(θ, a1)
>
>
>
> (tức là khác với bài toán point estimation, nơi δ(𝐗) có thể có nhiều giá trị vì
> không gian Θ có nhiều giá trị của θ)
>
>
>
> Và mục tiêu của loss function, nhắc lại lần nữa là phản ánh được sự sai lệch
> giữa action và target: tức là phải cao khi action và target lệch nhau: đó là khi
> θ ∈ Θ0 trong khi action = a1 (reject H0), hoặc ngược lại θ ∈ Θ0c trong khi action
> = a0 (accept H1).
>
>
>
> Và cách xây dựng đơn giản nhất là cho Loss = 1 khi sai lệch và 0 khi không sai,
> đó chính là khi ta có cái gọi là "0-1 LOSS":
>
>
>
> L(θ, a0) = 0 khi θ ∈ Θ0 hoặc = 1 khi θ ∈ Θ0c
>
>
>
> L(θ, a1) = 1 khi θ ∈ Θ0 hoặc = 0 khi θ ∈ Θ0.

<br>

<a id="node-wm8y6m7"></a>

###### Loss optimality — definition of generalized 0-1 loss
<sub>Tối ưu tổn thất — định nghĩa hàm tổn thất 0-1 tổng quát</sub>

<p align="center"><kbd><img src="assets/oazgcvfcvdr.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì cái này dễ hiểu là một dạng loss rất đơn giản, VÌ NÓ ĐÁNH ĐỒNG
> MỨC ĐỘ NGHIÊM TRỌNG KHI MẮC SAI LỆCH Ở HAI LOẠI.
>
>
>
> Để có một loss phức tạp hơn, ta cho giá trị của loss khi sai lệch ở mỗi loại
> khác nhau: Để có cái gọi là GENERALIZED 0-1 LOSS:
>
>
>
> L(θ, α0) = 0 khi θ ∈ Θ0 hoặc cII khi θ ∈ Θ0c (cII là giá trị loss khi ta mắc sai lầm
> là accept H0 trong khi đáng ra phải reject H0, đây chính là Type II error)
>
>
>
> L(θ, α1) = cI khi θ ∈ Θ0 hoặc 0 khi θ ∈ Θ0c (cI là giá trị loss khi ta mắc sai lầm là
> reject H0 trong khi đáng ra phải accept H0, đây còn nhớ, chính là Type I error)

<br>

<a id="node-zzb4ycu"></a>

###### Loss optimality — calculating the risk function under 0-1 loss
<sub>Tối ưu tổn thất — tính hàm rủi ro dưới hàm tổn thất 0-1</sub>

<p align="center"><kbd><img src="assets/phaomwh7qyf.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, vậy thì risk function L(θ, δ(𝐗)) sẽ tính thế nào?
>
>
>
> Như vừa ôn lại, mình đã biết risk function được định nghĩa là hàm mà với một
> giá trị θ và một decision rule δ nó cho thấy giá trị trung bình của loss tạo  bởi
> cái rule này
>
>
>
> R(θ, δ) = E_θ(L(θ, δ(𝐗))
>
>
>
> Dừng lại chút để recall lại việc tính kì vọng.
>
>
>
> L(θ, δ(𝐗) là cái gì: với giá trị đã biết của θ, thì nó chính là một function của
> δ(𝐗) nên cũng là của 𝐗, nên nó là một statistic, cũng là một random
> variable, nên có quyền tính kì vọng.
>
>
>
> Và còn nhớ LOTUS, cho ta công cụ để tính Eg(X) mà không cần dùng / tìm
> distribution của g(X): ∫g(x)f(x|θ)dx hay Σ g(x)f(x|θ)dx
>
>
>
> ⇨ ở đây L(θ, δ(𝐗)) là một discrete random variable mang hai giá trị là cI
> hoặc cII (chú ý là với input θ, ta đã biết θ thuộc Θ0 hay Θ0c)
>
>
>
> Nếu θ ∈ Θ0:
>
>
>
> E_θ(L(θ, δ(𝐗)) = L(θ, a1) P_θ(δ(𝐗) = a1) + L(θ, a0) P_θ(δ(𝐗) = a0)
>
>
>
> = cI P_θ(δ(𝐗) = a1) + 0 P(δ(𝐗) = a0)
>
>
>
> = cI P_θ(δ(𝐗) = a1)
>
>
>
> Vậy đây chính là cI P_θ(reject H0) = cI P_θ(𝐗 ∈ R) chính là định nghĩa của
> power β(θ)
>
>
>
> ⇨ **R(θ, δ) = cI β(θ)**
>
>
>
> Nếu θ ∈ Θ0c:
>
>
>
> E_θ(L(θ, δ(𝐗)) = L(θ, a1) P_θ(δ(𝐗) = a1) + L(θ, a0) P_θ(δ(𝐗) = a0)
>
>
>
> = 0 P_θ(δ(𝐗) = a1) + cII P_θ(δ(𝐗) = a0)
>
>
>
> = cII P_θ(δ(𝐗) = a0)
>
>
>
> = cII (1 - P_θ(δ(𝐗) = a1))
>
>
>
> **R(θ, δ) = cII (1 - β(θ))**

<br>

<a id="node-o7dx7qm"></a>

###### Example 8.3.32 — power derivation for the one-sided UMP test
<sub>Ví dụ 8.3.32 — thiết lập lực cho kiểm định UMP một phía</sub>

<p align="center"><kbd><img src="assets/6githtales9.png" width="80%"></kbd></p>

> [!NOTE]
> xét ví dụ này, cho X1,...Xn là random sample ~ n(μ, σ²) với σ² đã biết. Gs nói ví dụ 8.
> 3.15 mình đã cùng nhau xây dựng cái UMP test của bài toán testing giữa H0: θ ≥ θ0 vs
> H1: θ < θ0.
>
>
>
> Nhớ UMP test là gì ko? Đó là uniformly most power test, tức là cái test có: với mọi  θ ∈
> Θ0c thì β(θ) ≥ β'(θ) là power của mọi test khác trong class C
>
>
>
> Và cái UMP test của bài toán này là test có rule: reject H0 khi (X̄ - θ0) / (σ/√n) <
> -z_α.
>
>
>
> power của test này, P_θ(𝐗 ∈R)
>
>
>
> đương nhiên là P_θ((X̄(𝐗) - θ0) / (σ/√n) < -z_α)
>
>
>
> Xét cái event:
>
>
>
> (X̄(𝐗) - θ0) / (σ/√n) < -z_α
>
>
>
> ⇔ (X̄ - θ + θ - θ0) / (σ/√n) < -z_α
>
>
>
> ⇔ (X̄ - θ) / (σ/√n) + (θ - θ0) / (σ/√n) < -z_α
>
>
>
> ⇔ (X̄ - θ) / (σ/√n) < -z_α - (θ - θ0) / (σ/√n)
>
>
>
> Lặp lại lập luận quen thuộc:
>
>
>
> Ta đã biết X̄ của random sample X1,...Xn ~ normal(θ, σ²) thì X̄ ~ n(θ, σ²/n)
>
>
>
> mà normal là một thành viên của location scale family với location trùng với mean và
> scale trùng với standard deviation.
>
>
>
> Mà ta đã có một theorem rằng với location scale family rằng nếu X là thành viên ứng
> với location μ và scale σ thì X - μ / σ sẽ là thành viên chuẩn (location 0, scale 1)
>
>
>
> Vậy (X̄ - θ) / σ/√n chính là một rv có distribution là standard member, của họ
> location scale normal ⇨ mà như đã nói với normal thì location là mean và scale là σ ⇨
> (X̄ - θ) / σ/√n ~ normal(0,1)
>
>
>
> Vậy xác suất P(X̄(𝐗) - θ0) / (σ/√n) < -z_α)
>
>
>
> = P(Z < - z_α - (θ - θ0) / (σ/√n)) với Z ~ normal(0,1)
>
>
>
> Dĩ nhiên giá trị của nó sẽ là phần diện tích bên trái mốc -z_α - (θ - θ0) / (σ/√n) của đồ thị
> hàm pdf của normal(0,1)
>
>
>
> với việc hàm R(θ, δ(𝐗)) = cI β(θ) khi θ ∈ Θ0, tức θ0 ≤ θ và cII (1- β(θ)) khi θ ∈ Θ0c
> tức θ ≤ θ0 thì mình sẽ thấy thế này:
>
>
>
> Khi θ đi từ -inf → θ0. đây là giai đoạn θ ∈ Θ0c, → R = cII (1 - β(θ))
>
>
>
> với việc θ tăng dần lên θ0. thì θ0, (θ - θ0) / (σ / √n) sẽ tăng từ -inf → 0 và
>
>
>
> [-(θ - θ0) / (σ/√n)] giảm dần từ +inf → 0, đồng nghĩa là cái ngưỡng để lấy phần diện tích
> nói trên sẽ chạy từ phải (+inf) sang trái đến mốc -z_α, khiến phần diện tích bên trái nhỏ
> lại từ 1 về P(Z < -z_α) = α
>
>
>
> Và cII (1 - β(θ)) sẽ tăng dần lên từ -inf lên cII(1 - α)
>
>
>
> Vậy nếu vẽ đồ thì R vs θ0, (θ - θ0) / (σ / √n) sẽ tăng từ -inf → 0 thì:
>
>
>
> ⇨ (θ - θ0) / (σ / √n) tăng từ -inf → 0 thì R sẽ tăng từ 0 → cII(1 - α).
>
>
>
> Khi θ đi từ θ0 → inf, trong giai đoạn này θ ∈ Θ0, R = cI β(θ) và lúc này (θ - θ0) / (σ / √n)
> sẽ tăng từ 0 lên inf. Đồng nghĩa [-(θ - θ0) / (σ/√n)] sẽ giảm từ 0 → -inf, khiến cái
> ngưỡng để lấy diện tích sẽ chạy từ -z_α về bên trái → diện tích nhỏ đi từ cI P(Z < - z_α)
> = cI α xuống 0
>
>
>
> ⇨ (θ - θ0) / (σ / √n) tăng từ 0 → inf thì R sẽ giảm từ cI α về 0.
>
>
>
> Và bước nhảy tại 0 là do chêch lệch giữa cII(1 - α) và cI α

**🔗 See also:** [UMP introduction — concept of uniformly most powerful tests](#node-i8kwc7p)

<br>

<a id="node-n8tzfeq"></a>

###### Example 8.3.32 — graph and behavior of the risk function
<sub>Ví dụ 8.3.32 — đồ thị và đặc tính của hàm rủi ro</sub>

<p align="center"><kbd><img src="assets/flanwb1rv0v.png" width="80%"></kbd></p>

<br>

<a id="node-9giw7k8"></a>

###### Distance loss — accounting for magnitude of parameter discrepancy
<sub>Tổn thất khoảng cách — xét đến độ lệch tham số so với giả thuyết</sub>

<p align="center"><kbd><img src="assets/zzrf9bb45ea.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/o8qo7mz6pzp.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là như ta đã hiểu, với 0-1 loss, thì nó cho rằng mức nghiêm trọng
> của type I error và type II error là như nhau.
>
>
>
> nhưng có thể ta sẽ cho rằng mức nghiêm trọng là khác nhau, ví dụ như bài
> toán  test H1: θ ≤ θ0 vs H0: θ0 ≤ θ
>
>
>
> Giả sử θ > θ0, (tức θ ∈ Θ0, H0 nên được accept) mà ta lại ra δ(𝐗) = a1
> (accept H1) thì dĩ nhiên là đã mắc type I error rồi. tuy nhiên ta có thể cho
> rằng tuy cũng là mắc lỗi loại I nhưng θ thật sự không lớn hơn θ0 là bao thì
> khi đó ta cho rằng cái lỗi loại I này không nghiêm trọng lắm.
>
>
>
> Kiểu như, ta accept H1, tức là ta đoán θ < θ0, nhưng thực tế là θ > θ0, là ta
> đã sai rồi, nhưng nếu thật ra θ chỉ lớn hơn θ0 chút đỉnh thì thật ra mức độ
> khoảng cách giữa dự đoán và sự thật là ko lớn lắm so với việc thật sự θ lớn
> hơn θ0 nhiều.
>
>
>
> Nhưng ngược lại nếu θ bỏ xa θ0, thì cái lỗi loại I này cực kì nghiêm trọng.
> Vậy thì tùy vào θ thật sự cách θ0 bao xa mà cái loss sẽ phản ảnh tình trạng
> nghiêm trọng ít hay nhiều.
>
>
>
> Và một cách đó là cho L(θ, a1) = c(θ - θ0)² khi θ ≥ θ0 hoặc 0 khi θ < θ0
>
>
>
> Ý cuối đại ý là trong cách dùng loss function để đánh giá test thì ta vẫn thấy
> vai trò của β function, nhưng bên cạnh đó có thêm vai trò của weight

<br>

