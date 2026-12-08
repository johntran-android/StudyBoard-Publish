# Lecture 27: Positive Definite Matrices And Minima

📊 **Progress:** `36` Notes | `39` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**37 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 37 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Four conditions for positive definiteness** · Bốn điều kiện của ma trận xác định dương |
| 1 | [Positive definite tests — overview and symmetric matrices](#node-45nvfpx)<br><sub>Các phép thử xác định dương — tổng quan và ma trận đối xứng</sub> |
| 2 | [Positive definite tests — motivation: finding minima](#node-xjk6u7h)<br><sub>Các phép thử xác định dương — động lực: bài toán tìm cực tiểu</sub> |
| 3 | [Positive definite tests — eigenvalues, determinants, and pivots](#node-03m7fa7)<br><sub>Các phép thử xác định dương — trị riêng, định thức con và pivot</sub> |
| 4 | [Positive definite tests — quadratic form test](#node-au3l6fa)<br><sub>Các phép thử xác định dương — phép thử dạng toàn phương</sub> |
| | **2x2 example and positive semi-definiteness** · Ví dụ 2x2 và ma trận nửa xác định dương |
| 5 | [2x2 semi-definite — determinant condition on matrix entry](#node-p7koqg1)<br><sub>Bán xác định 2x2 — điều kiện định thức cho phần tử ma trận</sub> |
| 6 | [2x2 semi-definite — borderline case and zero eigenvalue](#node-2uavuwp)<br><sub>Bán xác định 2x2 — trường hợp ranh giới và trị riêng bằng 0</sub> |
| 7 | [2x2 semi-definite — non-negative pivots and elimination](#node-csogf0t)<br><sub>Bán xác định 2x2 — pivot không âm và phép khử</sub> |
| 8 | [2x2 semi-definite — computing the quadratic form](#node-wbd1akk)<br><sub>Bán xác định 2x2 — tính dạng toàn phương</sub> |
| 9 | [2x2 semi-definite — algebraic expansion of xᵀAx](#node-y4e8rbz)<br><sub>Bán xác định 2x2 — khai triển đại số của xᵀAx</sub> |
| 10 | [2x2 semi-definite — quadratic form definition and positivity](#node-t246e0a)<br><sub>Bán xác định 2x2 — định nghĩa dạng toàn phương và tính dương</sub> |
| | **Indefinite matrices and saddle points** · Ma trận không xác định dấu và điểm yên ngựa |
| 11 | [Indefinite matrices — negative determinant counterexample](#node-slhj7w3)<br><sub>Ma trận không xác định dấu — phản ví dụ với định thức âm</sub> |
| 12 | [Indefinite matrices — graph of quadratic function f(x, y)](#node-1v7j1yp)<br><sub>Ma trận không xác định dấu — đồ thị hàm toàn phương f(x, y)</sub> |
| 13 | [Indefinite matrices — saddle point geometry vs bowl shape](#node-zpld1i7)<br><sub>Ma trận không xác định dấu — hình học điểm yên ngựa và hình cái tô</sub> |
| | **Positive definiteness and calculus minima** · Ma trận xác định dương và cực tiểu trong giải tích |
| 14 | [Calculus minima — 2x2 positive definite case with entry 20](#node-mj6kzpl)<br><sub>Cực tiểu giải tích — trường hợp 2x2 xác định dương với số 20</sub> |
| 15 | [Calculus minima — checking eigenvalues via trace and det](#node-ks4yl2x)<br><sub>Cực tiểu giải tích — kiểm tra trị riêng qua vết và định thức</sub> |
| 16 | [Calculus minima — positive quadratic form and minimum at origin](#node-6mwd1vl)<br><sub>Cực tiểu giải tích — dạng toàn phương luôn dương và cực tiểu tại gốc</sub> |
| 17 | [Calculus minima — critical points where first derivatives vanish](#node-4o0aod5)<br><sub>Cực tiểu giải tích — điểm dừng nơi đạo hàm bậc nhất triệt tiêu</sub> |
| 18 | [Calculus minima — why second derivative test is required](#node-v7ihhjc)<br><sub>Cực tiểu giải tích — lý do cần phép thử đạo hàm bậc hai</sub> |
| 19 | [Calculus minima — positive definite second derivative matrix](#node-0j0sp6u)<br><sub>Cực tiểu giải tích — ma trận đạo hàm bậc hai xác định dương</sub> |
| 20 | [Calculus minima — bridging calculus test to linear algebra](#node-crve8xa)<br><sub>Cực tiểu giải tích — cầu nối phép thử giải tích sang đại số tuyến tính</sub> |
| | **Completing the square and elimination pivots** · Bình phương hoàn chỉnh và pivot từ phép khử |
| 21 | [Completing the square — motivation: sum of squares form](#node-fo8llgu)<br><sub>Bình phương hoàn chỉnh — động lực: dạng tổng các bình phương</sub> |
| 22 | [Completing the square — algebraic completion for 2x2 example](#node-680bvf9)<br><sub>Bình phương hoàn chỉnh — biến đổi cho ví dụ 2x2</sub> |
| 23 | [Completing the square — marginal and negative sign cases](#node-kpszu1z)<br><sub>Bình phương hoàn chỉnh — trường hợp ranh giới và dấu âm</sub> |
| 24 | [Completing the square — bowl graph and elliptical cross-sections](#node-jyr4th5)<br><sub>Bình phương hoàn chỉnh — đồ thị hình tô và thiết diện elip</sub> |
| 25 | [Completing the square — coefficients match Gaussian elimination](#node-ctzsmup)<br><sub>Bình phương hoàn chỉnh — các hệ số khớp với phép khử Gauss</sub> |
| 26 | [Completing the square — pivots as coefficients and L entry](#node-pjz5iwc)<br><sub>Bình phương hoàn chỉnh — pivot làm hệ số ngoài và phần tử của L</sub> |
| 27 | [Completing the square — positive pivots ensure strictly positive sum](#node-dr974rn)<br><sub>Bình phương hoàn chỉnh — pivot dương đảm bảo tổng luôn dương</sub> |
| | **Hessian matrix and multivariable minimization** · Ma trận Hessian và bài toán cực tiểu nhiều biến |
| 28 | [Hessian matrix — multivariable calculus test as matrix positive definiteness](#node-hm0v21z)<br><sub>Ma trận Hessian — phép thử giải tích nhiều biến là ma trận xác định dương</sub> |
| | **3x3 example and geometry of ellipsoids** · Ví dụ 3x3 và hình học của ellipsoid |
| 29 | [3x3 ellipsoid — setup of 3x3 test matrix](#node-0a5dv6b)<br><sub>Ellipsoid 3x3 — thiết lập ma trận kiểm tra 3x3</sub> |
| 30 | [3x3 ellipsoid — test 1: leading principal determinants](#node-q82zy4y)<br><sub>Ellipsoid 3x3 — phép thử 1: các định thức con chính</sub> |
| 31 | [3x3 ellipsoid — test 2: pivots from determinant ratios](#node-7ge915y)<br><sub>Ellipsoid 3x3 — phép thử 2: các pivot từ tỉ số định thức</sub> |
| 32 | [3x3 ellipsoid — test 3: eigenvalues verified by trace and det](#node-w39kf0t)<br><sub>Ellipsoid 3x3 — phép thử 3: trị riêng kiểm tra qua vết và định thức</sub> |
| 33 | [3x3 ellipsoid — test 4: quadratic form and 4D paraboloid](#node-u4c3z1p)<br><sub>Ellipsoid 3x3 — phép thử 4: dạng toàn phương và paraboloid 4 chiều</sub> |
| 34 | [3x3 ellipsoid — level surface cross-section as ellipsoid](#node-nhlca4f)<br><sub>Ellipsoid 3x3 — thiết diện mặt mức tạo thành ellipsoid</sub> |
| 35 | [3x3 ellipsoid — ellipsoid axes and equal eigenvalues](#node-ay4nlle)<br><sub>Ellipsoid 3x3 — các trục ellipsoid và các trị riêng bằng nhau</sub> |
| 36 | [3x3 ellipsoid — distinct eigenvalues and principal axes](#node-rh24k9y)<br><sub>Ellipsoid 3x3 — ba trị riêng phân biệt và các trục chính</sub> |
| 37 | [3x3 ellipsoid — spectral decomposition A = QΛQᵀ](#node-zjek8h7)<br><sub>Ellipsoid 3x3 — khai triển phổ A = QΛQᵀ</sub> |

</details>

---

<a id="node-tua6sxk"></a>

<br>

<a id="node-45nvfpx"></a>

## Positive definite tests — overview and symmetric matrices
<sub>Các phép thử xác định dương — tổng quan và ma trận đối xứng</sub>

<p align="center"><kbd><img src="assets/4qkzjqg7upf.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này ta sẽ **tiếp tục thảo luận về Positive Definite
> (Symmetric)** matrix, trong đó ta **gom lại mọi thứ** đã
> học từ đầu tới giờ: **pivot**, **determinant**,
> **eigenvector**... Và có thêm một người bạn mới đó là
> **xᵀAx (quadratic form)
>
>
>
> CHÚ Ý, POSITIVE DEFINITE là nói về SYMMETRIC thỏa
> mãn  các tính chất như mọi eigenvalue đều dương, ...
>
>
>
> Đồng nghĩa khi nói về positive definite matrix, đương
> nhiên đang nói về symmetric matrix**

<br>

<a id="node-xjk6u7h"></a>

### Positive definite tests — motivation: finding minima
<sub>Các phép thử xác định dương — động lực: bài toán tìm cực tiểu</sub>

<p align="center"><kbd><img src="assets/6nlqr3ljsx3.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ trả lời câu hỏi, khi nào thì matrix là **POSITIVE
> DEFINITE**. Rồi, việc dùng nó cho **bài toán tìm cực tiểu.**

<br>

<a id="node-03m7fa7"></a>

#### Positive definite tests — eigenvalues, determinants, and pivots
<sub>Các phép thử xác định dương — trị riêng, định thức con và pivot</sub>

<p align="center"><kbd><img src="assets/ghi30thn4gs.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì như bài trước ta đã biết **3 phép thử** cần pass để
> một matrix là **POSITIVE DEFINITE matrix**:
>
>
>
> **(CHỈ CẦN PASS MỘT TRONG SỐ CHÚNG)**
>
>
>
> i) **Mọi EIGENVALUES đều DƯƠNG** (bằng 0 thì nó thành
> singular rồi)
>
>
>
> ii) **Mọi DETERMINANTS của các sub-matrix đều DƯƠNG**
> (các submatrix là các matrix từ nhỏ đến to dần đi từ góc trái
> bên trên)
>
>
>
> ii) **Mọi PIVOT đều dương**

<br>

<a id="node-au3l6fa"></a>

##### Positive definite tests — quadratic form test
<sub>Các phép thử xác định dương — phép thử dạng toàn phương</sub>

<p align="center"><kbd><img src="assets/4ddb8nlnwt7.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ có **thêm một phép thử quan trọng** nữa đó là
>
>
>
> **4) QUADRATIC FORM xᵀAx >= 0**, và **CHỈ BẰNG 0 KHI x = 0**

**🔗 See also:** [IRLS for logistic regression — derivation (1/2): gradient and Hessian *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/433_iterative_reweighted_least_squares.md#node-7nipjyu)

<br>

<a id="node-p7koqg1"></a>

###### 2x2 semi-definite — determinant condition on matrix entry
<sub>Bán xác định 2x2 — điều kiện định thức cho phần tử ma trận</sub>

<p align="center"><kbd><img src="assets/7te3ysn5r9l.png" width="80%"></kbd></p>

> [!NOTE]
> gs: ví dụ matrix này, ta sẽ **cần điều kiện gì** cho con số này
> để **matrix P.D (positive definite)**?
>
>
>
> Thử trả lời: ta có thể **dùng điều kiện det** của matrix 2x2 **dương**
> (submatrix [2] thì đã có det dương rồi) → như vậy phải
> **lớn hơn 18**

<br>

<a id="node-2uavuwp"></a>

###### 2x2 semi-definite — borderline case and zero eigenvalue
<sub>Bán xác định 2x2 — trường hợp ranh giới và trị riêng bằng 0</sub>

<p align="center"><kbd><img src="assets/gyiaam7sj5n.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct, thế thì **với con số 18**, ta sẽ có **det = 0**, và
> ta như đang ở **RANH GIỚI** của việc Positive Definite (nhỏ
> hơn 18, det âm)
>
>
>
> Và ta gọi trạng thái ranh giới đó là **POSITIVE SEMI
> DEFINITE
>
>
>
> Eigenvalue bằng mấy?**
>
>
>
> Thử trả lời: vì det = 0 nên **một eigenvalue = 0**, từ **trace** **suy ra
> cái kia là 20**
>
> **SYMMETRIC** MATRIX CÓ EIGENVALUE **DƯƠNG**
> HOẶC **BẰNG 0**, THÌ GỌI LÀ **POSITIVE SEMI
> DEFINITE**

<br>

<a id="node-csogf0t"></a>

###### 2x2 semi-definite — non-negative pivots and elimination
<sub>Bán xác định 2x2 — pivot không âm và phép khử</sub>

<p align="center"><kbd><img src="assets/v870wjoyft9.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct, và vì eigenvalue có thể bằng 0, nên ta có tính
> chất của **Positive Semi Definite** là **eigenvalue**
> **KHÔNG ÂM**
>
>
>
> Pivot bằng mấy?
>
>
>
> Thử trả lời: 2 và 0 (có nghĩa là, sẽ chỉ có một pivot bằng 2, chứ
> nói pivot kia = 0 thì ko đúng, nhưng ý là vị trí thứ 2 trên
> đường chéo của U) 
>
>
>
> Có thể **tính ra 0** nhờ nhẩm tính việc
> elimination: Pivot đầu tiên đương nhiên = 2 (vị trí khác 0
> ở đầu cột 1). Để eliminate vị trí a21, ta trừ hàng 2 cho 3 
> lần hàng 1, để có hàng 2 là [0, 0], vậy vị trí thứ 2 trên 
> đường chéo bằng 0)  
>
>
>
> Nhưng cũng có thể l**ập luận thế nà**y:
>
>
>
> Ta đã biết dựa trên các tính chất của determinant như khi
> cộng row cho multiple của row kia thì det không đổi, hay
> switch row thì  chỉ đổi dấu của det elimination không làm
> thay đổi giá trị tuyệt đối của det, nên det U = +/- det A. Mà
> det A = 0 vì nó singular nên det U cũng bằng 0.
>
>
>
> Mà  ta cũng biết với triangular matrix det = **tích các
> component trên đường chéo** **phải có một cái =
> 0**, nên cái đầu bằng 2 (vì rõ ràng vị trí 1,1 khác ko thì 
> chính là pivot đầu tiên) rồi thì cái kia phải bằng 0.
>
>
>
> Như vậy nó **không pass pivot test** (nhắc lại để
> **positive definite thì pivot phải > 0)**
>
>
>
> ====
> Một cách khác cũng gần với cách 1, đó là ta thấy hàng
> 2 = 3 × hàng 1, tức là, nó depend hàng 1. Vậy kết luận
> ngay khi elimination, hàng 2 sẽ bị biến thành 0. ⇒ vị
> trí thứ 2 của đường chéo = 0

<br>

<a id="node-wbd1akk"></a>

###### 2x2 semi-definite — computing the quadratic form
<sub>Bán xác định 2x2 — tính dạng toàn phương</sub>

<p align="center"><kbd><img src="assets/2ogqotb9wdj.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ thử tính **xᵀAx**

<br>

<a id="node-y4e8rbz"></a>

###### 2x2 semi-definite — algebraic expansion of xᵀAx
<sub>Bán xác định 2x2 — khai triển đại số của xᵀAx</sub>

<p align="center"><kbd><img src="assets/8rnqpeiwnth.png" width="80%"></kbd></p>

<br>

<a id="node-t246e0a"></a>

###### 2x2 semi-definite — quadratic form definition and positivity
<sub>Bán xác định 2x2 — định nghĩa dạng toàn phương và tính dương</sub>

<p align="center"><kbd><img src="assets/ntdhmcjupul.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây được gọi là **QUADRATIC FORM**, tức là, mọi biểu
> thức **đều là bậc 2**. 
>
>
>
> Và nếu nó **luôn DƯƠNG với MỌI x** thì matrix **A chắc chắn
> là Positive Definite matrix**
>
> Nếu **QUADRATIC** FORM xᵀAx luôn **DƯƠNG** với **MỌI x**
> thì matrix A chắc chắn là **POSITIVE** **DEFINITE**

<br>

<a id="node-slhj7w3"></a>

###### Indefinite matrices — negative determinant counterexample
<sub>Ma trận không xác định dấu — phản ví dụ với định thức âm</sub>

<p align="center"><kbd><img src="assets/icqid154bla.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs lấy giá trị khác, ví dụ bằng 7 thay vì 18, để
> ta xét trường hợp mà matrix **chắc chắn không positive
> definite**. (bởi lẽ **det bây giờ âm**)
>
>
>
> Mục đích là ta sẽ **tìm ra một x khiến quadratic form âm**

<br>

<a id="node-1v7j1yp"></a>

###### Indefinite matrices — graph of quadratic function f(x, y)
<sub>Ma trận không xác định dấu — đồ thị hàm toàn phương f(x, y)</sub>

<p align="center"><kbd><img src="assets/zy5ivlo4yvf.png" width="80%"></kbd></p>

> [!NOTE]
> và ta sẽ **vẽ đồ thị của quadratic function** (2 biến x, y) này

<br>

<a id="node-zpld1i7"></a>

###### Indefinite matrices — saddle point geometry vs bowl shape
<sub>Ma trận không xác định dấu — hình học điểm yên ngựa và hình cái tô</sub>

<p align="center"><kbd><img src="assets/a66eq45xyw.png" width="80%"></kbd></p>

> [!NOTE]
> Và đại khái là đây là trường hợp mà ta sẽ có một **SADDLE
> POINT** - **HÌNH YÊN NGỰA** - khi function **tăng ở một số
> direction này** và **giảm ở direction khác**
>
>
>
> Bởi vì đây, như đã biết, nó không phải là Positive Definite
> **Nếu nó là Positive Definite**, ta sẽ có dạng đồ thị là **cái tô
> khi function tăng ở mọi direction.**

<br>

<a id="node-mj6kzpl"></a>

###### Calculus minima — 2x2 positive definite case with entry 20
<sub>Cực tiểu giải tích — trường hợp 2x2 xác định dương với số 20</sub>

<p align="center"><kbd><img src="assets/7spggto7b3p.png" width="80%"></kbd></p>

> [!NOTE]
> rồi, bây giờ ta sẽ thay 7 bằng **20** (> 18, để có **det > 0**), và
> xem thử ta có một Positive Definite không. Đầu tiên gs cho
> rằng **điều kiện pivot đã thỏa**, khi chắc chắn hai pivot dương.
>
>
>
> Tiếp theo ta sẽ kiểm tra **điều kiện của eigenvalue**. gs hỏi
> **làm sao ta biết chúng dương** hay không mà không cần
> tính?
>
>
>
> Thử trả lời: Vì ta có **det dương** tức là **tích các eigenvalue dương**,
> và **trace là tổng các eigenvalue cũng dương** suy ra các
> eigenvalue dương

<br>

<a id="node-ks4yl2x"></a>

###### Calculus minima — checking eigenvalues via trace and det
<sub>Cực tiểu giải tích — kiểm tra trị riêng qua vết và định thức</sub>

<p align="center"><kbd><img src="assets/vw0i8xwtvu.png" width="80%"></kbd></p>

> [!NOTE]
> gs: Correct

<br>

<a id="node-6mwd1vl"></a>

###### Calculus minima — positive quadratic form and minimum at origin
<sub>Cực tiểu giải tích — dạng toàn phương luôn dương và cực tiểu tại gốc</sub>

<p align="center"><kbd><img src="assets/kis2hwb5u7.png" width="80%"></kbd></p>

> [!NOTE]
> **và điều kiện các "sub det" dương hết cũng thỏa**, gs cho
> rằng ta sẽ expect **xᵀAx sẽ DƯƠNG VỚI MỌI X KHÁC 0**,
> VÀ **BẰNG 0 = MINIMUM TẠI X = 0**

<br>

<a id="node-4o0aod5"></a>

###### Calculus minima — critical points where first derivatives vanish
<sub>Cực tiểu giải tích — điểm dừng nơi đạo hàm bậc nhất triệt tiêu</sub>

<p align="center"><kbd><img src="assets/zjpdpfngkf.png" width="80%"></kbd></p>

> [!NOTE]
> Và đồ thị của **nó sẽ là cái tô** như nãy nói, với **min tại
> 0**, thế thì ta sẽ có **1st derivative tại đó sẽ = 0**
>
>
>
> Đã học từ 1801,1802. Đây là **CRITICAL POINT**, nơi
> mà độ dốc của tiếp tuyến của f = 0 (derivative, hoặc đúng
> hơn partial derivative ∂f/∂x, ∂f/∂y = 0)

<br>

<a id="node-v7ihhjc"></a>

###### Calculus minima — why second derivative test is required
<sub>Cực tiểu giải tích — lý do cần phép thử đạo hàm bậc hai</sub>

<p align="center"><kbd><img src="assets/y8hbiwknxge.png" width="80%"></kbd></p>

> [!NOTE]
> Tuy nhiên gs nhắc nhở rằng chỉ dựa vào 1st derivative = 0
> thì **không đủ kết luận đó là M**, vì **SADDLE POINT
> CŨNG CÓ 1ST DERIVATIVE = 0 TẠI 0**
>
>
>
> Cái này thì liên hệ với 1801, 1802 đã học, critical point có
> thể  là minimum, maximum, hoặc saddle point (1801 thì gọi
> là ko phải min cũng ko phải max, nhưng không nói về
> saddle point, 1802 mới nhắc đến saddle point)
>
>
>
> Và **2ND DERIVATIVE** MỚI **GIÚP TA BIẾT** **CÓ PHẢI
> LÀ MINIMUM HAY KHÔNG**
>
>
>
> Theo 1801, ta sẽ xác định bằng cách kiểm tra giá trị của
> function tại biên (**endpoint)** Và qua **1802 ta có SECOND
> DERIVATIVE TEST**

<br>

<a id="node-0j0sp6u"></a>

###### Calculus minima — positive definite second derivative matrix
<sub>Cực tiểu giải tích — ma trận đạo hàm bậc hai xác định dương</sub>

<p align="center"><kbd><img src="assets/q12he9hc1x.png" width="80%"></kbd></p>

> [!NOTE]
> Theo gs thì **trong calculus** ta đã biết, để biết một điểm
> function có đạt cực trị không ta sẽ **xem 1st derivative có
> bằng 0 không**. Nhưng đ**ể biết nó là minimum hay
> maximum, ta phải xét 2nd derivative**.
>
>
>
> Và nếu 2nd derivative dương, tức là **độ dốc của độ dốc**
> dương - **độ dốc của hàm số đang tăng lên**. Thì có
> nghĩa là tại đó là MINIMUM.
>
>
>
> Và **2nd derivative cũng sẽ là một matrix**, chứa các **2nd
> derivative của hàm số w.r.t các variable**. và ta sẽ xét xem 
> matrix đó có **positive definite không**

<br>

<a id="node-crve8xa"></a>

###### Calculus minima — bridging calculus test to linear algebra
<sub>Cực tiểu giải tích — cầu nối phép thử giải tích sang đại số tuyến tính</sub>

<p align="center"><kbd><img src="assets/aqa0ti2oino.png" width="80%"></kbd></p>

> [!NOTE]
> đại ý là gs liên hệ từ **calculus**, ta sẽ xác định minimum của
> hàm số bởi hai điều kiện là **tại đó**: 
>
>
>
> i) **First derivative bằng 0** (để có CRITICAL POINT)
>
>
>
> ii) **Second derivative test: f_xx dương và (fxx × fyy - fxy²) > 0**
>
>
>
> Còn **với 18.06**, điều kiện đó được chuyển thành **matrix
> 2nd derivative có tính chất POSITIVE DEFINITE**

<br>

<a id="node-fo8llgu"></a>

###### Completing the square — motivation: sum of squares form
<sub>Bình phương hoàn chỉnh — động lực: dạng tổng các bình phương</sub>

<p align="center"><kbd><img src="assets/tut3vf319sq.png" width="80%"></kbd></p>

> [!NOTE]
> gs hỏi rằng, **làm sao biết function này luôn dương**?
>
>
>
> Thế thì **nếu có thể biểu diễn hàm số này dưới dạng
> square hoặc tổng square** của nhiều cái gì đó thì ta sẽ
> trả lời được câu hỏi trên.

<br>

<a id="node-680bvf9"></a>

###### Completing the square — algebraic completion for 2x2 example
<sub>Bình phương hoàn chỉnh — biến đổi cho ví dụ 2x2</sub>

<p align="center"><kbd><img src="assets/j1l6jlmk5of.png" width="80%"></kbd></p>

> [!NOTE]
> và **sự thật** hàm số này **có thể được biểu diễn thành
> tổng của hai cái "square"** này (gs gọi là **COMPLETE
> THE SQUARE)**

<br>

<a id="node-kpszu1z"></a>

###### Completing the square — marginal and negative sign cases
<sub>Bình phương hoàn chỉnh — trường hợp ranh giới và dấu âm</sub>

<p align="center"><kbd><img src="assets/9iw4xgddj6.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì lướt lại nếu **như ta có 18y² thay vì 20** (mà hồi nãy
> nói là đây là **marginal** case) thì có thể thấy khi đó ta sẽ có
> **2(x+3y)^2 + 0y²**, **vẫn đảm bảo function luôn ko âm**.
>
>
>
> Nhưng **dưới mức đó** (cái mức mà ta xác định cho d để
> matrix [[a b][c d]] có det dương), ví dụ như 17y², thì nó sẽ
> thành ra 2(x+3y)^2 **- y²,** rõ ràng **dấu (-) không giúp đảm
> bảo function luôn không âm**

<br>

<a id="node-jyr4th5"></a>

###### Completing the square — bowl graph and elliptical cross-sections
<sub>Bình phương hoàn chỉnh — đồ thị hình tô và thiết diện elip</sub>

<p align="center"><kbd><img src="assets/dw706sj4brs.png" width="80%"></kbd></p>

> [!NOTE]
> Và sự thật ta có **đồ thị của function sẽ có dạng cái tô**,
> hướng lên trên, **đáy tô ở (0,0)** và nếu cắt cái tô bởi
> mặt phẳng z = 1 thì ta sẽ có đường elipe của equation:
> 2x² + 12xy + 20y² = 1

<br>

<a id="node-ctzsmup"></a>

###### Completing the square — coefficients match Gaussian elimination
<sub>Bình phương hoàn chỉnh — các hệ số khớp với phép khử Gauss</sub>

<p align="center"><kbd><img src="assets/bg15ruiowu.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết các con số **2,3,2** ở trong kết quả của
> "completing the square" **thật ra chính là kết qủa của
> elimination**

<br>

<a id="node-pjz5iwc"></a>

###### Completing the square — pivots as coefficients and L entry
<sub>Bình phương hoàn chỉnh — pivot làm hệ số ngoài và phần tử của L</sub>

<p align="center"><kbd><img src="assets/5yae4i9dfm2.png" width="80%"></kbd></p>

> [!NOTE]
> Hai hệ số gắn với **square term chính là 2 pivot**, và số
> **3** chính là của **L matrix** (thể hiện ở bước trừ hàng 2
> cho 3 hàng 1 để khử a22 = 6)

<br>

<a id="node-dr974rn"></a>

###### Completing the square — positive pivots ensure strictly positive sum
<sub>Bình phương hoàn chỉnh — pivot dương đảm bảo tổng luôn dương</sub>

<p align="center"><kbd><img src="assets/uw82l0792x.png" width="80%"></kbd></p>

> [!NOTE]
> Và đại khái là gs cho rằng từ đó **ta có thể thấy mọi thứ
> liên hệ với nhau**.
>
>
>
> Khi **elimination cho ta tìm ra các pivot**, và nó **cũng
> chính là các hệ số của square term** khi ta làm động tác "
> completing the square",
>
>
>
> bởi vậy **NẾU MỌI PIVOT ĐỀU DƯƠNG** thì ta sẽ có
> quadratic function với **TỔNG CÁC SQUARE CÓ HỆ  SỐ
> DƯƠNG** → QUADRATIC FUNCTION LUÔN DƯƠNG
> HOẶC  BẰNG 0 TẠI ORIGIN

<br>

<a id="node-hm0v21z"></a>

###### Hessian matrix — multivariable calculus test as matrix positive definiteness
<sub>Ma trận Hessian — phép thử giải tích nhiều biến là ma trận xác định dương</sub>

<p align="center"><kbd><img src="assets/4py8vpdhdvo.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì với 2 variable, **matrix of 2nd derivative** sẽ là matrix
> này.
>
>
>
> Và gs nói đại khái là **nếu như ta học 18.02** về bài
> minimum sẽ thấy **điều kiện để có minimum là fxx > 0, và
> fxx × fyy-fxy × fyx lớn hơn 0**.
>
>
>
> Đó **chính là điều kiện của determinant dương** để rồi ở đây
> 18.06 ta biết đó **chính là để MATRIX OF 2ND DERIVATIVE
> chất POSITIVE DEFINITE**.
>
>
>
> (có nghĩa là cùng một vấn đề, chẳng qua phát biểu theo
> 1802 là Calculus còn ở đây là theo 1806 Linear Algebra)
>
> Sau khi học 1802, quả thật có thể confirm chỗ này. Trong
> 1802, ở phần second derivative test (giúp kiểm tra xem
> critical point là Minimum/ Maximum hay Saddle point.
>
>
>
> Ta đã thấy, (trong lớp đó gs xét function 2 biến f(x,y)) ta
> sẽ tính các second partial derivative của f với x, y:
>
>
>
> Cụ thể gs gọi: 
>
>
>
> A là f_xx(x0,y0), kí hiệu khác là ∂^2f/∂x²
> (tất nhiên evaluate tại critical point x0,y0)
>
>
>
> B = f_xy(x0,y0) (và nó cũng bằng f_yx(x0,y0), hay ∂^2f/∂x∂y
>
>
>
> C = f_yy(x0,y0) hay ∂^f/∂y²
>
>
>
> Khi đó ta sẽ kết luận dựa vào các trường hợp sau:
>
>
>
> 1) Nếu AC-B² > 0, khi đó nếu A dương thì kết luận (critical
> point) là MINIMUM. Nếu A âm thì là MAXIMUM
>
>
>
> 2) Nếu AC-B² < 0, kết luận critical point là SADDLE POINT
>
>
>
> 3) Nếu AC-B² = 0: Ko kết luận được.
>
>
>
> ====
>
>
>
> Vậy có thể thấy, với ma trận đạo hàm cấp 2 (matrix of second
> partial derivative): [f_xx, f_xy; f_yx f_yy] thì AC-B² CHÍNH LÀ
> DETERMINANT CỦA NÓ 
>
>
>
> (Công thức det của matrix 2x2: [a b; c d] là ad - bc)
>
>
>
> Vậy nếu A > 0 (mà A là set của sub matrix 1x1) và  AC-B² > 0
> thì CHÍNH LÀ ĐỦ ĐỂ KẾT LUẬN MATRIX ĐẠO HÀM CẤP
> 2 LÀ MỘT **POSITIVE DEFINITE SYMMETRIC MATRIX
>
>
>
> Nói thêm, nếu A < 0, và AC-B² > 0 Hessian là NEGATIVE
> DEFINITE MATRIX, và tại critical point là Maximum**

<br>

<a id="node-0a5dv6b"></a>

###### 3x3 ellipsoid — setup of 3x3 test matrix
<sub>Ellipsoid 3x3 — thiết lập ma trận kiểm tra 3x3</sub>

<p align="center"><kbd><img src="assets/y9byn257zkb.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ xem xét matrix 3x3 này để trả lời các câu hỏi:
>
>
>
> i) Có **Positive Definite không**
>
>
>
> ii) **Quadratic form xᵀAx** của nó là gì
>
>
>
> iii) **Function có minimum tại origin không** và thậm chí là cả
> hình học của function là ntn

<br>

<a id="node-q82zy4y"></a>

###### 3x3 ellipsoid — test 1: leading principal determinants
<sub>Ellipsoid 3x3 — phép thử 1: các định thức con chính</sub>

<p align="center"><kbd><img src="assets/d9suce4q6hu.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zr4xfke80f.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ta sẽ **lần lượt xét các bài test** cho một matrix đủ
> điều kiện để là Positive Definite.
>
>
>
> Đầu tiên là các "**sub-determinant**" dễ thấy nó sẽ là 2,
> và 3 với hai matrix 1x1, 2x2. Còn với matrix 3x3 thì tính
> theo cofactor  dễ thấy sẽ là 4. Vậy **mọi det đều dương.**
>
>
>
> Chú ý là một cái này thôi cũng đã đủ kết luận matrix
> Positive Definite

<br>

<a id="node-7ge915y"></a>

###### 3x3 ellipsoid — test 2: pivots from determinant ratios
<sub>Ellipsoid 3x3 — phép thử 2: các pivot từ tỉ số định thức</sub>

<p align="center"><kbd><img src="assets/hwk9cfy7wag.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sh357809na.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là các pivot, **pivot đầu là 2**. 
>
>
>
> Pivot thứ hai sẽ là **3/2** 
>
>
>
> Vì sao? Quá trình elimination ko đổi (trị tuyệt đối) của
> det và cái matrix 2x2 sẽ trở thành matrix 2x2 của U
> (đường chéo là pivot #1 và pivot #2)
>
>
>
> Thế thì rõ ràng, det của matrix 2x2 của U cũng sẽ có det là
> 3, vậy mà det của nó (là một triangular matrix) chính  là
> tích các eigenvalue = tích các pivot, Vậy một cái bằng 2 thì
> cái kia là **det / 2 = 3/2**
>
>
>
> Tương tự như vậy, pivot thứ 3 sẽ là 4/ (pivot #1 * pivot #2)
> = **4/3
>
>
>
> Vậy là cả 3 pivot đều dương**

<br>

<a id="node-w39kf0t"></a>

###### 3x3 ellipsoid — test 3: eigenvalues verified by trace and det
<sub>Ellipsoid 3x3 — phép thử 3: trị riêng kiểm tra qua vết và định thức</sub>

<p align="center"><kbd><img src="assets/hgc1d02n1vv.png" width="80%"></kbd></p>

> [!NOTE]
> còn **eigenvalue** thì gs nói rằng ta sẽ **phải solve một
> characteristic equation bậc 3**. Ông nó**i ông nhớ giá trị là
> thế này**. Và ta có thể **bỏ qua bước giải equation** tìm
> eigenvalue, nhưng **ít nhất nên check lại trace và det** xem
> có đúng không.
>
>
>
> **Trace** phải là **tổng eigenvalue = tổng đường chéo** =
> 2+2+2 = 6 và tổng 3 eigenvalue này bằng 6 cho thấy
> đúng.
>
>
>
> **Det là 4, phải bằng tích các eigenvalue**, ta thấy cũng
> đúng.

<br>

<a id="node-u4c3z1p"></a>

###### 3x3 ellipsoid — test 4: quadratic form and 4D paraboloid
<sub>Ellipsoid 3x3 — phép thử 4: dạng toàn phương và paraboloid 4 chiều</sub>

<p align="center"><kbd><img src="assets/apu9wdo2xuj.png" width="80%"></kbd></p>

> [!NOTE]
> Và **quadratic form xᵀAx** là như thế này: Và ở đây ta
> sẽ **tin rằng nó dương** (vì gs **đang cho một Positive
> Definite matrix** mà các bài test về det của sub matrix
> đã giúp kết luận)
>
>
>
> Và sự thật nếu triển khai tính xᵀAx, và COMPLETE
> THE SQUARE ta sẽ thấy nó luôn > 0 với x khác 0
>
>
>
> Để rồi đồ thị của quadratic function f(x1,x2,x3) này
> **trong không gian 4 chiều** (3 chiều của 3 variable và
> 1 chiều của f) sẽ là một hình dạng của **Paraboloid -
> khối chảo parabol**)

<br>

<a id="node-nhlca4f"></a>

###### 3x3 ellipsoid — level surface cross-section as ellipsoid
<sub>Ellipsoid 3x3 — thiết diện mặt mức tạo thành ellipsoid</sub>

<p align="center"><kbd><img src="assets/4lbzh1dcs8a.png" width="80%"></kbd></p>

> [!NOTE]
> để rồi nếu **cắt nó tại f = 1**, thì ta sẽ có một **Ellipsoid** giống
> như **trái bóng bầu dục** (chú ý là trong bài toán 3D hồi
> nãy thì hình dạng là cái tô Paraboloid trong không gian 3
> chiều, thì ta dễ hình dung, và khi cắt nó với mặt phẳng
> f = 1, ta có **hình elipse**, còn ở đây là cái Paraboloid trong
> không gian 4 chiều)

<br>

<a id="node-ay4nlle"></a>

###### 3x3 ellipsoid — ellipsoid axes and equal eigenvalues
<sub>Ellipsoid 3x3 — các trục ellipsoid và các trị riêng bằng nhau</sub>

<p align="center"><kbd><img src="assets/ts702dl61tr.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là xem xét cái Ellipsoid này, thì nó **chính là ứng
> với một matrix mà có hai eigenvalue bằng nhau** (theo
> hai trục mà bề dài bề rộng của quả bóng bầu dục bằng
> nhau), và **eigenvalue còn lại thì có giá trị lớn hơn (ứng
> với trục dọc của quả bóng)**
>
>
>
> Còn nếu là **hình cầu (sphere)**, như quả banh thì ta có
> **Identity matrix** khi **mọi trục đều là eigenvector** với
> **eigenvalue bằng nhau hết và bằng 1**

<br>

<a id="node-rh24k9y"></a>

###### 3x3 ellipsoid — distinct eigenvalues and principal axes
<sub>Ellipsoid 3x3 — ba trị riêng phân biệt và các trục chính</sub>

<p align="center"><kbd><img src="assets/w7uf8xxyt7.png" width="80%"></kbd></p>

> [!NOTE]
> Còn với matrix này khi ta có **3 eigenvalue có giá trị khác
> nhau**, thì quả bóng này sẽ kiểu như có **một axis dài**,
> một **axis nhỏ hơn** và **axis còn lại thì nhỏ nhất**
>
>
>
> Tức là nó không giống như quả bóng bầu dục (mà bị méo)
>
>
>
> Và như đã nói, **hướng của 3 trục chính đó ứng với 3
> eigenvectors** và **độ lớn thì ứng với 3 giá trị eigenvalue**
> như đã nói

<br>

<a id="node-zjek8h7"></a>

###### 3x3 ellipsoid — spectral decomposition A = QΛQᵀ
<sub>Ellipsoid 3x3 — khai triển phổ A = QΛQᵀ</sub>

<p align="center"><kbd><img src="assets/hnboxrblo5g.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: và ta có thể phát biểu, diễn đạt ý tưởng vừa rồi
> chính là bằng factorization: **A = QΛQᵀ**
>
>
>
> Trong đó Q cho ta các eigenvectors, Λ là matrix các
> eigenvalues
>
>
>
> Và đây là matrix symmetric nên thay vì Q⁻¹ ta có thể
> dùng Qᵀ (matrix symmetric nên nó có các eigenvector
> orthonormal, thành ra S trở thành Q, và S⁻¹ chính là
> Q⁻¹ mà cũng là Qᵀ)

<br>

