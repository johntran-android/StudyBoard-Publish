# Lecture 22: Diagonalization And Powers Of A

📊 **Progress:** `40` Notes | `42` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**42 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 42 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to diagonalization and applications** · Giới thiệu về chéo hóa và ứng dụng |
| 1 | [Introduction — lecture overview](#node-bwxcez9)<br><sub>Mở đầu — tổng quan bài giảng</sub> |
| 2 | [Introduction — motivation for applications of eigenvalues](#node-l2ymu8r)<br><sub>Mở đầu — động lực cho các ứng dụng của giá trị riêng</sub> |
| | **Diagonalization theorem: AS = SΛ and A = SΛS⁻¹** · Định lý chéo hóa ma trận: AS = SΛ và A = SΛS⁻¹ |
| 3 | [AS = SΛ — setup (1/5): forming eigenvector matrix S](#node-99q07mt)<br><sub>AS = SΛ — thiết lập (1/5): tạo ma trận vectơ riêng S</sub> |
| 4 | [AS = SΛ — proof (2/5): column multiplication AS](#node-9mvpxe6)<br><sub>AS = SΛ — chứng minh (2/5): phép nhân theo cột AS</sub> |
| 5 | [AS = SΛ — proof (3/5): factoring the first column](#node-in6drzg)<br><sub>AS = SΛ — chứng minh (3/5): tách cột đầu tiên</sub> |
| 6 | [AS = SΛ — proof (4/5): factoring all columns into SΛ](#node-c1fnbvh)<br><sub>AS = SΛ — chứng minh (4/5): tách tất cả các cột thành SΛ</sub> |
| 7 | [AS = SΛ — definition of eigenvalue diagonal matrix Λ](#node-d0gbu4a)<br><sub>AS = SΛ — định nghĩa ma trận đường chéo giá trị riêng Λ</sub> |
| 8 | [AS = SΛ — proof (5/5): invertibility condition of S](#node-2jhlbd4)<br><sub>AS = SΛ — chứng minh (5/5): điều kiện khả nghịch của S</sub> |
| 9 | [AS = SΛ — statement of diagonalization S⁻¹AS = Λ](#node-hdc52sx)<br><sub>AS = SΛ — phát biểu công thức chéo hóa S⁻¹AS = Λ</sub> |
| 10 | [AS = SΛ — remark on prevalence of diagonalizable matrices](#node-ptmesm4)<br><sub>AS = SΛ — nhận xét về tính phổ biến của ma trận chéo hóa được</sub> |
| 11 | [AS = SΛ — eigen-decomposition factorization A = SΛS⁻¹](#node-tvotgic)<br><sub>AS = SΛ — phân tích eigen-decomposition A = SΛS⁻¹</sub> |
| | **Powers of a matrix and stability** · Lũy thừa ma trận và tính ổn định |
| 12 | [Powers A^k — derivation of eigenvalues of A²](#node-b80km3h)<br><sub>Lũy thừa A^k — suy dẫn giá trị riêng của A²</sub> |
| 13 | [Powers A^k — factoring A² = SΛ²S⁻¹](#node-ay78rxa)<br><sub>Lũy thừa A^k — phân tích A² = SΛ²S⁻¹</sub> |
| 14 | [Powers A^k — general power formula A^k = SΛ^kS⁻¹](#node-j72bfz1)<br><sub>Lũy thừa A^k — công thức lũy thừa tổng quát A^k = SΛ^kS⁻¹</sub> |
| 15 | [Powers A^k — motivation: convergence of A^k to zero](#node-xlqordt)<br><sub>Lũy thừa A^k — động lực: sự hội tụ của A^k về ma trận không</sub> |
| 16 | [Powers A^k — stability criterion \|λ_i\| 1](#node-yrnvi6o)<br><sub>Lũy thừa A^k — điều kiện ổn định \|λ_i\| 1</sub> |
| | **Conditions for diagonalizability and repeated eigenvalues** · Điều kiện chéo hóa và giá trị riêng lặp |
| 17 | [Diagonalizability — necessity of n independent eigenvectors](#node-wnlq1co)<br><sub>Khả năng chéo hóa — điều kiện cần có n vectơ riêng độc lập</sub> |
| 18 | [Diagonalizability — sufficient condition: distinct eigenvalues](#node-w2dekai)<br><sub>Khả năng chéo hóa — điều kiện đủ: các giá trị riêng phân biệt</sub> |
| 19 | [Diagonalizability — example with random matrices in MATLAB](#node-82tb4xh)<br><sub>Khả năng chéo hóa — ví dụ ma trận ngẫu nhiên trong MATLAB</sub> |
| 20 | [Diagonalizability — nuance: repeated eigenvalues can be diagonalizable](#node-1do5ouu)<br><sub>Khả năng chéo hóa — lưu ý: giá trị riêng lặp vẫn có thể chéo hóa</sub> |
| 21 | [Diagonalizability — example: identity matrix](#node-i3svf3p)<br><sub>Khả năng chéo hóa — ví dụ: ma trận đơn vị</sub> |
| 22 | [Diagonalizability — example (1/3): a defective triangular matrix](#node-kyxe2n7)<br><sub>Khả năng chéo hóa — ví dụ (1/3): ma trận tam giác khuyết</sub> |
| 23 | [Diagonalizability — example (2/3): algebraic multiplicity of λ = 2](#node-rrzsmr6)<br><sub>Khả năng chéo hóa — ví dụ (2/3): bội đại số của λ = 2</sub> |
| 24 | [Diagonalizability — example (3/3): geometric multiplicity defect](#node-g7ozwqu)<br><sub>Khả năng chéo hóa — ví dụ (3/3): thiếu hụt bội hình học</sub> |
| 25 | [Diagonalizability — summary of defective matrices](#node-xlwzbiy)<br><sub>Khả năng chéo hóa — tóm tắt về ma trận khuyết</sub> |
| | **Solving difference equations u_{k+1} = A u_k** · Giải phương trình sai phân u_{k+1} = A u_k |
| 26 | [Difference equations — formulation u_{k+1} = A u_k](#node-fmdbu9q)<br><sub>Phương trình sai phân — dạng tổng quát u_{k+1} = A u_k</sub> |
| 27 | [Difference equations — expanding u_0 and first step A u_0](#node-eegruj7)<br><sub>Phương trình sai phân — khai triển u_0 và bước đầu A u_0</sub> |
| 28 | [Difference equations — general term A^k u_0 via eigenvalues](#node-yii6sxg)<br><sub>Phương trình sai phân — số hạng tổng quát A^k u_0 theo giá trị riêng</sub> |
| 29 | [Difference equations — matrix formulation u_k = S Λ^k c](#node-3mf04fl)<br><sub>Phương trình sai phân — công thức ma trận u_k = S Λ^k c</sub> |
| | **Application to the Fibonacci sequence** · Ứng dụng vào dãy số Fibonacci |
| 30 | [Fibonacci sequence — problem statement for F_100 and growth](#node-7z5msah)<br><sub>Dãy số Fibonacci — đặt bài toán tìm F_100 và tốc độ tăng</sub> |
| 31 | [Fibonacci sequence — conversion to a first-order system](#node-tzq80jq)<br><sub>Dãy số Fibonacci — chuyển về hệ phương trình cấp một</sub> |
| 32 | [Fibonacci sequence — system matrix formulation](#node-7u9dic7)<br><sub>Dãy số Fibonacci — biểu diễn ma trận của hệ</sub> |
| 33 | [Fibonacci sequence — first-order matrix system confirmed](#node-rvklrud)<br><sub>Dãy số Fibonacci — xác nhận hệ ma trận cấp một</sub> |
| 34 | [Fibonacci sequence — trace and determinant of system matrix](#node-34n3b37)<br><sub>Dãy số Fibonacci — vết và định thức của ma trận hệ</sub> |
| 35 | [Fibonacci sequence — solving the characteristic equation](#node-8u37bn9)<br><sub>Dãy số Fibonacci — giải phương trình đặc trưng</sub> |
| 36 | [Fibonacci sequence — confirming two independent eigenvectors](#node-1o7nje7)<br><sub>Dãy số Fibonacci — xác nhận hai vectơ riêng độc lập</sub> |
| 37 | [Fibonacci sequence — asymptotic growth rate by dominant eigenvalue](#node-8rnbawl)<br><sub>Dãy số Fibonacci — tốc độ tăng tiệm cận theo giá trị riêng trội</sub> |
| 38 | [Fibonacci sequence — decay of the second eigenvalue component](#node-mfpw03f)<br><sub>Dãy số Fibonacci — sự triệt tiêu của thành phần giá trị riêng thứ hai</sub> |
| 39 | [Fibonacci sequence — computing eigenvectors x_1 and x_2](#node-8ck241p)<br><sub>Dãy số Fibonacci — tính các vectơ riêng x_1 và x_2</sub> |
| 40 | [Fibonacci sequence — defining initial condition vector u_0](#node-7m7jlkz)<br><sub>Dãy số Fibonacci — xác định vectơ điều kiện ban đầu u_0</sub> |
| 41 | [Fibonacci sequence — solving for coefficients to compute u_100](#node-gn2ql0k)<br><sub>Dãy số Fibonacci — tìm hệ số để tính u_100</sub> |
| 42 | [Fibonacci sequence — summary of method for difference systems](#node-u0perki)<br><sub>Dãy số Fibonacci — tóm tắt phương pháp cho hệ sai phân</sub> |

</details>

---

<a id="node-0yo30y7"></a>

<br>

<a id="node-bwxcez9"></a>

## Introduction — lecture overview
<sub>Mở đầu — tổng quan bài giảng</sub>

<p align="center"><kbd><img src="assets/b9rx43j2q27.png" width="80%"></kbd></p>

<br>

<a id="node-l2ymu8r"></a>

### Introduction — motivation for applications of eigenvalues
<sub>Mở đầu — động lực cho các ứng dụng của giá trị riêng</sub>

<p align="center"><kbd><img src="assets/m44obuko09.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho rằng ta đã biết về **eigenvector** và **eigenvalue** và
> **cách tìm** chúng. Thì nay ta sẽ bàn về **ứng dụng** của
> chúng.

<br>

<a id="node-99q07mt"></a>

#### AS = SΛ — setup (1/5): forming eigenvector matrix S
<sub>AS = SΛ — thiết lập (1/5): tạo ma trận vectơ riêng S</sub>

<p align="center"><kbd><img src="assets/pz7wbpmafb.png" width="80%"></kbd></p>

> [!NOTE]
> gs **GIẢ SỬ RẰNG** ta **ĐÃ CÓ** **n INDEPENDENT
> EIGENVECTORS** của matrix A. Và ta đặt chúng làm
> **colums của matrix S**
>
>
>
> Thì phần tiếp theo gs muốn cho ta thấy chuyện gì xảy
> ra khi ta **nhân S với A**

<br>

<a id="node-9mvpxe6"></a>

##### AS = SΛ — proof (2/5): column multiplication AS
<sub>AS = SΛ — chứng minh (2/5): phép nhân theo cột AS</sub>

<p align="center"><kbd><img src="assets/nmc1zt1mlx.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì như đã biết khi ta **nhân matrix A với matrix S**, ta sẽ
> **THEO** **GÓC NHÌN COLUMNS** để thấy nó có kết quả là:
>
>
>
> [cols 1 của AS] sẽ là **A.[cols1 của S]** = **Ax1** (và như đã biết
> sẽ là **linear combination** các **cols của A** với **coefficient** là các
> **component** của **[col 1 của S],** nhưng ta không bàn tới ở đây)
>
>
>
> và [col 2 của AS] sẽ là **A.[col 2 của S]** = **Ax2**
>
>
>
> Và như đã biết vì **x1, x2 ...xn là eigenvector** của A nên: 
>
>
>
> Ax1 = λ1x1 
>
>
>
> Ax2 = λ2x2......

<br>

<a id="node-in6drzg"></a>

###### AS = SΛ — proof (3/5): factoring the first column
<sub>AS = SΛ — chứng minh (3/5): tách cột đầu tiên</sub>

<p align="center"><kbd><img src="assets/g7eix4xj49h.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta sẽ **TÁCH EIGENVALUE RA**. Thì với cols đầu tiên
> =λ1 × x1, ta sẽ thấy nó là kết quả của matrix **S nhân với
> vector (λ1, 0, 0...0)**
>
>
>
> Bởi vì cũng như mới nói, [matrix] x [vector] thì sẽ là linear
> combination của các columns của [matrix] với coefficient là
> các component của [vector].
>
>
>
> Nên S.[λ1, 0,...0] sẽ bằng:
>
>
>
> [col1 of S]***λ1** + [col 2 of S]*0 + ....[col n of S]*0
>
>
>
> = [col1 of S]*λ1 = x1λ1 = λ1x1

<br>

<a id="node-c1fnbvh"></a>

###### AS = SΛ — proof (4/5): factoring all columns into SΛ
<sub>AS = SΛ — chứng minh (4/5): tách tất cả các cột thành SΛ</sub>

<p align="center"><kbd><img src="assets/g24yeba9mgp.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, cols thứ hai (=λ2 × x2) sẽ là **matrix S nhân với
> vector (0, λ2, 0...0)**. Và ta sẽ đặt vector này **làm cols thứ
> hai của matrix**.
>
>
>
> Tương tự vậy, kết quả là ta có thể diễn đạt **AS là S nhân
> với matrix như này (là matrix mà các cột lần lượt là
> (λ1, 0, 0...0), (0, λ2, 0...0), .....(0, 0, 0...λn)**

<br>

<a id="node-d0gbu4a"></a>

###### AS = SΛ — definition of eigenvalue diagonal matrix Λ
<sub>AS = SΛ — định nghĩa ma trận đường chéo giá trị riêng Λ</sub>

<p align="center"><kbd><img src="assets/yvz1vmvsf1.png" width="80%"></kbd></p>

> [!NOTE]
> Dễ thấy matrix đó là một **diagonal matrix** mà diagonal components là các **eigenvalues,** kí hiệu là Λ

<br>

<a id="node-2jhlbd4"></a>

###### AS = SΛ — proof (5/5): invertibility condition of S
<sub>AS = SΛ — chứng minh (5/5): điều kiện khả nghịch của S</sub>

<p align="center"><kbd><img src="assets/3rfudpw9z4o.png" width="80%"></kbd></p>

> [!NOTE]
> Và như vậy ta có **AS = SΛ**.
>
>
>
> Tiếp gs **nhấn mạnh** rằng ta **đã giả định / cho rằn**g A có
> **N** **INDEPENDENT EIGENVECTORS**. Mục đích là để
> matrix **S** (là cái mà có các columns các eigenvector của A)
> sẽ **INVERTIBLE**
>
>
>
> (Đương nhiên bữa giờ là luôn đang làm việc với **square**
> matrix nxn và ở đây S có **N** cols - các eigenvector có **N**
> component → là square matrix **NxN** mà **các columns
> independent** nên full-rank / **invertible**)
>
> Và cần phải chú ý rằng việc matrix A square và có **N
> INDEPENDENT EIGENVECTORS KHÔNG KHIẾN A
> FULL-RANK**. Vì sao, vì nó **chỉ dẫn tới là eigenvectors
> span toàn bộ Rn** (cũng là Rm, m=n, lúc này là 1 vì đang
> nói matrix square, và column space, nullspace row space,
> left null-space đều là subspace của Rn)
>
>
>
> Điều **DỄ HIỂU SAI** là EIGENVECTORS **CHỈ THUỘC
> COLUMN SPACE**  của A khi ta thấy **Ax = λx**, để
> rồi LẦM TƯỞNG m tưởng rằng **nếu ta có n independent
> eigenvectors thì nó sẽ là basis của column space**, từ đó
> cho rằng column space là Rn. Điều này LÀ SAI, bởi vì, **X
> CÒN CÓ THỂ THUỘC NULLSPACE**  nếu eigenvalue = 0, vì
> khi đó x - một vector x khác 0 thỏa Ax = 0 thì **x thuộc
> nullspace chứ không phải column space.**

**🔗 See also:** [Spectral theorem — property: full set of independent eigenvectors](./lecture_25_symmetric_matrices_and_positive_definiteness.md#node-6ifom9q)

<br>

<a id="node-hdc52sx"></a>

###### AS = SΛ — statement of diagonalization S⁻¹AS = Λ
<sub>AS = SΛ — phát biểu công thức chéo hóa S⁻¹AS = Λ</sub>

<p align="center"><kbd><img src="assets/4v2wuongpea.png" width="80%"></kbd></p>

> [!NOTE]
> và vì vậy **S⁻¹** tồn tại nên ta có thể nhân S⁻¹
> vào hai vế để có **S⁻¹AS = S⁻¹SΛ = Λ**

<br>

<a id="node-ptmesm4"></a>

###### AS = SΛ — remark on prevalence of diagonalizable matrices
<sub>AS = SΛ — nhận xét về tính phổ biến của ma trận chéo hóa được</sub>

<p align="center"><kbd><img src="assets/sjgazmugrpl.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhắc lại rằng bữa trước có nói **matrix (n, n) sẽ có n
> eigenvalue - eigenvector**, và gs cho biết trong thực tế
> **CHỈ CÓ MỘT SỐT ÍT MATRIX LÀ KHÔNG THỂ CÓ N
> EIGENVECTOR INDEPENDENT MÀ THÔI** (Mà ví dụ là
> một matrix có r**epeat eigenvalue** như cuối bài trước đã
> thấy)

<br>

<a id="node-tvotgic"></a>

###### AS = SΛ — eigen-decomposition factorization A = SΛS⁻¹
<sub>AS = SΛ — phân tích eigen-decomposition A = SΛS⁻¹</sub>

<p align="center"><kbd><img src="assets/0e59c8iq2s8.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì S⁻¹AS = Λ gọi là **DIAGONALIZATION**.
>
>
>
> Nhưng ta cũng có thể **nhân S⁻¹ vào bên phải** của AS =
> SΛ để có **A = SΛS⁻¹, cái này gọi là
> EIGEN-DECOMPOSITION**
>
>
>
> Và đây là một loại **FACTORIZATION** nữa bên cạnh A = LU,
> (**ELIMINATION** - quá trình biến A thành dạng row echelon
> form - matrix U) hay A = QR (**ORTHOGONALIZATION** - quá
> trình từ A, tạo ra bộ orthogonal basis - matrix Q)

**🔗 See also:** [QR factorization — statement: expressing Gram-Schmidt as A = QR](./lecture_17_orthogonal_matrices_and_gram_schmidt.md#node-3rhmt7i)

<br>

<a id="node-b80km3h"></a>

###### Powers A^k — derivation of eigenvalues of A²
<sub>Lũy thừa A^k — suy dẫn giá trị riêng của A²</sub>

<p align="center"><kbd><img src="assets/r4jmew0foz.png" width="80%"></kbd></p>

> [!NOTE]
> Gs đề nghị ta **xét eigenvalue và eigenvector** của **A².**
>
>
>
> Thế thì ta cho rằng x và λ là eigenvector và
> eigenvalue của matrix A. nên ta có **Ax = λx**
>
>
>
> Và ta **nhân hai vế cho A** thì ta có **A²x = Aλx** 
> = **λAx** (λ là **scalar** nên **chuyển nó lên trước** 
> được 
>
>
>
> Khi đó thay Ax = λx ta sẽ có **λAx = λ^2 × x**
> từ đó ta có: **A²x = λ^2 × x**
>
>
>
> Điều này nói lên rằng **matrix A²** sẽ **cũng có eigenvector**
> là x (tức là eigenvector của A² cũng là của A) nhưng 
> eigenvalue t**ương ứng của nó thì bằng bình phương** eigen
> value của A

<br>

<a id="node-ay78rxa"></a>

###### Powers A^k — factoring A² = SΛ²S⁻¹
<sub>Lũy thừa A^k — phân tích A² = SΛ²S⁻¹</sub>

<p align="center"><kbd><img src="assets/0rw3rup2fxno.png" width="80%"></kbd></p>

> [!NOTE]
> Và nếu ta dùng **factorization** formula thì ta có
>
>
>
> A² = S.Λ.S⁻¹.S.Λ.S⁻¹
>
>
>
> Và S⁻¹.S = I từ đó A² = S.Λ.Λ.S⁻¹
>
>
>
> = **S.Λ^2 × S⁻¹**
>
>
>
> Như vậy qua việc phân tách A² = S.Λ^2 × S⁻¹ có thể thấy
>
>
>
> 1) **EIGENVECTOR của A²** **CÙNG LÀ EIGENVECTOR**
> **CỦA A** (VÌ S LÀ EIGENVECTOR CỦA A, nên A = S.Λ.
> S⁻¹)
>
>
>
> 2) **EIGENVALUE CỦA A² THÌ LÀ BÌNH PHƯƠNG CỦA
> EIGENVALUE CỦA A**

<br>

<a id="node-j72bfz1"></a>

###### Powers A^k — general power formula A^k = SΛ^kS⁻¹
<sub>Lũy thừa A^k — công thức lũy thừa tổng quát A^k = SΛ^kS⁻¹</sub>

<p align="center"><kbd><img src="assets/79zzfdgsd2b.png" width="80%"></kbd></p>

> [!NOTE]
> Và tương tự ta hòan toàn dễ hiểu rằng **A^k = S.Λ^K × S⁻¹** ,
> và cho ta biết **eigenvector của A mũ bao nhiêu thì nó vẫn là
> eigenvector của A**. Và eigenvalue của A^k thì bằng
> **lũy thừa k của A's eigenvalue**.
>
>
>
> Và gs cho rằng phép eigen-factorization này cho ta một
> **công cụ tuyệt vời** khi deal với **LŨY THỪA CỦA MATRIX**.
> mà hai phép factorization trước A =LU, và A = QR không làm
> được.

<br>

<a id="node-xlqordt"></a>

###### Powers A^k — motivation: convergence of A^k to zero
<sub>Lũy thừa A^k — động lực: sự hội tụ của A^k về ma trận không</sub>

<p align="center"><kbd><img src="assets/zlrfriw8sso.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs đặt vấn đề là, **có thể nào** để, khi **lũy thừa càng
> lớn** thì **matrix A ngày càng nhỏ dần về 0?**

<br>

<a id="node-yrnvi6o"></a>

###### Powers A^k — stability criterion |λ_i| 1
<sub>Lũy thừa A^k — điều kiện ổn định |λ_i| 1</sub>

<p align="center"><kbd><img src="assets/pea1k9b1hm.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì điều này sẽ **xảy ra nếu trị tuyệt đối của
> mọi eigenvalue đều nhỏ hơn 1**

<br>

<a id="node-wnlq1co"></a>

###### Diagonalizability — necessity of n independent eigenvectors
<sub>Khả năng chéo hóa — điều kiện cần có n vectơ riêng độc lập</sub>

<p align="center"><kbd><img src="assets/xad91bnk38.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhấn mạnh rằng để cho phép EIGEN-DECOMPOSITION
> factorize **A thành S × LAMDA × S⁻¹** thì **phải thỏa mãn điều
> kiện** là **A có N INDEPENDENT EIGENVECTORS.** 
>
>
>
> Cụ thể hơn là chỉ khi **n eigenvector**, tức các cols của S
> **independent** thì S mới **full-rank** và invertible **giúp S⁻¹ tồn
> tại** thì mới có phép factorization này được

<br>

<a id="node-w2dekai"></a>

###### Diagonalizability — sufficient condition: distinct eigenvalues
<sub>Khả năng chéo hóa — điều kiện đủ: các giá trị riêng phân biệt</sub>

<p align="center"><kbd><img src="assets/ogwwqco56x8.png" width="80%"></kbd></p>

> [!NOTE]
> dẫn đến gs nói về ý quan trọng đó là điều kiện để matrix A
> có N INDEPENDENT EIGENVECTORS: Đó là, nếu nó
> **CÓ N EIGENVALUES KHÁC NHAU**.
>
>
>
> Và ý này đã được mào đầu bởi ví dụ về **triangular matrix**
> có **hai eigenvector giống nhau** ở bài trước - thì ta **thấy hai
> eigenvector của nó cùng phương**, dependent.

<br>

<a id="node-82tb4xh"></a>

###### Diagonalizability — example with random matrices in MATLAB
<sub>Khả năng chéo hóa — ví dụ ma trận ngẫu nhiên trong MATLAB</sub>

<p align="center"><kbd><img src="assets/rsi02ich0m.png" width="80%"></kbd></p>

> [!NOTE]
> và gs lấy ví dụ nếu trong **mathlab** ta gọi function
> **eig(rand(10, 10))** thì nó sẽ cho ra matrix **10x10** các con
> số ngẫu nhiên, và **n eigenvector của nó sẽ khác nhau**. Khi
> đó ta sẽ có bộ **10 eigenvector INDEPENDENT**

<br>

<a id="node-1do5ouu"></a>

###### Diagonalizability — nuance: repeated eigenvalues can be diagonalizable
<sub>Khả năng chéo hóa — lưu ý: giá trị riêng lặp vẫn có thể chéo hóa</sub>

<p align="center"><kbd><img src="assets/noer1lc5ki.png" width="80%"></kbd></p>

> [!NOTE]
> Một ý quan trọng nữa là tuy nói nếu có mọi eigenvalue
> khác nhau thì  chắc chắn có n eigenvalue độc lập
>
>
>
> Nhưng **KHÔNG PHẢI CỨ CÓ REPEAT EIGENVALUES
> THÌ SẼ KHÔNG CÓ INDEPENDENT EIGENVECTORS**
>
>
>
> Mà ta p**hải check lại, vì vẫn có thể có eigenvalue giống
> nhau nhưng vẫn có (đủ bộ) eigenvector độc lập**

<br>

<a id="node-i3svf3p"></a>

###### Diagonalizability — example: identity matrix
<sub>Khả năng chéo hóa — ví dụ: ma trận đơn vị</sub>

<p align="center"><kbd><img src="assets/eascrfvn93w.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ **Identity** matrix, nxn, nó là một **triangular**
> matrix, và như đã biết các **eigenvalue** **của triangular
> matrix nằm sẵn trên đường chéo**. Vậy thì I có **n
> eigenvalue giống nhau** đều bằng 1. Nhưng gs nói rằng nó
> **VẪN CÓ ĐỦ N INDEPENDENT EIGENVECTORS**, VÀ
> THẬT RA **MỌI VECTOR ĐỀU LÀ EIGENVECTORS** 
>
>
>
> Dễ hiểu vì bất kể vector nào trong Rm=Rn (vì đây là I, số
> hàng bằng số cột, rowspace chính là columns space,
> nullspace và left nullspace chỉ có {0}) đều thỏa Ix = 1x - tức
> là đều là eigenvectors với eigenvalues = 1, nên ta **có vô số
> eigenvectors**, và mình **sẽ hiểu rằng** **DỄ DÀNG 
> CHỌN MỘT BỘ N EIGENVECTORS ĐỘC LẬP**
>
>
>
> Và trong trường hợp của I, A = I thì phép factorization sẽ là
> S⁻¹. A × S = S⁻¹. I × S = S⁻¹.S = I = **Λ**.
>
>
>
> Tức là, với I, thì **NÓ CŨNG CHÍNH LÀ Λ LUÔN**,vì
> ta cũng biết **với triangular matrix thì eigenvalue nó đã nằm
> sẵn trên đường chéo rồi**, nên nếu các vị trí khác đường
> chéo mà bằng 0 như đối với Identity matrix nói riêng hay
> diagonal matrix nói chung thì **bản thân nó chính là
> Λ LUÔN.**

<br>

<a id="node-kyxe2n7"></a>

###### Diagonalizability — example (1/3): a defective triangular matrix
<sub>Khả năng chéo hóa — ví dụ (1/3): ma trận tam giác khuyết</sub>

<p align="center"><kbd><img src="assets/lwtwkluqeif.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, gs làm lại ví dụ này,
> xét một **triangular matrix**

<br>

<a id="node-rrzsmr6"></a>

###### Diagonalizability — example (2/3): algebraic multiplicity of λ = 2
<sub>Khả năng chéo hóa — ví dụ (2/3): bội đại số của λ = 2</sub>

<p align="center"><kbd><img src="assets/n9unafyb2c.png" width="80%"></kbd></p>

> [!NOTE]
> Giải ra **hai giá trị λ đều bằng 2** (tuy **bằng nhau**
> nhưng **vẫn là 2 eigenvalues)**. mà gs nói là con đường
> đại số, **algebraic** route, **dẫn ta tới 2 eigenvalue**
>
>
>
> (Có thể không cần giải, vì ta đã nói **với triangular matrix**
> thì **eigenvalue nằm sẵn trên đường chéo** rồi)

<br>

<a id="node-g7ozwqu"></a>

###### Diagonalizability — example (3/3): geometric multiplicity defect
<sub>Khả năng chéo hóa — ví dụ (3/3): thiếu hụt bội hình học</sub>

<p align="center"><kbd><img src="assets/5wkpe7ivqna.png" width="80%"></kbd></p>

> [!NOTE]
> Sau đó t**hế vào** để có matrix **A - 2 × I** và **tìm
> nullspace** của nó (ý là vector trong nullspace, hay basis
> của nullspace của matrix (A - 2 × I) để rồi chúng cũng
> chính là eigenvector của A) thì ta thấy nullspace của (A -
> 2 × I) **chỉ có dimension = 1** (chỉ có 1 free cols = chỉ có 1
> vector trong basis).
>
>
>
> **Gs nói con đường hình học** lại dẫn ta tới **chỉ 1 vector,
> hay 2 eigenvector này DEPENDENT
>
>
>
> Tóm lại, nghĩa là ta có hai eigenvalue trùng nhau, thì
> tuy có hai eigenvector nhưng thật ra chỉ là một**

<br>

<a id="node-xlwzbiy"></a>

###### Diagonalizability — summary of defective matrices
<sub>Khả năng chéo hóa — tóm tắt về ma trận khuyết</sub>

<p align="center"><kbd><img src="assets/4lwyn0w9rz.png" width="80%"></kbd></p>

> [!NOTE]
> Nên gs nhấn mạnh là, diagonalization hay cái vụ A^k → 0
> khi k → infi nếu mọi λ đều nhỏ hơn 1, **CHỈ ĐÚNG NẾU
> MARIX A CÓ N INDEPENDENT EIGENVECTORS.**
>
>
>
> Và khi điều này không thõa mãn thì gs cho rằng ta sẽ gặp
> rắc rối. Tuy nhiên gs nói **trong thực tế thì phần lớn sẽ thỏa**

<br>

<a id="node-fmdbu9q"></a>

###### Difference equations — formulation u_{k+1} = A u_k
<sub>Phương trình sai phân — dạng tổng quát u_{k+1} = A u_k</sub>

<p align="center"><kbd><img src="assets/67by2hltn9j.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs **cho một equation** như thế này. Bắt đầu từ một
> vector **u_0**, và theo công thức **u_k+1 = Au_k**.
>
>
>
> Đại khái là gs cho biết bài sau ta sẽ bàn về **system of
> DIFFERENTIAL equation** (hệ phương trình vi phân)
>
>
>
> Còn ở đây ông gọi là system of **DIFFERENCE equation**
> (hệ phương trình sai phân)

**🔗 See also:** [Markov matrices — expansion of powers u(k) = A^k u(0) via diagonalization](./lecture_24_markow_matrices_fourier_series.md#node-iqngcv5)

<br>

<a id="node-eegruj7"></a>

###### Difference equations — expanding u_0 and first step A u_0
<sub>Phương trình sai phân — khai triển u_0 và bước đầu A u_0</sub>

<p align="center"><kbd><img src="assets/s9vh2tbemb.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì cho **u_0 là linear combination các eigenvectors** của
> A, \~u ở đây đều nằm trong cols space của A\~. Và phải chú ý
> rằng \~eigenvectors đương nhiên thuộc column space của A,
> vì Ax = λx, x  là linear combination của  các columns.\~
>
>
>
> \~Và một set n **eigenvectors độc lập nhau thì đương nhiên
> đương nhiên là\~ \~một basis của column space**\~, \~chẳng qua là
> basis đặc biệt khi chúng đều là eigenvector\~)
>
>
>
> tức u0 = c1x1+c2x2+....cnxn
>
>
>
> Thì gs hỏi **Au_0** ta được gì?
>
>
>
> **Au_0 = A(c1x1+c2x2+....cnxn)**
>
>
>
> = Ac1x1 + Ac2x2 + .... (nhân phân phối A vô)
>
>
>
> = c1Ax1+c2Ax2 +.. (vì cj là các scalar, nên đưa nó lên trước)
>
>
>
> Và như đã biết vì x1, x2... là eigenvector của A nên:
>
>
>
> Ax1 = λ1x1,
>
>
>
> Ax2 = λ2x2 ....
>
>
>
> Và do đó **Au_0 = c1λ1x1 + c2λ2x2 + .....**
>
> Note này ghi chú về việc sửa lại một HIỂU SAI NGHIÊM
> TRỌNG (dòng chữ bị gạch trong note dưới):
>
>
>
> Việc Ax = λx **thật ra chẳng cho kết luận rằng x là
> thuộc columns space**, vì sao, vì **khi λ = 0, x thuộc
> nullspace**. Vậy thì ta chỉ có thể kết luận là **mọi vector
> thuộc nullspace là eigenvectors với eigenvalue = 0**, và
> **các eigen vectors còn lại thì thuộc columns space**. Chứ
> kết luận ở note trước rằn eigenvectors đều nằm trong
> columns space LÀ SAI (Từ đó, khi có n eigenvectors độc
> lập suy ra chúng là basis của columns space CŨNG SAI
> NỐT)
>
>
>
> Mà, sửa lại cho đúng (nếu n eigenvectors độc lập) **sẽ là:
> các eigenvectors sẽ span toàn bộ Rn, that's it. Và do đó
> mọi vector u_j thuộc Rn đều được thể hiện bởi linear
> combination của eigenvectors, cho phép ta có:
>
>
>
> u_0 = c1x1+c2x2+....cnxn  nên Au_0 = A(c1x1+c2x2+....
> cnxn) (x1, x2 ...là các eigenvectors)**

<br>

<a id="node-yii6sxg"></a>

###### Difference equations — general term A^k u_0 via eigenvalues
<sub>Phương trình sai phân — số hạng tổng quát A^k u_0 theo giá trị riêng</sub>

<p align="center"><kbd><img src="assets/7e0aha832h8.png" width="80%"></kbd></p>

> [!NOTE]
> gs hỏi tiếp thế thì **sẽ như thế nào** nếu ta cứ **tiếp tục nhân kết
> quả Au_0**, tức u_1 **cho A nhiều lần** để thành A^100u_0
>
>
>
> Thử trả lời: Dễ thấy ví dụ Au_i sẽ tiếp tục là:
>
>
>
> A(c1λ1x1 + c2λ2x2 + ...) = c1λ1Ax1 + c2λ2 × Ax2 +
> ....
>
>
>
> = c1λ1λ1x1 + c2λ2λ2x2 + ....
>
>
>
> = c1λ1²x1 + c2λ2²x2 + .....
>
>
>
> Tương tự, như vậy thì có thể hiểu A^100u_0 sẽ là:
>
>
>
> **A^100u_0 = c1.λ1^100 × x1 + c2.λ2^100 × x2 + ......**

<br>

<a id="node-3mf04fl"></a>

###### Difference equations — matrix formulation u_k = S Λ^k c
<sub>Phương trình sai phân — công thức ma trận u_k = S Λ^k c</sub>

<p align="center"><kbd><img src="assets/gtx1d2qizdt.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể **thể hiện cùng qúa trình trên theo factorization**,
> bắt đầu từ u_0 chính là **Sc** (linear combination các
> eigenvectors - là các cols của S) 
>
>
>
> Từ đó **Au_0 = ASc** = (AS)c = **(SΛ)c** | (AS= SΛ)
>
>
>
> Tiếp **Au_1** = **AAu_0** = **A(SΛ)c**  = (**AS)Λc**
>
>
>
> = (SΛ)Λc = **SΛ^2c**
>
>
>
> tiếp tục vậy thì **A^100u_0 = SΛ^100c
>
>
>
> (gs ghi sai chỗ này, phải là SΛ^100c)**

<br>

<a id="node-7z5msah"></a>

###### Fibonacci sequence — problem statement for F_100 and growth
<sub>Dãy số Fibonacci — đặt bài toán tìm F_100 và tốc độ tăng</sub>

<p align="center"><kbd><img src="assets/sheoiepproa.png" width="80%"></kbd></p>

> [!NOTE]
> Ứng dụng cái này ta sẽ giải bài toán: **F100 của dãy
> Fibonacci là bao nhiêu**, và quan trọng hơn là: **con số của
> dãy này lớn nhanh đến mức nào?**

<br>

<a id="node-tzq80jq"></a>

###### Fibonacci sequence — conversion to a first-order system
<sub>Dãy số Fibonacci — chuyển về hệ phương trình cấp một</sub>

<p align="center"><kbd><img src="assets/r1u8fp3ahl.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là gs nói về việc **chuyển bài toán gốc
> thành bài toán này**. Đặt **u_k = [F_k+1 F_k]ᵀ**
>
>
>
> bài toán gốc ở đây là vì để xác định một số trong dãy Fibonacci
> thì nó là t**ổng của hai số trước đó**: **F_k+1 = F_k + F_k-1**. 
> **mà trong đó** **F_k lại là hàm số phụ thuộc F_k-1**. Nên ta có
> một **second-order equation** (là khi mà ta có một item phụ
> thuộc 2 item trước đó, mà Fibonacci là một điển hình. Mở rộng
> ra third-order equation thì khi một item phụ thuộc 3 preceding
> items)
>
>
>
> Nhưng bằng cách đặt **u_k = [F_k+1 F_k]ᵀ** thì dãy số sẽ trở
> thành (0, 1), (1, 1), (1, 2) ...trong đó u_k+1 chỉ cần depend u_k 
> bài toán trở thành **system of first order equations**.
>
>
>
> Và bất cứ khi nào ta có một system of equations thì ta luôn
> có thể express nó ở dạng matrix: 
>
>
>
> **u_k+1 sẽ có thể được thể hiện bởi một matrix nhân u_k.**
>
>
>
> Gs hỏi matrix đó sẽ là gì?

<br>

<a id="node-7u9dic7"></a>

###### Fibonacci sequence — system matrix formulation
<sub>Dãy số Fibonacci — biểu diễn ma trận của hệ</sub>

<p align="center"><kbd><img src="assets/cpd9y9fc7od.png" width="80%"></kbd></p>

<br>

<a id="node-rvklrud"></a>

###### Fibonacci sequence — first-order matrix system confirmed
<sub>Dãy số Fibonacci — xác nhận hệ ma trận cấp một</sub>

<p align="center"><kbd><img src="assets/4b4wcxix0vh.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct. như vậy ta đã chuyển bài toán từ  **second
> order equation** thành một **system các first order equation**.
>
>
>
> Nói F_k+2 = F_k+1 + F_k là second order equation là bởi
> F_k+2 phụ thuộc F_k+1 và F_k, trong đó F_k+1 lại cũng
> phụ thuộc F_k.
>
>
>
> Bằng cách chuyển thành vector, cho phép kiểu như mô tả
> quy luật của Fibonacci bằng quan hệ chỉ giữa u_k+1 và
> u_k gọi là first order equation. (đại khái là vậy)

<br>

<a id="node-34n3b37"></a>

###### Fibonacci sequence — trace and determinant of system matrix
<sub>Dãy số Fibonacci — vết và định thức của ma trận hệ</sub>

<p align="center"><kbd><img src="assets/msywiodb6sm.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, ta sẽ như thường lệ, **tìm** **eigenvalues** bằng
> cách **solve characteristic equation**: **det (A - λI) = 0.** 
>
>
>
> Thế thì gs đề nghị ta hãy **nhận xét về eigenvalue
> trước** cả khi giải ra nó. Đó là **tổng của nó sẽ là trace**
> = **tổng các giá trị trên đường chéo** = 1
>
>
>
> (Chú ý, **trace luôn là tổng giá trị trên đường chéo**,
> trace vẫn luôn bằng tổng các eigenvalues, và khi matrix
> là triagular thì eigenvalues CHÍNH LÀ CÁC GIÁ TRỊ
> ĐƯỜNG CHÉO)
>
>
>
> và t**ích của chúng sẽ là determinant, = -1**

<br>

<a id="node-8u37bn9"></a>

###### Fibonacci sequence — solving the characteristic equation
<sub>Dãy số Fibonacci — giải phương trình đặc trưng</sub>

<p align="center"><kbd><img src="assets/2qvamj687ah.png" width="80%"></kbd></p>

> [!NOTE]
> giải ra ta có **hai giá trị EIGENVALUE
> KHÁC NHAU**

<br>

<a id="node-1o7nje7"></a>

###### Fibonacci sequence — confirming two independent eigenvectors
<sub>Dãy số Fibonacci — xác nhận hai vectơ riêng độc lập</sub>

<p align="center"><kbd><img src="assets/45ew3ch2gvb.png" width="80%"></kbd></p>

> [!NOTE]
> từ đó gs cho biết c**hắc chắn ta sẽ có 2**
> **INDEPENDENT eigenvector**

<br>

<a id="node-8rnbawl"></a>

###### Fibonacci sequence — asymptotic growth rate by dominant eigenvalue
<sub>Dãy số Fibonacci — tốc độ tăng tiệm cận theo giá trị riêng trội</sub>

<p align="center"><kbd><img src="assets/4jdp47tznv6.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đây ta đã có thể trả lời ý thứ hai của câu hỏi đó là
> **dãy số này sẽ lớn nhanh đến mức nào**.
>
>
>
> Thì như ví dụ trước ta đã biết nó sẽ **phụ thuộc vào
> eigenvalue**, trong trường hợp này là **cái có giá trị lớn
> hơn 1 (1,618)**. Và tuy không biết chính xác nhưng ta có thể chắc
> chắn là nó sẽ **gần bằng một hàng số nào đó c1 nhân với
> λ1^100 (c1 sẽ tìm nhờ u_0)**
>
>
>
> Và có nghĩa là nó sẽ **tăng lên theo factor là λ1** tức là cứ
> **mỗi lần nó lại lớn gấp (xấp xỉ) λ1 lần * giá trị trước**
> đó.

<br>

<a id="node-mfpw03f"></a>

###### Fibonacci sequence — decay of the second eigenvalue component
<sub>Dãy số Fibonacci — sự triệt tiêu của thành phần giá trị riêng thứ hai</sub>

<p align="center"><kbd><img src="assets/pr8hnd46bxf.png" width="80%"></kbd></p>

> [!NOTE]
> Sở dĩ ta **chỉ nói nó phụ thuộc cái eigenvalue thứ nhất** là
> **bởi cái eigenvalue kia nhỏ hơn 1 (0.618)**, dẫn đến là **nó sẽ
> nhỏ về 0 rất nhanh**

<br>

<a id="node-8ck241p"></a>

###### Fibonacci sequence — computing eigenvectors x_1 and x_2
<sub>Dãy số Fibonacci — tính các vectơ riêng x_1 và x_2</sub>

<p align="center"><kbd><img src="assets/6gm62wdhwwq.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, để trả lời câu hỏi **tìm F100**, ta sẽ tiếp tục với việc
> dùng hai giá trị eigenvalue để **tìm hai eigenvector x1, x2**

<br>

<a id="node-7m7jlkz"></a>

###### Fibonacci sequence — defining initial condition vector u_0
<sub>Dãy số Fibonacci — xác định vectơ điều kiện ban đầu u_0</sub>

<p align="center"><kbd><img src="assets/pn4mzl7w02d.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta cũng cần **u_0**, nó sẽ
> là [F1, F0] = [1 0]

<br>

<a id="node-gn2ql0k"></a>

###### Fibonacci sequence — solving for coefficients to compute u_100
<sub>Dãy số Fibonacci — tìm hệ số để tính u_100</sub>

<p align="center"><kbd><img src="assets/kph4nsavgep.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có thể **dùng u_0** = c1 × x1 + c2 × x2 **để tìm c1, c2**.
>
>
>
> Và khi đó, u_100 chính là **c1λ1^100x1 + c2λ2^100x2**

<br>

<a id="node-u0perki"></a>

###### Fibonacci sequence — summary of method for difference systems
<sub>Dãy số Fibonacci — tóm tắt phương pháp cho hệ sai phân</sub>

<p align="center"><kbd><img src="assets/mj8fmgzfgad.png" width="80%"></kbd></p>

> [!NOTE]
> tóm lại ý tưởng cốt lõi của bài toán này đó là: Khi có
> một thứ gì đó **tăng lên theo thời gian bởi một first
> order equation system** bắt đầu **từ một giá trị ban đầu u_0**.
>
>
>
> Thì chìa khóa là ta **cần tìm eigenvalues của matrix A**
> **đứng sau quan hệ giữa u_k và u_0** Và nó sẽ cho ta biết
> chuyện gì thật sự xảy ra.
>
>
>
> Sau đó ta sẽ **viết u_0 dưới dạng linear combination
> của eigen-vectors**. Khi đó, ta sẽ **có thể có được u_k tính
> theo λ_j^k, c_j, x_j**
>
> Ôn nhanh như sau:
>
>
>
> Dựa vào A = S.Λ.S⁻¹ dẫn tới 
>
>
>
> u_1 = S.Λ.S⁻¹ u_0 
>
>
>
> u_2 = Au_1 = S.Λ.S⁻¹ S.Λ.S⁻¹ u_0 = S.Λ^2S⁻¹ u_0
>
>
>
> tương tự sẽ dễ thấy u_k = S.Λ^k × S⁻¹ u_0
>
>
>
> Tiếp ta sẽ có u_0 = Sc, điều này là bởi ta bắt đầu với việc
> đặt điều kiện hoặc giả định là ta có **N INDEPENDENT
> EIGENVECTORS nan CHÚNG SẼ SPAN TOÀN BỘ RN**,
> nên đương nhiên một vector u nào thuộc Rn cũng sẽ  có thể
> được represent bởi linear combination bởi eigenvectors
>
>
>
> (chú ý là, đã nói ở note (theo link) rằng, điều này không mắc
> mớ gì dẫn tới kết luận về column space hay nullspace nhé)
>
>
>
> Từ đó, nhờ biết u0 (ví dụ như hai giá trị đầu tiên của Fibonacci)
> ta sẽ giải ra c từ u0 = Sc
>
>
>
> thành ra u_k trở thành S.Λ. S⁻¹ Sc = S.Λ.c
>
>
>
> Như vậy để tìm u_k thì việc tìm S, và eigenvalues của A là
> xong, còn c thì dựa vào giá trị u_0: u_0 = Sc → tính được c.

<br>

