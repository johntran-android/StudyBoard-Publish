# Lecture 25: Symmetric Matrices And Positive Definiteness

📊 **Progress:** `28` Notes | `30` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**29 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 29 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Spectral theorem and diagonalization of symmetric matrices** · Định lý phổ và chéo hoá ma trận đối xứng |
| 1 | [Spectral theorem — motivation: importance of symmetric matrices](#node-d9qrary)<br><sub>Định lý phổ — động lực: tầm quan trọng của ma trận đối xứng</sub> |
| 2 | [Spectral theorem — statement: real eigenvalues and perpendicular eigenvectors](#node-tt6s6tw)<br><sub>Định lý phổ — phát biểu: giá trị riêng thực và vectơ riêng trực giao</sub> |
| 3 | [Spectral theorem — remark: choosing orthogonal eigenvectors for repeated eigenvalues](#node-74adry6)<br><sub>Định lý phổ — nhận xét: chọn vectơ riêng trực giao khi có nghiệm lặp</sub> |
| 4 | [Spectral theorem — property: full set of independent eigenvectors](#node-6ifom9q)<br><sub>Định lý phổ — tính chất: luôn có đủ hệ vectơ riêng độc lập</sub> |
| 5 | [Spectral theorem — derivation: normalizing eigenvectors to form orthogonal matrix Q](#node-jbwmqmp)<br><sub>Định lý phổ — dẫn xuất: chuẩn hoá vectơ riêng để tạo ma trận trực giao Q</sub> |
| 6 | [Spectral theorem — proof: eigenvectors of distinct eigenvalues are orthogonal](#node-by156v3)<br><sub>Định lý phổ — chứng minh: các vectơ riêng ứng với giá trị riêng khác nhau trực giao</sub> |
| 7 | [Spectral theorem — factorization: A = QΛQᵀ](#node-jeo4tcj)<br><sub>Định lý phổ — phân tích: A = QΛQᵀ</sub> |
| 8 | [Spectral theorem — meaning: analogy with the spectrum of light](#node-v3v0loc)<br><sub>Định lý phổ — ý nghĩa: liên hệ tương đồng với quang phổ ánh sáng</sub> |
| | **Proof that eigenvalues of symmetric matrices are real** · Chứng minh giá trị riêng của ma trận đối xứng là số thực |
| 9 | [Real eigenvalues — definition: complex conjugate and squared modulus](#node-0el7my9)<br><sub>Giá trị riêng thực — định nghĩa: số phức liên hợp và bình phương mô-đun</sub> |
| 10 | [Real eigenvalues — lemma: conjugate pairs for real matrices](#node-x9kgd1j)<br><sub>Giá trị riêng thực — bổ đề: các cặp liên hợp đối với ma trận thực</sub> |
| 11 | [Real eigenvalues — proof (1/4): setup from eigenvalue equation](#node-4fghxdb)<br><sub>Giá trị riêng thực — chứng minh (1/4): thiết lập từ phương trình giá trị riêng</sub> |
| 12 | [Real eigenvalues — proof (2/4): equating expressions for x̄ᵀAx](#node-tlpoiae)<br><sub>Giá trị riêng thực — chứng minh (2/4): đồng nhất hai biểu thức của x̄ᵀAx</sub> |
| 13 | [Real eigenvalues — proof (3/4): concluding λ equals its conjugate](#node-5tsdqv5)<br><sub>Giá trị riêng thực — chứng minh (3/4): kết luận λ bằng liên hợp của chính nó</sub> |
| 14 | [Real eigenvalues — proof (4/4): positivity of x̄ᵀx for non-zero vectors](#node-rfbv3be)<br><sub>Giá trị riêng thực — chứng minh (4/4): tính dương của x̄ᵀx với vectơ khác không</sub> |
| 15 | [Real eigenvalues — remark: outlook on complex vector spaces](#node-ksmup5x)<br><sub>Giá trị riêng thực — nhận xét: hướng tới không gian vectơ phức</sub> |
| 16 | [Real eigenvalues — definition: real symmetric matrices satisfy A = Aᵀ](#node-g7u6yre)<br><sub>Giá trị riêng thực — định nghĩa: ma trận thực đối xứng thoả mãn A = Aᵀ</sub> |
| 17 | [Real eigenvalues — extension: complex Hermitian matrices satisfy A = Āᵀ](#node-q608rwb)<br><sub>Giá trị riêng thực — mở rộng: ma trận Hermite phức thoả mãn A = Āᵀ</sub> |
| 18 | [Real eigenvalues — corollary: general validity of real eigenvalues](#node-bgxmdvz)<br><sub>Giá trị riêng thực — hệ quả: tính tổng quát của giá trị riêng thực</sub> |
| | **Spectral decomposition into projection matrices** · Khai triển phổ thành các ma trận chiếu |
| 19 | [Spectral decomposition — review: factorization A = QΛQᵀ](#node-p8lf3i0)<br><sub>Khai triển phổ — ôn lại: phân tích A = QΛQᵀ</sub> |
| 20 | [Spectral decomposition — derivation: row-by-row expansion of ΛQᵀ](#node-jjn8o5a)<br><sub>Khai triển phổ — dẫn xuất: khai triển theo hàng của tích ΛQᵀ</sub> |
| 21 | [Spectral decomposition — definition: rank-one projection matrix qᵢqᵢᵀ](#node-9mqrs37)<br><sub>Khai triển phổ — định nghĩa: ma trận chiếu hạng một qᵢqᵢᵀ</sub> |
| 22 | [Spectral decomposition — statement: A as combination of orthogonal projections](#node-p41rf2c)<br><sub>Khai triển phổ — phát biểu: biểu diễn A bằng tổ hợp các hình chiếu trực giao</sub> |
| | **Pivots and signs of eigenvalues for symmetric matrices** · Pivot và dấu của giá trị riêng của ma trận đối xứng |
| 23 | [Pivots and eigenvalues — motivation: computational difficulty of finding eigenvalues](#node-dhxsimm)<br><sub>Pivot và giá trị riêng — động lực: khó khăn khi tính giá trị riêng trực tiếp</sub> |
| 24 | [Pivots and eigenvalues — property: signs of pivots match signs of eigenvalues](#node-83e30v4)<br><sub>Pivot và giá trị riêng — tính chất: dấu của pivot trùng với dấu của giá trị riêng</sub> |
| 25 | [Pivots and eigenvalues — property: product of pivots equals determinant and eigenvalue product](#node-98g3d6e)<br><sub>Pivot và giá trị riêng — tính chất: tích các pivot bằng định thức và tích giá trị riêng</sub> |
| | **Introduction to positive definite symmetric matrices** · Mở đầu về ma trận đối xứng xác định dương |
| 26 | [Positive definite matrices — motivation: from good to excellent matrices](#node-olockqf)<br><sub>Ma trận xác định dương — động lực: từ ma trận tốt đến ma trận xuất sắc</sub> |
| 27 | [Positive definite matrices — criterion: positive eigenvalues and positive pivots](#node-ocb9kxz)<br><sub>Ma trận xác định dương — tiêu chuẩn: giá trị riêng dương và pivot dương</sub> |
| 28 | [Positive definite matrices — criterion: positivity of leading subdeterminants](#node-kiqr3vj)<br><sub>Ma trận xác định dương — tiêu chuẩn: tính dương của các định thức con chính</sub> |
| 29 | [Positive definite matrices — summary: preview of upcoming lectures](#node-sjnibmp)<br><sub>Ma trận xác định dương — tổng kết: định hướng cho các bài giảng tiếp theo</sub> |

</details>

---

<a id="node-wp5txiq"></a>

<br>

<a id="node-d9qrary"></a>

## Spectral theorem — motivation: importance of symmetric matrices
<sub>Định lý phổ — động lực: tầm quan trọng của ma trận đối xứng</sub>

<p align="center"><kbd><img src="assets/vpscx8f89t.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: đây là **matrix quan trọng nhất** trong
> các matrix: **Symmetric matrix**. Và nó sẽ
> có các tính chất đặc biệt

<br>

<a id="node-tt6s6tw"></a>

### Spectral theorem — statement: real eigenvalues and perpendicular eigenvectors
<sub>Định lý phổ — phát biểu: giá trị riêng thực và vectơ riêng trực giao</sub>

<p align="center"><kbd><img src="assets/tnqddu2sa7.png" width="80%"></kbd></p>

> [!NOTE]
> Đó là **eigenvalues của nó sẽ là số thực** (ta đã biết
> eigenvalue có thể là số phức - complex number) và
> eigenvector của chúng **perpendicular**
>
> SYMMETRIC MATRIX: REAL EIGENVALUES,
> PERPENDICULAR EIGENVECTORS

<br>

<a id="node-74adry6"></a>

#### Spectral theorem — remark: choosing orthogonal eigenvectors for repeated eigenvalues
<sub>Định lý phổ — nhận xét: chọn vectơ riêng trực giao khi có nghiệm lặp</sub>

<p align="center"><kbd><img src="assets/p785su0oob.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói rõ một chút về vụ các **eigenvector perpendicular**
> này đó là ta **nên hiểu** là **nếu có nhiều eigenvector** ví dụ
> như  với **Identity** matrix - là thứ mà ta đã biết có mọi
> eigenvalue đều bằng 1 (repeated eigenvalue) nhưng đồng
> thời **mọi vector đều là eigenvector**, ví dụ như với
> matrix Identity 2x2 đi, thì mọi vector trong R2 đều là
> eigenvector của nó. Thành ra ta **cần hiểu là** khi đó, nói mọi
> eigenvector đều vuông góc thì phải hiểu là **có thể chọn ra
> một bộ eigenvector vuông góc** trong trường hợp có vô số
> eigenvector độc lập như của Identity matrix.
>
>
>
> Tóm lại là đv symmetric matrix thì **nếu có hữu hạn các
> eigenvector thì chúng sẽ vuông góc nhau**. Còn nếu có
> nhiều engenvector như đối với I thì phát biểu trên có nghĩa
> là ta l**uôn có thể chọn ra một bộ eigenvector vuông góc.**

<br>

<a id="node-6ifom9q"></a>

##### Spectral theorem — property: full set of independent eigenvectors
<sub>Định lý phổ — tính chất: luôn có đủ hệ vectơ riêng độc lập</sub>

<p align="center"><kbd><img src="assets/abx30e13ds4.png" width="80%"></kbd></p>

> [!NOTE]
> Và đối với matrix **SYMMETRIC** **LUÔN CÓ** **ĐỦ BỘ (n, là số
> column của A) EIGENVECTOR ĐỘC LẬP** - Là điều kiện mà
> trong bài trước ta đã biết, để matrix có thể phân tách thành A =
> SΛS⁻¹ và AS = SΛ (Diagonalization hay Eigen-decomposition)
>
>
>
> ôn lại tí, bữa trước gs có nói, đối với matrix thì **nếu mọi
> eigenvalue đều distinct** (khác nhau) thì ta sẽ **chắc chắn có
> các eigenvector** độc lập.
>
>
>
> Nhưng **nếu có repeat eigenvalue, thì vẫn có thể có các
> eigenvector độc lập nhưng phải kiểm tra lại**, ví dụ điển hình
> là I, có mọi eigenvalue = 1 nhưng vẫn có  đủ bộ n eigenvector
> độc lập. Thì **symmetric matrix cũng vậy**, nếu có repeat
> eigenvalue thì nó sẽ có "the whole plane of eigenvectors"
>
> SYMMETRIC LUÔN CÓ ĐỦ BỘ (n, là số
> column của A) EIGENVECTOR ĐỘC LẬP

**🔗 See also:** [AS = SΛ — proof (5/5): invertibility condition of S](./lecture_22_diagonalization_and_powers_of_a.md#node-2jhlbd4)

<br>

<a id="node-jbwmqmp"></a>

###### Spectral theorem — derivation: normalizing eigenvectors to form orthogonal matrix Q
<sub>Định lý phổ — dẫn xuất: chuẩn hoá vectơ riêng để tạo ma trận trực giao Q</sub>

<p align="center"><kbd><img src="assets/j5ftv50z82m.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Thế thì nếu trong trường hợp này, **khi các eigenvector
> perpendicular**, thì ta có thể có gì?
>
>
>
> Gs khi symmetric matrix cho phép có thêm vụ các eigenvectors
> perpendicular, thì ta có thể **scale chúng để có unit norm vector**.
> Tức là ta có **N eigenvector** **ORTHONORMAL.**
>
>
>
> Gs khi đó S có thể thay bằng gì?
>
>
>
> Thử trả lời: Q - **ORTHOGONAL MATRIX**
>
>
>
> ====
>
>
>
> Ở đây có thể hiểu thế này, nếu x là eigenvector thì ta có Ax = λx
> việc chia x cho length x để đưa x về unit norm có thể làm như sau:
>
>
>
> Chia hai vế cho norm x: Ax/||x|| = λx/||x||
>
>
>
> rõ ràng điều này cho ta unit vector q = x/||x|| vẫn là eigenvector của A
> với eigenvalue vẫn là λ thôi.

<br>

<a id="node-by156v3"></a>

###### Spectral theorem — proof: eigenvectors of distinct eigenvalues are orthogonal
<sub>Định lý phổ — chứng minh: các vectơ riêng ứng với giá trị riêng khác nhau trực giao</sub>

<p align="center"><kbd><img src="assets/5xcu8yxdwnp.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng vậy, S lúc này trở thành Q - **ORTHOGONAL matrix**
> (**SQUARE** matrix và có các **ORTHONORMAL COLUMNS**)
>
>
>
> Review lại: Không phải cứ có các columns orthonormal
> (orthogonal và unit length) là trở thành orthogonal matrix, 
> mà phải là square matrix, đương nhiên khi đó matrix sẽ
> fullrank)
>
>
>
> Trong sách gs có **chứng minh tại sao Symmetric matrix lại
> có orthogonal eigenvectors:**
>
>
>
> Gọi x, y là eigenvector của A với eigenvalue tương ứng là
> λ1, λ2:
>
>
>
> Ax = λ1x; Ay = λ2y
>
>
>
> Ta sẽ tính dot product của λ1x với y:
>
>
>
> (**λ1x)ᵀy** = (Ax)ᵀy (vì Ax = λ1x)
>
>
>
> = xᵀAᵀy ((Ax)ᵀ = xᵀAᵀ)
>
>
>
> = xᵀAy (vì Aᵀ=A do symmetric)
>
>
>
> = xᵀλ2y (do Ay = λ2y)
>
>
>
> = λ2**xᵀy** (đưa λ2 lên trước vì là scalar)
>
>
>
> Vậy **λ1xᵀy = λ2xᵀy, mà λ1 khác λ2 do ta đang assum hai 
> eigenvalue khác nhau. Vậy suy ra xᵀy = 0 ⇒ x,y vuông góc**
>
> Với Symmetric matrix, S (matrix các eigenvectors) lúc
> này trở thành Q - ORTHOGONAL matrix

<br>

<a id="node-jeo4tcj"></a>

###### Spectral theorem — factorization: A = QΛQᵀ
<sub>Định lý phổ — phân tích: A = QΛQᵀ</sub>

<p align="center"><kbd><img src="assets/ee3v0m6oavc.png" width="80%"></kbd></p>

> [!NOTE]
> Và như ta đã biết với orthogonal matrix, **Q inverse** chính là
> **Q transpose (*)**, Từ đó ta có **A = QΛQᵀ**
>
>
>
> gs cho rằng đây chính là **công thức nổi tiếng** của Linear
> Algebra
>
>
>
> Và dễ hiểu rằng **khi nào ta có một matrix A thỏa A = QΛQᵀ**
> thì ta cũng có thể **suy ra nó symmetric**, đơn giản bằng
> cách tính **Aᵀ** = (QΛQᵀ)ᵀ = [(QΛ)Qᵀ]ᵀ = (Qᵀᵀ)(Q.Λ)ᵀ
> Q(ΛTQᵀ) = **QΛQᵀ = A**
>
>
>
> (dùng (AB)ᵀ = BᵀAᵀ và ΛT = Λ, diagonal matrix, đương nhiên
> cũng symmetric)
>
>
>
> ===
>
>
>
> (*): Ôn lại nhanh, là vì với Q, các columns **orthogonal** và
> **length bằng 1**. Nên **QᵀQ = QQᵀ = I** (các columns dot
> product với chính nó thì bằng norm = 1, còn dot product với
> khác nó thì thành 0 do perpendicular) ⇒ **Qᵀ chính là Q⁻¹**
>
> Và vì với orthogonal matrix thì
> Qᵀ = Q⁻¹ nên A = QΛQᵀ

<br>

<a id="node-v3v0loc"></a>

###### Spectral theorem — meaning: analogy with the spectrum of light
<sub>Định lý phổ — ý nghĩa: liên hệ tương đồng với quang phổ ánh sáng</sub>

<p align="center"><kbd><img src="assets/ondaticwmb.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây chính là **SPECTRUM THEOREM**.
>
>
>
> Có cái tên như vậy (spectrum = **quang phổ**) ý là giống như
> trong quang học ta có thể **phân tách một chùm ánh sáng
> trắng** thành một **dải các màu "nguyên chất" (pure)** thì đây
> cũng vậy, hiểu nôm na là ta **phân tách matrix A thành các
> eigenvector** mà các **eigenvector này orthonormal**, có thể
> hiểu là "pure thing" đối với matrix.
>
> SPECTRUM THEOREM

<br>

<a id="node-0el7my9"></a>

###### Real eigenvalues — definition: complex conjugate and squared modulus
<sub>Giá trị riêng thực — định nghĩa: số phức liên hợp và bình phương mô-đun</sub>

<p align="center"><kbd><img src="assets/hzcirkygge.png" width="80%"></kbd></p>

> [!NOTE]
> ở đây gs nói về một khái niệm mà ta sẽ cần nhớ lại, hay bổ
> sung đó là **Số phức liên hợp** (**conjugate**).
>
>
>
> Một cách ngắn gọn nhất thì **conjugate của một complex**
> number (chú ý, số thực real number và số ảo imaginary
> number đều là subset của complex number - là số có phần
> real và phần imaginary) a, LÀ MỘT SỐ PHỨC KHÁC mà
> khi nhân với nó sẽ cho ra **tổng bình phương của phần
> thực và phần ảo** - chính là **bình phương của modulus
> của complex number**
>
>
>
> Ví dụ **a = u + v × i**, thì conjugate của a là **u - v × i** để rồi
>
>
>
> a*(conjugate of a) = (u + v × i)(u - v × i) 
>
>
>
> = u² - (v × i)^2 
>
>
>
> = u² - (v²)*(i²) 
>
>
>
> = u² - v²(-1)  (i² = -1)
>
>
>
> = **u² + v² chính là square của modulus.**

**🔗 See also:** [Real eigenvalues — proof (4/4): positivity of x̄ᵀx for non-zero vectors](#node-rfbv3be)

<br>

<a id="node-x9kgd1j"></a>

###### Real eigenvalues — lemma: conjugate pairs for real matrices
<sub>Giá trị riêng thực — bổ đề: các cặp liên hợp đối với ma trận thực</sub>

<p align="center"><kbd><img src="assets/mdcb3lnzjt.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể ta sẽ chấp nhận điều mà gs nói ở đây:
>
>
>
> Nếu **Ax = λx** thì phương trình này **cũng đúng khi
> dùng conjugate** của mọi cái: A, x, λ
>
>
>
> Tức là A_conj x_conj = λ_conj * x_conj , có nghĩa là
>
>
>
> Và vì A đang xét là real **matrix**, nên A_conj = A
>
>
>
> (ý là matrix A cũng có conjugate vì như đã nói số thực là
> subset của một tập hợp lớn hơn - complex number,
> nhưng số thực thì đương nhiên coi như số phức với phần
> ảo = 0, nên conjugate của nó cũng là chính nó)
>
>
>
> A x_conj = λ_conj * x_conj
>
>
>
> Và phương trình này nói rằng, với **real** matrix, **nếu x,
> λ là eigenvector và eigenvalue** của A thì **x_conj, λ_conj
> cũng là eigenvector và eigenvalue** của A. Dĩ nhiên khi
> đó x_conj, λ_conj có thể là complex value.
>
>
>
> Nói thêm ở trong sách có một ví dụ cho thấy real matrix A, có
> hai eigenvalue là conjugate của nhau cũng như hai eigenvector
> cũng là conjugate của nhau.
>
> Nếu matrix A REAL: có eigenvector x, eigenvalue λ thì
> conjugate của x, conjugate của λ cũng là eigenvector
> và eigenvalue của A

<br>

<a id="node-4fghxdb"></a>

###### Real eigenvalues — proof (1/4): setup from eigenvalue equation
<sub>Giá trị riêng thực — chứng minh (1/4): thiết lập từ phương trình giá trị riêng</sub>

<p align="center"><kbd><img src="assets/g5bvj6vzzsg.png" width="80%"></kbd></p>

<br>

<a id="node-tlpoiae"></a>

###### Real eigenvalues — proof (2/4): equating expressions for x̄ᵀAx
<sub>Giá trị riêng thực — chứng minh (2/4): đồng nhất hai biểu thức của x̄ᵀAx</sub>

<p align="center"><kbd><img src="assets/51iqzrmghch.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/fqvd4ezuzsj.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì: 
>
>
>
> i) Từ Ax = λx, nhân hai vế (vào bên trái) với (**x_conj)ᵀ** ,
>
>
>
> Đương nhiên, vì x_bar, hay x_conj cũng là vector, chỉ
> là các component của nó đổi dấu phần ảo của component
> tương ứng của x. Nên nhân vào hai vế ý là ta dot product
>
>
>
> ta có:
>
>
>
> Ax = λx⇔ **(x_bar)ᵀ**Ax = **(x_bar)ᵀ**λx
>
>
>
> ii) Từ (x_bar)ᵀA = (x_bar)ᵀ(λ_bar)
>
>
>
> nhân hai vế cho x (vào bên phải):
>
>
>
> (x_bar)ᵀA**x** = (x_bar)ᵀ(λ_bar)**x** 
>
>
>
> ⇔ (x_bar)ᵀAx =λ_bar(x_bar)ᵀ**x** (dời λ_bar lên trước)
>
>
>
> ⇔ (x_bar)ᵀλx = λ_bar(x_bar)ᵀx (Ax = λx)
>
> Nếu matrix A, REAL & **SYMMETRIC** THÌ
> EIGENVECTOR VÀ EIGENVALUE CŨNG REAL, khi đó
> đương nhiên x_conj và λ_conj cũng bằng chính nó

<br>

<a id="node-5tsdqv5"></a>

###### Real eigenvalues — proof (3/4): concluding λ equals its conjugate
<sub>Giá trị riêng thực — chứng minh (3/4): kết luận λ bằng liên hợp của chính nó</sub>

<p align="center"><kbd><img src="assets/zrhmjy77cu.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, ta có:
>
>
>
> (x_bar)ᵀλx = λ_bar(x_bar)ᵀx
>
>
>
> ⇔ λ(x_bar)ᵀx = λ_bar(x_bar)ᵀx
>
>
>
> vì (**x_bar)ᵀx** (chính là norm của xᵀx) **khác 0** (gs nói ta sẽ
> nói cái nay sau) 
>
>
>
> Chia hai vế cho (x_bar)ᵀx ta có:  
>
>
>
> **λ** = **λ_bar**
>
>
>
> Và từ đó, ta có thể kết luận **λ là real number: đối với
> symmetric real matrix, eigenvalues là số thực**

<br>

<a id="node-rfbv3be"></a>

###### Real eigenvalues — proof (4/4): positivity of x̄ᵀx for non-zero vectors
<sub>Giá trị riêng thực — chứng minh (4/4): tính dương của x̄ᵀx với vectơ khác không</sub>

<p align="center"><kbd><img src="assets/0frta9r3thw.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ xem xét **x_barᵀx**: Nhắc lại **x_bar** là
> **vector** mà **mỗi component** là **conjugate của các
> phần tử** tương ứng **của** **x**
>
>
>
> (**conjugate** là khái niệm nhắc lại lần nữa, nếu một
> **complex number** n = a + b × i thì conjugate của nó là
> n_bar = a - b × i, tức là nó **đổi dấu của phần ảo, và cũng
> dễ hiểu với số thực, tức không có phần ảo thì lấy gì đổi
> dấu, thì conjugate của số thực cũng là chính nó**)
>
>
>
> tức **x_bar** (conjugate of x) là vector: **[x1_bar, x2_bar....]**
>
>
>
> Vậy **x_barᵀx** là dot product của hai vector:
>
>
>
> Đương nhiên là = **x1_bar × x1** + **x2_bar × x2** + ....
>
>
>
> và **x1_bar × x1** chỉ còn **tổng bình phương của các real
> part** như lúc nãy đã nói, không còn phần ảo (imaginary)
> nữa
>
>
>
> Và từ đó cho ta **kết luận là x_barᵀx dương** (? không âm thì
> đúng hơn chứ, vì norm vector có thể bằng 0), và **ta
> có thể cancel out hai vế**

**🔗 See also:** [Real eigenvalues — definition: complex conjugate and squared modulus](#node-0el7my9)

<br>

<a id="node-ksmup5x"></a>

###### Real eigenvalues — remark: outlook on complex vector spaces
<sub>Giá trị riêng thực — nhận xét: hướng tới không gian vectơ phức</sub>

<p align="center"><kbd><img src="assets/ngiufwn1lnr.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ gặp lại trong bài sau về việc
> deal với complex number

<br>

<a id="node-g7u6yre"></a>

###### Real eigenvalues — definition: real symmetric matrices satisfy A = Aᵀ
<sub>Giá trị riêng thực — định nghĩa: ma trận thực đối xứng thoả mãn A = Aᵀ</sub>

<p align="center"><kbd><img src="assets/hm2n19ir7nn.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên **good matrix** là matrix **real** và **symmetric**
> cho phép **A = Aᵀ**

<br>

<a id="node-q608rwb"></a>

###### Real eigenvalues — extension: complex Hermitian matrices satisfy A = Āᵀ
<sub>Giá trị riêng thực — mở rộng: ma trận Hermite phức thoả mãn A = Āᵀ</sub>

<p align="center"><kbd><img src="assets/pbkh5p2r78g.png" width="80%"></kbd></p>

> [!NOTE]
> Nhưng gs cho biết nếu **symmetric**, thì dù A có là
> matrix complex value thì A cũng bằng **A_conj** luôn

<br>

<a id="node-bgxmdvz"></a>

###### Real eigenvalues — corollary: general validity of real eigenvalues
<sub>Giá trị riêng thực — hệ quả: tính tổng quát của giá trị riêng thực</sub>

<p align="center"><kbd><img src="assets/v5fby90ya6c.png" width="80%"></kbd></p>

> [!NOTE]
> Thành ra vẫn có được quá trình suy luận hồi nãy để kết
> luận **đối với symmetric matrix, eigenvalue là real number**

<br>

<a id="node-p8lf3i0"></a>

###### Spectral decomposition — review: factorization A = QΛQᵀ
<sub>Khai triển phổ — ôn lại: phân tích A = QΛQᵀ</sub>

<p align="center"><kbd><img src="assets/kjmuoywxr7j.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp theo, gs viết lại điều ta có hồi nãy nhờ A symmetric: 
>
>
>
> **A = QΛQᵀ**
>
>
>
> Và ta nhớ Q chính là S - matrix các **eigenvectors**, chẳng
> qua khi A symmetric, **các eigenvectors trở nên orthogonal**
> và unit norm, khiến cho S trở thành orthogonal matrix Q.

**🔗 See also:** [Exercise 3.21 — proof using eigenvalues and eigenvectors *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/37_exercises.md#node-3ldsqi5)

<br>

<a id="node-jjn8o5a"></a>

###### Spectral decomposition — derivation: row-by-row expansion of ΛQᵀ
<sub>Khai triển phổ — dẫn xuất: khai triển theo hàng của tích ΛQᵀ</sub>

<p align="center"><kbd><img src="assets/u5dqnh5aaml.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có thể triển khai ra để thấy, đầu tiên là **ΛQᵀ**:
>
>
>
> Hãy nhớ "**góc nhìn row**", **nhân một row** **với một matrix** thì sẽ
> là thực hiện linear combination của các row của matrix, với coefficients
> là các components của row vector.Ở đây các row vector là các row của của Λ. Ví dụ nhân **row đầu tiên
> của Λ**, là **[λ1, 0,.. 0] với matrix** Qᵀ có các rows là q1T, q2ᵀ...)
>
>
>
> Kết qủa sẽ **là một row mới**: là λ1q1ᵀ + 0q2ᵀ+...0qnᵀ = **λ1q1ᵀ**,
> chính là **row đầu tiên của ΛQᵀ**
>
>
>
> Vậy đây chính là nó **CHỈ** **LẤY ROW 1** của Qᵀ, **CHÍNH LÀ
> EIGENVECTOR THỨ 1 CỦA A**, và **SCALE NÓ VỚI λ1** để hàng
> thứ 1 của ΛQᵀ sẽ là λ1q1ᵀ
>
>
>
> Tương tự row thứ 2 của Λ khi nhân với Qᵀ, sẽ có kết quả là nó sẽ
> **CHỈ LẤY ROW 2** của **Qᵀ, CHÍNH LÀ EIGENVECTOR THỨ 2 CỦA
> A**, và **SCALE NÓ BỞI λ2** để hàng thứ 2 của ΛQᵀ sẽ  là λ2q2ᵀ
>
>
>
> Và các row vector tiếp theo (của matrix Λ) cũng tạo nên các linear
> combination của các Qᵀ's row, để làm thành các row tiếp theo của
> matrix kết quả.
>
>
>
> Dễ thấy sẽ lần lượt là λ2q2ᵀ, λ3q3ᵀ...
>
>
>
> Và kết quả này giống y như **nhân từng mỗi row của Qᵀ với
> eigenvalue tương ứng** vậy.
>
>
>
> ===
>
>
>
> Tiếp kết quả đó (matrix ΛQᵀ) khi nhân với Q: Q(ΛQᵀ) ta sẽ nhân  theo
> kiểu **từng cột của Q** nhân với **từng hàng của ΛQᵀ**, cho ra **các
> rank 1 matrix**: λ1.**q1q1ᵀ**, λ2 × q2q2ᵀ...
>
>
>
> Và **tổng các rank 1 matrix này lại** sẽ là kết quả là matrix A

<br>

<a id="node-9mqrs37"></a>

###### Spectral decomposition — definition: rank-one projection matrix qᵢqᵢᵀ
<sub>Khai triển phổ — định nghĩa: ma trận chiếu hạng một qᵢqᵢᵀ</sub>

<p align="center"><kbd><img src="assets/5c6u08qgmpo.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs nhắc ta nhớ rằng, matrix **q1q1ᵀ** **CHÍNH LÀ**
> **PROJECTION MATRIX** giúp **project lên vector q1**
>
>
>
> Ta nhớ lại công thức của projection matrix lên vector a
> là P = aaᵀ/aᵀa (lập luận nhanh: aᵀe = 0 ⇔ aᵀ(b-p) =
> 0 ⇔ aᵀ(b-ax) = 0 ⇔ aᵀb - aᵀax = 0 ⇔ x = aᵀb/aᵀa
> ⇒ p = ax = aaᵀb/aᵀa =Pb ⇒ P = **aaᵀ/aᵀa**)
>
>
>
> mà **q đã là unit norm** nên đương nhiên **qᵀq = 1**, thì
> thành ra **q1q1ᵀ** **chính là q1q1ᵀ/q1Tq1**, và là projection
> matrix lên vector q1.
>
>
>
> tương tự **q2q2ᵀ** chính là **Projection matrix giúp project
> lên q2..**.
>
>
>
> Gs kiểm tra lại tính chất P² = P của các projection
> matrix này: (q1q1ᵀ)^2 =  q1q1ᵀ q1q1ᵀ = q1 (q1Tq1)
> q1ᵀ = q1q1ᵀ → thỏa tính chất này vì (q1Tq1) = 1

<br>

<a id="node-p41rf2c"></a>

###### Spectral decomposition — statement: A as combination of orthogonal projections
<sub>Khai triển phổ — phát biểu: biểu diễn A bằng tổ hợp các hình chiếu trực giao</sub>

<p align="center"><kbd><img src="assets/7biirbhznai.png" width="80%"></kbd></p>

> [!NOTE]
> từ đó ta thấy **mọi symmetric matrix** đều có thể phân
> tách thành c**ombination** của các **PERPENDICULAR
> PROJECTION MATRIX**.
>
>
>
> Ý nói các projection matrix này giúp **project lên các
> vector q perpendicular nhau.**
>
>
>
> Và từ đây giúp hiểu rằng: Giả sử khi nhân matrix 
> A có tính chất trên với vector x: Ax. Thì ta sẽ có
>
>
>
> Ax = QΛQᵀx  = (λ1q1q1ᵀ + λ2q2q2ᵀ + ..)x
>
>
>
> = λ1q1q1ᵀx + λ2q2q2ᵀx + ..
>
>
>
> Thì **λ1q1q1ᵀx** cho ta **vector projection của x lên q1**, 
> sau đó **scale với λ1**
>
>
>
> Tương tự **λ2q2q2ᵀx** cho ta **vector projection của x lên
> q2**, sau đó **scale với λ2**.
>
>
>
> tiếp tục như vậy để rồi hiệu quả Ax sẽ giống như ta tách
> x thành tổng các hình chiếu của nó lên các eigenvector của
> A sau khi đã scale bởi eigenvalue
>
> mọi symmetric matrix đều có thể phân tách thành
> combination của các PERPENDICULAR
> PROJECTION MATRIX.

<br>

<a id="node-dhxsimm"></a>

###### Pivots and eigenvalues — motivation: computational difficulty of finding eigenvalues
<sub>Pivot và giá trị riêng — động lực: khó khăn khi tính giá trị riêng trực tiếp</sub>

<p align="center"><kbd><img src="assets/isjf9d70qy.png" width="80%"></kbd></p>

> [!NOTE]
> Sau đó gs nói về việc tìm eigenvalue của một matrix 50x50,
> trong vài chục năm trước là không thể nếu tính bằng tay. Và
> hiện nay dù có thể dùng mathlab để solve characteristic
> function thì gs cho biết mathlab cũng sẽ complain (ý nói nó
> tính cũng sẽ rất chậm) đồng thời kết quả cũng không đáng tin.

<br>

<a id="node-83e30v4"></a>

###### Pivots and eigenvalues — property: signs of pivots match signs of eigenvalues
<sub>Pivot và giá trị riêng — tính chất: dấu của pivot trùng với dấu của giá trị riêng</sub>

<p align="center"><kbd><img src="assets/stgljdncy1p.png" width="80%"></kbd></p>

> [!NOTE]
> Tuy nhiên gs cho biết **mathlab** sẽ rất **dễ dàng thực
> hiện elimination** để **tìm ra các pivots**.
>
>
>
> Đương nhiên, **các pivots không phải là eigenvalue của A**
> (trừ khi A là triangular matrix),  nó **chỉ là eigenvalue của
> U** thôi
>
>
>
> Nhưng ta sẽ biết một sự thật rất hữu ích đó là **DẤU
> CỦA PIVOT, SẼ** **CÙNG DẤU CỦA EIGENVALUE**
>
>
>
> Hay nói cách khác, từ các pivot (là eigenvalue của U),
> **ta sẽ biết có bao nhiêu eigenvalue của A là dương và
> bao nhiêu là âm**. Từ đó **thu hẹp phạm vi tìm kiếm** các
> eigenvalue
>
> VỚI SYMMETRIC MATRIX **DẤU CỦA PIVOT**, SẼ **CÙNG
> DẤU CỦA EIGENVALUE**

<br>

<a id="node-98g3d6e"></a>

###### Pivots and eigenvalues — property: product of pivots equals determinant and eigenvalue product
<sub>Pivot và giá trị riêng — tính chất: tích các pivot bằng định thức và tích giá trị riêng</sub>

<p align="center"><kbd><img src="assets/vrr7p3028yn.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói rằng **không ai lẫn lộn rằng các pivots (của U) là 
> eigenvalue của A** cả, nhưng ta có thể **tính tích các 
> pivots và nó chính là tích các eigenvalue của A**. 
> Gs hỏi là tại sao?
>
>
>
> Thử trả lời: là bởi **với triangular matrix, các entry trên đường chéo
> chính là các eigenvalues** (và nó cũng chính là các pivot, vì
> luôn đang chỉ nói về square matrix). Do đó tích của chúng
> đương nhiên chính là tích các eigenvalue, và nó cũng **chính là
> determinant**.
>
>
>
> Mà ta cũng lại biết rằng **quá trình elimination không thay đổi
> giá trị tuyệt đối của determinant** (có đổi thì chỉ là đổi dấu do
> trong quá trình nếu có bước row exchange thôi)
>
>
>
> Vậy det A  = +/- det U = tích các pivots, và dĩ nhiên **det A
> cũng là tích các eigenvalue của A.**
>
> Eliminate A thành U, **TÍCH CÁC PIVOT CỦA U** (cũng là
> eigenvalues của U), là **DETERMINANT** thì vì elimination
> không thay đổi trị tuyệt đối của det, nên đó cũng là
> det A, và chính là **TÍCH CÁC EIGENVALUES CỦA A**

<br>

<a id="node-olockqf"></a>

###### Positive definite matrices — motivation: from good to excellent matrices
<sub>Ma trận xác định dương — động lực: từ ma trận tốt đến ma trận xuất sắc</sub>

<p align="center"><kbd><img src="assets/ttupvms2j1k.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng nếu ta đã nói **SYMMETRIC** matrix là
> **GOOD** matrix, thì **POSITIVE DEFINITE SYMMETRIC**
> matrix thì là **EXCELLENT** matrix

<br>

<a id="node-ocb9kxz"></a>

###### Positive definite matrices — criterion: positive eigenvalues and positive pivots
<sub>Ma trận xác định dương — tiêu chuẩn: giá trị riêng dương và pivot dương</sub>

<p align="center"><kbd><img src="assets/5mjt5g83133.png" width="80%"></kbd></p>

> [!NOTE]
> Với POSITIVE DEFINITE MATRIX, **MỌI EIGENVALUE
> ĐỀU POSITIVE**, và **MỌI PIVOT CŨNG POSITIVE**
>
>
>
> Gs cho một ví dụ và thấy pivots của nó (đưa matrix về U)
> và eigenvalue của nó (solve characteristic equation) đều
> POSITIVE
>
> Với POSITIVE DEFINITE MATRIX, MỌI EIGENVALUE
> ĐỀU POSITIVE, và MỌI PIVOT CŨNG POSITIVE

<br>

<a id="node-kiqr3vj"></a>

###### Positive definite matrices — criterion: positivity of leading subdeterminants
<sub>Ma trận xác định dương — tiêu chuẩn: tính dương của các định thức con chính</sub>

<p align="center"><kbd><img src="assets/7wlqte2lfs3.png" width="80%"></kbd></p>

> [!NOTE]
> Và phát biểu thứ 3 về **POSITIVE DEFINITE SYMMETRIC**:
> Mọi "**SUB DETERMINANTS" ĐỀU POSITIVE** ý là, nếu
> nói positive definite Symmetric matrix có determinant
> positive thì không đúng
>
>
>
> Vì có thể có matrix như [[-1 0] [0 -3]], vẫn symmetric, và
> positive det nhưng các eigenvalue và pivot đều âm.
>
>
>
> Nên thay vào đó, phát biểu rằng với Positive Definite
> matrix thì determinants của các sub-matrices đều positive
> thì sẽ đúng

<br>

<a id="node-sjnibmp"></a>

###### Positive definite matrices — summary: preview of upcoming lectures
<sub>Ma trận xác định dương — tổng kết: định hướng cho các bài giảng tiếp theo</sub>

<p align="center"><kbd><img src="assets/41tm0f1tqm8.png" width="80%"></kbd></p>

> [!NOTE]
> và hai bài sau ta sẽ
> tổng hợp hết lại

<br>

