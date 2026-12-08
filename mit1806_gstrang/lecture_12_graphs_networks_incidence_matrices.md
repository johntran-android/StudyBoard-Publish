# Lecture 12: Graphs, Networks, Incidence Matrices

📊 **Progress:** `37` Notes | `40` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**39 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 39 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Incidence matrix of a graph** · Ma trận liên thuộc của đồ thị |
| 1 | [Incidence matrix — overview: graphs and networks](#node-49th4cz)<br><sub>Ma trận liên thuộc — tổng quan: đồ thị và mạng lưới</sub> |
| 2 | [Incidence matrix — motivation: physical applications of graphs](#node-korjxys)<br><sub>Ma trận liên thuộc — động lực: ứng dụng vật lý của đồ thị</sub> |
| 3 | [Incidence matrix — definition: node and edge dimensions](#node-hq1hsst)<br><sub>Ma trận liên thuộc — định nghĩa: số chiều của nút và cạnh</sub> |
| 4 | [Incidence matrix — definition: assigning edge orientations](#node-q03skft)<br><sub>Ma trận liên thuộc — định nghĩa: gán hướng cho các cạnh</sub> |
| 5 | [Incidence matrix — definition: edge numbering](#node-9clftfv)<br><sub>Ma trận liên thuộc — định nghĩa: đánh số các cạnh</sub> |
| 6 | [Incidence matrix — construction: row representation for edges](#node-mz1t07c)<br><sub>Ma trận liên thuộc — xây dựng: biểu diễn cạnh theo từng hàng</sub> |
| 7 | [Incidence matrix — property: linear dependence from a loop](#node-8pbirt7)<br><sub>Ma trận liên thuộc — tính chất: phụ thuộc tuyến tính từ một vòng lặp</sub> |
| 8 | [Incidence matrix — property: sparsity of incidence matrices](#node-3tldtoo)<br><sub>Ma trận liên thuộc — tính chất: độ thưa của ma trận liên thuộc</sub> |
| | **Nullspace of A and node potentials** · Không gian hạch của A và điện thế nút |
| 9 | [Nullspace N(A) — definition: solving Ax = 0](#node-5bc80oe)<br><sub>Không gian hạch N(A) — định nghĩa: giải phương trình Ax = 0</sub> |
| 10 | [Nullspace N(A) — condition: nullspace when columns are independent](#node-kuon7b5)<br><sub>Không gian hạch N(A) — điều kiện: không gian hạch khi các cột độc lập</sub> |
| 11 | [Nullspace N(A) — computation: expanding the product Ax](#node-52mke2b)<br><sub>Không gian hạch N(A) — tính toán: khai triển tích Ax</sub> |
| 12 | [Nullspace N(A) — meaning: ax as potential differences across edges](#node-q7hkwqh)<br><sub>Không gian hạch N(A) — ý nghĩa: ax là hiệu điện thế trên các cạnh</sub> |
| 13 | [Nullspace N(A) — physical meaning: node potentials and voltages](#node-7smqhde)<br><sub>Không gian hạch N(A) — ý nghĩa vật lý: điện thế nút và hiệu điện thế</sub> |
| 14 | [Nullspace N(A) — property: trivial zero solution](#node-6g1t13h)<br><sub>Không gian hạch N(A) — tính chất: nghiệm tầm thường bằng không</sub> |
| 15 | [Nullspace N(A) — basis: constant vectors and dimension 1](#node-q6kc865)<br><sub>Không gian hạch N(A) — cơ sở: các vector hằng số và số chiều bằng 1</sub> |
| 16 | [Nullspace N(A) — example: graph incidence matrix summary](#node-yx1tald)<br><sub>Không gian hạch N(A) — ví dụ: tóm tắt ma trận liên thuộc đồ thị</sub> |
| 17 | [Nullspace N(A) — application: grounding a node](#node-z9lau5h)<br><sub>Không gian hạch N(A) — ứng dụng: nối đất một nút</sub> |
| 18 | [Nullspace N(A) — rank: computing rank A = n - 1 = 3](#node-6w3cdka)<br><sub>Không gian hạch N(A) — hạng: tính hạng A = n - 1 = 3</sub> |
| | **Left nullspace, Kirchhoff's current law, and loops** · Không gian hạch trái, định luật Kirchhoff và vòng lặp |
| 19 | [Left nullspace N(Aᵀ) — dimension: dim N(Aᵀ) = m - r = 2](#node-xk4c9wi)<br><sub>Không gian hạch trái N(Aᵀ) — số chiều: dim N(Aᵀ) = m - r = 2</sub> |
| 20 | [Left nullspace N(Aᵀ) — method: finding the basis by elimination](#node-jo7yn12)<br><sub>Không gian hạch trái N(Aᵀ) — phương pháp: tìm cơ sở bằng phép khử</sub> |
| 21 | [Left nullspace N(Aᵀ) — physical law: ohm's law relating current and voltage](#node-skprjaa)<br><sub>Không gian hạch trái N(Aᵀ) — định luật vật lý: định luật Ohm liên hệ dòng và áp</sub> |
| 22 | [Left nullspace N(Aᵀ) — physical law: kirchhoff's current law Aᵀy = 0](#node-azy49wh)<br><sub>Không gian hạch trái N(Aᵀ) — định luật vật lý: định luật dòng Kirchhoff Aᵀy = 0</sub> |
| 23 | [Left nullspace N(Aᵀ) — meaning: current balance equation at node 1](#node-3nqiskq)<br><sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 1</sub> |
| 24 | [Left nullspace N(Aᵀ) — meaning: current balance equation at node 2](#node-azq8qzg)<br><sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 2</sub> |
| 25 | [Left nullspace N(Aᵀ) — meaning: current balance equation at node 3](#node-9e4d3nr)<br><sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 3</sub> |
| 26 | [Left nullspace N(Aᵀ) — meaning: current balance equation at node 4](#node-monsp9x)<br><sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 4</sub> |
| 27 | [Left nullspace N(Aᵀ) — method: finding basis vectors via graph loops](#node-gw5p6wb)<br><sub>Không gian hạch trái N(Aᵀ) — phương pháp: tìm các vector cơ sở qua vòng lặp đồ thị</sub> |
| 28 | [Left nullspace N(Aᵀ) — elimination: zero rows in echelon form](#node-5qjh8qt)<br><sub>Không gian hạch trái N(Aᵀ) — phép khử: các hàng bằng không trong dạng bậc thang</sub> |
| 29 | [Left nullspace N(Aᵀ) — basis: counting two independent loop currents](#node-378kryy)<br><sub>Không gian hạch trái N(Aᵀ) — cơ sở: xác định hai dòng vòng lặp độc lập</sub> |
| 30 | [Left nullspace N(Aᵀ) — basis: constructing two independent loop solutions](#node-4497kkv)<br><sub>Không gian hạch trái N(Aᵀ) — cơ sở: xây dựng hai nghiệm vòng lặp độc lập</sub> |
| 31 | [Left nullspace N(Aᵀ) — property: larger loops as linear combinations](#node-0xqk45g)<br><sub>Không gian hạch trái N(Aᵀ) — tính chất: vòng lặp lớn là tổ hợp tuyến tính</sub> |
| | **Trees, row space, and Euler's formula** · Cây, không gian dòng và công thức Euler |
| 32 | [Trees and Euler's formula — dimension: row space dimension equals 3](#node-e7n8l7p)<br><sub>Cây và công thức Euler — số chiều: số chiều không gian dòng bằng 3</sub> |
| 33 | [Trees and Euler's formula — independence: edge loops cause column dependence](#node-porsnqg)<br><sub>Cây và công thức Euler — tính độc lập: vòng lặp cạnh gây phụ thuộc tuyến tính</sub> |
| 34 | [Trees and Euler's formula — characterization: loopless edge sets are independent](#node-e4mbogb)<br><sub>Cây và công thức Euler — đặc trưng: tập cạnh không có vòng là độc lập</sub> |
| 35 | [Trees and Euler's formula — definition: trees as loopless connected graphs](#node-71c4eui)<br><sub>Cây và công thức Euler — định nghĩa: cây là đồ thị liên thông không có vòng</sub> |
| 36 | [Trees and Euler's formula — counting: relating loops to edges and nodes](#node-s7plvzp)<br><sub>Cây và công thức Euler — công thức: liên hệ số vòng với số cạnh và số nút</sub> |
| 37 | [Trees and Euler's formula — theorem: euler's formula from rank-nullity](#node-ujucby7)<br><sub>Cây và công thức Euler — định lý: công thức Euler từ định lý hạng-số vô hiệu</sub> |
| 38 | [Trees and Euler's formula — example: verifying Euler's formula on another graph](#node-vhcp7rr)<br><sub>Cây và công thức Euler — ví dụ: kiểm chứng công thức Euler trên đồ thị khác</sub> |
| | **Equilibrium equations AᵀCAx = f** · Phương trình cân bằng AᵀCAx = f |
| 39 | [Equilibrium equations — model: combining Ohm's and Kirchhoff's laws into AᵀCAx = f](#node-djxq3zt)<br><sub>Phương trình cân bằng — mô hình: kết hợp định luật Ohm và Kirchhoff thành AᵀCAx = f</sub> |

</details>

---

<a id="node-26mdg03"></a>

<br>

<a id="node-49th4cz"></a>

## Incidence matrix — overview: graphs and networks
<sub>Ma trận liên thuộc — tổng quan: đồ thị và mạng lưới</sub>

<p align="center"><kbd><img src="assets/evtkop53le7.png" width="80%"></kbd></p>

<br>

<a id="node-korjxys"></a>

### Incidence matrix — motivation: physical applications of graphs
<sub>Ma trận liên thuộc — động lực: ứng dụng vật lý của đồ thị</sub>

<p align="center"><kbd><img src="assets/217r3g38hj8.png" width="80%"></kbd></p>

> [!NOTE]
> mở đầu đại khái là gs nói rằng "hổm rày" khi ông **đưa ra
> các matrix**, thì đúng ra phải nói rằng **chúng không tự
> nhiên mà xuất hiện từ trong đầu của một ông thầy** nào đó,
> ý nói, nó **đều xuất phát từ các bài toán thực tế.**
>
>
>
> Ví dụ như **một nhà hóa học** nào đó đang giải quyết một vấn
> đề hóa học sẽ **dùng row reduction để làm việc với một
> matrix** giúp tính toán ra **kết quả của phương trình hóa học**
> (đại khái vậy)
>
>
>
> Và hôm nay gs sẽ nói đến **graph** - là **mô hình toán học ứng
> dụng** quan trọng nhất mà **phiên bản rời rạc** của nó là graph
>
>
>
> "most important model in applied math and the discrete
> version is a graph"

<br>

<a id="node-hq1hsst"></a>

#### Incidence matrix — definition: node and edge dimensions
<sub>Ma trận liên thuộc — định nghĩa: số chiều của nút và cạnh</sub>

<p align="center"><kbd><img src="assets/o4616h87jhr.png" width="80%"></kbd></p>

> [!NOTE]
> Như đã nói, **đằng sau một graph** **là một matrix**, ví dụ
> như cái này, có **4 nodes** - sẽ ứng với **4 cột** và **5 edges** -
> ứng với **5 hàng** (matrix [m,n] = [5,4])

<br>

<a id="node-q03skft"></a>

##### Incidence matrix — definition: assigning edge orientations
<sub>Ma trận liên thuộc — định nghĩa: gán hướng cho các cạnh</sub>

<p align="center"><kbd><img src="assets/qlt1d9k427o.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta cũng sẽ (một cách tùy ý - arbitrarily) **tạo nên các
> hướng** để đại ý là **quy định đi từ đâu đến đâu là dương**
> hay âm

<br>

<a id="node-9clftfv"></a>

###### Incidence matrix — definition: edge numbering
<sub>Ma trận liên thuộc — định nghĩa: đánh số các cạnh</sub>

<p align="center"><kbd><img src="assets/1gr2kgkroi.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta cũng **đánh số các edges**

<br>

<a id="node-mz1t07c"></a>

###### Incidence matrix — construction: row representation for edges
<sub>Ma trận liên thuộc — xây dựng: biểu diễn cạnh theo từng hàng</sub>

<p align="center"><kbd><img src="assets/r7w9o04y9e7.png" width="80%"></kbd></p>

> [!NOTE]
> từ đó ta định nghĩa ra matrix (gọi là **INCIDENCE matrix**) như
> sau:
>
>
>
> Như đã nói, **mỗi hàng là một edge**. **Mỗi cột là một node**
> Vậy thì **hàng 1** sẽ là về cái **edge 1**, trong đó ta **đi từ Node
> 1 đến Node 2**, và **không đụng gì tới node 3, 4.** Nên nó sẽ
> là [-1 1 0 0]
>
>
>
> [**-1** (rời node 1), **+1** (tới node 2), **0** (không liên quan gì
> node 3), 0 (không liên quan gì node 4)]

<br>

<a id="node-8pbirt7"></a>

###### Incidence matrix — property: linear dependence from a loop
<sub>Ma trận liên thuộc — tính chất: phụ thuộc tuyến tính từ một vòng lặp</sub>

<p align="center"><kbd><img src="assets/gvi3z299pom.png" width="80%"></kbd></p>

> [!NOTE]
> Hai row tiếp theo cũng tương tự và có thể hiểu tại sao lại
> vậy (nó sẽ ứng với edge 2, 3)
>
>
>
> Tại đây gs chỉ ra rằng, **3 edge này tạo nên một loop** (vòng
> lặp khép kín)
>
>
>
> Câu hỏi là, ta có thể nhìn nhận gì về 3 row này, **chúng có
> độc lập không?**
>
>
>
> Thử trả lời: Rõ ràng là **không**, vì có thể thấy **row 3 = row 1 + row 2**
>
>
>
> Gs: Correct. Thế thì điều này gợi ý rằng **loop sẽ biểu hiện
> một bộ các row / edge có tính chất linearly dependent.**

**🔗 See also:** [Trees and Euler's formula — characterization: loopless edge sets are independent](#node-e4mbogb)

<br>

<a id="node-3tldtoo"></a>

###### Incidence matrix — property: sparsity of incidence matrices
<sub>Ma trận liên thuộc — tính chất: độ thưa của ma trận liên thuộc</sub>

<p align="center"><kbd><img src="assets/4vp9wkerwnh.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì khi hoàn thành matrix này ta sẽ có thể đưa ra một số
> nhận định như:
>
>
>
> **Graph** càng lớn (**càng nhiều nodes, edges**) thì **matrix
> càng lớn**.
>
>
>
> Nhưng **mỗi row chỉ có 2 chỗ là khác 0**, vì như đã nói,
> **mỗi row thể hiện một edge**, và **edge chỉ đi từ một node
> đến một node**, nên sẽ **chỉ có hai vị trí khác 0** ở mỗi row.
>
>
>
> Và do đó matrix (m, n) với m row sẽ **chỉ có 2 × m vị trí khác
> 0**. Do đó nó **rất sparse** (thưa thớt)
>
>
>
> Tuy nhiên nó **phản ánh một cấu trúc nào đ**ó.

<br>

<a id="node-5bc80oe"></a>

###### Nullspace N(A) — definition: solving Ax = 0
<sub>Không gian hạch N(A) — định nghĩa: giải phương trình Ax = 0</sub>

<p align="center"><kbd><img src="assets/t4qu4xbn2zj.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi đầu tiên ta sẽ tìm hiểu **nullspace của A**.
>
>
>
> Thử trả lời: Thử lập luận, như đã biết, để tìm nullspace, tức **vector
> space chứa mọi solution của Ax = 0**. Đầu tiên A có 4 cột,
> nên **nullspace của A là subspace của R4**.
>
>
>
> Tiếp, để tìm nullspace, ta sẽ **xác định pivot cols/variable**
> của  A, cũng như **free cols/variable.**
>
>
>
> Từ đó, **với mỗi free variable** sẽ **tương ứng một special
> solution** đồng nghĩa **một vector trong basis của nullspace.**

<br>

<a id="node-kuon7b5"></a>

###### Nullspace N(A) — condition: nullspace when columns are independent
<sub>Không gian hạch N(A) — điều kiện: không gian hạch khi các cột độc lập</sub>

<p align="center"><kbd><img src="assets/piwjq37eyv.png" width="80%"></kbd></p>

> [!NOTE]
> Gs hỏi **sẽ như thế nào nếu các cols independent:**
>
>
>
> Thử trả lời: Tiếp nối lập luận trước, **nếu mọi cols đều
> independent**, thì tức là **chúng đều là pivots**, và do đó
> **không có free cols**. Dẫn đến **không có vector nào
> trong basis** ⇒ **nullspace chỉ chứa zero**, và mang ý
> nghĩa là **solution duy nhất của Ax=0 chính là x=0**

<br>

<a id="node-52mke2b"></a>

###### Nullspace N(A) — computation: expanding the product Ax
<sub>Không gian hạch N(A) — tính toán: khai triển tích Ax</sub>

<p align="center"><kbd><img src="assets/556imnbs6q.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ **đi tìm nullspace của A**, đầu tiên ta có thể **triển
> khai Ax** ra như vầy (nhớ lại matrix A nhân vector x sẽ
> là **linear combination của các A's columns** với **coeffs
> là các component của x**

<br>

<a id="node-q7hkwqh"></a>

###### Nullspace N(A) — meaning: ax as potential differences across edges
<sub>Không gian hạch N(A) — ý nghĩa: ax là hiệu điện thế trên các cạnh</sub>

<p align="center"><kbd><img src="assets/twadgeik2p.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói kết quả khi nhân A và x ta có một matrix (matrix 1
> cột, hay vector) trong đó giá trị của nó là **khác biệt giữa
> các nodes** (the differences across every edges).
>
>
>
> Có nghĩa là, tại **mỗi node sẽ có giá trị nào đó là x1,x2,..
> x4**. thì vector Ax sẽ mang giá trị là **các chênh lệch giá trị
> giữa các node**.
>
>
>
> Ví dụ phần tử đầu tiên sẽ là **chênh lệnh giá trị của node 2
> so với node 1 (x2-x1)**. Nguyên nhân cũng bởi hàng đầu
> tiên của A mô tả **edge giữa node 1 và node 2**

<br>

<a id="node-7smqhde"></a>

###### Nullspace N(A) — physical meaning: node potentials and voltages
<sub>Không gian hạch N(A) — ý nghĩa vật lý: điện thế nút và hiệu điện thế</sub>

<p align="center"><kbd><img src="assets/to3icr5lkw.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là **x** sẽ thể hiện những **ĐIỆN THẾ tại nodes**.
> (Có thể hiểu gs đang **mượn ngữ cảnh vật lí - điện** để
> nói về mô hình này cho dễ hiểu, potential = điện thế)
>
>
>
> Thế thì thông qua matrix A, ta có vector chứa các
> c**hênh lệch giá trị potential - chính là HIỆU ĐIỆN THẾ 
> của các cặp node.**

<br>

<a id="node-6g1t13h"></a>

###### Nullspace N(A) — property: trivial zero solution
<sub>Không gian hạch N(A) — tính chất: nghiệm tầm thường bằng không</sub>

<p align="center"><kbd><img src="assets/hyyayjcufpo.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi là: **Khi nào thì mọi chênh lệch giữa các potential
> đều = 0**.
>
>
>
> Thì đương nhiên là **khi mọi phần tử của vector x đều
> bằng 0** (x1,x2...x4 đều bằng 0) thì mọi chênh lệch cũng
> bằng 0.
>
>
>
> Cũng có nghĩa là đang nói đến một việc mà ta đã biết:
> **Nullspace là một vector space, nên luôn chứa zero**.
> Cũng vì vậy **zero luôn là một solution của Ax=0**. Thì cái
> này không có gì đáng nói.

<br>

<a id="node-q6kc865"></a>

###### Nullspace N(A) — basis: constant vectors and dimension 1
<sub>Không gian hạch N(A) — cơ sở: các vector hằng số và số chiều bằng 1</sub>

<p align="center"><kbd><img src="assets/hyun6tf9sc.png" width="80%"></kbd></p>

> [!NOTE]
> **Một solution khác** có thể lấy là (1, 1, 1, 1). Và nó **cũng tạo một basis** luôn, để **scale nó c với c sẽ cho ra một solution**
>
>
>
> **Tại sao nói (1, 1, 1, 1) tạo một basis?**
>
>
>
> Thông thường **khi xét nullspace của A**, tức solution của Ax = 0, ta phải **tìm các pivot columns**, cũng các **independent cols** và **suy ra các free cols**.
>
>
>
> Để rồi **mỗi free cols sẽ ứng với một special solution**, cũng chính là **ứng với một vector trong basis**. Hay nói cách khác, **tìm ra các free cols sẽ cho ta một basis của nullspace.**
>
>
>
> Và để xác định đâu là pivots columns, thì ta sẽ dùng row elimination để đưa A về row echelon form.
>
>
>
> Tuy nhiên **trong trường hợp** này với incidence matrix A, **có thế thấy Ax = 0 khi mọi phần tử của x đều bằng nhau**bởi vì Ax = &lt;x2-x1, x3-x2, ....&gt; thì để Ax = 0 thì ta suy ra x1 = x2 = ...x4. Do đó chỉ cần các component của x bằng nhau thì nó sẽ là solution. Hay nói cách tổng quát:
>
>
>
> Hay x = **c**\*\[1, 1, 1, 1\].
>
>
>
> Từ đó **có thể kết luận \[1, 1, 1, 1\] là một basis**, và **dimension của N(A) là 1.**

<br>

<a id="node-yx1tald"></a>

###### Nullspace N(A) — example: graph incidence matrix summary
<sub>Không gian hạch N(A) — ví dụ: tóm tắt ma trận liên thuộc đồ thị</sub>

<p align="center"><kbd><img src="assets/mdccvzlqsm.png" width="80%"></kbd></p>

<br>

<a id="node-z9lau5h"></a>

###### Nullspace N(A) — application: grounding a node
<sub>Không gian hạch N(A) — ứng dụng: nối đất một nút</sub>

<p align="center"><kbd><img src="assets/kpl4a8vw3u9.png" width="80%"></kbd></p>

> [!NOTE]
> Xong gs nói một hồi không hiểu nhưng ý tưởng quan trọng
> đại khái là **bằng cách set giá trị cho một node** trong hệ
> thống này **ta sẽ tính được đám còn lại**. Ví dụ cho x4 = 0

<br>

<a id="node-6w3cdka"></a>

###### Nullspace N(A) — rank: computing rank A = n - 1 = 3
<sub>Không gian hạch N(A) — hạng: tính hạng A = n - 1 = 3</sub>

<p align="center"><kbd><img src="assets/kpjxuap3ar.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs hỏi **rank A** bằng mấy:
>
>
>
> **⇒ 3**, vì đã nói **dim của nullspace N(A) là 1**. Bữa trước đã biết (**rank / dim cols space C(A) / dim row space C(Aᵀ))** dims của nullspace N(A) = số cột n
>
>
>
> Nên dimension của cols space hay rank = 4 - 1 = 3.
>
>
>
> Cũng có thể lập luận vì có **dim nullspace N(A) = 1**, nên Ax = 0, **có 1 special solution**, đồng nghĩa **có 3 pivots** -&gt; **3 linearly independent cols** -&gt; **basis của cols space có 3 vector -&gt; dim của columns space = 3 -&gt; rank = 3**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc mối liên hệ giữa chiều của không gian hạt nhân (nullspace) và hạng của ma trận thông qua định lý Rank-Nullity.
>
> **🟡 Minor issues**
>
> **1.** *"(rank / dim cols space C(A) / dim row space C(Aᵀ)) dims của nullspace N(A) = số cột n"*
>
> Bị thiếu dấu cộng (+) trong công thức của định lý Rank-Nullity: rank(A) + dim(N(A)) = n (số cột).
>
>
> **✓ Strengths**
> - Hiểu rõ bản chất định lý Rank-Nullity để suy ra rank = 4 - 1 = 3.
> - Liên hệ mạch lạc giữa số nghiệm đặc biệt (special solutions), số pivot và số cột độc lập tuyến tính tạo nên cơ sở của column space.
>
> **💡 Deeper notes**
> - Trong lý thuyết đồ thị biểu diễn qua ma trận liên thuộc (incidence matrix), dim(N(A)) = số thành phần liên thông của đồ thị (ở đây đồ thị liên thông nên dim = 1), từ đó rank của ma trận liên thuộc luôn bằng n - c (với n là số đỉnh/cột và c là số thành phần liên thông).

**🔗 See also:** [Dimensions of subspaces — dimension formula dim C(Aᵀ) + dim N(A) = n](./lecture_10_the_four_fundamental_subspaces.md#node-bsozk2k) · [Trees and Euler's formula — dimension: row space dimension equals 3](#node-e7n8l7p)

<br>

<a id="node-xk4c9wi"></a>

###### Left nullspace N(Aᵀ) — dimension: dim N(Aᵀ) = m - r = 2
<sub>Không gian hạch trái N(Aᵀ) — số chiều: dim N(Aᵀ) = m - r = 2</sub>

<p align="center"><kbd><img src="assets/hlhxedlasi4.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, **giờ xét Aᵀ**, nullspace của Aᵀ là gì (basis, dim)
>
>
>
> Thử lập luận: Ta biết **A có rank 3**, vậy **Aᵀ cũng có rank 3**. Vì sao? Vì với matrix A thì **số linear independent columns** (dim của cols space) cũng **chính là bằng số linear independent rows** (dim của row space).
>
>
>
> Hay nói cách khác, **dimension của cols space = dimension của row space = rank**.
>
>
>
> Các **vector trong basis của row space của A**, khi transpose **đương nhiên cũng là tạo một basis của Aᵀ**
>
>
>
> Do đó **basis của column space của Aᵀ** cũng có **số vector bằng số vector trong basis của row space của A**-&gt; **dimension của column space Aᵀ = rank A = 3**
>
>
>
> Và từ đó **Aᵀ sẽ có 3 pivots / independent cols**, nên **đồng nghĩa với 5-3 = 2 free cols**. -&gt; 2 special solution -&gt; **Basis của nullspace của Aᵀ = 2 -&gt; dim của N(Aᵀ) = 2**
>
>
>
> ====
>
>
>
> Có thể giải thích ngắn hơn: Ta biết định lý **Rank-Nullity** nói rằng với **matrix A \[m,n\] thì C(A) và N(Aᵀ) đều là subspace của Rm** (có m rows nên columns có m components, cũng là cần m coefficients để combine m rows để cho ra 0 (ý nói Aᵀy = 0). Và **cùng với nhau chúng sẽ cover Rm**: dim C(A) + dim N(Aᵀ) = m từ đó dim N(Aᵀ) = m - dim C(A) = m - r = 5 - 3 = 2

**🔗 See also:** [Dimensions of subspaces — row space C(Aᵀ) has dimension r](./lecture_10_the_four_fundamental_subspaces.md#node-z9zvfsz)

<br>

<a id="node-jo7yn12"></a>

###### Left nullspace N(Aᵀ) — method: finding the basis by elimination
<sub>Không gian hạch trái N(Aᵀ) — phương pháp: tìm cơ sở bằng phép khử</sub>

<p align="center"><kbd><img src="assets/gx33v9k7cr4.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Chính xác. Thế còn **basis của N(Aᵀ)?**
>
>
>
> Lập luận: Để tìm basis của nullspace thì ta có thể **tìm
> 2 special solution của Aᵀy=0**. Muốn vậy **theo cách
> thông thường**, ta sẽ **đưa Aᵀ về row echelon**, và **xác
> định 3 pivots columns**, từ đó **xác định 2 free columns** →
> đó sẽ là một basis.

<br>

<a id="node-skprjaa"></a>

###### Left nullspace N(Aᵀ) — physical law: ohm's law relating current and voltage
<sub>Không gian hạch trái N(Aᵀ) — định luật vật lý: định luật Ohm liên hệ dòng và áp</sub>

<p align="center"><kbd><img src="assets/mr5kop7tzfa.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là, gs cho biết **quan hệ giữa các hiệu điện thế
> (potentials differences)** và **các CƯỜNG ĐỘ DÒNG ĐIỆN
> (CURRENT)** trong các edges (đặt là y1, y2, ...y5) sẽ được
> phát biểu qua **ĐỊNH LUẬT OHM**:
>
>
>
> Cường độ dòng điện (Current) sẽ bằng hiệu điện thế
> (potential difference) nhân với một con số nào đó, và con
> số đó chính là ĐỘ DẪN ĐIỆN (CONDUCTANCE)
> (=1/RESISTANCE (điện trở))
>
>
>
> Tóm lại, đại khái là **sự thay đổi đối với potentials** **tạo ra
> current** và quan hệ đó phụ thuộc bởi **conductance** thông
> qua định luật Ohm,

<br>

<a id="node-azy49wh"></a>

###### Left nullspace N(Aᵀ) — physical law: kirchhoff's current law Aᵀy = 0
<sub>Không gian hạch trái N(Aᵀ) — định luật vật lý: định luật dòng Kirchhoff Aᵀy = 0</sub>

<p align="center"><kbd><img src="assets/k1zfzgc0r9i.png" width="80%"></kbd></p>

> [!NOTE]
> Và phương trình **Aᵀy = 0** liên quan đến một
> định luật có tên là **Kirchoff's Current Law**

<br>

<a id="node-3nqiskq"></a>

###### Left nullspace N(Aᵀ) — meaning: current balance equation at node 1
<sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 1</sub>

<p align="center"><kbd><img src="assets/z4y1k8g0fv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/dycpd6g73sh.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, triển khai Aᵀy = 0 ra (nhân y vô, để ta có equation
> thứ nhất của Aᵀy = 0 là - y1 - y3 - y4 = 0
>
>
>
> nhìn vào Graph (gs vẽ lại ở đây cho dễ nhìn) the equation
> này sẽ biểu thị định luật Kirchoff's CL rằng: **Tổng các flow
> vào hay ra khỏi một node phải bằng 0
>
>
>
> Vậy thì equation 1 là nói về node 1: tổng các current
> liên quan đến (vào hay ra) node 1 = 0**
>
>
>
> Ta có thể hiểu là bởi hàng 1 của A như đã thấy lúc nãy
> là [-1 1 0 0] mang ý nghĩa thể hiện một edge giữa node 1 và
> 2, với mũi tên đi ra node 1 và đi vào node 2. Tương tự 
> hàng 3 của A là [-1 0 1 0] thể hiện một edge giữa node 1 và
> 3, mũi tên đi ra node 1, đi vào node 3. Tương tự vậy. 
>
>
>
> Thì ý chính là, CỘT 1 CỦA A, chính là thể hiện các CHIỀU 
> / SỰ KIỆN ĐI RA HOẶC VÀO NODE 1. Nên khi nhân với y
> để có Aᵀy thì
>
>
>
> Equation HÀNG 1 CỦA Aᵀ (CHÍNH LÀ CỘT 1 CỦA A) 
> DOT PRODUCT VỚI VECTOR Y  = 0 sẽ thể hiện rằng
> TỔNG CURRENT ĐI RA / VÀO NODE 1 SẼ BẰNG 0

<br>

<a id="node-azq8qzg"></a>

###### Left nullspace N(Aᵀ) — meaning: current balance equation at node 2
<sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 2</sub>

<p align="center"><kbd><img src="assets/8eurquwwqba.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp equation thứ 2 (của Aᵀy = 0) là y1-y2 = 0, cho
> biết **tổng hai flow (current) liên quan đến node 2 phải
> bằng 0** → dòng đi vào (y1) bằng dòng đi ra (y2)

<br>

<a id="node-9e4d3nr"></a>

###### Left nullspace N(Aᵀ) — meaning: current balance equation at node 3
<sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 3</sub>

<p align="center"><kbd><img src="assets/j7snvkw7qck.png" width="80%"></kbd></p>

> [!NOTE]
> tương tự equation 3: tổng các
> node vào hay ra node 3 = 0

<br>

<a id="node-monsp9x"></a>

###### Left nullspace N(Aᵀ) — meaning: current balance equation at node 4
<sub>Không gian hạch trái N(Aᵀ) — ý nghĩa: phương trình cân bằng dòng tại nút 4</sub>

<p align="center"><kbd><img src="assets/qlfqli7oc9o.png" width="80%"></kbd></p>

> [!NOTE]
> tương tự với node 4. Gs nói rằng charge does not
> accumulate at the node, it flow around - có thể hiểu ý gs là
> dòng điện nó **không tụ tại một chỗ, mà chạy vòng vòng**

<br>

<a id="node-gw5p6wb"></a>

###### Left nullspace N(Aᵀ) — method: finding basis vectors via graph loops
<sub>Không gian hạch trái N(Aᵀ) — phương pháp: tìm các vector cơ sở qua vòng lặp đồ thị</sub>

<p align="center"><kbd><img src="assets/o9s3arlqt2.png" width="80%"></kbd></p>

> [!NOTE]
> gs: Giờ ta sẽ **quay lại linear algebra** để trả lời câu hỏi: y giúp solve equation system này là gì hay solution của Aᵀy = 0 cũng là hỏi về left nullspace N(Aᵀ)?
>
>
>
> gs cho rằng ta đã biết cách tìm y, cũng chính là tìm nullspace của Aᵀ, bằng cách dùng elimination đưa Aᵀ về echelon form U hay reduced echelon form R. Để rồi xác định các pivot cols, từ đó xác định các free cols, và ứng với mỗi free cols sẽ là một special solution, và các special solutions sẽ tạo một basis của nullspace of Aᵀ -&gt; từ đó cho ta các solutions của Aᵀy = 0 (là các linear combination của các vector trong basis)
>
>
>
> Có điều, bây giờ gs đề nghị xác định basis của nullspace of Aᵀ **không cần dùng elimination**, mà **dựa vào Graph.**

<br>

<a id="node-5qjh8qt"></a>

###### Left nullspace N(Aᵀ) — elimination: zero rows in echelon form
<sub>Không gian hạch trái N(Aᵀ) — phép khử: các hàng bằng không trong dạng bậc thang</sub>

<p align="center"><kbd><img src="assets/jn4odj9jsq.png" width="80%"></kbd></p>

> [!NOTE]
> Gs hỏi, giả sử ta làm elimination trên Aᵀ thì cái hàng cuối nó
> thành ra cái gì?
>
>
>
> Thử trả lời: Zero. Lí do là vì: Ta đã lí luận ở trên để kết luận
> dimension của nullspace của Aᵀ là 2. Thế thì, như đã biết,
> dimension của column space of A sẽ là số pivot cols,
> dimension của nullspace of A, là số free cols, nên **tổng dim
> C(Aᵀ) + dim N(Aᵀ) sẽ là số cols = 5**. Vậy ta có dimension
> của cols space of A là 5 - 2 =
> 3.
>
>
>
> Rồi, mà **dimension của cols space** và **dimension row
> space** là **bằng nhau và bằng rank**, nên dimension của
> row space of Aᵀ cũng là bằng 3.
>
>
>
> Vậy có nghĩa là basis của row space of Aᵀ có 3 vector, hay
> Aᵀ có 3 linear independence row. Vậy thì cái **hàng cuối,
> sau khi thực hiện elimination sẽ thành 0**. (trong quá trình
> elimination, nên nhớ là sẽ **có các bước row - exchange**, nên
> dù thế nào thì row cuối cùng thành 0)

**🔗 See also:** [Trees and Euler's formula — counting: relating loops to edges and nodes](#node-s7plvzp)

<br>

<a id="node-378kryy"></a>

###### Left nullspace N(Aᵀ) — basis: counting two independent loop currents
<sub>Không gian hạch trái N(Aᵀ) — cơ sở: xác định hai dòng vòng lặp độc lập</sub>

<p align="center"><kbd><img src="assets/zqwzq21osop.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Rồi, đúng. Elimination sẽ cho biết hết những chuyện
> đó. Nhưng giờ ta **muốn dựa vào Graph để tìm basis của
> nullspace of Aᵀ**
>
>
>
> Ta sẽ tìm basis của nullspace of Aᵀ N(Aᵀ), đầu tiên gs hỏi
> **có bao nhiêu vector trong basis của N(Aᵀ)**
>
>
>
> Thử trả lời: Như đã rồi, ta đã biết dim N(Aᵀ) = 2, nên basis của
> nó có 2 vector.

<br>

<a id="node-4497kkv"></a>

###### Left nullspace N(Aᵀ) — basis: constructing two independent loop solutions
<sub>Không gian hạch trái N(Aᵀ) — cơ sở: xây dựng hai nghiệm vòng lặp độc lập</sub>

<p align="center"><kbd><img src="assets/m3wigw5xml.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Đúng vậy, ta cần tìm 2 vector. Thế thì, ta có thể chọn 2
> vector.
>
>
>
> Gs chọn y1 = 1, thì vì node 2 quy định y1=y2 nên ta có y2 =
> 1.
>
>
>
> Tiếp gs cho rằng có thể **chọn y3 = -1** để **tạo nên một loop
> giữa node 1,2,3**. Khi đó thế vô ta sẽ tính ra y4 = 0, y5 = 0.
> Để được một solution.
>
>
>
> Tương tự, ta có thể cho loop thứ hai giữa node 1,3,4 để có
> y3 = 1, y4 = -1, y5 = 1. Thế vào ta sẽ có y1,y2 = 0. Để rồi có
> solution thứ 2.
>
>
>
> Và **hai vector** trong **basis của N(Aᵀ) sẽ ứng với hai
> loop**

**🔗 See also:** [Trees and Euler's formula — counting: relating loops to edges and nodes](#node-s7plvzp)

<br>

<a id="node-0xqk45g"></a>

###### Left nullspace N(Aᵀ) — property: larger loops as linear combinations
<sub>Không gian hạch trái N(Aᵀ) — tính chất: vòng lặp lớn là tổ hợp tuyến tính</sub>

<p align="center"><kbd><img src="assets/4ns6r3f5efn.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs nói rằng, ta có thể chọn một loop bự hơn giữa node
> 1,2,3,4. Khi đó y1=1, y2=1, y3=0, y4=-1, y5=1.
>
>
>
> Tuy nhiên có thể thấy solution đó, chỉ là tổng của hai solution
> ban đầu. Và ý nghĩa trên graph đó là khi ta nhập hai loop
> nhỏ thành loop lớn thì current của edge 3 tức y3 sẽ bị khử
> để thành 0.

<br>

<a id="node-e7n8l7p"></a>

###### Trees and Euler's formula — dimension: row space dimension equals 3
<sub>Cây và công thức Euler — số chiều: số chiều không gian dòng bằng 3</sub>

<p align="center"><kbd><img src="assets/lgdrkldkls.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp, gs: rowspace of A: dimension bao nhiêu? 
>
>
>
> Thử trả lời: 3, vì đã nói hồi nãy, rank A = 3, hay dim của colums
> space  = 3. Mà bài trước ta đã biết dim của cols space
> bằng dim row space, vì một matrix có bao nhiêu pivot
> cols cũng là bấy nhiêu pivot rows.
>
>
>
> Do đó dim của rowspace of A là 3.

**🔗 See also:** [Nullspace N(A) — rank: computing rank A = n - 1 = 3](#node-6w3cdka)

<br>

<a id="node-porsnqg"></a>

###### Trees and Euler's formula — independence: edge loops cause column dependence
<sub>Cây và công thức Euler — tính độc lập: vòng lặp cạnh gây phụ thuộc tuyến tính</sub>

<p align="center"><kbd><img src="assets/2g2vqugc6kd.png" width="80%"></kbd></p>

> [!NOTE]
> Ok, chính xác, vậy thì đó cũng là dimension của cols
> space của Aᵀ = 3
>
>
>
> Thế thì gs hỏi rằng col 1,2,3 có phải là basis không. Dễ
> thấy là 0, vì chúng không independent.
>
>
>
> Gs nói thêm rằng **chúng không independent là vì chúng
> tạo thành một loop.**
>
>
>
> Và sự thật là col 1, 2, 4 mới là independent cols

<br>

<a id="node-e4mbogb"></a>

###### Trees and Euler's formula — characterization: loopless edge sets are independent
<sub>Cây và công thức Euler — đặc trưng: tập cạnh không có vòng là độc lập</sub>

<p align="center"><kbd><img src="assets/z9ebgb13kz.png" width="80%"></kbd></p>

> [!NOTE]
> và những **independent** cols là những columns mà **ứng
> với các cạnh (edge) của graph mà không tạo loop.** 
>
>
>
> Vì như hồi đầu mình đã nhận định, **một loop sẽ tạo một
> bộ dependence nhau.**
>
>
>
> Do đó có thể kết luận một bộ vector độc lập thì sẽ ứng
> với một bộ các cạnh không tạo loop. Thế thì với graph có
> 4 nodes như đang xét thì nếu xét cả 4 cạnh y1,2,4,5 thì nó
> sẽ làm thành một loop. Nhưng {y1, y3, y4} hoặc {y2, y5,
> y4} thì không tạo loop nên chúng sẽ độc lập.
>
>
>
> Vậy **số edge tạo một bộ độc lập từ một graph có #nodes
> sẽ là #nodes - 1**

**🔗 See also:** [Incidence matrix — property: linear dependence from a loop](#node-8pbirt7)

<br>

<a id="node-71c4eui"></a>

###### Trees and Euler's formula — definition: trees as loopless connected graphs
<sub>Cây và công thức Euler — định nghĩa: cây là đồ thị liên thông không có vòng</sub>

<p align="center"><kbd><img src="assets/xmap56uwnw.png" width="80%"></kbd></p>

> [!NOTE]
> và gs cho biết **một graph mà không tạo
> thành loop** thì sẽ gọi là **TREE**

<br>

<a id="node-s7plvzp"></a>

###### Trees and Euler's formula — counting: relating loops to edges and nodes
<sub>Cây và công thức Euler — công thức: liên hệ số vòng với số cạnh và số nút</sub>

<p align="center"><kbd><img src="assets/krkt24d20wn.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì từ đây, từ dim N(Aᵀ) = m - r mà mình đã nhận
> định ta sẽ có:
>
>
>
> Hồi nãy ta nhận định: **dimension của nullspace of Aᵀ
> chính là số loop = 2**
>
>
>
> **m, là số hàng của A - ứng với số edge =** 5
>
>
>
> Còn **rank**, chính là số cols độc lập của A cũng là số hàng
> độc lập của A, nó **chính là số node - 1**. Vì sao? Vì như
> vừa nói, một **các edge độc lập khi nó không tạo thành 
> một loop**. Thế thì **nó sẽ là số node trừ 1**, vì nếu 4 node,
> thì ta sẽ có 4 edge tạo thành một loop, 5 điểm thì có 5
> edge thành một loop, do đó trừ 1 để thành ra một bộ 
> các edge không tạo loop.

**🔗 See also:** [Left nullspace N(Aᵀ) — elimination: zero rows in echelon form](#node-5qjh8qt) · [Left nullspace N(Aᵀ) — basis: constructing two independent loop solutions](#node-4497kkv)

<br>

<a id="node-ujucby7"></a>

###### Trees and Euler's formula — theorem: euler's formula from rank-nullity
<sub>Cây và công thức Euler — định lý: công thức Euler từ định lý hạng-số vô hiệu</sub>

<p align="center"><kbd><img src="assets/e94b2515cd.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó ta có:
>
>
>
> Dựa theo Rank-Nullity ta đã biết C(A) và N(Aᵀ) đều là subspace
> của Rm và cùng nhau cover Rm.
>
>
>
> m (số hàng, dim của Rm) = r (rank, dim C(A)) + m - r (dim N(Aᵀ)
>
>
>
> Thì như đã nói vừa rồi: 
>
>
>
> m là **số edge**, 
>
>
>
> r là edge độc lập = **số node - 1**
>
>
>
> m - r là dim của N(Aᵀ) và là **số loop**
>
>
>
> Vậy #Số edge = #Số node - 1 + #số loop 
>
>
>
> ⇔ **#Số loop = #Số edge - (#Số node - 1)**
>
>
>
> Và đó chính là **công thức Euler**

<br>

<a id="node-vhcp7rr"></a>

###### Trees and Euler's formula — example: verifying Euler's formula on another graph
<sub>Cây và công thức Euler — ví dụ: kiểm chứng công thức Euler trên đồ thị khác</sub>

<p align="center"><kbd><img src="assets/01pfmrt6isft.png" width="80%"></kbd></p>

> [!NOTE]
> gs lấy ví dụ một graph khác cho
> thấy công thức đúng

<br>

<a id="node-djxq3zt"></a>

###### Equilibrium equations — model: combining Ohm's and Kirchhoff's laws into AᵀCAx = f
<sub>Phương trình cân bằng — mô hình: kết hợp định luật Ohm và Kirchhoff thành AᵀCAx = f</sub>

<p align="center"><kbd><img src="assets/co6rzorqog5.png" width="80%"></kbd></p>

> [!NOTE]
> Mang ý nghĩa từ x là các điện thế tại các node (potential)
> qua matrix A là matrix biểu diễn các edge, ta có e = Ax là
> hiệu điện thế giữa các node.
>
>
>
> Hiệu điện thế nhân với C là tính dẫn điện sẽ cho ra y là
> cường độ dòng điện (current): **y = Ce = CAx**
>
>
>
> Và **(Aᵀ)y = 0** như đã biết, thể hiện luật Kirchhoff: tổng các
> (cường độ) dòng ra / vào một node = 0
>
>
>
> Thế thì gom lại 3 equation ta sẽ có:
>
>
>
> (Aᵀ)y = **(Aᵀ)CAx = 0**
>
>
>
> Và giả sử ta đưa vào "sơ đồ mạch điện" nguồn điện 
> current source như pin chẳng hạn, thì (Aᵀ)Y = f
>
>
>
> Ta sẽ có (Aᵀ)CAx = f

<br>

