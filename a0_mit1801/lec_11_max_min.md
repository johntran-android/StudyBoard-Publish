# Lec 11: Max-min

📊 **Progress:** `29` Notes | `30` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**30 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 30 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Example — Curve sketching for f(x) = (x+1)/(x+2)** · Ví dụ — Khảo sát đồ thị hàm số f(x) = (x+1)/(x+2) |
| 1 | [Example: (x+1)/(x+2) — discontinuity and absence of critical points](#node-nhj312q)<br><sub>Ví dụ: (x+1)/(x+2) — điểm gián đoạn và việc không có điểm tới hạn</sub> |
| 2 | [Example: (x+1)/(x+2) — one-sided limits at the vertical asymptote](#node-ygdbabt)<br><sub>Ví dụ: (x+1)/(x+2) — giới hạn một bên tại tiệm cận đứng</sub> |
| 3 | [Example: (x+1)/(x+2) — limits at infinity and horizontal asymptote](#node-ms8nxpg)<br><sub>Ví dụ: (x+1)/(x+2) — giới hạn tại vô cực và tiệm cận ngang</sub> |
| 4 | [Example: (x+1)/(x+2) — behavior around the vertical asymptote](#node-8bfetcu)<br><sub>Ví dụ: (x+1)/(x+2) — dáng điệu đồ thị quanh tiệm cận đứng</sub> |
| 5 | [Example: (x+1)/(x+2) — plotting horizontal asymptotes](#node-9btj8t9)<br><sub>Ví dụ: (x+1)/(x+2) — vẽ các đường tiệm cận ngang</sub> |
| 6 | [Example: (x+1)/(x+2) — ruling out turns between asymptotes](#node-7q96lg6)<br><sub>Ví dụ: (x+1)/(x+2) — loại trừ khả năng đổi chiều giữa các tiệm cận</sub> |
| 7 | [Example: (x+1)/(x+2) — preliminary curve sketch](#node-zi2m0ht)<br><sub>Ví dụ: (x+1)/(x+2) — phác thảo sơ bộ dạng đồ thị</sub> |
| 8 | [Example: (x+1)/(x+2) — intervals of increase via f'(x)](#node-tj5k91r)<br><sub>Ví dụ: (x+1)/(x+2) — kiểm tra các khoảng đồng biến qua f'(x)</sub> |
| 9 | [Example: (x+1)/(x+2) — determining concavity using f''(x)](#node-7ky591o)<br><sub>Ví dụ: (x+1)/(x+2) — xác định tính lồi lõm bằng f''(x)</sub> |
| 10 | [Example: (x+1)/(x+2) — ruling out wiggles via sign of f''](#node-fip70o4)<br><sub>Ví dụ: (x+1)/(x+2) — loại trừ uốn lượn nhờ dấu không đổi của f''</sub> |
| | **Clarification — Relationship between derivative and increasing functions** · Giải đáp — Mối liên hệ giữa đạo hàm và tính đồng biến |
| 11 | [Monotonicity condition — context and question on derivative sign](#node-rq0fif7)<br><sub>Điều kiện đồng biến — bối cảnh và câu hỏi về dấu đạo hàm</sub> |
| 12 | [Monotonicity condition — positive derivative implies increasing but not converse](#node-zashbe7)<br><sub>Điều kiện đồng biến — đạo hàm dương suy ra đồng biến nhưng không ngược lại</sub> |
| | **Method — General recipe for curve sketching** · Phương pháp — Quy trình tổng quát khảo sát đồ thị |
| 13 | [Curve sketching recipe — steps 1 and 2: special points and critical points](#node-vti7n9e)<br><sub>Quy trình khảo sát — bước 1 và 2: điểm đặc biệt và điểm tới hạn</sub> |
| 14 | [Curve sketching recipe — step 3: intervals of increase and decrease](#node-ncb33sz)<br><sub>Quy trình khảo sát — bước 3: khoảng đồng biến và nghịch biến</sub> |
| 15 | [Curve sketching recipe — step 4: concavity and inflection points](#node-ykow0iz)<br><sub>Quy trình khảo sát — bước 4: tính lồi lõm và điểm uốn</sub> |
| | **Example — Curve sketching for f(x) = x / ln(x)** · Ví dụ — Khảo sát đồ thị hàm số f(x) = x / ln(x) |
| 16 | [Example: x/ln(x) — step 1: discontinuity and limits at x = 1](#node-hx8ypt0)<br><sub>Ví dụ: x/ln(x) — bước 1: điểm gián đoạn và giới hạn tại x = 1</sub> |
| 17 | [Example: x/ln(x) — step 1: behavior at endpoints x - 0+ and infinity](#node-nkf1bzb)<br><sub>Ví dụ: x/ln(x) — bước 1: hành vi tại các mút x - 0+ và vô cực</sub> |
| 18 | [Example: x/ln(x) — initial sketch from boundary behaviors](#node-ry32uj3)<br><sub>Ví dụ: x/ln(x) — phác thảo ban đầu từ hành vi tại biên</sub> |
| 19 | [Example: x/ln(x) — step 2: finding critical point x = e](#node-6g3ouy4)<br><sub>Ví dụ: x/ln(x) — bước 2: tìm điểm tới hạn x = e</sub> |
| 20 | [Example: x/ln(x) — plotting the critical point (e, e)](#node-gq76v5c)<br><sub>Ví dụ: x/ln(x) — đánh dấu điểm tới hạn (e, e) lên đồ thị</sub> |
| 21 | [Example: x/ln(x) — step 3: setting up derivative sign analysis](#node-502p1qk)<br><sub>Ví dụ: x/ln(x) — bước 3: thiết lập xét dấu đạo hàm f'(x)</sub> |
| 22 | [Example: x/ln(x) — confirming intervals of monotonicity](#node-qermkrm)<br><sub>Ví dụ: x/ln(x) — xác nhận các khoảng đơn điệu</sub> |
| 23 | [Example: x/ln(x) — inspecting derivative behavior as x - 0+](#node-xl4usiy)<br><sub>Ví dụ: x/ln(x) — khảo sát hành vi của đạo hàm khi x - 0+</sub> |
| 24 | [Example: x/ln(x) — computing limit of f'(x) near zero](#node-qevh6fq)<br><sub>Ví dụ: x/ln(x) — tính giới hạn của f'(x) lân cận điểm 0</sub> |
| 25 | [Example: x/ln(x) — incorporating horizontal tangent at origin](#node-w5xnzaf)<br><sub>Ví dụ: x/ln(x) — cập nhật tiếp tuyến nằm ngang tại gốc tọa độ</sub> |
| 26 | [Example: x/ln(x) — step 4: calculating second derivative f''(x)](#node-if24hth)<br><sub>Ví dụ: x/ln(x) — bước 4: tính đạo hàm cấp hai f''(x)</sub> |
| 27 | [Example: x/ln(x) — locating inflection point at x = e^2](#node-upd63qw)<br><sub>Ví dụ: x/ln(x) — xác định điểm uốn tại x = e^2</sub> |
| 28 | [Example: x/ln(x) — final sketch showing concavity change](#node-o39gn5y)<br><sub>Ví dụ: x/ln(x) — hoàn thiện đồ thị thể hiện sự đổi tính lõm</sub> |
| | **Strategy — Max-min problems and candidate points** · Chiến lược — Bài toán cực trị và các điểm ứng viên |
| 29 | [Max-min strategy — restricting focus to critical points and boundaries](#node-f39d0ou)<br><sub>Chiến lược cực trị — thu hẹp phạm vi vào điểm tới hạn và biên</sub> |
| 30 | [Max-min strategy — identifying candidate points for extrema](#node-f4iccyd)<br><sub>Chiến lược cực trị — xác định các điểm ứng viên tìm cực trị</sub> |

</details>

---

<a id="node-ogxy61c"></a>

<br>

<a id="node-nhj312q"></a>

## Example: (x+1)/(x+2) — discontinuity and absence of critical points
<sub>Ví dụ: (x+1)/(x+2) — điểm gián đoạn và việc không có điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/ekkqdvlpxyq.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là ta tiếp tục vấn đề CURVE SKETCHING với hàm f(x)
> = (x+1)/(x+2) 
>
>
>
> Gs cho rằng ta có thể dễ dàng tính ra f'(x) = 1/(x+2)^2 để thấy nó luôn
> khác 0 với mọi x, từ đó suy ra f không có critical point
>
>
>
> Từ đó, gs nói rất nhiều sinh viên tới đây sẽ kết luận rằng functon
> không có critical points, nên không biết làm thế nào nữa.
>
>
>
> Thế thì cái ta sẽ làm là ta sẽ phải tìm hiểu điều gì xảy ra tại điểm mà
> function không xác định, trong trường hợp này đó là tại x=-2

<br>

<a id="node-ygdbabt"></a>

### Example: (x+1)/(x+2) — one-sided limits at the vertical asymptote
<sub>Ví dụ: (x+1)/(x+2) — giới hạn một bên tại tiệm cận đứng</sub>

<p align="center"><kbd><img src="assets/9jxk3sp42oh.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, ta sẽ evaluate f tại (-2)^+, ta sẽ có -infinity và f tại
> (-2)^-1 ta sẽ có +infinity
>
> Thật ra cách thể hiện f((-2)+) chỉ là đồng nghĩa với limit f(x)
> khi x->(-2)+ (chính là cái gọi là right-hand limit)

<br>

<a id="node-ms8nxpg"></a>

#### Example: (x+1)/(x+2) — limits at infinity and horizontal asymptote
<sub>Ví dụ: (x+1)/(x+2) — giới hạn tại vô cực và tiệm cận ngang</sub>

<p align="center"><kbd><img src="assets/2pcy3vkiu0e.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ tìm limit của f(x) khi x -> +/- inf, theo cách làm này gs
> chia tử và mẫu cho x, để rồi khi x -> inf thì 1/x -> 0, khiến f(x) -> 1
>
>
>
> Gs cho rằng có thể ghi là f(+/- inf) = 1

<br>

<a id="node-8bfetcu"></a>

##### Example: (x+1)/(x+2) — behavior around the vertical asymptote
<sub>Ví dụ: (x+1)/(x+2) — dáng điệu đồ thị quanh tiệm cận đứng</sub>

<p align="center"><kbd><img src="assets/m63s3rzts9i.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó, ta sẽ có thể vẽ đồ thị của f như này: khi x->-2 từ bên
> trái, hàm f sẽ -> +inf, và khi x -> -2 từ bên phải, hàm f sẽ -> -inf

<br>

<a id="node-9btj8t9"></a>

###### Example: (x+1)/(x+2) — plotting horizontal asymptotes
<sub>Ví dụ: (x+1)/(x+2) — vẽ các đường tiệm cận ngang</sub>

<p align="center"><kbd><img src="assets/1ncqlzn8d7t.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ  limit của f khi x->+/- inf đều bằng 1, ta có thể biết
> hàm số sẽ tiệm cận 1 khi kéo dài ra hai đầu

<br>

<a id="node-7q96lg6"></a>

###### Example: (x+1)/(x+2) — ruling out turns between asymptotes
<sub>Ví dụ: (x+1)/(x+2) — loại trừ khả năng đổi chiều giữa các tiệm cận</sub>

<p align="center"><kbd><img src="assets/9v08zq4qxrm.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs hỏi rằng, thế thì cái đoạn ở giữa, làm sao ta biết hàm số
> không đi vòng xuống dưới rồi vượt lên trên lại trước khi tiệm cận
> 1.
>
>
>
> Thì đó là bởi ta có f' khác 0, không có critical point, nên không thể
> có chuyện đó được vì nếu như vậy sẽ có điểm khiến độ dốc tiếp
> tuyến nằm ngang tức f' = 0

<br>

<a id="node-zi2m0ht"></a>

###### Example: (x+1)/(x+2) — preliminary curve sketch
<sub>Ví dụ: (x+1)/(x+2) — phác thảo sơ bộ dạng đồ thị</sub>

<p align="center"><kbd><img src="assets/5mh5gjzpk64.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó cho ta kết luận dạng của
> đồ thị hàm f sẽ như vầy

<br>

<a id="node-tj5k91r"></a>

###### Example: (x+1)/(x+2) — intervals of increase via f'(x)
<sub>Ví dụ: (x+1)/(x+2) — kiểm tra các khoảng đồng biến qua f'(x)</sub>

<p align="center"><kbd><img src="assets/wszr8s6cvlr.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta sẽ doublecheck, tính f'(x) ra bằng 1/(x+2)^2
> (thật ra lúc đầu gs đã nói kết quả f' sẽ là vậy rồi), mục đích
> chính là cho thấy f' dương nên hàm số luôn tăng
>
>
>
> Nhưng gs lưu ý là, ta phải hiểu rõ là nó tăng trong hai khoảng
> riêng biệt: -inf:-2 và -2:inf, và undefined tại -2

<br>

<a id="node-7ky591o"></a>

###### Example: (x+1)/(x+2) — determining concavity using f''(x)
<sub>Ví dụ: (x+1)/(x+2) — xác định tính lồi lõm bằng f''(x)</sub>

<p align="center"><kbd><img src="assets/mvpf01buub.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta xem xét f''(x) = -2 / (x+2)^3, để nhận định rằng: khi x
> từ -2:inf thì f''(x) luôn âm (vì khi đó mẫu số dương, còn tử thì
> = -2 âm rồi)
>
>
>
> Từ đó có thể kết luận khi x từ -2 đến inf, hàm f luôn concave down
> (tức là mặt lõm hướng lên). Và ý nghĩa của f'' ta đã biết là độ dốc
> của độ dốc, và nó âm chứng tỏ hàm số f ngày càng bớt dốc - có thể
> thấy rõ là khi đi từ -2 đến inf, ngày càng bớt dốc.
>
>
>
> Tương tự, khi x từ -inf đến -2 thì f'' dương -> đồ thị hàm f concave
> up (lõm hướng xuống).

<br>

<a id="node-fip70o4"></a>

###### Example: (x+1)/(x+2) — ruling out wiggles via sign of f''
<sub>Ví dụ: (x+1)/(x+2) — loại trừ uốn lượn nhờ dấu không đổi của f''</sub>

<p align="center"><kbd><img src="assets/sk00mgm7pbc.png" width="80%"></kbd></p>

> [!NOTE]
> Tuy nhiên gs nhấn mạnh, một thông tin quan trọng nữa mà cái này
> mang lại cho ta đó là: KHÔNG CÓ CHUYỆN WIGGLE - tức là ta biết
> chắc đường hàm số sẽ đi mượt mà để tạo một "vòng cung" (lõm lên
> và lõm xuống), chứ không thể có những đoạn cong qua cong lại
> được. Vì nếu vậy, trong những đoạn đó, f'' sẽ đổi dấu

<br>

<a id="node-rq0fif7"></a>

###### Monotonicity condition — context and question on derivative sign
<sub>Điều kiện đồng biến — bối cảnh và câu hỏi về dấu đạo hàm</sub>

<p align="center"><kbd><img src="assets/3ifg1o3ozpw.png" width="80%"></kbd></p>

<br>

<a id="node-zashbe7"></a>

###### Monotonicity condition — positive derivative implies increasing but not converse
<sub>Điều kiện đồng biến — đạo hàm dương suy ra đồng biến nhưng không ngược lại</sub>

<p align="center"><kbd><img src="assets/i514ega60l9.png" width="80%"></kbd></p>

> [!NOTE]
> Student: Có phải khi f' dương (positive derivative) thì đồng nghĩa với
> function increasing không?
>
>
>
> gs: Không. Nếu f' dương thì ta suy ra hàm increase. Nhưng ngược lại
> thì chưa chắc, vì có hàm increasing nhưn f' có thể = 0 ở vài chỗ

<br>

<a id="node-vti7n9e"></a>

###### Curve sketching recipe — steps 1 and 2: special points and critical points
<sub>Quy trình khảo sát — bước 1 và 2: điểm đặc biệt và điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/i3nm97s6f5.png" width="80%"></kbd></p>

> [!NOTE]
> gs summarize lại các bước mà ta sẽ làm Curve Sketching:
>
>
>
> 1) là plot các điểm đặc biệt như 1) discontinuity (như tại điểm mà function
> infinite - không xác định), hoặc 2) endpoints (khi x-> +/- infinity) và c) các 
> điểm easy point (như cắt trục x, y)
>
>
>
> 2) Sau đó là tìm critical point bằng cách solve f'(x) = 0 và plot chúng

<br>

<a id="node-ncb33sz"></a>

###### Curve sketching recipe — step 3: intervals of increase and decrease
<sub>Quy trình khảo sát — bước 3: khoảng đồng biến và nghịch biến</sub>

<p align="center"><kbd><img src="assets/ic3tx8ccith.png" width="80%"></kbd></p>

> [!NOTE]
> 3) Dựa vào f' dương hay âm mà ta sẽ xác định f increasing /
> decreasing trong mỗi interval giữa critical points và discontinuity
>
>
>
> Gs lưu ý ta nên chú ý bước 3 nên được coi như bước checking,
> vì nếu làm sai ở 1) và 2), ta sẽ thấy có vấn đề ở bước 3

<br>

<a id="node-ykow0iz"></a>

###### Curve sketching recipe — step 4: concavity and inflection points
<sub>Quy trình khảo sát — bước 4: tính lồi lõm và điểm uốn</sub>

<p align="center"><kbd><img src="assets/hdndpa7yatg.png" width="80%"></kbd></p>

> [!NOTE]
> Bước 4, ta sẽ dựa vào f'' để xem tính chất concave up /
> down. Cũng như tìm điểm mà tại đó f''(x) = 0 , gọi là
> INFLECTION POINTS

<br>

<a id="node-hx8ypt0"></a>

###### Example: x/ln(x) — step 1: discontinuity and limits at x = 1
<sub>Ví dụ: x/ln(x) — bước 1: điểm gián đoạn và giới hạn tại x = 1</sub>

<p align="center"><kbd><img src="assets/m66yi0qaij9.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp ví dụ này, f(x) = x / ln(x).
>
>
>
> Theo scheme trên, bước 1 ta sẽ xem xét f tại các điểm đặc biệt, quan
> trọng nhất là discontinuity; ở đây hàm f sẽ ko xác định khi ln(x) = 0,
> tức x = 1.
>
>
>
> Nên ta sẽ xem f(1+), chính là notation mang ý nghĩa tính limit của f(x) 
> khi x->1+ (định nghĩa là right hand limit đã học)
>
>
>
> Kết quả là khi x ->1+, ln(x) -> 0, và kết quả là x / ln(x) -> infinity
>
>
>
> Và f(1-) = -inf

<br>

<a id="node-nkf1bzb"></a>

###### Example: x/ln(x) — step 1: behavior at endpoints x - 0+ and infinity
<sub>Ví dụ: x/ln(x) — bước 1: hành vi tại các mút x - 0+ và vô cực</sub>

<p align="center"><kbd><img src="assets/hd0uqmwnmuc.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp là check endpoints. vì ln(x) chỉ xác định khi x dương, nên ta 
> sẽ check hai endpoints là x->0+
>
>
>
> f(0+) = 0+ / ln(0+) = 0+ / -inf = 0 (vì một số chia cho infinity thì sẽ ra
> rất nhỏ dù là dấu âm hay dương, nên coi như bằng 0
>
>
>
> Còn f(inf) gs cho rằng có thể lấy con số rất lớn để xem thử, ví dụ
> 10^10 thế vào thì có thể thấy tử số là 10^10, còn mẫu số chỉ cỡ 2
> trăm mấy (vì ln (10^10) = 10*ln(10). Từ đó có thể thấy tử lớn hơn
> mâũ rất nhiều lần, giúp ta kết luận f(inf) = inf

<br>

<a id="node-ry32uj3"></a>

###### Example: x/ln(x) — initial sketch from boundary behaviors
<sub>Ví dụ: x/ln(x) — phác thảo ban đầu từ hành vi tại biên</sub>

<p align="center"><kbd><img src="assets/uzmhk7986.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là dựa trên bước 1a: f(1+) = inf (f -> inf khi x->1+, tức tới
> gần 1 từ bên phải) và f(1-) = -inf (f->-inf khi x->1-, tức tiến tới gần 1
> từ bên trái) và f(0+) = 0 cũng như f(inf) = inf ta có thể expect dạng
> của f sẽ như vầy

<br>

<a id="node-6g3ouy4"></a>

###### Example: x/ln(x) — step 2: finding critical point x = e
<sub>Ví dụ: x/ln(x) — bước 2: tìm điểm tới hạn x = e</sub>

<p align="center"><kbd><img src="assets/yashf48frxd.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, bước 2 ta sẽ tìm critical points bằng cách solve f'(x) = 0 dựa
> vào quotient rule: (u/v)' = [u'v - uv'] / v^2 ta sẽ có f' như vầy, và
> giải ra x=e sẽ là critical point (giá trị tại đó f(e) gọi là critical point value)

<br>

<a id="node-gq76v5c"></a>

###### Example: x/ln(x) — plotting the critical point (e, e)
<sub>Ví dụ: x/ln(x) — đánh dấu điểm tới hạn (e, e) lên đồ thị</sub>

<p align="center"><kbd><img src="assets/91nad8u65e.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta vẽ được critical point và ông kí hiệu là C.
>
>
>
> Và gs cho rằng vì ta chỉ có 1 critical point nên ta sẽ đã có thể
> hoàn thiện đồ thị hàm f

<br>

<a id="node-502p1qk"></a>

###### Example: x/ln(x) — step 3: setting up derivative sign analysis
<sub>Ví dụ: x/ln(x) — bước 3: thiết lập xét dấu đạo hàm f'(x)</sub>

<p align="center"><kbd><img src="assets/wwpldpeqci.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là, ta sẽ double check, bằng cách xem xét dấu của f'(x)
> xem có phải như ta dự đoán rằng nó sẽ giảm trong khoảng (0,1)
> và (1,e) và tăng trong khoảng (e, infinity) không

<br>

<a id="node-qermkrm"></a>

###### Example: x/ln(x) — confirming intervals of monotonicity
<sub>Ví dụ: x/ln(x) — xác nhận các khoảng đơn điệu</sub>

<p align="center"><kbd><img src="assets/4j908bgr1ae.png" width="80%"></kbd></p>

> [!NOTE]
> Và quả thật ta có thể
> confirm điều này

<br>

<a id="node-xl4usiy"></a>

###### Example: x/ln(x) — inspecting derivative behavior as x - 0+
<sub>Ví dụ: x/ln(x) — khảo sát hành vi của đạo hàm khi x - 0+</sub>

<p align="center"><kbd><img src="assets/ulq0yg72gx.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là, gs quay lại đây, để nói rằng, ta đã miss một case nữa
> mà f'(x) = 0. Đó là khi mà ln(x) -> infinity (đồng nghĩa khi x->0) vì
> khi đó f'(x) cũng sẽ = 0

<br>

<a id="node-qevh6fq"></a>

###### Example: x/ln(x) — computing limit of f'(x) near zero
<sub>Ví dụ: x/ln(x) — tính giới hạn của f'(x) lân cận điểm 0</sub>

<p align="center"><kbd><img src="assets/piyunucmxki.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể thấy điều này rõ hơn bằng cách thể hiện f'(x) ở dạng 1/ln(x) 
> \- 1/ln(x)^2 (thì khi ln(x)->infinity thì cả hai đều -> 0

<br>

<a id="node-w5xnzaf"></a>

###### Example: x/ln(x) — incorporating horizontal tangent at origin
<sub>Ví dụ: x/ln(x) — cập nhật tiếp tuyến nằm ngang tại gốc tọa độ</sub>

<p align="center"><kbd><img src="assets/233p6zlnd7a.png" width="80%"></kbd></p>

> [!NOTE]
> Để rồi ta thấy đồ thị khi bắt đầu tại 0 sẽ đi
> ngang trước khi đâm xuống -infinity

<br>

<a id="node-if24hth"></a>

###### Example: x/ln(x) — step 4: calculating second derivative f''(x)
<sub>Ví dụ: x/ln(x) — bước 4: tính đạo hàm cấp hai f''(x)</sub>

<p align="center"><kbd><img src="assets/4gpt1k4667.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs xem xét f''(x)
>
>
>
> Cũng không khó hiểu, dùng chain rule và ln'(x) = 1/x
> ta sẽ ra kết quả này

<br>

<a id="node-upd63qw"></a>

###### Example: x/ln(x) — locating inflection point at x = e^2
<sub>Ví dụ: x/ln(x) — xác định điểm uốn tại x = e^2</sub>

<p align="center"><kbd><img src="assets/l7o0q0xela.png" width="80%"></kbd></p>

> [!NOTE]
> Để từ đó ta sẽ xét dấu của f''(x) để thấy trên khoảng (0,1) và
> (e^2, inf), f'' âm, f concave down. Còn trên khoảng (1, e^2),
> f''(x) dương, hàm f concave up

<br>

<a id="node-o39gn5y"></a>

###### Example: x/ln(x) — final sketch showing concavity change
<sub>Ví dụ: x/ln(x) — hoàn thiện đồ thị thể hiện sự đổi tính lõm</sub>

<p align="center"><kbd><img src="assets/cpyh3h13lyf.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta biết dạng đồ thị f ở nhánh (1, inf) thật ra có hai phần,
> một phần concave up (mặt lõm hướng lên) từ (1, e^2) và qua
> điểm đó đồ thị sẽ concave down (vẫn đi lên infinity nhưng nó sẽ
> giảm dần độ dốc)

<br>

<a id="node-f39d0ou"></a>

###### Max-min strategy — restricting focus to critical points and boundaries
<sub>Chiến lược cực trị — thu hẹp phạm vi vào điểm tới hạn và biên</sub>

<p align="center"><kbd><img src="assets/6gn7nrfiizn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì nếu ta chỉ cần tìm max / min, thì gs cho rằng ta không
> cần làm toàn bộ các bước curve-sketching.
>
>
>
> Mà chỉ cần xem xét CRITICAL POINTS VÀ ENDPOINTS CŨNG
> NHƯ DISCONTINUITY POINTS

<br>

<a id="node-f4iccyd"></a>

###### Max-min strategy — identifying candidate points for extrema
<sub>Chiến lược cực trị — xác định các điểm ứng viên tìm cực trị</sub>

<p align="center"><kbd><img src="assets/6j5dxd6uyq3.png" width="80%"></kbd></p>

> [!NOTE]
> Và theo đó thì ví dụ này sẽ có 5 điểm ta cần xem xét.
> Và ta sẽ tiếp tục ở bài kế tiếp.

<br>

