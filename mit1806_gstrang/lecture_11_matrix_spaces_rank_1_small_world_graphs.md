# Lecture 11: Matrix Spaces; Rank 1; Small World Graphs

📊 **Progress:** `33` Notes | `34` Screenshots | `11` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**34 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 34 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction** · Mở đầu |
| 1 | [Introduction — overview of Lecture 11](#node-6yimf88)<br><sub>Mở đầu — tổng quan Bài 11</sub> |
| | **Matrix spaces and bases** · Không gian ma trận và cơ sở |
| 2 | [Matrix spaces — definition: matrices as elements of a vector space](#node-q4jrt2z)<br><sub>Không gian ma trận — định nghĩa: ma trận là phần tử của không gian vector</sub> |
| 3 | [Matrix spaces — example: symmetric and upper triangular subspaces](#node-rscfhbb)<br><sub>Không gian ma trận — ví dụ: không gian con ma trận đối xứng và tam giác trên</sub> |
| 4 | [Matrix spaces — standard basis and dimension of R^(3x3)](#node-9ako3jo)<br><sub>Không gian ma trận — cơ sở chuẩn và số chiều của R^(3x3)</sub> |
| 5 | [Matrix spaces — dimensions of symmetric and upper triangular subspaces](#node-8gda1z6)<br><sub>Không gian ma trận — số chiều của không gian con đối xứng và tam giác trên</sub> |
| 6 | [Matrix spaces — intersection of S and U as diagonal matrices](#node-dtpyrq9)<br><sub>Không gian ma trận — giao của S và U là các ma trận chéo</sub> |
| | **Subspace intersection, sum, and dimension formula** · Giao, tổng của không gian con và công thức số chiều |
| 7 | [Subspace dimensions — why union of subspaces is not a subspace](#node-20agvz8)<br><sub>Số chiều không gian con — tại sao hợp hai không gian con không là không gian con</sub> |
| 8 | [Subspace dimensions — sum of subspaces S + U equals M](#node-ghiktqb)<br><sub>Số chiều không gian con — tổng không gian con S + U bằng M</sub> |
| 9 | [Subspace dimensions — comparing dimensions of intersection and sum](#node-sxwwix6)<br><sub>Số chiều không gian con — so sánh số chiều của giao và tổng</sub> |
| 10 | [Subspace dimensions — grassmann dimension formula for subspaces](#node-ri2ahk4)<br><sub>Số chiều không gian con — công thức số chiều Grassmann cho không gian con</sub> |
| | **Function spaces and differential equations** · Không gian hàm và phương trình vi phân |
| 11 | [Function spaces — solution space of a linear differential equation](#node-3yvsiaj)<br><sub>Không gian hàm — không gian nghiệm của phương trình vi phân tuyến tính</sub> |
| 12 | [Function spaces — functions satisfying vector space axioms](#node-08x65pz)<br><sub>Không gian hàm — hàm số thỏa mãn các tiên đề không gian vector</sub> |
| | **Rank-1 matrices as building blocks** · Ma trận hạng 1 làm khối xây dựng cơ bản |
| 13 | [Rank-1 matrices — condition for a 2x3 matrix to have rank 1](#node-dsgo74o)<br><sub>Ma trận hạng 1 — điều kiện để ma trận 2x3 có hạng bằng 1</sub> |
| 14 | [Rank-1 matrices — row space and column space of rank-1 matrix](#node-u7u0fel)<br><sub>Ma trận hạng 1 — không gian dòng và cột của ma trận hạng 1</sub> |
| 15 | [Rank-1 matrices — outer product representation A = u vᵀ](#node-tr5j7kf)<br><sub>Ma trận hạng 1 — biểu diễn tích ngoài A = u vᵀ</sub> |
| 16 | [Rank-1 matrices — application to low-rank matrices and LoRA](#node-7gk57e5)<br><sub>Ma trận hạng 1 — ứng dụng vào ma trận hạng thấp và LoRA</sub> |
| 17 | [Rank-1 matrices — building blocks of arbitrary rank-k matrices](#node-2dlvaq2)<br><sub>Ma trận hạng 1 — khối xây dựng của ma trận hạng k bất kỳ</sub> |
| | **Non-subspace of fixed-rank matrices** · Tập ma trận có hạng cố định không là không gian con |
| 18 | [Rank subsets — question: do rank-4 matrices form a subspace?](#node-c01gf4n)<br><sub>Tập ma trận theo hạng — câu hỏi: ma trận hạng 4 có tạo thành không gian con?</sub> |
| 19 | [Rank subsets — testing rank of the sum of two rank-4 matrices](#node-7kwg37n)<br><sub>Tập ma trận theo hạng — kiểm tra hạng của tổng hai ma trận hạng 4</sub> |
| 20 | [Rank subsets — conclusion: fixed-rank matrices are not a subspace](#node-pxve33a)<br><sub>Tập ma trận theo hạng — kết luận: ma trận hạng cố định không là không gian con</sub> |
| | **Subspace v1+v2+v3+v4=0 and the four fundamental subspaces** · Không gian con v1+v2+v3+v4=0 và bốn không gian con cơ bản |
| 21 | [Four subspaces — verifying vectors with zero sum form a subspace](#node-r8bu0wl)<br><sub>Bốn không gian con — chứng minh vector có tổng bằng 0 tạo thành không gian con</sub> |
| 22 | [Four subspaces — question: finding basis and dimension of S](#node-99doyu3)<br><sub>Bốn không gian con — câu hỏi: tìm cơ sở và số chiều của S</sub> |
| 23 | [Four subspaces — framing S as the nullspace of matrix 1 1 1 1](#node-k0vo80d)<br><sub>Bốn không gian con — mô tả S là nullspace của ma trận 1 1 1 1</sub> |
| 24 | [Four subspaces — computing dimension of nullspace via n - r](#node-amu0lle)<br><sub>Bốn không gian con — tính số chiều nullspace qua công thức n - r</sub> |
| 25 | [Four subspaces — determining basis of N(A) using special solutions](#node-30d7nqe)<br><sub>Bốn không gian con — xác định cơ sở N(A) bằng nghiệm đặc biệt</sub> |
| 26 | [Four subspaces — concluding the basis of subspace S](#node-35iizs0)<br><sub>Bốn không gian con — kết luận cơ sở của không gian con S</sub> |
| 27 | [Four subspaces — column space C(A) as a subspace of R¹](#node-heyh5a8)<br><sub>Bốn không gian con — không gian cột C(A) là không gian con của R¹</sub> |
| 28 | [Four subspaces — column space C(A) spans entire R¹](#node-lq805ld)<br><sub>Bốn không gian con — không gian cột C(A) bao phủ toàn bộ R¹</sub> |
| 29 | [Four subspaces — left nullspace N(Aᵀ) definition and dimension](#node-jy31k1q)<br><sub>Bốn không gian con — định nghĩa và số chiều của left nullspace N(Aᵀ)</sub> |
| 30 | [Four subspaces — confirming N(Aᵀ) contains only zero vector](#node-abdcf7y)<br><sub>Bốn không gian con — xác nhận N(Aᵀ) chỉ chứa vector không</sub> |
| 31 | [Four subspaces — dimension check across all four fundamental subspaces](#node-i918k6o)<br><sub>Bốn không gian con — kiểm tra số chiều của cả bốn không gian con</sub> |
| | **Introduction to graphs and small world graphs** · Giới thiệu về đồ thị và đồ thị thế giới nhỏ |
| 32 | [Graphs — definition: nodes, edges, and incidence matrices](#node-ddsi7qo)<br><sub>Đồ thị — định nghĩa: nút, cạnh và ma trận liên kết</sub> |
| 33 | [Graphs — example: social networks and degrees of separation](#node-kttqhwf)<br><sub>Đồ thị — ví dụ: mạng xã hội và các bậc liên kết</sub> |
| 34 | [Graphs — preview of path distances in small world graphs](#node-ivf8ywo)<br><sub>Đồ thị — dự báo khoảng cách đường đi trong đồ thị thế giới nhỏ</sub> |

</details>

---

<a id="node-4n31leg"></a>

<br>

<a id="node-6yimf88"></a>

## Introduction — overview of Lecture 11
<sub>Mở đầu — tổng quan Bài 11</sub>

<p align="center"><kbd><img src="assets/fit9yyiv9hd.png" width="80%"></kbd></p>

<br>

<a id="node-q4jrt2z"></a>

### Matrix spaces — definition: matrices as elements of a vector space
<sub>Không gian ma trận — định nghĩa: ma trận là phần tử của không gian vector</sub>

<p align="center"><kbd><img src="assets/ubl7plwsm98.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, cuối bài trước gs đã đề nghị ta **xét đến một loại vector
> space mới**, mà trong đó thứ mà ta làm việc với thật ra
> **không phải vector**, **mà là matrix**.
>
>
>
> Nhưng mình vẫn có thể **add** chúng, **scale** chúng. Có
> thể gọi nó là **matrix space** cũng được. Và gs cho rằng
> khi nào mà ta **vẫn đảm bảo hai khả năng add và scale
> này** (again, tạm bỏ qua việc ta có thể nhân hai matrix) thì
> **ta sẽ thấy các tính chất mà mình đã làm bữa giờ với
> normal vector space vẫn đúng**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn ý tưởng cốt lõi của giáo sư Strang khi mở rộng khái niệm không gian vector sang không gian ma trận thông qua hai phép toán cộng và nhân vô hướng.
>
> **🟡 Minor issues**
>
> **1.** *"thứ mà ta làm việc với thật ra không phải vector, mà là matrix"*
>
> Về mặt thuật ngữ đại số trừu tượng, bất kỳ phần tử nào thuộc một không gian vector (vector space) đều được gọi là 'vector' theo định nghĩa, do đó các ma trận trong không gian này chính là các vector (chỉ là không phải vector dạng cột thông thường trong R^n).
>
>
> **✓ Strengths**
> - Hiểu chính xác điều kiện tiên quyết để một tập hợp tạo thành không gian vector là tính đóng dưới phép cộng và phép nhân vô hướng (linear combinations).
> - Nhận thức đúng việc tạm gác phép nhân hai ma trận sang một bên vì phép toán này không phải là điều kiện cấu thành không gian vector cơ bản.
>
> **💡 Deeper notes**
> - Để thỏa mãn đầy đủ định nghĩa tiên đề của không gian vector, hai phép toán cộng và nhân vô hướng còn cần thỏa mãn 8 tiên đề (như tính kết hợp, giao hoán, phần tử không, phần tử đối, v.v.), vốn dĩ ma trận thông thường đều thỏa mãn trọn vẹn.

<br>

<a id="node-rscfhbb"></a>

#### Matrix spaces — example: symmetric and upper triangular subspaces
<sub>Không gian ma trận — ví dụ: không gian con ma trận đối xứng và tam giác trên</sub>

<p align="center"><kbd><img src="assets/zgk5hd3um6q.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta sẽ xét M là **mọi (linear combination) của các 3x3
> matrix**. Với hai subspace là các **symmetric matrix** và **upper
> triangular matrix**
>
>
>
> Tại sao chúng là subspace? vì chúng vẫn thỏa add và
> scale rule:
>
>
>
> **Cộng** **hai matrix đối xứng** hay **nhân nó với một scalar** thì
> vẫn được **một matrix đối xứng**
>
>
>
> tương tự, **cộng** hai matrix U hay **scale** nó bởi scalar thì **vẫn
> được một upper triangular matrix**

<br>

<a id="node-9ako3jo"></a>

##### Matrix spaces — standard basis and dimension of R^(3x3)
<sub>Không gian ma trận — cơ sở chuẩn và số chiều của R^(3x3)</sub>

<p align="center"><kbd><img src="assets/stsrtar8nn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ **đi tìm basis** cũng như từ đó biết được dimension của M
>
>
>
> Thế thì cũng như không gian R³ sẽ dễ thấy có một basis cơ bản là (1 0 0), (0 1 0), (0 0 1) (chính là standard basis)
>
>
>
> Thì với **R^3x3** ta cũng có một bộ basis gồm **9** matrix như này

<br>

<a id="node-8gda1z6"></a>

###### Matrix spaces — dimensions of symmetric and upper triangular subspaces
<sub>Không gian ma trận — số chiều của không gian con đối xứng và tam giác trên</sub>

<p align="center"><kbd><img src="assets/ebr21r10wh8.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy **dimension của M là 9**, còn S (các symmetric 3x3
> matrix) sẽ có dim là 6, vì cần 6 con số để định nghĩa ra một
> symmetric matrix: 3 trên đường chéo, 3 ở trên đường chéo
> (đồng thời là ở dưới vì đối xứng) nên basis của S sẽ có 6
> matrix
>
>
>
> tương tự, **dimension của U là 6.**
>
>
>
> Thế thì gs nói rằng với U thì ta bỗng nhiên thấy rằng trong
> 9 matrix basis của M cũng chứa 6 matrix basis của U,
> nhưng với S thì không được vậy,

<br>

<a id="node-dtpyrq9"></a>

###### Matrix spaces — intersection of S and U as diagonal matrices
<sub>Không gian ma trận — giao của S và U là các ma trận chéo</sub>

<p align="center"><kbd><img src="assets/tvbmm2idhh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế **S intersect U, sẽ là space các diagonal matrix D.**
> (Matrix vừa **đối xứng** mà còn có **nửa dưới đường chéo
> bằng 0** thì chỉ có thể là matrix **chéo** - cả trên cả dưới 
> đường chéo đều bằng 0)
>
>
>
> Và D có dimension = 3 (vì chỉ cần 3 số để define một diagonal
> matrix 3x3, nên standard basis của nó sẽ có 3 matrix)
>
>
>
> Chỗ này có lẽ tự nhủ mình đừng bối rối khi ta xác định
> dimension dễ dàng như vậy, trong khi mấy bữa trước để
> xác định dimension của vector space, ta phải nào là xác
> định basis của nó, và đếm số vector trong basis thì mới
> có dimension. Lí do là vì cái này ta đang xét các space
> rất chung.
>
>
>
> Cũng như nếu hỏi dimension của R³ thì đương nhiên là
> 3, vì cần 3 con số (tọa độ) mới định nghĩa ra một vector
> trong R³ nên standard basis sẽ có 3 vector [1 0 0], [0 1 0], 
> [0 0 1]. Thì ở đây cũng tương tự vậy.

<br>

<a id="node-20agvz8"></a>

###### Subspace dimensions — why union of subspaces is not a subspace
<sub>Số chiều không gian con — tại sao hợp hai không gian con không là không gian con</sub>

<p align="center"><kbd><img src="assets/ewqlcavv94f.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì chuyển qua **S union U**, gs hỏi **tại sao nó không phải
> là một subspace?**
>
>
>
> Thử trả lời: Rất đơn giản, là vì theo định nghĩa vector space phải
> thỏa mãn hai tính chất: cộng hai vector hay scale vector với
> một số thực thì vẫn được vector mới nằm trong space.
>
>
>
> Vậy mà với S u U - **tập hợp các matrix Symmetric HOẶC
> Upper Triangular**, giả sử ta lấy một S matrix cộng với một U
> matrix, ta sẽ ra một matrix không còn symmetric cũng
> không còn upper triangular, nó đã nằm ngoài S u U.
>
>
>
> Do đó, S u U ko phải là vector space
>
>
>
> ====
>
>
>
> GS: đúng vậy, nó giống như ta có hai plane nhưng khác
> hướng nhau (S, và U đều có dimension là 6) nhưng chỉ lấy
> hai plane đó không đủ để có / lấp đầy một space

<br>

<a id="node-ghiktqb"></a>

###### Subspace dimensions — sum of subspaces S + U equals M
<sub>Số chiều không gian con — tổng không gian con S + U bằng M</sub>

<p align="center"><kbd><img src="assets/a5kfpw8r29a.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng thay vào đó, **ta sẽ quan tâm đến S +
> U**: với định nghĩa là tập hợp **mọi matrix đối xứng cùng với
> mọi matrix upper triangular**
>
>
>
> Thì S + U như trên sẽ cho ra cái gì?
>
>
>
> tập hợp mọi ma trận đối xứng, cùng với mọi matrix upper
> triangular sẽ làm thành **mọi matrix.** Có thể hiểu là bởi bất
> kì matrix 3x3 nào cũng có thể biểu diễn bởi một matrix đối
> xứng S + một matrix U. (Ngẫm một chút sẽ thấy đúng)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất tốt ý nghĩa cốt lõi của không gian tổng S + U và việc mọi ma trận 3x3 đều phân tích được thành tổng của một ma trận đối xứng và một ma trận tam giác trên. Cần chú ý cách diễn đạt định nghĩa ban đầu để tránh gây hiểu nhầm sang phép hợp tập hợp.
>
> **🟡 Minor issues**
>
> **1.** *"với định nghĩa là tập hợp **mọi matrix đối xứng cùng với mọi matrix upper triangular**"*
>
> Cách diễn đạt 'cùng với' dễ gây nhầm lẫn không gian tổng (sum of subspaces, S + U) với phép hợp tập hợp (union, S ∪ U). Định nghĩa chính xác của S + U là tập hợp tất cả các tổng s + u, trong đó s thuộc S và u thuộc U (như bảng ghi: 'any element of S + any element of U').
>
>
> **✓ Strengths**
> - Hiểu đúng bản chất kết quả: S + U bao phủ toàn bộ không gian các ma trận 3x3.
> - Giải thích trực quan chính xác ý nghĩa đại số: mọi ma trận 3x3 đều biểu diễn được dưới dạng tổng s + u.
>
> **💡 Deeper notes**
> - Có thể củng cố bằng công thức số chiều không gian con: dim(S + U) = dim(S) + dim(U) - dim(S ∩ U) = 6 + 6 - 3 = 9, đúng bằng số chiều của không gian ma trận 3x3.

<br>

<a id="node-sxwwix6"></a>

###### Subspace dimensions — comparing dimensions of intersection and sum
<sub>Số chiều không gian con — so sánh số chiều của giao và tổng</sub>

<p align="center"><kbd><img src="assets/qfswe8ooss.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó ta thấy **dimension của của S intersect U là 3**,
> **dimension của S + U là 9** (vì S + U là tạo thành mọi
> matrix 3x3)
>
>
>
> Trong khi đó **dim S** và **dim U = 6**.
>
>
>
> gs cho rằng ta **đã thấy một công thức xuất hiện**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú hoàn toàn chính xác và tóm tắt đúng nội dung trên bảng cùng ý đồ của bài giảng.
>
> **✓ Strengths**
> - Xác định chính xác các giá trị số chiều của S, U, S ∩ U và S + U dựa trên ví dụ ma trận 3x3.
> - Nắm bắt được trực giác bài giảng hướng tới công thức liên hệ giữa số chiều của tổng và giao hai không gian con.
>
> **💡 Deeper notes**
> - Công thức tổng quát được giáo sư nhắc tới là: dim(S + U) = dim(S) + dim(U) - dim(S ∩ U) (tương đương với 9 = 6 + 6 - 3).
> - Trong ví dụ này, S là không gian ma trận đối xứng 3x3, U là ma trận tam giác trên 3x3, và giao S ∩ U chính là không gian các ma trận đường chéo 3x3 có số chiều bằng 3.

<br>

<a id="node-ri2ahk4"></a>

###### Subspace dimensions — grassmann dimension formula for subspaces
<sub>Số chiều không gian con — công thức số chiều Grassmann cho không gian con</sub>

<p align="center"><kbd><img src="assets/k5xljn2v8v.png" width="80%"></kbd></p>

> [!NOTE]
> đó là **dim S + dim U = dim (S intersect U) + dim (S + U)**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú hoàn toàn chính xác, nhận diện đúng công thức Grassmann về số chiều của tổng và giao hai không gian con mà giáo sư đang minh họa trên bảng.
>
> **✓ Strengths**
> - Nhận diện và viết chính xác định lý số chiều: dim S + dim U = dim(S ∩ U) + dim(S + U).
>
> **💡 Deeper notes**
> - Công thức này áp dụng cho các không gian con hữu hạn chiều của cùng một không gian vector và thường được phát biểu dưới dạng dim(S + U) = dim S + dim U - dim(S ∩ U), tương tự nguyên lý bao hàm - loại trừ.

<br>

<a id="node-3yvsiaj"></a>

###### Function spaces — solution space of a linear differential equation
<sub>Không gian hàm — không gian nghiệm của phương trình vi phân tuyến tính</sub>

<p align="center"><kbd><img src="assets/hfg5y2tv2av.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs xét **differential equation** (phương trình vi
> phân) này.
>
>
>
> Các y thỏa (tức là solution) phương tình này gồm có 
> y = cos(x), sin(x), e^ix

<br>

<a id="node-08x65pz"></a>

###### Function spaces — functions satisfying vector space axioms
<sub>Không gian hàm — hàm số thỏa mãn các tiên đề không gian vector</sub>

<p align="center"><kbd><img src="assets/ionnpfg69v.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là ta **có thể hiểu khái niệm vector space rộng
> hơn**
>
>
>
> Như cosx, sinx dù là function nhưng nó **vẫn thỏa các tính
> chất của vector space** như **cộng** nó và scale nó **vẫn
> tạo ra cái khác cũng là solution** - **cũng thuộc solution
> space** của equation này.

<br>

<a id="node-dsgo74o"></a>

###### Rank-1 matrices — condition for a 2x3 matrix to have rank 1
<sub>Ma trận hạng 1 — điều kiện để ma trận 2x3 có hạng bằng 1</sub>

<p align="center"><kbd><img src="assets/0ne51xfb6ful.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, gs muốn **bàn sâu hơn về rank**, cho **matrix A (2x3)**,
> câu hỏi là, hàng 2 có thể như thế nào **để rank A = 1**.
>
>
>
> Thử trả lời: hàng 2 **chỉ việc là linear combination của hàng 1** để A
> **chỉ có 1 independence row** là được

<br>

<a id="node-u7u0fel"></a>

###### Rank-1 matrices — row space and column space of rank-1 matrix
<sub>Ma trận hạng 1 — không gian dòng và cột của ma trận hạng 1</sub>

<p align="center"><kbd><img src="assets/6gvrnq39zc3.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Đúng, vậy basis của row space là?
>
>
>
> Thử trả lời: 1st row
>
>
>
> Gs: correct, vậy còn cols space? Đầu tiên là cols space
> có dimension bao nhiêu?
>
>
>
> Thử trả lời: 1 luôn, vì đã nói rank A = 1, mà như bài trước đã
> biết cols space và row space của A đều có cùng dimension.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú trả lời chính xác câu hỏi trong bài giảng; bạn đã nắm vững định lý cốt lõi rằng số chiều của không gian hàng và không gian cột đều bằng hạng của ma trận (rank = 1).
>
> **✓ Strengths**
> - Xác định đúng số chiều của không gian cột là 1 dựa trên việc hạng của ma trận bằng 1.
> - Nắm vững mối liên hệ cơ bản trong đại số tuyến tính: dim(C(A)) = dim(C(A^T)) = rank(A).
>
> **💡 Deeper notes**
> - Về mặt ký hiệu toán học chặt chẽ, cơ sở (basis) là một tập hợp các véc-tơ độc lập tuyến tính sinh ra không gian, ví dụ {[1, 4, 5]}, thay vì chỉ gọi ngắn gọn là '1st row'.

<br>

<a id="node-tr5j7kf"></a>

###### Rank-1 matrices — outer product representation A = u vᵀ
<sub>Ma trận hạng 1 — biểu diễn tích ngoài A = u vᵀ</sub>

<p align="center"><kbd><img src="assets/e0ealn577rt.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct
>
>
>
> Gs: Thế thì tôi có thể viết nó thành dạng hai matrix này nhân
> nhau - matrix bởi 1 cols và matrix bởi 1 row

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú đã nắm đúng bản chất của ma trận hạng 1 là tích của một ma trận cột (vector cột) và một ma trận hàng (vector hàng) như bài giảng thể hiện.
>
> **🟡 Minor issues**
>
> **1.** *"matrix bởi 1 cols và matrix bởi 1 row"*
>
> Cách dùng từ mang tính khẩu ngữ và chưa chuẩn thuật ngữ; chính xác hơn nên gọi là tích giữa ma trận cột (vector cột kích thước m x 1) và ma trận hàng (vector hàng kích thước 1 x n), hay còn gọi là tích ngoài (outer product).
>
>
> **✓ Strengths**
> - Nhận diện chính xác phép phân tích ma trận hạng 1 thành tích của một cột và một hàng theo bài giảng của Giáo sư Gilbert Strang.
>
> **💡 Deeper notes**
> - Mọi ma trận có hạng r = 1 đều có thể viết dưới dạng tích uv^T (với u là vector cột và v^T là vector hàng). Không gian cột C(A) khi đó là đường thẳng sinh bởi cột u, và không gian hàng sinh bởi hàng v^T.

<br>

<a id="node-7gk57e5"></a>

###### Rank-1 matrices — application to low-rank matrices and LoRA
<sub>Ma trận hạng 1 — ứng dụng vào ma trận hạng thấp và LoRA</sub>

<p align="center"><kbd><img src="assets/gcaeqpxpuqt.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó **cho ta một kiến thức** là: **matrix có rank 1** sẽ **có
> thể biểu diễn dưới dạng một phép nhân bởi 1 vector cột
> nào đó của nó u và một vector hàng nào đó của nó (v)**:
>
>
>
> **A = u(vᵀ)**
>
>
>
> Từ đây mình liên hệ cái vụ PEFT = Parameter Efficient
> Finetuning của LLM có nhắc đến các low-rank matrix
> (phương pháp LoRA), thì bây giờ mình đã có thể hiểu tại
> sao nó được gọi là **low-rank matrix**, à bởi vì nó là matrix
> kết quả của việc **nhân một vector cột với một vector hàng**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Bạn đã nắm rất tốt cốt lõi của ma trận rank 1 là tích của vector cột và vector hàng, đồng thời có liên hệ trực quan xuất sắc với LoRA. Cần lưu ý thêm là ma trận low-rank tổng quát có thể có rank r > 1 (tích của ma trận hẹp thay vì chỉ 1 vector), và u, v cần tỉ lệ phù hợp chứ không hẳn là lấy nguyên xi một hàng và một cột của A.
>
> **🟡 Minor issues**
>
> **1.** *"một vector cột nào đó của nó u và một vector hàng nào đó của nó (v)"*
>
> u và v^T không nhất thiết đồng thời là cột và hàng nguyên bản lấy trực tiếp từ A. Nếu u là một cột của A, thì v^T chứa các hệ số tỉ lệ của các cột còn lại so với u (v^T cùng phương với hàng của A nhưng thường cần chuẩn hoá hoặc chia cho hệ số pivot).
>
> **2.** *"bởi vì nó là matrix kết quả của việc nhân một vector cột với một vector hàng"*
>
> Phép nhân 1 vector cột với 1 vector hàng chỉ cho ra ma trận rank 1 (trường hợp r = 1 trong LoRA). Trong thực tế, low-rank matrix có thể có hạng r > 1 (ví dụ r = 4, 8, 16), được tạo từ tích của ma trận d x r với r x k, tương đương tổng của r ma trận rank 1.
>
>
> **✓ Strengths**
> - Hiểu chính xác công thức cốt lõi A = u v^T cho ma trận rank 1 từ bài giảng của GS. Gilbert Strang.
> - Có liên hệ thực tiễn và trực giác rất tốt với kỹ thuật PEFT/LoRA trong Deep Learning.
>
> **💡 Deeper notes**
> - Trong LoRA với rank r bất kỳ, ma trận cập nhật Delta W được biểu diễn dưới dạng tích B * A (với B kích thước d x r và A kích thước r x k), bản chất là tổng của r ma trận rank 1 dạng u_i * v_i^T.
> - Mọi ma trận rank 1 đều có không gian cột (Column Space) và không gian hàng (Row Space) là đường thẳng 1 chiều, do đó mọi cột đều là bội số của u và mọi hàng đều là bội số của v^T.

<br>

<a id="node-2dlvaq2"></a>

###### Rank-1 matrices — building blocks of arbitrary rank-k matrices
<sub>Ma trận hạng 1 — khối xây dựng của ma trận hạng k bất kỳ</sub>

<p align="center"><kbd><img src="assets/lb1ntrgcdz.png" width="80%"></kbd></p>

> [!NOTE]
> và gs cho ta biết rằng **rank 1 matrix là building block của
> mọi matrix rank cao hơn**. Và việc tính determinant,
> eigenvector của rank 1 matrix đều dễ, sau này sẽ thấy.
>
>
>
> Và giả sử mình có một **matrix 5x17 có RANK 4**, thì ta
> **LUÔN CÓ THỂ BREAK NÓ THÀNH COMBINATION CỦA
> 4 CÁI RANK 1 MATRIX
>
>
>
> Và 4 CÁI RANK 1 MATRIX ĐÓ SẼ LÀ BASIS CỦA MỌI
> RANK 4 MATRIX** - 4 cái rank 1 matrix đó sẽ có thể tạo
> nên mọi rank 4 matrix

<br>

<a id="node-c01gf4n"></a>

###### Rank subsets — question: do rank-4 matrices form a subspace?
<sub>Tập ma trận theo hạng — câu hỏi: ma trận hạng 4 có tạo thành không gian con?</sub>

<p align="center"><kbd><img src="assets/c4ewml14m25.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó dẫn đến một câu hỏi đó là, vậy **tập hợp các rank 4
> matrix 5x17 đó có là một subspace không?**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú đã nắm bắt chính xác câu hỏi gợi mở quan trọng được đặt ra trong bài giảng về không gian con ma trận.
>
> **✓ Strengths**
> - Ghi chép chính xác câu hỏi bản lề của giáo sư khi mở rộng khái niệm không gian con sang không gian ma trận.
>
> **💡 Deeper notes**
> - Câu trả lời cho câu hỏi này là 'Không': tập hợp các ma trận có rank cố định (ví dụ rank 4) không tạo thành không gian con vì không chứa ma trận không (ma trận không có rank 0) và không đóng kín dưới phép cộng (tổng của hai ma trận rank 4 có thể có rank khác 4, chẳng hạn triệt tiêu nhau về rank 0 hoặc thành rank khác).

<br>

<a id="node-7kwg37n"></a>

###### Rank subsets — testing rank of the sum of two rank-4 matrices
<sub>Tập ma trận theo hạng — kiểm tra hạng của tổng hai ma trận hạng 4</sub>

<p align="center"><kbd><img src="assets/u47ae0jprhm.png" width="80%"></kbd></p>

> [!NOTE]
> Hỏi lại, cho **M là mọi 5x17 matrices** là một vector space (vì
> cộng hai matrix hay nhân matrix với một số đều tạo một 5x17
> matrix mới = nằm trong space, nên M là vector space) thì
> **subset mọi rank 4 [5x17] matrices có phải là vector space
> không?**
>
>
>
> Vậy đầu tiên xem **thử cộng hai rank 4 matrix 5x17** **có cho
> ra một rank 4 matrix 5x17 không?**
>
>
>
> Thử trả lời: Thử lập luận vầy, như gs vừa nói, cho hai rank 4
> matric  5x17. Có nghĩa là chúng đều có 4 independent
> cols. Cho rằng với V là v1,v2,v3,v4 và với U là u1,u2,u3,
> u5. và matrix U+V sẽ có các cols là v1+u1, v2+u2, v3+u3,
> v4+u4, v5+u5.
>
>
>
> Thì có vẻ như là, có thể đoán là có thể ta sẽ 5 cols của U+V
> là independence → U+V có rank = 5

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **75/100** · ✓ Move on
>
> Ghi chú có trực giác phản chứng rất tốt khi nhận ra tổng của hai ma trận rank 4 có thể đạt rank 5, nhưng chưa chốt kết luận cuối cùng và cách biểu diễn các cột còn nhầm lẫn giữa số cột (17) với số chiều không gian cột.
>
> **🟡 Minor issues**
>
> **1.** *"Thì có vẻ như là, có thể đoán là có thể ta sẽ 5 cols của U+V là independence → U+V có rank = 5"*
>
> Chưa đưa ra kết luận logic cuối cùng: vì U + V có thể có rank = 5 (khác 4), tập này không đóng kín dưới phép cộng, do đó subset này KHÔNG phải là vector space.
>
> **2.** *"Cho rằng với V là v1,v2,v3,v4 và với U là u1,u2,u3, u5. và matrix U+V sẽ có các cols là v1+u1, v2+u2, v3+u3, v4+u4, v5+u5."*
>
> Ma trận kích thước 5x17 có 17 cột (mỗi cột là vector trong R^5). Việc liệt kê chỉ 4 hoặc 5 cột thể hiện sự nhầm lẫn giữa số lượng cột thực tế (17 cột) và số cột độc lập tuyến tính (tối đa 5).
>
>
> **✓ Strengths**
> - Có trực giác đúng đắn khi nhận diện được tổng của hai ma trận rank 4 có thể cho ra ma trận rank 5 để phá vỡ tính đóng kín của phép cộng.
> - Chủ động tự đặt câu hỏi và xây dựng lập luận cá nhân thay vì chỉ chép lại bài giảng.
>
> **💡 Deeper notes**
> - Cách nhanh nhất để kiểm tra: Ma trận không (zero matrix) có rank bằng 0, không thuộc tập hợp các ma trận rank 4, nên tập hợp này lập tức không thể là một vector space.
> - Xét phép nhân vô hướng: nếu lấy 0 nhân với một ma trận rank 4 ta được ma trận 0 (rank 0 != 4), vi phạm tính đóng đối với phép nhân vô hướng.
> - Xét phép cộng: một phản ví dụ hiển nhiên khác là A + (-A) = 0 (rank 0 != 4), chứng minh phép cộng hai ma trận rank 4 không nhất thiết ra ma trận rank 4.

<br>

<a id="node-pxve33a"></a>

###### Rank subsets — conclusion: fixed-rank matrices are not a subspace
<sub>Tập ma trận theo hạng — kết luận: ma trận hạng cố định không là không gian con</sub>

<p align="center"><kbd><img src="assets/gipwl29zj8.png" width="80%"></kbd></p>

> [!NOTE]
> gs: đúng vậy, **không phải là subspace**. Ví dụ như **cộng hai
> matrix rank 1 cũng chưa chắc ra matrix rank 1**, mà khả
> năng cao ta sẽ ra matrix rank 2

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú hoàn toàn chính xác và nắm đúng bản chất vì sao tập các ma trận rank 1 không phải là không gian con thông qua tính không đóng kín dưới phép cộng.
>
> **✓ Strengths**
> - Hiểu đúng kết luận trên bảng rằng tập các ma trận có rank bằng 1 không tạo thành một không gian con (subspace).
> - Đưa ra giải thích trực quan và chính xác: tổng của hai ma trận rank 1 không nhất thiết có rank 1 (thường có rank bằng 2), vi phạm tính đóng dưới phép cộng.
>
> **💡 Deeper notes**
> - Một lý do trực tiếp khác khiến tập này không phải là không gian con: ma trận không (zero matrix) có rank bằng 0 chứ không phải rank 1, do đó tập này không chứa phần tử không.
> - Tổng của hai ma trận rank 1 cũng có thể cho ra ma trận rank 0 (ví dụ A + (-A) = 0), điều này cũng vi phạm tính đóng kín.

<br>

<a id="node-r8bu0wl"></a>

###### Four subspaces — verifying vectors with zero sum form a subspace
<sub>Bốn không gian con — chứng minh vector có tổng bằng 0 tạo thành không gian con</sub>

<p align="center"><kbd><img src="assets/zco4u7oxltg.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta xét thử set chứa **mọi R4 vector mà tổng
> component của nó là 0**. Gs: Tại sao nó là subspace?
>
>
>
> Thử trả lời: Vì giả sử **xét u, v thuộc S**, thì **xét m = c1 × u+c2 × v.** Ta sẽ
> có tổng các component của m:
>
>
>
> c1 × u1 + c1 × u2 + c1 × u3 + c1 × u4 + c2 × v1 + c2 × v2 + v2 × v3 +
> v2 × v4
>
>
>
> = **dễ thấy cũng sẽ = 0** ⇒ m **cũng sẽ thuộc S**, nên thỏa hai
> tính chất của vector space: Cộng hai vector và scale vector
> thuộc S đều cho ra thêm một vector thuộc S

<br>

<a id="node-99doyu3"></a>

###### Four subspaces — question: finding basis and dimension of S
<sub>Bốn không gian con — câu hỏi: tìm cơ sở và số chiều của S</sub>

<p align="center"><kbd><img src="assets/k0i4yvvbpfj.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Ok, vậy **dimension bao nhiêu? và basis của S?**

<br>

<a id="node-k0vo80d"></a>

###### Four subspaces — framing S as the nullspace of matrix [1 1 1 1]
<sub>Bốn không gian con — mô tả S là nullspace của ma trận [1 1 1 1]</sub>

<p align="center"><kbd><img src="assets/9qkb9nsvhl5.png" width="80%"></kbd></p>

> [!NOTE]
> Gs **gợi ý** là thử nghĩ xem S (tập hợp mọi vector v sao cho
> v1 +v2 + v3 + v4 = 0) **có phải là nullspace của matrix nào
> không**. Nếu xác định được, ta sẽ phân tích matrix đó và trả
> lời được basis cũng như dimension của nullspace đó và
> cũng là của S
>
>
>
> Thử trả lời: là **nullspace của (1x4) matrix A = [1, 1, 1, 1]**, vì theo
> định nghĩa nullspace của nó sẽ là mọi vector x sao cho Ax =
> 0, và như vậy với x là <x1, x2, x3, x4> thì ta sẽ có nullspace
> của A là mọi vector x sao cho x1 × 1 + x2 × 1 + x3 × 1 + x4 × 1 = 0

<br>

<a id="node-amu0lle"></a>

###### Four subspaces — computing dimension of nullspace via n - r
<sub>Bốn không gian con — tính số chiều nullspace qua công thức n - r</sub>

<p align="center"><kbd><img src="assets/siq42li8pcm.png" width="80%"></kbd></p>

> [!NOTE]
> GS: Correct. Và từ đó chỉ cần phân tích A. **Rank của A là 1**
> (dễ thấy, v**ì nó chỉ có 1 row**, nên c**hắc chắn row đó độc
> lập**)
>
>
>
> Và theo công thức bài trước đã biết nullspace của A (m,n) sẽ
> có dimension = **n - r = 4 - 1 = 3**. Vậy **dimension của S là 3**
>
>
>
> (hoặc không cần nhớ công thức n - r làm gì, vì chỉ cần thấy
> vì rank = 1 nên **trong 4 column chỉ có 1 pivot column**, và
> như vậy có **3 free columns** ⇒ số **special solution** của
> Ax=0 = **số vector trong basis** của nullspace = **dimension
> của nullspace**  = 3.
>
>
>
> Còn giải thích theo n - r thì nên hiểu một cách bản chất hơn
> đó là ta có **rowspace** và **nullspace** **đều là subspace
> của R4** vì row vector có 4 phần tử, cũng như vì có 4 cột nên
> cần 4 component để combine các cột để thành 0. Vậy nên
> theo một định lý mà ta đã học đó là **tổng dimension của
> rowspace và nullspace sẽ bằng 4** với ý nghĩa là **rowspace
> và nullspace sẽ cover toàn bộ không gian R4**, và **chúng
> vuông góc nhau**. Vì vậy với việc ta có dimension của
> rowspace là 1 thì suy ra dimension của nullspace là 4 - 1 = 3.

<br>

<a id="node-30d7nqe"></a>

###### Four subspaces — determining basis of N(A) using special solutions
<sub>Bốn không gian con — xác định cơ sở N(A) bằng nghiệm đặc biệt</sub>

<p align="center"><kbd><img src="assets/935q8h8ob7n.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, **basis của nullspace N(A) cũng là S là gì?**, thì ta biết
> để tìm basis của nullspace of A, ta sẽ tìm các **free** variable,
> thế thì dễ thấy cái pivol columns là cols đầu tiên, nên 3 cols
> tiếp theo là free cols, cũng suy ra các variable tương ứng - 
> v2,v3,v4 sẽ là free variable.
>
>
>
> Vậy ta sẽ **cho mỗi free variable lần lượt = 1**, **các free variable
> còn lại bằng 0** để **thế vào tìm pivot** var, là có được 3 special
> solution. Và đó chính là **3 basis của nullspace of A**

<br>

<a id="node-35iizs0"></a>

###### Four subspaces — concluding the basis of subspace S
<sub>Bốn không gian con — kết luận cơ sở của không gian con S</sub>

<p align="center"><kbd><img src="assets/azumikehpvm.png" width="80%"></kbd></p>

> [!NOTE]
> Và đó cũng là basis của S

<br>

<a id="node-heyh5a8"></a>

###### Four subspaces — column space C(A) as a subspace of R¹
<sub>Bốn không gian con — không gian cột C(A) là không gian con của R¹</sub>

<p align="center"><kbd><img src="assets/kolboncoji.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Columns space của A C(A) thì sao? (Gs đang xét **4
> fundamental subspace**)
>
>
>
> Thử trả lời: Như bài trước đã biết **cols space và row space đều có
> cùng dimension = rank**, nên cols space có dimension = 1.
>
>
>
> Basis của nó sẽ là pivot cols như đã biết, và đương nhiên
> nó sẽ là cột đầu tiên.
>
>
>
> Phải nói thêm cols là subspace của R1 (vì chỉ có 1
> component)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chính xác, hiểu đúng bản chất về không gian cột (Column Space), số chiều và cơ sở của ma trận 1x4.
>
> **✓ Strengths**
> - Áp dụng chính xác định lý số chiều của không gian cột bằng số chiều của không gian hàng và bằng rank (r = 1).
> - Xác định đúng cột pivot (cột đầu tiên [1]) làm cơ sở cho C(A).
> - Nhận diện đúng C(A) là không gian con thuộc R^1 (do số hàng m = 1).
>
> **💡 Deeper notes**
> - Vì C(A) là một không gian con 1 chiều nằm trong R^1, nên thực chất C(A) chính là toàn bộ R^1.

<br>

<a id="node-lq805ld"></a>

###### Four subspaces — column space C(A) spans entire R¹
<sub>Bốn không gian con — không gian cột C(A) bao phủ toàn bộ R¹</sub>

<p align="center"><kbd><img src="assets/4v8kb2q7xa5.png" width="80%"></kbd></p>

> [!NOTE]
> và **[1] cũng chính là basis của R1**
> nên **cols space của A chính là R1**

<br>

<a id="node-jy31k1q"></a>

###### Four subspaces — left nullspace N(Aᵀ) definition and dimension
<sub>Bốn không gian con — định nghĩa và số chiều của left nullspace N(Aᵀ)</sub>

<p align="center"><kbd><img src="assets/qvho81949m8.png" width="80%"></kbd></p>

> [!NOTE]
> và fundamental subspace cuối cùng: left nullspace /
> nullspace of Aᵀ:
>
>
>
> Như đã biết nó là tập hợp solution của (Aᵀ)y = 0. Mà Aᵀ chỉ
> có 1 cols, nên y sẽ chỉ có 1 component, suy ra nullspace of
> Aᵀ cũng là subspace của R1.
>
>
>
> Thế thì dễ thấy **chỉ có thể y = 0 thì mới khiến (Aᵀ)y = 0**
> nên nullspace của Aᵀ **chỉ chứa zero vector**.
>
>
>
> Đối chiếu với bài trước, ta có **dimension của N(Aᵀ) là m - r
> = 1 - 1 = 0** là **cũng có thể suy ra nullspace của Aᵀ chỉ chứa
> zero.**

<br>

<a id="node-abdcf7y"></a>

###### Four subspaces — confirming N(Aᵀ) contains only zero vector
<sub>Bốn không gian con — xác nhận N(Aᵀ) chỉ chứa vector không</sub>

<p align="center"><kbd><img src="assets/wh4u2axc2bi.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng vậy, nullspace của
> Aᵀ chỉ chứa zero và có dim = 0

<br>

<a id="node-i918k6o"></a>

###### Four subspaces — dimension check across all four fundamental subspaces
<sub>Bốn không gian con — kiểm tra số chiều của cả bốn không gian con</sub>

<p align="center"><kbd><img src="assets/x5kcqe484q.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cũng cho biết các **vector space mà chỉ chứa 1
> điểm zero đó có dimension = 0, và basis cũng rỗng.** 
>
>
>
> Để rồi mọi thứ đều thỏa với công thức bữa trước:
>
>
>
> C(A) và N(Aᵀ) đều là subspace của R1:
>
>
>
> dim C(A) + dim N(Aᵀ)  = 1 + 0 = r + m - r = m = 1
>
>
>
> Và 
>
>
>
> C(Aᵀ) và N(A)  đều là subspace của R4
>
>
>
> dim C(Aᵀ) + dim N(A) = 1 + 3 = r + n - r = n = 4

<br>

<a id="node-ddsi7qo"></a>

###### Graphs — definition: nodes, edges, and incidence matrices
<sub>Đồ thị — định nghĩa: nút, cạnh và ma trận liên kết</sub>

<p align="center"><kbd><img src="assets/66xwdhr8yvx.png" width="80%"></kbd></p>

> [!NOTE]
> những phút cuối gs nói qua Graph, nó là một set các
> **nodes** và **edges**. Và ta sẽ thấy một matrix nào đó sẽ
> đứng sau cái graph này

<br>

<a id="node-kttqhwf"></a>

###### Graphs — example: social networks and degrees of separation
<sub>Đồ thị — ví dụ: mạng xã hội và các bậc liên kết</sub>

<p align="center"><kbd><img src="assets/xa6w4qsur6n.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì lấy ví dụ một **lớp học**, mỗi **student là một node**, và
> mỗi khi **hai đứa là bạn thì ta có một edge**, thì ta sẽ có
> một **graph**.
>
>
>
> Hay rộng hơn, một graph như vậy ở phạm vi toàn  nước
> mỹ, chẳng hạn. thì câu hỏi là: how far giữa hai node.
>
>
>
> gs lấy ví dụ, giữa ông và Clinton là 2, vì ông quen với
> ông bạn làm Senator, mà ông đó quen ông Clinton.

<br>

<a id="node-ivf8ywo"></a>

###### Graphs — preview of path distances in small world graphs
<sub>Đồ thị — dự báo khoảng cách đường đi trong đồ thị thế giới nhỏ</sub>

<p align="center"><kbd><img src="assets/b8ibtt1tofv.png" width="80%"></kbd></p>

> [!NOTE]
> bài sau ta sẽ tìm hiểu **để thấy về mặt toán học**, **số bước để
> đi từ một người tới một người khác trong cái graph đó có
> thể giảm xuống nhanh đến mức nào**, ví dụ như gs nói vui
> rằng bằng cách học lớp 1806 này mà khoảng cách từ các
> bạn tới Clinton drop xuống chỉ còn 3 rất nhanh chóng (vì
> quen giáo sư - người có distant tới Clinton là 2

<br>

