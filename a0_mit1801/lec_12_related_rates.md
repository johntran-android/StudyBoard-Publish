# Lec 12: Related Rates

📊 **Progress:** `24` Notes | `25` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**25 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Example: maximizing area of two squares from a wire** · Ví dụ: tối đa hóa diện tích hai hình vuông từ một sợi dây |
| 1 | [Two squares problem — problem statement](#node-wffqdh2)<br><sub>Bài toán hai hình vuông — đề bài</sub> |
| 2 | [Two squares problem — area formulation](#node-m3py0c0)<br><sub>Bài toán hai hình vuông — thiết lập hàm diện tích</sub> |
| 3 | [Two squares problem — critical point calculation](#node-e7v0b9f)<br><sub>Bài toán hai hình vuông — tìm điểm tới hạn</sub> |
| 4 | [Two squares problem — evaluation at critical point](#node-40pwssr)<br><sub>Bài toán hai hình vuông — tính giá trị tại điểm tới hạn</sub> |
| 5 | [Two squares problem — endpoint evaluation](#node-q9881mh)<br><sub>Bài toán hai hình vuông — kiểm tra giá trị tại mút</sub> |
| 6 | [Two squares problem — graph analysis](#node-x36gm6n)<br><sub>Bài toán hai hình vuông — phân tích đồ thị</sub> |
| 7 | [Two squares problem — identifying maximum and minimum](#node-gzcfznb)<br><sub>Bài toán hai hình vuông — xác định giá trị lớn nhất và nhỏ nhất</sub> |
| 8 | [Two squares problem — interpretation as a trick question](#node-mp7nbjp)<br><sub>Bài toán hai hình vuông — ý nghĩa câu hỏi bẫy</sub> |
| | **Example: open box with minimal surface area** · Ví dụ: hộp không nắp có diện tích bề mặt nhỏ nhất |
| 9 | [Open box problem — problem statement](#node-izi5tlw)<br><sub>Bài toán chiếc hộp không nắp — đề bài</sub> |
| 10 | [Open box problem — setup and constraint](#node-hhza6ep)<br><sub>Bài toán chiếc hộp không nắp — thiết lập biến và ràng buộc</sub> |
| 11 | [Open box problem — objective function](#node-0on2066)<br><sub>Bài toán chiếc hộp không nắp — hàm mục tiêu</sub> |
| 12 | [Open box problem — critical point](#node-65losu6)<br><sub>Bài toán chiếc hộp không nắp — tìm điểm tới hạn</sub> |
| 13 | [Open box problem — domain of base length](#node-ytf8au1)<br><sub>Bài toán chiếc hộp không nắp — miền xác định của cạnh đáy</sub> |
| 14 | [Open box problem — limit as base approaches zero](#node-iks4mci)<br><sub>Bài toán chiếc hộp không nắp — giới hạn khi đáy dần về 0</sub> |
| 15 | [Open box problem — limit as base approaches infinity](#node-okt9qi7)<br><sub>Bài toán chiếc hộp không nắp — giới hạn khi đáy tiến ra vô cùng</sub> |
| 16 | [Open box problem — confirming global minimum](#node-fi5tq76)<br><sub>Bài toán chiếc hộp không nắp — kết luận cực tiểu toàn cục</sub> |
| 17 | [Open box problem — second derivative test](#node-hqxu7dm)<br><sub>Bài toán chiếc hộp không nắp — kiểm tra bằng đạo hàm cấp hai</sub> |
| 18 | [Open box problem — optimal dimensions and area](#node-d8fscy1)<br><sub>Bài toán chiếc hộp không nắp — kích thước và diện tích tối ưu</sub> |
| 19 | [Open box problem — dimensionless ratio](#node-u0rfsa2)<br><sub>Bài toán chiếc hộp không nắp — tỉ số không thứ nguyên</sub> |
| 20 | [Open box problem — extension to non-square base](#node-q14kyzi)<br><sub>Bài toán chiếc hộp không nắp — mở rộng đáy không vuông</sub> |
| | **Implicit differentiation approach to optimization** · Phương pháp đạo hàm hàm ẩn trong tối ưu hóa |
| 21 | [Implicit method — differentiating constraint and area](#node-yf8xb26)<br><sub>Phương pháp hàm ẩn — đạo hàm ràng buộc và diện tích</sub> |
| 22 | [Implicit method — finding critical condition](#node-140hqi3)<br><sub>Phương pháp hàm ẩn — tìm điều kiện điểm tới hạn</sub> |
| 23 | [Implicit method — optimal ratio result](#node-g7xjh38)<br><sub>Phương pháp hàm ẩn — kết quả tỉ số tối ưu</sub> |
| 24 | [Implicit method — advantages and limitations](#node-5n6pyfo)<br><sub>Phương pháp hàm ẩn — ưu điểm và hạn chế</sub> |
| | **Introduction to related rates** · Mở đầu về tốc độ liên hệ |
| 25 | [Related rates — introduction](#node-zzeqaga)<br><sub>Tốc độ liên hệ — mở đầu</sub> |

---

<a id="node-t7m2mwt"></a>

<br>

<a id="node-wffqdh2"></a>

## Two squares problem — problem statement
<sub>Bài toán hai hình vuông — đề bài</sub>

<p align="center"><kbd><img src="assets/azm9vgnmysw.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ tiếp tục với Max / Min. Bài toán là, cho đoạn dây chiều dài
> 1. Cắt thành 2 phần, làm thành 2 hình vuông. Câu hỏi là tìm
> diện tích lớn nhất có thể tạo ra được bởi hai hình vuông đó.

<br>

<a id="node-m3py0c0"></a>

### Two squares problem — area formulation
<sub>Bài toán hai hình vuông — thiết lập hàm diện tích</sub>

<p align="center"><kbd><img src="assets/rln79v138w.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gọi hai đoạn là x, và 1-x, ta sẽ thiết lập diện tích của
> hai hình vuông như sau A = (x/4)^2 + [(1-x)/4]^2

<br>

<a id="node-e7v0b9f"></a>

#### Two squares problem — critical point calculation
<sub>Bài toán hai hình vuông — tìm điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/k2jo5itywq.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, solve A' = 0 ta có
> x=1/2 là critical point.

<br>

<a id="node-40pwssr"></a>

##### Two squares problem — evaluation at critical point
<sub>Bài toán hai hình vuông — tính giá trị tại điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/wsw55z3oaw.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó thế vào ta có critical point value là 1/32. Tuy nhiên gs cho rằng
> ta chưa xong, vì như đã nói, ta còn cần phải check các endpoint cũng
> như discontinuity point
>
>
>
> (vài suy nghĩ, đương nhiên từ 1802 ta biết critical point không chắc là
> max, min thậm chí có thể là critical point nữa. Muốn biết ta sẽ phải
> check bằng second derivative test. Thì đối với hàm đơn biến ở lớp này
> chắc gs cũng sẽ nói)

<br>

<a id="node-q9881mh"></a>

###### Two squares problem — endpoint evaluation
<sub>Bài toán hai hình vuông — kiểm tra giá trị tại mút</sub>

<p align="center"><kbd><img src="assets/30eap8kc7yo.png" width="80%"></kbd></p>

> [!NOTE]
> Bằng cách check thêm giá trị hàm A tại các endpoint, ta thấy:
>
>
>
> A(0+) = 1/16 và A(1-) = 1/16 cho thấy thật ra critical point có thể là
> minimum chứ không phải maximum của Area mà ta đang muốn

<br>

<a id="node-x36gm6n"></a>

###### Two squares problem — graph analysis
<sub>Bài toán hai hình vuông — phân tích đồ thị</sub>

<p align="center"><kbd><img src="assets/8btqkp9zw0i.png" width="80%"></kbd></p>

<br>

<a id="node-gzcfznb"></a>

###### Two squares problem — identifying maximum and minimum
<sub>Bài toán hai hình vuông — xác định giá trị lớn nhất và nhỏ nhất</sub>

<p align="center"><kbd><img src="assets/4exfz4gicof.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy maximum của A là 1/16, và minimum value là 1/32.
> Và gs lưu ý rằng, x=1/2 là nơi mà minimum achieved (nơi
> function đạt minimum value), nên hỏi minimum ở đâu thì trả
> lời là tại 1/2 nhưng minimum value bằng bao nhiêu thì đương
> nhiên phải là 1/16

<br>

<a id="node-mp7nbjp"></a>

###### Two squares problem — interpretation as a trick question
<sub>Bài toán hai hình vuông — ý nghĩa câu hỏi bẫy</sub>

<p align="center"><kbd><img src="assets/oyx2j2eo0bl.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, gs cho rằng câu hỏi đặt ra khi hỏi diện tích lớn nhất
> enclosed, là một trick question (tạm hiểu là câu hỏi cũng không
> dễ trả lời) và theo ông ta sẽ trả lời là 1/16, dù rằng đây đương
> nhiên là giá trị tại limit
>
>
>
> (1/16 là limit của A(x) khi x->0+ hoặc x->1-)

<br>

<a id="node-izi5tlw"></a>

###### Open box problem — problem statement
<sub>Bài toán chiếc hộp không nắp — đề bài</sub>

<p align="center"><kbd><img src="assets/fp01p2u081j.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ thứ hai, câu hỏi là tìm cái hộp có đáy vuông (ý là tìm kích
> thước của nó) không có nắp, sao cho diện tích bề mặt ít nhất với
> thể tích cho trước

<br>

<a id="node-hhza6ep"></a>

###### Open box problem — setup and constraint
<sub>Bài toán chiếc hộp không nắp — thiết lập biến và ràng buộc</sub>

<p align="center"><kbd><img src="assets/4iqoxnm1e2.png" width="80%"></kbd></p>

> [!NOTE]
> gọi x là chiều dài cạnh đáy và y là chiều cao. Thể
> tích V cho trước là x^2y và A = x^2 + 4xy
>
>
>
> Vì V fixed, nên ta có thể solve y theo x

<br>

<a id="node-0on2066"></a>

###### Open box problem — objective function
<sub>Bài toán chiếc hộp không nắp — hàm mục tiêu</sub>

<p align="center"><kbd><img src="assets/acv7uxxs19.png" width="80%"></kbd></p>

> [!NOTE]
> Để có y = V / x^2 và A trở thành
> function theo x: x^2 + 4v/x

<br>

<a id="node-65losu6"></a>

###### Open box problem — critical point
<sub>Bài toán chiếc hộp không nắp — tìm điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/6zfoork5ynx.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, tìm A' và giải A' = 0 ta có
> critical point là x = (2V)^1/3

<br>

<a id="node-ytf8au1"></a>

###### Open box problem — domain of base length
<sub>Bài toán chiếc hộp không nắp — miền xác định của cạnh đáy</sub>

<p align="center"><kbd><img src="assets/m0t5e4qdii.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, ta sẽ xem range của x là gì. Thì x sẽ lớn hơn 0 (vì
> nếu bằng 0, V sẽ bằng 0) và x có thể lớn đến vô cùng.
>
>
>
> Gs cho rằng khi ta gặp bài toán mà không có giới hạn trên cụ
> thể nào thì giới hạn trên sẽ thường là infinity.

<br>

<a id="node-iks4mci"></a>

###### Open box problem — limit as base approaches zero
<sub>Bài toán chiếc hộp không nắp — giới hạn khi đáy dần về 0</sub>

<p align="center"><kbd><img src="assets/1xcou7y1s6.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ check value của nó tại end points:
>
>
>
> A(0+), tức là limit của A(x) khi x -> 0+, bằng cách thế 0+
> vào x^2 + 4V/x thì (0+)^2 = 0, 4V/(0+) = infinity, nên kết quả
> là 0 + infinity = infinity

<br>

<a id="node-okt9qi7"></a>

###### Open box problem — limit as base approaches infinity
<sub>Bài toán chiếc hộp không nắp — giới hạn khi đáy tiến ra vô cùng</sub>

<p align="center"><kbd><img src="assets/uxzxiv4jdnh.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự, A(infinity) = (inf)^2 +
> 4V/(inf) = inf + 0 = inf

<br>

<a id="node-fi5tq76"></a>

###### Open box problem — confirming global minimum
<sub>Bài toán chiếc hộp không nắp — kết luận cực tiểu toàn cục</sub>

<p align="center"><kbd><img src="assets/gq0qx97ik6.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có thể kết luận critical point, x =
> (2V)^1/3 chính là minimum

<br>

<a id="node-hqxu7dm"></a>

###### Open box problem — second derivative test
<sub>Bài toán chiếc hộp không nắp — kiểm tra bằng đạo hàm cấp hai</sub>

<p align="center"><kbd><img src="assets/oobawu7po6.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói đại khái là ông cho rằng có thể dùng second derivative test để
> kiểm tra xem critical point là min hay max.
>
>
>
> Bằng cách tính A''(x), kết quả ra 2 + 8V / x^3 luôn lớn hơn 0 với mọi x 
> lớn hơn 0.
>
>
>
> Và do đó có thể kết luận function concave up (lõm hướng lên) suy ra
> critical points là minimum point

<br>

<a id="node-d8fscy1"></a>

###### Open box problem — optimal dimensions and area
<sub>Bài toán chiếc hộp không nắp — kích thước và diện tích tối ưu</sub>

<p align="center"><kbd><img src="assets/s1aewwcm3xn.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta tính ra y và A khiến
> minimize diện tích hộp

<br>

<a id="node-u0rfsa2"></a>

###### Open box problem — dimensionless ratio
<sub>Bài toán chiếc hộp không nắp — tỉ số không thứ nguyên</sub>

<p align="center"><kbd><img src="assets/ojcau3d51ia.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, gs cho rằng ta có thể trả lời theo cách hay hơn, bằng
> cách dùng dimensionless variable: ví dụ A/V^(2/3) là tỉ lệ không còn 
> dính đến đơn vị nữa.
>
>
>
> Hay x/y cũng vậy, vậy nếu theo kết quả x, y ta có thì x/y = 2. Và đó là
> câu trả lời ý nghĩa nhất: miễn là hộp có x/y = 2 thì đó là optimal box

<br>

<a id="node-q14kyzi"></a>

###### Open box problem — extension to non-square base
<sub>Bài toán chiếc hộp không nắp — mở rộng đáy không vuông</sub>

<p align="center"><kbd><img src="assets/waf2exob86g.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi của student:
>
>
>
> ? Nếu không cho mặt đáy vuông thì có giải được không? -> Được,
> nếu dùng 1802 tức là multivariate calculus. vì khi đó ta sẽ có thêm
> một variable z nữa.

<br>

<a id="node-yf8xb26"></a>

###### Implicit method — differentiating constraint and area
<sub>Phương pháp hàm ẩn — đạo hàm ràng buộc và diện tích</sub>

<p align="center"><kbd><img src="assets/y0l7m3xeaeq.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs cho rằng ông sẽ giải bài toán này lại sử dùng implicit
> differentiation (vi phân hàm ẩn). Như đã biết, implicit differentiation có
> nghĩa là, ta có một equation, ẩn chứa trong đó là một function ví dụ
> trong V = x^2y, ẩn chứa (implicitly) function y = y(x) = V / x^2.
>
>
>
> Thế thì, bằng cách lấy đạo hàm equation - tức apply (d/dx) operator
> vào hai vế ta sẽ có thể solve y'.
>
>
>
> vậy từ V = x^2*y (again, chú ý y lúc này là implicit function theo x),
> ta có (d/dx) V = (d/dx) x^2*y 
>
>
>
> <=> 0 = 2xy + x^2y' (vì V là fixed, constant, nên (d/dx) V = 0, còn vế 
> phải thì theo product rule.
>
>
>
> từ đó suy ra y' = -2y/x.
>
>
>
> Tương tự (d/dx) A = 2x + 4y + 4xy'

<br>

<a id="node-140hqi3"></a>

###### Implicit method — finding critical condition
<sub>Phương pháp hàm ẩn — tìm điều kiện điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/mqqvlabnrd.png" width="80%"></kbd></p>

> [!NOTE]
> Và gắn y' vào dA/dx. Ta sẽ solve equation dA/dx (để
> tìm critical point như cách thông thường)

<br>

<a id="node-g7xjh38"></a>

###### Implicit method — optimal ratio result
<sub>Phương pháp hàm ẩn — kết quả tỉ số tối ưu</sub>

<p align="center"><kbd><img src="assets/9utkvrp43nc.png" width="80%"></kbd></p>

> [!NOTE]
> Kết quả ra x/y=2 như cách hồi nãy (đương nhiên nếu apply
> vào V = x^2y thì sẽ solve ra x, y theo V giống như cách 1
> nhưng ta đã nói để kết quả ở dạng x/y=2 như vầy thì hay hơn)

<br>

<a id="node-5n6pyfo"></a>

###### Implicit method — advantages and limitations
<sub>Phương pháp hàm ẩn — ưu điểm và hạn chế</sub>

<p align="center"><kbd><img src="assets/7ybx3afp9zi.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho rằng cách này nhanh hơn, và cho ra kết quả nicer. Nhưng
> disadvantage của nó là nó không check dc critical point là max / min
> hay cả hai (vẫn có thể là cả hai như đã biết ở 1802, gọi là saddle
> point)
>
>
>
> Student hỏi làm sao để check. Thì gs nói trong bài toán cụ thể này
> thì ta phải check như hồi nãy ta check, đó là xem A(0+) và A(inf+)
> để ra A đều bằng infinity để kết luận critical point là min.
>
>
>
> Nhưng ông cho rằng sẽ có nhiều bài toán mà việc check này không
> cần thiết vì nó rõ ràng rồi. Khi đó cách này sẽ giúp ta làm nhanh hơn

<br>

<a id="node-zzeqaga"></a>

###### Related rates — introduction
<sub>Tốc độ liên hệ — mở đầu</sub>

<p align="center"><kbd><img src="assets/mu564kxc24f.png" width="80%"></kbd></p>

> [!NOTE]
> Mấy phút cuối gs set up bài toán về Related
> Rate. Ta sẽ tiếp tục ở bài sau

<br>

