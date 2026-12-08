# Lecture 21: Eigenvalues And Eigenvectors

📊 **Progress:** `38` Notes | `39` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**38 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 38 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Definition of eigenvalues and eigenvectors** · Định nghĩa eigenvalue và eigenvector |
| 1 | [Eigenvalue definition — introduction: square matrices and special vectors](#node-hekh6fn)<br><sub>Định nghĩa eigenvalue — giới thiệu: ma trận vuông và vector đặc biệt</sub> |
| 2 | [Eigenvalue definition — viewing matrix multiplication as a vector function](#node-6l061cv)<br><sub>Định nghĩa eigenvalue — coi phép nhân ma trận là hàm số biến đổi vector</sub> |
| 3 | [Eigenvalue definition — statement: ax = λx and square matrix requirement](#node-3r02crd)<br><sub>Định nghĩa eigenvalue — phát biểu: ax = λx và điều kiện ma trận vuông</sub> |
| 4 | [Eigenvalue definition — nullspace vectors correspond to eigenvalue λ = 0](#node-xbuhg48)<br><sub>Định nghĩa eigenvalue — các vector thuộc nullspace ứng với eigenvalue λ = 0</sub> |
| 5 | [Eigenvalue definition — singular matrices and geometric multiplicity of λ = 0](#node-gsgcod3)<br><sub>Định nghĩa eigenvalue — ma trận suy biến và số eigenvector ứng với λ = 0</sub> |
| 6 | [Eigenvalue definition — challenge: solving Ax = λx with two unknowns](#node-ta4khq9)<br><sub>Định nghĩa eigenvalue — thách thức: giải Ax = λx với hai biến số</sub> |
| | **Eigenvalues of projection matrices** · Eigenvalue của ma trận chiếu |
| 7 | [Projection matrix — setup: projecting vector b onto column space](#node-wrcf705)<br><sub>Ma trận chiếu — thiết lập: chiếu vector b lên không gian cột</sub> |
| 8 | [Projection matrix — vectors in the subspace have eigenvalue λ = 1](#node-q8uugka)<br><sub>Ma trận chiếu — các vector nằm trong không gian con có eigenvalue λ = 1</sub> |
| 9 | [Projection matrix — finding remaining eigenvectors outside the subspace](#node-1c5emzq)<br><sub>Ma trận chiếu — tìm các eigenvector còn lại bên ngoài không gian con</sub> |
| 10 | [Projection matrix — perpendicular vectors in nullspace have eigenvalue λ = 0](#node-0durwk8)<br><sub>Ma trận chiếu — các vector trực giao trong nullspace có eigenvalue λ = 0</sub> |
| | **Permutation matrices and trace** · Ma trận hoán vị và vết ma trận |
| 11 | [Permutation matrix — reflection across y = x and invariant line](#node-rzpb92p)<br><sub>Ma trận hoán vị — phép đối xứng qua y = x và đường thẳng bất biến</sub> |
| 12 | [Permutation matrix — eigenvectors for eigenvalues λ = 1 and λ = -1](#node-9pwpzco)<br><sub>Ma trận hoán vị — các eigenvector ứng với eigenvalue λ = 1 và λ = -1</sub> |
| 13 | [Permutation matrix — property: sum of eigenvalues equals matrix trace](#node-061q5da)<br><sub>Ma trận hoán vị — tính chất: tổng các eigenvalue bằng vết của ma trận</sub> |
| 14 | [Permutation matrix — finding the second eigenvalue using trace = 0](#node-mhl59wl)<br><sub>Ma trận hoán vị — xác định eigenvalue thứ hai nhờ vết bằng 0</sub> |
| | **Characteristic equation and eigenvector computation** · Phương trình đặc trưng và cách tìm eigenvector |
| 15 | [Characteristic equation — rewriting Ax = λx as singular system (A - λI)x = 0](#node-j52xv8w)<br><sub>Phương trình đặc trưng — viết lại Ax = λx thành hệ suy biến (A - λI)x = 0</sub> |
| 16 | [Characteristic equation — statement: det(A - λI) = 0 eliminates vector x](#node-g913na7)<br><sub>Phương trình đặc trưng — phát biểu: det(A - λI) = 0 loại bỏ vector x</sub> |
| 17 | [Characteristic equation — finding eigenvectors as nullspace basis of A - λI](#node-0zh19uh)<br><sub>Phương trình đặc trưng — tìm eigenvector bằng cơ sở nullspace của A - λI</sub> |
| 18 | [Characteristic equation — 2x2 symmetric example: orthogonal eigenvectors](#node-wxaqxge)<br><sub>Phương trình đặc trưng — ví dụ đối xứng 2x2: các eigenvector trực giao</sub> |
| 19 | [Characteristic equation — setting up det(A - λI) = 0 via trace and det](#node-pldjw5w)<br><sub>Phương trình đặc trưng — lập det(A - λI) = 0 qua vết và định thức</sub> |
| 20 | [Characteristic equation — factoring quadratic to find eigenvalues 4 and 2](#node-rhuixkz)<br><sub>Phương trình đặc trưng — phân tích đa thức bậc hai tìm eigenvalue 4 và 2</sub> |
| 21 | [Characteristic equation — setting up nullspace problems for λ = 4 and λ = 2](#node-cu150ui)<br><sub>Phương trình đặc trưng — thiết lập bài toán nullspace cho λ = 4 và λ = 2</sub> |
| 22 | [Characteristic equation — finding eigenvector 1, 1ᵀ for eigenvalue λ = 4](#node-9lb7oqk)<br><sub>Phương trình đặc trưng — tìm eigenvector 1, 1ᵀ ứng với eigenvalue λ = 4</sub> |
| 23 | [Characteristic equation — finding eigenvector -1, 1ᵀ for eigenvalue λ = 2](#node-i6yyo5m)<br><sub>Phương trình đặc trưng — tìm eigenvector -1, 1ᵀ ứng với eigenvalue λ = 2</sub> |
| | **Eigenvalues of shifted matrices A + cI** · Eigenvalue của ma trận dịch chuyển A + cI |
| 24 | [Shifted matrix A + cI — observing eigenvalues shift while eigenvectors remain fixed](#node-ero3xcs)<br><sub>Ma trận dịch chuyển A + cI — quan sát eigenvalue dịch chuyển và eigenvector giữ nguyên</sub> |
| 25 | [Shifted matrix A + cI — proof: (A + cI)x = (λ + c)x](#node-0e91uh1)<br><sub>Ma trận dịch chuyển A + cI — chứng minh: (A + cI)x = (λ + c)x</sub> |
| 26 | [Shifted matrix A + cI — warning: fallacy of adding eigenvalues for general A + B](#node-pn31vjm)<br><sub>Ma trận dịch chuyển A + cI — cảnh báo: sai lầm khi cộng eigenvalue của A + B</sub> |
| 27 | [Shifted matrix A + cI — explanation: matrices A and B have different eigenvectors](#node-bldutr8)<br><sub>Ma trận dịch chuyển A + cI — giải thích: ma trận A và B có eigenvector khác nhau</sub> |
| 28 | [Shifted matrix A + cI — conclusion: eigenvalues add only when shifting by cI](#node-qalbho2)<br><sub>Ma trận dịch chuyển A + cI — kết luận: eigenvalue chỉ cộng dồn khi dịch bằng cI</sub> |
| | **Rotation matrices and complex eigenvalues** · Ma trận quay và eigenvalue phức |
| 29 | [Rotation matrix — orthogonal 90-degree rotation matrix and orthogonality check](#node-tww78p6)<br><sub>Ma trận quay — ma trận trực giao quay 90 độ và kiểm tra tính vuông góc</sub> |
| 30 | [Rotation matrix — property: product of eigenvalues equals determinant](#node-qnm7fdh)<br><sub>Ma trận quay — tính chất: tích các eigenvalue bằng định thức</sub> |
| 31 | [Rotation matrix — paradox: no real vector keeps direction under rotation](#node-hbavz7t)<br><sub>Ma trận quay — nghịch lý: không có vector thực nào giữ nguyên phương khi quay</sub> |
| 32 | [Rotation matrix — solving det(Q - λI) = 0 yields complex eigenvalues ±i](#node-5h40uce)<br><sub>Ma trận quay — giải det(Q - λI) = 0 cho các eigenvalue phức ±i</sub> |
| 33 | [Rotation matrix — property: symmetric matrices always have real eigenvalues](#node-sjbuwf9)<br><sub>Ma trận quay — tính chất: ma trận đối xứng luôn có eigenvalue thực</sub> |
| 34 | [Rotation matrix — property: skew-symmetric matrices have pure imaginary eigenvalues](#node-1x01rp2)<br><sub>Ma trận quay — tính chất: ma trận phản đối xứng có eigenvalue thuần ảo</sub> |
| | **Triangular matrices and repeated eigenvalues** · Ma trận tam giác và eigenvalue lặp |
| 35 | [Triangular matrices — property: eigenvalues are entries on the main diagonal](#node-mw3qjhp)<br><sub>Ma trận tam giác — tính chất: các eigenvalue là phần tử trên đường chéo chính</sub> |
| 36 | [Triangular matrices — proof: determinant of triangular A - λI factors directly](#node-e2131l0)<br><sub>Ma trận tam giác — chứng minh: định thức ma trận tam giác A - λI phân tích trực tiếp</sub> |
| 37 | [Triangular matrices — finding eigenvector for repeated eigenvalue λ = 3](#node-njg5q0s)<br><sub>Ma trận tam giác — tìm eigenvector ứng với eigenvalue lặp λ = 3</sub> |
| 38 | [Triangular matrices — defective matrix: lack of second independent eigenvector](#node-fh9dei1)<br><sub>Ma trận tam giác — ma trận khiếm khuyết: thiếu eigenvector độc lập thứ hai</sub> |

</details>

---

<a id="node-aiwkaf3"></a>

**🔗 See also:** [Maximizing for α — eigenvalue decomposition setup *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/352_maximizing_the_evidence_function.md#node-nc5qxnz)

<br>

<a id="node-hekh6fn"></a>

## Eigenvalue definition — introduction: square matrices and special vectors
<sub>Định nghĩa eigenvalue — giới thiệu: ma trận vuông và vector đặc biệt</sub>

<p align="center"><kbd><img src="assets/fow45rh0tp5.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này mình **tiếp tục làm việc với square matrix**, và tìm
> hiểu về những **con số đặc biệt** gọi là **eigenvalue**, cũng như
> những **vector đặc biệt eigenvector.**

<br>

<a id="node-6l061cv"></a>

### Eigenvalue definition — viewing matrix multiplication as a vector function
<sub>Định nghĩa eigenvalue — coi phép nhân ma trận là hàm số biến đổi vector</sub>

<p align="center"><kbd><img src="assets/7236a8cftcm.png" width="80%"></kbd></p>

> [!NOTE]
> đầu tiên gs cho rằng, ta có thể **coi matrix như một
> function**, để **input vào một vector x**, **output ra một
> vector Ax**

<br>

<a id="node-3r02crd"></a>

#### Eigenvalue definition — statement: ax = λx and square matrix requirement
<sub>Định nghĩa eigenvalue — phát biểu: ax = λx và điều kiện ma trận vuông</sub>

<p align="center"><kbd><img src="assets/goktu7dy0op.png" width="80%"></kbd></p>

> [!NOTE]
> Cần nhớ là ta vẫn đang làm việc với **SQUARE** matrix,
> thành ra, x thuộc Rn và Ax cũng thuộc Rn.
>
>
>
> Thế thì đại khái là **phần lớn** những trường hợp, **input**
> vector x và **output** vector Ax sẽ **không còn cùng
> phương nhau.**
>
>
>
> Nhưng có một số vector vẫn **giữ nguyên phương** sau khi
> nhân với A, **chỉ bị scale bởi một scalar thôi**. Đó chính là
> **EIGENVECTORS** VÀ SCALAR X CHÍNH LÀ
> **EIGENVALUE**
>
>
>
> Và nên hiểu thế này, input vector x đương nhiên là thuộc
> Rn (thì mới nhân với A shape m,n được, hay hiểu theo cách
> x là vector hệ số của linear combination của A's columns
> nên đương nhiên nó phải có n components)
>
>
>
> Còn output thì vì là kết qủa của Ax, tức linear combination
> của A's columns nên đương nhiên sẽ thuộc column space
> C(A), tức subspace của Rm.
>
>
>
> Vậy x ở vai trò input thuộc Rn và ở vai trò output thuộc Rm
> thể hiện rằng n phải bằng m.
>
>
>
> Hay nói cách khác, **EIGENVECTORS VÀ EIGENVALUES
> CHỈ ÁP DỤNG VỚI SQUARE MATRIX**

<br>

<a id="node-xbuhg48"></a>

##### Eigenvalue definition — nullspace vectors correspond to eigenvalue λ = 0
<sub>Định nghĩa eigenvalue — các vector thuộc nullspace ứng với eigenvalue λ = 0</sub>

<p align="center"><kbd><img src="assets/axha4ffpnj.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng ta **đã gặp** một loại **eigenvector đặc
> biệt**, mà **eigenvalue là 0**. Để rồi khi vector đó nhân với A
> cũng luôn bằng vector đó nhân với eigenvalue.
>
>
>
> Và đó **chính là các vector trong nullspace of A: N(A)**. Thật
> vậy, mọi vector (KHÁC 0) trong nullspace đều là eigenvector
> với eigenvalue = 0. Vì **mọi vector trong nullspace đều thỏa
> Ax = 0 × x**
>
>
>
> Đương nhiên khi nói "tìm eigenvector của matrix", ta chỉ
> **tìm các vector độc lập**, chứ không kể scaled của nó.
>
>
>
> VÀ CHÚ Ý ZERO VECTOR KHÔNG PHẢI EIGENVECTOR
> DÙ A × ZERO_VECTOR = 0 × 0. VÌ VỚI EIGENVECTOR TA
> **CHỈ XÉT CÁC NON-ZERO VECTOR**

<br>

<a id="node-gsgcod3"></a>

###### Eigenvalue definition — singular matrices and geometric multiplicity of λ = 0
<sub>Định nghĩa eigenvalue — ma trận suy biến và số eigenvector ứng với λ = 0</sub>

<p align="center"><kbd><img src="assets/cl1zdvp2wpa.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó, nếu A là **square** matrix **singular**, tức là
> non-invertible, đồng nghĩa là không phải cols nào cũng là
> pivot cols, đồng nghĩa là **có free cols**, hay Ax=0 **có
> special solution**, cũng tức là **basis của nullspace không
> empty**, và cũng **chính là nullspace không phải chỉ là zero
> vector mà có các vector khác 0**
>
>
>
> Thì khi đó, matrix A sẽ "biến" các vector khác không thuộc
> nullspace thành 0. Và **0 sẽ là eigenvalue** của chúng.
>
>
>
> Như vậy, những vector trong nullspace là eigenvector ứng
> với eigenvalue = 0. Điều này cũng có nghĩa là, **số vector
> trong basis của nullspace**, hay chính là **dimension của
> nullspace** sẽ chính là số eigenvector  ứng với **eigenvalue
> bằng 0**
>
>
>
> Gs có nhắc đến **singular** có nghĩa là "biến vector khác 0
> thành 0", tiếng việt của singular là "**suy biến**" / có thể hiểu
> là biến chuyển theo hướng suy giảm, và điều này liên quan
> đến việc một không gian Rm, ví dụ với m = 3. matrix 3x2,
> hoặc  3x3 mà chỉ có 2 cột độc lập, thì khi đó những vector
> trong  nullspace sẽ bị biến thành 0, để rồi không gian input
> từ 3D (row space + nullspace) bị suy biến thành 2D (column 
> space)

<br>

<a id="node-ta4khq9"></a>

###### Eigenvalue definition — challenge: solving Ax = λx with two unknowns
<sub>Định nghĩa eigenvalue — thách thức: giải Ax = λx với hai biến số</sub>

<p align="center"><kbd><img src="assets/qx199ejml8n.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ **đi tìm mọi eigenvector và eigenvalue**. Và gs
> cảnh báo rằng ta không còn làm việc với Ax=b nữa, mà
> Ax=λx thì **cả λ và x đều là variable**. Do đó ta
> **không còn dùng elimination** được nữa

<br>

<a id="node-wrcf705"></a>

###### Projection matrix — setup: projecting vector b onto column space
<sub>Ma trận chiếu — thiết lập: chiếu vector b lên không gian cột</sub>

<p align="center"><kbd><img src="assets/mxihnnwiyop.png" width="80%"></kbd></p>

> [!NOTE]
> gs đề nghị ta sẽ thử làm việc với **Projection matrix** và
> **tìm eigenvector và eigenvalue của nó.**
>
>
>
> Nhớ rằng từ bài trước ta đã biết Projection matrix **cũng là
> square matrix**. Và nó làm nhiệm vụ là từ vector b, tạo ra,
> tính ra vector **projection của b trên column space của
> matrix**.
>
>
>
> Vậy gs hỏi là **b có phải là eigenvector của P không**?
>
>
>
> Thử trả lời: Mình nghĩ rằng nếu **muốn b thông qua P vẫn giữ
> nguyên hướng**, hay nói cách khác **Pb và b cùng
> phương** thì chỉ có thể có một khả năng là **b đã nằm trong
> cols space sẵn rồi**, khi đó cơ bản P sẽ project b trở thành
> chính nó. Khi đó ta có Pb = b, thì như vậy lúc đó b mới là
> eigenvector với eigenvalue = 1
>
>
>
> Còn nếu gs  hỏi là theo cái hình hiện tại thì có phải b là
> eigenvecctor của P không? thì câu trả lời là không, vì **Pb
> khác hướng với b**

<br>

<a id="node-q8uugka"></a>

###### Projection matrix — vectors in the subspace have eigenvalue λ = 1
<sub>Ma trận chiếu — các vector nằm trong không gian con có eigenvalue λ = 1</sub>

<p align="center"><kbd><img src="assets/3k4gn07on2l.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct, và có thế thấy **các vector x nằm trong plane** sẽ
> chính là **eigenvector** của P với **eigenvalue = 1 vì chúng sẽ
> đều bị giữ nguyên bởi P** (P là matrix project xuống plane)
> nên Px=x

<br>

<a id="node-1c5emzq"></a>

###### Projection matrix — finding remaining eigenvectors outside the subspace
<sub>Ma trận chiếu — tìm các eigenvector còn lại bên ngoài không gian con</sub>

<p align="center"><kbd><img src="assets/mc84cf2ldc.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: và như vậy ta có **cả một plane** chứa **mọi vector đều
> là eigenvector**.
>
>
>
> Gs hỏi tiếp còn eigenvector nào nữa không?

<br>

<a id="node-0durwk8"></a>

###### Projection matrix — perpendicular vectors in nullspace have eigenvalue λ = 0
<sub>Ma trận chiếu — các vector trực giao trong nullspace có eigenvalue λ = 0</sub>

<p align="center"><kbd><img src="assets/p0qjmvt2cho.png" width="80%"></kbd></p>

> [!NOTE]
> Và đó chính là **mọi vector** **VUÔNG GÓC với plane**. và ta
> đã biết đó **chính là NULLSPACE** (của cái matrix mà col
> space là cái plane). Là bởi **mọi vector vuông góc với
> plane** sẽ đều dc project **thành 0.**
>
>
>
> Px = 0 × x nên mọi vector trong nullspace sẽ đều là
> **eigenvector** với **eigenvalue = 0**

<br>

<a id="node-rzpb92p"></a>

###### Permutation matrix — reflection across y = x and invariant line
<sub>Ma trận hoán vị — phép đối xứng qua y = x và đường thẳng bất biến</sub>

<p align="center"><kbd><img src="assets/i1d34g2jrj.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho biết ta sẽ sớm có **một system để tìm** ra
> eigenvector và eigenvalue, còn bây giờ ta tiếp tục với **một
> số ví dụ đặc biệt** trước. Đó là **permutation matrix**: gs đề
> nghị chỉ ra một / một số eigenvector?
>
>
>
> Thử trả lời: Thế thì matrix này giúp permute **hoán vị** (hoán đổi vị
> trí) của matrix hay vector. Vậy **Ax sẽ có tác dụng hoán đổi
> vị trí của x**, hay Ax có vị trí được hoán đổi so với x.
>
>
>
> Vậy thì **dễ thấy mọi vector có hai component giống nhau**
> sẽ không thay đổi. Và với 2D vector thì đây là những
> **vector nằm trong đường thẳng y = x**

<br>

<a id="node-9pwpzco"></a>

###### Permutation matrix — eigenvectors for eigenvalues λ = 1 and λ = -1
<sub>Ma trận hoán vị — các eigenvector ứng với eigenvalue λ = 1 và λ = -1</sub>

<p align="center"><kbd><img src="assets/rhdryztwe7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/uwci72wpat.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Đúng vậy, ta có thể thấy hai eigenvectors với
> **eigenvalue = 1 và -1**.
>
>
>
> Hình dung cái permutation matrix này chính là phép
> **reflect qua đường thẳng y = x.**

<br>

<a id="node-061q5da"></a>

###### Permutation matrix — property: sum of eigenvalues equals matrix trace
<sub>Ma trận hoán vị — tính chất: tổng các eigenvalue bằng vết của ma trận</sub>

<p align="center"><kbd><img src="assets/abyox4o1tcr.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs nói rằng **có một sự thật** đó là: **matrix (n, n)
> sẽ có n eigenvalues**
>
>
>
> Và **tổng** các giá trị của **eigenvalues** cũng **chính là
> tổng giá trị trên đường chéo** và nó chính là **TRACE** của
> matrix mà gs sẽ nói đến sau.

<br>

<a id="node-mhl59wl"></a>

###### Permutation matrix — finding the second eigenvalue using trace = 0
<sub>Ma trận hoán vị — xác định eigenvalue thứ hai nhờ vết bằng 0</sub>

<p align="center"><kbd><img src="assets/wfdp53lue1p.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó trong trường hợp này, vì ta đã biết **trace** = 0+0 =
> 0, nên **khi biết một eigenvalue** = 1, ta **có thể biết giá trị
> của cái kia** là -1

<br>

<a id="node-j52xv8w"></a>

###### Characteristic equation — rewriting Ax = λx as singular system (A - λI)x = 0
<sub>Phương trình đặc trưng — viết lại Ax = λx thành hệ suy biến (A - λI)x = 0</sub>

<p align="center"><kbd><img src="assets/oa04bmrqvs.png" width="80%"></kbd></p>

> [!NOTE]
> ta sẽ bắt đầu tìm **quy trình để tìm egenvalue** và
> **eigenvector**. Thế thì ta có thể chuyển **λx qua bên
> trái** và để x ra ngoài, để trở thành **(A - λ𝐈)x = 0**
>
>
>
> λ phải nhân với I vì nó là scalar, **nhân với I để thành
> matrix**.
>
>
>
> Thế gs chú ý rằng **ta không quan tâm tới eigenvalue = 0**
> (mà hồi nãy đã nói, nó là eigenvalue của các eigenvector
> nằm trong nullspace của A)
>
>
>
> Mà **chủ yếu là đang tìm eigenvalue khác 0**.
>
>
>
> Thế thì do eigenvector khác zero của A nếu có sẽ là vector
> x khiến (A-λI)x=0, điều này cho thấy nó chính là
> vector khác 0, trong nullspace của (A-λI).
>
>
>
> Và như vậy, đồng nghĩa với việc tồn tại non-zero vector
> trong nullspace. Dẫn đến để điều này xảy ra ta sẽ **cần
> matrix (A - λ𝐈) có tính chất singular**, hay các cols của
> chúng không linear independence **bởi vì như vậy thì
> (A-λI)x = 0 mới có solution khác 0**.
>
>
>
> Chứ nếu nó full-rank, hay invertible thì đương nhiên như
> đã biết nullspace chỉ có duy nhất một zero vector, thì có
> nghĩa là không có non zero vector nào mà khiến (A-ld × I)x =
> 0

<br>

<a id="node-g913na7"></a>

###### Characteristic equation — statement: det(A - λI) = 0 eliminates vector x
<sub>Phương trình đặc trưng — phát biểu: det(A - λI) = 0 loại bỏ vector x</sub>

<p align="center"><kbd><img src="assets/t2ss4kkb65.png" width="80%"></kbd></p>

> [!NOTE]
> Và **SINGULAR** matrix thì ta đã biết nó sẽ có **determinant 
> = 0** 
>
>
>
> Từ đó ta **có một equation không còn x**, giúp **giải ra tìm
> eigenvalue**,. Đây gọi là **CHARACTERISTIC EQUATION
> (phương trình đặc trưng)**

<br>

<a id="node-0zh19uh"></a>

###### Characteristic equation — finding eigenvectors as nullspace basis of A - λI
<sub>Phương trình đặc trưng — tìm eigenvector bằng cơ sở nullspace của A - λI</sub>

<p align="center"><kbd><img src="assets/44kj6ht75w2.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi đã solve ra eigenvalue, ta sẽ **thay vào (A-λ𝐈)x=0**
> và **tìm nullspace của nó** (tức là tìm các special solution,
> và cũng chính là tạo nên một bộ basis).
>
>
>
> Mà cái này thì ta đã biết cách làm, đó là **dùng elimination**
> để **xác định các pivot cols** của (A-λI), từ đó có
> **free  cols**.
>
>
>
> Các **free cols sẽ ứng với free variable**. Để rồi ta sẽ chọn
> **free var = 1, các free vars còn lại = 0**, thay vào tìm pivot
> var. Thế là có một **special solutio**n, chính là **một vector
> trong basis** của nullspace.
>
>
>
> Và khi tìm ra basis của nullspace thì basis đó chính là một
> bộ  independent eigenvector với eigenvalue tương ứng tìm
> ra dc ở trên

<br>

<a id="node-wxaqxge"></a>

###### Characteristic equation — 2x2 symmetric example: orthogonal eigenvectors
<sub>Phương trình đặc trưng — ví dụ đối xứng 2x2: các eigenvector trực giao</sub>

<p align="center"><kbd><img src="assets/ez39rk9r7sb.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ này, ta sẽ **đi tìm eigenvalue** của nó. Thế thì,
> ông cho rằng, **matrix ta càng cho đặc biệt** thì **kết qủa của
> nó càng đặc biệt**. Ví dụ như ví dụ trên, matrix A có tính đối
> xứng, và ta thấy **hai eigenvector** của nó **VUÔNG GÓC
> VỚI NHAU** (ta sẽ bàn về symmetric matrix ở các bài sau)

<br>

<a id="node-pldjw5w"></a>

###### Characteristic equation — setting up det(A - λI) = 0 via trace and det
<sub>Phương trình đặc trưng — lập det(A - λI) = 0 qua vết và định thức</sub>

<p align="center"><kbd><img src="assets/wknqz8qvbe.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đầu tiên ta sẽ solve equation det (A-λI) = 0
> để tìm eigenvalues
>
>
>
> Thế thì gs chỉ ra rằng, **6** chính là **TRACE** của matrix
> (3+3) và **8** CHÍNH LÀ **DET** CỦA MATRIX

<br>

<a id="node-rhuixkz"></a>

###### Characteristic equation — factoring quadratic to find eigenvalues 4 and 2
<sub>Phương trình đặc trưng — phân tích đa thức bậc hai tìm eigenvalue 4 và 2</sub>

<p align="center"><kbd><img src="assets/678srwfc60j.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ta có thể **factorize** nó thành **tích** của: 
>
>
>
> **(λ - 4)*(λ - 2)** để equation (λ - 4)*(λ - 2) = 0  có 2 giá trị λ

<br>

<a id="node-cu150ui"></a>

###### Characteristic equation — setting up nullspace problems for λ = 4 and λ = 2
<sub>Phương trình đặc trưng — thiết lập bài toán nullspace cho λ = 4 và λ = 2</sub>

<p align="center"><kbd><img src="assets/udvzutlov1q.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó, lần lượt ta sẽ **tìm nullspace** của matrix
> (**A** - **4 × I)**,  ta sẽ có **eigenvectors** ứng với
> **eigenvalue = 4**
>
>
>
> Và tìm **nullspace của matrix (A - 2 × I)**, ta sẽ có
> **eigenvectors** ứng với **eigenvalue = 2** 
>
>
>
> Gs: Vậy  có thể thấy A - 4 × I là matrix như thế
> nào?

<br>

<a id="node-9lb7oqk"></a>

###### Characteristic equation — finding eigenvector [1, 1]ᵀ for eigenvalue λ = 4
<sub>Phương trình đặc trưng — tìm eigenvector [1, 1]ᵀ ứng với eigenvalue λ = 4</sub>

<p align="center"><kbd><img src="assets/yqpqmbep7yi.png" width="80%"></kbd></p>

> [!NOTE]
> Trả lời: Đó là nó **singular**, có nghĩa ta sẽ hiểu rằng gs
> nhấn mạnh rằng **A có thể không singular**, nhưng **A -
> 4 × I** phải  singular để rồi **nullspace của nó khác zero**, và
> sẽ chứa các eigenvectors tương ứng với eigenvalue = 4
>
>
>
> Và có thể **dễ thấy một vector** trong nullspace là **[1 1]** vì
> **components** của nó giúp **combine hai columns thành zero**.
>
>
>
> Và ta cũng có thể **kết luận luôn**, đó **chính là basis** của
> nullspace. (vì matrix có **2 cols**, **một cols là pivot cols**, **một**
> cols là **free cols**, ứng với **một vector trong basis**, hay,
> dimension của nullspace = 1 nên **basis của N(A) chỉ có 1
> vector** nên khi đã xác định được (1 1) là một vector trong
> nullspace thì chốt luôn nó chính là basis)
>
>
>
> Vậy x1 = [1, 1]ᵀ là một eigenvector ứng với eigenvalue = 4.
> Đương nhiên mọi scaled version của x1, hay mọi vector trên
> line đi qua x1 đều là eigenvector ứng với eigenvalue = 4

<br>

<a id="node-i6yyo5m"></a>

###### Characteristic equation — finding eigenvector [-1, 1]ᵀ for eigenvalue λ = 2
<sub>Phương trình đặc trưng — tìm eigenvector [-1, 1]ᵀ ứng với eigenvalue λ = 2</sub>

<p align="center"><kbd><img src="assets/cri5ti4h3mt.png" width="80%"></kbd></p>

> [!NOTE]
> Còn với λ = 2, ta có A - 2 × I là vầy. Và đương nhiên nó
> **cũng** **singular**, và ta có thể **nhìn ra một vector của
> nullspace là [-1, 1]** (đương nhiên cũng là một basis vì
> dim của nullspace cũng bằng 1)
>
>
>
> Nhưng gs cho rằng ta có thể hiểu là nếu không nhìn thấy
> ngay vector nullspace thì chỉ việc làm theo phương pháp
> chuẩn để tìm nullspace bắt đầu bằng việc elimination, để
> tìm ra pivot + free cols, từ đó chọn 1 cho free var và tính
> ra pivot var → từ đó có special solution cũng là 1 vector
> trong basis của nullspace

<br>

<a id="node-ero3xcs"></a>

###### Shifted matrix A + cI — observing eigenvalues shift while eigenvectors remain fixed
<sub>Ma trận dịch chuyển A + cI — quan sát eigenvalue dịch chuyển và eigenvector giữ nguyên</sub>

<p align="center"><kbd><img src="assets/hl20742wl3p.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs đề nghị ta nhận xét thế này: matrix [0 1; 1 0]
> so với A [3 1; 1 3] **chỉ là cộng thêm 3 × I**
>
>
>
> Và ta thấy hai **eigen-values của nó cũng tăng lên 3**. Còn
> **eigenvector thì giữ nguyên**

<br>

<a id="node-0e91uh1"></a>

###### Shifted matrix A + cI — proof: (A + cI)x = (λ + c)x
<sub>Ma trận dịch chuyển A + cI — chứng minh: (A + cI)x = (λ + c)x</sub>

<p align="center"><kbd><img src="assets/0kqusx32yw1.png" width="80%"></kbd></p>

> [!NOTE]
> Và nhận xét trên sẽ có thể **giải thích rất dễ dàng** như
> sau, nếu **x là eigenvector của A** với **eigenvalue** là **λ** thì:
>
>
>
> A**x** = λ***x**
>
>
>
> thì khi đó (A + 3 × I)x = Ax + 3Ix = λx + 3x = (λ + 3)x
>
>
>
> Như vậy, **(A + 3I)x = (λ + 3)x** nên **x CŨNG là eigenvector
> của (A + 3 × I)** và **eigenvalue sẽ là  λ + 3**

<br>

<a id="node-pn31vjm"></a>

###### Shifted matrix A + cI — warning: fallacy of adding eigenvalues for general A + B
<sub>Ma trận dịch chuyển A + cI — cảnh báo: sai lầm khi cộng eigenvalue của A + B</sub>

<p align="center"><kbd><img src="assets/ht5httubzd5.png" width="80%"></kbd></p>

> [!NOTE]
> Gs đề nghị ta suy nghĩ thử: Giả sửa cho **λ là
> eigenvalue của A và B** là có **eigenvalues** là **α** thì
> **eigenvalue của A + B là gì.**
>
>
>
> Hay gs hỏi giả sử tôi lập luận thế này, vì **Ax = λx** và
> **Bx = α*x** nên cộng hai vế của hai equation lại ta có
> **(A+B)x = (λ+α)x** từ đó suy ra eigenvalue của A+B là
> λ+α được không? **Lập luận này sai chỗ nào**.
>
>
>
> Thử trả lời: Có thể thấy nó **sai ở chỗ x không giống nhau**.
> Tức là x trong Ax = λx - là eigenvector của A ứng với
> eigenvalue λ. Còn Bx = α*x sẽ là eigenvector của B có
> eigenvalue là α. Vậy thì **x không phải là một để mà
> cộng hai vế** rồi đặt A+B trong ngoặc như vậy

<br>

<a id="node-bldutr8"></a>

###### Shifted matrix A + cI — explanation: matrices A and B have different eigenvectors
<sub>Ma trận dịch chuyển A + cI — giải thích: ma trận A và B có eigenvector khác nhau</sub>

<p align="center"><kbd><img src="assets/w22ifxd3t7.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Chính xác, ta **không có lí do nào để cho rằng
> x - eigenvector của A sẽ cũng là của B**

<br>

<a id="node-qalbho2"></a>

###### Shifted matrix A + cI — conclusion: eigenvalues add only when shifting by cI
<sub>Ma trận dịch chuyển A + cI — kết luận: eigenvalue chỉ cộng dồn khi dịch bằng cI</sub>

<p align="center"><kbd><img src="assets/k1s5h25yji.png" width="80%"></kbd></p>

> [!NOTE]
> Nên phải ghi là **By = α*y** và cộng hai vế của hai
> equation lại **chẳng giúp ta rút ra được gì**. Do đó việc
> **biết eigenvalue của A, B không giúp tính eigenvalue
> của A+B hay A × B**
>
>
>
> Do đó **chỉ khi B là α*I thì khi đó A+B = A+α*I** thì như
> hồi nãy ta sẽ **biết matrix này có eigenvalue là
> eigenvalue của A cộng thêm α.**

<br>

<a id="node-tww78p6"></a>

###### Rotation matrix — orthogonal 90-degree rotation matrix and orthogonality check
<sub>Ma trận quay — ma trận trực giao quay 90 độ và kiểm tra tính vuông góc</sub>

<p align="center"><kbd><img src="assets/6abuycstgfp.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs làm việc với **Rotation** matrix, là một **orthogonal**
> matrix (**square** matrix có **orthonormal** cols)
>
>
>
> Và matrix này sẽ **xoay vector x thành 90 độ**: Qx
>
>
>
> Hình dung vector x = [1 0]ᵀ thì Qx sẽ là [0 1], đúng là
> nó xoay 90 độ. 
>
>
>
> ví dụ x = [1 1] (góc 45 độ) thì Qx sẽ là [-1, 1],
> đúng là xoay 90 độ. 
>
>
>
> và cũng có thể **chứng minh là cho x = [x1 x2]** thì 
>
>
>
> Qx =  x1[0 1]ᵀ+x2*[-1 0]ᵀ **= [-x2 x1]ᵀ**
>
>
>
> Tính **dot product của (Qx)ᵀx** = -x2x1 + x1x2 = 0
> → **Qx vuông góc với x**

<br>

<a id="node-qnm7fdh"></a>

###### Rotation matrix — property: product of eigenvalues equals determinant
<sub>Ma trận quay — tính chất: tích các eigenvalue bằng định thức</sub>

<p align="center"><kbd><img src="assets/dn9hfv2u2ye.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho **biết thêm một sự thật** nữa bên cạnh **tổng
> eigenvalue chính là trace** thì ta còn có **tích của chúng
> chính là determinant**. Và hồi nãy ta đã thấy ví dụ có
> λ là 2,4, det matrix là 8

<br>

<a id="node-hbavz7t"></a>

###### Rotation matrix — paradox: no real vector keeps direction under rotation
<sub>Ma trận quay — nghịch lý: không có vector thực nào giữ nguyên phương khi quay</sub>

<p align="center"><kbd><img src="assets/l032o08x31.png" width="80%"></kbd></p>

> [!NOTE]
> gs mào đầu bằng việc nói rằng ta đang **gặp rắc rối với Q**.
> Bởi lẽ **Q là matrix "giúp" rotate một vector góc 90 độ.**
> Thế thì điều này có vẻ sẽ khiến **khó mà có eigenvector**
> nào bởi theo định nghĩa, **eigenvector giữ nguyên hướng
> khi nhân với Q**.
>
>
>
> Hơn nữa nhìn vào **trace** = 0, cho **thấy eigenvalue phải 
> một âm một dương**. Thế mà **tích của chúng lại bằng 
> det và = 1 (0 × 0-(-1)*1))**

<br>

<a id="node-5h40uce"></a>

###### Rotation matrix — solving det(Q - λI) = 0 yields complex eigenvalues ±i
<sub>Ma trận quay — giải det(Q - λI) = 0 cho các eigenvalue phức ±i</sub>

<p align="center"><kbd><img src="assets/1qw1a2pnmiji.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta cứ đi **tìm eigenvector** theo **quy trình đã
> biết** đó là giải **characteristic equation:** **det(Q-λ𝐈) =
> 0** và ta có **λ**2 + 1 = 0**. Và equation này có 2 nghiệm
> **PHỨC** (**COMPLEX**  NUMBER)
>
>
>
> Và gs cho biết **matrix Q** dù là có **giá trị thực** nhưng
> **eigenvalue** của nó có **giá trị phức**. Vẫn thõa mãn: λ1 + λ2 = 0 và λ1*λ2 = 1

<br>

<a id="node-sjbuwf9"></a>

###### Rotation matrix — property: symmetric matrices always have real eigenvalues
<sub>Ma trận quay — tính chất: ma trận đối xứng luôn có eigenvalue thực</sub>

<p align="center"><kbd><img src="assets/xgk28mqg4j.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái gs nói rằng đây là ví dụ để nói về hai "thái cực"
> khi thái cực thứ nhất là **SYMMETRIC** matrix, thì ta sẽ
> có **CÁC EIGENVALUES ĐỀU LÀ SỐ THỰC.**
>
> SYMMETRIC matrix, thì ta sẽ có các  EIGENVALUES
> ĐỀU LÀ SỐ THỰC
>
>
>
> (Qua bài về symmetric matrix ta sẽ chứng minh)

<br>

<a id="node-1x01rp2"></a>

###### Rotation matrix — property: skew-symmetric matrices have pure imaginary eigenvalues
<sub>Ma trận quay — tính chất: ma trận phản đối xứng có eigenvalue thuần ảo</sub>

<p align="center"><kbd><img src="assets/33u9o626iho.png" width="80%"></kbd></p>

> [!NOTE]
> Và ở thái cực còn lại khi ta có ở đây gọi là
> **ANTI-SYMMETRIC MATRIX** thì ta sẽ có  **MỌI
> EIGENVALUE ĐỀU SỐ PHỨC**
>
> ANTI-SYMMETRIC MATRIX thì ta sẽ có các
> EIGENVALUE ĐỀU SỐ PHỨC

<br>

<a id="node-mw3qjhp"></a>

###### Triangular matrices — property: eigenvalues are entries on the main diagonal
<sub>Ma trận tam giác — tính chất: các eigenvalue là phần tử trên đường chéo chính</sub>

<p align="center"><kbd><img src="assets/spfgd0gohn.png" width="80%"></kbd></p>

> [!NOTE]
> Gs dùng ví dụ này để nói về eigenvector / eigenvalue của
> **TRIANGULAR** MATRIX.
>
>
>
> Và ông cho biết, với matrix **TRIANGULAR**, eigenvalue
> **CHÍNH LÀ NẰM TRÊN ĐƯỜNG CHÉO, tức là, chúng cũng
> chính là các Pivot**

<br>

<a id="node-e2131l0"></a>

###### Triangular matrices — proof: determinant of triangular A - λI factors directly
<sub>Ma trận tam giác — chứng minh: định thức ma trận tam giác A - λI phân tích trực tiếp</sub>

<p align="center"><kbd><img src="assets/s2ip9bci49.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể chứng minh điều này điều này. Thiết lập
> characteristic equation **det(A-λ𝐈) = 0**
>
>
>
> Ta đã biết với **TRIANGULAR** MATRIX THÌ DET NÓ
> LÀ **TÍCH CÁC PIVOT - CÁC COMPONENT TRÊN
> DIAGONAL**.
>
>
>
> Nên giải equation **det(A-λ𝐈)** = 0 trở thành phương
> trình **tích của các ("component trên đường chéo" - λ)
> = 0 từ đó giải ra λ đúng là các giá trị trên đường
> chéo của A**

<br>

<a id="node-njg5q0s"></a>

###### Triangular matrices — finding eigenvector for repeated eigenvalue λ = 3
<sub>Ma trận tam giác — tìm eigenvector ứng với eigenvalue lặp λ = 3</sub>

<p align="center"><kbd><img src="assets/vihhx56j3sc.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì với **eigenvalue** thì **KHÔNG CÓ VẤN ĐỀ GÌ**, nhìn
> **đường** **chéo** là biết ngay (ý là đang nói các triangular
> matrix)
>
>
>
> Nhưng **vấn đề là** khi có **λ**, **giải tìm ra eigenvector**.
>
>
>
> Thế λ vào A - λI ta có matrix này, gs hỏi
> matrix này có đặc điểm gì?
>
>
>
> → cols 1 là free col. col 2 là pivot. nên x1 là free var, x2 là
> pivot var. Chọn x1 = 1, thế vào: 0 × 0 + x2 × 1 = 0 ⇒ x2 = 0
> và special solution là [1 0]ᵀ cũng là basis của nullspace

<br>

<a id="node-fh9dei1"></a>

###### Triangular matrices — defective matrix: lack of second independent eigenvector
<sub>Ma trận tam giác — ma trận khiếm khuyết: thiếu eigenvector độc lập thứ hai</sub>

<p align="center"><kbd><img src="assets/fc2bgftvvqj.png" width="80%"></kbd></p>

> [!NOTE]
> gs đúng vậy, **eigenvector thứ nhất là x1 = [1 0]** và nó ứng
> với **eigenvalue thứ nhất = 3**. Và đương nhiên mọi vector
> trên line của [1 0] đều là eigenvector ứng với eigenvalue
> thứ nhất này,
>
>
>
> Thế thì với eigenvalue thứ 2, **cũng là 3**, và do vậy
> eigenvector thứ hai **x2** **cũng là (1, 0).**
>
>
>
> Thì do đó, với các trường hợp mà ta có **CÁC EIGENVALUE
> LẶP LẠI** (**REPEAT EIGENVALUE)**
>
>
>
> (mà ở đây gs dùng một ví dụ với triangular matrix vì với
> dạng matrix này ta sẽ dễ thấy eigenvalue ví nó chính là giá
> trị trên đường chéo, nhưng không phải là chỉ có triangular
> matrix mới bị vậy)
>
>
>
> THÌ **TUY CÓ 2 EIGENVALUE**  NHƯNG **KHÔNG CÓ
> HAI EIGENVECTOR ĐỘC LẬP.**  Và đây sẽ là tiền đề để
> nói về bài sau

<br>

