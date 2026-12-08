# Lecture 28: Similar Matrices And Jordan Form

📊 **Progress:** `32` Notes | `32` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**32 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 32 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Properties of positive definite matrices: inverses and sums** · Tính chất của ma trận xác định dương: ma trận nghịch đảo và tổng |
| 1 | [Positive definite tests — overview of tests and review](#node-50cnhd2)<br><sub>Phép thử xác định dương — tổng quan các phép thử và ôn tập</sub> |
| 2 | [Positive definite tests — positive definiteness of matrix inverse](#node-7gandqm)<br><sub>Phép thử xác định dương — tính xác định dương của ma trận nghịch đảo</sub> |
| 3 | [Positive definite tests — question on positive definiteness of sum A + B](#node-k92xjaa)<br><sub>Phép thử xác định dương — câu hỏi về tính xác định dương của tổng A + B</sub> |
| 4 | [Positive definite tests — proof for sum via quadratic form](#node-jrc4imr)<br><sub>Phép thử xác định dương — chứng minh tổng xác định dương qua dạng toàn phương</sub> |
| | **Positive definiteness of AᵀA and elimination without pivoting** · Tính xác định dương của AᵀA và phép khử không cần đổi dòng |
| 5 | [Definiteness of AᵀA — symmetry of rectangular product AᵀA](#node-utujbm5)<br><sub>Xác định dương của AᵀA — tính đối xứng của tích hình chữ nhật AᵀA</sub> |
| 6 | [Definiteness of AᵀA — quadratic form as squared length \|\|Ax\|\|²](#node-03o83rq)<br><sub>Xác định dương của AᵀA — dạng toàn phương là bình phương độ dài \|\|Ax\|\|²</sub> |
| 7 | [Definiteness of AᵀA — full column rank condition for strict positivity](#node-yzon5dw)<br><sub>Xác định dương của AᵀA — điều kiện đủ hạng cột để nhận giá trị dương</sub> |
| 8 | [Definiteness of AᵀA — conclusion for independent columns](#node-75pva1o)<br><sub>Xác định dương của AᵀA — kết luận khi các cột độc lập tuyến tính</sub> |
| 9 | [Definiteness of AᵀA — elimination without row exchanges](#node-q6hgr9f)<br><sub>Xác định dương của AᵀA — phép khử không cần hoán đổi dòng</sub> |
| | **Similar matrices and preservation of eigenvalues** · Ma trận đồng dạng và sự bảo toàn trị riêng |
| 10 | [Similar matrices — definition via invertible matrix M](#node-497ebbf)<br><sub>Ma trận đồng dạng — định nghĩa thông qua ma trận khả nghịch M</sub> |
| 11 | [Similar matrices — diagonalization as similarity between A and Λ](#node-rrypqw3)<br><sub>Ma trận đồng dạng — chéo hóa như sự đồng dạng giữa A và Λ</sub> |
| 12 | [Similar matrices — family of matrices similar to A](#node-d0uqo5j)<br><sub>Ma trận đồng dạng — họ các ma trận đồng dạng với A</sub> |
| 13 | [Similar matrices — shared properties within a family](#node-7extiox)<br><sub>Ma trận đồng dạng — tính chất chung trong cùng một họ</sub> |
| 14 | [Similar matrices — same eigenvalues and diagonal matrix Λ](#node-b9fhj9f)<br><sub>Ma trận đồng dạng — cùng trị riêng và vai trò ma trận chéo Λ</sub> |
| 15 | [Similar matrices — example verifying identical eigenvalues](#node-38te5nz)<br><sub>Ma trận đồng dạng — ví dụ kiểm tra các trị riêng giống nhau</sub> |
| 16 | [Similar matrices — other members and motivation for proof](#node-vu2vhy6)<br><sub>Ma trận đồng dạng — các thành viên khác và động lực chứng minh</sub> |
| 17 | [Similar matrices — proof that M⁻¹AM preserves eigenvalues](#node-2ow2x7h)<br><sub>Ma trận đồng dạng — chứng minh M⁻¹AM bảo toàn trị riêng</sub> |
| 18 | [Similar matrices — summary: same eigenvalues, transformed eigenvectors](#node-hifcdt3)<br><sub>Ma trận đồng dạng — tóm tắt: cùng trị riêng, biến đổi vector riêng</sub> |
| 19 | [Similar matrices — standard basis eigenvectors of diagonal Λ](#node-vtbiv2z)<br><sub>Ma trận đồng dạng — vector riêng cơ sở chính tắc của ma trận chéo Λ</sub> |
| | **Repeated eigenvalues and 2×2 Jordan form** · Trị riêng lặp và dạng Jordan 2×2 |
| 20 | [Jordan form 2×2 — repeated eigenvalues: scalar 4I versus Jordan matrix](#node-j5duqwr)<br><sub>Dạng Jordan 2×2 — trị riêng lặp: ma trận vô hướng 4I so với ma trận Jordan</sub> |
| 21 | [Jordan form 2×2 — jordan form as the closest form to diagonal](#node-i56ddj2)<br><sub>Dạng Jordan 2×2 — dạng Jordan là dạng gần nhất với ma trận chéo</sub> |
| 22 | [Jordan form 2×2 — non-diagonalizable example similar to Jordan form](#node-jwdtn6v)<br><sub>Dạng Jordan 2×2 — ví dụ không chéo hóa được đồng dạng với dạng Jordan</sub> |
| 23 | [Jordan form 2×2 — eigenvectors via nullspace of A - λI](#node-9osbdij)<br><sub>Dạng Jordan 2×2 — tìm vector riêng qua không gian hạt nhân A - λI</sub> |
| | **Jordan blocks and Jordan form theorem** · Khối Jordan và định lý về dạng chuẩn Jordan |
| 24 | [Jordan canonical form — 4×4 nilpotent matrix with two eigenvectors](#node-5sl4t4b)<br><sub>Dạng chuẩn Jordan — ma trận lũy linh 4×4 với hai vector riêng</sub> |
| 25 | [Jordan canonical form — confirmation of two independent eigenvectors](#node-h6u3vmn)<br><sub>Dạng chuẩn Jordan — xác nhận có hai vector riêng độc lập</sub> |
| 26 | [Jordan canonical form — changing an entry preserves nullspace dimension](#node-lnkpuw7)<br><sub>Dạng chuẩn Jordan — đổi một phần tử vẫn giữ nguyên số chiều hạt nhân</sub> |
| 27 | [Jordan canonical form — deficient matrix missing two eigenvectors](#node-g6u738n)<br><sub>Dạng chuẩn Jordan — ma trận khiếm khuyết thiếu hai vector riêng</sub> |
| 28 | [Jordan canonical form — another matrix with identical eigenvalues and rank](#node-xulz3v8)<br><sub>Dạng chuẩn Jordan — một ma trận khác có cùng trị riêng và hạng</sub> |
| 29 | [Jordan canonical form — distinction by sizes of Jordan blocks](#node-wle02fy)<br><sub>Dạng chuẩn Jordan — phân biệt qua kích thước các khối Jordan</sub> |
| 30 | [Jordan canonical form — structure and definition of a Jordan block](#node-acwojug)<br><sub>Dạng chuẩn Jordan — cấu trúc và định nghĩa của một khối Jordan</sub> |
| 31 | [Jordan canonical form — different block sizes imply non-similarity](#node-9r80ixs)<br><sub>Dạng chuẩn Jordan — khác kích thước khối dẫn đến không đồng dạng</sub> |
| 32 | [Jordan canonical form — jordan canonical form theorem statement](#node-aqdjftn)<br><sub>Dạng chuẩn Jordan — phát biểu định lý dạng chuẩn Jordan</sub> |

</details>

---

<a id="node-wbwi6zf"></a>

<br>

<a id="node-50cnhd2"></a>

## Positive definite tests — overview of tests and review
<sub>Phép thử xác định dương — tổng quan các phép thử và ôn tập</sub>

<p align="center"><kbd><img src="assets/muzt589fieb.png" width="80%"></kbd></p>

> [!NOTE]
> bài này ta sẽ thảo luận về **similar matrix**. Tiếp tục về
> positive definite matrix mà một **ví dụ quan trọng chính** là
> gặp lại **người bạn cũ AᵀA**. Ta cũng nhớ lại về **các phép
> thử** để kiểm tra matrix có Positive Definite không: pivots,
> eigenvalues và determinants (mặc dù định nghĩa của nó là
> quadratic form xᵀAx dương với mọi x trừ zero)

<br>

<a id="node-7gandqm"></a>

### Positive definite tests — positive definiteness of matrix inverse
<sub>Phép thử xác định dương — tính xác định dương của ma trận nghịch đảo</sub>

<p align="center"><kbd><img src="assets/5e3zpfy2dd.png" width="80%"></kbd></p>

> [!NOTE]
> gs: nếu **matrix A positive definite** (và ông nói thêm, khi nhắc
> đến positive definite, ta sẽ **luôn ngầm hiểu** là **symmetric**
> positive definite) thì **inverse của nó có symmetric positive
> definite không?**
>
>
>
> Ta có thể thấy để trả lời câu hỏi này, đầu tiên ta biết gì về
> pivots của nó → không nhiều. Nhưng ta biết eigenvalue của
> nó. Vì như bài trước, **eigenvalue của A⁻¹ sẽ là 1/eigenvalue
> của A** (1) 
>
>
>
> Và **vì A positive definite** nên **eigenvalue của
> chúng dương**, **nên eigenvalue của A⁻¹ cũng dương**,
>
>
>
> Nên gs nói rằng, **nếu biết A symmetric positive definite thì ta
> có thể kết luận A⁻¹ cũng vậy**
>
>
>
> (\~chỗ này có thể hơi thắc mắc là, chỉ nội dựa vào việc  các
> eigenvalue dương thì chưa đủ, vì như ta đã học ở bài trước,
> phải xét các pivot, và các 'sub determinant' nữa. Nhưng để
> xem tí nữa gs có giải thích thêm không)\~ ⇒ Đã rõ, vì thật ra
> TA KHÔNG CẦN CHECK TOÀN BỘ, MÀ CHỈ MỘT TRONG
> CÁC PHÉP THỬ ĐÓ ĐÃ ĐỦ KẾT LUẬN POSITIVE DEFINITE
> RỒI. 
>
>
>
> Nên nếu mọi eigenvalue đều dương, kết luận matrix sẽ
> Positive definite và từ đó suy ra các pivots cũng sẽ dương,
> quadratic form cũng dương (với x khác 0), các submatrix det
> hay leading principal cũng dương,
>
>
>
> (1) Ta chứng minh lại nhanh thôi: λ, x là eigenvalue và e.vector
> của A: Ax = λx. Nhân hai vế cho A⁻¹: A⁻¹Ax = A⁻¹λx
>
>
>
> ⇔ x = A⁻¹λx ⇔ x / λ = A⁻¹x và từ đó đủ kết luận x cũng
> là eigenvector của A⁻¹ với eigenvalue tương ứng là 1 / λ
>
> Nếu A POSITIVE DEFINITE, THÌ A⁻¹ CŨNG VẬY

<br>

<a id="node-k92xjaa"></a>

#### Positive definite tests — question on positive definiteness of sum A + B
<sub>Phép thử xác định dương — câu hỏi về tính xác định dương của tổng A + B</sub>

<p align="center"><kbd><img src="assets/0zkm48ftojh.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì một câu hỏi khác là **nếu A và B đều symmetric
> positive definite** thì **A+B có vậy ko**?
>
>
>
> Gs cho rằng nếu dựa vào các phép thử pivot, eigenvalue
> hay det thì ta sẽ không biết. Vì như bài trước đã học, **det
> A+B không bằng det A + det B.**

<br>

<a id="node-jrc4imr"></a>

##### Positive definite tests — proof for sum via quadratic form
<sub>Phép thử xác định dương — chứng minh tổng xác định dương qua dạng toàn phương</sub>

<p align="center"><kbd><img src="assets/nzmibomtp0k.png" width="80%"></kbd></p>

> [!NOTE]
> Tuy nhiên n**hờ vụ quadratic function**, ta có xᵀAx > 0 và
> xᵀBx > 0 với mọi x nên ta **dễ dàng suy ra xᵀ(A+B)x > 0
> với mọi x từ đó kết luận A+B cũng sẽ positive definite**
>
> Nếu A, B đều POSITIVE DEFINITE,
> THÌ A+B CŨNG VẬY

<br>

<a id="node-utujbm5"></a>

###### Definiteness of AᵀA — symmetry of rectangular product AᵀA
<sub>Xác định dương của AᵀA — tính đối xứng của tích hình chữ nhật AᵀA</sub>

<p align="center"><kbd><img src="assets/zcahcbr3t6s.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì ta sẽ xem xét matrix A (m, n), tức là, bữa giờ, ta quan
> tâm đến matrix A **SQUARE** để bàn đến **determinant**,
> **eigenvalue** và **eigenvector** và sau đó là square &
> **SYMMETRIC**, và **POSITIVE DEFINITE**
>
>
>
> Nay ta **quay lại matrix (m, n)**. Và ta đã biết **dù A
> không square, nhưng AᵀA sẽ square và symmetric.**
>
>
>
> (Chứng minh AᵀA symmetric rất dễ: (AᵀA)ᵀ = Aᵀ(Aᵀᵀ) = AᵀA
> ⇒ Symmetric.
>
>
>
> Và ta sẽ xem xét xem AᵀA có **positive definite** hay không.

<br>

<a id="node-03o83rq"></a>

###### Definiteness of AᵀA — quadratic form as squared length ||Ax||²
<sub>Xác định dương của AᵀA — dạng toàn phương là bình phương độ dài ||Ax||²</sub>

<p align="center"><kbd><img src="assets/927lgk4chkd.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì gs cho rằng, ta **không biết pivots** của nó, **không biết
> eigenvalue** cũng như det. Nhưng ta **có thể tiếp cận theo
> cách xem xét quadratic form: xᵀ(AᵀA)x**.
>
>
>
> Vậy thì tại sao ta biết **AᵀA POSITIVE DEFINITE**?
>
>
>
> Thử trả lời: Là bởi vì xᵀAᵀAx = (Ax)ᵀ(Ax) = uᵀu với u = Ax. Thì có
> nghĩa là **quadratic form của AᵀA** CHÍNH LÀ **SQUARE
> LENGTH** CỦA **u = Ax**. \~Và vì vậy **đương nhiên nó luôn
> không âm**, và chỉ bằng 0 khi u = Ax = 0.
>
>
>
> \~Chỗ này phải **cẩn thận**, **tuy uᵀu luôn KHÔNG ÂM**
> nhưng cái (điều kiện để matrix là positive definite) ta cần là
> xᵀAᵀAx luôn  **DƯƠNG** với **MỌI X KHÁC 0** và **CHỈ
> BẰNG 0 KHI X = 0** kìa.
>
>
>
> Do đó **chưa chắc (Ax)ᵀAx đã đảm bảo điều này**.
>
>
>
> Thành ra phải có điều kiện với A, đó là nó **full-column-rank**,
> tức mọi columns độc lập, khi đó Ax = 0 chỉ khi x = 0
> (**nullspace chỉ có mỗi zero**). Dẫn đến **(Ax)ᵀ(Ax) = 0 chỉ khi
> x = 0, và dương với x khác 0.**
>
>
>
> Tóm lại **khi A FULL COLUMN RANK thì AᵀA POSITIVE
> DEFINITE**

<br>

<a id="node-yzon5dw"></a>

###### Definiteness of AᵀA — full column rank condition for strict positivity
<sub>Xác định dương của AᵀA — điều kiện đủ hạng cột để nhận giá trị dương</sub>

<p align="center"><kbd><img src="assets/d2d0zsltoc.png" width="80%"></kbd></p>

> [!NOTE]
> gs: Correct, thế thì câu hỏi là **khi nào thì ta biết length của
> Ax**, tức (Ax)ᵀ(Ax) **LUÔN DƯƠNG**. Hay nói cách khác
> khi nào thì Ax **LUÔN KHÁC 0** với x khác 0 và chỉ bằng 0
> khi Ax = 0
>
>
>
> Thử trả lời: Thì đó là **khi Ax = 0 không có solution nào**, **ngoài
> zero**, hay **nullspace của A chỉ chứa độc mỗi vector
> zero**, hoặc nói cách khác **basis của nullspace rỗng**,
> hoặc nói cách khác nữa Ax = 0 **không có special solution**
> nào, hoặc nói cách khác nữa **A không có free columns
> nào**, hay, **mọi column của A đều là pivot columns.** 
>
>
>
> Và điều này xảy ra, nếu nói về rank của A, thì đó là khi
> **rank của A = n** (**mọi column của A đều là pivot**, hay
> đều là basis vector, khi đó dim của C(A) = n, gọi là **full
> column rank**)

<br>

<a id="node-75pva1o"></a>

###### Definiteness of AᵀA — conclusion for independent columns
<sub>Xác định dương của AᵀA — kết luận khi các cột độc lập tuyến tính</sub>

<p align="center"><kbd><img src="assets/41ob2vncyry.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Correct, và như vậy KHI **A CÓ INDEPENDENT
> COLUMNS**, QUADRATIC FORM CỦA AᵀA **LUÔN
> DƯƠNG VỚI X KHÁC 0**, và chỉ bằng 0 tại x = 0.
>
>
>
> Thì như vậy **AᵀA là POSITIVE DEFINITE**

<br>

<a id="node-q6hgr9f"></a>

###### Definiteness of AᵀA — elimination without row exchanges
<sub>Xác định dương của AᵀA — phép khử không cần hoán đổi dòng</sub>

<p align="center"><kbd><img src="assets/sj34mf9acj.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết thêm đó là với positive definite matrix thì
> **ta không bao giờ phải row exchange** trong quá trình
> elimination. **Mọi pivot sẽ xuất hiện trên đường chéo**
>
>
>
> Điều này dễ hiểu, bởi dễ thấy rằng một matrix positive
> definite đương nhiên sẽ full rank, vì nó square và mọi
> eigenvalue đều dương, hoặc det dương, nói nói quá
> đủ để thấy nó full rank Mà đã full rank thì dĩ nhiên khi
> chuyển thành U (bởi elimination) không có row nào bị
> biến thành 0 vì mọi row đều độc lập

<br>

<a id="node-497ebbf"></a>

###### Similar matrices — definition via invertible matrix M
<sub>Ma trận đồng dạng — định nghĩa thông qua ma trận khả nghịch M</sub>

<p align="center"><kbd><img src="assets/jph9xvderdp.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói qua khái niệm **SIMILAR** matrix. Hai matrix A và
> B **được cho là similar** nếu **tồn tại matrix M** (invertible)
> sao đó mà **B = M⁻¹AM**
>
> A SẼ SIMILAR VỚI B nếu tồn tại matrix M (invertible)
> sao đó mà B = M⁻¹AM

<br>

<a id="node-rrypqw3"></a>

###### Similar matrices — diagonalization as similarity between A and Λ
<sub>Ma trận đồng dạng — chéo hóa như sự đồng dạng giữa A và Λ</sub>

<p align="center"><kbd><img src="assets/k6rbafbpkz.png" width="80%"></kbd></p>

> [!NOTE]
> Và trong cách nói đó thì ta đã **gặp một cặp similar
> matrix**:
>
>
>
> **A và Λ**, bởi vì ta đã biết **S⁻¹AS** **= Λ**
>
>
>
> (Đương nhiên phải có điều kiện A có **full set các
> independent eigenvectors**)

<br>

<a id="node-d0uqo5j"></a>

###### Similar matrices — family of matrices similar to A
<sub>Ma trận đồng dạng — họ các ma trận đồng dạng với A</sub>

<p align="center"><kbd><img src="assets/h85qp34kzr.png" width="80%"></kbd></p>

> [!NOTE]
> Và nếu ta thay S bằng M thì ta sẽ có B thay vì Λ, để rồi, gs cho
> rằng ta sẽ có **một family các SIMILAR MATRIX với A thông
> qua matrix M** khác nhau
>
>
>
> Mà trong family đó **Λ là cái nổi bật** nhất, tốt nhất

<br>

<a id="node-7extiox"></a>

###### Similar matrices — shared properties within a family
<sub>Ma trận đồng dạng — tính chất chung trong cùng một họ</sub>

<p align="center"><kbd><img src="assets/tmumd9om95i.png" width="80%"></kbd></p>

> [!NOTE]
> rồi, gs lấy ví dụ matrix A, và Λ (eigenvalues của nó) 
>
>
>
> Thế thì gs cho một matrix M, và từ đó tính ra B
>
>
>
> Gs cho rằng **các matrix A, B, Λ đều có một điểm
> chung**. Đó là gì?
>
>
>
> Thử trả lời: Đoán rằng, chúng đều **CÓ CÙNG EIGENVALUES**

<br>

<a id="node-b9fhj9f"></a>

###### Similar matrices — same eigenvalues and diagonal matrix Λ
<sub>Ma trận đồng dạng — cùng trị riêng và vai trò ma trận chéo Λ</sub>

<p align="center"><kbd><img src="assets/3uote80cnik.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Chính xác, chúng đều **có chung eigenvalues,**
>  và như đã nói Λ là **thành viên đặc biệt nhất**
> trong gia đình các matrix giống với A, và dễ hiểu
> bởi vì **nó (đường chéo) chính là eigenvalues**
>
>
>
> (T**riangular** matrix hay đặc biệt hơn là
> **diagonal** matrix mà triangular matrix như đã biết
> có **eigenvalues nằm ngay trên đường chéo**)

<br>

<a id="node-38te5nz"></a>

###### Similar matrices — example verifying identical eigenvalues
<sub>Ma trận đồng dạng — ví dụ kiểm tra các trị riêng giống nhau</sub>

<p align="center"><kbd><img src="assets/j02pd573gb.png" width="80%"></kbd></p>

> [!NOTE]
> kiểm tra lại thì A và B đúng là đều
> có eigenvalue là 3 và 1

<br>

<a id="node-vu2vhy6"></a>

###### Similar matrices — other members and motivation for proof
<sub>Ma trận đồng dạng — các thành viên khác và động lực chứng minh</sub>

<p align="center"><kbd><img src="assets/8ltyc4iou6.png" width="80%"></kbd></p>

> [!NOTE]
> Và các matrix khác như [3 7; 0 1] hay [1 7; 0 3]
>
>
>
> (đều có eigenvalues = 1, 3) đều nằm trong family này.
> có nghĩa là như đã nói ta **luôn có thể tìm được matrix
> M** giúp **connect chúng với A.**
>
>
>
> Câu hỏi là, tại sao M⁻¹AM lại có cùng eigenvalue với A?

<br>

<a id="node-2ow2x7h"></a>

###### Similar matrices — proof that M⁻¹AM preserves eigenvalues
<sub>Ma trận đồng dạng — chứng minh M⁻¹AM bảo toàn trị riêng</sub>

<p align="center"><kbd><img src="assets/9awsjvc9wr.png" width="80%"></kbd></p>

> [!NOTE]
> Rất dễ hiểu, bắt đầu với việc vì λ là eigenvalues của A nên
> **Ax = λx**. 
>
>
>
> ⇔ AIx = λx
>
>
>
> A(MM⁻¹)x = λx ⇔ | tiếp, ta sẽ nhân hai vế cho M⁻¹
>
>
>
> **M⁻¹**AMM⁻¹x = **M⁻¹**λx ⇔
>
>
>
> (M⁻¹AM)M⁻¹x = λM⁻¹x ⇔
>
>
>
> (B)M⁻¹x = λM⁻¹x ⇔
>
>
>
> B**M⁻¹x** = λ**M⁻¹x**
>
>
>
> Và equation trên cho thấy **λ CŨNG LÀ EIGENVALUE
> CỦA B** = M⁻¹AM
>
>
>
> Với **eigenvectors là M⁻¹x** (có nghĩa là eigenvector thay 
> đổi bởi M⁻¹)
>
> Chứng minh M⁻¹AM lại có cùng
> eigenvalue với A

<br>

<a id="node-hifcdt3"></a>

###### Similar matrices — summary: same eigenvalues, transformed eigenvectors
<sub>Ma trận đồng dạng — tóm tắt: cùng trị riêng, biến đổi vector riêng</sub>

<p align="center"><kbd><img src="assets/2exphfjwsx2.png" width="80%"></kbd></p>

> [!NOTE]
> SIMILAR MATRICES sẽ có **CÙNG EIGENVALUES** và
> **eigenvectors move around** (eigenvector khác nhau)

<br>

<a id="node-vtbiv2z"></a>

###### Similar matrices — standard basis eigenvectors of diagonal Λ
<sub>Ma trận đồng dạng — vector riêng cơ sở chính tắc của ma trận chéo Λ</sub>

<p align="center"><kbd><img src="assets/kj9s25i6w3.png" width="80%"></kbd></p>

> [!NOTE]
> với **Λ** thì như đã nói eigenvalue (cũng là của A)  là 3, 1.
>
>
>
> Và **eigenvector của nó là [1 0] và [0 1]**

<br>

<a id="node-j5duqwr"></a>

###### Jordan form 2×2 — repeated eigenvalues: scalar 4I versus Jordan matrix
<sub>Dạng Jordan 2×2 — trị riêng lặp: ma trận vô hướng 4I so với ma trận Jordan</sub>

<p align="center"><kbd><img src="assets/yeeu2n4omds.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs nói qua "**BAD** case" khi ta có **REPEAT** **EIGENVALUES**
>
>
>
> Thì **CÓ THỂ** có tình trạng **KHÔNG ĐỦ N INDEPENDENT EIGENVECTORS**, 
> từ đó **không thể diagonalizable**
>
>
>
> Ví dụ như matrix này: Λ = [4 0; 0 4] và J = [4 1; 0 4]. Thì gs cho biết rằng
> dù hai matrix này **đều có chung eigenvalues là 4, 4 nhưng chúng lại
> KHÔNG CHUNG nhà**. Mà là thuộc hai family khác nhau.
>
>
>
> Trong đó cái [4 0; 0 4] **thuộc một family chỉ có mình nó**.
>
>
>
> Và [4 1;0 4] thì **thuộc một family có nhiều thành viên hơn.**
>
>
>
> ====
>
>
>
> Thế thì cái Λ = [4 0; 0 4] ở trong family chỉ có mình nó, nó chỉ có quan hệ
> similar với chính nó. Chứng minh như sau:
>
>
>
> Lấy invertible M BẤT KÌ, thì M⁻¹ΛM = M⁻¹(4I)M = 4MinIM = 4 = 4I = Λ
>
>
>
> Và chú ý là đây là matrix dù có **REPEAT** **EIGENVALUE** nhưng **mọi
> vector đều là eigenvectors** do đó đương nhiên là sẽ **luôn có đủ 2 vector
> độc lập.**
>
>
>
> Vì với eigenvalue = 4, **A - λI** = **[0 0; 0 0]**. Thì, matrix này **KHÔNG
> CÓ COLUMN NÀO ĐỘC LẬP**. Có nghĩa là **CẢ HAI COLUMN  ĐỀU LÀ
> FREE COLUMNS**.
>
>
>
> Do đó **NULLSPACE LÀ TOÀN BỘ R²** để rồi **BẤT KÌ CẶP VECTOR
> NÀO INDEPENDENT ĐỀU LÀ BASIS CỦA NULLSPACE** và cùng **đều
> là eigenvectors của A**

<br>

<a id="node-i56ddj2"></a>

###### Jordan form 2×2 — jordan form as the closest form to diagonal
<sub>Dạng Jordan 2×2 — dạng Jordan là dạng gần nhất với ma trận chéo</sub>

<p align="center"><kbd><img src="assets/5sx4riep0x5.png" width="80%"></kbd></p>

> [!NOTE]
> Còn với J = [4 1; 0 4], nó sẽ **chỉ có một eigenvector.**  
>
>
>
> Như đã nói, nó không ở chung family với Λ = [4 0; 0 4], mà ở
> trong một family khác có nhiều thành viên hơn (với các
> invertible matrix M khác nhau thì sẽ tạo M⁻¹BM có chung
> eigenvalue với B, còn Λ chỉ có một mình, do với mọi invertible
> M thì đều M⁻¹ΛM = Λ)
>
>
>
> Và những cái similar với B đều cũng như B, không
> diagonalizable.
>
>
>
> Chứng minh matrix Λ = 4I là cái duy nhất có mọi eigenvalue
> đều bằng 4 là cái có thể diagonalizable:
>
>
>
> Giả sử C có mọi eigenvalue bằng 4 và diagonalizable, khi đó
> C = SΛS⁻¹, với S là matrix of eigenvectors. Thì ngay lập tức
> C phải bằng Λ vì như khi ta chứng minh Λ chỉ similar với chính
> nó.
>
>
>
> ====
>
>
>
> Thế thì trong các matrix similar với J, cái **gần với diagonal
> matrix nhất** với Λ là cái  **[4 1; 0 4]**.  Và đó đượcgọi là
> **Jordan form.**
>
>
>
> (*) Dù cái này c**hỉ khác [4 0; 0 4] ở chỗ** **có một phần tử
> ngoài đường chéo khác 0** (số 1) nhưng nó khiến **[A -λ𝐈]** 
> **TRỞ NÊN CÓ MỘT PIVOT**, thành ra **CHỈ CÒN 1 FREE
> COLUMN**.
>
>
>
> Dẫn đến basis của nullspace A-λI chỉ có 1 vector. Và **chỉ có 1
> eigen-vectors**

<br>

<a id="node-jwdtn6v"></a>

###### Jordan form 2×2 — non-diagonalizable example similar to Jordan form
<sub>Dạng Jordan 2×2 — ví dụ không chéo hóa được đồng dạng với dạng Jordan</sub>

<p align="center"><kbd><img src="assets/jc8kkrq033a.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy thêm một matrix này [5 1; -1 3], cũng là **có hai
> eigenvalues là (4, 4)** (trace = 8 và det = 16)
>
>
>
> Và gs cho rằng ta biết nó sẽ **không thể diagonalizable**
> vì sao?
>
>
>
> Vì **nếu diagonalizable** thì nó **sẽ có dạng S⁻¹ΛS**
> nhưng như ta **đã thấy bên kia**, **với mọi M, thì M⁻¹
> [4 0; 0 4] M luôn cho ra Λ = [4 0; 0 4]**
>
>
>
> Thành ra [5 1; -1 3] không thể tìm được matrix M nào
> khiến phân tách [5 1; -1 3] = M⁻¹[4 0; 0 4]M bởi matrix 
> S nào được và cũng chính là không thể diagonalizable
> (vì diagonalizable có nghĩa là có thể factor matrix thành
> S⁻¹ΛS với Λ chính là [4 0; 0 4]

<br>

<a id="node-9osbdij"></a>

###### Jordan form 2×2 — eigenvectors via nullspace of A - λI
<sub>Dạng Jordan 2×2 — tìm vector riêng qua không gian hạt nhân A - λI</sub>

<p align="center"><kbd><img src="assets/rh9eoosvgpi.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể có rất nhiều matrix, **đều có eigenvalues là 4, 4** và **chỉ có 1 independent eigenvectors và không thể diagonalizable.**
>
> Như vậy, có thể hiểu như vầy. Vì eigenvectors x của matrix A là vector được scale với eigenvalue khi nhân với A: **Ax = λx** nên điều này đồng nghĩa với việc x cũng là vector bị "biến thành 0" bởi matrix A - λI, hay, nó chính là vector trong null-space của A - λI
>
>
>
> Vậy, để tìm x thì ta sẽ tìm null-space của **A - λI**. Nhưng trước hết, vì matrix A luôn có eigenvector, tức là non-zero vector x được biến thành λ\*x nên **A - λI** cũng luôn có non-zero vector x trong null-space. Điều này cho thấy **A - λI** là singular matrix.
>
>
>
> Thế thì dựa vào tính chất này cho phép ta tìm λ, bởi singular matrix có determinant bằng 0, từ đó việc thiết lập equation determinant bằng 0 cho ta characteristic equation, giúp giải tìm λ.
>
>
>
> Khi có λ, thì như đã nói, ta sẽ lắp vào để có matrix \[**A - λI**\] và tìm null-space của nó, hay đúng hơn là là tìm basis của null-space, đó chính là eigenvectors (của A)
>
>
>
> Vậy thì, giả sử ta có các eigenvalue khác nhau, thì đương nhiên ta có các matrix A - λI khác nhau. Và từ đó, các singular matrix A - λI khác nhau này cho các eigenvector khác nhau (! điểm này phải suy nghĩ thêm, ví dụ như có khi nào các matrix 2x2 khác nhau vẫn có cùng nullspace không?) Dẫn đến là ta luôn có các eigenvector độc lập khi các eigenvalue khác nhau.
>
>
>
> Nhưng nếu có eigenvalue trùng nhau (repeat eigenvalues) thì ta chỉ có một matrix **A - λI**. Lấy ví dụ matrix 2x2, có hai eigenvalue 4,4. Thì như đã nói, ta chỉ có một matrix A - λI, dẫn tới hai tình huống. Nếu matrix A - λI có rank 1, tức là có một pivot variable, và từ đó ta chỉ có một free variable, hay, một vector (non zero) độc lập trong nullspace. Đây chính là vấn đề, gọi là defective matrix khi nó không có đủ n eigenvectors độc lập.
>
>
>
> Trường hợp thứ hai, đó là matrix đặc biệt mà khiến A - λI bằng matrix \[0 0; 0 0\], tức là A chính xác là \[λ 0; 0 λ\], thì khi đó A - λI là matrix rank = 0, và ta có 2 vectors trong basis của nullspace (hay dimension của nullspace bằng 2). Lúc này thì ta vẫn có đủ 2 eigenvector độc lập.
>
>
>
> Lập luận trên giúp ra hiểu rằng, giả sử ta có matrix \[4 0; 0 4\], thì việc có một giá trị ngoài đường chéo khác 0, ví dụ bằng 1 để matrix trở thành \[4 1; 0 4\] thì lập tức tạo ra một pivot columns trong A - λI, dẫn tới matrix không còn đủ hai free columns, và dẫn tới tình trạng defective. Thành ra chỉ có độc nhất matrix \[4 0; 0 4\] là matrix với repeat eigenvalues mà có 2 eigenvector độc lập. Còn lại tất cả các matrix khác đều defective.
>
> Sự thật basis của nullspace của A - λI chính là eigenvectors của A. Do đó, **để matrix A nxn có n eigenvectors độc lập** thì:
>
>
>
> I) **Nếu MỌI EIGENVALUES ĐỀU KHÁC NHAU, A DIAGONALIZABLE**
>
>
>
> Proof: Giả sử tồn tại x1, x2 là eigenvectors ứng với λ1, λ2 khác nhau nhưng chúng không độc lập, tức x1=kx2.
>
>
>
> Thế thì từ Ax1 = λ1x1, thay x1 = kx2 vào vế trái, ta có Akx2 = kAx2 = **kλ2x2**(vì Ax2 = λ2x2).Thay x1 = kx2 vào vế phải ta có λ1kx2 = \*\*kλ1x2
>
>
>
> Vậy Ax1 = λ1x1 ⇔ kλ2x2 = λ1kx2 ⇔ λ2x2 = λ1x2 mâu thuẫn, vì λ1 khác λ2\*\*
>
>
>
> Có thể hiểu như sau: Muốn mọi eigenvector độc lập thì các nullspace của A - λI phải KHÁC NHAU, từ đó các NULL-SPACE KHÁC NHAU
>
>
>
> Chứng minh, không thể có hai matrix A-λ1I khác A-λ2I mà có chung nullspace: Xét basis x1 của nullspace của A-λ1I: (A-λ1I)x1=0 ⇔ Ax1=λ1x1. Xét basis x2 của nullspace của A-λ2I: (A-λ1I)x = 0 ⇔ Ax2=λ2x2. Giả sử x1 trùng x2, tức x1=kx2 Ngay lập tức quay lại phần chứng minh ở trên, để cho thấy mâu thuẫn. Vậy có thể kết luận:
>
>
>
> Nếu **λ1 KHÁC λ2** thì **NULLSPACE CỦA (A-λ1\*I KHÁC NULLSPACE CỦA A-λ2I** dẫn đến **BASIS CỦA CHÚNG KHÁC NHAU**,
>
>
>
> Và từ đó **CHÍNH LÀ CÁC EIGENVECTOR CỦA A ĐỘC LẬP**
>
>
>
> II) **Nếu MỌI EIGENVALUES ĐỀU BẰNG = λ**, thì để A **DIAGONALIZABLE**thì A phải = λI
>
>
>
> Proof: Cho A có mọi eigenvalues là λ, giả sử A diagonalizable thì A=SΛS⁻¹ = SλIS⁻¹ = λ(SIS⁻¹) = λI Vậy, nếu muốn diagonalizable thì A phải là λI
>
>
>
> Lập luận rằng để A có đủ eigenvector độc lập, thì matrix A - λI (lúc bấy giờ chỉ có một matrix A - λI do mọi λ đều bằng nhau) phải là matrix với nullspace có dim = n, mà matrix nxn có dim of nullspace = n chỉ có thể là zero matrix Và như vậy A - λI = 0 ⇒ A = λI
>
>
>
> III) Khái quát lên, nếu **CÓ S REPEATED EIGENVALUES**, để A có n eigenvectors độc lập thì matrix **A - λI** **PHẢI CÓ NULL-SPACE VỚI DIMENSION = S**, tức là nó phải có **rank = n - s.**
>
>
>
> Câu hỏi vẫn còn cần làm rõ để lập luận trên trở nên rõ ràng, đó là:
>
>
>
> i) Có phải bất cứ vị trí ngoài đường chéo nào khác 0 cũng khiến matrix trở thành có thiếu free columns để rồi trở thành thiếu eigenvectors độc lập không.
>
>
>
> ii) Gỉa sử xét matrix 3x3, có 2 eigenvalue λ1 giống nhau, cái còn lại lmd2, thì khác.

<br>

<a id="node-5sl4t4b"></a>

###### Jordan canonical form — 4×4 nilpotent matrix with two eigenvectors
<sub>Dạng chuẩn Jordan — ma trận lũy linh 4×4 với hai vector riêng</sub>

<p align="center"><kbd><img src="assets/xdadq4l2xra.png" width="80%"></kbd></p>

> [!NOTE]
> Nhưng gs cho biết chỉ **mô tả các similar matrices** như vậy là
> chưa đủ. Lấy ví dụ này. Dễ thấy 4 eigenvalue của nó đều là
> 0 (solve characteristic equation)
>
>
>
> Gs: có bao nhiêu eigenvectors độc lập?
>
>
>
> Thử trả lời: 2: Solve (A-λI)x = 0 ⇔ Ax = 0, và A có 2 pivot
> columns ⇒ có 2 free columns = 2 special solutions = 2
> vector trong basis của nullspace = 2 (independent)
> eigenvectors

<br>

<a id="node-h6u3vmn"></a>

###### Jordan canonical form — confirmation of two independent eigenvectors
<sub>Dạng chuẩn Jordan — xác nhận có hai vector riêng độc lập</sub>

<p align="center"><kbd><img src="assets/sanzvwnebcd.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct.

<br>

<a id="node-lnkpuw7"></a>

###### Jordan canonical form — changing an entry preserves nullspace dimension
<sub>Dạng chuẩn Jordan — đổi một phần tử vẫn giữ nguyên số chiều hạt nhân</sub>

<p align="center"><kbd><img src="assets/0g68o63sdi8.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: vậy nếu đổi thành 7 ở đây thì sao.
>
>
>
> Thử trả lời: Có thể thấy eigenvectors vẫn là trong nullspace của 
> A (vì λ vẫn bằng 0, bởi giải characteristic equation
> det A = 0 ⇔ λ^4 = 0 ⇔ λ = 0, từ đó solve 
> equation (A-0 × I)x=0 để tìm eigenvectors ⇔ Ax=0)
> Và A vẫn có 2 free columns → dim N(A) = 2 → 2 eigenvectors
>
>
>
> Gs: Đúng vậy, nó vẫn vậy, vẫn cùng eigenvalues và vẫn 2 
> independent eigenvectors.

<br>

<a id="node-g6u738n"></a>

###### Jordan canonical form — deficient matrix missing two eigenvectors
<sub>Dạng chuẩn Jordan — ma trận khiếm khuyết thiếu hai vector riêng</sub>

<p align="center"><kbd><img src="assets/b8kv0ft5j7c.png" width="80%"></kbd></p>

> [!NOTE]
> Và đại khái là ta chỉ có 2 independent eigenvectors, và
> thiếu 2 eigenvectors

<br>

<a id="node-xulz3v8"></a>

###### Jordan canonical form — another matrix with identical eigenvalues and rank
<sub>Dạng chuẩn Jordan — một ma trận khác có cùng trị riêng và hạng</sub>

<p align="center"><kbd><img src="assets/15pf6k8cdfq.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho matrix này, cũng có 4 eigenvalues = 0, và
> 2independent eigenvectors

<br>

<a id="node-wle02fy"></a>

###### Jordan canonical form — distinction by sizes of Jordan blocks
<sub>Dạng chuẩn Jordan — phân biệt qua kích thước các khối Jordan</sub>

<p align="center"><kbd><img src="assets/3l8r0py3tlj.png" width="80%"></kbd></p>

> [!NOTE]
> Tuy nhiên chúng khác nhau ở kích
> thước của cái gọi là Jordan block

<br>

<a id="node-acwojug"></a>

###### Jordan canonical form — structure and definition of a Jordan block
<sub>Dạng chuẩn Jordan — cấu trúc và định nghĩa của một khối Jordan</sub>

<p align="center"><kbd><img src="assets/np81e83holj.png" width="80%"></kbd></p>

> [!NOTE]
> Jordan blocks là cái mà trên đường chéo là các (repeat)
> eigenvalues, phía trên nó là 1, và còn lại là zero

<br>

<a id="node-9r80ixs"></a>

###### Jordan canonical form — different block sizes imply non-similarity
<sub>Dạng chuẩn Jordan — khác kích thước khối dẫn đến không đồng dạng</sub>

<p align="center"><kbd><img src="assets/lwc6vzq3tob.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó chúng
> không similar

<br>

<a id="node-aqdjftn"></a>

###### Jordan canonical form — jordan canonical form theorem statement
<sub>Dạng chuẩn Jordan — phát biểu định lý dạng chuẩn Jordan</sub>

<p align="center"><kbd><img src="assets/eh980sltdj7.png" width="80%"></kbd></p>

> [!NOTE]
> Và **định lí Jordan** cho rằng mọi square matrix đều similar
> to một Jordan matrix J có dạng gồm các Jordan blocks.
> Và số block chính là số eigenvectors độc lập.
>
>
>
> Và trong trạng thái tốt nhất J chính là **Λ**.

<br>

