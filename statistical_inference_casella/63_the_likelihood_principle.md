# 6.3 The Likelihood Principle

📊 **Progress:** `19` Notes | `23` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**19 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Definition 6.3.1 — Likelihood function** · Định nghĩa 6.3.1 — Hàm hợp lý |
| 1 | [Definition 6.3.1 — motivation: likelihood as a data reduction tool](#node-x6wqaks)<br><sub>Định nghĩa 6.3.1 — động lực: hàm hợp lý như công cụ thu gọn dữ liệu</sub> |
| 2 | [Definition 6.3.1 — definition](#node-ttrbtni)<br><sub>Định nghĩa 6.3.1 — định nghĩa</sub> |
| 3 | [Definition 6.3.1 — meaning: discrete case and plausibility](#node-v3l3i2d)<br><sub>Định nghĩa 6.3.1 — Ý nghĩa: trường hợp rời rạc và tính hợp lý</sub> |
| 4 | [Definition 6.3.1 — meaning: continuous case and probability ratio](#node-rzcdx1x)<br><sub>Định nghĩa 6.3.1 — Ý nghĩa: trường hợp liên tục và tỉ số xác suất</sub> |
| | **The Likelihood Principle** · Nguyên lý hợp lý |
| 5 | [Likelihood Principle — motivation: negative binomial PMF derivation](#node-14n5hfc)<br><sub>Nguyên lý hợp lý — động lực: lập luận PMF phân phối nhị thức âm</sub> |
| 6 | [Likelihood Principle — statement and proportionality condition](#node-kr518ye)<br><sub>Nguyên lý hợp lý — phát biểu và điều kiện tỉ lệ</sub> |
| | **Fiducial inference** · Suy luận fiducial |
| 7 | [Fiducial inference — concept](#node-qlgywct)<br><sub>Suy luận fiducial — khái niệm</sub> |
| 8 | [Fiducial inference — example: normal distribution](#node-zz9vhcc)<br><sub>Suy luận fiducial — ví dụ: phân phối chuẩn</sub> |
| | **Evidence function and Formal Sufficiency Principle** · Hàm bằng chứng và nguyên lý thống kê đủ hình thức |
| 9 | [Sufficiency Principle — definition: experiment and evidence function Ev(E, x)](#node-y3ovm38)<br><sub>Nguyên lý thống kê đủ — định nghĩa: thử nghiệm và hàm bằng chứng Ev(E, x)</sub> |
| 10 | [Sufficiency Principle — statement of Formal Sufficiency Principle](#node-hr9vr6y)<br><sub>Nguyên lý thống kê đủ — phát biểu nguyên lý thống kê đủ hình thức</sub> |
| | **Conditionality Principle** · Nguyên lý điều kiện |
| 11 | [Conditionality Principle — statement](#node-42ksxxb)<br><sub>Nguyên lý điều kiện — phát biểu</sub> |
| 12 | [Conditionality Principle — example: mixture of binomial and negative binomial](#node-awo9vdb)<br><sub>Nguyên lý điều kiện — ví dụ: hỗn hợp nhị thức và nhị thức âm</sub> |
| | **Theorem 6.3.5 — Birnbaum's theorem** · Định lý 6.3.5 — Định lý Birnbaum |
| 13 | [Theorem 6.3.5 — statement: formal Likelihood Principle](#node-m3lnwpx)<br><sub>Định lý 6.3.5 — phát biểu: nguyên lý hợp lý hình thức</sub> |
| 14 | [Theorem 6.3.5 — proof: sufficiency and conditionality imply likelihood](#node-vayutvo)<br><sub>Định lý 6.3.5 — chứng minh: tính đủ và tính điều kiện suy ra tính hợp lý</sub> |
| | **Stopping rule principle** · Nguyên lý quy tắc dừng |
| 15 | [Stopping rule — application: equivalence of binomial and negative binomial](#node-5cnv1rr)<br><sub>Quy tắc dừng — ứng dụng: tương đương giữa nhị thức và nhị thức âm</sub> |
| 16 | [Stopping rule — interpretation: sufficiency equivalence in mixture experiment](#node-ft3sp1e)<br><sub>Quy tắc dừng — Ý nghĩa: tương đương thông tin thống kê đủ trong thử nghiệm hỗn hợp</sub> |
| | **Criticisms of the Likelihood Principle** · Phản biện nguyên lý hợp lý |
| 17 | [Criticisms of LP — violations of Formal Sufficiency Principle in practice](#node-3fske3j)<br><sub>Phản biện nguyên lý hợp lý — vi phạm nguyên lý thống kê đủ hình thức trong thực tế</sub> |
| 18 | [Criticisms of LP — model checking and residuals violating sufficiency](#node-bzw6508)<br><sub>Phản biện nguyên lý hợp lý — kiểm tra mô hình và phần dư vi phạm tính đủ</sub> |
| 19 | [Criticisms of LP — criticisms of the Conditionality Principle](#node-s0mg8pj)<br><sub>Phản biện nguyên lý hợp lý — phản biện đối với nguyên lý điều kiện</sub> |

---

<a id="node-exsbikw"></a>

<br>

<a id="node-x6wqaks"></a>

## Definition 6.3.1 — motivation: likelihood as a data reduction tool
<sub>Định nghĩa 6.3.1 — động lực: hàm hợp lý như công cụ thu gọn dữ liệu</sub>

<p align="center"><kbd><img src="assets/1yz66yps2yk.png" width="80%"></kbd></p>

> [!NOTE]
> đây sẽ là một trong những phần quan trọng nhất, đặt nền tảng trực tiếp
> cho machine learning & AI. Mở đầu gs cho biết phần này ta sẽ nói về 
> một loại STATISTIC CỤ THỂ NHƯNG RẤT QUAN TRỌNG, GỌI LÀ
> LIKELIHOOD FUNCTION, mà có thể được dùng để tóm tắt dữ liệu.
>
>
>
> Có nhiều cách dùng nhưng lập luận chủ yếu sẽ được xoay quanh đó là 
> nếu một số nguyên tắc được chấp thuận thì likelihood function PHẢI
> ĐƯỢC DÙNG NHƯ MỘT DATA REDUCTION DEVICE.
>
>
>
> Mình nghĩ: Không khó hiểu khi ở đây lại nói **statistic** là likelihood **function.**
> Vì đã biết định nghĩa của statistic, chỉ là một function, apply lên các random
> variable của random sample.

<br>

<a id="node-ttrbtni"></a>

### Definition 6.3.1 — definition
<sub>Định nghĩa 6.3.1 — định nghĩa</sub>

<p align="center"><kbd><img src="assets/tfg95dmgzu.png" width="80%"></kbd></p>

> [!NOTE]
> đây là lần chính thức đầu tiên học về định nghĩa của likelihood function (những
> lần trước học trong Deep Learning Yoshua Bengio hay Convex Optimization
> S.Boyd không phải là trong khuôn khổ statistic)
>
>
>
> Định nghĩa đó là, cho joint pdf/pmf của một random sample 𝐗 = (X1,...,Xn) là
> f(𝐱|θ), thì nếu biết giá trị của 𝐗 = 𝐱, thì hàm theo θ ĐỊNH NGHĨA BỞI:
>
>
>
> L(θ|𝐱) = f(𝐱|θ) gọi là likelihood function.
>
>
>
> Hoàn toàn dễ hiểu, f(𝐱|θ) với tư cách là pdf/pmf của 𝐗 sẽ nhấn mạnh vào việc
> nếu biết θ, thì với input là **x,** xác suất của event 𝐗=𝐱 là bao nhiêu.Còn hàm L, là hàm theo θ, define như vậy sẽ nhấn mạnh rằng, nếu biết 𝐗=𝐱
> đã xảy ra thì gía trị của f(𝐱|θ) với input là θ sẽ là bao nhiêu. Có nghĩa là ý nghĩa
> của nó, là nếu 𝐗=𝐱 rồi, thì với các θ khác nhau khi f(𝐱|θ) sẽ có các giá trị khác
> nhau, và lấy giá trị đó đặt là hàm L(θ|𝐱).

<br>

<a id="node-v3l3i2d"></a>

#### Definition 6.3.1 — meaning: discrete case and plausibility
<sub>Định nghĩa 6.3.1 — Ý nghĩa: trường hợp rời rạc và tính hợp lý</sub>

<p align="center"><kbd><img src="assets/tvcupqf42.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì nếu xét 𝐗 là discrete random vector, thì L(θ|𝐱) theo định
> nghĩa là f(𝐱|θ) sẽ là P_θ(𝐗=𝐱). Phải luôn nhớ L(θ|𝐱) là hàm số mà
> với input θ,  giá trị của nó sẽ được tính bằng giá trị của hàm f(𝐱|θ) khi lắp
> input là 𝐱 vào và tính toán với giá trị θ, để rồi θ khác thì nó ra khác.
>
>
>
> Vậy nên, nếu ta có θ1, và θ2, thì nó sẽ cho ra L(θ1|𝐱) (= P_θ1(𝐗=𝐱))
> khác với L(θ2|𝐱) (=P_θ2(𝐗=𝐱)).
>
>
>
> Và giả sử L(θ1|𝐱) = P_θ1(𝐗=𝐱) > L(θ2|𝐱) = P_θ2(𝐗=𝐱)
>
>
>
> thì điều đó mang ý nghĩa là: VỚI GIÁ TRỊ QUAN SÁT THẤY CỦA 𝐗
> (=𝐱)  THÌ GIÁ TRỊ CỦA θ1 SẼ HỢP LÝ (PLAUSIBLE) HƠN LÀ θ2, HỢP
> LÝ Ở ĐÂY MANG Ý NGHĨA LÀ GẦN VỚI GIÁ TRỊ THẬT CỦA θ HƠN

<br>

<a id="node-rzcdx1x"></a>

##### Definition 6.3.1 — meaning: continuous case and probability ratio
<sub>Định nghĩa 6.3.1 — Ý nghĩa: trường hợp liên tục và tỉ số xác suất</sub>

<p align="center"><kbd><img src="assets/tjqssw2dkxd.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, nếu như X là biến liên tục (chú ý, qua đây họ đang xét random
> variable single, ko phải vector)
>
>
>
> thì như ta biết sẽ không bàn tới pmf, vì  P(X= x) = 0 vậy thì ở đây ta sẽ
> xét xác suất Xnằm trong khoảng  (x - ε, x + ε). Với ε rất nhỏ thì có thể
> coi như xấp xỉ bởi 2εf(x|θ). Là sao? Vì sao, vì đó là theo định nghĩa của
> pdf: Là hàm số sao cho P(X ∈ (a,b)) = ∫a:b fX(x)dx hay P_θ(X ∈ (a,b)) =
> ∫a:b fX(x|θ)dx
>
>
>
> Mà với ε rất nhỏ, thì coi như đây là diện tích của hình chữ nhật cạnh (b-a)
> = 2ε và f(x|θ) ⇨ Diện tích 2εf(x|θ)
>
>
>
> Vậy thì với θ1, θ2 ta sẽ có xác suất X thuộc khoảng a, b sẽ khác nhau:
> 2εf(x|θ2) và 2εf(x|θ2)
>
>
>
> Xét tỉ lệ P_θ1(X ∈ (a,b))/P_θ2(X ∈ (a,b)) sẽ là ≈ 2εf(x|θ2) / 2εf(x|θ2)
>
>
>
> = f(x|θ2) / f(x|θ2) và cũng chính là L(θ1|x)/L(θ2|x)
>
>
>
> Ý muốn nói, với biến liên tục thì việc so sánh likelihood function tại hai
> điểm  θ cũng sẽ cho ta ước lượng về xác suất quan sát thấy một sample
> value 𝐱.
>
>
>
> Cuối cùng, gs cho biết định nghĩa của likelihood function trông có vẻ y như
> joint pdf. Chỉ cần nhớ, với joint pdf, ta coi như fixed (biết θ), và tính giá trị
> tùy thuộc vào 𝐱. Còn với likelihood, ta coi 𝐱 fixed và giá trị sẽ thay
> đổi tùy theo θ

<br>

<a id="node-14n5hfc"></a>

###### Likelihood Principle — motivation: negative binomial PMF derivation
<sub>Nguyên lý hợp lý — động lực: lập luận PMF phân phối nhị thức âm</sub>

<p align="center"><kbd><img src="assets/gvh5cow86o.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3f1tfyiw8kx.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ này ta gặp lại negative binomial, story của nó ta còn nhớ đó là: nếu X ~
> negative binomial (r, p) thì X mang ý nghĩa là số iid Bern(p) trials cần thiết để
> có đủ r success. Thử lập luận lại pmf của nó.
>
>
>
> Xét event X = k, thì có nghĩa là sau k Bern(p) trial thì ta có đủ r success trials
> và dừng chuỗi trials. Vậy chắc chắc cái trial chốt sổ là là một success S, và
> chuỗi k-1 trial trước đó là chuỗi sắp xếp tùy ý r-1 success và k-r failure.
>
>
>
> Và để tính P(X = k) ta sẽ tính xác suất của tất cả các chuỗi này.
>
>
>
> Để cho dễ lập luận và ko làm mất tính tổng quát ta ví dụ r = 3, k = 7
>
>
>
> Xét môt chuỗi cụ thể có {2 Success + 3 Failure } Success: SFSFFFS đây là
> joint event của k event độc lập. nên theo định nghĩa của independent event:
>
>
>
> P("SFSFFFS") = tích của xác suất của từng event
> =P(S)P(F)P(S)P(F)P(F)P(F)P(S)
>
>
>
> = p³(1-p)⁴
>
>
>
> Và một possible outcome thỏa {X = k}, tức là tập {s ∈ Ω: X(s) = k} sẽ thuộc một
> trong các chuỗi này, nói cách khác:
>
>
>
> {s ∈ Ω: X(s) = k} = {s ∈ Ω: Kết quả có dạng SFSFFFS} U {s ∈ Ω: Kết quả có
> dạng SSFFFFS} ....
>
>
>
> ⇨ P({s ∈ Ω: X(s) = k}) = P[{s ∈ Ω: Kết quả có dạng SFSFFFS} U {s ∈ Ω: Kết
> quả có dạng SSFFFFS} ....]
>
>
>
> và vế phải là unionn của các disjoint event nên theo Axiom 3:
>
>
>
> = P{s ∈ Ω: Kết quả có dạng SFSFFFS} + P{s ∈ Ω: Kết quả có dạng SSFFFFS}
> + ....
>
>
>
> Và mỗi hạng tử đều là p³(1-p)⁴
>
>
>
> Câu hỏi chỉ còn là đếm số tập con, số chuỗi có dạng {2S + 4F} + 1S, chính là
> bài toán đếm số cách sắp xếp 2S và 4D vào 6 vị trí không phân biệt các S với
> nhau và các F với nhau.
>
>
>
> Lập luận sẽ là: Đây cũng chính là số cách chọn vị trí của 2 S, những chỗ còn
> lại sẽ là của F, Nên đây là số cách chọn bộ 2 vị trí trong 6 vị trí: 6 choose 2
>
>
>
> Kết quả (6 choose 2) p³(1-p)⁴
>
>
>
> hay khái quát sẽ là P(X = k) = (k - 1 choose r - 1) p^r (1 - p)^(k - r)
>
>
>
> Tuy nhiên trong sách này Casella dùng một convention khác là story của X
> sẽ là số failure number trước khi có r success nên P(X = k), chứng minh 
> tương tự.
>
>
>
> = P(X = k) = (r + k - 1 choose y) (1 - p)^k p^r 
>
>
>
> ====
>
>
>
> Rồi, quay lại đây với x = 2 is observed, tức biết / thấy X = 2 thì likelihood
> function sẽ là: tranh thủ nói lại không thừa: Hàm likelihood L(θ|x) là hàm
> được định nghĩa bởi f(x|θ), với discrete rv chính là P_θ(X=x), và là hàm 
> theo theta. Θ ở đây là vector (r, p), nhưng đã biết r = 3 rồi
>
>
>
> Nên L(θ|2) = P_θ(X = 2) = (3 + 2 - 1  choose 3 - 1) p³ (1 - p)²
>
>
>
> = (4 choose 2) p³ (1 - p)²
>
>
>
> Và đây là đa thức bậc 5 của p
>
>
>
> Nên nói khái quát nếu X = x quan sát thấy thì likelihood function sẽ là đa
> thức bậc 3 + x.

<br>

<a id="node-kr518ye"></a>

###### Likelihood Principle — statement and proportionality condition
<sub>Nguyên lý hợp lý — phát biểu và điều kiện tỉ lệ</sub>

<p align="center"><kbd><img src="assets/lv1qk36qpch.png" width="80%"></kbd></p>

> [!NOTE]
> Đây là một trong những điểm kiến thức quan trọng bậc nhất. LIKELIHOOD 
> PRINCIPLE (tạm dịch là nguyên lý hợp lý).
>
>
>
> Đại ý nguyên lý này nói rằng, nếu như ta quan sát, thu thập được hai điểm 
> dữ liệu (kiểu như hai kết quả thí nghiệm) gọi là 𝐱 và 𝐲. Thì nếu như likelihood
> function L(θ|𝐱) tỉ lệ với L(θ,𝐲), mà điều này đồng nghĩa là tồn tại hằng số C(𝐱,𝐲)
> sao cho L(θ|𝐱) = C(𝐱,𝐲) L(θ,𝐲) thì khi đó **MỌI KẾT LUẬN VỀ θ RÚT RA TỪ
> x và y ĐỀU PHẢI NHƯ NHAU**
>
>
>
> Làm rõ chút: constant C lại kí hiệu là C(𝐱, 𝐲) ý nghĩa là, với các 𝐱, 𝐲 khác nhau
> thì C có thể khác nhau, nhưng miễn là nó là constant đối với θ, không phụ thuộc
> θ
>
>
>
> Và để ta hiểu phần nào tại sao lại như vậy, tác giả cho ví dụ giả sử như ta có
> hai giá trị θ1, θ2, mà với việc quan sát được 𝐱, thì θ1 HỢP LÝ (khi suy luận
> / ước lượng cho θ) HƠN θ2 GẤP ĐÔI, tức L(θ1|𝐱) = 2 L(θ2|𝐱). 
>
>
>
> Thì vì L(θ|𝐱) = C(𝐱,𝐲) L(θ,𝐲), dễ thấy sẽ dẫn đến là L(θ1,𝐲) = 2 L(θ2,𝐲). Điều
> này có nghĩa là việc quan sát thấy giá trị của 𝐱 hay **y đều giúp ta có cùng kết
> luận về độ hợp lý (PLAUSIBLE) tương đối so với nhau của θ1 và θ2**
>
>
>
> Và gs nhấn mạnh, ta dùng từ Plausible, (tính hợp lý) chứ không dùng từ Probable
> (xác suất) nhằm muốn nói rằng: **TA CHỈ CÓ THỂ NÓI θ1 HỢP LÝ GẤP ĐÔI
> θ2, CHỨ KHÔNG THỂ NÓI XÁC SUẤT θ = θ1 CAO GẤP ĐÔI XÁC SUẤT 
> θ = θ2. Vì CHƯA CHẮC L(Θ|x) LÀ PDF**

<br>

<a id="node-qlgywct"></a>

###### Fiducial inference — concept
<sub>Suy luận fiducial — khái niệm</sub>

<p align="center"><kbd><img src="assets/nxli0o3fhnl.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-zz9vhcc"></a>

###### Fiducial inference — example: normal distribution
<sub>Suy luận fiducial — ví dụ: phân phối chuẩn</sub>

<p align="center"><kbd><img src="assets/2uow5pqjqar.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/qvhfus3byw.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

<a id="node-y3ovm38"></a>

###### Sufficiency Principle — definition: experiment and evidence function Ev(E, x)
<sub>Nguyên lý thống kê đủ — định nghĩa: thử nghiệm và hàm bằng chứng Ev(E, x)</sub>

<p align="center"><kbd><img src="assets/tt8tx1ccj7.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là một số khái niệm mới: định nghĩa một thử nghiệm E
> (experiment) bởi một bộ triple (𝐗, θ, f(𝐱|θ)) trong đó 𝐗 là random
> vector với pmf f(𝐱|θ). Rồi, người tham gia thử nghiệm quan sát thấy giá
> trị 𝐱 của 𝐗, tức event 𝐗 = 𝐱 đã xảy ra, từ đó đưa ra **một số suy
> luận hoặc kết luận về θ**,
>
>
>
> Và **CÁI KẾT LUẬN VỀ θ ĐÓ, ĐƯỢC GỌI LÀ EVIDENCE**, kí hiệu là Ev(E,
> 𝐱) viết tắt của evidence about θ arising from E and 𝐱, tạm dịch: Bằng
> chứng về θ có được dựa trên thử nghiệm E và giá trị quan sát thấy 𝐱
>
>
>
> Một ví dụ minh họa là E là thử nghiệm trong đó ta quan sát giá trị của X1,
> ... Xn iid ~ n(μ, σ²) vói σ² đã biết. Vì sample mean X̄ là sufficient
> statistic cho μ (những phần trước đã chứng minh điều này) nên ta dùng
> x̄ làm estimate cho μ.  Đồng thời để đo mức độ chính xác của ước
> lượng này, thường người ta dùng standard deviation của X̄: σ/√n. Do đó
> ta define Ev(E,𝐱) = (x̄, σ/√n).
>
>
>
> Nói chung là biết vậy thôi, vì đây chỉ là định nghĩa
>
>
>
> Nhưng điểm đáng chú ý là x̄ sẽ phụ thuộc giá trị quan sát thấy, còn σ/n
> phụ thuộc cách thử nghiệm (E, ví dụ có thể thấy nó phụ thuộc kích thước
> sample n)

<br>

<a id="node-hr9vr6y"></a>

###### Sufficiency Principle — statement of Formal Sufficiency Principle
<sub>Nguyên lý thống kê đủ — phát biểu nguyên lý thống kê đủ hình thức</sub>

<p align="center"><kbd><img src="assets/u5yki5okmpr.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, những phần trước ta đã biết về **sufficient** **principle**, nó nói rằng:
> nếu T(𝐗) là **sufficient** statistic, thì nó đã **chứa đủ thông tin cần thiết giúp suy
> luận ra θ rồi**, nên **mọi việc suy luận ra θ** dựa trên giá trị quan sát thấy của 𝐗 
> thì **chỉ cần dựa trên** / thông qua T(𝐗)là đủ rồi.
>
>
>
> Hay nói cách khác, nếu ta có hai giá trị quan sát thấy của 𝐗 là 𝐱 và 𝐲 mà T(𝐱)
> = T(𝐲) thì việc suy luận về θ dựa trên 𝐗 = 𝐱 hay 𝐗 = 𝐲 đều giống nhau, vì 
> chỉ cần dựa trên giá trị của T(𝐗) mà thôi 
>
>
>
> Vậy thì ở đây, nguyên lý này được nâng lên thêm: Rằng nếu T(𝐗) là sufficient
> statistic thì Ev(E, 𝐱) = Ev(E, 𝐲), tức là: 
>
>
>
> Bằng chứng (evidence) thu được từ hai mẫu này (𝐱, 𝐲) là như nhau. Mà ta nhớ
> lại định nghĩa của bằng chứng (evidence function) là gì: Là suy luận, kết luận
> về θ của ta dựa vào thí nghiệm E và giá trị quan sát được 𝐱. Nên nói Ev(E, 𝐱)
> bằng Ev(E, 𝐲) ý là nói: Với thí nghiệm E, thì quan sát thấy giá trị 𝐱 hay 𝐲 đều
> c**ho ra cùng kết luận của ta về θ** 
>
>
>
> Nên mới nói "**equate evidence if sufficient statistic match**, tức là nếu T(x)
> = T(y) thì coi như evidence như nhau"

**🔗 See also:** [Sufficiency principle — definition and meaning](./62_the_sufficient_principle.md#node-t9iuvx6)

<br>

<a id="node-42ksxxb"></a>

###### Conditionality Principle — statement
<sub>Nguyên lý điều kiện — phát biểu</sub>

<p align="center"><kbd><img src="assets/i70ssqu1z3q.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý của condition principle là: 
>
>
>
> Giả sử ta có hai thử nghiệm E1, E2: 
>
>
>
> E1 = (**X1**, θ, {f1(**x1**|θ)} và 
>
>
>
> E2 = (**X2**, θ, {f2(**x2**|θ}) 
>
>
>
> trong đó chỉ có θ là chưa biết.
>
>
>
>
> Thì đại ý là, nếu ta tung đồng xu 50-50 để chọn làm thử nghiệm E1 hay 
> E2. Và giả sử kết quả là E1. Thì principle này nói rằng bằng chứng thu được
> của quá trình này, CŨNG CHỈ LÀ BẰNG BẰNG CHỨNG THU ĐƯỢC KHI
> TA CHỌN THỬ NGHIỆM 1 NGAY TỪ ĐẦU.
>
>
>
> Có nghĩa là, cái việc random giữa E2, và E1 không quan trọng, hay nói cách
> khác, thông tin về việc E1 được chọn thay vì E2 không làm thay đổi thông
> tin về θ.

<br>

<a id="node-awo9vdb"></a>

###### Conditionality Principle — example: mixture of binomial and negative binomial
<sub>Nguyên lý điều kiện — ví dụ: hỗn hợp nhị thức và nhị thức âm</sub>

<p align="center"><kbd><img src="assets/gdr59rrjuuu.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đây là minh họa cho điều vừa rồi: giả sử ta quan tam xác suất ra mặt
> ngửa p. Thì thí nghiệm E1 là ta sẽ tung đồng xu 20 lần và đến số mặt ngửa
> Còn E2 là ta tung đồng xu cho đến khi có 7 mặt ngửa. Và ta dùng một cơ
> chế random để chọn E1, hoặc E2. Giả sử chọn được E1, và tiến hành E1,
> quan sát thấy kết quả, và tiến hành suy luận ra p
>
>
>
> Thì kết quả suy luận về p của quá trình này, theo Conditional Principle phải
> y như việc ta  thực hiện thí nghiệm E1 NGAY TỪ ĐẦU (tức là không cần
> băn khoăn nên chọn thí nghiệm nào)
>
>
>
> Nói thêm, nếu làm E1, thì ta sẽ có câu chuyện của binomial random variable
> cụ thể là binomial(20, p), và f1(x1|p) sẽ là pmf của binomial distribution.
>
>
>
> Còn E2, thì nó là câu chuyện của negative binomial.

<br>

<a id="node-m3lnwpx"></a>

###### Theorem 6.3.5 — statement: formal Likelihood Principle
<sub>Định lý 6.3.5 — phát biểu: nguyên lý hợp lý hình thức</sub>

<p align="center"><kbd><img src="assets/azc8u20gk6.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3uoopgwqiyi.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, qua đây ta có một cái gọi là FORMAL LIKELIHOOD PRINCIPLE, nó nói
> rằng nếu như xét hai experiment 
>
>
>
> E1 = {𝐗1, θ, {f1(𝐱1|θ)} và E2 = {𝐗1, θ, {f1(𝐱2|θ)} trong đó θ là chưa biết. 
>
>
>
> Và cho rằng **x1*** và **x2*** là hai sample points từ E1 và E2 sao cho likelihood 
> tỉ lệ với nhau:
>
>
>
> L(θ|**x2***) = C L(θ|**x1***) với mọi θ và C là constant không phụ thuộc θ.
>
>
>
> Khi đó Ev(E1, **x1***) = Ev(E2, **x2***)
>
>
>
> Mình sẽ lập luận lại cái vụ trong sách nói cái này là derive từ hai cái trước
> (mà thật ra cũng là chứng minh Birnbaum theorem)
>
>
>
> ====
>
>
>
> So sánh với LIKELIHOOD PRINCIPLE, nói rằng: Nếu ta có hai điểm data
> 𝐱,  𝐲 (tức hai giá trị quan sát được của của random sample 𝐗) sao
> cho  L(θ|𝐱) = C(𝐱,𝐲)L(θ|𝐲). Với C(𝐱, 𝐲) là constant có chỉ
> phụ thuộc x, y chứ  không phụ thuộc θ. Thì khi đó, kết luận về θ dựa trên x
> hoặc y phải giống nhau
>
>
>
> Thì nay, với formal likelihood principle, nó mở rộng hơn ở chỗ là vì nó xét
> hai experiment khác nhau E1 = {**X1**, θ, {f1(**x1**|θ)}, E2 = {**X1**, θ, {f1(**x2**|θ)}
> (giống như ví dụ trước, một cái thì ta tung xu 20 lần, một cái thì ta tung cho
> đến khi có 7 lần ngửa, thì dĩ nhiên đây là hai thử nghiệm khác nhau, đều 
> cùng muốn suy luận ra cùng θ, là p, tỉ lệ ra mặt ngửa. Nhưng f1 là pmf của 
> binomial, **x1*** là một giá trị quan sát thấy của một binomial rv, còn f2 là pmf
> của negative binomial, **x2*** là giá trị quan sát thấy của negative binomial
> random variable.
>
>
>
> Nhưng kết luận đều là: Những kết luận về θ đều giống nhau
>
>
>
> Cuối cùng là một hệ quả nói rằng nếu E = {X, θ, f(𝐱|θ)} là một experiment
> thì Ev(E, x) nên chỉ phụ thuộc E và 𝐱 thông qua L(θ, x). 
>
>
>
> Phần chứng minh này là bài tập.
>
> Rồi, lập luận là vầy:
>
>
>
> Cái principle này nói là, à, ta có hai thử nghiệm E1 và E2:
>
>
>
> E1 = (**X1**, θ, f1(**x1**|θ)) và E2 = (**X2**, θ, f2(**x2**|θ))
>
>
>
> và giả sử **x1*** và **x2*** là hai sample point từ E1 và E2 sao cho likelihood của chúng tỉ lệ, tức là
>
>
>
> L(θ|**x1***) = CL(θ|**x2***) với mọi θ và C là constant as a function theo θ, tức là có thể phụ thuộc
> **x1*** và **x2***  nhưng không phụ thuộc θ. Thì khi đó nguyên lý này FLP nói là Ev(E1, **x1***) =
> Ev(E2, **x2***)
>
>
>
> Ta sẽ chứng minh nó dựa trên FSP (Formal Sufficient Principle) và Conditionality Principle CP như
> sau
>
>
>
> Đầu tiên ta sẽ ôn lại về likelihood function, theo định nghĩa là hàm được define bởi:
>
>
>
> L(θ|𝐱) = f(𝐱|θ)
>
>
>
> Vậy thì, L(θ|**x1***) = f1(**x1**|θ) evaluate tại **x1** = **x1***, cũng là f1(**x1***|θ)
>
>
>
> Và L(θ|**x2***) = f2(**x2***|θ)
>
>
>
> Và ta có L(θ|**x1***) = C * L(θ|**x2***) với mọi θ, tương đương:
>
>
>
> f1(**x1***|θ) = C f2(**x2***|θ) với mọi θ.
>
>
>
> Thế thì bây giờ, ta sẽ cần xét một thử nghiệm E* như sau: Tung đồng xu, nếu ra ngửa thì làm thử
> nghiệm E1, và sấp, thì làm thử nghiệm E2. Mục đích là mang hai thử nghiệm riêng rẻ này vào
> chung một thử nghiệm to.
>
>
>
> Thử nghiệm E* sẽ kí hiệu là (𝐗*, θ, f*(𝐱*|θ)) với 𝐗* = (j, 𝐗j) mang ý nghĩa là, giá trị cụ
> thể của thí nghiệm sẽ là một cặp gồm có: xu tung ra ngửa hay sấp (j = 1 hay 0) và tương ứng là
> 𝐗j bằng bao nhiêu. Là sao?
>
>
>
> Tức là 𝐱*, tức là giá trị quan sát được của 𝐗* sẽ là:
>
>
>
> (1, **x1***) hoặc (2, **x2***), ý là,
>
>
>
> nếu j = 1, thực hiện E1, quan sát thấy giá trị **x1***.
>
>
>
> nếu j = 0, thực hiện E2, quan sát thấy giá trị **x2***
>
>
>
> và f*(𝐱*|θ) cũng là f*((j,𝐱j*)|θ) sẽ bằng (1/2) fj(𝐱j*|θ) Vì sao, hay là sao?
>
>
>
> Đó là vì f*((j,𝐱j*)|θ) là joint pdf = fj(𝐱j*|θ) fJ(j|θ) = fj(xj*|θ) P(J=j) = fj(𝐱j*|θ) 1/2
>
>
>
> Rồi. Thế thì ta có
>
>
>
> f*((1,**x1***)|θ) = (1/2) f1(**x1***|θ)
>
>
>
> f*((2,**x2***)|θ) = (1/2) f2(**x2***|θ)
>
>
>
> Dùng f1(**x1***|θ) = C f2(**x2***|θ) ta suy ra
>
>
>
> f*((1,**x1***)|θ) = C f*((2,**x2***)|θ)
>
>
>
> cũng là tỉ lệ f*((1,**x1***)|θ)/f*((2,**x2***)|θ) = C as a function of θ với mọi θ
>
>
>
> Tới đây ta dùng một tính chất hay theorem gì đó đã học nói rằng:
>
>
>
> Nếu mà T(𝐗) mà là sufficient statistic thì với hai điểm giá trị 𝐱 và 𝐲 của 𝐗 thì:
>
>
>
> f(𝐱|θ)/f(𝐲|θ) không phụ thuộc θ khi và chỉ khi T(𝐱) = T(𝐲)
>
>
>
> Vậy thì ta đang có hai điểm (1,**x1***) và (2,**x2***) có tính chất là
>
>
>
> tỉ lệ f*((1,**x1***)|θ)/f*((2,**x2***)|θ) = C as a function of θ với mọi θ
>
>
>
> Vậy thì theo cái theorem vừa nhắc lại thì điều này phải đồng nghĩa T((1,**x1**)) = T((2,**x2**))
>
>
>
> Như vậy tới đây, ta xét cái experiment E*, với hai điểm giá trị (1,**x1***) và (2,**x2***) có T((1,
> **x1***)) = T((2,**x2***))
>
>
>
> thì điều này phù hợp với bối cảnh của FSP, giúp kết luận Ev(E*, (1,**x1***)) = Ev(E*, (2,**x2***))
>
>
>
> Cuối cùng, Conditionality Principle nói rằng:
>
>
>
> Ev(E*, (1,**x1***)) chỉ là = Ev(E1, **x1***)
>
>
>
> Ev(E*, (1,**x2***)) chỉ là = Ev(E2, **x2***)
>
>
>
> Từ đó kết luận Ev(E1, **x1***) = Ev(E2, **x2***)

<br>

<a id="node-vayutvo"></a>

###### Theorem 6.3.5 — proof: sufficiency and conditionality imply likelihood
<sub>Định lý 6.3.5 — chứng minh: tính đủ và tính điều kiện suy ra tính hợp lý</sub>

<p align="center"><kbd><img src="assets/1nucnwttkl6.png" width="80%"></kbd></p>

> [!NOTE]
> Birnbaum's Theorem, nói rằng: Formal Sufficient Principle và Conditionality 
> Principle sẽ dẫn đến Formal Likelihood Principle và ngược lại.
>
>
>
> Chứng minh chiều → Nhưng mới làm, làm lại cho nhớ không thừa:
>
>
>
> Gọi E1, E2 là hai thí nghiệm (experiment): 
>
>
>
> E1 = (X1, θ, {f1(x1|θ)}) và E2 = (X2, θ, {f2(x2|θ)}) 
>
>
>
> Nếu làm E1, gọi x1* là kết quả quan sát được và nếu làm E2 thì kết quả quan
> sát được là x2* 
>
>
>
> Và E* là thí nghiệm hỗn hợp: (X*, θ, {f*(x*|θ)} với với cách thức là dùng một
> biến ngẫu nhiên J ~ Bern(0.5) để quyết định làm E1 hay E2:
>
>
>
> Nếu J = 1 thì làm E1 và có X1 = x1*
>
>
>
> Từ đó X* sẽ có hai possible outcome: (1, x1*) và (2, x2*) 
>
>
>
> (X, x1*, x2* đều là vector, vì đây là random sample) 
>
>
>
> Thế thì:
>
>
>
> f*(x*|θ)|x*=(j, xj) = f*((j, xj)|θ) 
>
>
>
> Với x* = (1, x1*) ⇨ f*((1, x1*)|θ) là gì?
>
>
>
> Đây là joint pmf/pdf của J và X:
>
>
>
> = f1(x1*|θ) * fJ(1|θ)
>
>
>
> = f1(x1*|θ) * fJ(1)
>
>
>
> = f1(x1*|θ) * P(J=1)
>
>
>
> = (1/2) f1(x1*|θ)
>
>
>
> Còn x* = (2, x2*):
>
>
>
> f*(x*|θ) = f2(x2*|θ) = (1/2) f2(x2*|θ)
>
>
>
> Vậy thì:
>
>
>
> Ta sẽ dùng cái đề bài cho: likelihood tỉ lệ:
>
>
>
> L(θ|x*2) = C*L(θ|x*1) với mọi θ, C là hằng số as a function of θ, tức là có thể
> phụ thuộc x1* và x2* nhưng không phụ thuộc θ.
>
>
>
> Theo định nghĩa của likelihood function, L(θ|x) là function theo θ, dựa trên fixed
> value của x, được định nghĩa là = f(x|θ)
>
>
>
> ⇨ L(θ|x*1) = f1(x1*|θ)
>
>
>
> và L(θ|x*2) = f2(x2*|θ)
>
>
>
> Vậy thì: L(θ|x*1) = C , L(θ|x*2) ⇔ f1(x1*|θ) = C . f2(x2*|θ)
>
>
>
> Và với f*((1,x1*)|θ) = (1/2) f1(x1*|θ)
>
>
>
> và f*((2,x2*)|θ) = (1/2) f2(x2*|θ) thì ta có:
>
>
>
> f1(x1*|θ) = C . f2(x2*|θ) 
>
>
>
> ⇔ f*((1,x1*)|θ) = C . f*((2,x2*)|θ), và điều này đúng với mọi θ, với C là constant
> as a function theo θ:
>
>
>
> Đây là kết quả quan trọng, vì tới đây ta dùng theorem 6.2.13 nó nói rằng: 
>
>
>
> "Theorem 6/2/13: Let f(x|b) be the pmf or pdf of a sample X. Suppose there exists a
> function T(x) such that, for every two sample points x and y, the ratio f(x|b)/f(y|b) is 
> constant as a function of b if and only if T(x) = T(y). Then T(X) is a minimal sufficient 
> statistic for b."
>
>
>
> Có nghĩa là, giả sử có T(x) sao cho với hai sample point mà tỉ lệ của pdf/ pmf không
> phụ thuộc θ thì kết quả apply T của chúng sẽ bằng nhau: nếu f(x|θ) / f(y|θ) = C thì
> T(x) = T(y) và ngược lại. Thì theorem này CHO PHÉP TA NÓI T(X) LÀ MINIMAL 
> SUFFICIENT STATISTIC
>
>
>
> Và từ đó ta có thể dùng Formal Sufficient Principle, nói rằng: Nếu như trong thử
> nghiệm E, mà với sufficient statistic T(X) thì hai điểm dữ liệu x, và y có T giống nhau, 
> tức T(x) = T(y), thì khi đó kết luận về θ của experiment E dựa trên giá trị quan sát 
> thấy x hay y đều giống nhau: Ev(E, x) = Ev(E, y)
>
>
>
> Do đó áp dụng vào đây: Ta có  f*((1,x1*)|θ) = C * f*((2,x2*)|θ) với mọi θ, tức
>  f*((1,x1*)|θ) / f*((2,x2*)|θ) = C với mọi θ
>
>
>
> Thì đặt T(x) là function sao cho nếu x*_1 và x*_2 (tức hai điểm dữ liệu của x*, ví dụ 
> (1,x*1) và (2,x*2) có f*((1,x1*)|θ) / f*((2,x2*)|θ) = C thì T(x*_1) = T(x*_2). Khi đó với 
> cách đặt này thì theorem 6.2.13 cho phép ta kết luận T(X) là minimal sufficient statistic.
>
> Và ta sẽ có bối cảnh phù hợp với Formal Sufficient Principle: 
>
>
>
> Là trong experiment E*, ta có hai điểm dữ liệu x*_1 và x*_2, hay (1,x*1) và (2,x*2)
> có T(x*_1) = T(x*_2) nên 
>
>
>
> Ev(E*, x*_1) = Ev(E*, x*_2), hay cũng là Ev(E*, (1,x1*)) = Ev(E*, (2,x2*))
>
>
>
> ====
>
>
>
> Rồi. Cuối cùng dùng Conditionality Principle, nó nói rằng trong cái mixed experiment
> thì Ev(E*, x*_1) = Ev(E*, (1,x*1)) thì thật ra cũng bằng Ev(E1, x*1) và 
> Ev(E*, x*_2)  = Ev(E*, (2,x*2)) thì thật ra cũng bằng Ev(E2, x*2)
>
>
>
> mà ý nghĩa là: Dù cho mixed experiment có làm màu mè thêm bằng cách tung coin
> để để quyết định xài E1 hay E2 thì nếu mà ra ngửa và làm E1 để ra x*1 thì evidence 
> (tức là suy luận về θ dựa trên kết quả) của cái mixed experiment này thật ra cũng chỉ
> y như evidence của cái E1 mà thôi. Tương tự với E2.
>
>
>
> Vậy tóm lại ta có:
>
>
>
> 1) Ev(E*, x*_1) = Ev(E*, x*_2), hay cũng là Ev(E*, (1,x1*)) = Ev(E*, (2,x2*))
>
>
>
> 2) Ev(E*, x*_1) = Ev(E*, (1,x*1)) thì thật ra cũng bằng Ev(E1, x*1) và 
> Ev(E*, x*_2)  = Ev(E*, (2,x*2)) thì thật ra cũng bằng Ev(E2, x*2)
>
>
>
> Suy ra: Ev(E1, x1*) = Ev(E2, x2*). Đây là kết luận của Formal Likelihood Principle
>
> Còn để chứng minh chiều ngược lại
> (converse) QUAY LẠI SAU

**🔗 See also:** [Theorem 6.2.6 — statement and necessary condition proof](./62_the_sufficient_principle.md#node-dyi91g8)

<br>

<a id="node-5cnv1rr"></a>

###### Stopping rule — application: equivalence of binomial and negative binomial
<sub>Quy tắc dừng — ứng dụng: tương đương giữa nhị thức và nhị thức âm</sub>

<p align="center"><kbd><img src="assets/e6t0vcn1wu.png" width="80%"></kbd></p>

> [!NOTE]
> Quay lại thăm ví dụ này, E1 là tung đồng xu 20 lần và quan sát số lần ra
> ngửa và E2 là tung đồng xu cho đến khi ra 7 lần ngửa. Thì như đã biết ở lần
> trước, ta có thể thấy likelihood của chúng tỉ lệ nhau, tỉ lệ của chúng không
> phụ thuộc p (là θ ở case này):
>
>
>
> L(p|x1 = 7), theo định nghĩa của likelihood function, = f1(x1|p)|x1=7  vói f1 là
> pmf của binomial(20, p) ta sẽ có (20 c 7) p^7 (1-p)^13
>
>
>
> L(p|x2 = 13) theo định nghĩa likelihood function, = f2(x2|p)|x2=13 với f2 là
> pmf của negative binomial(r=13, p) mà story là số lần fail cho đến khi đủ  7
> lần ngửa.
>
>
>
> Và như vậy theo Formal Likelihood Principle, ta có thể kết luận rằng SUY
> LUẬN VỀ p CỦA CẢ HAI EXPERIMENT ĐỀU PHẢI GIỐNG NHAU.
>
>
>
> Và ý nghĩa quan trọng của cái này đó là: DÙ TA TIẾN HÀNH THEO KIỂU GÌ
> THÌ CŨNG KHÔNG QUAN TRỌNG: tung n lần rồi xem số lần ngửa cũng
> được mà tung cho đến khi có 5 lần ngửa cũng được. Hai thông tin đó đều
> cho ra cùng một kết luận với p
>
>
>
> Và câu quan trọng đó là : Cái thông tin chứa đựng trong việc ta dừng E1 khi
> đủ 20 trial và dừng E2 khi đủ 7 success là dư thừa (immaterial).
>
>
>
> "**Cái đồng xu nó méo quan tâm đến "tâm tư nguyện vọng" của thằng
> tung xu**. Việc thằng kia **định dừng lúc nào không làm thay đổi tính chất vật lý
> của đồng xu** (p). Do đó, thông tin về "Quy tắc dừng" (Stopping Rule) là thông
> tin ngoài lề, không có giá trị chứng cứ về p."

<br>

<a id="node-ft3sp1e"></a>

###### Stopping rule — interpretation: sufficiency equivalence in mixture experiment
<sub>Quy tắc dừng — Ý nghĩa: tương đương thông tin thống kê đủ trong thử nghiệm hỗn hợp</sub>

<p align="center"><kbd><img src="assets/msd1blq8ba.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs muốn nhấn mạnh lần nữa cái nhận định / kết luận dựa trên
> Formal Likelihood Principle vừa rồi rằng "suy luận về p dựa trên hai thử
> nghiệm là hoàn toàn như nhau" Ev(E1, x1*) = Ev(E2, x2*). Và ông nhấn
> mạnh bằng cách nói rằng: Nếu ta có T là  sufficient statistic, thì theo định
> nghĩa của nó, thì lượng thông tin về p chứa trong hai điểm dữ liệu đều
> phải như nhau, mà quả thật là như vậy:
>
>
>
> Vì việc biết (1,7), tức "tung 20 lần ra 7 ngửa, (đồng nghĩa ra 13 sấp)" thì 
> cũng Y NHƯ biết (2, 13), tức "cần phải tốn 13 lần sấp trước khi có 7 lần
> ngửa"
>
>
>
> Và rõ ràng là thông tin của hai điểm dữ liệu này là như nhau, đều là "tung
> 20 lần ra 7 ngửa, 13 sấp"
>
>
>
> Đó là ý tác giả khi viết T(1,7) = T(2,3) = (1,7)

<br>

<a id="node-3fske3j"></a>

###### Criticisms of LP — violations of Formal Sufficiency Principle in practice
<sub>Phản biện nguyên lý hợp lý — vi phạm nguyên lý thống kê đủ hình thức trong thực tế</sub>

<p align="center"><kbd><img src="assets/2ijdhxx2g83.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là có nhiều quy trình thống kê phổ biến vi phạm nguyên lý FLP. mà
> trong đó, họ sẽ có thể đưa ra nhiều kết luận khác nhau đối với hai thử nghiệm
> trên.
>
>
>
> Và ý là, nói họ vi phạm FLP thì thật ra họ đã vi phạm Formal Sufficient
> Principle hoặc Conditionality Principle, vì nếu không vi phạm hai cái này thì nó
> phải không vi phạm FLP vì FLP derive từ hai cái này.
>
>
>
> Nên ở đây gs xét xem người ta thường vi phạm FSP hay CP chỗ nào:
>
>
>
> Với Formal Sufficient Principle, thì người ta thường vi phạm ở chỗ này:
>
>
>
> Đó là như ta kết luận từ 6.1 (theo link) rằng: Nếu T(X) là sufficient statisti thì
> dùng thông tin trong T(X) là đủ để suy luận θ, không cần dùng toàn bộ thông
> tin trong sample X. Vì nó "đã đủ" (sufficient). Lấy ví dụ như nếu đang có 𝐗
> là sample ~ normal distribution thì dùng T(𝐗) = (X̄, S²) (là một
> sufficient statistic là đủ để suy luận μ, σ², có thể vứt 𝐗 đi mà không sợ
> mất thông tin.
>
>
>
> Tuy nhiên CHỖ NÀY NGUY HIỂM LÀ, NẾU NHƯ **X THỰC RA LẠI KHÔNG
> PHẢI ~ NORMAL**, THÌ T(𝐗) = (X̄, S²) **KHÔNG CÒN LÀ
> SUFFICIENT STATISTIC NỮA**. Khi đó nếu bỏ X đi, chỉ xài T(X) sẽ bị mất
> thông tin quan trọng giúp suy luận ra θ (chưa chắc θ là μ và σ của normal) Do đó ở đây gs nói "một hạn chế của sufficient principle, tức là cái nguyên
> tắc nói rằng nếu mà tao đã có một thống kê đủ thì tao đếch cần dùng cả bộ
> sample nữa", thì cái nguyên lí này tuy là  rất hợp lí (plausible) vì rõ ràng điều
> này là hợp lí, vì nếu T(𝐗) đã chưa đủ thông tin cần thiết để suy luận ra θ rồi
> thì cần gì mà xài 𝐗 nữa. Nhưng nguyên lí này rất **MODAL DEPENDENT
> chính là ý mà ta nói ở trên: T(X) MÀ TA DÙNG HAY ĐỊNH DÙNG, HAY ĐANG
> NGHĨ RẰNG NÓ LÀ SUFFICIENT STATISTIC THÌ NÓ DỰA TRÊN GIẢ ĐỊNH
> CỦA TA VỀ CÁI POPULATION DISTRIBUTION**.
>
>
>
> Và cái câu cuối ý nói nếu đã tin vào sufficient principle thì phải tin vào modal
> tức là tin rằng ta đang giả định đúng population distribution
>
>
>
> Nên nếu cái giả định này sai thì coi chừng ta đang xài cái INSUFFICIENT
> STATISTIC, dĩ nhiên khi đó ta đã vi phạm Formal Sufficient Principle

**🔗 See also:** [Example 6.2.9 — caution on normality assumption](./62_the_sufficient_principle.md#node-vofbsvc)

<br>

<a id="node-bzw6508"></a>

###### Criticisms of LP — model checking and residuals violating sufficiency
<sub>Phản biện nguyên lý hợp lý — kiểm tra mô hình và phần dư vi phạm tính đủ</sub>

<p align="center"><kbd><img src="assets/u77s4r18klq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/bp4y4hc3off.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là nhiều data analyst thực hiện bước gọi là model checking, khi
> phân tích data, điều này rõ ràng là cần thiết (necessary)
>
>
>
> Và ý tác giả là, một trong những cách làm của model checking là check cái
> residuals (là loại statistic đo độ biến động của dữ liệu không khớp với model
> dự đóan, ví dụ như như trong Introduction To Statistical Learning, ta thấy
> có vụ này, check xem các residuals có một pattern nào mà nhìn thấy quy 
> luật được hay không, để từ đó đánh giá mô hình có đang làm tốt hay không)
>
>
>
> Thế thì cái chỗ mà tác giả nói rằng cách làm này vi phạm sufficient statistic
> thì ý là vầy: Ví dụ như ta đang định dùng sample mean và sample variance
> để estimate / suy luận ra true mean và true variance. Thì thật ra ta đang giả
> định phân phối population là phân phối chuẩn, và ta đang tin vào / dựa vào
> sufficient principle thông qua hành động là ta chọn sample mean và sample
> variance (vì ta tin nó là sufficient statistic). Chứ nếu không tin vào nguyên
> lí này thì tại sao ta lại bỏ data mà dùng hai thằng đó.
>
>
>
> Rồi, như vậy nếu mà đã tin vào sufficient statistic, thì mắc gì lại phải giữ lại
> 𝐗 để mà đi tính residuals nữa? Do đó việc ta tính residuasl tức là ta còn giữ
> **X, và đó là sự vi phạm sufficient statistic.** Và từ đó cũng chính là vi 
> phạm likelihood principle (vì Formal likelihood principle derive từ formal
> sufficient principle và conditionality principle)
>
>
>
> **Tất nhiên tác giả cho rằng, trước khi ta dùng Sufficient Statistic thì phải
> cảm thấy thoải mái với model đã, có nghĩa là ta phải không còn nghi
> ngờ gì về giả định mô hình population để có thể tin rằng đúng là ví dụ
> như sample mean và sample variance là sufficient statistic, từ đó yên
> tâm dùng sufficient principle**

<br>

<a id="node-s0mg8pj"></a>

###### Criticisms of LP — criticisms of the Conditionality Principle
<sub>Phản biện nguyên lý hợp lý — phản biện đối với nguyên lý điều kiện</sub>

<p align="center"><kbd><img src="assets/g47452efr8.png" width="80%"></kbd></p>

> [!NOTE]
> QUAY LẠI SAU

<br>

