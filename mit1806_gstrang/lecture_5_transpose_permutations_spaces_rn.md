# Lecture 5: Transpose, Permutations, Spaces R^n

📊 **Progress:** `23` Notes | `24` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**22 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Phân rã ma trận PA=LU](#node-s6u6z7z) |
| 2 | [Ma trận hoán vị](#node-dtt4xxe) |
| 3 | [Ma trận hoán vị](#node-0ttzo0r) |
| 4 | [Phép chuyển vị ma trận](#node-60oozvz) |
| 5 | [Ma trận đối xứng](#node-2zajozy) |
| 6 | [Tích ma trận đối xứng](#node-bmtnqkp) |
| 7 | [Chứng minh tính đối xứng](#node-mp0yar1) |
| 8 | [Proving Rᵀ R is Symmetric](#node-ql1u0gu) |
| 9 | [Khái niệm không gian vector](#node-ii0pkkm) |
| 10 | [Vai trò của vector không](#node-w1e9hss) |
| 11 | [Không gian vector Rⁿ](#node-bqfp74j) |
| 12 | [Tập vectơ không âm](#node-sgvnd7f) |
| 13 | [Không gian con của R2](#node-mxw4gq2) |
| 14 | [Không gian con trong R2](#node-oj89pez) |
| 15 | [Gốc tọa độ trong subspace](#node-47m7mjs) |
| 16 | [Không gian con của R2](#node-9ztjlat) |
| 17 | [Không gian con của R³](#node-rf1knne) |
| 18 | [Không gian cột ma trận](#node-sobom5t) |
| 19 | [Không gian cột C(A)](#node-zsw4lti) |
| 20 | [Mặt phẳng không gian cột](#node-luak2g3) |
| 21 | [Hình học không gian con](#node-l1yr59y) |
| 22 | [Không gian vectơ và Ax=b](#node-lmrio0y) |

---

<a id="node-xmto5t3"></a>

<br>

<a id="node-s6u6z7z"></a>

## Phân rã ma trận PA=LU

<p align="center"><kbd><img src="assets/f6h0ml6ka1t.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, tóm tắt lại, là ta có **quá trình elimination** để **dần dần đưa
> A thành U**, và quá trình đó **đảo ngược lại bằng L (để biến U ngược lại
> thành A)**.
>
>
>
> Thế thì, gs nói đương nhiên để làm được vậy **A phải là good matrix**
> tức **invertible matrix**. Nhưng sẽ c**ó lúc ta cần row exchange**. Vậy
> thể hiện sự tham gia của row exchange vào chính là bằng **matrix P để
> ta có PA=LU**

<br>

<a id="node-dtt4xxe"></a>

### Ma trận hoán vị

<p align="center"><kbd><img src="assets/fifmtsj7n9p.png" width="80%"></kbd></p>

> [!NOTE]
> Từ bài trước mình đã thấy **Permutation matrix là identity matrix nhưng
> thay đổi row**. Và có thể **coi** **I là basic permutation matrix**

<br>

<a id="node-0ttzo0r"></a>

#### Ma trận hoán vị

<p align="center"><kbd><img src="assets/0vqvduxl8nl.png" width="80%"></kbd></p>

> [!NOTE]
> **Số lượng các reordering khả dĩ là n giai thừa**. Và permutation matrix
> có tính chất đặc biệt là **P**_**inv chính là P_transpose
>
>
>
> P⁻¹ = Pᵀ**

<br>

<a id="node-htlh20g"></a>

<p align="center"><kbd><img src="assets/hrprxu6et59.png" width="80%"></kbd></p>

<br>

<a id="node-60oozvz"></a>

###### Phép chuyển vị ma trận

<p align="center"><kbd><img src="assets/01fcmou5lqnk.png" width="80%"></kbd></p>

> [!NOTE]
> Khái quát của transpose

<br>

<a id="node-2zajozy"></a>

###### Ma trận đối xứng

<p align="center"><kbd><img src="assets/eqofzlbej9t.png" width="80%"></kbd></p>

> [!NOTE]
> **Symmetric matrix** là matrix
> transpose ko thay đổi gì

<br>

<a id="node-bmtnqkp"></a>

###### Tích ma trận đối xứng

<p align="center"><kbd><img src="assets/0uqmmsb7nt9i.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói tôi nghĩ là **nếu lấy một rectangular matrix
> nhân với transpose của nó ta sẽ dc một symmetric
> matrix**

<br>

<a id="node-mp0yar1"></a>

###### Chứng minh tính đối xứng

<p align="center"><kbd><img src="assets/h2ksdf1coml.png" width="80%"></kbd></p>

> [!NOTE]
> Tính thử thì thấy nó đối xứng thật. Nhưng **ta cần
> chứng minh điều này theo cách chính thức hơn**

<br>

<a id="node-ql1u0gu"></a>

###### Proving Rᵀ R is Symmetric

<p align="center"><kbd><img src="assets/s84j7ig00ca.png" width="80%"></kbd></p>

> [!NOTE]
> Bằng cách **xem thử transpose của (Rᵀ)R có là chính nó hay ko**. Thế thì dựa vào luật giống như inverse: (AB)ᵀ = (Bᵀ)(Aᵀ) ta có ((**Rᵀ)R**)ᵀ ra dc lại (Rᵀ)((Rᵀ)ᵀ) là (\*\*Rᵀ)R
>
>
>
> Như vậy (Rᵀ)R khi lấy transpose được chính nó suy ra nó là symmetric matrix\*\*

<br>

<a id="node-ii0pkkm"></a>

###### Khái niệm không gian vector

<p align="center"><kbd><img src="assets/xfkdz69tbl.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói qua **VECTOR SPACE**. Thế thì đầu tiên gs cho rằng ta **có thể
> add hai vector**, **có thể nhân vector với một số (scalar)**. Vậy **vector
> space là một không gian vector** cho phép ta **thực hiện hai operations
> đó và một số rule.**
>
>
>
> Ta đã gặp khái niệm **linear combination** ở bài trước. Trong không
> gian vector **R2**, tức là **số thực (Real - R), 2 chiều**

<br>

<a id="node-4kwhklq"></a>

<p align="center"><kbd><img src="assets/57fwa3ufdyo.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ một số vector

<br>

<a id="node-w1e9hss"></a>

###### Vai trò của vector không

<p align="center"><kbd><img src="assets/2sp8ttobenc.png" width="80%"></kbd></p>

> [!NOTE]
> Như đã biết ta có thể vẽ nó ra như vầy. Thế thì gs định nghĩa v**ector
> space R2 chính là toàn bộ mặt phẳng**.
>
>
>
> Ta có thể nói **toàn bộ** là bởi vì, **giả sử ta lấy đi vector [0,0]**, để có
> **kiểu như mặt phẳng nhưng thủng một lỗ** thì **ta sẽ không còn thỏa
> mãn yêu cầu,** là, **ví dụ vector [3 2] nhân với một scalar 0 sẽ dc một
> vector cũng trong vector space đó** hay khi cộng với vector [-3 -2] thì dc
> vector cũng nằm trong vector space

<br>

<a id="node-bqfp74j"></a>

###### Không gian vector Rⁿ

<p align="center"><kbd><img src="assets/u56vh8aygaj.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy vector space **Rⁿ** là **mọi vector có n** **component giá trị
> thực**. Thỏa quy định **cộng 2 vector hay nhân vector với scalar sẽ dc
> một vector vẫn nằm trong space**

<br>

<a id="node-sgvnd7f"></a>

###### Tập vectơ không âm

<p align="center"><kbd><img src="assets/v0k0ui71qf.png" width="80%"></kbd></p>

> [!NOTE]
> Gs **ví dụ một cái ko phải là vector space**: **tập mọi vector ko âm**..
> thì cái này **thỏa mãn khi cộng hai vector nó vẫn nằm trong góc phần
> tư này**. Nhưng **ko thỏa yêu cầu nhân, vì nhân với số âm nó sẽ ko
> còn trong góc này nữa**

<br>

<a id="node-mxw4gq2"></a>

###### Không gian con của R2

<p align="center"><kbd><img src="assets/1756mpnbpt3.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ đi **tìm một "vùng" thỏa tính chất của vector
> space,** **nằm trong R2**. Nó dc gọi là **SUBSPACE của R2**

<br>

<a id="node-oj89pez"></a>

###### Không gian con trong R2

<p align="center"><kbd><img src="assets/vxcxl19irb.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, thử check một line ta thấy rằng **khi nhân một
> vector trên line này với bất kì số nào** ta cũng **vẫn dc một
> vector nằm trên line đó**. Và **dễ thấy cộng cũng vậy**. Vậy
> nó **(line) là một subspace của R2**

<br>

<a id="node-47m7mjs"></a>

###### Gốc tọa độ trong subspace

<p align="center"><kbd><img src="assets/mv7ruzim56.png" width="80%"></kbd></p>

> [!NOTE]
> Nhưng check **một line khác ko đi qua origin** thì thấy
> **ko thỏa luật**. À **như vậy line phải đi qua O thì mới là
> subspace.**
>
>
>
> Và **MỌI SUBSPACE PHẢI CHỨA GỐC 0**, vì **nó phải cho
> phép một vector nhân với 0** **để ra kết quả vẫn thuộc
> vector space.**

**🔗 See also:** [Vector không trong null space](./lecture_6_column_space_and_null_space.md#node-od7m1pa) · [Điều kiện không gian vector](./lecture_6_column_space_and_null_space.md#node-2737lqj)

<br>

<a id="node-9ztjlat"></a>

###### Không gian con của R2

<p align="center"><kbd><img src="assets/9blxoqahwsn.png" width="80%"></kbd></p>

> [!NOTE]
> Thử **list các subspace của R2**. Thì có
>
>
>
> 1. Là **bản thân R2**
>
>
>
> 2. Là **mọi line đi qua gốc 0**
>
>
>
> 3. Và một cái thú vị **chính là bản thân cái gốc 0** **cũng
> là một subspace** vì nó **cũng thỏa luật**. Lấy vector
> trong đó, đương nhiên chỉ có 1 vector là [0,0] đem nhân
> với mọi số đều ra [0,0] thuộc subspace và cộng [0,0] với
> [0,0] cũng ra [0,0] thuộc subspace

<br>

<a id="node-rf1knne"></a>

###### Không gian con của R³

<p align="center"><kbd><img src="assets/nnbi9fvg7.png" width="80%"></kbd></p>

> [!NOTE]
> Với R³ thì subspace của nó có thể là một line đi qua O,
> một plane đi qua O hoặc bản thân O

<br>

<a id="node-sobom5t"></a>

###### Không gian cột ma trận

<p align="center"><kbd><img src="assets/cccshd2w96m.png" width="80%"></kbd></p>

> [!NOTE]
> Gs mới nói qua việc **tạo subspace từ các column của matrix.**
> vậy đương nhiên nó phải thỏa:
>
>
>
> 1. **Nhâ**n với column với **scalar bất kì** cũng được **vector
> thuộc vector space** và
>
>
>
> 2. **Cộng hai column vector** a với b cũng **vẫn thuộc vector
> space.** 
>
>
>
> Vậy gs cho rằng **subspace này chính là mọi linear
> combination của hai column vector**
>
>
>
> Nói thêm chỗ này để hiểu rõ hơn một chút. Như ta đã biết
> định nghĩa của vector space, là phải thỏa điều kiện rằng khi
> cộng hai vector với nhau hoặc khi nhân vector với một scalar
> bất kì thì kết quả ta được một vector vẫn nằm trong tập hợp
> đó. Khi đó nó mới thỏa điều kiện là  vector space.
>
>
>
> Vậy thì, khi xét mọi linear combination của hai columns vector
> của một matrix, thì ta sẽ dễ thấy rằng, khi lấy hai vector (mà
> mỗi cái là một linear combination của hai cols vector) cộng với
> nhau, đương nhiên ta vẫn sẽ được một linear combination
> khác của hai cols vector, do đó vector kết quả này vẫn nằm
> trong tập hợp mọi linear combination của hai cols vector.
>
>
>
> Tương tự khi scale một linear combination của hai cols vector
> ta cũng có một linear combination khác của hai cols vector.
> Thành ra khi xét tập mọi linear combination của hai cols
> vector của một matrix, thì nó thỏa hai tính chất cần thiết của
> vector space. Vậy nó là một vector space. Và nó có tên là
> Column Space

**🔗 See also:** [Linear Independence and Nullspace](./lecture_9_independece_basis_and_dimension.md#node-7nqnb3m)

<br>

<a id="node-zsw4lti"></a>

###### Không gian cột C(A)

<p align="center"><kbd><img src="assets/n0ghyy7fl1j.png" width="80%"></kbd></p>

> [!NOTE]
> Và nó có tên gọi là **Column Space** của **matrix A kí hiệu
> là C(A)**

<br>

<a id="node-luak2g3"></a>

###### Mặt phẳng không gian cột

<p align="center"><kbd><img src="assets/3h8uh0rd2u5.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, nếu ta **vẽ col1 col2 ra thì Column space sẽ vầy.**
>
>
>
> Chính là **mặt phẳng tạo bởi hai col**

<br>

<a id="node-l1yr59y"></a>

###### Hình học không gian con

<p align="center"><kbd><img src="assets/yrxt8b0ypkp.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng là vậy, nó **chính là một plane đi qua hai column vector** và
> **đương nhiên qua gốc 0**.
>
>
>
> Gs cho rằng cái này **rất quan trọng**. Hình ảnh **lấy 2 vector trong
> R³  sẽ tạo một subspace của R³ là một không gian 2 chiều - plane**
> (chú ý là **ko phải R2 nhé, vì vector có 3 component**)
>
>
>
> Giúp ta **hình dung bài toán khác trong vector space R10**, **lấy
> combination của 5 vector** sẽ **tạo một subspace của R10** là
> **một không gian 5 chiều**. (ko phải R5, vì vector có 10 component)
>
>
>
> Tất nhiên **còn tùy 5 vector ntn**, **vì nếu chúng cùng trên 1 line thì
> subspace đó sẽ chỉ là 1 line đi qua gốc 0** như đã biết, nhưng "
> maximum" thì chúng nó sẽ tạo một không gian 5D trong R10 (giống
> như mặt phẳng 2D trong không gian 3D R³)

<br>

<a id="node-lmrio0y"></a>

###### Không gian vectơ và Ax=b

<p align="center"><kbd><img src="assets/8aut9umclcn.png" width="80%"></kbd></p>

> [!NOTE]
> Bài sau ta sẽ bắt đầu **nhìn nhận Ax=b** ở một cấp
> độ cao hơn với **vector space** và **subspace**

<br>

