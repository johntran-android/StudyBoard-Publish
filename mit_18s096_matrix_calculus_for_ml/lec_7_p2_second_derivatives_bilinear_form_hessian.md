# Lec 7 P2: Second Derivatives, Bilinear Form, Hessian

📊 **Progress:** `23` Notes | `22` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**22 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Second derivative as derivative of a linear operator** · Đạo hàm cấp hai dưới dạng đạo hàm của toán tử tuyến tính |
| 1 | [Second derivative — review: first derivative as a linear operator](#node-f31r3rf)<br><sub>Đạo hàm cấp hai — ôn tập: đạo hàm cấp một là toán tử tuyến tính</sub> |
| 2 | [Second derivative — property: linearity of linear operators](#node-2ztcfm6)<br><sub>Đạo hàm cấp hai — tính chất: tính tuyến tính của toán tử tuyến tính</sub> |
| 3 | [Second derivative — definition: defining f''(x) via operator increments](#node-cqn3182)<br><sub>Đạo hàm cấp hai — định nghĩa: xác định f''(x) qua số gia toán tử</sub> |
| 4 | [Second derivative — meaning: interpreting df' as derivative of f'](#node-kyios8s)<br><sub>Đạo hàm cấp hai — Ý nghĩa: xem df' là đạo hàm của toán tử f'</sub> |
| | **Bilinear form and symmetry of second derivative** · Dạng song tuyến tính và tính đối xứng của đạo hàm cấp hai |
| 5 | [Bilinear form — definition: second derivative as a bilinear form](#node-3qr38gc)<br><sub>Dạng song tuyến tính — định nghĩa: đạo hàm cấp hai là dạng song tuyến tính</sub> |
| 6 | [Bilinear form — property: symmetry of the second derivative form](#node-62l8jwi)<br><sub>Dạng song tuyến tính — tính chất: tính đối xứng của dạng đạo hàm cấp hai</sub> |
| 7 | [Bilinear form — derivation: action on two vector increments dx' and dx](#node-hxrakyn)<br><sub>Dạng song tuyến tính — dẫn xuất: tác dụng lên hai số gia vector dx' và dx</sub> |
| 8 | [Bilinear form — symmetry: invariance under swapping increments](#node-5sdk9b6)<br><sub>Dạng song tuyến tính — tính đối xứng: bất biến khi hoán đổi hai số gia</sub> |
| | **Hessian matrix for scalar-valued functions** · Ma trận Hessian cho hàm nhận giá trị vô hướng |
| 9 | [Hessian matrix — motivation: first derivative of scalar function as gradient](#node-zngmdy5)<br><sub>Ma trận Hessian — động lực: đạo hàm cấp một của hàm vô hướng là gradient</sub> |
| 10 | [Hessian matrix — property: scalar output of the bilinear form](#node-faz6cpx)<br><sub>Ma trận Hessian — tính chất: đầu ra vô hướng của dạng song tuyến tính</sub> |
| 11 | [Hessian matrix — definition: matrix representation and symmetry Hᵀ = H](#node-0mz30tn)<br><sub>Ma trận Hessian — định nghĩa: biểu diễn ma trận và tính đối xứng Hᵀ = H</sub> |
| | **Coordinate form of Hessian and Jacobian of gradient** · Biểu thức tọa độ của Hessian và Jacobian của gradient |
| 12 | [Hessian coordinates — step 1: differential of gradient components](#node-q2s9ici)<br><sub>Tọa độ Hessian — bước 1: vi phân từng thành phần của gradient</sub> |
| 13 | [Hessian coordinates — step 2: matrix formulation of d(∇f)](#node-fxid5sx)<br><sub>Tọa độ Hessian — bước 2: biểu diễn dạng ma trận của d(∇f)</sub> |
| 14 | [Hessian coordinates — step 3: second partial derivatives Hij = ∂²f/∂xi∂xj](#node-1x5ia28)<br><sub>Tọa độ Hessian — bước 3: đạo hàm riêng cấp hai Hij = ∂²f/∂xi∂xj</sub> |
| 15 | [Hessian coordinates — corollary: hessian as the Jacobian of the gradient](#node-ktrbbcq)<br><sub>Tọa độ Hessian — hệ quả: hessian là Jacobian của gradient</sub> |
| | **Example — Second derivative of determinant det(A)** · Ví dụ — Đạo hàm cấp hai của định thức det(A) |
| 16 | [det(A) second derivative — setup: first derivative as a linear operator](#node-p6dsnnd)<br><sub>Đạo hàm cấp hai det(A) — thiết lập: đạo hàm cấp một là toán tử tuyến tính</sub> |
| 17 | [det(A) second derivative — step 1: differential of the determinant factor](#node-f1iydb0)<br><sub>Đạo hàm cấp hai det(A) — bước 1: vi phân của thừa số định thức</sub> |
| 18 | [det(A) second derivative — step 2: differential of the trace factor](#node-kpsd53s)<br><sub>Đạo hàm cấp hai det(A) — bước 2: vi phân của thừa số vết</sub> |
| 19 | [det(A) second derivative — step 3: resulting bilinear form and symmetry](#node-4secx04)<br><sub>Đạo hàm cấp hai det(A) — bước 3: dạng song tuyến tính thu được và tính đối xứng</sub> |
| | **Quadratic approximation and optimization applications** · Xấp xỉ bậc hai và ứng dụng trong tối ưu hóa |
| 20 | [Quadratic approximation — concept: second-order Taylor expansion](#node-j3elu08)<br><sub>Xấp xỉ bậc hai — khái niệm: khai triển Taylor bậc hai</sub> |
| 21 | [Quadratic approximation — application: newton and SQP optimization methods](#node-01fmfg0)<br><sub>Xấp xỉ bậc hai — ứng dụng: các phương pháp tối ưu Newton và SQP</sub> |
| 22 | [Quadratic approximation — application: hessian computational cost and quasi-Newton](#node-bn2e7xr)<br><sub>Xấp xỉ bậc hai — ứng dụng: chi phí tính Hessian và phương pháp quasi-Newton</sub> |

---

<a id="node-5qneug3"></a>

> [!NOTE]
> LEC 7 P2: SECOND DERIVATIVES,
> BILINEAR FORM, HESSIAN

<br>

<a id="node-f31r3rf"></a>

## Second derivative — review: first derivative as a linear operator
<sub>Đạo hàm cấp hai — ôn tập: đạo hàm cấp một là toán tử tuyến tính</sub>

<p align="center"><kbd><img src="assets/ilcvrqvoiq.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta đã biết rằng đạo hàm cấp một (first order derivative) của  hàm f, kí
> hiệu f'(x) có bản chất là **một linear operator** **act on khoảng thay đổi vô cùng
> nhỏ của x, tức dx**, kí hiệu f'(x)[dx] để tạo ra khoảng thay đổi nhỏ của f (tức df)
>
>
>
> Do đó df = f'(x)[dx], và dĩ nhiên df cũng = f(x+dx) - f(x)
>
>
>
> Nên ta có:
>
>
>
> **df = f(x+dx) - f(x) = f'(x)[dx]**
>
>
>
> Với định nghĩa đó, hay đúng hơn là việc hiểu **bản chất của đạo hàm f'(x)** là
> **linear** **operator tác dụng lên dx**.
>
>
>
> Thì lấy ví dụ hàm **f(x) R^n -> R (scalar value multivariate function)** thì ta hiểu
> bản chất của đạo hàm f'(x) là như vầy: Khi thay đổi vector x (thay đổi các
> component của nó) một khoảng vô cùng nhỏ dx, để có x + dx thì hàm f sẽ thay
> đổi df:
>
>
>
> df = f(x+dx) - f(x). Và theo định nghĩa trên, nó sẽ bằng f'(x)[dx]
>
>
>
> Thế thì, vì f là scalar value function, nên f(x+dx) - f(x) = df là scalar. Trong khi đó
> **dx là vector**. Dẫn đến ta cần một **linear operation nào đó** mà act on dx **cho ra
> scalar**. Và linear operator có khả năng này chỉ có thể là phép nhân vô hướng
> **(dot product) giữa dx và một vector khác**.
>
>
>
> Và vector đó, chính là **GRADIENT** vector **∇f**. Vậy linear operator ở đây, tức
> first derivative của f, **f'(x)** sẽ là **∇fTdx**: **f'(x)[dx] = ∇fTdx**
>
>
>
> Từ đó nó giúp ta tìm gradient vector ∇f: Bằng cách triển khai df = f(x+dx) - f(x)
> sao cho ra dạng một **linear operator act on dx** thì ví dụ như khi ta có **scalar
> function R^n -> R** thì ta sẽ có kết qủa đó là derivative của f là phép dot product
> của một vector với vector  dx, hay linear operator act on dx nói đến chính là
> việc dot product một vector nào đó với dx, thì khi đó vector đó chính là gradient
> vector.
>
>
>
> Còn giả sử xét function f khác, là **vector value multivariate function R^m ->
> R^n**. Thì df lúc này là R^n vector, trong khi **dx là R^m vector**.
>
>
>
> Thế thì first derivative f'(x)[dx] là **linear operator** sao cho map **R^m vector thành
> R^n vector**. Thì linear operator này chỉ có thể là **phép nhân matrix J với vector
> dx** (bản chất phép nhân matrix Ax là một linear operator)
>
>
>
> Và matrix đó chính là **JACOBIAN** matrix.
>
>
>
> Nên nếu có R^m->R^n function, thì bằng cách triển khai df = Adx thì A chính là
> Jacobian.
>
>
>
> ====
>
>
>
> Thế thì tương tự, đạo hàm cấp 2 của f thực chất là đạo hàm cấp 1 của f': Khi
> thay đổi x một khoảng vô cùng nhỏ kí hiệu **dx'** (phân biệt với dx, chứ không phải
> dx' là đạo hàm gì cả), đạo **first derivative f'(x) sẽ từ f'(x) trở thành f'(x+dx')**, tức biến
> thiên **df' = f'(x+dx') - f'(x)**. Thì đạo hàm cấp 1 của f', tức đạo hàm cấp 2 của f, về 
> bản chất cũng là **LINEAR OPERATOR** act on vi phân dx': f''(x)[dx']
>
>
>
> **df' = f'(x+dx') - f'(x) = f''(x)[dx']**
>
>
>
> Thế thì cái linear operator act on dx' này chính là đạo hàm cấp 1 của f', tức
> cũng là đạo hàm cấp 2 của f.
>
>
>
> Vậy thì, như đã nói, bản chất của đạo hàm cấp 1 f' đã là một linear operator, act
> on dx. Nên f'(x+dx') - f'(x) là một linear operator mới.

<br>

<a id="node-2ztcfm6"></a>

### Second derivative — property: linearity of linear operators
<sub>Đạo hàm cấp hai — tính chất: tính tuyến tính của toán tử tuyến tính</sub>

<p align="center"><kbd><img src="assets/4w6hs4a3s2x.png" width="80%"></kbd></p>

> [!NOTE]
> Và như gs đã nói linear operator có thể được hiểu có tính chất
> **linearity của** vector space:
>
>
>
> Để rồi gỉa sử ta có hai **linear operator L1, L2**.
>
>
>
> Thì **L1+L2** **tạo một linear operator mới** mà khi **act on v sẽ cho
> kết quả**:
>
>
>
> **(L1+L2)[v] = L1[v] + L2[v]**
>
>
>
> Và **L1[αv] = α L1[v]**

<br>

<a id="node-cqn3182"></a>

#### Second derivative — definition: defining f''(x) via operator increments
<sub>Đạo hàm cấp hai — định nghĩa: xác định f''(x) qua số gia toán tử</sub>

<p align="center"><kbd><img src="assets/cnmw9m185fg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì như đã nói:
>
>
>
> **df' = f'(x+dx') - f'(x) = f''(x)[dx']**
>
>
>
> Trong đó f''(x)[dx'] là linear operator act on dx' thì biết rồi.
>
>
>
> Nhưng f'(x+dx'), và f'(x) cũng là linear operator act on dx
>
>
>
> Nên f'(x+dx') - f'(x) tạo nên một linear operator mới, để rồi khi
> apply linear operator này đối với dx ta có:
>
>
>
> (f'(x+dx') - f'(x))[dx] = f''(x)[dx'][dx]
>
>
>
> Mà từ tính chất linearity của linear operator:
>
>
>
> (f'(x+dx') - f'(x))[dx] = f'(x+dx')[dx] - f'(x)[dx]
>
>
>
> nên: **f''(x)[dx'][dx] = f'(x+dx')[dx] - f'(x)[dx]**

<br>

<a id="node-kyios8s"></a>

##### Second derivative — meaning: interpreting df' as derivative of f'
<sub>Đạo hàm cấp hai — Ý nghĩa: xem df' là đạo hàm của toán tử f'</sub>

<p align="center"><kbd><img src="assets/qzs8a6qp9dr.png" width="80%"></kbd></p>

> [!NOTE]
> Gs giải thích lại lần nữa ý nghĩa của cái này:
>
>
>
> Là ta làm tương tự khi định nghĩa đạo hàm của f:
>
>
>
> Khi x thay đổi thành x + dx khiến f(x) thay đổi thành f(x+dx) thì:
>
>
>
> **df = f(x+dx) - f(x) = f'(x)[dx]** mang ý nghĩa khoảng thay đổi **df** sẽ
> được tính bới là **linear operator act on dx**. Và linear operator đó
> là derivative của f: f'(x)
>
>
>
> Thì tương tự, khi x thay đổi thành x + dx'; khiến f'(x) trở thành f'(x+dx')
> thì **df' = f'(x+dx') - f'(x)** sẽ có thể được tính bởi một linear operator
> act on dx': **f''(x)[dx']**. Và linear operator đó là derivative của f'

<br>

<a id="node-3qr38gc"></a>

###### Bilinear form — definition: second derivative as a bilinear form
<sub>Dạng song tuyến tính — định nghĩa: đạo hàm cấp hai là dạng song tuyến tính</sub>

<p align="center"><kbd><img src="assets/ttsum2xh5ml.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta mới chú ý vào cái **f''(x)[dx'][dx]**, nó sẽ nhận hai input
> vector dx' và dx. Nó có tên là **BILINEAR FORM**.
>
>
>
> **f''(x)[dx'][dx]**
>
>
>
> Người ta có thể viết gọn lại thành **f''(x)[dx', dx]**
>
>
>
> Và nói chung **BILINEAR FORM** có tính **linearity**:
>
>
>
> Gọi **B** là bilinear form, thì **B[u, v]** (tức bilinear form act on u, v)
> thì **B[u1+u2, v] = B[u1, v] + B[u2, v]**
>
>
>
> Và **B[2u, 3v] = 2*3 B[u, v]**
>
>
>
> Thế thì ta nhớ **dx** là **small change của x** khi ta tính derivative:
>
>
>
> **df = f(x+dx) - f(x) = f'(x)[dx]** 
>
>
>
> Còn **dx'** là **small change của x** khi ta tính **derivative của derivative**:
>
>
>
> **df' = f'(x+dx') - f'(x) = f''(x)[dx']**

<br>

<a id="node-62l8jwi"></a>

###### Bilinear form — property: symmetry of the second derivative form
<sub>Dạng song tuyến tính — tính chất: tính đối xứng của dạng đạo hàm cấp hai</sub>

<p align="center"><kbd><img src="assets/m7kr68mqgb.png" width="80%"></kbd></p>

> [!NOTE]
> **nói chung thì B[u, v] không bằng B[v, u]**
>
>
>
> Nhưng ở đây **f''(x)[dx', dx] = f''(x)[dx, dx']**

<br>

<a id="node-hxrakyn"></a>

###### Bilinear form — derivation: action on two vector increments dx' and dx
<sub>Dạng song tuyến tính — dẫn xuất: tác dụng lên hai số gia vector dx' và dx</sub>

<p align="center"><kbd><img src="assets/8qeig9e9t3.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên cứ lập luận lại từ đầu. Bữa trước ta có định nghĩa của first 
> derivative của hàm f như sau: thay đổi **x -> x + dx** thì hàm f thay đổi
> df từ **f(x) -> f(x+dx)**
>
>
>
> **df = f(x+dx) - f(x)** và cái này bằng **f'(x)[dx]** mang ý nghĩa là **linear 
> operator act on dx**, do đó đạo hàm **f'(x) có bản chất là linear operator.**
>
>
>
> dx = f(x+dx) - f(x) = f'(x)[dx]
>
>
>
> Thế thì, nếu bây giờ ta **xét f'(x) như function**, và làm tương tự: thay 
> đổi **x -> x + dx'**, thì **f'(x) -> f'(x+dx')** thì ta cũng có:
>
>
>
> **df' = f'(x+dx') - f'(x) = f''(x)[dx']**, mang ý nghĩa là, **đạo hàm cấp 1 của 
> hàm f'** cũng là **linear operator f''(x) act on dx'**:
>
>
>
> Thế thì:
>
>
>
> **(f'(x+dx') - f'(x))** là một **linear operator** (tạo thành bởi **hiệu hai linear 
> operator**)
>
>
>
> act nó lên [dx]: 
>
>
>
> **(f'(x+dx') - f'(x))[dx] = f'(x+dx')[dx] - f'(x)[dx]**
>
>
>
> Dĩ nhiên là **f'(x+dx') - f'(x) = f''(x)[dx']** nên:
>
>
>
> (f'(x+dx') - f'(x))[dx] = f''(x)[dx'][dx]
>
>
>
> Từ đó: f''(x)[dx'][dx] = f'(x+dx')[dx] - f'(x)[dx]
>
>
>
> Tiếp, **f'(x)[dx] chính là df**, và nó bằng **f(x+dx) - f(x)**
>
>
>
> Tương tự **f'(x+dx')[dx]** sẽ bằng **f(x+dx'+dx) - f(x+dx')**
>
>
>
> Vậy ta có:
>
>
>
> f''(x)[dx'][dx] = f(x+dx'+dx) - f(x+dx') - [f(x+dx) - f(x)]
>
>
>
> ⇔ f''(x)[dx'][dx] = f(x+dx'+dx) - f(x+dx') - f(x+dx) + f(x)
>
>
>
> **⇔ f''(x)[dx'][dx] = f(x+dx'+dx) + f(x) - f(x+dx') - f(x+dx)**

<br>

<a id="node-5sdk9b6"></a>

###### Bilinear form — symmetry: invariance under swapping increments
<sub>Dạng song tuyến tính — tính đối xứng: bất biến khi hoán đổi hai số gia</sub>

<p align="center"><kbd><img src="assets/2y0loej5gmf.png" width="80%"></kbd></p>

> [!NOTE]
> Và  vì ta hoàn toàn **có quyền đổi vị trí dx' và dx** mà không thay
> đổi kết quả, nên **f''(x)[dx, dx'] cũng bằng f''(x)[dx', dx]**

<br>

<a id="node-zngmdy5"></a>

###### Hessian matrix — motivation: first derivative of scalar function as gradient
<sub>Ma trận Hessian — động lực: đạo hàm cấp một của hàm vô hướng là gradient</sub>

<p align="center"><kbd><img src="assets/09bfl7zv0sja.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi ông lấy ví dụ hàm **f(x) R^n -> R**. Thì như đã lập luận hồi nãy,
> f'(x) là **linear operator mà khi act on dx** (**f'(x)[dx]**) sẽ cho ra
> **df**, là một scalar.
>
>
>
> Và vì **dx là vector** nên **f'(x)[dx]** phải là phép **dot product của
> một vector với vector dx**. Vector đó chính là **gradient ∇f.**
>
>
>
> => **f'(x)[dx] = ∇fTdx**.
>
>
>
> Và từ đó ta có thể **coi f'(x) như một ROW VECTOR (∇f)ᵀ**.
>
>
>
> Bởi chỉ có như vậy thì f'(x)dx (vẫn hiểu là linear operator act on dx)
> mới ra scalar value.

<br>

<a id="node-faz6cpx"></a>

###### Hessian matrix — property: scalar output of the bilinear form
<sub>Ma trận Hessian — tính chất: đầu ra vô hướng của dạng song tuyến tính</sub>

<p align="center"><kbd><img src="assets/miefa827nq.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì bây giờ xét **đạo hàm cấp 2**, gs cho rằng ta cũng **phải có kết 
> quả scalar** đối với **f''(x)[dx', dx]**
>
>
>
> Lí do là vì, f**''(x)[dx', dx**] (gọi là **bilinear form act on dx', và dx**), như
> vừa nãy đã nói, nó bằng:
>
>
>
> **f''(x)[dx', dx]** = **f'(x+dx')[dx] - f'(x)[dx]**
>
>
>
> Nên output của **f''(x)[dx', dx]** phải bằng / có dạng **giống output của
> vế phải**, và do đó phải **"giống" output của f'(x)[dx]**.
>
>
>
> Mà **f'(x)[dx]** thì như đã biết, chính là df, và với việc f là **scalar** function
> nên **df cũng là scalar**.
>
>
>
> Vậy nên **f''(x)[dx', dx] cũng phải là scalar.**

<br>

<a id="node-0mz30tn"></a>

###### Hessian matrix — definition: matrix representation and symmetry Hᵀ = H
<sub>Ma trận Hessian — định nghĩa: biểu diễn ma trận và tính đối xứng Hᵀ = H</sub>

<p align="center"><kbd><img src="assets/1eirgw7dl4w.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó lập luận sẽ là, ta có **bilinear form f''(x) act on 2 input là dx, dx'**
> mà **mỗi operation đều là linear**, và yêu cầu kết quả **phải ra scalar**
>
>
>
> Thế thì điều này khiến cho **chỉ có một cách để có thể làm như vậy**, 
> đó là **bilinear form này chính là "nhân dx, dx' với một matrix H**:
>
>
>
> f''(x)[dx', dx] = **dx'THdx**.
>
>
>
> (lập luận này cũng giống như "linear operator act on dx ra scalar, thì
> linear operator đó chỉ có thể là "dot product một vector với vector dx:
>
>
>
> vTdx, và vector đó gọi là gradient vector ∇f: **f'(x)[dx] = ∇fTdx**)
>
>
>
> ====
>
>
>
> Bên cạnh đó, vì yêu cầu bilinear form này phải **đối xứng (symmetry)**:
>
>
>
> **f''(x)[dx' dx] = f''(x)[dx, dx']**
>
>
>
> nên điều này có nghĩa là:
>
>
>
> **dx'THdx = dxᵀHdx'** 
>
>
>
> ⇔ (dxᵀHᵀdx')ᵀ = dxᵀHdx' (vì dx'THdx là scalar nên có thể transpose 
> tùy ý)
>
>
>
> ⇔ **Hᵀ = H** => H là **symmetric matrix**
>
>
>
> Và đây định nghĩa ra **HESSIAN MATRIX**

<br>

<a id="node-q2s9ici"></a>

###### Hessian coordinates — step 1: differential of gradient components
<sub>Tọa độ Hessian — bước 1: vi phân từng thành phần của gradient</sub>

<p align="center"><kbd><img src="assets/992didf4onf.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tiếp ta sẽ thể hiện kiểu "**explicitly**": 
>
>
>
> Như đã biết gradient vector ∇f là vector các **partial derivative**:
>
>
>
> ∇f = (**∂f/∂x1,∂f/∂x2, ....∂f/∂xn**)
>
>
>
> Vậy thì bây giờ **d(∇f)** là gì (tí nữa sẽ nói, chính là d(f'T), vì f' = ∇fT):
>
>
>
> Thì ta có vì **∇f = (∂f/∂x1,∂f/∂x2, ....∂f/∂xn)**
>
>
>
> nên **d(∇f) = ( d(∂f/∂x1), d(∂f/∂x2), ....d(∂f/∂xn) )**
>
>
>
> Xét **d(∂f/∂x1)**:
>
>
>
> Ta có thể **hiểu ∂f/∂x1 là một function**, và function này cũng là 
> **scalar value** function: R^n -> Rn: Nó **nhận vào vector x**, và
> **output ra ∂f/∂x1**.
>
>
>
> Do đó giống như **df = ∇fTdx** thì đây cũng vậy **d(∂f/∂x1) = ∇(∂f/∂x1)ᵀdx**
>
>
>
> với **∇f là gradient của hàm f,** thì **∇(∂f/∂x1) là gradient của hàm (∂f/∂x1)**

<br>

<a id="node-fxid5sx"></a>

###### Hessian coordinates — step 2: matrix formulation of d(∇f)
<sub>Tọa độ Hessian — bước 2: biểu diễn dạng ma trận của d(∇f)</sub>

<p align="center"><kbd><img src="assets/d1e2jpy1dtf.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi tương tự vậy ta có:
>
>
>
> d(∇f) = ( d(∂f/∂x1), d(∂f/∂x2), ....d(∂f/∂xn) )
>
>
>
> = **( ∇(∂f/∂x1)ᵀdx, ∇(∂f/∂x2)ᵀdx, ...∇(∂f/∂xn)ᵀdx )**
>
>
>
> Thế thì chỗ này phải để ý: **kết quả phải là vector**, bởi vì **gradient ∇f** là 
> **vector**, nên **d(∇f)** cũng vậy.
>
>
>
> Nên ta đang có **vector** ( ∇(∂f/∂x1)ᵀdx, ∇(∂f/∂x2)ᵀdx, ...∇(∂f/∂xn)ᵀdx ), 
> mà **mỗi phần tử** là **dot product của vector ∇(∂f/∂xi) với vector dx**.
>
>
>
> Thế thì bây giờ để làm động tác **đưa dx ra** thì phải hiểu **bản chất** là,
> ta **chuyển vector** ( ∇(∂f/∂x1)ᵀdx, ∇(∂f/∂x2)ᵀdx, ...∇(∂f/∂xn)ᵀdx )..
>
>
>
> ..thành một **matrix nhân vector dx**, mà **mỗi hàng của matrix** sẽ là vector 
> **∇(∂f/∂xi) lật ngang lại (để thành một hàng)**: row i'th = **∇(∂f/∂xi)ᵀ.**
>
>
>
> Do đó trong:
>
>
>
> **( ∇(∂f/∂x1)ᵀ, ∇(∂f/∂x2)ᵀ, ...∇(∂f/∂xn)ᵀ ) dx** 
>
>
>
> thì **( ∇(∂f/∂x1)ᵀ, ∇(∂f/∂x2)ᵀ, ...∇(∂f/∂xn)ᵀ )** là một **matrix** với hàng i'th là
>
>
>
> ∇(∂f/∂xi)ᵀ,
>
>
>
> Và xét các hàng của nó, ví dụ hàng 1:
>
>
>
> **∇(∂f/∂x1)ᵀ** thì các component của nó sẽ là gì?
>
>
>
> Thì với hàm f, **gradient vector ∇f** sẽ là **(∂f/∂x1, ∂f/∂x2, ....)**  tức **phần
> tử thứ i** sẽ là partial derivative của f wrt xi: **∂f/∂xi**, có thể viết là **∂/∂xi (f)**
>
>
>
> Thì tương tự như vậy, ở đây ta có **hàm ∂f/∂x1**, thì **gradient vector ∇(∂f/∂x1)**
> sẽ có phần tử thứ i là **partial derivative của (∂f/∂x1) wrt xi**, và ta sẽ viết
> theo cách sau (∂/∂xi (f(x))) như ở trên là **∂/∂xi (∂f/∂x1)**
>
>
>
> Và từ đó có thể hiểu đây chính là ∂²f/∂x1xi 
>
>
>
> Vậy hàng thứ 1 sẽ là:
>
>
>
> (**∂²f/∂x1∂x1**, ∂²f/∂x1x2, ∂²f/∂x1x3...∂²f/∂x1xn)
>
>
>
> trong đó **∂²f/∂x1∂x1** chính là **second partial derivative của f wrt x1**
>
>
>
> Tương tự hàng thứ 2 sẽ là:
>
>
>
> (∂²f/∂x2x1, **∂²f/∂x2²**, ∂²f/∂x2x3...∂²f/∂x2xn)

<br>

<a id="node-1x5ia28"></a>

###### Hessian coordinates — step 3: second partial derivatives Hij = ∂²f/∂xi∂xj
<sub>Tọa độ Hessian — bước 3: đạo hàm riêng cấp hai Hij = ∂²f/∂xi∂xj</sub>

<p align="center"><kbd><img src="assets/ouj8dxf4yr.png" width="80%"></kbd></p>

> [!NOTE]
> Và vì ta đang triển khai **d(∇f)**, chính là **d(f'T)** nên cho ra
> dạng **M dx** thì **M chính là Hᵀ**, vì như đã nói **df' = Hdx**
>
>
>
> Nhưng **dù sao thì Hᵀ = H** do symmetric.
>
>
>
> Tóm lại **Hij** (phần tử **hàng i cột j**) chính là **∂²f/xixj** và với tính
> symmetric, nó cũng = Hji = ∂²f/xjxi

<br>

<a id="node-ktrbbcq"></a>

###### Hessian coordinates — corollary: hessian as the Jacobian of the gradient
<sub>Tọa độ Hessian — hệ quả: hessian là Jacobian của gradient</sub>

<p align="center"><kbd><img src="assets/oizwbltxomb.png" width="80%"></kbd></p>

> [!NOTE]
> Và cuối cùng còn một ý quan trọng cần chú ý nữa đó là **H chính
> là Jacobian của gradient ∇f**
>
>
>
> Cụ thể hơn, như có thể thấy, ta đã cho thấy **d(∇f) = Hᵀdx**
>
>
>
> Thì khi ta **xem ∇f dưới vai trò của một function (vector->vector
> function)**, thì **d(∇f) = Hᵀdx** mô tả một **linear operator act on
> dx** để cho ra vi phân của function ∇f: d(∇f).
>
>
>
> Và như ta đã biết, nếu **xét derivative** của một vector function **R^m
> -> R^n** thì ta sẽ có: **df = f'(x)[dx]** là một **linear operator act on
> vector dx**, để **cho ra vector df**, thì khi đó linear operator có thể làm
> được điều này **chỉ có thể là "nhân một matrix với vector dx"** và
> matrix đó được gọi là **Jacobian**
>
>
>
> Vậy ở đây **Hᵀ = H chính là Jacobian của "function" ∇f**

<br>

<a id="node-p6dsnnd"></a>

###### det(A) second derivative — setup: first derivative as a linear operator
<sub>Đạo hàm cấp hai det(A) — thiết lập: đạo hàm cấp một là toán tử tuyến tính</sub>

<p align="center"><kbd><img src="assets/w1rhjf3rzan.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs nói bài trước ta đã biết cách tính **gradient** của **scalar**
> **function** này (nhận vào **matrix A**, tính ra **determinant det A**)
>
>
>
> Bài này thì mình chưa học nên quay lại viết thêm sau
>
>
>
> Thế thì, đại khái là, ta sẽ bắt đầu từ định nghĩa:
>
>
>
> Như hồi nãy đã nói, để có **derivative của f**, ta cũng cố gắng đưa **df**
> thành dạng của **một linear operator act on dx**: **f'(x)[dx]** thì từ đó ta sẽ
> có **first derivative** (dĩ nhiên trong quá trình đó ta bỏ đi các term bậc
> cao hơn 1 của dx)
>
>
>
> Thì bây giờ, để có **second derivative**, ta cũng sẽ cố gắng **đưa d(f')**
> thành dạng của một **bilinear form act on dx',** **dx** từ đó ta có second
> derivative.
>
>
>
> Nên ở đây, ta đã có **f'(A)[dA] = det A tr(A⁻¹ dA)**, đây dĩ nhiên **chính là**
> **linear operator act on dA**, nên đây **chính là first derivative f'(A)**
>
>
>
> (ghi là **f'(A)[dA]** ý là linear operator này act on dA, thì nó chính là det A
> tr(A⁻¹ dA) đây)
>
>
>
> Nên giờ ta sẽ tìm cách triển khai **d(f'(A)[dA])** = **d(det A tr(A⁻¹ dA))**
> thành dạng bilinear form f''(A)[dA, dA']
>
>
>
> Ta cód(f'(A)[dA]**)** = f'(A+**dA**)[dA] - f'(A)[dA]
>
>
>
> Nhưng để phân biệt cái **dA** với dA trong [dA] (màu xanh, mà gs
> cho rằng nó là fixed), gs sẽ thay bằng **dA' và dùng kí hiệu d'** (chỉ để
> ý nói là ta tăng A lên thành A + dA' thôi):d'(f'(A)[dA]) = f'(A+**dA'**)[dA] - f'(A)[dA]
>
>
>
> ⇔ d' ( det A tr(A⁻¹ dA) ) = f'(A+dA')[dA] - f'(A)[dA]

<br>

<a id="node-f1iydb0"></a>

###### det(A) second derivative — step 1: differential of the determinant factor
<sub>Đạo hàm cấp hai det(A) — bước 1: vi phân của thừa số định thức</sub>

<p align="center"><kbd><img src="assets/q656hvml87.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, để tính **d' ( det A tr(A⁻¹ dA) )**
>
>
>
> (again, hiểu nó như df thôi, mặc kệ dấu ')
>
>
>
> gs cho rằng ta sẽ dùng **product rule**, **chain rule**:
>
>
>
> Đầu tiên dùng **product rule,** ta đã biết d(uv) = **du v + u dv**
>
>
>
> vậy d' ( det A tr(A⁻¹ dA) )
>
>
>
> = **d'(det A)** tr(A⁻¹ dA) + det A **d'(tr(A⁻¹ dA))**
>
>
>
> Với **d'(det A)** thì để khỏi khó hiểu đầu tiên ta cứ xét **d(det A)**: 
>
>
>
> thì **d(det A)** ta hiểu là **d f(A)** với **f(A) = det A**
>
>
>
> Thì ta có **d f(A)** = **f(A + dA)** **- f(A)** = **f'(A)[dA]** là một **linear operator act 
> on dA** mà ta đã có công thức = **det A tr(A⁻¹ dA)** 
>
>
>
> Vậy dĩ nhiên là với **d'(det A)**, ta **thay dA bằng dA'** thì ta có 
>
>
>
> **d'(det A) =** **det A tr(A⁻¹ dA')**
>
>
>
> Vậy d'(det A) = det A tr(A⁻¹ dA')

<br>

<a id="node-kpsd53s"></a>

###### det(A) second derivative — step 2: differential of the trace factor
<sub>Đạo hàm cấp hai det(A) — bước 2: vi phân của thừa số vết</sub>

<p align="center"><kbd><img src="assets/kz23dwmt8po.png" width="80%"></kbd></p>

> [!NOTE]
> Nên phần đầu (du v) sẽ là **det A tr(A⁻¹ dA') tr(A⁻¹ dA)**
>
>
>
> Còn phần sau (u dv) sẽ là:
>
>
>
> det A **d' (tr(A⁻¹ dA)**
>
>
>
> Xét **d' (tr(A⁻¹ dA):** Gs cho biết **trace** vốn là **linear operator**, nên ta có thể
> **đưa d vào trong**: (giống như d(Σx) = Σdx vậy
>
>
>
> d' (tr(A⁻¹ dA) = **tr [d'( A⁻¹ dA)]**
>
>
>
> Và như đã nói **dA coi như fixed**, constant, thì **d'( A⁻¹ dA) = d'( A⁻¹) dA**
>
>
>
> Và với A⁻¹ thì **d(A⁻¹) = - A⁻¹ dA A⁻¹** (kiến thức này again, cần những
> bài 4,5 mới hiểu), nên **d'(A⁻¹) = - A⁻¹ dA' A⁻¹**
>
>
>
> => **tr [d'( A⁻¹ dA)] = - A⁻¹ dA' A⁻¹ dA**
>
>
>
> Vậy vế 2 (u dv) là: - det A tr(A⁻¹ dA' A⁻¹ dA)
>
>
>
> Và như vậy ta đã có **BILINEAR FORM** act on dA', dA
>
>
>
> **det A tr(A⁻¹ dA') tr(A⁻¹ dA) - det A tr(A⁻¹ dA' A⁻¹ dA)**
>
>
>
> mà đúng là nó là **linear đối với mỗi thằng dA, dA' tức giữ cái này là fixed
> value thì ta có linear function đối với cái kia**

<br>

<a id="node-4secx04"></a>

###### det(A) second derivative — step 3: resulting bilinear form and symmetry
<sub>Đạo hàm cấp hai det(A) — bước 3: dạng song tuyến tính thu được và tính đối xứng</sub>

<p align="center"><kbd><img src="assets/npkao4yx9c.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs nói nó cũng **symmetric**: vì ta có thể **đổi chỗ tr(A⁻¹ dA')** với
> **tr(A⁻¹ dA)** vì chúng chỉ là **number**
>
>
>
> Và nhờ tính chất của **trace** mà ta cũng có thể **đổi chỗ dA' và dA
> trong tr(A⁻¹ dA' A⁻¹ dA)**
>
>
>
> Và đó là ta đã làm xong

<br>

<a id="node-j3elu08"></a>

###### Quadratic approximation — concept: second-order Taylor expansion
<sub>Xấp xỉ bậc hai — khái niệm: khai triển Taylor bậc hai</sub>

<p align="center"><kbd><img src="assets/dcj3pgs333w.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs bàn về **tại sao ta cần 2nd derivative**.
>
>
>
> Thì ông nói rằng **1st derivative** cho ta **LINEAR APPROXIMATION**
> một hàm số: trong một **khoảng biến thiên rất nhỏ** thì **hàm số
> perform như hàm tuyến tính**:
>
>
>
> **f(x + δx) ~= f(x) + f'(x)[δx]** : dễ thấy đây là linear function **f(x) là
> constant** còn **f'(x)[δx]** như đã nói, là **linear operator act on δx**
>
>
>
> Thế thì 2nd derivative cho ta **QUADRATIC APPROXIMATION**:
>
>
>
> **f(x + δx) ~= f(x) + f'(x)[δx] + (1/2)f''(x)[δx, δx]** 
>
>
>
> (**nếu có các o(||δx||²** tức là các term bậc cao hơn 2 của δx thì ta có
> dấu  bằng, nhưng bỏ đi thì ta có approximation, dĩ nhiên với điều kiện
> δx nhỏ)

<br>

<a id="node-01fmfg0"></a>

###### Quadratic approximation — application: newton and SQP optimization methods
<sub>Xấp xỉ bậc hai — ứng dụng: các phương pháp tối ưu Newton và SQP</sub>

<p align="center"><kbd><img src="assets/pjik15a72sp.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói sơ đến một số kiến thức trong optimization mà chắc
> chắn ta sẽ học trong những bài sau của EE364A.

<br>

<a id="node-bn2e7xr"></a>

###### Quadratic approximation — application: hessian computational cost and quasi-Newton
<sub>Xấp xỉ bậc hai — ứng dụng: chi phí tính Hessian và phương pháp quasi-Newton</sub>

<p align="center"><kbd><img src="assets/ishohfi89go.png" width="80%"></kbd></p>

> [!NOTE]
> cuối cùng gs cho biết việc tính f'' / Hessian thường là rất **tốn kém**
> ví dụ như hàm f R^n -> scalar thì H là **nxn matrix** như đã biết. Thì
> nếu n lớn thì n² là rất lớn
>
>
>
> Do đó có một số cách **tiếp cận ước lượng** đối với **Hessian** ví dụ
> điển hình là **quasi-Newton** methods
>
>
>
> (những kiến thức này đã được nhắc đến trong cs231n bài
> Optimization)

<br>

