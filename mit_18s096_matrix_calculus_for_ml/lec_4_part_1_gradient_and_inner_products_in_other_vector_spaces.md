# Lec 4 Part 1: Gradient And Inner Products In Other Vector Spaces

📊 **Progress:** `18` Notes | `16` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**17 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Introduction** · Mở đầu |
| 1 | [Introduction — lecture overview](#node-38zoslh)<br><sub>Mở đầu — tổng quan bài giảng</sub> |
| | **Gradient in Hilbert spaces** · Gradient trong không gian Hilbert |
| 2 | [Gradient in Hilbert spaces — review of gradient as an inner product](#node-hdtvsoh)<br><sub>Gradient trong không gian Hilbert — ôn tập gradient dưới dạng tích vô hướng</sub> |
| 3 | [Gradient in Hilbert spaces — motivation for general vector spaces](#node-udh0dwf)<br><sub>Gradient trong không gian Hilbert — động lực mở rộng sang không gian véc-tơ tổng quát</sub> |
| 4 | [Gradient in Hilbert spaces — axioms of an inner product](#node-eotq5hf)<br><sub>Gradient trong không gian Hilbert — ba tiên đề của tích vô hướng</sub> |
| 5 | [Gradient in Hilbert spaces — riesz representation theorem and gradient definition](#node-og6wnw9)<br><sub>Gradient trong không gian Hilbert — định lý biểu diễn Riesz và định nghĩa gradient</sub> |
| | **Matrix inner products and Frobenius norm** · Tích vô hướng ma trận và chuẩn Frobenius |
| 6 | [Matrix inner product — weighted inner product on ℝⁿ](#node-09jk020)<br><sub>Tích vô hướng ma trận — tích vô hướng có trọng số trên ℝⁿ</sub> |
| 7 | [Matrix inner product — isomorphism between matrices and vectors](#node-n3czrxm)<br><sub>Tích vô hướng ma trận — đẳng cấu giữa ma trận và véc-tơ</sub> |
| 8 | [Matrix inner product — definition of Frobenius inner product](#node-ngreyrc)<br><sub>Tích vô hướng ma trận — định nghĩa tích vô hướng Frobenius</sub> |
| 9 | [Matrix inner product — definition of Frobenius norm](#node-iqo2hcr)<br><sub>Tích vô hướng ma trận — định nghĩa chuẩn Frobenius</sub> |
| | **Gradient of the Frobenius norm** · Gradient của chuẩn Frobenius |
| 10 | [Gradient of \|\|A\|\|_F — derivation (1/4): chain rule on norm](#node-n8mepgu)<br><sub>Gradient của \|\|A\|\|_F — đạo hàm (1/4): quy tắc chuỗi cho chuẩn</sub> |
| 11 | [Gradient of \|\|A\|\|_F — derivation (2/4): differential of trace](#node-miwha1p)<br><sub>Gradient của \|\|A\|\|_F — đạo hàm (2/4): vi phân của vết</sub> |
| 12 | [Gradient of \|\|A\|\|_F — derivation (3/4): expanding d(AᵀA) via trace cyclicity](#node-rk5gthv)<br><sub>Gradient của \|\|A\|\|_F — đạo hàm (3/4): khai triển d(AᵀA) qua tính hoán vị của vết</sub> |
| 13 | [Gradient of \|\|A\|\|_F — derivation (4/4): identifying the gradient](#node-u6y2jub)<br><sub>Gradient của \|\|A\|\|_F — đạo hàm (4/4): xác định gradient</sub> |
| 14 | [Gradient of \|\|A\|\|_F — remark: equivalence with partial derivatives](#node-e3y87ef)<br><sub>Gradient của \|\|A\|\|_F — nhận xét: sự tương đương với đạo hàm riêng</sub> |
| | **Gradient of bilinear form xᵀAy** · Gradient của dạng song tuyến tính xᵀAy |
| 15 | [Gradient of xᵀAy — dimension analysis of vectors and matrix](#node-n789s4s)<br><sub>Gradient của xᵀAy — phân tích chiều của các véc-tơ và ma trận</sub> |
| 16 | [Gradient of xᵀAy — derivation (1/2): differential using trace cyclicity](#node-um3ygrp)<br><sub>Gradient của xᵀAy — đạo hàm (1/2): vi phân dùng tính hoán vị của vết</sub> |
| 17 | [Gradient of xᵀAy — derivation (2/2): identifying the gradient xyᵀ](#node-pkow4ed)<br><sub>Gradient của xᵀAy — đạo hàm (2/2): xác định gradient là xyᵀ</sub> |

---

<a id="node-unaaupy"></a>

> [!NOTE]
> LEC 4 PART 1: GRADIENT AND INNER PRODUCTS
> IN OTHER VECTOR SPACES

<br>

<a id="node-38zoslh"></a>

## Introduction — lecture overview
<sub>Mở đầu — tổng quan bài giảng</sub>

> [!NOTE]
> TỪ ĐẦU ĐẾN PHÚT 11:32 LÀ TIẾP NỐI BÀI
> TRƯỚC, VÀ CŨNG RẤT HAY
>
> NHƯNG TẠM THỜI SKIP CHƯA XEM  VÌ TA
> MUỐN HỌC VỀ DERIVATIVE CỦA INNER
> PRODUCT, NORM ....

<br>

<a id="node-hdtvsoh"></a>

### Gradient in Hilbert spaces — review of gradient as an inner product
<sub>Gradient trong không gian Hilbert — ôn tập gradient dưới dạng tích vô hướng</sub>

<p align="center"><kbd><img src="assets/texzertw6of.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái thầy nói bài này ta sẽ **khái quát hơn Gradient.**
>
>
>
> Ôn lại một chút về **gradient**, ở MIT 18.02 thì ta đã biết đó là khi 
> ta có **vector - scalar function**, thì gradient sẽ là (**column) vector**
> chứa các **partial derivative ∂f/∂xi**
>
>
>
> Và trong class này, những bài trước ta cũng đã **tiếp cận gradient**
> một cách "**holistically**" hơn đó là: khi ta có **df = f(x+dx) - f(x) = f'(x)[dx]**
>
>
>
> Thì với **x là vector thì dx cũng là column vector**. Nhưng **f là scalar**
> function nên **df cũng vậy**. Từ đó ta sẽ thấy rằng **cách duy nhất để
> từ một column vector cho ra scalar (thông qua linear operator)** 
> đó là ta sẽ **dot product với một vector.**
>
>
>
> Nói cách khác, f'(x)[dx], được hiểu là **linear operator act on (vector) dx**
> mà m**uốn cho ra scalar**, thì **linear operator này chỉ có thể là phép dot
> product với một vector nào đó**. Và đó chính là **gradient vector ∇f(x)**
>
>
>
> Như vậy khi ta đã triển khai ra df = f'(x) dx thì **f'(x) chính là một row
> vector**, và **∇f(x) là f'(x)ᵀ**

<br>

<a id="node-udh0dwf"></a>

#### Gradient in Hilbert spaces — motivation for general vector spaces
<sub>Gradient trong không gian Hilbert — động lực mở rộng sang không gian véc-tơ tổng quát</sub>

<p align="center"><kbd><img src="assets/ncejd2efu3h.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, bài này ta sẽ **khái quát hơn** ở chỗ **input x không chỉ là
> n-dimensional column vector** nữa. 
>
>
>
> Mà nó **có thể thuộc vector space** khác. 
>
>
>
> Ví dụ như nó là **matrix** (MIT 1806 thầy Strang đã dạy **vector
> space có nhiều loại**, miễn là **nó thỏa điều kiện rằng cộng hai vector**
> hay **scale vector với scalar** **vẫn ra** kết quả nằm trong **space**. Thì
> cộng hai matrix 2x2 vẫn ra matrix 2x2, nhân matrix 2x2 với một
> scalar thì vẫn ra matrix 2x2 nên tập các matrix 2x2 vẫn là một vector
> space)
>
>
>
> Tuy nhiên ta **vẫn giữ format là scalar function**. Có nghĩa là **input
> matrix, và output scalar**. Ví dụ như function **tính determinant của
> một matrix chẳng hạn**. Và bài này sẽ giúp ta khi ta muốn tính đạo
> hàm của hàm này.
>
>
>
> Thế thì, gs cho rằng việc đầu tiên cần làm đó là **ĐỊNH NGHĨA RA 
> PHÉP DOT PRODUCT** (MÀ NÓI CHÍNH XÁC HƠN VỀ TOÁN HỌC
> PHẢI GỌI LÀ **INNER PRODUCT**) CỦA **HAI VECTOR**. (có nghĩa là,
> với **column vector** thì ta biết **dot product** là tổng tích các component
> thì **với vector là matrix thì inner product là gì**)

<br>

<a id="node-eotq5hf"></a>

##### Gradient in Hilbert spaces — axioms of an inner product
<sub>Gradient trong không gian Hilbert — ba tiên đề của tích vô hướng</sub>

<p align="center"><kbd><img src="assets/hq8gsgyv5nn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì trước khi tìm **định nghĩa cho inner product** trong trường
> hợp khái quát, ta sẽ **đặt ra các rule** cho nó. Và cụ thể là ta có **3 rule**:
>
>
>
> 1) tính **đối xứng**: **x . y = y . x** (nhân tiện ta có thể có các cách notation
> khác cho inner product như **<x, y>** hay **<x \\ y>**)
>
>
>
> 2) **linear**: **x . (αy + βz)** = **α (x . y) + β(x . z)**
>
>
>
> 3) **non-negative**: **x . x = ||x||² phải ≥ 0**, chỉ bằng 0 ⇔ x = 0
>
>
>
> Có thể dễ thấy **với column vector**, tức dot product của vector mà ta
> đã quen thuộc, **đều thỏa** 3 rule này

<br>

<a id="node-og6wnw9"></a>

###### Gradient in Hilbert spaces — riesz representation theorem and gradient definition
<sub>Gradient trong không gian Hilbert — định lý biểu diễn Riesz và định nghĩa gradient</sub>

<p align="center"><kbd><img src="assets/32v5zxchc4k.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đại khái là k**hông có gì đáng sợ** ở chỗ sau đây cả, **đơn giản chỉ
> là** khi ta có một vector space **MÀ ĐÃ CÓ ĐỊNH NGHIÃ CỦA INNER
> PRODUCT**. Thì người ta gọi đó là **HILBERT SPACE**.
>
>
>
> Từ đó. tạm hiểu là có một **ĐỊNH LÝ** (cụ thể tên là **Riecz representation
> theorem**)  nói rằng, **bất cứ khi nào ta có một vector -> scalar function**
> với vector **x** ∈ **Hilbert space**:
>
>
>
> THÌ **DERIVATIVE**, NHƯ ĐÃ NÓI, **LÀ MỘT LINEAR OPERATOR ACT
> ON dx**, ĐỂ CHO RA **SCALAR (*) ĐỀU PHẢI CÓ DẠNG LÀ INNER
> PRODUCT CỦA MỘT VECTOR NÀO ĐÓ VỚI dx**.
>
>
>
> **f(x) = f'(x)[dx] ⇨ = [some vector] . dx**
>
>
>
> Và ta gọi vector đó chính là **gradient ∇f**
>
>
>
> (*): (và cái **linear operator act on một vector cho ra scalar** người ta gọi là
> **linear-form**).
>
>
>
> DO ĐÓ, **KHI TA TRIỂN KHAI RA ĐƯỢC** DẠNG:
>
>
>
> **df = [vector gì đó] . dx** thì vector gì đó **CHÍNH LÀ GRADIENT**

<br>

<a id="node-09jk020"></a>

###### Matrix inner product — weighted inner product on ℝⁿ
<sub>Tích vô hướng ma trận — tích vô hướng có trọng số trên ℝⁿ</sub>

<p align="center"><kbd><img src="assets/esz34o70f5n.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ là **column vector truyền thống**. Thì ta có phép **dot product**
> quen thuộc (gọi là **Euclidean dot product**): **x . y = Σ xi*yi**
>
>
>
> Bên cạnh đó, ở class này ta **được biết thêm** là còn **có các dạng dot
> product khác**, một trong số đó là **weighted dot product**:
>
>
>
> **x .w y = Σ wi*xi*yi** với mọi **wi phải dương** (để thỏa rule 3)
>
>
>
> Cái này gs cho rằng **sẽ hữu ích** với các bài toán như **statistic**, ví dụ
> như khi ta có các **measurement với độ tin cậy khác nhau** và ta muốn
> **gắn trọng số nhỏ hơn cho những cái có độ tin cậy thấp**.
>
>
>
> **hoặc** là khi ta có **các unit khác nhau**, thì **wi cũng có thể coi như một
> các để scale các measurement**
>
>
>
> Và cái này có thể được **thể hiện theo lối linear algebra**: 
>
>
>
> = **xᵀdiag([w1, ...wn])x**  không khó để hiểu
>
>
>
> Thế thì có **một dạng khái quát hơn**, khi ta **đặt matrix W bất kì vào**:
>
>
>
> **x .W y = xᵀWy**
>
>
>
> Thì dĩ nhiên để **thỏa rule 1**, **W phải symmetric**. Và để **thỏa rule 3** 
> thì **xᵀWx phải ≥ 0** và chỉ bằng 0 khi z = 0 Và MIT 18.06 đã dạy ta 
> rằng đây là một **Positive Definite matrix.**
>
>
>
> Quả thật trường hợp **W = diag(w1, ..wn)** thì với **wi > 0** thì nó cũng
> là matrix ≻ 0

<br>

<a id="node-n3czrxm"></a>

###### Matrix inner product — isomorphism between matrices and vectors
<sub>Tích vô hướng ma trận — đẳng cấu giữa ma trận và véc-tơ</sub>

<p align="center"><kbd><img src="assets/1xe4c2pcoe2.png" width="80%"></kbd></p>

> [!NOTE]
> Ta qua **ví dụ khác** với vector space là **mọi matrix thực (m, n).** 
>
>
>
> Đại khái gs nói là như thầy Allan đã từng dạy trong **Julia** ta **có hàm** 
> vec để "**flatten**" matrix ra (mà cơ bản là chồng / stack các cột lại với
> nhau t**hành một column vector** ∈ **R^m*n)**
>
>
>
> Gs giải thích về khái niệm **isomorphism** **chỉ cần hiểu** **đại khá**i là khi
> ta **cộng hai matrix A, B thì kết quả cũng như ta cộng hai vector vec(A)
> vec(B)** (ý nói là việc **stack các cột lại chỉ thay đổi vị trí, chứ nó vẫn vậy**)

<br>

<a id="node-ngreyrc"></a>

###### Matrix inner product — definition of Frobenius inner product
<sub>Tích vô hướng ma trận — định nghĩa tích vô hướng Frobenius</sub>

<p align="center"><kbd><img src="assets/8lc9egphsso.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, gs nhấn mạnh **KHÔNG BAO GIỜ CHỈ CÓ MỘT INNER
> PRODUCT** mà **luôn có nhiều cách** (again, nhớ rằng **yêu cầu** của inner
> product **chỉ là** phép tính **làm sao từ hai vector cho ra kết quả scalar**)
>
>
>
> Và **inner product** mà tương ứng với vector case **u.v** thì chính là **A . B**
>
>
>
> Và **để từ hai matrix cho ra scalar** thì **một cách đơn giản** là **element-wise
> nhân component** của A và B **rồi** **cộng lạ**i
>
>
>
> Trong Julia: **sum (A.*B)**
>
>
>
> Có thể thể hiện toán học: **Σij Aij*Bij**
>
>
>
> hoặc dùng vec: **vec(A)ᵀvec(B)**
>
>
>
> hoặc **linear algebra** cho ta cách thể hiện rất hay: **tr(AᵀB)**
>
>
>
> vì sao: **tr()** như đã biết là **tổng các entries trên đường chéo**.
>
>
>
> Và trên **đường chéo của AᵀB** chính là **dot product của cột i của A**
> và **cột i của B**. Nên cộng lại hết chính là Σij Aij*Bij

<br>

<a id="node-iqo2hcr"></a>

###### Matrix inner product — definition of Frobenius norm
<sub>Tích vô hướng ma trận — định nghĩa chuẩn Frobenius</sub>

<p align="center"><kbd><img src="assets/dt8adex1xn9.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó (sau khi **đã có / biết định nghĩa của inner product giữa
> hai matrix**) ta sẽ biết về **Frobenius norm**
>
>
>
> Thì cái này **tương ứng với Euclidean norm**: ||u|| = **√(u.u)**
>
>
>
> Thì **||A|| = √(A. A)**
>
>
>
> Và với A . A = tr(AᵀA). Ta có **||A|| = √tr(AᵀA)**

<br>

<a id="node-n8mepgu"></a>

###### Gradient of ||A||_F — derivation (1/4): chain rule on norm
<sub>Gradient của ||A||_F — đạo hàm (1/4): quy tắc chuỗi cho chuẩn</sub>

<p align="center"><kbd><img src="assets/cpajm1hay35.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì xét một ví dụ, lấy luôn **Frobenius** norm function **f(A) = ||A||** (gs
> nói thêm **vì inner product có nhiều loại**, **nên norm cũng vậy**, nên
> thường ta có thể **ghi thêm chữ F để phân biệt**)
>
>
>
> Để **tính derivative của functio**n này, gs cho rằng TA **CỨ VIỆC DÙNG
> CHAIN-RULE**:
>
>
>
> Áp dụng công thức / kiến thức **derivative của hàm √**: 
>
>
>
> f**(u) = √u = u^1/2** ⇨ **f'(u) = 1/2 u^-1/2 = 1/(2√u)**. 
>
>
>
> Hay **df/du = 1/(2√u)** hay df = 1/(2√u) du
>
>
>
> Do đó: **df = 1/2√tr(AᵀA) d(tr(AᵀA))**

<br>

<a id="node-miwha1p"></a>

###### Gradient of ||A||_F — derivation (2/4): differential of trace
<sub>Gradient của ||A||_F — đạo hàm (2/4): vi phân của vết</sub>

<p align="center"><kbd><img src="assets/8v7au5tq3pc.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, xét d(tr(AᵀA)).
>
>
>
> Ta xét d(tr(B)) trước
>
>
>
> Thì theo cách làm quen thuộc: d(tr(B)) = tr(B + dB) - tr(B)
>
>
>
> Thế thì, **trace operator** có tính **linearity**: **tổng entries trên đường chéo của U+V** đơn giản là **tổng entries đường chéo của U** + **tổng entries đường chéo của V**.
>
>
>
> Do đó tr(B + dB) - tr(B) = tr(B) + tr(dB) - tr(B) = tr(dB)
>
>
>
> Do đó d(tr(AᵀA)) = tr(d(AᵀA))
>
>
>
> ⇨ df = 1/2√tr(AᵀA) tr(d(AᵀA)) 
>
>
>
> Thay √tr(AᵀA) = ||A|| cho gọn
>
>
>
> = 1/2||A|| tr(d(AᵀA))

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, giải thích rõ ràng tính tuyến tính của toán tử trace giúp hoán đổi vi phân và trace d(tr(B)) = tr(dB).
>
> **✓ Strengths**
> - Giải thích bản chất tính tuyến tính (linearity) của toán tử trace một cách trực quan qua tổng các phần tử trên đường chéo.
> - Từng bước suy luận từ vi phân hàm hợp (chain rule) đến việc hoán đổi d và tr rất mạch lạc và khớp chính xác với bài giảng.
>
> **💡 Deeper notes**
> - Hàm chuẩn Frobenius f(A) = ||A||_F không khả vi tại A = 0 (do mẫu số chứa ||A||), nên công thức vi phân này chỉ áp dụng khi A ≠ 0.

<br>

<a id="node-rk5gthv"></a>

###### Gradient of ||A||_F — derivation (3/4): expanding d(AᵀA) via trace cyclicity
<sub>Gradient của ||A||_F — đạo hàm (3/4): khai triển d(AᵀA) qua tính hoán vị của vết</sub>

<p align="center"><kbd><img src="assets/lvaepr8tua.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi tới đây ta dùng lại kết quả mà ko khó để làm lại dAᵀA = (dA)ᵀA + AᵀdA
>
>
>
> ⇨ df = 1/2||A|| tr(d(AᵀA)) 
>
>
>
> = 1/2||A|| tr((dA)ᵀA + AᵀdA)
>
>
>
> = 1/2||A|| [tr((dA)ᵀA) + tr(AᵀdA)]   |  dùng linearity
>
>
>
> và một kiến thức nữa không khó hiểu là dùng dù AB khác BA nhưng 
> tr(AB) = tr(BA)
>
>
>
> Do đó 1/2||A|| [tr((dA)ᵀA) + tr(AᵀdA)] 
>
>
>
> = 1/2||A|| 2[tr(AᵀdA)] 
>
>
>
> = 1/**||A|| [tr(AᵀdA)]**

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **65/100** · ✗ Fix first
>
> Ghi chú đã nắm được khung biến đổi vi phân của chuẩn Frobenius, nhưng bị sai bản chất ở bước giải thích tr((dA)ᵀA) = tr(AᵀdA) do nhầm lẫn giữa tính chất vết của ma trận chuyển vị với tính chất giao hoán tuần hoàn.
>
> **🔴 Critical issues**
>
> **1.** *"và một kiến thức nữa không khó hiểu là dùng dù AB khác BA nhưng tr(AB) = tr(BA)

Do đó 1/2||A|| [tr((dA)ᵀA) + tr(AᵀdA)] = 1/2||A|| 2[tr(AᵀdA)]"*
>
> Dùng tính chất cyclic tr(AB) = tr(BA) chỉ biến đổi tr((dA)ᵀA) thành tr(A(dA)ᵀ), hoàn toàn không suy ra được tr(AᵀdA). Để có tr((dA)ᵀA) = tr(AᵀdA), ta phải dùng tính chất tr(B) = tr(Bᵀ) (với B = (dA)ᵀA, thì Bᵀ = AᵀdA như trong phần 'note 2' của bài giảng). Nhầm lẫn này dẫn đến sai lệch bản chất toán học khi thao tác với ma trận.
>
>
> **🟡 Minor issues**
>
> **1.** *"dAᵀA = (dA)ᵀA + AᵀdA"*
>
> Cách viết thiếu dấu vi phân bên vế trái: cần viết chuẩn là d(AᵀA) = (dA)ᵀA + AᵀdA (hoặc d(Aᵀ)A + AᵀdA) để tránh nhầm dAᵀA là một tích thay vì vi phân của tích.
>
>
> **✓ Strengths**
> - Áp dụng chính xác quy tắc dây chuyền (chain rule) từ giải tích cơ bản để vi phân căn bậc hai.
> - Nắm được tính chất tuyến tính của toán tử vết (trace) để tách thành tổng hai trace.
>
> **💡 Deeper notes**
> - A là ma trận kích thước m x n nên AᵀdA có kích thước n x n, trong khi nếu áp dụng tr(AB)=tr(BA) thì A(dA)ᵀ lại có kích thước m x m; dù vết của chúng bằng nhau nhưng biểu thức ma trận bên trong hoàn toàn khác nhau.
> - Chuẩn Frobenius ||A||_F cần điều kiện A khác ma trận không (A ≠ 0) để mẫu số ||A|| xác định khi lấy đạo hàm/vi phân.

<br>

<a id="node-u6y2jub"></a>

###### Gradient of ||A||_F — derivation (4/4): identifying the gradient
<sub>Gradient của ||A||_F — đạo hàm (4/4): xác định gradient</sub>

<p align="center"><kbd><img src="assets/5m2h7n00l6v.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì = 1/||A|| [tr(AᵀdA)] mà tr(AᵀdA) theo định nghĩa của inner
> product chính là A . dA
>
>
>
> Nên df = 1/||A|| (A . dA)
>
>
>
> Và vì ||A|| chỉ là scalar có thể coi như ta scale A trước rồi inner
> product sau nên df = (A / ||A||) . dA
>
>
>
> Vậy df(A) = f'(A)[dA] = (A / ||A||) . dA
>
>
>
> Nên gradient ∇f(A) CHÍNH LÀ A / ||A||
>
>
>
> Và với column vector cũng vậy ∇f(x) với f(x) = ||x|| cũng = **x / ||x||**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, giải thích rõ ràng cách đồng nhất vi phân dạng $df = \langle \nabla f(A), dA \rangle$ qua tích vô hướng Frobenius để suy ra gradient ma trận và liên hệ chuẩn xác với đạo hàm vector.
>
> **✓ Strengths**
> - Hiểu chính xác định nghĩa tích vô hướng Frobenius $\text{tr}(A^T dA) = A : dA$ để đồng nhất thành công gradient từ dạng vi phân $df$.
> - Mở rộng và liên hệ chuẩn xác dạng gradient của chuẩn Frobenius ma trận với đạo hàm chuẩn Euclid quen thuộc của vector $\nabla \|x\| = x / \|x\|$.
>
> **💡 Deeper notes**
> - Công thức gradient $\nabla f(A) = A / \|A\|$ chỉ xác định khi $A \neq 0$ (chuẩn Frobenius không khả vi tại gốc ma trận không).

<br>

<a id="node-e3y87ef"></a>

###### Gradient of ||A||_F — remark: equivalence with partial derivatives
<sub>Gradient của ||A||_F — nhận xét: sự tương đương với đạo hàm riêng</sub>

<p align="center"><kbd><img src="assets/znzaqiaq7bk.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái ko có gì, ý là công thức rất gọn mà ta tìm được quả
> thật chính là cái mà 18.02 nói, là matrix các partial derivative

<br>

<a id="node-n789s4s"></a>

###### Gradient of xᵀAy — dimension analysis of vectors and matrix
<sub>Gradient của xᵀAy — phân tích chiều của các véc-tơ và ma trận</sub>

<p align="center"><kbd><img src="assets/7xiq6sy9rz.png" width="80%"></kbd></p>

> [!NOTE]
> Phần tiếp theo ta sẽ làm một cái phức tạp hơn là **f(A) = det A**. Để thấy
> kết quả nó là **∇f(A) = det A (A⁻¹)ᵀ**.
>
>
>
> Nhưng trước tiên ta làm một ví dụ đơn giản hơn là f(A) = **xᵀAy**.
>
>
>
> Với A là matrix **[m, n]** thì gs hỏi **x và y** là vector có bao nhiêu components.
>
>
>
> Quá đơn giản, nhờ MIT 18.06 ta biết **Ay sẽ là linear combination** của **A's
> columns** với coefficients là **components của y**, nên vì A có **n columns** nên
> y phải là **R^n vector**.
>
>
>
> Sau đó **x(Ay)** sẽ có là dot product của x và vector Ay, mà vector **Ay là linear
> combination của các A's columns** nên nó cũng có **m component** như A's 
> columns. Vậy x phải là **R^m vector**. Hiểu vậy giúp ta thấy sâu vấn đề hơn
> thay vì chỉ dựa vào shape compatible

<br>

<a id="node-um3ygrp"></a>

###### Gradient of xᵀAy — derivation (1/2): differential using trace cyclicity
<sub>Gradient của xᵀAy — đạo hàm (1/2): vi phân dùng tính hoán vị của vết</sub>

<p align="center"><kbd><img src="assets/0713rwp60s35.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, dễ thấy df = **xᵀ(dA)y** (xᵀ(A+dA)y - xᵀAy)
>
>
>
> Và theo lí thuyết bữa giờ, ta phải **tìm cách triển khai nó
> trở thành dạng inner product của cái gì đó với dA**. Thì 
> cái gì đó sẽ chính là **∇f(A)**.
>
>
>
> Thế thì làm sao để cho thấy xᵀ(dA)y = ∇f . dA
>
>
>
> Đầu tiên ta sẽ nói về tính chất của **trace**: 
>
>
>
> **Trace của scalar bằng chính nó** (giống như matrix có
> một component vậy). Và vì **df là scalar,** nên ta có thể viết:
>
>
>
> **df = xᵀdAy = tr(xᵀdAy)**
>
>
>
> Tính chất thứ hai là **CYCLIC**: Xuất phát từ **tr(AB) = tr(BA)**
>
>
>
> nên **tr(xᵀdAy)** =**tr[(xᵀdA)y]** = **tr[y(xᵀdA)]**  | coi A = xᵀdA, B = y
>
>
>
> = tr[(yxᵀ)(dA)] = **tr(dAyxᵀ)**   |  coi A - yxᵀ, B = dA
>
>
>
> Đại khái là ta có thể hiểu cyclic properties là như vậy
>
>
>
> Nên ở đây ta sẽ có thể có **df = tr[(yxᵀ)dA]**

<br>

<a id="node-pkow4ed"></a>

###### Gradient of xᵀAy — derivation (2/2): identifying the gradient xyᵀ
<sub>Gradient của xᵀAy — đạo hàm (2/2): xác định gradient là xyᵀ</sub>

<p align="center"><kbd><img src="assets/pn8wx7tsejd.png" width="80%"></kbd></p>

> [!NOTE]
> Và tới đây phần trước ta đã biết **A.B = tr(AᵀB)**
>
>
>
> Nên ở đây **tr[(yxᵀ) . dA]** CHÍNH LÀ **tr[(xyT)ᵀ . dA]**
>
>
>
> VÀ NÓ CHÍNH LÀ **(xyT) . dA**
>
>
>
> Vậy ∇f(A) CHÍNH LÀ **(xyT)**
>
>
>
> Gs chia sẻ một ý quan trọng, đó là **bất kể khi nào ta thấy
> một vector** (vector theo nghĩa rộng, ví dụ matrix) **-> scalar**
> function thì ta **BIẾT CHẮC df PHẢI CÓ DẠNG INNER
> PRODUCT GIỮA VECTOR (again vector theo nghĩa rộng)
> VÀ dA. VẤN ĐỀ LÀ TA CẦN CHUYỂN / TRIỂN KHAI SAO
> CHO NÓ RA DẠNG INNER  PRODUCT ĐỂ CÓ THỂ THẤY
> ∇f LÀ GÌ**

**🔗 See also:** [Exercise 3.6 — MLE derivation for matrix parameter W *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/37_exercises.md#node-cq8t94f)

<br>

