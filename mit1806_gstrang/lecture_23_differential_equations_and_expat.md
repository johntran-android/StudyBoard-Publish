# Lecture 23: Differential Equations And Exp(at)

📊 **Progress:** `50` Notes | `56` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**51 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 51 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to differential equations and matrix exponential** · Mở đầu về phương trình vi phân và ma trận mũ |
| 1 | [Introduction — lecture overview](#node-frh4yc8)<br><sub>Mở đầu — tổng quan bài giảng</sub> |
| 2 | [Introduction — linear differential systems and matrix exponential](#node-ov815s4)<br><sub>Mở đầu — hệ vi phân tuyến tính và ma trận mũ</sub> |
| | **Example: 2x2 linear differential system** · Ví dụ: hệ phương trình vi phân tuyến tính 2x2 |
| 3 | [2x2 system example — initial condition and flow](#node-271jjtl)<br><sub>Ví dụ hệ 2x2 — điều kiện ban đầu và dịch chuyển</sub> |
| 4 | [2x2 system example — method: eigenvalues and eigenvectors](#node-ndbif9t)<br><sub>Ví dụ hệ 2x2 — phương pháp: trị riêng và vector riêng</sub> |
| 5 | [2x2 system example — finding eigenvalues via trace and determinant](#node-s4bb6wj)<br><sub>Ví dụ hệ 2x2 — tìm trị riêng qua vết và định thức</sub> |
| 6 | [2x2 system example — characteristic equation review](#node-jvc5y1h)<br><sub>Ví dụ hệ 2x2 — ôn lại phương trình đặc trưng</sub> |
| 7 | [2x2 system example — role of eigenvalues in solution](#node-yy0q0vl)<br><sub>Ví dụ hệ 2x2 — vai trò của trị riêng trong nghiệm</sub> |
| 8 | [2x2 system example — finding eigenvector for λ = 0](#node-oxteisg)<br><sub>Ví dụ hệ 2x2 — tìm vector riêng cho λ = 0</sub> |
| 9 | [2x2 system example — finding eigenvector for λ = -3](#node-bwe4x6a)<br><sub>Ví dụ hệ 2x2 — tìm vector riêng cho λ = -3</sub> |
| 10 | [2x2 system example — eigenvector direction and scaling](#node-kqf351m)<br><sub>Ví dụ hệ 2x2 — phương và tỉ lệ của vector riêng</sub> |
| 11 | [2x2 system example — form of general solution](#node-86f383i)<br><sub>Ví dụ hệ 2x2 — dạng của nghiệm tổng quát</sub> |
| 12 | [2x2 system example — verifying pure exponential solutions](#node-lcuitud)<br><sub>Ví dụ hệ 2x2 — kiểm tra nghiệm mũ cơ bản</sub> |
| 13 | [2x2 system example — comparing discrete and continuous systems](#node-d0rdfsb)<br><sub>Ví dụ hệ 2x2 — so sánh hệ rời rạc và liên tục</sub> |
| 14 | [2x2 system example — assembling the general solution](#node-4zyxvy3)<br><sub>Ví dụ hệ 2x2 — ráp nghiệm tổng quát hoàn chỉnh</sub> |
| 15 | [2x2 system example — applying initial condition](#node-5qeul7s)<br><sub>Ví dụ hệ 2x2 — áp dụng điều kiện ban đầu</sub> |
| 16 | [2x2 system example — solving for coefficients c](#node-xwat2so)<br><sub>Ví dụ hệ 2x2 — giải tìm hệ số c</sub> |
| 17 | [2x2 system example — steady state as t approaches infinity](#node-7bzf5vx)<br><sub>Ví dụ hệ 2x2 — trạng thái dừng khi t tiến tới vô cùng</sub> |
| | **Stability of linear differential systems** · Tính ổn định của hệ phương trình vi phân tuyến tính |
| 18 | [System stability — stability condition: re(λ) 0](#node-b85i7xz)<br><sub>Tính ổn định — điều kiện ổn định: re(λ) 0</sub> |
| 19 | [System stability — exponential decay as t approaches infinity](#node-xcpudvl)<br><sub>Tính ổn định — hàm mũ triệt tiêu khi t tiến tới vô cùng</sub> |
| 20 | [System stability — complex eigenvalues and magnitude of e^(λt)](#node-mmyq26c)<br><sub>Tính ổn định — trị riêng phức và độ lớn của e^(λt)</sub> |
| 21 | [System stability — steady state vs blow up](#node-u8hhsmk)<br><sub>Tính ổn định — trạng thái dừng và trạng thái bùng nổ</sub> |
| 22 | [System stability — 2x2 stability test via trace and det](#node-qo5kxxe)<br><sub>Tính ổn định — kiểm tra hệ 2x2 qua vết và định thức</sub> |
| | **Decoupling systems via diagonalization** · Tách hệ vi phân bằng phép chéo hóa |
| 23 | [Decoupling systems — solving workflow overview](#node-k6w3l4c)<br><sub>Tách hệ vi phân — tổng quan các bước giải</sub> |
| 24 | [Decoupling systems — initial condition matrix form u(0) = Sc](#node-5bnzx9f)<br><sub>Tách hệ vi phân — dạng ma trận điều kiện đầu u(0) = Sc</sub> |
| 25 | [Decoupling systems — change of variables u = Sv](#node-galcx3o)<br><sub>Tách hệ vi phân — đổi biến u = Sv</sub> |
| 26 | [Decoupling systems — obtaining uncoupled system dv/dt = Λv](#node-nt7lhdb)<br><sub>Tách hệ vi phân — thu được hệ tách biệt dv/dt = Λv</sub> |
| 27 | [Decoupling systems — uncoupled scalar equations](#node-3cjhhg2)<br><sub>Tách hệ vi phân — các phương trình vô hướng độc lập</sub> |
| 28 | [Decoupling systems — exponential solution representation](#node-hm59yue)<br><sub>Tách hệ vi phân — biểu diễn nghiệm dạng hàm mũ</sub> |
| | **Matrix exponential and diagonalization** · Ma trận mũ và phép chéo hóa |
| 29 | [Matrix exponential — taylor series definition for e^x](#node-145irtj)<br><sub>Ma trận mũ — định nghĩa chuỗi Taylor cho hàm e^x</sub> |
| 30 | [Matrix exponential — power series definition of e^(At)](#node-djr7l5a)<br><sub>Ma trận mũ — định nghĩa chuỗi lũy thừa của e^(At)</sub> |
| 31 | [Matrix exponential — analogy with geometric matrix series](#node-e2gqwl0)<br><sub>Ma trận mũ — tương đồng với chuỗi cấp số nhân ma trận</sub> |
| 32 | [Matrix exponential — derivative of e^(At)u(0) equals Au(t)](#node-lwzum6q)<br><sub>Ma trận mũ — đạo hàm của e^(At)u(0) bằng Au(t)</sub> |
| 33 | [Matrix exponential — connecting e^(At) to S e^(Λt) S⁻¹](#node-ckdooia)<br><sub>Ma trận mũ — liên hệ e^(At) với S e^(Λt) S⁻¹</sub> |
| 34 | [Matrix exponential — central identity e^(At) = S e^(Λt) S⁻¹](#node-6knut4h)<br><sub>Ma trận mũ — đồng nhất thức cốt lõi e^(At) = S e^(Λt) S⁻¹</sub> |
| 35 | [Matrix exponential — proof (1/3): series expansion of e^(At)](#node-8g3tm95)<br><sub>Ma trận mũ — chứng minh (1/3): khai triển chuỗi e^(At)</sub> |
| 36 | [Matrix exponential — convergence of matrix power series](#node-iq9opcv)<br><sub>Ma trận mũ — sự hội tụ của chuỗi lũy thừa ma trận</sub> |
| 37 | [Matrix exponential — proof (2/3): inserting A = SΛS⁻¹](#node-ppybkv6)<br><sub>Ma trận mũ — chứng minh (2/3): đưa A = SΛS⁻¹ vào chuỗi</sub> |
| 38 | [Matrix exponential — proof (3/3): factoring out S and S⁻¹](#node-nvlbs8p)<br><sub>Ma trận mũ — chứng minh (3/3): đặt thừa số chung S và S⁻¹</sub> |
| 39 | [Matrix exponential — conclusion of the identity](#node-r5pyiur)<br><sub>Ma trận mũ — kết luận đồng nhất thức</sub> |
| 40 | [Matrix exponential — requirement of n independent eigenvectors](#node-ykey4bf)<br><sub>Ma trận mũ — điều kiện đủ n vector riêng độc lập</sub> |
| 41 | [Matrix exponential — diagonal entries of e^(Λt)](#node-q8ql20s)<br><sub>Ma trận mũ — các phần tử đường chéo của e^(Λt)</sub> |
| 42 | [Matrix exponential — equivalence of solution formulations](#node-qz8n3kq)<br><sub>Ma trận mũ — tính tương đương giữa các cách viết nghiệm</sub> |
| | **Stability criteria in the complex plane** · Tiêu chuẩn ổn định trên mặt phẳng phức |
| 43 | [Stability criteria — decay condition via e^(Λt) - 0](#node-4z6si2m)<br><sub>Tiêu chuẩn ổn định — điều kiện triệt tiêu qua e^(Λt) - 0</sub> |
| 44 | [Stability criteria — negative real part condition Re(λ) 0](#node-nu0o4uw)<br><sub>Tiêu chuẩn ổn định — điều kiện phần thực âm Re(λ) 0</sub> |
| 45 | [Stability criteria — left half of the complex plane](#node-gjv6zcn)<br><sub>Tiêu chuẩn ổn định — nửa trái của mặt phẳng phức</sub> |
| 46 | [Stability criteria — discrete unit circle vs continuous half-plane](#node-6ak3ai7)<br><sub>Tiêu chuẩn ổn định — đường tròn đơn vị rời rạc và nửa mặt phẳng</sub> |
| | **Converting higher-order ODEs to first-order systems** · Chuyển phương trình vi phân cấp cao về hệ cấp một |
| 47 | [Higher-order ODEs — reducing second-order equation to first-order system](#node-z0rzkh9)<br><sub>PT vi phân cấp cao — hạ bậc phương trình cấp hai về hệ cấp một</sub> |
| 48 | [Higher-order ODEs — defining vector u and first companion row](#node-rba9hoh)<br><sub>PT vi phân cấp cao — định nghĩa vector u và hàng đầu của ma trận</sub> |
| 49 | [Higher-order ODEs — completing companion matrix for y'' + by' + ky = 0](#node-5bavnju)<br><sub>PT vi phân cấp cao — hoàn thiện ma trận kèm cho y'' + by' + ky = 0</sub> |
| 50 | [Higher-order ODEs — generalizing to fifth-order companion matrix](#node-5t5hktu)<br><sub>PT vi phân cấp cao — tổng quát hóa cho ma trận kèm cấp năm</sub> |
| 51 | [Higher-order ODEs — lecture summary: powers vs exponential](#node-z3evkkw)<br><sub>PT vi phân cấp cao — tóm tắt bài giảng: lũy thừa và hàm mũ</sub> |

</details>

---

<a id="node-ond6r17"></a>

<br>

<a id="node-frh4yc8"></a>

## Introduction — lecture overview
<sub>Mở đầu — tổng quan bài giảng</sub>

<p align="center"><kbd><img src="assets/uxacafc5hsn.png" width="80%"></kbd></p>

<br>

<a id="node-ov815s4"></a>

### Introduction — linear differential systems and matrix exponential
<sub>Mở đầu — hệ vi phân tuyến tính và ma trận mũ</sub>

<p align="center"><kbd><img src="assets/u4317aouiq9.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này giáo sư sẽ nói về hệ **PHƯƠNG TRÌNH VI PHÂN**.
> là system of equation mà trong đó có **first order derivative**
> (đạo hàm cấp 1) và **hệ số hằng số**.
>
>
>
> Và gs cho rằng nếu ta **làm đúng cách** thì nó sẽ hóa ra 
> là **bài toán linear algebra**.
>
>
>
> Và trong quá trình đó ta sẽ thảo luận về một thứ **tương 
> tự như bài trước** ta đã làm khi ta nói về việc **lũy thừa** một
> matrix A^k Thì nay ta sẽ nói về **exponential một matrix e^A**

<br>

<a id="node-271jjtl"></a>

#### 2x2 system example — initial condition and flow
<sub>Ví dụ hệ 2x2 — điều kiện ban đầu và dịch chuyển</sub>

<p align="center"><kbd><img src="assets/4kz3bdungmm.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho một **initial** condition, **u(0) = [1 0]ᵀ** và nói rằng
> điều này có nghĩa **là "lúc đầu" mọi thứ đều nằm trong
> u1** (ý là mọi giá trị đều trong component thứ nhất của
> vector u)
>
>
>
> Nhưng khi **t tăng lên**, thì vì **du2/dt** có một thành phần
> **+ u1**  và - 2 × u2 và du1/dt thì - u1, + 2 × u2 nên kiểu như là
> nó sẽ **move ra khỏi u1, đi vào u2**

<br>

<a id="node-ndbif9t"></a>

##### 2x2 system example — method: eigenvalues and eigenvectors
<sub>Ví dụ hệ 2x2 — phương pháp: trị riêng và vector riêng</sub>

<p align="center"><kbd><img src="assets/gtueb3lm4md.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ theo sát sự chuyển dịch đó bằng cách **xem xét
> eigenvector và eigenvalue của matrix**

<br>

<a id="node-s4bb6wj"></a>

###### 2x2 system example — finding eigenvalues via trace and determinant
<sub>Ví dụ hệ 2x2 — tìm trị riêng qua vết và định thức</sub>

<p align="center"><kbd><img src="assets/oxhxhpr16t.png" width="80%"></kbd></p>

> [!NOTE]
> Gs hỏi luôn ta **có thể biết eigenvalue nào của A** không?
>
>
>
> Thử trả lời: Ta đã biết gs nói **matrix nxn sẽ có n eigenvalue**.
>
>
>
> Vậy matrix này có **2 eigenvalue**. Ta cũng đã biết **tổng
> của chúng sẽ là Trace của A** = các giá trị trên đường chéo
> = -1 + (-2) = -3. Và ta cũng biết **tích của chúng sẽ là det
> A**. det A dễ thấy ngay là bằng **0**. (*) Vậy suy ra ngay sẽ
> có **một eigenvalue bằng 0**. Và từ việc tổng của chúng
> bằng -3 nên suy ra luôn **eigenvalue còn lại là -3.**
>
>
>
> (*) Việc dễ thấy det bằng 0 nói trên có thể do nhẩm tính
> bởi công thức det của 2x2 matrix, nhưng cũng có thể lí
> luận từ việc ta thấy **hai rows hay cols của chúng
> dependent**. Thành ra chắc chắn chỉ có 1 pivot columns,
> và 1 free columns. Và như vậy thì có một 1 special
> solution, hay 1 basis vector của nullspace. Và **vector
> (khác 0) trong nullspace chính là eigenvetors với
> eigenvalue = 0**

<br>

<a id="node-jvc5y1h"></a>

###### 2x2 system example — characteristic equation review
<sub>Ví dụ hệ 2x2 — ôn lại phương trình đặc trưng</sub>

<p align="center"><kbd><img src="assets/ns77m38hq3.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: hoàn toàn chính xác. và ta có thể kiểm tra bằng cách
> xây dựng **characteristic equation** để solve ra λ
>
>
>
> Review chút, theo định nghĩa, eigenvector là vector (khác 0) mà
> chỉ bị scale bởi A, tức Ax = λx. Điều này đồng nghĩa
> (A-λI)x = 0, cho thấy eigenvector của A chính là vector
> trong nullspace của A-λI. Vậy thì nếu x tồn tại, đồng
> nghĩa nullspace của A-λI không rỗng, do đó matrix này
> là singular và singular matrix thì det = 0.
>
>
>
> Vậy từ đó ta sẽ thiết lập equation det (A-λI) = 0 để giải
> tìm λ (khiến A-λI) singular, và sau đó ta sẽ tìm
> nullspace basis của nó để có eigenvector của A. Equation trên
> gọi là characteristic equation (phương trình đặc trưng)

<br>

<a id="node-yy0q0vl"></a>

###### 2x2 system example — role of eigenvalues in solution
<sub>Ví dụ hệ 2x2 — vai trò của trị riêng trong nghiệm</sub>

<p align="center"><kbd><img src="assets/2ih3eqpzzi5.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho biết dù tí nữa tự ta sẽ thấy, nhưng ông cho biết
> trước rằng, **hai eigenvalues** này sẽ "làm nên" / **"tham
> gia" vào hai phần của solution**.
>
>
>
> Trong đó phần thứ nhất, với **eigenvalue = -3**, thì nó sẽ
> **khiến e^-3t nhỏ dần nhỏ dần về 0** khi t tăng lên đến vô
> cùng (vì đồ thị của hàm e^x sẽ về 0 khi x về -inf, và về inf khi
> x về inf)
>
>
>
> Còn **eigenvalue thứ 2 (=0)** sẽ **tham gia trong e^0t = e^0 = 1
> và phần này luôn bằng 1 với mọi t**.
>
>
>
> Như vậy là khi t tăng lên, solution với **một phần là constant**,
> **một phần nhỏ dần về 0**, để khi t lớn chỉ còn lại một phần
> mà ta quan tâm

<br>

<a id="node-oxteisg"></a>

###### 2x2 system example — finding eigenvector for λ = 0
<sub>Ví dụ hệ 2x2 — tìm vector riêng cho λ = 0</sub>

<p align="center"><kbd><img src="assets/sozrrl75rva.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: **eigenvector** là gì?
>
>
>
> Thử trả lời: vì λ = 0 rồi, nun **nullspace của (A - λ𝐈) cũng là
> của A**. Nói rõ hơn là, ta đã biết non-zero vector trong
> nullspace hay có thể nói basis vector của nullspace của
> A-λI sẽ chính là eigenvector của A ứng với
> eigenvalue λ. Mà ở đây λ = 0, thì A và
> A-λI là một, nên nullspace của A-lmd × I chính là
> nullspace của A. Điều này cũng phản ánh **sự thật** đơn
> giản rằng, **nếu nullspace của A có dim > 0**, thì **basis
> của N(A) chính là eigenvector** vì đó là non-zero vector
> **ứng với eigenvalue = 0**, do Ax=0 × x)
>
>
>
> Vậy tìm nullspace của A, thì ta thấy ngay **cols 2 là free cols**
> / ứng với free variable. Ta **chọn giá trị của nó bằng 1**.
>
>
>
> Thì thế vào tính pivot variable (x1) ra bằng 2. **Vậy [2 1] là
> một vector trong basis của nullspace** của A, đó **chính là
> eigenvector thứ nhất**

<br>

<a id="node-bwe4x6a"></a>

###### 2x2 system example — finding eigenvector for λ = -3
<sub>Ví dụ hệ 2x2 — tìm vector riêng cho λ = -3</sub>

<p align="center"><kbd><img src="assets/avww1r8n4fo.png" width="80%"></kbd></p>

> [!NOTE]
> Với eigenvalue = -3, thì A-λI là [2, 2; 1, 1], tìm special
> solution (basis của nullspace của A-λI) ra **[-1, 1]** đây
> chính là eigenvector thứ 2

<br>

<a id="node-kqf351m"></a>

###### 2x2 system example — eigenvector direction and scaling
<sub>Ví dụ hệ 2x2 — phương và tỉ lệ của vector riêng</sub>

<p align="center"><kbd><img src="assets/4c8rvb5zs3f.png" width="80%"></kbd></p>

> [!NOTE]
> gs cũng làm như vậy, có điều với eigenvector 2 thì ông
> chọn -1 cho free variable nên pivot variable là 1
>
>
>
> → eigenvector x2 = [1 -1] nhưng ta biết là mình tính ra
> [-1 1] thì vẫn đúng thôi vì với eigenvector ta chỉ quan tâm
> phương
>
>
>
> Vì **mọi vector trong line** đi qua vector đó **đều là thuộc
> nullspace** (của A-λI) .
>
>
>
> Mà đúng hơn cái line đó chính là nullspace, nên **mọi
> vector trong đó đều là eigenvectors (của A),** khi nói về
> eigenvectors thật ra ta đang quan tâm phương, không
> quan tâm hướng

**🔗 See also:** [2x2 system example — solving for coefficients c](#node-xwat2so)

<br>

<a id="node-86f383i"></a>

###### 2x2 system example — form of general solution
<sub>Ví dụ hệ 2x2 — dạng của nghiệm tổng quát</sub>

<p align="center"><kbd><img src="assets/yksnvjefi6.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết **GENERAL SOLUTION (nghiệm tổng
> quát)** sẽ là cấu thành bởi **2 special solution:**
>
>
>
> hay vector u(t) = c1(e^λ1t)*x1 + c2(e^λ2t)*x2 (u, x1, x2 là 
> vector)

<br>

<a id="node-lcuitud"></a>

###### 2x2 system example — verifying pure exponential solutions
<sub>Ví dụ hệ 2x2 — kiểm tra nghiệm mũ cơ bản</sub>

<p align="center"><kbd><img src="assets/27dqg3ztj6j.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/2pd4bstxc2l.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ check xem có đúng u1(t) = **e^(λ1t)*x1** là solution
> của **du/dt = Au** không **bằng cách** **thế vào du/dt =
> Au**
>
>
>
> Ta sẽ có:
>
>
>
> **Vế trái** là **du1/dt,** ta sẽ có derivative của **e^(λ1t)*x1**
> đối với t. Dùng chain rule (in calculus) ta có
>
>
>
> d [e^(λ1t)*x1] /dt = x1*[de^(λ1t)/d(λ1t)]*[d(λ1t)/dt]
>
>
>
> =x1*[ e^(λ1t) ] * [λ1] 
>
>
>
> **= e^(λ1t)*λ1x1** (vì e^(λ1 × t) là scalar nên move tùy ý)====
>
>
>
> **Vế phải: Au1 = Ae^(λ1t)*x1
>
>
>
> = e^(λ1t)*Ax1** (vì e^(λ1 × t) là scalar, nên có thể move tùy
> ý)
>
>
>
> = **e^(λ1t)*λ1x1** (vì x1 là eigenvector của A, ứng với
> eigenvalue  λ1, nên Ax1 = λ1x1)
>
>
>
> Và đây chính là vế trái. Vậy du1/dt = Au1
>
>
>
> nên u1(t) = **e^(λ1 × t)*x1** là một special solution của **du/dt
> = Au**
>
>
>
> tương tự thì u2(t) = e^(λ2t)*x2 cũng vậy

<br>

<a id="node-d0rdfsb"></a>

###### 2x2 system example — comparing discrete and continuous systems
<sub>Ví dụ hệ 2x2 — so sánh hệ rời rạc và liên tục</sub>

<p align="center"><kbd><img src="assets/d6zyx3jgfo9.png" width="80%"></kbd></p>

> [!NOTE]
> gs: cũng như bữa trước mình có **c1(λ1^k)x1 + c2(λ2^k)x2** là
> general solution của equation **u_k+1 = Au_k**
>
>
>
> Thì nay **c1(e^λ1t)x1 + c2(e^λ2t)x2** là general solution của
> **du/dt = Au**

<br>

<a id="node-4zyxvy3"></a>

###### 2x2 system example — assembling the general solution
<sub>Ví dụ hệ 2x2 — ráp nghiệm tổng quát hoàn chỉnh</sub>

<p align="center"><kbd><img src="assets/vxw3ilw74ye.png" width="80%"></kbd></p>

> [!NOTE]
> Và tương tự như bữa trước, khi ta có **eigenvalues λ1, λ2** và
> **eigenvectors x1, x2**, **ta gắn vào**, và để có thể hoàn chỉnh
> solution chỉ còn **phải tìm c1, c2** nữa thôi.

<br>

<a id="node-5qeul7s"></a>

###### 2x2 system example — applying initial condition
<sub>Ví dụ hệ 2x2 — áp dụng điều kiện ban đầu</sub>

<p align="center"><kbd><img src="assets/lnsh2phbzb.png" width="80%"></kbd></p>

> [!NOTE]
> Và để có c1, c2 ta sẽ dùng đến
> **initial condition**: u(0) = [1 0]ᵀ

<br>

<a id="node-xwat2so"></a>

###### 2x2 system example — solving for coefficients c
<sub>Ví dụ hệ 2x2 — giải tìm hệ số c</sub>

<p align="center"><kbd><img src="assets/wr8l77s7kp.png" width="80%"></kbd></p>

> [!NOTE]
> Và dùng initial condition có nghĩa là với t = 0, u_0 = [1 0],
>
>
>
> Thế vào u_0 = Sc (chú y S ta là matrix mà các columns là
> các eigenvectors x1, x2 mà ta đã tìm ra hồi nãy)
>
>
>
> ta tìm được c: **c1 = c2 = 1/3**

**🔗 See also:** [2x2 system example — eigenvector direction and scaling](#node-kqf351m)

<br>

<a id="node-7bzf5vx"></a>

###### 2x2 system example — steady state as t approaches infinity
<sub>Ví dụ hệ 2x2 — trạng thái dừng khi t tiến tới vô cùng</sub>

<p align="center"><kbd><img src="assets/r9txmszicd9.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó cho ta thấy rằng, xuất phát từ trạng thái ban đầu
> t=0 u(0) = [1 0] thì khi t tăng lên vô hạn thì u(t) sẽ như thế
> nào.
>
>
>
> Ta đã có:
>
>
>
> u(t) = **c1*(e^λ1 × t)*x1 + c2*(e^λ2t)*x2**
>
>
>
> với **λ1 = 0**, **λ2 =** **-3**
>
>
>
> thì khi **t lớn vô hạn** thì **c1*(e^λ1t)*x1** = **c1*(e^0)*x1** = **c1x1** 
> (e^0 = 1)
>
>
>
> Còn **c2*(e^λ2t)*x2** trở thành **c2 × 0 × x2 = 0** (vì e^[-infinity] = 0)
>
>
>
> Từ đó ta có u(t) đạt giá trị ổn định, tức trạng thái
> **STEADY stage là c1x1 = (1/3)*[2 1]ᵀ = [2/3 1/3]ᵀ**
>
>
>
> ===
>
>
>
> Nhưng gs cho biết **không phải lúc nào cũng như vậy**.
> **Đôi khi nó sẽ VANISH / disappear.** Đôi khi nó sẽ
> **BLOW UP.**
>
>
>
> Và **eigenvalue sẽ cho ta biết điều đó**

**🔗 See also:** [Matrix exponential — equivalence of solution formulations](#node-qz8n3kq)

<br>

<a id="node-b85i7xz"></a>

###### System stability — stability condition: re(λ) 0
<sub>Tính ổn định — điều kiện ổn định: re(λ) 0</sub>

<p align="center"><kbd><img src="assets/2yz0z0du8s8.png" width="80%"></kbd></p>

> [!NOTE]
> Trường hợp thứ nhất là **Đạt trạng thái ổn định** - **Stability:**
>
>
>
> đó là **u(t) tiến về 0** khi t lớn vô hạn:
>
>
>
> Thì điều này như ta thấy, sẽ xảy ra khi **MỌI EIGENVALUES
> ĐỀU ÂM HOẶC CÓ PHẦN THỰC ÂM NẾU LÀ SỐ PHỨC**
>
>
>
> Khi đó khi t → infinity, **e^(λt) → 0 dẫn đến mọi solution
> c_i*(e^λ_i × t)*x_i đều trở thành c_i × 0 × x_i = 0**

<br>

<a id="node-xcpudvl"></a>

###### System stability — exponential decay as t approaches infinity
<sub>Tính ổn định — hàm mũ triệt tiêu khi t tiến tới vô cùng</sub>

<p align="center"><kbd><img src="assets/e7e82c4f7vi.png" width="80%"></kbd></p>

> [!NOTE]
> khi x → -infinity thì e^x → 0

<br>

<a id="node-mmyq26c"></a>

###### System stability — complex eigenvalues and magnitude of e^(λt)
<sub>Tính ổn định — trị riêng phức và độ lớn của e^(λt)</sub>

<p align="center"><kbd><img src="assets/l90xax1xkd8.png" width="80%"></kbd></p>

> [!NOTE]
> Khúc này gs nói về việc **nếu λ là số phức thì sao**, ví
> dụ nó là -3 + 6i, phần real là -3.
>
>
>
> Thì gs cho rằng **trị tuyệt đối của e^(-3+6i)t bằng
> e^(-3t)**. Lí do là vì **trị** **tuyệt đối của e^(6i × t), bằng 1**.
>
>
>
> e^(-3+6i)t = e^(-3t+6it) = e^(-3t)*e^(6it)
>
>
>
> |e^(-3t)*e^(6it)| = |e^(-3t)| * |e^(6it)| = e^(-3t) * 1
>
>
>
> Vậy nếu phần thực của số phức âm (ví dụ chính là -3
> trong ví dụ này) thì khi t→infinity thì e^-3t cũng → 0
>
>
>
> Nên với case eigenvalue là **số phức với phần thực âm
> (Re λ < 0)**, cũng sẽ đạt trạng thái ổn định.

<br>

<a id="node-u8hhsmk"></a>

###### System stability — steady state vs blow up
<sub>Tính ổn định — trạng thái dừng và trạng thái bùng nổ</sub>

<p align="center"><kbd><img src="assets/9qwdh56o8yh.png" width="80%"></kbd></p>

> [!NOTE]
> Còn trạng thái **STEADY**: tức là u(t) → [**một giá trị ổn định]**
> như ví dụ vừa rồi đó là **CÓ ÍT NHẤT MỘT EIGENVALUE =
> 0**, và **CÁC EIGENVALUE KHÁC** CÓ **GIÁ TRỊ THỰC ÂM**
> (số thực hoặc phần thực của số phức)
>
>
>
> Và trạng thái **BLOW UP** sẽ xảy ra nếu **MỌI EIGENVALUES
> CÓ GIÁ TRỊ DƯƠNG**

**🔗 See also:** [Markov matrices — steady state conditions in ODEs vs matrix powers](./lecture_24_markow_matrices_fourier_series.md#node-6ie64kz)

<br>

<a id="node-qo5kxxe"></a>

###### System stability — 2x2 stability test via trace and det
<sub>Tính ổn định — kiểm tra hệ 2x2 qua vết và định thức</sub>

<p align="center"><kbd><img src="assets/zg9w6vx168r.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs xét ví dụ một 2x2 matrix. Và bàn về việc làm sao ta
> có thể **chỉ dựa vào trace và det** đoán biết **matrix sẽ khiến
> đạt trạng thái Stability**
>
>
>
> Thế thì như đã nói, để có trạng thái này, **cả hai eigenvalue**
> đều có **phần thực có giá trị âm** (số thực âm hoặc số phức
> có phần thực âm) 
>
>
>
> Và điều này được biểu hiện bằng việc **TRACE ÂM** (tổng các 
> eigenvalue) và **DET DƯƠNG** (**chứng tỏ chúng đều âm**, chứ 
> nếu không vẫn có thể có một eigenvalue dương gây ra trạng 
> thái **Blow up**)

<br>

<a id="node-k6w3l4c"></a>

###### Decoupling systems — solving workflow overview
<sub>Tách hệ vi phân — tổng quan các bước giải</sub>

<p align="center"><kbd><img src="assets/0byw9p8qtog.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Cái chính của bài giảng này là ta học cách solve system
> of equation này. Đó là ta **tìm eigenvalue, rồi eigenvector**, 
> cuối cùng là d**ùng initial condition để tìm các coefficient c**

<br>

<a id="node-5bnzx9f"></a>

###### Decoupling systems — initial condition matrix form u(0) = Sc
<sub>Tách hệ vi phân — dạng ma trận điều kiện đầu u(0) = Sc</sub>

<p align="center"><kbd><img src="assets/3n6sqzs548i.png" width="80%"></kbd></p>

> [!NOTE]
> Và có thể thể hiện cái system of equations bởi **u(0) = Sc**
> và matrix S đó (tạo bởi các eigenvector) - eigenvectors matrix

<br>

<a id="node-galcx3o"></a>

###### Decoupling systems — change of variables u = Sv
<sub>Tách hệ vi phân — đổi biến u = Sv</sub>

<p align="center"><kbd><img src="assets/wqklbi74m5.png" width="80%"></kbd></p>

> [!NOTE]
> Gs quay lại differential equation system gốc: **du/dt = Au**
>
>
>
> Và đặt u = Sv với **S là eigenvector matrix**, có nghĩa là,
> thể hiện **u là linear combination các eigenvector độc lập**,
> với **coefficients là component của vector v**.
>
>
>
> Tại sao lại có thể **thể hiện u là linear combination của các
> A's eigenvectors (tức là các columns của S)**?
>
>
>
> Trả lời: Đơn giản là vì ta đã có hoặc xét trạng thái rằng A có
> **n independent eigenvectors**, từ đó chúng **span toàn bộ
> Rn**, hay nói cách khác chính chính là một basis của Rn.
> Do đó bất kì Rn vector u đều có thể represent bởi linear
> combination của eigenvectors với coefficient vector v:
>
>
>
> u = Sv
>
>
>
> Khi đó nhờ MIT18096 đã học **f = Ax thì df = Adx**
>
>
>
> (Review nhanh: df = A(x+dx) - Ax = Ax + Adx - Ax = Adx)
>
>
>
> Do đó u = Sv ⇒ du = Sdv, từ đó **du/dt = Sdv/dt**
>
>
>
> Vậy du/dt = Au sẽ tương đương **S dv/dt = Au**
>
>
>
> Thay tiếp u = Sv ta có: 
>
>
>
> **Sdv/dt = ASv**

<br>

<a id="node-nt7lhdb"></a>

###### Decoupling systems — obtaining uncoupled system dv/dt = Λv
<sub>Tách hệ vi phân — thu được hệ tách biệt dv/dt = Λv</sub>

<p align="center"><kbd><img src="assets/elw7probnx8.png" width="80%"></kbd></p>

> [!NOTE]
> Nhân hai vế cho **S⁻¹**:
>
>
>
> **S⁻¹.S dv/dt** = **S⁻¹ A Sv** ⇔ **dv/dt =** **Λv**
>
>
>
> Và khi đó có thể thấy, kết quả bên phải là một vector
> mà mỗi phần tử, ví dụ thứ i, là bằng **λ_i * v_i**

<br>

<a id="node-3cjhhg2"></a>

###### Decoupling systems — uncoupled scalar equations
<sub>Tách hệ vi phân — các phương trình vô hướng độc lập</sub>

<p align="center"><kbd><img src="assets/dc0hp35w16.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có **dv1/dt = λ_1 × v_1**, **dv2/dt = λ_2 × v_2**
> ...

<br>

<a id="node-hm59yue"></a>

###### Decoupling systems — exponential solution representation
<sub>Tách hệ vi phân — biểu diễn nghiệm dạng hàm mũ</sub>

<p align="center"><kbd><img src="assets/zui9w2snnve.png" width="80%"></kbd></p>

> [!NOTE]
> Ở đây đại khái là kiến thức của phương trình vi phân: (cứ
> biết vậy, bổ sung sau)
>
>
>
> Nghiệm tổng quát của **du/dt = Au** là **u(t) = (e^At)*u(0)**
>
>
>
> Tương tự: 
>
>
>
> Nghiệm tổng quát của **dv/dt = Λv** là **v(t) = e^(Λt)*v(0)**
>
>
>
> Ta sẽ hiểu điều này ở note kế tiếp

<br>

<a id="node-145irtj"></a>

###### Matrix exponential — taylor series definition for e^x
<sub>Ma trận mũ — định nghĩa chuỗi Taylor cho hàm e^x</sub>

<p align="center"><kbd><img src="assets/fnatzx7jpyq.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho rằng công thức nó là từ đây: **chuỗi Taylor đối với hàm f(x)  = e^x** 
> chỉ là khác ở chỗ ở đây biến số là matrix At (e^At)
>
>
>
> Công thức của dãy Taylor: Đại khái có thể phát biểu thế này: **hàm số f(x)**
> có thể được **biểu diễn** là một **tổng** của một chuỗi **các hạng tử** mà hạng
> tử thứ n có công thức khái quát là: 
>
>
>
> [**giá trị của hàm số đạo hàm cấp n đối với x, tại a] * (x-a)^n / n!**
>
>
>
> f(x) = f(a)(x-a)^0/0! + f'(a)(x-a)^1/1! + f''(a)(x-a)^2/2! +...+ f^(n)(a)(x-a)^n/n!
>
>
>
> Với a = 0, thì ta gọi là chuỗi **Mclaurin**
>
>
>
> f(x) = f(0)(x-0)^0/0! + f'(0)(x-0)^1/1! + f''(0)(x-0)^2/2! +...+ f^(n)(0)(x-0)^n/n!
>
>
>
> = **f(0) + f'(0)*x + f''(0)*x²/2! +...+ f^(n)(0)*xⁿ/n!**
>
>
>
> ====
>
>
>
> Thế thì ta sẽ **áp dụng công thức chuỗi Mclaurin cho hàm f(x) = e^x**
>
>
>
> Với **f(x) = e^x thì 1st order derivative f'(x) (tức là df/dx) = e^x** 
>
>
>
> second order derivative - tức là derivative của f'(x) đối với x, vì f'(x) cũng 
> lại bằng e^x, nên **f''(x) cũng lại là bằng e^x.**
>
>
>
> Tương tự như vậy đạo **hàm cấp n của f(x) w.r.t x cũng là e^x**
>
>
>
> Từ đó, ta có **giá trị của chúng tại 0 đều là e^0 = 1**
>
>
>
> ⇒ f(0) =  f''(0) = ... f**(n)(0) = e^0 = 1
>
>
>
> Để rồi cuối cùng ta có: 
>
>
>
> f(x) = 1 + x/1! + x²/2! + ... = x^0/0! + x^1/1! + x²/2! + ....
>
>
>
> **= Sum n=0:infinity [xⁿ/n!]**
>
> Đầu tiên ta cần ôn lại về **chuỗi Taylor** (gs có nhắc đến,
> nhưng ở những phần sau, nhưng ở đây mình đưa
> screenshot lên đây cho dễ)

<br>

<a id="node-djr7l5a"></a>

###### Matrix exponential — power series definition of e^(At)
<sub>Ma trận mũ — định nghĩa chuỗi lũy thừa của e^(At)</sub>

<p align="center"><kbd><img src="assets/noz0goq3kvl.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì apply công thức của T**aylor series
> expansion** đối với matrix.

<br>

<a id="node-e2gqwl0"></a>

###### Matrix exponential — analogy with geometric matrix series
<sub>Ma trận mũ — tương đồng với chuỗi cấp số nhân ma trận</sub>

<p align="center"><kbd><img src="assets/0wp0mdqrimrl.png" width="80%"></kbd></p>

> [!NOTE]
> gs có nhắc đến việc triển khai một hàm khác là (I - At)⁻¹
> tương tự hàm 1/(1-x)

<br>

<a id="node-lwzum6q"></a>

###### Matrix exponential — derivative of e^(At)u(0) equals Au(t)
<sub>Ma trận mũ — đạo hàm của e^(At)u(0) bằng Au(t)</sub>

<p align="center"><kbd><img src="assets/s4lhdj6ctgg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4y7yfqauuwm.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wumlzwzme5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zfl9yx2r5r.png" width="80%"></kbd></p>

> [!NOTE]
> Lập luận như sau: Ta đang muốn chứng minh phương trình
> **du(t)/dt = Au(t)** có nghiệm tổng quát là **u(t) = e^(At)u(0).**
>
>
>
> Với ý nghĩa là, ta cho rằng những function mà có tính chất
> **đạo hàm của nó đối với biến số t (du/dt) có tính cách tỉ lệ với
> chính nó**, liên hệ thông qua matrix A (đây là ý nghĩa của
> phương trình du(t)/dt = Au(t)) SẼ CÓ DẠNG TỔNG QUÁT
> LÀ u(t) = e^(At) u(0)
>
>
>
> Thế thì để chứng minh u(t) = e^(At)u(0) là nghiệm thì
> **đương nhiên phải chứng minh derivative của nó du/dt phải
> bằng Au(t).
>
>
>
> Thành ra ta sẽ bắt đầu từ u(t) = e^(At)u(0), lấy đạo hàm của
> nó đối với t VÀ CHỨNG MINH HAY TRIỂN KHAI ĐỂ SAO
> CHO THẤY NÓ BẰNG Au là xong.**
>
>
>
> Thế thì bước đầu tiên để tính derivative của e^(At)u(0) đối
> với t  đó là **đưa u(0) ra**, vì nó chỉ là hằng số thể hiện giá trị
> ban đầu (initial value) của hàm u(t).
>
> Tiếp theo, để tính derivative của e^(At) đối với t, ta cần viện 
> sự giúp đỡ của Taylor expansion đối với matrix, mà trong note
> sau mình sẽ nói rõ hơn về công thức Taylor với f(x) khi x là
> scalar, và khi x là matrix thì cũng tương tự.
>
>
>
> Thế thì nhờ đó, hàm f(t) = e^(At) được tách thành tổng của 
> một chuỗi các hàm số. Giúp ta tính được d (e^At)/dt rất dễ dàng
> sử dụng chain rule
>
> Kết qủa của d(e^At)/dt là A Sum n=0:infi (At)^(n-1) / (n-1)!
>
>
>
> Thế thì, **Sum n=0:infi (At)^(n-1) / (n-1)!** CŨNG **CHÍNH LÀ e^(At)**
> vì Sum n=0:infi (At)^(n-1) / (n-1)! thì cũng coi như y chang 
> **Sum n=0:infi (At)^n / n!**
>
> Và từ đó, ta điền vào việc triển khai du(t)/dt đang là để có :
>
>
>
> = u(0) . de^(At) / dt = u(0) A e^(At)
>
>
>
> Sắp xếp lại:
>
>
>
> = A **e^(At)u(0)
>
>
>
> Thế thì, ta đang cho rằng u(t) = e^At u(0) là solution của
> equation nên đương nhiên ta được dùng equation này.**
>
>
>
> Vậy tiếp nối ở trên ta có = Au(t). Và như vậy **từ việc u(t) =
> e^(At)u(0) ta triển khai derivative của nó với t du(t)/dt** thì đã
> CHO THẤY NÓ CHÍNH LÀ BẰNG Au. Vậy **chứng tỏ u(t) =
> e^(At) u(0) CHÍNH LÀ SOLUTION CỦA du/dt = Au**
>
> Từ đó, ta hiểu được tại sao với phương trình vi phân du(t)/dt
> = Au(t) thì u(t) = e^At u(0) là nghiệm tổng quát
>
>
>
> Cho nên tương tự với phương trình dv(t)/dt = Λv thì
> v(t) = e^Λt v(0) CŨNG LÀ NGHIỆM TỔNG QUÁT

**🔗 See also:** [Matrix exponential — equivalence of solution formulations](#node-qz8n3kq)

<br>

<a id="node-ckdooia"></a>

###### Matrix exponential — connecting e^(At) to S e^(Λt) S⁻¹
<sub>Ma trận mũ — liên hệ e^(At) với S e^(Λt) S⁻¹</sub>

<p align="center"><kbd><img src="assets/rxpozxm0xmr.png" width="80%"></kbd></p>

> [!NOTE]
> a hiểu được tại sao với phương trình vi phân du(t)/dt =
> Au(t) thì **u(t) = e^At u(0) là nghiệm tổng quát**
>
>
>
> Vậy thì tiếp theo gs muốn chứng minh: 
>
>
>
> u(t) = **e^(At)**.u(0) cũng bằng **S*(e^Λt)*S⁻¹** u(0)

<br>

<a id="node-6knut4h"></a>

###### Matrix exponential — central identity e^(At) = S e^(Λt) S⁻¹
<sub>Ma trận mũ — đồng nhất thức cốt lõi e^(At) = S e^(Λt) S⁻¹</sub>

<p align="center"><kbd><img src="assets/ujtiq4m2fvn.png" width="80%"></kbd></p>

> [!NOTE]
> và cái chính cần chứng minh là **e^(At)** = **S × e^(Λt)*S⁻¹**

<br>

<a id="node-8g3tm95"></a>

###### Matrix exponential — proof (1/3): series expansion of e^(At)
<sub>Ma trận mũ — chứng minh (1/3): khai triển chuỗi e^(At)</sub>

<p align="center"><kbd><img src="assets/eq3niocyeec.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tương tự hồi nãy, ta sẽ dùng **triển khai hàm e^(At)** theo
> công thức **matrix exponential** (dựa vào **Taylor series** nhưng
> đối với matrix)

<br>

<a id="node-iq9opcv"></a>

###### Matrix exponential — convergence of matrix power series
<sub>Ma trận mũ — sự hội tụ của chuỗi lũy thừa ma trận</sub>

<p align="center"><kbd><img src="assets/lr1s9vywy8q.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs cho rằng, **khi eigenvalue của A nhỏ hơn 1** thì (At)^1, (At)^2, (At)^3 ....(Atⁿ sẽ nhỏ dần nhỏ dần và tổng trên sẽ converge về I + At

<br>

<a id="node-ppybkv6"></a>

###### Matrix exponential — proof (2/3): inserting A = SΛS⁻¹
<sub>Ma trận mũ — chứng minh (2/3): đưa A = SΛS⁻¹ vào chuỗi</sub>

<p align="center"><kbd><img src="assets/95azaure24p.png" width="80%"></kbd></p>

> [!NOTE]
> rồi, gs quay lại với chuỗi e^(At) , nhớ là ta đang có giải
> thích tại sao **e^(At) lại chính là Se^(Λt)S⁻¹**

<br>

<a id="node-nvlbs8p"></a>

###### Matrix exponential — proof (3/3): factoring out S and S⁻¹
<sub>Ma trận mũ — chứng minh (3/3): đặt thừa số chung S và S⁻¹</sub>

<p align="center"><kbd><img src="assets/wi0ycm7vsuh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, I gs viết thành S × S⁻¹ luôn. Để rồi cái chuỗi này
> được  gs phân tách thành S (....) Sin thì cái dấu 3
> chấm chính là  e**Λt bởi vì lấy S bỏ ở đầu, S⁻¹ bỏ ở
> cuối thì ở giữa mỗi term sẽ là:
>
>
>
> I + Λ t  + Λ t² / 2 + Λ t³ / 3! + ... (trong hình vẽ thiếu
> cái fraction 1/2!, 1/3!
>
>
>
> Và đây chính là e^(Λt)
>
>
>
> ====
>
>
>
> Giải thích lại kĩ hơn:
>
>
>
> Tới đây ta đã hiểu tại sao e^(At) = I + At + (At)^2/2! + (At)^3/3! + ...
>
>
>
> thế thì I = SS⁻¹ (cái này ko có gì phải bàn, cũng có thể ghi là SIS⁻¹ = 
> SΛ^0S⁻¹, vì Λ^0 cũng là I)
>
>
>
> At = SΛS⁻¹t vì A = SΛS⁻¹, là phép diagonalization matrix A đã học
>
>
>
> (At)2 thì = (At)(At) = (SΛS⁻¹)(SΛS⁻¹) = SΛS⁻¹SΛS⁻¹ = SΛIΛS⁻¹  
> = SΛΛS⁻¹ = SΛ^2S⁻¹
>
>
>
> tương tự (At)^n = SΛ^nS⁻¹
>
>
>
> Vậy e^At = SΛ^0S⁻¹ + SΛS⁻¹ + SΛ^2S⁻¹/2! + ...SΛ^nS⁻¹/n!
>
>
>
> Lấy S ra để bên trái (đặt thừa số chung):
>
>
>
> e^At = S(Λ^0S⁻¹ + ΛS⁻¹ + Λ^2S⁻¹/2! + ...Λ^nS⁻¹/n!)
>
>
>
> Lấy S⁻¹ ra để bên phải (cũng đặt thừa số chung nhưng vì phép nhân
> matrix không có tính commutative nên phải giữ thứ tự):
>
>
>
> e^At = S(Λ^0 + Λ + Λ^2/2! + ...Λ^n/n!)S⁻¹
>
>
>
> và cái Λ^0 + Λ + Λ^2/2! + ...Λ^n/n! = I + Λ + Λ^2/2! + ...Λ^n/n! lại chính khai
> triển Taylor của e^Λt
>
>
>
> Vậy **e^At = Se^ΛtS⁻¹**

**🔗 See also:** [Matrix exponential — equivalence of solution formulations](#node-qz8n3kq)

<br>

<a id="node-r5pyiur"></a>

###### Matrix exponential — conclusion of the identity
<sub>Ma trận mũ — kết luận đồng nhất thức</sub>

<p align="center"><kbd><img src="assets/e1x98syufbc.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy ta đã hiểu tại sao **e^(At)** lại chính là **S × e^(Λt). S⁻¹**

<br>

<a id="node-ykey4bf"></a>

###### Matrix exponential — requirement of n independent eigenvectors
<sub>Ma trận mũ — điều kiện đủ n vector riêng độc lập</sub>

<p align="center"><kbd><img src="assets/6ekpqy8o5rv.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái gs nhắc nhở rằng điều này **chỉ đúng nếu A có thể
> diagonalizable** tức là **N INDEPENDENT EIGENVECTORS**
> thì mới có A = SΛS⁻¹

<br>

<a id="node-q8ql20s"></a>

###### Matrix exponential — diagonal entries of e^(Λt)
<sub>Ma trận mũ — các phần tử đường chéo của e^(Λt)</sub>

<p align="center"><kbd><img src="assets/6ge9opp79km.png" width="80%"></kbd></p>

> [!NOTE]
> và với e^(Λt) thì nó cũng là một **diagonal matrix**
> mà đường chéo là **[e^λ1t, e^λ2t....]**

<br>

<a id="node-qz8n3kq"></a>

###### Matrix exponential — equivalence of solution formulations
<sub>Ma trận mũ — tính tương đương giữa các cách viết nghiệm</sub>

<p align="center"><kbd><img src="assets/v8j486n1dhs.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì tóm gọn lại nãy giờ ta đã chứng minh general
> solution của du/dt = Au, là u = e^(At)*u(0)
>
>
>
> sau đó ta cũng chứng minh rằng e^(At) = S × e^(Λt)*S⁻¹
>
>
>
> từ đó u = S × e^(Λt)*S⁻¹ u(0) = S × e^(Λt)*S⁻¹*S × c = **S × e^(Λt)*c**
>
>
>
> Thế thì, mục đích là lặp lại những kết luận hồi nãy với ví dụ cụ
> thể matrix A 2x2
>
>
>
> u(t) = c1*(e^λ1 × t)*x1 + c2*(e^λ2t)*x2, 
>
>
>
> thì đây cũng chính là **S × e^(Λt)*c**, với S là eigenvector matrix,
> Λ là eigenvalues diagonal matrix và c là (c1 c2)

**🔗 See also:** [Matrix exponential — derivative of e^(At)u(0) equals Au(t)](#node-lwzum6q) · [Matrix exponential — proof (3/3): factoring out S and S⁻¹](#node-nvlbs8p) · [2x2 system example — steady state as t approaches infinity](#node-7bzf5vx)

<br>

<a id="node-4z6si2m"></a>

###### Stability criteria — decay condition via e^(Λt) - 0
<sub>Tiêu chuẩn ổn định — điều kiện triệt tiêu qua e^(Λt) - 0</sub>

<p align="center"><kbd><img src="assets/7g3pd9o1p.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/y9y3h6le1z.png" width="80%"></kbd></p>

> [!NOTE]
> Và sau đó với dạng khái quát này, ta trả lời lại câu hỏi **khi
> nào thì u(t) ngày càng nhỏ đi khi t tăng lên**.
>
>
>
> Thì qua việc phân tách vừa rồi:
>
>
>
> **u(t) = e^(At) = S × e^(Λt)*S⁻¹**,
>
>
>
> thì ta thấy S và S⁻¹ thì không đổi, vì n**ó không dính đến
> t**. Chỉ có e^(Λt) = diagonal matrix các eigenvalue là dính
> đến t.
>
>
>
> Như vậy nếu **muốn giá trị u(t) ngày càng nhỏ** khi các giá
> trị t tăng lên thì **e(Λt) phải → 0** và đồng nghĩa các **e^λ1t,
> e^λ2t.... tiến tới 0**. Và muốn vậy các **λ phải âm**
> (hoặc có phần thực âm nếu λ là số phức) vì khi đó
> e^λt sẽ → 0 theo tính chất hàm exponential

<br>

<a id="node-nu0o4uw"></a>

###### Stability criteria — negative real part condition Re(λ) 0
<sub>Tiêu chuẩn ổn định — điều kiện phần thực âm Re(λ) 0</sub>

<p align="center"><kbd><img src="assets/7kyauokxu0c.png" width="80%"></kbd></p>

> [!NOTE]
> Hay cụ thể hơn là p**hần thực của λ**
> phải âm: Re λ < 0

<br>

<a id="node-gjv6zcn"></a>

###### Stability criteria — left half of the complex plane
<sub>Tiêu chuẩn ổn định — nửa trái của mặt phẳng phức</sub>

<p align="center"><kbd><img src="assets/ssm5ymwc9xm.png" width="80%"></kbd></p>

> [!NOTE]
> và gs vẽ minh hoạ cho trường hợp này, trên hai trục thực
> và phức. Thì λ phải **nằm bên phần mà giá trị thực 
> có giá trị âm**

<br>

<a id="node-6ak3ai7"></a>

###### Stability criteria — discrete unit circle vs continuous half-plane
<sub>Tiêu chuẩn ổn định — đường tròn đơn vị rời rạc và nửa mặt phẳng</sub>

<p align="center"><kbd><img src="assets/cp4d9saj1sc.png" width="80%"></kbd></p>

> [!NOTE]
> còn với bài toán hồi nãy trước yêu cầu eigenvalue phải có trị
> tuyệt đối nhỏ hơn 1 thì mô phỏng bằng hình tròn này

<br>

<a id="node-z0rzkh9"></a>

###### Higher-order ODEs — reducing second-order equation to first-order system
<sub>PT vi phân cấp cao — hạ bậc phương trình cấp hai về hệ cấp một</sub>

<p align="center"><kbd><img src="assets/8d4zl9git3d.png" width="80%"></kbd></p>

> [!NOTE]
> ví dụ cuối gs cho **MỘT phương trình vi phân bậc 2**
> (second order differential equation)
>
>
>
> Yêu cầu của ta tương tự như bài toán Fibonacci là cần
> **đưa nó về HỆ phương trình vi phân bậc 1** (system of first
> order differential equations)

<br>

<a id="node-rba9hoh"></a>

###### Higher-order ODEs — defining vector u and first companion row
<sub>PT vi phân cấp cao — định nghĩa vector u và hàng đầu của ma trận</sub>

<p align="center"><kbd><img src="assets/gdihpz8axye.png" width="80%"></kbd></p>

> [!NOTE]
> vậy thì ở đây ta cũng đặt **u = [y' y]ᵀ** và **u' = [y'' y']**
> cần được liên hệ với u bởi một matrix A
>
>
>
> Thì từ equation ta có **y'' = -by' - ky** 
>
>
>
> Dễ thấy nó là product của [-b -k]ᵀ và [y' y]ᵀ
>
>
>
> từ đó dễ hiểu row 1 của A sẽ là [-b -k]

<br>

<a id="node-5bavnju"></a>

###### Higher-order ODEs — completing companion matrix for y'' + by' + ky = 0
<sub>PT vi phân cấp cao — hoàn thiện ma trận kèm cho y'' + by' + ky = 0</sub>

<p align="center"><kbd><img src="assets/e582zwedzks.png" width="80%"></kbd></p>

> [!NOTE]
> còn row 2 của matrix, ta có thể chỉ cần dùng [1 0] để liên hệ
> y' với [y' y]: y' = [1 0].[y' y]ᵀ
>
>
>
> Từ đó ta chuyện một phương trình vi phân bậc 2: y'' + by' +
> ky = 0
>
>
>
> Thành hệ hai phương trình vi phân bậc 1:
>
>
>
> u'1 = u2
> u'2 = -bu2 - ku1
>
>
>
> Hay ở dạng matrix u = [u1 u2], u' = Au A = [-b -k; 1 0]

<br>

<a id="node-5t5hktu"></a>

###### Higher-order ODEs — generalizing to fifth-order companion matrix
<sub>PT vi phân cấp cao — tổng quát hóa cho ma trận kèm cấp năm</sub>

<p align="center"><kbd><img src="assets/vx3ilofj47l.png" width="80%"></kbd></p>

> [!NOTE]
> và **khái quát lên** giả sử ta có một **5th order differential
> equation** thì ta có thể  chuyển nó thành HỆ 5 phương
> trình bậc 1 từ đó xây dựng matrix A 5x5 như sau: **row 1
> sẽ là các coefficient của các equation**, ví dụ như trong ví
> dụ vừa rồi, nó là -b, -k, là các giá trị đến từ phương trình
> ban đầu.
>
>
>
> Còn các r**ow khác là các "one-hot" vector.**

<br>

<a id="node-z3evkkw"></a>

###### Higher-order ODEs — lecture summary: powers vs exponential
<sub>PT vi phân cấp cao — tóm tắt bài giảng: lũy thừa và hàm mũ</sub>

<p align="center"><kbd><img src="assets/bs9g5aweb6a.png" width="80%"></kbd></p>

> [!NOTE]
> Và bằng cách này, ta có thể chuyển một phương trình vi
> phân bậc 5 (5tf order equation) thành system of 5 1st
> order equation
>
>
>
> và gs kết lại đây là bài giảng liên quan đến PHƯƠNG
> TRÌNH VI PHÂN, tương tự như phần trước ta giải bài
> toán liên quan đến LŨY THỪA CỦA MATRIX, thì bài này
> ta giải bài toán liên quan EXPONENTIAL CỦA MATRIX

<br>

