# Lecture 19: Determinant Formulas And Cofactors

📊 **Progress:** `39` Notes | `41` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**41 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 41 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to determinant formulas** · Mở đầu về các công thức tính định thức |
| 1 | [Introduction — lecture outline and objectives](#node-uvp9zil)<br><sub>Mở đầu — đề cương và mục tiêu bài giảng</sub> |
| 2 | [Introduction — overview of formulas to be derived](#node-0mevzjg)<br><sub>Mở đầu — tổng quan các công thức sẽ xây dựng</sub> |
| | **Decomposition of determinants by row linearity** · Khai triển định thức nhờ tính tuyến tính theo hàng |
| 3 | [Row linearity — splitting 2×2 matrix into four simpler matrices](#node-3i3pc9l)<br><sub>Tuyến tính theo hàng — tách ma trận 2×2 thành bốn ma trận đơn giản</sub> |
| 4 | [Row linearity — evaluating surviving 2×2 matrices to obtain ad - bc](#node-p3l7q8d)<br><sub>Tuyến tính theo hàng — tính các ma trận sống sót để thu được ad - bc</sub> |
| 5 | [Row linearity — generalising expansion to 3×3 and n×n matrices](#node-prlj63n)<br><sub>Tuyến tính theo hàng — khái quát hóa khai triển cho ma trận 3×3 và n×n</sub> |
| 6 | [Row linearity — condition for non-zero surviving terms in 3×3 case](#node-gy7yab6)<br><sub>Tuyến tính theo hàng — điều kiện để các số hạng 3×3 sống sót khác không</sub> |
| 7 | [Row linearity — the main diagonal survivor term](#node-edbenbp)<br><sub>Tuyến tính theo hàng — số hạng sống sót trên đường chéo chính</sub> |
| 8 | [Row linearity — second survivor term with column 1 non-zero](#node-nr11rjk)<br><sub>Tuyến tính theo hàng — số hạng sống sót thứ hai có cột 1 khác không</sub> |
| 9 | [Row linearity — third survivor term with column 2 leading](#node-slah2ov)<br><sub>Tuyến tính theo hàng — số hạng sống sót thứ ba bắt đầu từ cột 2</sub> |
| 10 | [Row linearity — fourth survivor term with column 2 leading](#node-t18kdj7)<br><sub>Tuyến tính theo hàng — số hạng sống sót thứ tư bắt đầu từ cột 2</sub> |
| 11 | [Row linearity — survivor terms with column 3 leading](#node-mca4ki2)<br><sub>Tuyến tính theo hàng — các số hạng sống sót bắt đầu từ cột 3</sub> |
| 12 | [Row linearity — sign rule determined by permutation parity, not diagonals](#node-cx9vg4k)<br><sub>Tuyến tính theo hàng — dấu xác định bởi tính chẵn lẻ của hoán vị</sub> |
| | **The big formula for determinants** · Công thức lớn tính định thức |
| 13 | [Big formula — counting survivor terms using permutations](#node-inotdde)<br><sub>Công thức lớn — đếm số hạng sống sót bằng quy tắc hoán vị</sub> |
| 14 | [Big formula — justifying the count of n! terms](#node-c7a6gx0)<br><sub>Công thức lớn — giải thích số lượng n! số hạng</sub> |
| 15 | [Big formula — general statement of the Leibniz expansion formula](#node-vzy778c)<br><sub>Công thức lớn — phát biểu tổng quát công thức khai triển Leibniz</sub> |
| 16 | [Big formula — verifying det I = 1 from the formula](#node-o3e5bmh)<br><sub>Công thức lớn — kiểm tra lại det I = 1 từ công thức</sub> |
| | **Example: big formula on a 4×4 matrix** · Ví dụ: áp dụng công thức lớn cho ma trận 4×4 |
| 17 | [4×4 example — testing singularity of a 4×4 binary matrix](#node-mp4g6kw)<br><sub>Ví dụ 4×4 — kiểm tra tính suy biến của ma trận nhị phân 4×4</sub> |
| 18 | [4×4 example — evaluating the two non-zero survivor terms](#node-lscwfvd)<br><sub>Ví dụ 4×4 — tính hai số hạng sống sót khác không</sub> |
| 19 | [4×4 example — identifying the linear row dependence](#node-anw01vb)<br><sub>Ví dụ 4×4 — xác định tổ hợp tuyến tính phụ thuộc giữa các hàng</sub> |
| | **Cofactor formula for determinants** · Công thức phần bù đại số tính định thức |
| 20 | [Cofactors — grouping terms by first-row entries](#node-19dus47)<br><sub>Phần bù đại số — nhóm các số hạng theo các phần tử hàng 1</sub> |
| 21 | [Cofactors — defining the cofactor of a11](#node-kykhtfp)<br><sub>Phần bù đại số — định nghĩa phần bù đại số của a11</sub> |
| 22 | [Cofactors — interpretation as determinant of a submatrix](#node-fdafs9q)<br><sub>Phần bù đại số — diễn giải như định thức của ma trận con</sub> |
| 23 | [Cofactors — submatrix obtained by deleting row 1 and column 1](#node-il2nc6h)<br><sub>Phần bù đại số — ma trận con thu được khi xóa hàng 1 và cột 1</sub> |
| 24 | [Cofactors — cofactor of a12 and inclusion of negative sign](#node-4m5qvvq)<br><sub>Phần bù đại số — phần bù đại số của a12 và dấu âm đi kèm</sub> |
| 25 | [Cofactors — general definition of cofactor Cij](#node-63jz7u5)<br><sub>Phần bù đại số — định nghĩa tổng quát của phần bù đại số Cij</sub> |
| 26 | [Cofactors — sign determined by sum of row and column indices](#node-wqq9uy0)<br><sub>Phần bù đại số — dấu phụ thuộc vào tổng chỉ số hàng và cột</sub> |
| 27 | [Cofactors — sign formula (-1)^(i+j)](#node-068us6j)<br><sub>Phần bù đại số — công thức xác định dấu (-1)^(i+j)</sub> |
| 28 | [Cofactors — checkerboard pattern of cofactor signs](#node-1mw23hn)<br><sub>Phần bù đại số — quy tắc bàn cờ cho dấu của phần bù đại số</sub> |
| 29 | [Cofactors — laplace expansion along row 1](#node-05qerut)<br><sub>Phần bù đại số — công thức khai triển Laplace theo hàng 1</sub> |
| 30 | [Cofactors — computing 2×2 determinant using cofactors](#node-2hlec9z)<br><sub>Phần bù đại số — tính định thức ma trận 2×2 bằng phần bù đại số</sub> |
| | **Summary of determinant methods** · Tổng kết các phương pháp tính định thức |
| 31 | [Methods summary — comparing pivots, big formula, and cofactor expansion](#node-8atc15b)<br><sub>Tổng kết phương pháp — so sánh pivot, công thức lớn và phần bù đại số</sub> |
| | **Tridiagonal matrices and determinant recurrence** · Ma trận tam đường chéo và hệ thức truy hồi định thức |
| 32 | [Tridiagonal matrix — definition and initial determinants \|A1\| and \|A2\|](#node-qiz3plv)<br><sub>Ma trận tam đường chéo — định nghĩa và định thức ban đầu \|A1\|, \|A2\|</sub> |
| 33 | [Tridiagonal matrix — calculating \|A3\| using cofactor expansion](#node-3i8o4b4)<br><sub>Ma trận tam đường chéo — tính \|A3\| bằng khai triển phần bù đại số</sub> |
| 34 | [Tridiagonal matrix — row reduction before cofactor expansion yields \|A3\| = -1](#node-gbpyi9k)<br><sub>Ma trận tam đường chéo — biến đổi hàng trước khi khai triển cho \|A3\| = -1</sub> |
| 35 | [Tridiagonal matrix — expanding \|A4\| by row 1](#node-rez2081)<br><sub>Ma trận tam đường chéo — khai triển \|A4\| theo hàng 1</sub> |
| 36 | [Tridiagonal matrix — first cofactor term equals \|A3\|](#node-pt5wax7)<br><sub>Ma trận tam đường chéo — số hạng phần bù đại số đầu tiên chính là \|A3\|</sub> |
| 37 | [Tridiagonal matrix — second cofactor term analysis](#node-iktxh4k)<br><sub>Ma trận tam đường chéo — phân tích số hạng phần bù đại số thứ hai</sub> |
| 38 | [Tridiagonal matrix — deriving recurrence relation \|An\| = \|An-1\| - \|An-2\|](#node-a3qb2hj)<br><sub>Ma trận tam đường chéo — thiết lập hệ thức truy hồi \|An\| = \|An-1\| - \|An-2\|</sub> |
| 39 | [Tridiagonal matrix — omission of remaining zero terms](#node-5rfg8lo)<br><sub>Ma trận tam đường chéo — lược bỏ các số hạng có hệ số bằng không</sub> |
| 40 | [Tridiagonal matrix — calculating determinants \|A4\|, \|A5\|, and \|A6\|](#node-7qxutsq)<br><sub>Ma trận tam đường chéo — tính các định thức \|A4\|, \|A5\| và \|A6\|</sub> |
| 41 | [Tridiagonal matrix — period 6 repetition in determinant sequence](#node-y3wslbo)<br><sub>Ma trận tam đường chéo — chu kỳ lặp lại độ dài 6 của dãy định thức</sub> |

</details>

---

<a id="node-za6dy21"></a>

<br>

<a id="node-uvp9zil"></a>

## Introduction — lecture outline and objectives
<sub>Mở đầu — đề cương và mục tiêu bài giảng</sub>

<p align="center"><kbd><img src="assets/va576aysidq.png" width="80%"></kbd></p>

<br>

<a id="node-0mevzjg"></a>

### Introduction — overview of formulas to be derived
<sub>Mở đầu — tổng quan các công thức sẽ xây dựng</sub>

<p align="center"><kbd><img src="assets/vxhq9gkxhd.png" width="80%"></kbd></p>

<br>

<a id="node-3i3pc9l"></a>

#### Row linearity — splitting 2×2 matrix into four simpler matrices
<sub>Tuyến tính theo hàng — tách ma trận 2×2 thành bốn ma trận đơn giản</sub>

<p align="center"><kbd><img src="assets/p3jpx26j3gf.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ 2x2 matrix. Gs cho biết ta có thể dùng **property
> #3a** để **tách det nó ra thành tổng det** các matrix như này.
>
>
>
> Ôn lại property 3a: Khi khi A1, A2 và A có liên hệ, row_i của 
> A1 + row_i của A2 = row_i của A, và các row khác thì giữ
> nguyên giống nhau thì det(A) = det(A1) + det(A2) 
>
>
>
> Câu hỏi là **trong 4 matrix này**, thì **cái nào bằng 0**
>
>
>
> → Đó là hai cái **có zero column** (vì như ta đã biết det A =
> det Aᵀ, và **matrix có row = 0 thì det = 0 theo property #6
> nên matrix có cột bằng 0 thì det = 0**
>
>
>
> Hoặc cũng có thể **nghĩ theo cách, matrix có col = 0 thì nó
> không thể full rank vì cột bằng 0 đó dependent** → 
> non-invertible, hay singular → det = 0)

**🔗 See also:** [Property 6 — statement and proof via linearity](./lecture_18_properties_of_determinants.md#node-enxuz0g)

<br>

<a id="node-p3l7q8d"></a>

##### Row linearity — evaluating surviving 2×2 matrices to obtain ad - bc
<sub>Tuyến tính theo hàng — tính các ma trận sống sót để thu được ad - bc</sub>

<p align="center"><kbd><img src="assets/30vebffjpl3.png" width="80%"></kbd></p>

> [!NOTE]
> Và với hai matrix còn lại, thì nó là **diagonal matrix** (ý là
> cái [0 b; c 0] khi switch row sẽ là diagonal matrix và
> đương nhiên det của nó sẽ đổi dấu, nên det của [0 b; c
> 0] sẽ là - det [c 0; 0 b] và = - bc, còn det của [a 0; 0 b] thì
> là ab rồi**,** ta **có lại công thức det của 2x2 matrix : ad -
> bc**.
>
>
>
> Cái matrix đầu tiên có a, d trên đường chéo thì đương
> nhiên là chỉ cần dùng tính chất det của Triangular matrix
> để tính det = a × d
>
>
>
> Cái matrix thứ hai, thì cần phải thực hiện row exchange
> để đưa về dạng upper triangular, và det của nó là cd,
> nhưng vì có một lần row exchange nên phải thêm dấu (-)

**🔗 See also:** [2×2 case — elimination step reducing A to U](./lecture_18_properties_of_determinants.md#node-d43yoe8)

<br>

<a id="node-prlj63n"></a>

###### Row linearity — generalising expansion to 3×3 and n×n matrices
<sub>Tuyến tính theo hàng — khái quát hóa khai triển cho ma trận 3×3 và n×n</sub>

<p align="center"><kbd><img src="assets/yvg2rawua3f.png" width="80%"></kbd></p>

> [!NOTE]
> Nhưng cái chính là ta **hiểu cách làm** để có thể thấy rằng
> **từ cách làm này** (tức tách matrix ra thành tổng nhiều
> matrix, **mỗi lần tách theo từng hàng**, property 3b cho
> phép ta tính) ta **có thể tính det của mọi matrix.**
>
>
>
> Ví dụ với matrix 3x3. Đầu tiên ta cũng sẽ **giữ nguyên row
> 2, 3**. Tách **row 1 ra làm 3 để ta có 3 matrix.**
>
>
>
> Tiếp **với mỗi matrix**, **giữ nguyên row 1,3** t**ách row 2
> ra làm 3**, vậy là có 9 matrix. Cuối cùng, với mỗi matrix,
> giữ nguyên hai row đầu, tách row 3 ra làm 3 để có 3
> matrix.
>
>
>
> Vậy **tổng cộng có 27 matrix = 3³**.
>
>
>
> Nhận xét **với matrix 2x2 thì ta có 2².**
>
>
>
> Vậy có thể khái quát matrix **nxn ta sẽ tách thành nxn =
> n² matrix**
>
>
>
> PHẢI HIỂU LÀ ĐỂ RỒI TA CÓ **DET CỦA MATRIX BAN
> ĐẦU** BẰNG **TỔNG DET CỦA N² MATRIX NÀY**. Và
> gs nói rằng **phần lớn các matrix sẽ có det = 0**, giống
> như trong case 2x2 matrix, các matrix có cols = 0 sẽ có det
> = 0

<br>

<a id="node-gy7yab6"></a>

###### Row linearity — condition for non-zero surviving terms in 3×3 case
<sub>Tuyến tính theo hàng — điều kiện để các số hạng 3×3 sống sót khác không</sub>

<p align="center"><kbd><img src="assets/3mx877589dh.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ matrix 3x3. Gs hỏi rằng, vậy, **khi nào ta có các
> matrix mà survive**, tức **det khác 0?**

<br>

<a id="node-edbenbp"></a>

###### Row linearity — the main diagonal survivor term
<sub>Tuyến tính theo hàng — số hạng sống sót trên đường chéo chính</sub>

<p align="center"><kbd><img src="assets/izs19hsxx2.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Ta có thể chỉ ra một cái (trong số đám matrix đó) có
> det khác không là cái này, **một diagonal matrix.**

<br>

<a id="node-nr11rjk"></a>

###### Row linearity — second survivor term with column 1 non-zero
<sub>Tuyến tính theo hàng — số hạng sống sót thứ hai có cột 1 khác không</sub>

<p align="center"><kbd><img src="assets/ny1a85eis2.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy gs cho rằng từ đó ta có thể nhìn ra **quy luật khi nào thì
> matrix có det khác 0**, đó là khi **mỗi cột đều có ít nhất một
> entry khác 0** - để **không có cột nào bằng 0**. Ví dụ một cái
> nữa là vầy.
>
>
>
> Thế thì ta đã biết **det của diagonal là a11 × a22 × a33**. Câu
> hỏi là **matrix kia det là bao nhiêu**?
>
>
>
> Thử trả lời: Có thể dùng property 2 (exchange row thì đổi dấu) để
> thấy det của nó sẽ là **- (a11a32a23)**

<br>

<a id="node-slah2ov"></a>

###### Row linearity — third survivor term with column 2 leading
<sub>Tuyến tính theo hàng — số hạng sống sót thứ ba bắt đầu từ cột 2</sub>

<p align="center"><kbd><img src="assets/19r7k02bwy0h.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, hai cái đầu là khi ta cho col 1 có entry khác 0 đứng
> đầu, tức a11 != 0 
>
>
>
> Giờ ta **đến lượt cho col 2 có entry khác 0 đứng đầu**
> tiên (tức a12 khác 0). 
>
>
>
> Ta có matrix thứ nhất là thế này, dễ thấy det của nó là
> **-a12a21a33** (dấu trừ vì ta phải swap row 1 lần: hàng 1
> và hàng 2)

<br>

<a id="node-t18kdj7"></a>

###### Row linearity — fourth survivor term with column 2 leading
<sub>Tuyến tính theo hàng — số hạng sống sót thứ tư bắt đầu từ cột 2</sub>

<p align="center"><kbd><img src="assets/nakbyd7zmjq.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự với matrix thứ 2
> của case này là vầy.

<br>

<a id="node-mca4ki2"></a>

###### Row linearity — survivor terms with column 3 leading
<sub>Tuyến tính theo hàng — các số hạng sống sót bắt đầu từ cột 3</sub>

<p align="center"><kbd><img src="assets/6erunj7g66h.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, đến lượt cho col thứ 3 có 1st entry khác 0, ta
> có thêm 2 matrix nữa với det của chúng cũng dễ hiểu

<br>

<a id="node-cx9vg4k"></a>

###### Row linearity — sign rule determined by permutation parity, not diagonals
<sub>Tuyến tính theo hàng — dấu xác định bởi tính chẵn lẻ của hoán vị</sub>

<p align="center"><kbd><img src="assets/ajonxnced8.png" width="80%"></kbd></p>

> [!NOTE]
> đến đây gs nói đại ý là **ta có thể bị cám dỗ** bởi việc cho
> rằng **dấu dương sẽ là dành cho đường chéo thuận**, **dấu
> âm cho đường chéo nghịch** nhưng **không nên làm vậy**
> vì khi **generalize lên 4x4 matrix thì nó không đúng**, khi đó
> đường chéo nghịch sẽ vẫn có det dương. lí do là vì ta sẽ
> switch row 2 lần

<br>

<a id="node-inotdde"></a>

###### Big formula — counting survivor terms using permutations
<sub>Công thức lớn — đếm số hạng sống sót bằng quy tắc hoán vị</sub>

<p align="center"><kbd><img src="assets/c2dxwb4tmu5.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói qua **công thức chung cho det của n,n
> matrix**. Câu hỏi là, như ta thấy với **3x3, ta có 6
> survivor matrix** (có det khác 0, survivor). Vậy với nxn
> matrix thì có mấy cái?
>
>
>
> Thử trả lời: Tới đây ta dùng một kiến thức của **probability**
> về **counting rule**: Có thể thấy survivor matrix là cái
> mà **mỗi column đều có  một entry khác 0**.
>
>
>
> Vậy ta có thể tính **số "survivor matrix"** với trường
> hợp matrix nxn như sau: Dựa vào counting rule của
> xác xuất ra có thể triển khai n bước như sau:
>
>
>
> i) Chọn vị trí khác 0 cho cột 1: có n lựa chọn.
>
>
>
> ii) Chọn vị trí khác 0 cho cột 2: Vì cần thiết phải né lựa
> chọn ở hàng 1, **vì nếu không, chắc chắc sẽ có một
> hàng bị zero (hình dung ta phải rải 10 quả bóng vào
> 10x10 ô thì để đảm bảo không có hàng nào trống, thì
> ta phải rải từng cột, và ở cột sau phải né các vị trí của
> các cột trước đó)**. Nên chỉ có n - 1 lựa chọn.
>
>
>
> iii) Chọn vị trí khác 0 ở cột 3, tương tự, vì phải đảm
> bảo không có hàng nào bị zero nên chỉ có n-2 lựa
> chọn. ...
>
>
>
> Vậy ta sẽ có n*(n-1)*(n-2).....1 = n!

<br>

<a id="node-c7a6gx0"></a>

###### Big formula — justifying the count of n! terms
<sub>Công thức lớn — giải thích số lượng n! số hạng</sub>

<p align="center"><kbd><img src="assets/dwd9qyxrhou.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: đúng là n!. Gs giải thích theo lối step rule: đó là step 1 ta
> chọn vị trí khác 0 cho cột 1. Thì có n vị trí, sau đó chọn vị trí
> khác 0 cho cột 2, ta né vị trí (ý là cái hàng) mà cột 1 đã
> chọn, ta còn n-1 vị trí, tiếp tục như vậy. Ta sẽ có n!

<br>

<a id="node-vzy778c"></a>

###### Big formula — general statement of the Leibniz expansion formula
<sub>Công thức lớn — phát biểu tổng quát công thức khai triển Leibniz</sub>

<p align="center"><kbd><img src="assets/qokbz3k7h8n.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó công thức sẽ là như vầy: **tổng của n! term**. Mỗi term là **tích của n component khác 0 ở các cột**
>
>
>
> Hiểu như vầy:
>
>
>
> **a_1α** là **vị trí khác 0 ở hàng 1 cột α**,
>
>
>
> **a_2β**: vị trí khác 0 ở hàng 2 cột β...
>
>
>
> Với {**α, β ....ω**} là **bộ hoán vị của 1, 2, 3...n**

<br>

<a id="node-o3e5bmh"></a>

###### Big formula — verifying det I = 1 from the formula
<sub>Công thức lớn — kiểm tra lại det I = 1 từ công thức</sub>

<p align="center"><kbd><img src="assets/lzigfwat22.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho rằng vì **nhìn nó phức tạp** nên đó là lí do ông không
> đưa cái công thức này ra ngay từ đầu, tuy vậy ta có thể từ
> đây để kiểm tra lại các property, ví dụ cái thứ 1, **det I = 1**.
>
>
>
> Dễ thấy với A = I thì khi tách ra như vừa rồi, thì đương nhiên
> **chỉ còn có một term có det khác 0**, mà đó **cũng là cái
> matrix mà vị trí khác 0 là a11, a22**,.... và **cũng chính là 1
> luôn**. Và det sẽ là 1 × 1....1 = 1

<br>

<a id="node-mp4g6kw"></a>

###### 4×4 example — testing singularity of a 4×4 binary matrix
<sub>Ví dụ 4×4 — kiểm tra tính suy biến của ma trận nhị phân 4×4</sub>

<p align="center"><kbd><img src="assets/wxy2zi75has.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lấy ví dụ của matrix này, ta sẽ **tính det** của nó.
>
>
>
> Đầu tiên thử trả lời là **nó có singular không đã**.
>
>
>
> Thử trả lời: \~Có thể thấy không có row nào depend row nào, vì
> row nào cũng có một số 0 tại vị trí mà col khác là 1. (Do
> đó nó ko thể nhân với scalar nào ra row khác được)
> Nên có thể thấy chúng full rank = invertible
>
>
>
> \~Câu trên sai vì lập luận vậy chỉ là các hàng không độc
> lập với một hàng khác, chứ còn một khả năng nữa là
> **chúng combine nhau** ví dụ row1 = row 2 + row 3

<br>

<a id="node-lscwfvd"></a>

###### 4×4 example — evaluating the two non-zero survivor terms
<sub>Ví dụ 4×4 — tính hai số hạng sống sót khác không</sub>

<p align="center"><kbd><img src="assets/py23imrqngr.png" width="80%"></kbd></p>

> [!NOTE]
> Tính det với công thức trên: Thì đại khái cũng sẽ **coi thử
> trong 4 × 4=16 term,** **ứng với 16 matrix có các survivor
> term** nào, thì ta **thấy chỉ có 2 term, ứng với 2 matrix**:
>
>
>
> i) Các vị trí khác 0 là a13, a22, a31, a44. Và cái này có
> dấu -1 vì cần switch row 1 lần (giữa hàng 1 và hàng 3)
>
>
>
> ii) Các vị trí khác zero là a14, a23, a32, a41. Thì term này
> có dấu + vì cần switch row 2 lần (hàng 1 và 4, hàng 2 và 3)
>
>
>
> Nên det là + 1 × 1 × 1 × 1 - 1 × 1 × 1 × 1 = 0
>
>
>
> (đương nhiên ta không viết ra 16 matrix làm gì, mà chỉ
> **xem thử có các term nào** (det của matrix nào) **khác 0**
> thôi

<br>

<a id="node-anw01vb"></a>

###### 4×4 example — identifying the linear row dependence
<sub>Ví dụ 4×4 — xác định tổ hợp tuyến tính phụ thuộc giữa các hàng</sub>

<p align="center"><kbd><img src="assets/olnvoqw56kr.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì khi ta **đã biết det nó bằng 0** **suy ra nó singular**
> (non-invertible) thì có thể ta sẽ coi thử tại sao nó không
> full rank (ý là row nào depend row nào)
>
>
>
> Đó là **row 1 + row 3 = row 2 + row 4**, từ đó ta **có một
>  bộ coefficient khác 0** mà combine linearly các row để 
> cho ra 0 hay **các row không linear independent**

<br>

<a id="node-19dus47"></a>

###### Cofactors — grouping terms by first-row entries
<sub>Phần bù đại số — nhóm các số hạng theo các phần tử hàng 1</sub>

<p align="center"><kbd><img src="assets/64x0uqxm726.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói qua **cofactor** formula: bằng cách quay lại ví dụ
> trên, ta sẽ kiểu như **lấy thừa số chung**, ví dụ a11 ra để
> đưa a22a33 - a23a32 vào DẤU NGOẶC

**🔗 See also:** [Cofactors — laplace expansion along row 1](#node-05qerut)

<br>

<a id="node-kykhtfp"></a>

###### Cofactors — defining the cofactor of a11
<sub>Phần bù đại số — định nghĩa phần bù đại số của a11</sub>

<p align="center"><kbd><img src="assets/qb56dztmyj9.png" width="80%"></kbd></p>

> [!NOTE]
> Thì gs gọi đó là **COFACTOR** của **a11**

<br>

<a id="node-fdafs9q"></a>

###### Cofactors — interpretation as determinant of a submatrix
<sub>Phần bù đại số — diễn giải như định thức của ma trận con</sub>

<p align="center"><kbd><img src="assets/qptcaujf3k.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs hỏi là, **cái cofactor của a11** này, **thực chất là
> cái gì?**
>
>
>
> Thử trả lời: Hình như nó **chính là det của matrix nhỏ hơn** sau khi
> **loại bỏ hàng 1, cột 1 của matrix gốc** đi

<br>

<a id="node-il2nc6h"></a>

###### Cofactors — submatrix obtained by deleting row 1 and column 1
<sub>Phần bù đại số — ma trận con thu được khi xóa hàng 1 và cột 1</sub>

<p align="center"><kbd><img src="assets/3umiakj9ddt.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: correct. nó là **det của cái matrix nhỏ hơn khi đã bỏ
> col 1, row 1 đi**

<br>

<a id="node-4m5qvvq"></a>

###### Cofactors — cofactor of a12 and inclusion of negative sign
<sub>Phần bù đại số — phần bù đại số của a12 và dấu âm đi kèm</sub>

<p align="center"><kbd><img src="assets/j5o5zg0dqjs.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, cofactor của a12. tuy nhiên gs lưu ý rằng
> COFACTOR CỦA a12 **là CÁI NHÂN VỚI NÓ**, thành ra ta
> phải **đưa dấu trừ vào trong ngoặc** để rồi với a12 thì
> cofactor của nó là (**- DET CỦA MATRIX NHỎ TẠO BỞI
> MATRIX LỚN NHƯNG BỎ ĐI HÀNG 1, CỘT 2**)

<br>

<a id="node-63jz7u5"></a>

###### Cofactors — general definition of cofactor Cij
<sub>Phần bù đại số — định nghĩa tổng quát của phần bù đại số Cij</sub>

<p align="center"><kbd><img src="assets/kceqjlyr57.png" width="80%"></kbd></p>

> [!NOTE]
> Và như vậy ta có công thức của **cofactor của aij** (kí hiệu
> là **Cij**) là **det của cái matrix mà đã bỏ đi hàng i cột j**. Tất
> nhiên dấu + hoặc - phải xác định đúng.

<br>

<a id="node-wqq9uy0"></a>

###### Cofactors — sign determined by sum of row and column indices
<sub>Phần bù đại số — dấu phụ thuộc vào tổng chỉ số hàng và cột</sub>

<p align="center"><kbd><img src="assets/kqmdhq4ss2r.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi là dấu gì? Gs cho rằng **có vẻ** là nó sẽ **tùy vào
> tổng của i, j là chẵn hay lẻ**

<br>

<a id="node-068us6j"></a>

###### Cofactors — sign formula (-1)^(i+j)
<sub>Phần bù đại số — công thức xác định dấu (-1)^(i+j)</sub>

<p align="center"><kbd><img src="assets/hj3nvvomw05.png" width="80%"></kbd></p>

> [!NOTE]
> Và đúng là vậy **i+j chẵn thì
> dấu +** và ngược lại

<br>

<a id="node-1mw23hn"></a>

###### Cofactors — checkerboard pattern of cofactor signs
<sub>Phần bù đại số — quy tắc bàn cờ cho dấu của phần bù đại số</sub>

<p align="center"><kbd><img src="assets/e6w3jb7zobt.png" width="80%"></kbd></p>

> [!NOTE]
> Và như vậy **dấu của cofactor nó sẽ là +/- luân
> phiên như bàn cờ vua vậy**

<br>

<a id="node-05qerut"></a>

###### Cofactors — laplace expansion along row 1
<sub>Phần bù đại số — công thức khai triển Laplace theo hàng 1</sub>

<p align="center"><kbd><img src="assets/tu88weatzt.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó ta có c**ông thức của det A theo cofactor**, gọi là
> Cofactor formula và đây kiểu như là version làm theo row
> 1 (tức là dùng các item ở row 1 làm thừa số chung)
>
>
>
> hình như điều đó **có nghĩa là ta cũng có thể "làm theo"
> row 2,3**..ví dụ bằng cách gom các term có chung a23 và
> đưa a23 ra ngoài, gs không nói)

**🔗 See also:** [Cofactors — grouping terms by first-row entries](#node-19dus47)

<br>

<a id="node-2hlec9z"></a>

###### Cofactors — computing 2×2 determinant using cofactors
<sub>Phần bù đại số — tính định thức ma trận 2×2 bằng phần bù đại số</sub>

<p align="center"><kbd><img src="assets/d58a69rakl7.png" width="80%"></kbd></p>

> [!NOTE]
> Thử tính det của 2x2 matrix theo Cofactor formula: thì
> với a11 = a, thì cái matrix nhỏ chỉ còn là d, det của nó
> đương nhiên = d, nên ta có ad. Tiếp với a12 là b, cái
> matrix nhỏ chỉ là c, và theo luật i+j = 1+2 là lẻ nên dấu
> của cofactor là - nên ta có b(-c)
>
>
>
> Vậy đúng là det A = ad - bc

<br>

<a id="node-8atc15b"></a>

###### Methods summary — comparing pivots, big formula, and cofactor expansion
<sub>Tổng kết phương pháp — so sánh pivot, công thức lớn và phần bù đại số</sub>

<p align="center"><kbd><img src="assets/fm388fxatcl.png" width="80%"></kbd></p>

> [!NOTE]
> Gs tóm tắt lại chút xíu là bài trước ta đã học **10
> properties** của **determinant**, và bài này ta đã biết **3
> công thức tính det**  Trong đó cái quan trọng nhất là
> **tích của các pivot**. Nó đại khái cho ta thấy quá trình
> **elimination** đã **"dọn dẹp**" mớ hỗn loạn để rồi **chỉ
> còn lại các pivot** và nhân chúng lại ta có det.
>
>
>
> Công thức phức tạp thứ hai thì kiểu như **triển khai hết ra**
>
>
>
> Công thức thứ ba (**cofactor formula**) này thì cho ta
> cách **bớt phức tạp hơn** cái thứ hai, cho phép ta tính det
> của matrix bằng cách **tính det của các matrix nhỏ hơn.**

<br>

<a id="node-qiz3plv"></a>

###### Tridiagonal matrix — definition and initial determinants |A1| and |A2|
<sub>Ma trận tam đường chéo — định nghĩa và định thức ban đầu |A1|, |A2|</sub>

<p align="center"><kbd><img src="assets/dm95qf4n8f.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho ví dụ này gọi nó là A4 là matrix có đặc điểm
> như vầy. Nó gọi là **TRI-DIAGONAL** matrix, để ý giống
> như nó **có 3 đường chéo = 1** vậy
>
>
>
> ông tính det các matrix A1 (là matrix chỉ có a11) đương
> nhiên = 1  và A2 (hàng 1,2; cột 1,2), dễ thấy nó ra 0
>
>
>
> Gs hỏi det của A3 (tức matrix A lấy hàng 1,2,3; cột 1,2,3)?

<br>

<a id="node-3i8o4b4"></a>

###### Tridiagonal matrix — calculating |A3| using cofactor expansion
<sub>Ma trận tam đường chéo — tính |A3| bằng khai triển phần bù đại số</sub>

<p align="center"><kbd><img src="assets/mc5jqhpa1t8.png" width="80%"></kbd></p>

> [!NOTE]
> Dùng cofactor formula

<br>

<a id="node-gbpyi9k"></a>

###### Tridiagonal matrix — row reduction before cofactor expansion yields |A3| = -1
<sub>Ma trận tam đường chéo — biến đổi hàng trước khi khai triển cho |A3| = -1</sub>

<p align="center"><kbd><img src="assets/dzo644cmga.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct, ông thì làm vầy: trừ hàng 2 (nhớ là đang nói
> matrix A3 gồm hàng 1,2,3, cột 1,2,3) cho hàng 3, khíến
> nó chỉ còn [1 0 0]. Và làm vậy vì biết properties 5: trừ row 
> cho t × row khác không khiến thay đổi det 
>
>
>
> Sau đó ông dùng cofactor formula với hàng 2. Thì chỉ
> cần nhân A3_21 với cofactor của nó, vì A3_22, A3_23
> bằng 0 rồi. Và det của matrix nhỏ là 1, và vì i+j = 2+1 là lẻ
> nên cofactor có dấu (-) Vậy det A3 = -1

<br>

<a id="node-rez2081"></a>

###### Tridiagonal matrix — expanding |A4| by row 1
<sub>Ma trận tam đường chéo — khai triển |A4| theo hàng 1</sub>

<p align="center"><kbd><img src="assets/5w4iu27xzhr.png" width="80%"></kbd></p>

> [!NOTE]
> với A4, ông cũng sẽ
> dùng cofactor formula

<br>

<a id="node-pt5wax7"></a>

###### Tridiagonal matrix — first cofactor term equals |A3|
<sub>Ma trận tam đường chéo — số hạng phần bù đại số đầu tiên chính là |A3|</sub>

<p align="center"><kbd><img src="assets/46ygbheib0b.png" width="80%"></kbd></p>

> [!NOTE]
> và gs làm theo hàng một, vậy đầu tiên cofactor của a11
> chính là det của matrix nhỏ mà ta nhận ra nó cũng
> trùng hợp là A3. Và vì a11 có (1+1)=2, chẵn nên dấu của
> cofactor là +

<br>

<a id="node-iktxh4k"></a>

###### Tridiagonal matrix — second cofactor term analysis
<sub>Ma trận tam đường chéo — phân tích số hạng phần bù đại số thứ hai</sub>

<p align="center"><kbd><img src="assets/cpucormrxe.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp với a12, dấu của cofactor sẽ là (-) nhân với
> det của matrix nhỏ (màu xanh lá)

<br>

<a id="node-a3qb2hj"></a>

###### Tridiagonal matrix — deriving recurrence relation |An| = |An-1| - |An-2|
<sub>Ma trận tam đường chéo — thiết lập hệ thức truy hồi |An| = |An-1| - |An-2|</sub>

<p align="center"><kbd><img src="assets/ktd6bn503mr.png" width="80%"></kbd></p>

> [!NOTE]
> Và matrix nhỏ là matrix xanh lá cây, gs sẽ tính det của
> nó theo cofactor của cột 1, vì **tính chất det A = det Aᵀ
> nên làm theo cột theo hàng đều được cả**. Và có thể
> thấy nó bằng 1 × det của cái matrix nhỏ hơn nữa (màu
> vàng) và cái này chính là A2.
>
>
>
> Và gs không tính theo a13 × C13, a14 × C14 nữa (có thể
> thấy vì a13, a14 bằng 0 rồi)
>
>
>
> Và kết quả **det A4 = det A3 - det A2**. Khái quát hoá
> matrix An có det là **det An-1 - det An-2**

<br>

<a id="node-5rfg8lo"></a>

###### Tridiagonal matrix — omission of remaining zero terms
<sub>Ma trận tam đường chéo — lược bỏ các số hạng có hệ số bằng không</sub>

<p align="center"><kbd><img src="assets/lmyiq9rcnv9.png" width="80%"></kbd></p>

> [!NOTE]
> Gs hỏi sao tôi không tính cofactor của a13, a14?
>
>
>
> Thử trả lời: thì bởi nó bằng 0 rồi tính làm gì nữa vì cofactor
> nhân với nó cũng bằng 0 thôi

<br>

<a id="node-7qxutsq"></a>

###### Tridiagonal matrix — calculating determinants |A4|, |A5|, and |A6|
<sub>Ma trận tam đường chéo — tính các định thức |A4|, |A5| và |A6|</sub>

<p align="center"><kbd><img src="assets/u1tdyv0pzb.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó ta có det A4 = -1, thì tương tự ta có
> thể tính **det A5** là det A4 - det A3 = -1 -(-1) = 0
> det A6 = det A5 - det A4 = 0 -(-1) = 1

<br>

<a id="node-y3wslbo"></a>

###### Tridiagonal matrix — period 6 repetition in determinant sequence
<sub>Ma trận tam đường chéo — chu kỳ lặp lại độ dài 6 của dãy định thức</sub>

<p align="center"><kbd><img src="assets/t2a7ir3w9jd.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết chuỗi det sẽ là sự lặp lại của **[1 0 -1 -1 0
> 1]**, cứ sau **mỗi 6 lần**, tức là det **A61 sẽ = det A1 = 1.**
>
>
>
> Và đây là tính chất rất thú vị của det của một loại matrix
> gọi là **TRI-DIAGONAL** - HIỂU NÔM NA MATRIX CÓ 3
> ĐƯỜNG CHÉO = 1 (còn lại dĩ nhiên là 0)

<br>

