# Lecture 32: Quiz 3 Review

📊 **Progress:** `35` Notes | `38` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**36 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 36 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Quiz 3 review overview** · Tổng quan ôn tập kiểm tra 3 |
| 1 | [Review overview — topics covered for Quiz 3](#node-pv5tt1s)<br><sub>Tổng quan ôn tập — các chủ đề ôn tập kiểm tra 3</sub> |
| | **Linear differential equations du/dt = Au** · Phương trình vi phân tuyến tính du/dt = Au |
| 2 | [du/dt = Au — problem statement](#node-byxli8z)<br><sub>du/dt = Au — đặt bài toán</sub> |
| 3 | [du/dt = Au — form of the general solution](#node-bh72n2j)<br><sub>du/dt = Au — dạng nghiệm tổng quát</sub> |
| 4 | [du/dt = Au — checking singularity of matrix A](#node-d9krz69)<br><sub>du/dt = Au — kiểm tra tính suy biến của ma trận A</sub> |
| 5 | [du/dt = Au — zero eigenvalue from nullspace](#node-jbnr5vv)<br><sub>du/dt = Au — giá trị riêng 0 từ không gian hạt nhân</sub> |
| 6 | [du/dt = Au — characteristic equation setup](#node-gt8pn84)<br><sub>du/dt = Au — thiết lập phương trình đặc trưng</sub> |
| 7 | [du/dt = Au — computing eigenvalues](#node-crab8ov)<br><sub>du/dt = Au — tính các giá trị riêng</sub> |
| 8 | [du/dt = Au — stability analysis with imaginary eigenvalues](#node-3cilycu)<br><sub>du/dt = Au — phân tích độ ổn định với giá trị riêng thuần ảo</sub> |
| 9 | [du/dt = Au — period of oscillation and normal matrices](#node-w47ou86)<br><sub>du/dt = Au — chu kỳ dao động và ma trận chuẩn tắc</sub> |
| 10 | [du/dt = Au — normal matrix families with orthogonal eigenvectors](#node-nqo4v8j)<br><sub>du/dt = Au — các họ ma trận chuẩn tắc có vector riêng trực giao</sub> |
| 11 | [du/dt = Au — summary of three special matrix families](#node-odi2stb)<br><sub>du/dt = Au — tóm tắt ba họ ma trận đặc biệt</sub> |
| 12 | [du/dt = Au — matrix exponential e^(At) as solution](#node-6wf7d6p)<br><sub>du/dt = Au — hàm mũ ma trận e^(At) dưới dạng nghiệm</sub> |
| | **Matrix properties from eigenvalues and eigenvectors** · Tính chất ma trận từ giá trị riêng và vector riêng |
| 13 | [Matrix properties — diagonalizability condition](#node-e5dllgp)<br><sub>Tính chất ma trận — điều kiện chéo hóa được</sub> |
| 14 | [Matrix properties — independence of eigenvectors via elimination](#node-5tamxuo)<br><sub>Tính chất ma trận — tính độc lập của vector riêng qua khử Gauss</sub> |
| 15 | [Matrix properties — diagonalizability confirmed by orthogonality](#node-48e3tkj)<br><sub>Tính chất ma trận — khẳng định chéo hóa được từ tính trực giao</sub> |
| 16 | [Matrix properties — condition on c for symmetry](#node-7drpopu)<br><sub>Tính chất ma trận — điều kiện của c để ma trận đối xứng</sub> |
| 17 | [Matrix properties — real eigenvalues and orthogonal eigenvectors](#node-eod0diq)<br><sub>Tính chất ma trận — giá trị riêng thực và vector riêng trực giao</sub> |
| 18 | [Matrix properties — condition on c for positive definiteness](#node-w71lmbl)<br><sub>Tính chất ma trận — điều kiện của c để xác định dương</sub> |
| 19 | [Matrix properties — confirmation of positive semidefiniteness](#node-0gbydcu)<br><sub>Tính chất ma trận — xác nhận tính nửa xác định dương</sub> |
| 20 | [Matrix properties — checking condition for Markov matrix](#node-0xmvdtv)<br><sub>Tính chất ma trận — kiểm tra điều kiện ma trận Markov</sub> |
| 21 | [Matrix properties — markov matrix requirements](#node-qgkuo4y)<br><sub>Tính chất ma trận — các yêu cầu của ma trận Markov</sub> |
| 22 | [Matrix properties — condition on c for A/2 to be projection](#node-p1cxqlu)<br><sub>Tính chất ma trận — điều kiện của c để A/2 là ma trận chiếu</sub> |
| | **Singular value decomposition (SVD)** · Phân tích giá trị suy biến (SVD) |
| 23 | [SVD — definition and factorization A = UΣVᵀ](#node-e5fdx0v)<br><sub>SVD — định nghĩa và phân tích A = UΣVᵀ</sub> |
| 24 | [SVD — connection between SVD and AᵀA diagonalization](#node-cdvpdjs)<br><sub>SVD — mối liên hệ giữa SVD và chéo hóa AᵀA</sub> |
| 25 | [SVD — computing singular values from eigenvalues of AᵀA](#node-t068nx6)<br><sub>SVD — tính các giá trị suy biến từ giá trị riêng của AᵀA</sub> |
| 26 | [SVD — determining signs of U via AV = UΣ](#node-umse8ys)<br><sub>SVD — xác định dấu của U qua AV = UΣ</sub> |
| 27 | [SVD — invertibility from non-zero singular values](#node-chel703)<br><sub>SVD — tính khả nghịch từ các giá trị suy biến khác không</sub> |
| 28 | [SVD — non-negativity requirement for singular values](#node-2s6xp1z)<br><sub>SVD — yêu cầu không âm của các giá trị suy biến</sub> |
| 29 | [SVD — nullspace identification when singular value is zero](#node-72xgjll)<br><sub>SVD — xác định không gian hạt nhân khi có giá trị suy biến bằng 0</sub> |
| 30 | [SVD — confirmation of nullspace vector v2](#node-2qkwawz)<br><sub>SVD — xác nhận vector không gian hạt nhân v2</sub> |
| | **Symmetric orthogonal matrices** · Ma trận đối xứng trực giao |
| 31 | [Symmetric orthogonal matrices — eigenvalues must be ±1](#node-p26exdy)<br><sub>Ma trận đối xứng trực giao — giá trị riêng phải bằng ±1</sub> |
| 32 | [Symmetric orthogonal matrices — definiteness and diagonalizability](#node-fwp39kn)<br><sub>Ma trận đối xứng trực giao — tính xác định và khả năng chéo hóa</sub> |
| 33 | [Symmetric orthogonal matrices — non-singularity check](#node-5hsnv93)<br><sub>Ma trận đối xứng trực giao — kiểm tra tính không suy biến</sub> |
| 34 | [Symmetric orthogonal matrices — problem: is 1/2(A+I) a projection?](#node-tg0j6c1)<br><sub>Ma trận đối xứng trực giao — bài toán: 1/2(A+I) có phải ma trận chiếu?</sub> |
| 35 | [Symmetric orthogonal matrices — method 1: algebraic properties P² = P and P = Pᵀ](#node-p3i6h08)<br><sub>Ma trận đối xứng trực giao — cách 1: tính chất đại số P² = P và P = Pᵀ</sub> |
| 36 | [Symmetric orthogonal matrices — method 2: eigenvalues are 0 and 1](#node-io8o5sr)<br><sub>Ma trận đối xứng trực giao — cách 2: giá trị riêng bằng 0 và 1</sub> |

</details>

---

<a id="node-dzqj7ga"></a>

<br>

<a id="node-pv5tt1s"></a>

## Review overview — topics covered for Quiz 3
<sub>Tổng quan ôn tập — các chủ đề ôn tập kiểm tra 3</sub>

<p align="center"><kbd><img src="assets/wvcjz32snx9.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói qua một số thứ mà ta sẽ ôn lại trong bài này:
>
>
>
> i) với eigenvector và eigenvalues, gs nhắc lại rằng ta đã
> biết cách tìm chúng, thông qua việc solve characteristic
> equation A - λI = 0. Tuy nhiên cũng có khi ta dùng
> một số shortcut để tìm nhanh hơn. 
>
>
>
> ii) bài này ta cũng sẽ ôn lại việc áp dụng eigenvector
> và eigenvalue để giải phương trình vi phân
>
>
>
> iii) và ta sẽ làm việc với symmetric matrix, có tính chất
> là các eigenvalue đều real, và luôn có đủ các eigenvector
> độc lập, để rồi ta luôn có thể chọn các eigenvector orthogonal
> để rồi ta có S = Q, và A = SLambdaS⁻¹ = QLambdaQᵀ
>
>
>
> iv) Sau đó ta sẽ bàn về Positive definite (symmetric) matrix
>
>
>
> v) Và Similar matrices, ta có các similar matrices có cùng 
> eigenvalues
>
>
>
> vi) SVD

<br>

<a id="node-byxli8z"></a>

### du/dt = Au — problem statement
<sub>du/dt = Au — đặt bài toán</sub>

<p align="center"><kbd><img src="assets/2l3vaakd55a.png" width="80%"></kbd></p>

> [!NOTE]
> đầu tiên ta sẽ giải differential
> equation này

<br>

<a id="node-bh72n2j"></a>

#### du/dt = Au — form of the general solution
<sub>du/dt = Au — dạng nghiệm tổng quát</sub>

<p align="center"><kbd><img src="assets/fibxd7sxwre.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì gs đề nghị trước tiên hãy viết general solution của
> nó như này. Bài trước, gs đã cho thấy bước chứng minh tại
> sao đây là các special solution bằng cách thế nó, ví dụ
> special solution thứ nhất (e^λ1t)*x, vào equation,  và
> tính du/dt để cho ra kết quả là λ_1 × x1 = Ax1, và điều
> này đúng vì x1 và λ_1 là eigenvector và eigenvalue
> tương ứng của A
>
>
>
> Như vậy thì ta cần tìm eigenvectors x1,..eigenvalues và dùng
> u(0) để tìm c1, c2...

<br>

<a id="node-d9krz69"></a>

##### du/dt = Au — checking singularity of matrix A
<sub>du/dt = Au — kiểm tra tính suy biến của ma trận A</sub>

<p align="center"><kbd><img src="assets/a8r0i9lafs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zhrxgsyo54d.png" width="80%"></kbd></p>

> [!NOTE]
> gs: có thể thấy gì ở matrix này, nó có singular?
>
>
>
> Thử trả lời: có thể nhẩm thấy det của A theo cofactor
> formula là 0, nên A là SINGULAR matrix

<br>

<a id="node-jbnr5vv"></a>

###### du/dt = Au — zero eigenvalue from nullspace
<sub>du/dt = Au — giá trị riêng 0 từ không gian hạt nhân</sub>

<p align="center"><kbd><img src="assets/cakflbsq8uj.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct, ta có thể tính det hoặc nhìn thấy rằng row_3 =−1 × row_1 để nhận định các rows và cả columns ko
> independent → **Singular**
>
>
>
> Từ đó (ít nhất) một eigenvalue = 0. Đó là eigenvalue ứng
> với vector trong nullspace, vì sao matrix singular thì suy ra
> có eigenvalue = 0? Là bởi singular có nghĩa là tồn tại
> vector khác 0 BỊ MATRIX A hoặc Aᵀ BIẾN THÀNH 0: Ax =
> 0 hoặc Aᵀy = 0. và vì A square nên trong case này cả row
> lẫn column **ĐỀU KHÔNG INDEPENDENT**, nên tồn tại cả x
> trong Rn bị biến thành 0, đó là solution của Ax = 0 hay
> vector trong nullspace và tồn tại cả y trong Rn bị Aᵀ biến
> thành 0, nó là solution của Aᵀy = 0, hay vector trong left
> nullspace.
>
>
>
> Vậy các vector khác 0 trong nullspace đó chính là
> **eigenvector với eigenvalue = 0**
>
> Suy niệm một chút về vấn đề SINGULAR: Giả sử ta có matrix A 3x2, với 2
> INDEPENDENT COLUMNS.
>
>
>
> Ở đây thử suy niệm sâu hơn về việc **tại sao matrix này Singular**.
>
>
>
> Thế thì ta có **2 columns independent**, chúng là **hai vector trong R³** (đơn giản vì
> matrix có 3 hàng), vậy thì chúng **span một 2D plane trong R³**, và đây **chính là
> column space của matrix A**. Và nếu liên hệ định lý về **dimension của 4 foundational**
> subspace, thì ta nhớ **tổng dimension của columns space C(A) và the left nullspace,
> hay nullspace của Aᵀ sẽ bằng m, trong ví dụ này là 3**, tức là hai subspaceC(A) và
> N(Aᵀ) sẽ **hợp lại thành R³**, và trong đó **C(A) orthogonal với N(Aᵀ)**
>
>
>
> Vậy **việc C(A) là một 2D plane**, cho ta chắc chắn rằng left nullspace không chỉ có
> zero, mà có một vector (độc lập), hay, nó **span một line trong R³**, cụ thể hơn, nó
> c**hính là cái line vuông góc với C(A) plane tại zero**. Và zero là điểm duy nhất nằm
> trong cả C(A) và N(Aᵀ).
>
>
>
> Thế thì, **vector khác 0 trong left nullspace** là vector gì? Nó **chính là vector BỊ
> MATRIX Aᵀ SUY BIẾN THÀNH ZERO**: Nói cách khác, nó **chính là solution của Aᵀy =
> 0**. Và ta sẽ hiểu ra rằng, một vector trong R³, là **không gian 3 chiều**, bị **suy biến
> thành một plane**− là C(A), vì vì mọi vector trong N(Aᵀ) - thứ làm nên chiều không gian thứ 3 của R³ đã
> bị biến thành 0 qua Aᵀy = 0
>
>
>
> Nói qua các rows của matrix A, như đã nói, có 3 rows, 2 columns, nên **3 rows** là **3
> vectors trong R²**. Thế mà **chỉ có 2 pivot** (**2 independent columns** nói trên) nên
> cũng sẽ chỉ **có 2 independent rows** (quá trình elimination sẽ chỉ ra rows nào là
> independent, và biến cái dependent rows thành zero). Thế thì, chính vì **có một row
> dependent**, đồng nghĩa với việc **có thể tìm ra một bộ coefficient để tạo linear
> combination giữa hai independent rows** cho ra cái dependent rows, và bằng việc
> chuyển vế, ta cũng **sẽ có một bộ 3 coefficients các rows để cho ra 0**. Và đây **chính
> là một vector trong R³ bị matrix Aᵀ biến thành zero**, hay nói cách  khác, nó **chính là
> một vector khác 0 của the left nullspace nói trên**.
>
>
>
> Vậy thì, ở đây ta có liên hệ thứ nhất: **Chính cái row bị thừa** (dependent row) đã **tạo
> nên một linear combination giữa 3 rows cho ra 0**, từ đó **tạo nên một non-zero vector
> trong R³ bị map thành 0**. Dẫn đến c**ác vector khác 0 trong left nullspace - subspace
> của R³ đều bị map thành 0**: Aᵀy = 0, **chỉ còn lại các vector trong column space là
> được map với vector khác 0 trong rowspace.**
>
>
>
> Như vậy, thông qua Aᵀ:
>
>
>
> Input y **trong R³**, qua Aᵀ, output Aᵀy **chỉ còn trong 2D plane** (rowspace) là sự suy
> biến **mất đi một chiều không gian**
>
>
>
> Bàn thêm về rows, vì ta **có 2 independent rows**, là 2 vector trong R², nên chúng đã
> **đủ span toàn bộ R²**, dẫn đến **KHÔNG CÓ CHIỀU KHÔNG GIAN NÀO CỦA R2 BỊ
> SUY BIẾN THÀNH 0 CẢ** ĐỂ RỒI **vector x nào trong R²** cũng đều được matrix A
> **map nó với Ax khác 0 thuộc 2D plane column space**.
>
>
>
> Input x trong **R²** qua A, output Ax **vẫn trong một 2D plane** của R³, không có sự suy biến
> chiều không gian.
>
>
>
> Sự suy biến đó là ý nghĩa của cái tên Singular

<br>

<a id="node-gt8pn84"></a>

###### du/dt = Au — characteristic equation setup
<sub>du/dt = Au — thiết lập phương trình đặc trưng</sub>

<p align="center"><kbd><img src="assets/zl9tagdqfgo.png" width="80%"></kbd></p>

<br>

<a id="node-crab8ov"></a>

###### du/dt = Au — computing eigenvalues
<sub>du/dt = Au — tính các giá trị riêng</sub>

<p align="center"><kbd><img src="assets/ebldrho1lv4.png" width="80%"></kbd></p>

> [!NOTE]
> gs giải characteristic cho thấy một eigenvalue bằng 0,
> và hai eigenvalue còn lại có giá trị complex là (+/-√2)*i

<br>

<a id="node-3cilycu"></a>

###### du/dt = Au — stability analysis with imaginary eigenvalues
<sub>du/dt = Au — phân tích độ ổn định với giá trị riêng thuần ảo</sub>

<p align="center"><kbd><img src="assets/ue9ccku053o.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó thế eigenvalues vào ta có general solution. Câu hỏi
> là ta đánh gía trường hợp này là thuộc case nào trong 3
> trạng thái:
>
>
> − Stability (nhỏ dần về 0)
>
>
> − Steady (tiến về giá trị ổn định)
>
>
> − Blow-up (ngày càng lớn)
>
>
>
> Vậy thì rõ ràng vì ta có một eigenvalue bằng 0, nên một
> term trong general solution là c1 × e^0t × x1 = c1x1, đương
> nhiên không đổi, vậy u(t) không thể nhỏ về 0 để có trạng
> thái Stability được.
>
>
>
> Ta có hai term kia là c2 × e^√2it × x2 và c3 × e^-√2it × x3.
>
>
>
> thì ko hiểu lắm nhưng đại khái là nó là e^[số ảo] nên gs
> nói rằng nó sẽ biến động theo chu kì thành hình vòng tròn
> hoặc xoắn ốc gì đó. Nói chung là hệ này sẽ không Stability
> hoặc Blow up

<br>

<a id="node-w47ou86"></a>

###### du/dt = Au — period of oscillation and normal matrices
<sub>du/dt = Au — chu kỳ dao động và ma trận chuẩn tắc</sub>

<p align="center"><kbd><img src="assets/zlgge6t5hl.png" width="80%"></kbd></p>

> [!NOTE]
> Sau đó, câu hỏi là chu kì bao nhiêu thì nó quay về giá trị ban
> đầu. Thì ta có thể giải ra là pi√2 từ việc cho √2iT = 2pi × i
>
>
>
> Bởi vì e²pi × i  = cos(2pi) + sin(2pi)*i = 1 + 0 × i = 1 nên muốn
> quay về ban đầy thì chu kì T phải bằng giá trị sao cho √2iT
> bằng 2pi.
>
>
>
> Xong gs cho biết rằng nếu matrix A thỏa tính chất AAᵀ = AᵀA
> thì A là orthogonal eigenvectors.

<br>

<a id="node-nqo4v8j"></a>

###### du/dt = Au — normal matrix families with orthogonal eigenvectors
<sub>du/dt = Au — các họ ma trận chuẩn tắc có vector riêng trực giao</sub>

<p align="center"><kbd><img src="assets/ki626rncp6.png" width="80%"></kbd></p>

> [!NOTE]
> và ta có thể check tại sao symmetric matrix có orthogonal
> eigenvectors. Là bởi nếu A = Aᵀ thì đương nhiên AAᵀ = A²,
> và cũng bằng AᵀA
>
>
>
> Rồi gs đề nghị kiểm tra anti-symmetric matrix (là matrix mà
> Aᵀ = -A. Thì thấy nó cũng thỏa AAᵀ = AᵀA, nên với matrix
> này thì nó cũng có orthogonal eigenvectors.
>
>
>
> Cuối cùng là với orthogonal matrix Q. Ta nhớ nó có các cols
> perpendicular, và Q⁻¹ = Qᵀ. Và dễ thấy QᵀQ = I và cũng
> bằng QQᵀ. Thành ra orthogonal matrix cũng có eigenvector
> vuông góc

<br>

<a id="node-odi2stb"></a>

###### du/dt = Au — summary of three special matrix families
<sub>du/dt = Au — tóm tắt ba họ ma trận đặc biệt</sub>

<p align="center"><kbd><img src="assets/059yx4r2ganm.png" width="80%"></kbd></p>

> [!NOTE]
> và đó là 3 family of matrix đặc
> biệt thỏa tính chất này

<br>

<a id="node-6wf7d6p"></a>

###### du/dt = Au — matrix exponential e^(At) as solution
<sub>du/dt = Au — hàm mũ ma trận e^(At) dưới dạng nghiệm</sub>

<p align="center"><kbd><img src="assets/ytinck1t8sc.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3r7xwdldot8.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, hỏi e^At là gì. Trong bài giảng bữa trước, ta đã biết rằng
> nếu A có đủ n eigenvectors độc lập, thì A có thể phân tách
> thành SΛS⁻¹, và từ đó e^At = S × e^Λt × S⁻¹
>
>
>
> Trong bài giảng đó, gs chứng minh nếu thể hiện ở dạng
> matrix, **e^At là solution của du/dt = Au**.
>
>
>
> Nói lại cho rõ thế này, đối diện với diff equation du/dt = Au thì
> ta có general solution tạo bởi các special solution là
>
>
>
> Tổng i c_i*(e^λ_i × t)*x_i
>
>
>
> Lí do u = c_i × e^λ_it × x_i là special solution là ta có thể
> thế vào để kiểm tra xem xem note sát bên. Và thể hiện ở dạng
> matrix thì solution của du/dt = Au là e^At. cái này đã chứng minh
> ở trong bài giảng (theo link để xem lại)
>
>
>
> Ta có thể ôn lại:
>
>
>
> Để chứng e^At là solution của du/dt = Au. Ta chỉ cần chứng minh
> d[e^At]/dt = Au. Thế thì để làm việc này, ta sẽ triển khai f = e^At
> theo Taylor series:
>
>
>
> f(x) = f(a)/0!(x-a)^0 + f'(a)*(x-a)^1/1! + f''(a)*(x-a)^2/2! + ...
>
>
>
> tổng qúat là: Tổng n: [gía trị đạo hàm cấp n của f tại a]*[(x-a)^n]/[n!]
>
>
>
> Với a = 0, thì ta có: Tổng n: [gía trị đạo hàm cấp n của f tại 0]*[xⁿ]/[n!] 
>
>
>
> Thế thì nếu f(x) là e^x: thì đạo hàm cấp 1 (đv x) là e^x, đạo hàm cấp
> 2 cũng là e^x,....
>
>
>
> Ta có Tổng n: [giá trị e^x tại 0]*[xⁿ]/[n!] = [1]*[xⁿ]/[n!] = [xⁿ]/[n!]Vậy **e^x = Tổng n [xⁿ]/[n!]**
>
>
>
> Rồi, ta sẽ áp dụng khi u = e^At: e^At = **Tổng n: [(At)^n]/n!**
>
>
>
> Để rồi du/dt = **d[e^At]/dt** = d{Tổng n: [(At)^n]/n!}/dt = Tổng n: d{[(At)^n]/n!}/dt
>
>
>
> = (1/n!) * Tổng n: d[(At)^n]/dt. 
>
>
>
> Xét riêng d[(At)^n]/dt:
>
>
>
> = d[(At)^n]/d(At) * d(At)/dt = n*(At)^(n-1) * A
>
>
>
> Lắp vào: du/dt = d[e^At]/dt = (1/n!) * Tổng n: n*(At)^(n-1) * A
>
>
>
> Chuyển A ra ngoài dấu tổng vì là constant không dính gì n
>
>
>
> = A * /[ (1/n!) Tổng n: n*(At)^(n-1) ]/ và phần in nghiên chính là u
>
>
>
> Như vậy với u = e^At tính du/dt cho ra Au chứng tỏ nó chính là solution
> của du/dt = Au
>
> Và ta có thể tiếp tục: vì A = SΛS⁻¹, nên: 
>
>
>
> thay vào A trong e^At = Tổng n: [(At)^n]/n!
>
>
>
> ta có:
>
>
>
> Tổng n: [(SΛS⁻¹*t)^n]/n!. 
>
>
>
> Trong đó **(SΛS⁻¹*t)^n = S*(Λ^n)*S⁻¹*(tⁿ)**
>
>
>
> Ví dụ (SΛS⁻¹*t)^2 = SΛ/S⁻¹*tS/ΛS⁻¹*t = S(Λ^2)S⁻¹(t²)
>
>
>
> Vậy e^At = **Tổng n: [S*(Λ^n)*S⁻¹*(tⁿ)]/n!**
>
>
>
> **Bỏ S ra khỏi tổng:**
>
>
>
> S * { Tổng n: [(Λ^n)*S⁻¹*(tⁿ)]/n! }
>
>
>
> **Bỏ S⁻¹ ra khỏi tổng:**
>
>
>
> S * {  Tổng n: [(Λ^n)*(tⁿ)]/n! } * S⁻¹ =
>
>
>
> S * {  Tổng n: (Λt)^n)/n! } * S⁻¹
>
>
>
> Thì ở giữa chính là e^Λt. Do đó **e^At = S*(e^Λt)S⁻¹
>
>
>
> Và đây chính là dạng thể hiện matrix của general
> solution hồi nãy: Tổng i c_i*(e^λ_i × t)*x_i
>
>
>
> với c_i xác định bởi u_0: u_0 = Sc**

<br>

<a id="node-e5dllgp"></a>

###### Matrix properties — diagonalizability condition
<sub>Tính chất ma trận — điều kiện chéo hóa được</sub>

<p align="center"><kbd><img src="assets/uh5i3lre7v8.png" width="80%"></kbd></p>

> [!NOTE]
> Qua câu hỏi tiếp theo: Cho matrix, với 3 eigenvalues
> và eigenvectors như thế này.
>
>
>
> Câu hỏi là: Matrix có diagonalizable không?
>
>
>
> Thử trả lời: Ta đã biết matrix sẽ diagonalizable nếu nó có đủ n
> (ở đây là 3) independent eigenvectors. Và ta sẽ kết luận
> ngay điều kiện này thỏa nếu 3 eigenvalues khác nhau.
> Còn nếu có repeat eigenvalues thì phải kiểm tra cụ thể
> eigenvectors.
>
>
>
> Thế thì vì ở đây cho sẵn 3 eigenvectors, thì ta chỉ việc 
> xem chúng có INDEPENDENT không, điều này đồng 
> nghĩa ta xem matrix S (các columns là các x1, x2, x3) có
> non-singular / full rank hay không. Vậy để làm điều này
> i) ta có thể elimination và xem nó có 3 pivots columns
> không, hoặc ii) ta có thể tính determinant xem có ra bằng
> khác hay không.

<br>

<a id="node-5tamxuo"></a>

###### Matrix properties — independence of eigenvectors via elimination
<sub>Tính chất ma trận — tính độc lập của vector riêng qua khử Gauss</sub>

<p align="center"><kbd><img src="assets/xwjb7y35v1.png" width="80%"></kbd></p>

> [!NOTE]
> dùng elimination cho thấy S full rank, với 3 pivot. Ta cũng có
> thể tính det của S theo cofactor, cho ra 6 (cũng bằng với det
> của U, vốn là triangular matrix nên det là tích các eigenvalue
> nằm trên đường chéo))
>
>
>
> Vậy matrix có thể diagonalizable.

<br>

<a id="node-48e3tkj"></a>

###### Matrix properties — diagonalizability confirmed by orthogonality
<sub>Tính chất ma trận — khẳng định chéo hóa được từ tính trực giao</sub>

<p align="center"><kbd><img src="assets/ymlw3ntzjvb.png" width="80%"></kbd></p>

> [!NOTE]
> gs: đúng vậy, chỉ cần xem ba eigenvectors có independent
> không. Và có thể để ý thấy chúng orthogonal LẪN NHAU
> do đó đ**ương nhiên chúng independent → matrix có thể
> diagonalizable , ko phụ thuộc c**

<br>

<a id="node-7drpopu"></a>

###### Matrix properties — condition on c for symmetry
<sub>Tính chất ma trận — điều kiện của c để ma trận đối xứng</sub>

<p align="center"><kbd><img src="assets/zbft7rqhkze.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, c như thế nào thì matrix symmetric. 
>
>
>
> Thử trả lời: Ta đã biết, với symmetric matrix, thì eigenvalue
> đều là số thực (cụ thể hơn là với matrix mang giá trị
> thực và symmetric, thì nó sẽ có các eigenvector vuông
> góc và các eigenvalue mang giá trị thực).
>
>
>
> Vậy thử trả lời: c mang giá trị thực thì A symmetric

<br>

<a id="node-eod0diq"></a>

###### Matrix properties — real eigenvalues and orthogonal eigenvectors
<sub>Tính chất ma trận — giá trị riêng thực và vector riêng trực giao</sub>

<p align="center"><kbd><img src="assets/sm27ztyz86.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct. Nếu mọi eigenvalues real, và các
> eigenvectors perpendicular thì matrix symmetric

<br>

<a id="node-w71lmbl"></a>

###### Matrix properties — condition on c for positive definiteness
<sub>Tính chất ma trận — điều kiện của c để xác định dương</sub>

<p align="center"><kbd><img src="assets/a6kfovufci7.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, với symmetric thì khi nào nó positive definite?
>
>
>
> Thử trả lời: ta đã biết yêu cầu để matrix positive definite đó là 1)
> mọi eigenvalue đều dương 2) mọi pivot đều dương 3) mọi
> subdet đều dương và 4 quadratic form không âm và chỉ
> bằng 0 khi x = 0.
>
>
>
> Vậy ta sẽ yêu cầu c dương. Tuy nhiên vì λ1 đã
> bằng 0 rồi, nên matrix không thể POSITIVE DEFINITE,
> mà chỉ có thể SEMI POSITIVE DEFINITE **khi c không âm
> thôi**

<br>

<a id="node-0gbydcu"></a>

###### Matrix properties — confirmation of positive semidefiniteness
<sub>Tính chất ma trận — xác nhận tính nửa xác định dương</sub>

<p align="center"><kbd><img src="assets/e2dv0ripjdm.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct

<br>

<a id="node-0xmvdtv"></a>

###### Matrix properties — checking condition for Markov matrix
<sub>Tính chất ma trận — kiểm tra điều kiện ma trận Markov</sub>

<p align="center"><kbd><img src="assets/t3qtjxzky.png" width="80%"></kbd></p>

> [!NOTE]
> Câu d: c như thế nào thì A là Markov matrix.
>
>
>
> Thử trả lời: Ta đã biết Markov matrix là matrix có tổng row
> hoặc column bằng 1, và mọi giá trị đều không âm, và
> bé hơn 1. Thế thì giả sử các rows có tổng bằng 1 tức
> là row1 + row2 + .. = [1 1 ..]
>
>
>
> Thì điều này cũng có nghĩa là Aᵀ[1 1 ..] = [1 1 ...] và
> như vậy [1 1 ...] là eigenvector của Aᵀ với eigenvalue =
> 1.
>
>
>
> Thế thì vì A và Aᵀ share chung eigenvalue nên như vậy
> 1 cũng phải là eigenvalue của A, nên c phải bằng 1.
> Nhưng khi c = 1 thì eigenvector tương ứng của nó phải
> là [1 1 ....] nên điều này mâu thuẫn với giá trị hiện tại
> là x2 = [1 -1 0].
>
>
>
> Kết luận A không thể là  Markov matrix

<br>

<a id="node-qgkuo4y"></a>

###### Matrix properties — markov matrix requirements
<sub>Tính chất ma trận — các yêu cầu của ma trận Markov</sub>

<p align="center"><kbd><img src="assets/xij551zxpea.png" width="80%"></kbd></p>

> [!NOTE]
> gs gần đúng, vì để là Markov matrix, cần phải có một
> eigenvalue = 1, và các eigenvalue khác nhỏ hơn 1.
> mà điều này dĩ nhiên ko thỏa

<br>

<a id="node-p1cxqlu"></a>

###### Matrix properties — condition on c for A/2 to be projection
<sub>Tính chất ma trận — điều kiện của c để A/2 là ma trận chiếu</sub>

<p align="center"><kbd><img src="assets/f8801pj65mk.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi tiếp theo là khi nào thì A/2 là projection matrix.
>
>
>
> Lập luận thế này nếu P là projection matrix thì P² = P.
> Mà theo tính chất của eigenvalue thì nếu λ là eigenvalue
> của P thì ta có Px = λx ⇔ PPx  = P*λx = λPx
> = λλx = λ^2 × x
>
>
>
> Vậy P² = P ⇔ λ^2 × x = λx
>
>
>
> ⇔λ^2 = λ
>
>
>
> Vậy suy ra eigenvalue của P chỉ có thể là 1 hoặc 0 (vì giá trị).
>
>
>
> Vậy matrix A/2 phải có eigenvalue là 1 hoặc 0. Rồi mà matrix A/2 sẽ
> có eigenvalue là 1/2 * eigenvalue của A (dễ hiểu điều này vì nếu Ax
> = λx thì tương đương Ax/2 = λ/2 × x → hai matrix cùng
> eigenvector nhưng eigenvalue bằng 1 nửa của nhau)
>
>
>
> Vậy c phải bằng 0 hoặc 2 để A/2 có eigenvalue = 0 hoặc 1

<br>

<a id="node-e5fdx0v"></a>

###### SVD — definition and factorization A = UΣVᵀ
<sub>SVD — định nghĩa và phân tích A = UΣVᵀ</sub>

<p align="center"><kbd><img src="assets/pj2jyxr6jar.png" width="80%"></kbd></p>

> [!NOTE]
> gs nhắc lại, về SVD, **mọi** matrix đều có thể factorized thành tích
> của: 
>
>
>
> [orthogonal matrix U]*[diagonal matrix Σ]*[diagonal matrix Vᵀ]
>
>
>
> (V⁻¹, nhưng orthogonal matrix thì nó chính là tranpose)

<br>

<a id="node-cdvpdjs"></a>

###### SVD — connection between SVD and AᵀA diagonalization
<sub>SVD — mối liên hệ giữa SVD và chéo hóa AᵀA</sub>

<p align="center"><kbd><img src="assets/co1w4ctu0sq.png" width="80%"></kbd></p>

> [!NOTE]
> Xong như trong lecture bữa trước ta đã thấy, ta sẽ cần tìm lần lượt
> U và V. Thành ra ta sẽ tính AᵀA, để cho thấy V của SVD đối với A,
> ĐÓNG VAI TRÒ CHÍNH LÀ CẢ U VÀ V TRONG PHÉP SVD ĐỐI
> VỚI AᵀA.
>
>
>
> Bởi lẽ ta đã biết ĐỐI VỚI **SYMMETRIC MATRIX**,
> **DIAGONALIZATION** CHÍNH LÀ **SVD**
>
>
>
> **Nên khi ta có AᵀA = V(ΣTΣ)Vᵀ** thì nó cũng **VỪA LÀ SVD CỦA
> AᵀA CŨNG VỪA LÀ DIAGONALIZATION CỦA AᵀA**:
>
>
>
> Ta biết khi diagonalization AᵀA = QΛQᵀ THÌ **Q** là
> **ORTHOGONAL EIGENVECTORS Q CỦA AᵀA** (với Q⁻¹ = Qᵀ)
> và **Λ là DIAGONAL EIGENVALUES MATRIX CỦA AᵀA**
>
>
>
> Vậy nên V CHÍNH LÀ Q, ΣTΣ CHÍNH LÀ Λ
>
>
>
> Tại sao V lại đóng vai trò của cả left singular matrix (U) và right
> singular matrix (V) trong phép SVD đối với AᵀA?
>
>
>
> Vì ta nhớ với SVD matrix A shape (m, n): A = UΣVᵀ:
>
>
>
> thì **U chính là orthogonal basis của Rm** (bao gồm columns
> space và left nullspace của A) và V chính là orthogonal basis của
> Rn (gồm rowspace và nullspace của A).
>
>
>
> Thế thì nếu A là symmetric, ta biết A = Aᵀ thì đương nhiên
> **columns space chính là rowspace**. Nên **U chính là V**.
>
>
>
> Điều này biện minh cho việc tại sao V đóng vai trò của cả V và U
> khi SVD matrix AᵀA.

<br>

<a id="node-t068nx6"></a>

###### SVD — computing singular values from eigenvalues of AᵀA
<sub>SVD — tính các giá trị suy biến từ giá trị riêng của AᵀA</sub>

<p align="center"><kbd><img src="assets/4i761z9y93q.png" width="80%"></kbd></p>

> [!NOTE]
> và ta có thể có Σ bằng cách tìm square root của
> eigenvalues của AᵀA

<br>

<a id="node-umse8ys"></a>

###### SVD — determining signs of U via AV = UΣ
<sub>SVD — xác định dấu của U qua AV = UΣ</sub>

<p align="center"><kbd><img src="assets/fskapc5miw8.png" width="80%"></kbd></p>

> [!NOTE]
> tới đây là khúc đã xem qua, khi gs giải thích lại rằng nếu
> ta tìm U bằng cách tiếp cận tương tự đó là thông qua
> dùng eigenvectors của AAᵀ thì ta có thể không đúng về
> dấu. Có nghĩa là ta phải tìm U từ AV = UΣ, để có
> dấu phù hợp. Chứ nếu tìm U riêng thì ta vẫn tìm ra đúng
> vector U nhưng sai dấu. Bởi lẽ một eigenvector chỉ nói
> về phương, còn chiều nào cũng là eigenvector thôi,

**🔗 See also:** [Example 1 — resolving signs to verify A = UΣVᵀ](./lecture_29_singular_value_decomposition.md#node-zxzonui)

<br>

<a id="node-chel703"></a>

###### SVD — invertibility from non-zero singular values
<sub>SVD — tính khả nghịch từ các giá trị suy biến khác không</sub>

<p align="center"><kbd><img src="assets/7xmhcv5lat9.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho ví dụ, câu hỏi là giả sử có matrix A được factorized
> thành UΣVᵀ với U có 2 columns u1, u2. Vᵀ (như đã biết,
> cũng là V⁻¹) có hai column v1, v2 và Σ là diagonal matrix
> với đường chéo là 3, 2
>
>
>
> Gs nói rằng ta có thể nhìn vào hai SINGULAR VALUE
> (matrix Sigma) để thấy rằng matrix A NON-SINGULAR.
>
>
>
> Thử giải thích vì sao:
>
>
>
> Ta biết gốc rể của SVD: A = UΣV⁻¹ chính là từ AV = UΣ:
> Và equation này thể hiện ý nghĩa của phép SVD đó là tìm ra
> hai bộ ORTHOGONAL BASIS: của input space Rn (V) và
> output space Rm (U) để map chúng thông qua A. Hay nói
> cách khác, ta muốn tìm hai bộ orthogonal basis sao cho Av1
> = σ1u1, Av2 = σ2u2...
>
>
>
> Thế thì, từ sự thật là gs cho biết các singular value khác 0.
> cho thấy các basis vector của Rn, vốn sẽ bao gồm basis
> vector của rowspace và nullspace đều được map với basis
> của Rn mà đều khác 0:
>
>
>
> tức là 3 × u1 và 2u2
>
>
>
> Vậy suy ra nullspace của A = {0} → A non-singular

<br>

<a id="node-2s6xp1z"></a>

###### SVD — non-negativity requirement for singular values
<sub>SVD — yêu cầu không âm của các giá trị suy biến</sub>

<p align="center"><kbd><img src="assets/uh9tpou94b.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói nếu mà là -5 thì sẽ là sai,
> vì Singular Value Decomposition
> không thể value âm

<br>

<a id="node-72xgjll"></a>

###### SVD — nullspace identification when singular value is zero
<sub>SVD — xác định không gian hạt nhân khi có giá trị suy biến bằng 0</sub>

<p align="center"><kbd><img src="assets/lqwfnqwsjbq.png" width="80%"></kbd></p>

> [!NOTE]
> Nếu là 0 thì sao?
>
>
>
> Thì khi đó ta có một vector basis của Rn bị biến thành 0,
> vector đó chính là basis của nullspace. Và matrix A rank
> 1, singular
>
>
>
> Rank? → 1
>
>
>
> dim N(A)? → 1
>
>
>
> vector trong N(A)? → v2, vì v2 bị map thành 0

<br>

<a id="node-2qkwawz"></a>

###### SVD — confirmation of nullspace vector v2
<sub>SVD — xác nhận vector không gian hạt nhân v2</sub>

<p align="center"><kbd><img src="assets/wdwt3i3nuxb.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct, chính là v2, vì Av1 = 3u1 và Av2 = 0 × v2, v2
> chính là trong nullspace

<br>

<a id="node-p26exdy"></a>

###### Symmetric orthogonal matrices — eigenvalues must be ±1
<sub>Ma trận đối xứng trực giao — giá trị riêng phải bằng ±1</sub>

<p align="center"><kbd><img src="assets/sj71tbo5dw.png" width="80%"></kbd></p>

> [!NOTE]
> ở đây ta biết thêm nếu A orthogonal thì
> eigevenvalue sẽ có magnitude = 1 (trị tuyệt đối)
>
>
>
> Chứng minh: Gọi Q là orthogonal matrix, và x
> là eigenvector ứng với eigenvalue λ:
>
>
>
> Qx = λx
>
>
>
> Thế thì ta có thể tính length của hai vector, ý là
> từ equation này, suy ra length của Qx (đương
> nhiên cũng là vector trong C(Q) cũng bằng length
> của λx
>
>
>
> Vế trái: length của Qx là (Qx)ᵀ(Qx) = xᵀQᵀQx. Và
> vì Q orthogonal nên QᵀQ = I. Vậy ta có xᵀx = length x
>
>
>
> Vế phải đương nhiên là λlength x
>
>
>
> Vậy để có equation, λ phải bằng 1
>
>
>
> Vậy nếu A là SYMMETRIC ORTHOGONAL MATRIX
> THÌ eigenvalue của A là số thực có trị tuyệt đối bằng 1
> vậy thì nó chỉ có thể là 1 hoặc -1

<br>

<a id="node-fwp39kn"></a>

###### Symmetric orthogonal matrices — definiteness and diagonalizability
<sub>Ma trận đối xứng trực giao — tính xác định và khả năng chéo hóa</sub>

<p align="center"><kbd><img src="assets/i5wk4u8kekq.png" width="80%"></kbd></p>

> [!NOTE]
> True or False? A là positive definite matrix?
>
>
>
> → Rõ ràng là không vì eigenvalue của nó có thể là -1 < 0 mà
> muốn là Positive definite thì mọi eigenvalue phải dương
>
>
>
> Gs: A có diagonalizable không?
>
>
>
> → Có, gs nói rằng mọi orthogonal matrices và mọi symmetric
> matrix đều diagonalizable và thậm chí như gs đã nói hồi nãy
> ở đầu lecture, matrix nào có tính chất AAᵀ = AᵀA thì đều có
> các eigenvector orthogonal, tức là không những ta có thể
> diagonalize dưới dạng SΛS⁻¹ mà S còn là
> orthogonal matrix để ta có A = QΛQᵀ
>
>
>
> Có thể sẽ xem gs chứng minh trong sách.

<br>

<a id="node-5hsnv93"></a>

###### Symmetric orthogonal matrices — non-singularity check
<sub>Ma trận đối xứng trực giao — kiểm tra tính không suy biến</sub>

<p align="center"><kbd><img src="assets/38dqnmqrvn.png" width="80%"></kbd></p>

> [!NOTE]
> Tiế.p, nó có non-singular không?
>
>
>
> Thử trả lời: Vì λ khác 0, nên không có vector khác 0
> trong nullspace (vì nếu có thì phải có eigenvalues bằng 0)
> Đương nhiên matrix vuông (symmetric mà, dù sao khi nói
> eigenvector thì dĩ nhiên phải xét square matrix), có nullspace
> chỉ có {0} thì nó nonsingular.
>
>
>
> Gs: correct

<br>

<a id="node-tg0j6c1"></a>

###### Symmetric orthogonal matrices — problem: is 1/2(A+I) a projection?
<sub>Ma trận đối xứng trực giao — bài toán: 1/2(A+I) có phải ma trận chiếu?</sub>

<p align="center"><kbd><img src="assets/f6czjhfh8h5.png" width="80%"></kbd></p>

> [!NOTE]
> câu tiếp theo là chưng minh 0.
> 5(A+I) là projection matrix.

<br>

<a id="node-p3i6h08"></a>

###### Symmetric orthogonal matrices — method 1: algebraic properties P² = P and P = Pᵀ
<sub>Ma trận đối xứng trực giao — cách 1: tính chất đại số P² = P và P = Pᵀ</sub>

<p align="center"><kbd><img src="assets/kcqmo7azq3k.png" width="80%"></kbd></p>

> [!NOTE]
> Thì gs cho rằng có thể dùng 2 cách tiếp cận:
>
>
>
> Một cách là ta dùng properties của Projection matrix**. P² =
> P** và **P là symmetric P = Pᵀ**
>
>
>
> Vậy ta chứng minh P² = 1/4(A² + 2A + I) = 1/2(A+I)
>
>
>
> Và dễ thấy vì A symmetric và orthogonal nên A = Aᵀ = A⁻¹
> Nên A² = AA=AA⁻¹ = I. Thế vô chứng minh được P² = P
>
>
>
> Còn viêc P symmetric quá rõ do A symmetric
>
>
>
> =====
>
>
>
> Thử chứng minh ý 2: **Projection matrix là symmetric,** là thứ
> mà gs chưa từng nói:
>
>
>
> Giả sử P là projection matrix lên subspace S là column
> space của A
>
>
>
> Ta có b = p + e = Pb + e ⇒ e = b = Pb
>
>
>
> residual vuông góc với S nên đương nhiên vuông góc với
> p:
>
>
>
> eᵀp = 0 ⇔ (b - Pb)ᵀ(Pb) = 0 ⇔ [bᵀ - (Pb)ᵀ](Pb) = 0
>
>
>
> ⇔ bᵀPb - bᵀPᵀPb = 0 ⇔ bᵀPb = bᵀPᵀPb
>
>
>
> ⇔ P = PᵀP
>
>
>
> Và vì projection matrix có P² = P nên P² = PᵀP ⇔ PP =
> PᵀP suy ra P = Pᵀ

**🔗 See also:** [Example 12.1 — derivation of feasible descent directions *(Numerical Optimization_J.Nocedal)*](../numerical_optimization_jnocedal/121_examples.md#node-98w7rek)

<br>

<a id="node-io8o5sr"></a>

###### Symmetric orthogonal matrices — method 2: eigenvalues are 0 and 1
<sub>Ma trận đối xứng trực giao — cách 2: giá trị riêng bằng 0 và 1</sub>

<p align="center"><kbd><img src="assets/p39xj4jrosd.png" width="80%"></kbd></p>

> [!NOTE]
> Gs gợi ý cách thứ 2 là: eigenvalue của nó là gì?
>
>
>
> → nếu λ là eigenvalue của A ta có Ax = λx
>
>
>
> ⇔ Ax + Ix = λx + x
>
>
>
> ⇔ (A+I)x = (λ + 1)x
>
>
>
> ⇔ 0.5(A+I)x = 0.5(λ + 1)x
>
>
>
> Từ đây cho thấy eigenvalue của 0.5(A+I) là :
>
>
>
> 0.5(1+1) = 1 hoặc 0.5(-1+1) = 0
>
>
>
> Và **matrix có eigenvalue là 1 hoặc 0 thì chính là Projection
> matrix.**

<br>

