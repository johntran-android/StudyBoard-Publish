# Lec 3 Part 1 Kronecker Products And Jacobians

📊 **Progress:** `24` Notes | `26` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**25 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Derivative of the L2 vector norm** · Đạo hàm của chuẩn vector L2 |
| 1 | [L2 norm derivative — problem formulation](#node-3wn0rju)<br><sub>Đạo hàm chuẩn L2 — đặt bài toán</sub> |
| 2 | [L2 norm derivative — method 1: index-based approach](#node-f32ve9x)<br><sub>Đạo hàm chuẩn L2 — cách 1: tiếp cận theo chỉ số</sub> |
| 3 | [L2 norm derivative — method 2: coordinate-free differential](#node-ht9znhy)<br><sub>Đạo hàm chuẩn L2 — cách 2: vi phân không toạ độ</sub> |
| | **Matrix functions and Jacobians via vectorization** · Hàm ma trận và ma trận Jacobian qua vector hoá |
| 4 | [Matrix Jacobians via vec() — motivation: matrix-vector function Matrix(x)x](#node-9pbsyga)<br><sub>Jacobian ma trận qua vec() — động lực: hàm ma trận-vector Matrix(x)x</sub> |
| 5 | [Matrix Jacobians via vec() — examples of matrix-to-matrix functions](#node-to0b5u3)<br><sub>Jacobian ma trận qua vec() — các ví dụ về hàm ma trận-ma trận</sub> |
| 6 | [Matrix Jacobians via vec() — definition of vec() operator](#node-84zsi9n)<br><sub>Jacobian ma trận qua vec() — định nghĩa toán tử vec()</sub> |
| 7 | [Matrix Jacobians via vec() — symbolic Jacobian in Julia](#node-9p2tt1n)<br><sub>Jacobian ma trận qua vec() — ma trận Jacobian tượng trưng trong Julia</sub> |
| 8 | [Matrix Jacobians via vec() — numerical verification with perturbations](#node-7iif6bt)<br><sub>Jacobian ma trận qua vec() — kiểm chứng số trị với nhiễu</sub> |
| | **Kronecker product and linear transformations** · Tích Kronecker và phép biến đổi tuyến tính |
| 9 | [Kronecker product — matrix multiplication as a linear transformation](#node-p6ydt66)<br><sub>Tích Kronecker — phép nhân ma trận như biến đổi tuyến tính</sub> |
| 10 | [Kronecker product — definition](#node-atjioyb)<br><sub>Tích Kronecker — định nghĩa</sub> |
| 11 | [Kronecker product — matrix block example](#node-60rtte8)<br><sub>Tích Kronecker — ví dụ khối ma trận</sub> |
| | **Jacobian of the matrix square X²** · Jacobian của hàm ma trận bình phương X² |
| 12 | [Jacobian of X² — step 1: differential and vectorization](#node-6eqfxh9)<br><sub>Jacobian của X² — bước 1: vi phân và vector hoá</sub> |
| 13 | [Jacobian of X² — kronecker vectorization identity](#node-vbfx079)<br><sub>Jacobian của X² — đồng nhất thức vector hoá Kronecker</sub> |
| 14 | [Jacobian of X² — useful properties of Kronecker product](#node-e43mehu)<br><sub>Jacobian của X² — các tính chất hữu ích của tích Kronecker</sub> |
| 15 | [Jacobian of X² — linear operator representation](#node-alm4ry4)<br><sub>Jacobian của X² — biểu diễn toán tử tuyến tính</sub> |
| 16 | [Jacobian of X² — kronecker differential notation](#node-dskn6wq)<br><sub>Jacobian của X² — ký hiệu vi phân dạng Kronecker</sub> |
| | **Jacobian of the matrix cube X³** · Jacobian của hàm ma trận bậc ba X³ |
| 17 | [Jacobian of X³ — problem formulation](#node-b3lzaff)<br><sub>Jacobian của X³ — đặt bài toán</sub> |
| 18 | [Jacobian of X³ — symbolic computation in Julia](#node-ma7eisk)<br><sub>Jacobian của X³ — tính toán tượng trưng trong Julia</sub> |
| 19 | [Jacobian of X³ — product rule and linearity in dX](#node-85mmtur)<br><sub>Jacobian của X³ — quy tắc tích và tính tuyến tính theo dX</sub> |
| 20 | [Jacobian of X³ — numerical verification in Julia](#node-677vz2d)<br><sub>Jacobian của X³ — kiểm chứng số trị trong Julia</sub> |
| 21 | [Jacobian of X³ — kronecker linear operator form](#node-x46leb4)<br><sub>Jacobian của X³ — dạng toán tử tuyến tính Kronecker</sub> |
| | **Differential of LU factorization** · Vi phân của phép phân rã LU |
| 22 | [LU differential — motivation and degrees of freedom](#node-1zz1rcs)<br><sub>Vi phân phân rã LU — động lực và bậc tự do</sub> |
| 23 | [LU differential — derivation via Kronecker product](#node-vrbj7ky)<br><sub>Vi phân phân rã LU — khai triển qua tích Kronecker</sub> |
| | **Matrix backpropagation for dL/dW** · Đạo hàm lan truyền ngược dL/dW |
| 24 | [Backpropagation dL/dW — derivation for linear layer Z = WX](#node-3pgpxjs)<br><sub>Lan truyền ngược dL/dW — khai triển cho tầng tuyến tính Z = WX</sub> |
| | **Symmetric eigenvalue problem** · Bài toán trị riêng đối xứng |
| 25 | [Symmetric eigenvalues — preview of symmetric eigenvalue problem](#node-1ajum9x)<br><sub>Trị riêng đối xứng — giới thiệu bài toán trị riêng đối xứng</sub> |

---

<a id="node-x5hoi90"></a>

<br>

<a id="node-3wn0rju"></a>

## L2 norm derivative — problem formulation
<sub>Đạo hàm chuẩn L2 — đặt bài toán</sub>

<p align="center"><kbd><img src="assets/z2iqibgl2ui.png" width="80%"></kbd></p>

> [!NOTE]
> gs Alan mở đầu bằng bài toán tính **derivative của hàm f(x)** =
> **l2 norm của vector x w,r,t x**

<br>

<a id="node-f32ve9x"></a>

### L2 norm derivative — method 1: index-based approach
<sub>Đạo hàm chuẩn L2 — cách 1: tiếp cận theo chỉ số</sub>

<p align="center"><kbd><img src="assets/be843kq4e3w.png" width="80%"></kbd></p>

> [!NOTE]
> thì gs cho rằng ta, nếu **theo cách làm thông thường**, từ 18.02 có thể sẽ
> **tiếp cận theo lối "indices"** như thế này: đó là ta **tính derivative của f w.r.t
> các phần tử của x,** 
>
>
>
> Và dùng chain rule cũng như công thức đạo hàm hàm sơ cấp ta sẽ có
> thể tính ra kết quả là **x1/||x||**
>
>
>
> để rồi derivative của f w.r.t các x_i khác cũng vậy = **x_i / ||x||**
>
>
>
> từ đó **derivative của f w.r.t vector x** sẽ là vector **[df/dx1 df/dx2...df/dxn].T**
>
>
>
> = [x1/||x||, x2/||x||, ...xn/||x||]
>
>
>
> = (1/||x||) . x = **x/||x||**
>
>
>
> ====
>
>
>
> Gs cho rằng cách làm này **không sai** nhưng ta nên làm theo lối của 18.096
> không cần dùng indices nữa

<br>

<a id="node-ht9znhy"></a>

#### L2 norm derivative — method 2: coordinate-free differential
<sub>Đạo hàm chuẩn L2 — cách 2: vi phân không toạ độ</sub>

<p align="center"><kbd><img src="assets/r9d1wp8dyr.png" width="80%"></kbd></p>

> [!NOTE]
> cách tiếp cận của gs Alan đó là, bắt đầu với việc **đặt r = ||x||**. 
>
>
>
> Và từ đó **r² = xᵀx**.
>
>
>
> Sau đó **lấy derivative hai vế** để có **2rdr = 2xᵀ.dx (*)**
>
>
>
> Từ đó **dr = (xᵀ/r)dx**
>
>
>
> Và **grad vector** sẽ là **(xᵀ/r)ᵀ = x/r**
>
>
>
> Chỗ này lập luận lại như sau:
>
>
>
> Đầu tiên là d(xᵀx). Ta có thể dùng d(fg) = fdg + gdf => d(xᵀx)
> = xᵀdx + d(xᵀ)x. 
>
>
>
> Hoặc có thể tính nhanh d(xᵀ) theo cách làm ở 18096 này: 
>
>
>
> d(xᵀ) = (x+dx)ᵀ - xᵀ = xᵀ + dxᵀ - xᵀ = dxᵀ
>
>
>
> nên xᵀdx + d(xᵀ)x = xᵀdx + dxᵀx. 
>
>
>
> Tới đây vì xᵀdx là scalar nên xᵀdx = (xᵀdx)ᵀ = dxᵀx 
>
>
>
> => xᵀdx + dxᵀx = 2xᵀdx. 
>
>
>
> Vậy 2rdr = 2xᵀdx => dr = xᵀ/rdx => ∇f = (xᵀ/r)ᵀ = x/r
>
>
>
>
> Đây có thể thấy chính là cách làm của implicit differentiation
> thay vì để nguyên r = ||x|| lấy đạo hàm thì khó, nhưng chuyển
> thành r² = xᵀx thì dễ

<br>

<a id="node-9pbsyga"></a>

##### Matrix Jacobians via vec() — motivation: matrix-vector function Matrix(x)x
<sub>Jacobian ma trận qua vec() — động lực: hàm ma trận-vector Matrix(x)x</sub>

<p align="center"><kbd><img src="assets/p1a8gmpv87k.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs Alan nói sơ qua về homework trong đó ta phải tính derivative
> của f = Matrix(x)x tức là Matrix(x) là một matrix function output một
> matrix từ input x. Gs cho rằng ta sẽ cần làm thêm một số việc khi
> tính dMatrix(x)

**🔗 See also:** [Jacobian matrix — calculation for transformations](./problem_sets_1.md#node-tmaslt6)

<br>

<a id="node-to0b5u3"></a>

###### Matrix Jacobians via vec() — examples of matrix-to-matrix functions
<sub>Jacobian ma trận qua vec() — các ví dụ về hàm ma trận-ma trận</sub>

<p align="center"><kbd><img src="assets/5oi06np15o5.png" width="80%"></kbd></p>

> [!NOTE]
> Phần tiếp theo gs nói về **matrix-matrix** function. Ông lấy ví dụ như
> **A=LU** (ta biết nó chính là quá trình **elimination**, để biến A thành dạng
> row echelon form U)
>
>
>
> Hoặc gs có nhắc đến **eigendecomposition**, là function take in matrix
> và output ra nhiều matrix (**A = SΛS⁻¹**)

<br>

<a id="node-84zsi9n"></a>

###### Matrix Jacobians via vec() — definition of vec() operator
<sub>Jacobian ma trận qua vec() — định nghĩa toán tử vec()</sub>

<p align="center"><kbd><img src="assets/8dxezw9r9a7.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói về hàm **vec()** trong Julia notebook, giúp **flatten một matrix
> thành vector bằng cách xếp các cols của nó chồng lên nhau**
>
>
>
> Để rồi ta có thể **nghĩ về function matrix-matrix** (trong case này gs
> lấy matrix 2x2) theo kiểu là function **R^4 vector - R^4 vector**

<br>

<a id="node-9p2tt1n"></a>

###### Matrix Jacobians via vec() — symbolic Jacobian in Julia
<sub>Jacobian ma trận qua vec() — ma trận Jacobian tượng trưng trong Julia</sub>

<p align="center"><kbd><img src="assets/ys6qb844v4m.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể hiểu trong đây gs define generic function **fac(Y,X)** là
> **Symbolic**.**jacobian(vec(Y), vec(X))** để rồi ở dưới gọi **J =
> jac(X², X)**
>
>
>
> Chính là **define một function** để
>
>
>
> i) Chuyển **hai input matrix** thành **vector** nhờ **vec()** sau đó
>
>
>
> ii) Nhờ **Symbolics.jacobian** của Julia **tính jacobian** của hai vector
> này.
>
>
>
> Thế thì đại khái thầy Alan nói rằng **khi ta gọi function jac()** như ở đây
> **để Julia tính Jacobian matrix** thì nó chỉ việc tính derivative của từng
> component của output vector đối với 4 component của input, và xếp
> thành một hàng.
>
>
>
> Có nghĩa là mỗi hàng của Jacobian matrix chỉ đơn giản là derivative của
> phần tử tương ứng của vector(Y) (chuyển matrix 2x2 Y thành vector
> R^4 nhờ hàm vec () như mới nói) đối với vector X (vec(X))

<br>

<a id="node-7iif6bt"></a>

###### Matrix Jacobians via vec() — numerical verification with perturbations
<sub>Jacobian ma trận qua vec() — kiểm chứng số trị với nhiễu</sub>

<p align="center"><kbd><img src="assets/q600bftdw2.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/c8f6pdmutba.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn này đại khái là gs define một matrix M 2x2 có giá trị (thay vì symbolic p q r s
> như vừa rồi), để rồi dùng các giá trị đó để **substitute vào Jacobian J** ở dạng công
> thức / symbolic vừa nãy đã tính.
>
>
>
> Rồi chi nữa, gs cho một matrix **2x2 các perturbation E và dùng vec()** để flatten.
> Mục đích là nhân J (đã có giá trị numeric) với vec(E)
>
>
>
> Thì đây tạm gọi nó là tính df (f = X²) = J dX (vec(E) chính là dX)
>
>
>
> cho thấy df là vector như vậy
>
>
>
> Và gs tính df = (M+E)² - M² (đương nhiên đây chính là f(X+dX) - f(X) để ra kết quả
> cho thấy nó giống với cách tính với J *vec(E). Chỉ vậy thôi

<br>

<a id="node-p6ydt66"></a>

###### Kronecker product — matrix multiplication as a linear transformation
<sub>Tích Kronecker — phép nhân ma trận như biến đổi tuyến tính</sub>

<p align="center"><kbd><img src="assets/fkkrba59ex.png" width="80%"></kbd></p>

> [!NOTE]
> đoạn này gs cho biết về việc ME là một **Linear Transformation** (Như bên
> 1806, đã học nhân vector x với matrix A: Ax là một linear transformation).
>
>
>
> Bởi **M(E + F)** =  **ME + MF** và **M(scalar*E**)  = **scalar*ME**

<br>

<a id="node-atjioyb"></a>

###### Kronecker product — definition
<sub>Tích Kronecker — định nghĩa</sub>

<p align="center"><kbd><img src="assets/jagesmyaw2.png" width="80%"></kbd></p>

> [!NOTE]
> đoạn này gs chỉ giải thích về **Krocneker product**. Cũng dễ hiểu

<br>

<a id="node-60rtte8"></a>

###### Kronecker product — matrix block example
<sub>Tích Kronecker — ví dụ khối ma trận</sub>

<p align="center"><kbd><img src="assets/1if8emddos7.png" width="80%"></kbd></p>

> [!NOTE]
> [a b] nhân Krocknecker với
> A thì sẽ là [aA, bA]

<br>

<a id="node-6eqfxh9"></a>

###### Jacobian of X² — step 1: differential and vectorization
<sub>Jacobian của X² — bước 1: vi phân và vector hoá</sub>

<p align="center"><kbd><img src="assets/1mlfu2odt0a.png" width="80%"></kbd></p>

> [!NOTE]
> ok chỗ này ta sẽ hiểu như vầy
>
>
>
> Đầu tiên, phải nhớ rằng ta đang **muốn tính derivative của X²** with 
> respect to X, và đây là **matrix -> matrix function**.
>
>
>
> Thế thì, đại khái là ta sẽ **chuyển về dạng vector - vector** để tìm 
> Jacobian matrix. Lí do theo tìm hiểu thì đại khái là làm vậy dễ hơn,
> đơn giản hóa được vấn đề so với giữ nguyên matrix-matrix
>
>
>
>
> Vậy thì đầu tiên cứ dùng **multiplication** **rule** **d(fg) = f.dg + df.g**
> => **d(X.X) = X.dX + dX.X**
>
>
>
> Tiếp vectorize hai vế (hai vế đương nhiên đang ở dạng matrix:
>
>
>
> **vec[d(X²)] = vec(X.dX + dX.X)**
>
>
>
> tới đây cái mục đích của mình đó là làm sao cho ra dạng:
>
>
>
> **vec(df) = J.vec(dX),** 
>
>
>
> cũng như khi function f: vector-vector, ta muốn df = Jdx vậy, vì
> ở đây dX là matrix nên vectorize nó với vec() để có vector.
>
>
>
> Vậy thì làm sao để chuyển vec[d(X²)] = vec(X.dX + dX.X) về
> dạng df = J vec(dX)
>
>
>
> Thì ta sẽ dùng cái công thức **Kronecker** product gs Alan nói ở nexᵀ slide: 
>
>
>
> **(A** ⊗ **B).vec(C) = vec[BC(Aᵀ)]** với ⊗ là **Kronecker product**.
>
>
>
> Sở dĩ làm vậy vì trong công thức trên ta thấy **vế phải có dạng (A** ⊗ **B).vec(C)**
> có dạng (matrix . vector), thì ta **có thể dùng nó để có J . vec(dX)** 
>
>
>
> (ý là (A ⊗ B) sẽ ứng với J, và vec(X) ứng với vec(dX)
>
>
>
> vec(X.dX + dX.X) = vec(X.dX) + vec(dX.X)
>
>
>
> i) vec(X.dX) = **vec(X.dX.I) = (I** ⊗ **X) vec(dX)**
>
>
>
> ii) vec(dX.X) = **vec(I.dX.X)** = **(Xᵀ** ⊗ **I) vec(dX)**
>
>
>
> => vec(XdX+dXX) = **(I** ⊗ **X) vec(dX) + (Xᵀ** ⊗ **I) vec(dX)** 
>
>
>
> => **d vec(dX²) = (I** ⊗ **X + Xᵀ** ⊗ **I) vec(dX)**
>
>
>
> Từ đó Jacobian của f(X) = X² là **(I** ⊗ **X + Xᵀ** ⊗ **I)**
>
> Jacobian của f(X) = X²
> là (I ⊗ X + Xᵀ ⊗ I)

<br>

<a id="node-vbfx079"></a>

###### Jacobian of X² — kronecker vectorization identity
<sub>Jacobian của X² — đồng nhất thức vector hoá Kronecker</sub>

<p align="center"><kbd><img src="assets/8s5tpjkl40o.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho rằng nên đơn thuần là ghi nhớ công thức
> này: **(A** ⊗ **B)vec(C) = vec(BCAᵀ)**

<br>

<a id="node-e43mehu"></a>

###### Jacobian of X² — useful properties of Kronecker product
<sub>Jacobian của X² — các tính chất hữu ích của tích Kronecker</sub>

<p align="center"><kbd><img src="assets/n6p3eoz0bq.png" width="80%"></kbd></p>

> [!NOTE]
> một số công thức hữu ích liên
> quan đến Kronecker product:
>
>
>
> (A ⊗ B)ᵀ = Aᵀ ⊗ Bᵀ
>
>
>
> (A ⊗ B)⁻¹ = A⁻¹ ⊗ B⁻¹
>
>
>
> det(A ⊗ B) = det(A)^m det(B)^n
>
>
>
> trace (A ⊗ B) = trace(A) trace(B)

<br>

<a id="node-alm4ry4"></a>

###### Jacobian of X² — linear operator representation
<sub>Jacobian của X² — biểu diễn toán tử tuyến tính</sub>

<p align="center"><kbd><img src="assets/h0eyoaimnyi.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp theo ở đây chính là gs Alan lặp lại lập luận vừa rồi.
>
>
>
> và ông cho rằng **tôi thích thể hiện ở dạng linear operator** như gs Steve
> bữa trước là **dX²** là **linear operator [I** ⊗ **X + Xᵀ** ⊗ **I]** **act on dX**

<br>

<a id="node-dskn6wq"></a>

###### Jacobian of X² — kronecker differential notation
<sub>Jacobian của X² — ký hiệu vi phân dạng Kronecker</sub>

<p align="center"><kbd><img src="assets/71jg8iu2aog.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs cho rằng **có thể bỏ notation "vec" đi** **và không
> ghi dấu []**:
>
>
>
> **d(X²) = (I** ⊗ **X + Xᵀ** ⊗ **I) dX** 
>
>
>
> mang ý nghĩa là **linear operator,** act on dX (và tự hiểu dX là
> vector) trong đó (I ⊗ X + Xᵀ ⊗ I) đóng vai trò là linear operator

<br>

<a id="node-b3lzaff"></a>

###### Jacobian of X³ — problem formulation
<sub>Jacobian của X³ — đặt bài toán</sub>

<p align="center"><kbd><img src="assets/t23qm6rbmh.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp ta sẽ thảo luận về **df của f = X³**. Trong hình là **X³** (X là [a b; c d])

<br>

<a id="node-ma7eisk"></a>

###### Jacobian of X³ — symbolic computation in Julia
<sub>Jacobian của X³ — tính toán tượng trưng trong Julia</sub>

<p align="center"><kbd><img src="assets/gtsnrnyg79r.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây là máy tính tính ra
> Jacobian của f(X³)

<br>

<a id="node-85mmtur"></a>

###### Jacobian of X³ — product rule and linearity in dX
<sub>Jacobian của X³ — quy tắc tích và tính tuyến tính theo dX</sub>

<p align="center"><kbd><img src="assets/hjnex5egoi7.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là ta cũng dùng product rule, để có 
>
>
>
> **dX³ = dXX² + XdXX + dXX².**
>
>
>
> Và gs nhắc lại rằng ta **không thể gom thành 3X²dX** được vì đây là
> **matrix**, **không có tính commutative (giao hoán)**
>
>
>
> Rồi gs nói cái dòng **E -> E*M*M**...là cách để **define trong Julia**. với **E là ý
> nói dX, M là X**.
>
>
>
> Ông hỏi là **tại sao đây vẫn là linear operation** dù rõ ràng ta thấy có **X²**
>
>
>
> Đó là bởi **dù có X²**, thì đây vẫn **chỉ là linear function của dX**.
>
>
>
> Và chính vì vậy mà **derivative luôn là linear operation**, có nghĩa là ví dụ
> tính derivative của **f = x^100**, thì dù **f' là 100x^99** thì nó **vẫn là linear
> function với dx**: **df** = 100x^99**dx vẫn chỉ như a.dx là linear function.
>
>
>
> Nói chung là gs nhắc cho ta nhớ phải hiểu khi nói derivative là linear
> operation là đang nói đến variable là dx
>
>
>
> Mà nguyên nhân là TA ĐÃ BỎ ĐI các higher order của dX RỒI.**
>
> Thử làm lại tương tự lúc nãy:
>
>
>
> dX³ = dXX² + XdXX + X²dX
>
>
>
> ⇔ vec(dX³) = vec(dXX² + XdXX + X²dX)
>
> = vec(dXX²) + vec(XdXX) + vec(X²dX)
>
>
>
> = vec(I.dX.X²) + vec(X.dX.X) + vec(X².dX.I)
>
>
>
> Tới đây ta dùng identity: (A ⊗ B) vec(C) = vec(BCAᵀ)
>
>
>
> = [(X²)ᵀ ⊗ I] vec(dx) + (Xᵀ ⊗ X) vec(dx) + (I ⊗ X²) vec(dx)
>
>
>
> = [(X²)ᵀ ⊗ I + Xᵀ ⊗ X + I ⊗ X²] vec(dx)
>
>
>
> **Vậy:
>
>
>
> vec(df) = [(X²)ᵀ** ⊗ **I + Xᵀ** ⊗ **X + I** ⊗ **X²] vec(dx)
>
>
>
> => J là [(X²)ᵀ** ⊗ **I + Xᵀ** ⊗ **X + I** ⊗ **X²]**

<br>

<a id="node-677vz2d"></a>

###### Jacobian of X³ — numerical verification in Julia
<sub>Jacobian của X³ — kiểm chứng số trị trong Julia</sub>

<p align="center"><kbd><img src="assets/zs4neicqwy.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs cho xem kết quả mà Julia tính ra

<br>

<a id="node-x46leb4"></a>

###### Jacobian of X³ — kronecker linear operator form
<sub>Jacobian của X³ — dạng toán tử tuyến tính Kronecker</sub>

<p align="center"><kbd><img src="assets/yia5vfbqcx.png" width="80%"></kbd></p>

> [!NOTE]
> và hoàn toàn tương tự hồi nãy, **dùng Kronecker product**, ta có thể **triển
> khai công thức của dX³**
>
>
>
> Again, ta có thể **thể hiện theo kiểu gs Alan** (ông không dùng [])
> hoặc thầy **Steve** (có [] để nhấn mạnh đây là linear operator act on dX)
>
>
>
> Còn cách thể hiện tiêu chuẩn là **vec(dX³) = (linear operator)[vec(dX)]
> trong đò linear operator là (X²)ᵀ** ⊗ **I + Xᵀ** ⊗ **X + I** ⊗ **X²**
>
> df của f = X³

<br>

<a id="node-1zz1rcs"></a>

###### LU differential — motivation and degrees of freedom
<sub>Vi phân phân rã LU — động lực và bậc tự do</sub>

<p align="center"><kbd><img src="assets/mihu2sowk8r.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp ta sẽ tính **df của LU factorization** f(A) = L, U
>
>
>
> Đầu tiên đại khái là gs Alan nhắc  lại rằn**g một matrix không phải luôn
> nhưng phần lớn đều có thể được factorize thành một lower triangular
> matrix** L nhân với **một upper triangular matrix U**. Cái này tương tự
> với Gaussian elimination.
>
>
>
> matrix A (giả sử shape [n,n]) cần **n²** con số, thì U chỉ cần **n(n+1)/2**
> và L chỉ cần **n(n-1)/2**
>
>
>
> Thế thì gs nói vì **input vào matrix A**, **out ra matrix L, U** nên **LU
> factorization cũng là một matrix-matrix function**.
>
>
>
> Và do đó cũng có Jacobinan
>
> df của LU factorization.

<br>

<a id="node-vrbj7ky"></a>

###### LU differential — derivation via Kronecker product
<sub>Vi phân phân rã LU — khai triển qua tích Kronecker</sub>

<p align="center"><kbd><img src="assets/mg5nnvtq2y.png" width="80%"></kbd></p>

> [!NOTE]
> dùng **Kronecker** product ta cẽ có thế này. 
>
>
>
> Again, theo gs ta có thể thể hiện ở dạng 
>
>
>
> **d(LU) = (L.dU) + (dL.U)** 
>
>
>
> = L.dU.I + I.dL.U
>
>
>
> = **(I** ⊗ **L)[dU]** + **(Uᵀ** ⊗ **I)[dL]**

<br>

<a id="node-3pgpxjs"></a>

###### Backpropagation dL/dW — derivation for linear layer Z = WX
<sub>Lan truyền ngược dL/dW — khai triển cho tầng tuyến tính Z = WX</sub>

<p align="center"><kbd><img src="assets/k4b19nk02w.png" width="80%"></kbd></p>

> [!NOTE]
> Một thằng nó hỏi câu này. Có Z = WX, có dL/dZ rồi. Và nó muốn tìm  dL/dW. Đây là vấn
> đề công thức trong backpropagation, rất hữu ích
>
>
>
> Hồi xưa khi làm cs231n chẳng hạn, mình chỉ dùng mà chưa thật hiểu.
>
>
>
> Thế thì đầu tiên ta muốn tìm derivative của L đối với W. Thì mục tiêu sẽ làm làm sao
> cho ra dL = (something) dW thì cái something đó chính là derivative.
>
>
>
> Thế thì ta đã có dL/dZ, tức là gradient vector của L đối với Z. Do đó như đã biết
> derivative sẽ là gradient transpose để phép toán phù hợp về kích thức: dL = (dL/dZ)ᵀdZ
>
>
>
> Thế thì ta sẽ muốn tìm derivative của Z đối với W: dZ = (something) dW
>
>
>
> Z = WX. Khi muốn tìm partial derivative của Z wrt W, ta xem X fixed. dZ = Z(W+dW,X) -
> Z(W,W) = (W+dW)X - WX = dW X
>
>
>
> Hoặc có thể dùng product rule: dZ = dW X + W dX, mà đang tính partial derivative của Z
> wrt W thì X coi như fixed, nên dX = 0  => dZ = dW X
>
>
>
> Thế thì tới đây ta có dZ = dW X, dZ là vector, dW là matrix. Nên derivative là Jacobian.
> Áp dụng cách làm của MIT 18s096 ta vector hóa:
>
>
>
> vec(dZ) = vec (dW X)
>
>
>
> viết vế phải thành vec(I dW X) để dùng Identity: (A ⊗ B) vec(C) = vec(BCAᵀ) (thật ra nó
> có Identity khác là (A ⊗ I) vec(B) = vec(BAᵀ) nhưng nhớ công thức trên cho tổng quát)
>
>
>
> Vậy ta có **vec(dZ)** = vec(dW X) = vec(I dW X) = **(Xᵀ** ⊗ **I) vec(dW)
>
>
>
> vec(dZ) = (Xᵀ** ⊗ **I) vec(dW)**
>
>
>
> Tới đây, quay lại ta đang có dL = (dL/dZ)ᵀ dZ thì bản chất dL/dZ và dZ đã đang là
> vector nên có quyền ghi dL/dZ = vec(dL/dZ), dZ = vec(dZ) Từ đó:
>
>
>
> dL = vec(dL/dZ)ᵀ . vec(dZ) (*)
>
>
>
> Và nhờ vậy ta có thể thay vec(dZ) = (Xᵀ ⊗ I) vec(dW) vào:
>
>
>
> dL = **vec(dL/dZ)ᵀ (Xᵀ** ⊗ **I)** vec(dW)
>
>
>
> Và tới đây vì **dL phải bằng vec(dL/dW)ᵀ vec(dW)** (y như dL = vec(dL/dZ)ᵀ vec(dZ)
>
>
>
> cho nên cái phần in đậm chính là **vec(dL/dW)ᵀ**:
>
>
>
> **vec(dL/dW)ᵀ = vec(dL/dZ)ᵀ (Xᵀ** ⊗ **I)**
>
>
>
> ⇔ vec(dL/dW) = [vec(dL/dZ)ᵀ (Xᵀ ⊗ I)]T
>
>
>
> ⇔ **vec(dL/dW) = (Xᵀ** ⊗ **I)ᵀ vec(dL/dZ)**
>
>
>
> Dùng identity: (A ⊗ B)ᵀ = Aᵀ ⊗ Bᵀ ⇔ **vec(dL/dW) = (X** ⊗ **I) vec(dL/dZ)**
>
>
>
> Tới đây áp dụng (A ⊗ B) vec(C) = vec(BCAᵀ)
>
>
>
> => **(X** ⊗ **I) vec(dL/dZ)** = vec(I dL/dZ Xᵀ) = **vec(dL/dZ Xᵀ)
>
>
>
> Vậy vec(dL/dW) = vec(dL/dZ Xᵀ)**
>
>
>
> Từ đó ta có **dL/dW = dL/dZ Xᵀ
>
>
>
> Đây là công thức mà hồi làm cs231n hay Deep Learning Specialization mình chỉ làm
> theo quy tắc của Andrew Ng là "xoay sở sao cho ra đúng shape"**
>
> Chỗ này có một ĐIỂM CỰC QUAN TRỌNG MÀ ĐẾN GIỜ MỚI HIỂU.
>
>
>
> KHI GHI dL/dW = dL/dZ . dZ/dW thì cái dấu chấm ở giữa là **INNER
> PRODUCT
>
>
>
> và INNER PRODUCT GIỮA HAI MATRIX A, B: A.B = tr(AB)**
>
>
>
> và do đó, ví dụ nói df = (df/dw) . dw, thì với w là vector, thì dw cũng là
> vector, khi đó df/dw, chính là gradient ∇f sẽ là vector, và df/dw . dw là dot
> product của hai vector. Và ta sẽ ghi là (df/dw)ᵀdw
>
>
>
> Khi nều df = df/dW . dW, với W là matrix, thì df/dW cũng là matrix, để rồi
> dấu chấm thật ra là inner product. và inner product giữa matrix df/dW và
> dW là tr(df/dW dW)

<br>

<a id="node-1ajum9x"></a>

###### Symmetric eigenvalues — preview of symmetric eigenvalue problem
<sub>Trị riêng đối xứng — giới thiệu bài toán trị riêng đối xứng</sub>

<p align="center"><kbd><img src="assets/yszycqk462.png" width="80%"></kbd></p>

<br>

