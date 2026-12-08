# Lecture 26: Complex Matrices; Fast Fourier Transform

📊 **Progress:** `27` Notes | `30` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**28 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 28 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Complex vectors and Hermitian inner product** · Vector phức và tích vô hướng Hermitian |
| 1 | [Complex vectors — introduction: complex versus real matrices](#node-aie1l09)<br><sub>Vector phức — mở đầu: ma trận phức so với ma trận thực</sub> |
| 2 | [Complex vectors — motivation: failure of standard dot product for length](#node-y9jhqqw)<br><sub>Vector phức — động lực: độ dài theo tích vô hướng chuẩn bị sai</sub> |
| 3 | [Complex vectors — definition: vector length via conjugate transpose](#node-lg4l87s)<br><sub>Vector phức — định nghĩa: độ dài vector qua chuyển vị liên hợp</sub> |
| 4 | [Complex vectors — definition: hermitian conjugate transpose z^H](#node-m9lvefj)<br><sub>Vector phức — định nghĩa: chuyển vị liên hợp Hermitian z^H</sub> |
| 5 | [Complex vectors — definition: inner product y^H x in Cⁿ](#node-1jw73fo)<br><sub>Vector phức — định nghĩa: tích vô hướng y^H x trong Cⁿ</sub> |
| | **Hermitian and unitary matrices** · Ma trận Hermitian và ma trận unitary |
| 6 | [Hermitian & unitary matrices — definition: hermitian matrix A^H = A](#node-kd1r9bg)<br><sub>Ma trận Hermitian & unitary — định nghĩa: ma trận Hermitian A^H = A</sub> |
| 7 | [Hermitian & unitary matrices — definition: orthogonality and Q^H Q = I](#node-7bpll1r)<br><sub>Ma trận Hermitian & unitary — định nghĩa: tính trực giao và Q^H Q = I</sub> |
| 8 | [Hermitian & unitary matrices — definition: unitary matrices](#node-l9557za)<br><sub>Ma trận Hermitian & unitary — định nghĩa: ma trận unitary</sub> |
| | **Definition of the Fourier matrix** · Định nghĩa ma trận Fourier |
| 9 | [Fourier matrix — definition: matrix entries w^(jk)](#node-n9l3778)<br><sub>Ma trận Fourier — định nghĩa: các phần tử w^(jk)</sub> |
| 10 | [Fourier matrix — definition: root of unity w = e^(i 2π/n)](#node-z728u2n)<br><sub>Ma trận Fourier — định nghĩa: nghiệm đơn vị w = e^(i 2π/n)</sub> |
| 11 | [Fourier matrix — derivation: euler formula and unit circle roots](#node-we8qte9)<br><sub>Ma trận Fourier — suy dẫn: công thức Euler và nghiệm trên đường tròn</sub> |
| 12 | [Fourier matrix — example: n = 4 and w = i](#node-r1yyuq8)<br><sub>Ma trận Fourier — ví dụ: trường hợp n = 4 và w = i</sub> |
| | **Orthogonality of the Fourier matrix** · Tính trực giao của ma trận Fourier |
| 13 | [Orthogonality of F_n — example: column orthogonality of F₄](#node-1beluvt)<br><sub>Tính trực giao của F_n — ví dụ: tính trực giao các cột của F₄</sub> |
| 14 | [Orthogonality of F_n — method: normalizing columns to obtain unitary matrix](#node-9b90u8s)<br><sub>Tính trực giao của F_n — phương pháp: chuẩn hóa cột để thành unitary</sub> |
| 15 | [Orthogonality of F_n — property: relation F₄^H F₄ = 4 I](#node-d1tgf2y)<br><sub>Tính trực giao của F_n — tính chất: hệ thức F₄^H F₄ = 4 I</sub> |
| | **FFT matrix factorization** · Phân tích ma trận FFT |
| 16 | [FFT factorization — connection: relating (w₆₄)² to w₃₂](#node-z7e5240)<br><sub>Phân tích FFT — mối liên hệ: quan hệ giữa (w₆₄)² và w₃₂</sub> |
| 17 | [FFT factorization — motivation: three-factor product reducing operations](#node-73zs2ju)<br><sub>Phân tích FFT — động lực: tích 3 ma trận giúp giảm phép tính</sub> |
| 18 | [FFT factorization — definition: role of permutation matrix P](#node-2035e0t)<br><sub>Phân tích FFT — định nghĩa: vai trò của ma trận hoán vị P</sub> |
| 19 | [FFT factorization — mechanism: separating odd and even components](#node-ev3lhc0)<br><sub>Phân tích FFT — cơ chế: tách các phần tử chỉ số lẻ và chẵn</sub> |
| 20 | [FFT factorization — mechanism: applying block F₃₂ to partitioned vector](#node-c5thkf0)<br><sub>Phân tích FFT — cơ chế: áp dụng khối F₃₂ lên vector đã chia</sub> |
| 21 | [FFT factorization — detail: separate action of top and bottom blocks](#node-xukl0n8)<br><sub>Phân tích FFT — chi tiết: tác động riêng biệt của khối trên và dưới</sub> |
| 22 | [FFT factorization — structure: left-hand block matrix with D and I](#node-1nmjucu)<br><sub>Phân tích FFT — cấu trúc: ma trận khối bên trái chứa D và I</sub> |
| 23 | [FFT factorization — analysis: one-step operation count reduction](#node-warcuq1)<br><sub>Phân tích FFT — phân tích: số phép tính giảm sau một bước</sub> |
| 24 | [FFT factorization — summary: complete matrix factorization formula](#node-pb8694c)<br><sub>Phân tích FFT — tổng kết: công thức phân tích ma trận đầy đủ</sub> |
| | **Fast Fourier Transform complexity** · Độ phức tạp của Fast Fourier Transform |
| 25 | [FFT complexity — idea: recursive speedup of Fourier transform](#node-ardhxk0)<br><sub>Độ phức tạp FFT — ý tưởng: tăng tốc biến đổi Fourier bằng đệ quy</sub> |
| 26 | [FFT complexity — method: recursive factorization of half-size blocks](#node-mm2dyn7)<br><sub>Độ phức tạp FFT — phương pháp: phân tích đệ quy các khối nửa kích thước</sub> |
| 27 | [FFT complexity — result: reduction from n² to (1/2)n log₂(n)](#node-pzzb2lc)<br><sub>Độ phức tạp FFT — kết quả: giảm từ n² xuống (1/2)n log₂(n)</sub> |
| 28 | [FFT complexity — example: performance gain for n = 1024](#node-2yars8v)<br><sub>Độ phức tạp FFT — ví dụ: hiệu quả tính toán với n = 1024</sub> |

</details>

---

<a id="node-o685qrv"></a>

<br>

<a id="node-aie1l09"></a>

## Complex vectors — introduction: complex versus real matrices
<sub>Vector phức — mở đầu: ma trận phức so với ma trận thực</sub>

<p align="center"><kbd><img src="assets/389ja1rroww.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này ta sẽ **làm việc với complex matrix**
> và sẽ thấy có một số thay đổi khi so với real matrix

<br>

<a id="node-y9jhqqw"></a>

### Complex vectors — motivation: failure of standard dot product for length
<sub>Vector phức — động lực: độ dài theo tích vô hướng chuẩn bị sai</sub>

<p align="center"><kbd><img src="assets/u9phn9y5qe.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, đầu tiên, là nếu ta deal với vector trong **Cⁿ** (tức là không gian vector có **n dimension** nhưng các **giá trị là complex**, thay vì chỉ là số thực R)
>
>
>
> Đại khái là ta sẽ cần **điều chỉnh chút xíu** khi nói về **length** **của vector**. Như có thể thấy, **nếu là Rⁿ**, length của vector là **dot product của vector với chính nó uᵀu**.
>
>
>
> Tuy nhiên v**ới Cⁿ vector**, điều này không đúng. Đơn cử một ví dụ trong C², vector u = \[1, i\] tức là hai phần tử của nó là 1 + 0 × i và 0 + 1 × i. Khi đó uᵀu sẽ là 1 × 1 + i × i = 1 + −1 (vì i² = -1) Khi đó uᵀu = 0, dù rằng rõ ràng chiều dài vector hoàn toàn không phải là bằng 0.
>
>
>
> Do đó, **cần phải thay đổ**i, và như bữa trước ta đã gặp, bằng **cách dùng conjugate** (**số phức liên hợp)**

<br>

<a id="node-lg4l87s"></a>

#### Complex vectors — definition: vector length via conjugate transpose
<sub>Vector phức — định nghĩa: độ dài vector qua chuyển vị liên hợp</sub>

<p align="center"><kbd><img src="assets/5wzvpmst6dy.png" width="80%"></kbd></p>

> [!NOTE]
> **Khi định nghĩa length** bằng **z_barᵀz**, thì nó trở thành 
> đúng ví dụ **u_barᵀu** = 1 × 1 - i × i = 1 + 1 = 2

<br>

<a id="node-m9lvefj"></a>

##### Complex vectors — definition: hermitian conjugate transpose z^H
<sub>Vector phức — định nghĩa: chuyển vị liên hợp Hermitian z^H</sub>

<p align="center"><kbd><img src="assets/o3st9lb2u5e.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta gọi việc **transpose** đồng thời **conjugate** z_barᵀ là
> **Hermitian** z^H

<br>

<a id="node-1jw73fo"></a>

###### Complex vectors — definition: inner product y^H x in Cⁿ
<sub>Vector phức — định nghĩa: tích vô hướng y^H x trong Cⁿ</sub>

<p align="center"><kbd><img src="assets/yxqzkb32qid.png" width="80%"></kbd></p>

> [!NOTE]
> Và tương tự với **inner product giữa hai vector khác nhau**
> cũng vậy, **với real value vector thì nó là yᵀx**, nhưng với
> complex vector thì như đã nói, ta sẽ dùng conjugate. Và
> **inner product giữa y và x** sẽ là: **y_barᵀx**, hay **yHx**
> (đọc là "y_Hermit" = vừa transpose vừa lấy conjugate)

<br>

<a id="node-kd1r9bg"></a>

###### Hermitian & unitary matrices — definition: hermitian matrix A^H = A
<sub>Ma trận Hermitian & unitary — định nghĩa: ma trận Hermitian A^H = A</sub>

<p align="center"><kbd><img src="assets/jyqa0m5heb.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tương tự, **với complex matri**x, tính chất
> symmetric không còn chỉ thể hiện bởi **Aᵀ = A**, mà phải
> là **vừa transpose vừa conjugate**. Tức A_barᵀ hay
>
>
>
> **A_barT = A_hermit = A**.
>
>
>
> Ví dụ với matrix này. Có thể thấy khi "hermite", hai
> số trên đường chéo vẫn giữ nguyên, vì phần ảo của
> chúng bằng 0, nên conjugate của chúng cũng vẫn
> là chúng thôi. Còn 3+i, khi hermite, để chuyển
> xuống dưới đường chéo thì nó sẽ thành  3-i. Ngược
> lại 3-i sẽ thành 3+i.
>
>
>
> Nói chung, với **complex matrix thì đây mới là
> symmetric** chứ không phải là [[2 3+i][3+i 5]]

<br>

<a id="node-7bpll1r"></a>

###### Hermitian & unitary matrices — definition: orthogonality and Q^H Q = I
<sub>Ma trận Hermitian & unitary — định nghĩa: tính trực giao và Q^H Q = I</sub>

<p align="center"><kbd><img src="assets/ux2b02w5ig.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, với **perpendicular** cũng vậy, trong complex vector
> / matrix. **Thay vì nói rằng qᵀq = 0** thì chúng perpendicular,
> thì nay sẽ là **qHq = 0**
>
>
>
> Và với orthogonal matrix Q mang giá trị complex thì ta sẽ có
> **Q_hermitQ = I thay vì QᵀQ = I**.
>
>
>
> Nói chung đây chỉ là **những thay đổi chút xíu khi ta deal với
> complex vector / matrix** thay vì real vector matrix

<br>

<a id="node-l9557za"></a>

###### Hermitian & unitary matrices — definition: unitary matrices
<sub>Ma trận Hermitian & unitary — định nghĩa: ma trận unitary</sub>

<p align="center"><kbd><img src="assets/t8rkwcb9ufm.png" width="80%"></kbd></p>

> [!NOTE]
> Và người ta thường dùng từ khác, thay cho orthogonal
> trong trường hợp complex matrix: **Unitary**

<br>

<a id="node-n9l3778"></a>

###### Fourier matrix — definition: matrix entries w^(jk)
<sub>Ma trận Fourier — định nghĩa: các phần tử w^(jk)</sub>

<p align="center"><kbd><img src="assets/bla7i7wlxw5.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ tìm hiểu qua **một complex matrix quan
> trọng** nhất: **Fourier matrix**.
>
>
>
> Dạng tổng quát của nó là thế này: phần tử thứ i, j là
> **w^(i × j)** với **i, j bắt đầu từ 0 đến n-1**
>
>
>
> Ví dụ cột 1 (với j=0, i = 0,1,...) đương nhiên i × j = 0, thành
> ra mọi component của cột 1 đều là w^0 = 1
>
>
>
> Tương tự hàng 1 cũng vậy (i=0, j=0,1,2...)
>
>
>
> Cột 2: j=1, i=0,1,2... ⇒ cột 2 sẽ là w^0=1, w^1=w, w², w³...
>
>
>
> Cột 3: j=2, i=0,1,2... ⇒ cột 3 sẽ là w^0=1, w², w⁴...
>
>
>
> Cột 4: j=3, i=0,1,2... ⇒ cột 4 sẽ là 1, w³, w^6

<br>

<a id="node-z728u2n"></a>

###### Fourier matrix — definition: root of unity w = e^(i 2π/n)
<sub>Ma trận Fourier — định nghĩa: nghiệm đơn vị w = e^(i 2π/n)</sub>

<p align="center"><kbd><img src="assets/sh4gve5g51r.png" width="80%"></kbd></p>

> [!NOTE]
> Và trong đó w là một con số đặc biệt: **wⁿ = 1**, và
> vì vậy w sẽ là **e^i × 2π/n**. Note sau sẽ giải thích vì sao.

<br>

<a id="node-we8qte9"></a>

###### Fourier matrix — derivation: euler formula and unit circle roots
<sub>Ma trận Fourier — suy dẫn: công thức Euler và nghiệm trên đường tròn</sub>

<p align="center"><kbd><img src="assets/b5mne31hin.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì với complex number ta nhớ là **có thể biểu diễn w
> theo công thức Euler**: w = **e^iθ** và cũng bằng **cos(θ) +
> i × sin(θ)** (Cần bổ sung kiến thức về complex number)
>
>
>
> Vậy thì **w là số mà wⁿ = 1**,
>
>
>
> ⇔ **(e^iθ)^n = 1** ⇔ **e^iθn = 1**
>
>
>
> Đặt α = θn thì
>
>
>
> e^i**θn** = 1 ⇔ e^i**α** = 1
>
>
>
> ⇔ cos(α) + i × sin(α) = 1
>
>
>
> ⇒ α = 2π ⇒ **θ = 2π/n**
>
>
>
> Vậy **w = e^i × 2π/n là công thức tổng quát của w**
>
>
>
> Và v**ới các n khác nhau thì nó sẽ là các điểm trên unit
> circle**
>
> Cần bổ sung kiến thức về
> complex number

<br>

<a id="node-r1yyuq8"></a>

###### Fourier matrix — example: n = 4 and w = i
<sub>Ma trận Fourier — ví dụ: trường hợp n = 4 và w = i</sub>

<p align="center"><kbd><img src="assets/uf664rshkd.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ, n = 4, thì w là số complex sao cho w⁴ = 1, từ đó
> ta sẽ tìm cụ thể w là số mấy khi n = 4 như sau.
>
>
>
> Từ dạng khái quát của complex number w:
>
>
>
>  khi n = 4 thì
>
>
>
> w = e^i × 2π/n= e^i × 2π/4 = **e^i*(π/2)** 
>
>
>
> Và lắp vào công thức e^i*θ = cosθ + i × sinθ ta có: 
>
>
>
> e^i*(π/2) = cos(π/2) + i × sin(π/2) = 0 + i × 1 = **i**
>
>
>
> **Tức là với n = 4 thì w chính là i. 
>
>
>
> để rồi ta thử check lại xem có phải w⁴ = 1 không.**
>
>
>
> thì rõ ràng i² = -1, i³ = i × i² = i(-1) = -i, i⁴ = i × i³ = i*(-i) 
> = -i² = -(-1) = **1
>
>
>
> Vậy là đúng.**

<br>

<a id="node-1beluvt"></a>

###### Orthogonality of F_n — example: column orthogonality of F₄
<sub>Tính trực giao của F_n — ví dụ: tính trực giao các cột của F₄</sub>

<p align="center"><kbd><img src="assets/zddw6qvrutj.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có F4 (khi n = 4, như mới nói, w = i)
>
>
>
> Nên hàng 1, cột 1 bằng 1 hết biết rồi, vì đều bằng w^0 = 1
>
>
>
> Còn cột 1 sẽ là: i^0 = **1**, i^1 = **i**, i² = **-1**, i³ = i × i² = **-i, 
> i⁴ = i²*i² = (-1)(-1) = 1...**
>
>
>
> Nên cột 1 sẽ là **0, i, -1, -i, 1...**
>
>
>
> Cột 2 sẽ là: i^0=**1**, i²= **-1**, i⁴= **1, i^6 = -1,...**
>
>
>
> Và gs cho biết matrix này có **các ORTHOGONAL COLUMNS**:
>
>
>
> Ví dụ lấy cột 2 inner product với cột 4, nhớ rằng ta
> **đang làm việc với complex vector** nên **inner product
> thật ra là [cột 2]_ hermit.[cột 4]** 
>
>
>
> Tức là **transpose** cột 2  và **conjugate (đổi dấu phẩn ảo**) rồi 
> nhân với cột 4
>
>
>
> Kết quả sẽ là 0

<br>

<a id="node-9b90u8s"></a>

###### Orthogonality of F_n — method: normalizing columns to obtain unitary matrix
<sub>Tính trực giao của F_n — phương pháp: chuẩn hóa cột để thành unitary</sub>

<p align="center"><kbd><img src="assets/x03blz3afai.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể **chia cho 2 để có các ORTHONORMAL
> columns**, khi đó matrix là **ORTHOGONAL MATRIX
> (vì square matrix có các column orthonormal)**

<br>

<a id="node-d1tgf2y"></a>

###### Orthogonality of F_n — property: relation F₄^H F₄ = 4 I
<sub>Tính trực giao của F_n — tính chất: hệ thức F₄^H F₄ = 4 I</sub>

<p align="center"><kbd><img src="assets/x5cn7tfm6bo.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta như đã biết với orthogonal matrix Q, QᵀQ = I.
> Nên **F4_hermit × F4 = I**

<br>

<a id="node-z7e5240"></a>

###### FFT factorization — connection: relating (w₆₄)² to w₃₂
<sub>Phân tích FFT — mối liên hệ: quan hệ giữa (w₆₄)² và w₃₂</sub>

<p align="center"><kbd><img src="assets/k6m45445bu.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs bắt đầu nói về cái hay ho của **Fourier**
> matrix. Đó là **(w64)^2 sẽ chính là w32**
>
>
>
> với w64 chính là phần tử của matrix F64 (đương nhiên
> là một 64x64 matrix). 
>
>
>
> Còn w32 là phần tử của F32 - là một 32x32 matrix.
>
>
>
> Và đây cho ta **connection** giữa hai matrix **F64 và F32**

<br>

<a id="node-73zs2ju"></a>

###### FFT factorization — motivation: three-factor product reducing operations
<sub>Phân tích FFT — động lực: tích 3 ma trận giúp giảm phép tính</sub>

<p align="center"><kbd><img src="assets/ag7d7dep3kg.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây là connection: Đại khái là, **F64 có thể được phân
> tách thành một product của 3 matrix**. Trong đó matrix ở
> giữa **cấu thành bởi 2 F32 matrix**.
>
>
>
> Ý tưởng chính đó là, giả sử khi ta phải **nhân với một
> matrix F64**, thì ta **cần 64² phép tính multiplication**.
>
>
>
> (Ví dụ nhân matrix A với vector x, dễ thấy mỗi phần tử của
> vector kết quả sẽ là dot product của c với một hàng của
> matrix A, bao gồm 64 phép nhân, và có 64 hàng nên tổng
> cộng là 64² phép nhân
>
>
>
> Thì, **bằng cách phân tách** này, ta sẽ **chỉ tốn ít hơn**
> thay vì 64² phép tính mà thôi, vì matrix ở giữa tạm hiểu
> là có 1 nửa là zero rồi.
>
>
>
> Điều này dễ thấy, dùng lại matrix A nói trên, vì đã phân
> tách thành BCD với Bê Đê chưa biết sẽ nói sau, còn C thì
> có dạng gồm hai matrix F32 như vậy thì có nghĩa là mỗi
> hàng của nó chỉ có một nửa là khác 0, một nửa là bằng 0.
> Nên dễ hiểu khi nhân với vector x, đại khái là sẽ giảm một
> nửa phép tính (đương nhiên còn phải xét đến hai matrix
> Bê Đê nhưng đại khái là vậy)

<br>

<a id="node-2035e0t"></a>

###### FFT factorization — definition: role of permutation matrix P
<sub>Phân tích FFT — định nghĩa: vai trò của ma trận hoán vị P</sub>

<p align="center"><kbd><img src="assets/po3u3elvn6.png" width="80%"></kbd></p>

> [!NOTE]
> Ở bên phải **sẽ là một Permutation matrix**, nó làm nhiệm
> vụ là **sắp xếp lại các phần tử của x** (ý là khi nhân F4x
> thì sẽ bằng nhân {tích của 3 cái matrix này} cho x, thì đầu
> tiên đương nhiên x sẽ được **"tiếp xúc" với Permutation
> matrix trước**
>
>
>
> Ôn lại lại Permutation matrix, ta đã biết nó cơ bản là
> matrix I được đổi chỗ các row, và ko liên quan nhưng nói
> luôn, nó sẽ có det = + hoặc -1 tùy số lần switch row là chẵn
> hay lẻ (dựa vào tính chất của determinant, là khi switch
> row thì det đổi dấu)

<br>

<a id="node-ev3lhc0"></a>

###### FFT factorization — mechanism: separating odd and even components
<sub>Phân tích FFT — cơ chế: tách các phần tử chỉ số lẻ và chẵn</sub>

<p align="center"><kbd><img src="assets/ljtjjhlzn4i.png" width="80%"></kbd></p>

> [!NOTE]
> Và cụ thể P sẽ **xếp các component ở vị trí lẻ của x lên
> trên**, và những component ở **vị trí chẵn xuống dưới**
>
>
>
> Để dễ hiểu ta sẽ dùng "góc nhìn row" khi nhân P với x, đó
> là ta coi x như matrix có 1 cột, n hàng. Thì khi nhân Px mỗi
> hàng của P, ví dụ hàng 1, p1 khi nhân với x sẽ tạo một linear
> combination của các hàng của x, với coefficient là các
> component của p1.
>
>
>
> Thành ra, nếu P có giá trị như hiện tại, p1x sẽ = 1 × x1 + 0 × x2
> +.. 0 × xn và kết qủa là x1, mang ý nghĩa là "P giữ nguyên,
> không động tới x1"
>
>
>
> Nhưng qua hàng 2 của P, gọi là p2, nó có giá trị theo thầy
> đang viết chính là (0,0,1,0,...0). Khi đó nhân với x, nó sẽ cho
> ra x3 Và như vậy P khi nhân với x, nó đã thay x2 (trong
> vector x) bằng x3 (trong vector Px)
>
>
>
> Tiếp tục như vậy, thì đến nửa sau, ví dụ hàng 10 của P là (0,
> 1,0,..0) thì nhân với x mới cho ra x2.
>
>
>
> Vậy có nghĩa là, khi nhân với P, nó đã đảo vị trí của các
> phần tử của x, để x1, x3, x5... nằm trên, rồi mới tới x2, x4, ...
> .
>
>
>
> Do đó mới nói P sắp xếp lại để xếp các component ở vị trí lẻ
> của x lên trên, và những component ở vị trí chẵn xuống
> dưới

<br>

<a id="node-c5thkf0"></a>

###### FFT factorization — mechanism: applying block F₃₂ to partitioned vector
<sub>Phân tích FFT — cơ chế: áp dụng khối F₃₂ lên vector đã chia</sub>

<p align="center"><kbd><img src="assets/9zsrcxoy2ws.png" width="80%"></kbd></p>

> [!NOTE]
> sau đó kiểu như nó sẽ **apply mỗi F32 với mỗi phần
> riêng biệt**. Và cuối cùng bỏ vào lại.
>
>
>
> Là sao? Có nghĩa là sau khi Px (nhắc lại, matrix A ban
> đầu, là một F64 matrix) được phân tách thành BCD.
>
>
>
> Nên nhân A cho x: Ax sẽ = BCDx = BC(Dx)
>
>
>
> Rồi, BCD là đặt tên vậy thôi, chứ D là một Permutation
> matrix, gs gọi nó là P. Vậy Ax = BCPx.
>
>
>
> Để tính phép nhân này, đương nhiên ta sẽ tính Px trước,
> sau đó nhân kết quả Px (là vector có giá trị y như x, chỉ
> có cái là đổi chỗ, xếp mấy thằng lẻ lên đầu, mấy thằng
> chẵn xuống dưới: để từ (x1,x2,x3...) .thành (x1,x3,....x2,x4..)
>
>
>
> Thế thì khi nhân Px cho C, mà C có dạng là matrix có 2 cái
> cục F32 như nãy đã nói, thì đương nhiên, nhìn theo góc nhìn
> row khi nhân matrix cho vector ta cũng sẽ thấy cái cục F32
> ở trên sẽ apply cho một nửa trên của x, tức là các entries số
> lẻ. và cái cục F32 ở dưới sẽ apply cho nửa dưới của x, là
> các entries số chẵn.

<br>

<a id="node-xukl0n8"></a>

###### FFT factorization — detail: separate action of top and bottom blocks
<sub>Phân tích FFT — chi tiết: tác động riêng biệt của khối trên và dưới</sub>

<p align="center"><kbd><img src="assets/prhxaocubf.png" width="80%"></kbd></p>

> [!NOTE]
> có thể hiểu điều này, rõ ràng là **F32 ở "trên"** sẽ **chỉ
> "apply" với nửa trên của x** (x này là kết qủa sau khi
> đã được xắp xếp lại bởi P). Và **F32 ở dưới** sẽ chỉ
> **"apply" với nửa dưới cuả x** ứng với các item có index
> chẵn trong x ban đầu

<br>

<a id="node-1nmjucu"></a>

###### FFT factorization — structure: left-hand block matrix with D and I
<sub>Phân tích FFT — cấu trúc: ma trận khối bên trái chứa D và I</sub>

<p align="center"><kbd><img src="assets/m0kvimnw80g.png" width="80%"></kbd></p>

> [!NOTE]
> Và **matrix bên trái** bao gồm các **Identity** và
> **D** (là diagonal matrix) sẽ **làm nhiệm vụ "Sắp xếp lại"**

<br>

<a id="node-warcuq1"></a>

###### FFT factorization — analysis: one-step operation count reduction
<sub>Phân tích FFT — phân tích: số phép tính giảm sau một bước</sub>

<p align="center"><kbd><img src="assets/vvq759wsnl.png" width="80%"></kbd></p>

> [!NOTE]
> và ta sẽ thấy việc **nhân với P hay các I matrix không "
> tốn"**, thành ra tốn kém các phép tính toán sẽ c**hỉ rơi
> vào khi ta tính với F32**, (2 cái, mỗi cái tốn 32² phép
> tính).
>
>
>
> Và khi nhân với Diagonal matrix chỉ tốn có 32 (?)
>
>
>
> Chỗ này chưa hiểu lắm tại sao là 32, nhưng có thể không
> quan trọng
>
>
>
> Có thể thấy khi nhân với P, vì mỗi hàng của P chỉ có mỗi
> một vị trí khác 0, nên nếu tính phép nhân thì chỉ tốn có 1
> phép nhân cho mỗi hàng, thành ra tổng cộng có 64  phép
> nhân. Nói chung chỗ này có thể không quan trọng lắm, vì
> dù là 64 hay vài ngàn thì nó cũng rất nhỏ so với 64².
>
>
>
> Cái chính là so với 64², việc chuyển thành 3 matrix
> khiến số phép tính chỉ ~ 2*(32²) = **2048** nhỏ hơn một
> nửa so với 64² = **4096**

<br>

<a id="node-pb8694c"></a>

###### FFT factorization — summary: complete matrix factorization formula
<sub>Phân tích FFT — tổng kết: công thức phân tích ma trận đầy đủ</sub>

<p align="center"><kbd><img src="assets/7eafkoyjwa.png" width="80%"></kbd></p>

<br>

<a id="node-ardhxk0"></a>

###### FFT complexity — idea: recursive speedup of Fourier transform
<sub>Độ phức tạp FFT — ý tưởng: tăng tốc biến đổi Fourier bằng đệ quy</sub>

<p align="center"><kbd><img src="assets/v7meib5evoo.png" width="80%"></kbd></p>

> [!NOTE]
> Đó **chính là Fast Fourier transform**. ý tưởng chính là
> **thay vì tốn 64² phép tính** thì ta sẽ **giảm đi rất nhiều**

<br>

<a id="node-mm2dyn7"></a>

###### FFT complexity — method: recursive factorization of half-size blocks
<sub>Độ phức tạp FFT — phương pháp: phân tích đệ quy các khối nửa kích thước</sub>

<p align="center"><kbd><img src="assets/jm3ngfy9bcg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6vhjjb4b2d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/immfsmqucb8.png" width="80%"></kbd></p>

> [!NOTE]
> và điều này giúp ta tiếp tục thay vì tốn
> 32² thì sẽ là 2 × 16² + 16
>
> Tiếp tục áp dụng cách làm tương tự để factor
> F32 ra nữa

<br>

<a id="node-pzzb2lc"></a>

###### FFT complexity — result: reduction from n² to (1/2)n log₂(n)
<sub>Độ phức tạp FFT — kết quả: giảm từ n² xuống (1/2)n log₂(n)</sub>

<p align="center"><kbd><img src="assets/fknwnctbt9h.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó **thay vì n²** ta sẽ chỉ tốn
> **(1/2)nlog(n)** phép tính

<br>

<a id="node-2yars8v"></a>

###### FFT complexity — example: performance gain for n = 1024
<sub>Độ phức tạp FFT — ví dụ: hiệu quả tính toán với n = 1024</sub>

<p align="center"><kbd><img src="assets/vhcy6vr3wn.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ với n = 1024 thì việc factoring đã giảm số tính
> toán từ n**^2 (> 1 triệu)** xuống **chỉ còn 5 × 1024**, tức **giảm
> gần 200 lần**

<br>

