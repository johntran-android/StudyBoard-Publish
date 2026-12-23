# Lec 13: Newton's Method

📊 **Progress:** `26` Notes | `28` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**27 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 27 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Related rates — police radar gun example** · Tốc độ liên quan — ví dụ súng bắn tốc độ cảnh sát |
| 1 | [Police radar — problem statement](#node-8atn2r7)<br><sub>Radar cảnh sát — phát biểu bài toán</sub> |
| 2 | [Police radar — implicit differentiation](#node-lwz8f7o)<br><sub>Radar cảnh sát — đạo hàm ẩn</sub> |
| 3 | [Police radar — velocity calculation and conclusion](#node-i8qghy7)<br><sub>Radar cảnh sát — tính vận tốc và kết luận</sub> |
| | **Related rates — conical water tank** · Tốc độ liên quan — bể nước hình nón |
| 4 | [Conical tank — problem statement](#node-kh6d82c)<br><sub>Bể hình nón — phát biểu bài toán</sub> |
| 5 | [Conical tank — geometric diagram and relations](#node-d8h0c10)<br><sub>Bể hình nón — sơ đồ hình học và tỉ lệ</sub> |
| 6 | [Conical tank — volume formula and rate](#node-w9fxn2u)<br><sub>Bể hình nón — công thức và tốc độ biến thiên thể tích</sub> |
| 7 | [Conical tank — target rate of water level](#node-2mrqyic)<br><sub>Bể hình nón — tốc độ dâng mực nước cần tìm</sub> |
| 8 | [Conical tank — implicit differentiation with respect to time](#node-t0b783k)<br><sub>Bể hình nón — đạo hàm ẩn theo thời gian</sub> |
| 9 | [Conical tank — solving for dh/dt](#node-k9rea37)<br><sub>Bể hình nón — giải tìm dh/dt</sub> |
| 10 | [Conical tank — concept and chain rule](#node-5qi459b)<br><sub>Bể hình nón — ý nghĩa tốc độ liên quan và quy tắc chuỗi</sub> |
| | **Constrained optimization — hanging weight problem** · Tối ưu hóa có ràng buộc — bài toán vật treo |
| 11 | [Hanging weight — setup for suspended weight](#node-efcss3a)<br><sub>Vật treo — thiết lập bài toán vật treo lệch</sub> |
| 12 | [Hanging weight — constrained minimization formulation](#node-9qcc40x)<br><sub>Vật treo — mô hình bài toán tối ưu có ràng buộc</sub> |
| 13 | [Hanging weight — segment lengths by Pythagoras](#node-eprr2au)<br><sub>Vật treo — độ dài các đoạn theo Pythagoras</sub> |
| 14 | [Hanging weight — constraint equation and critical point](#node-rsk1nyx)<br><sub>Vật treo — phương trình ràng buộc và điểm tới hạn</sub> |
| 15 | [Hanging weight — verifying the minimum](#node-jg0nthc)<br><sub>Vật treo — xác định điểm cực tiểu</sub> |
| 16 | [Hanging weight — implicit differentiation of constraint](#node-7gst0w9)<br><sub>Vật treo — đạo hàm ẩn phương trình ràng buộc</sub> |
| 17 | [Hanging weight — applying critical condition y' = 0](#node-a7pvodl)<br><sub>Vật treo — áp dụng điều kiện tới hạn y' = 0</sub> |
| 18 | [Hanging weight — equal angles condition](#node-jbhqpcc)<br><sub>Vật treo — điều kiện các góc bằng nhau</sub> |
| 19 | [Hanging weight — connection to law of reflection](#node-7ens644)<br><sub>Vật treo — liên hệ với định luật phản xạ</sub> |
| | **Newton's method — derivation and geometry** · Phương pháp Newton — ý nghĩa hình học và công thức |
| 20 | [Newton's method — motivation and root finding](#node-fy1rxa9)<br><sub>Phương pháp Newton — động lực và bài toán tìm nghiệm</sub> |
| 21 | [Newton's method — geometric idea using tangent lines](#node-4uryaza)<br><sub>Phương pháp Newton — ý tưởng hình học qua tiếp tuyến</sub> |
| 22 | [Newton's method — tangent line equation and x-intercept](#node-86cgcjh)<br><sub>Phương pháp Newton — phương trình tiếp tuyến và giao điểm trục x</sub> |
| 23 | [Newton's method — derivation of the single-step formula](#node-muqy4zt)<br><sub>Phương pháp Newton — dẫn xuất công thức một bước lặp</sub> |
| 24 | [Newton's method — general iteration formula](#node-13qilww)<br><sub>Phương pháp Newton — công thức lặp tổng quát</sub> |
| | **Newton's method — approximating square root of 5** · Phương pháp Newton — xấp xỉ căn bậc hai của 5 |
| 25 | [Approximating √5 — formula setup for f(x) = x² - 5](#node-ldnsgy1)<br><sub>Xấp xỉ √5 — thiết lập công thức cho f(x) = x² - 5</sub> |
| 26 | [Approximating √5 — calculating first iterations](#node-uchhecu)<br><sub>Xấp xỉ √5 — tính toán các bước lặp đầu tiên</sub> |
| 27 | [Approximating √5 — rapid convergence](#node-r5rp9oq)<br><sub>Xấp xỉ √5 — sự hội tụ nhanh chóng</sub> |

</details>

---

<a id="node-ddx9qif"></a>

<br>

<a id="node-8atn2r7"></a>

## Police radar — problem statement
<sub>Radar cảnh sát — phát biểu bài toán</sub>

<p align="center"><kbd><img src="assets/fo0ojv6yw5u.png" width="80%"></kbd></p>

> [!NOTE]
> Bài toán như vầy, các khoảng các giữa các điểm: ta, police có thể
> coi như cái cột camera đo tốc độ ví dụ vậy, và chân cột là 50, 40, 30
> Câu hỏi là dựa trên dD/dt = -80, thì ta có đang vượt quá tốc độ không
> (giới hạn là 95 ft/sec)

<br>

<a id="node-lwz8f7o"></a>

### Police radar — implicit differentiation
<sub>Radar cảnh sát — đạo hàm ẩn</sub>

<p align="center"><kbd><img src="assets/66uwil1dq0j.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ có equation liên hệ giữa x (khoảng cách giữa ta và chân cột)
> D (khoảng cách giữa ta và police) vì tại thời điểm đang xét làm
> thành tam giác vuông (right triangle) nên ta có:
>
>
>
> x^2 + 30^2 = D^2
>
>
>
> Gs cho rằng tuy rằng ta có thể solve để có x theo D, rồi tính  đạo
> hàm, nhưng cách dễ hơn sẽ là implicit differentiation. (ý tưởng là,
> khi ta có equation ẩn chứa một function ví dụ x^2 + y^2 = c, thì ta
> thay vì solve để có dạng explicitly của function y = f(x) rồi tính đạo
> hàm của y theo x (giả sử ta cần tính), thì ta có thể implicit
> differentiation, lấy đạo hàm của equation theo x luôn, từ đó solve ra
> y'(x))
>
>
>
> Vậy lấy đạo hàm theo t của phương trình trên, vế trái trở thành
> 2x*dx/dt = 2D*dD/dt (đương nhiên là dùng chain rule)
>
>
>
> Gs lưu ý, đương nhiên ta sẽ phải để x ở dạng variable rồi mới làm
> bước lấy đạo hàm, chứ sẽ sai lầm nếu ta lại gắn giá trị tại thời điểm
> này x = 40 vào, rồi lấy đạo hàm thì sẽ sai. Lí do đương nhiên vì x là
> biến, x, và D thay đổi theo t.

<br>

<a id="node-i8qghy7"></a>

#### Police radar — velocity calculation and conclusion
<sub>Radar cảnh sát — tính vận tốc và kết luận</sub>

<p align="center"><kbd><img src="assets/rxxtfnek.png" width="80%"></kbd></p>

> [!NOTE]
> Sau khi đạo hàm xong, ta mới gắn giá trị x và D vào, để có
> dx/dt = -100 ft/sec, từ đó kết luận ta đang di chuyển hướng về
> với vận tốc (dx/dt chính là vận tốc) -100 ft/sec đồng nghĩa đang 
> overspeed

<br>

<a id="node-kh6d82c"></a>

##### Conical tank — problem statement
<sub>Bể hình nón — phát biểu bài toán</sub>

<p align="center"><kbd><img src="assets/0iwzklg8kz3c.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ tiếp theo là cái bể nước (hình nón ngược) có bán kính top
> là 4ft, sâu 10 ft và được fill với dung lượng 2 cubic ft / min.
>
>
>
> Câu hỏi là mực nước dâng  nhanh cỡ nào khi mực nước ở mốc
> 5ft

<br>

<a id="node-d8h0c10"></a>

###### Conical tank — geometric diagram and relations
<sub>Bể hình nón — sơ đồ hình học và tỉ lệ</sub>

<p align="center"><kbd><img src="assets/uiibzfduk2p.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho rằng ta sẽ cần vẽ minh họa bài toán, ta sẽ thể hiện mặt
> cắt (và chỉ lấy 1/2) để thể hiện các thông số như bán kính top,
> chiều cao, chiều cao mực nước h và bán kính mực nước r
>
>
>
> Từ đó ta có equation: h/r = 10/4

<br>

<a id="node-w9fxn2u"></a>

###### Conical tank — volume formula and rate
<sub>Bể hình nón — công thức và tốc độ biến thiên thể tích</sub>

<p align="center"><kbd><img src="assets/qoihohme5t.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8s1pn7qdv9w.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta nhớ công thức tích thể tích bể nước V = (1/3)πr^3
>
>
>
> Và thể tích đang tăng thêm với rate là 2 cu ft / min nên ta có dV/dt = 2

<br>

<a id="node-2mrqyic"></a>

###### Conical tank — target rate of water level
<sub>Bể hình nón — tốc độ dâng mực nước cần tìm</sub>

<p align="center"><kbd><img src="assets/ly7alzm3rq.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi sẽ là tìm dh/dt khi h = 5 (mực nước
> dâng nhanh ra sao khi h = 5)

<br>

<a id="node-t0b783k"></a>

###### Conical tank — implicit differentiation with respect to time
<sub>Bể hình nón — đạo hàm ẩn theo thời gian</sub>

<p align="center"><kbd><img src="assets/dhmya41bteg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế r = 2h/5 vào phương trình V và dùng implicit differentiation
> (đạo hàm hai vế theo t) ta sẽ có:
>
>
>
> Vế trái là dV/dt, và bằng 2 như vừa rồi nói vế phải đạo hàm của h^3
> theo t là 3h^2 dh/dt với các constant (1/3)*(2/5)^2

<br>

<a id="node-k9rea37"></a>

###### Conical tank — solving for dh/dt
<sub>Bể hình nón — giải tìm dh/dt</sub>

<p align="center"><kbd><img src="assets/riqb5oybn6q.png" width="80%"></kbd></p>

> [!NOTE]
> Rút gọn và ta có kết quả là dh/dt =
> 1/2π (ft/min) (thầy ghi sai)

<br>

<a id="node-5qi459b"></a>

###### Conical tank — concept and chain rule
<sub>Bể hình nón — ý nghĩa tốc độ liên quan và quy tắc chuỗi</sub>

<p align="center"><kbd><img src="assets/igs3nhl9svs.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây chính là ý nghĩa của Related Rate, đại khái là khi ta có các
> rate of change giữa các yếu tố liên quan, ví dụ có rate of change
> giữa thể tích và mực nước, và rate of change giữa thể tích với thời
> gian thì ta có thể tính rate of change giữa mực nước và thời gian
> (thông qua Chain Rule)

<br>

<a id="node-efcss3a"></a>

###### Hanging weight — setup for suspended weight
<sub>Vật treo — thiết lập bài toán vật treo lệch</sub>

<p align="center"><kbd><img src="assets/0q0dm4flp61o.png" width="80%"></kbd></p>

> [!NOTE]
> Bài toán tiếp theo là, ta muốn tìm vị trí của cục sắt nếu như
> hai đầu không cao bằng nhau

<br>

<a id="node-9qcc40x"></a>

###### Hanging weight — constrained minimization formulation
<sub>Vật treo — mô hình bài toán tối ưu có ràng buộc</sub>

<p align="center"><kbd><img src="assets/y3vcactzl8r.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gọi tọa độ hai đầu là (0,0) và (a,b) và toạ độ cục sắt là (x, y).
> Bài toán này gs cho là bài toán minimization, với constrain là đường
> cong này. Có nghĩa đại khái là ta cần tìm vị trí thấp nhất của cục sắt
> với ràng buộc là nó chỉ di chuyển trên đường cong này. Hay, là tìm
> điểm thấp nhất của đường cong này. Và dĩ nhiên nó sẽ phụ thuộc
> chiều dài sợi dây và hai điểm đầu

<br>

<a id="node-eprr2au"></a>

###### Hanging weight — segment lengths by Pythagoras
<sub>Vật treo — độ dài các đoạn theo Pythagoras</sub>

<p align="center"><kbd><img src="assets/cn2x4huov8j.png" width="80%"></kbd></p>

> [!NOTE]
> Dựa vào các tọa độ, không khó để hiểu chiều dài mỗi đoạn sẽ là
> vầy (dựa vào pythagores) (chú ý x, b là các tọa độ nên phải là b-x
> chứ không phải b+x vì x âm)

<br>

<a id="node-rsk1nyx"></a>

###### Hanging weight — constraint equation and critical point
<sub>Vật treo — phương trình ràng buộc và điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/cqw4djcyf5g.png" width="80%"></kbd></p>

> [!NOTE]
> Và tổng hai đoạn là chiều dài sợi dây, là fixed value (constant), gọi là
> L. Và đây là equation mô tả ràng buộc (constrain)
>
>
>
> Và quan trọng là ta cần nhận ra bài toán này ta cần tìm y nhỏ nhất
>
>
>
> Vì trong constrains equation này implicitly ngầm ẩn một function của
> y theo x. Và dễ thấy rằng tại điểm thấp nhất, tiếp tuyến với đường
> cong sẽ nằm ngang, y'(x) sẽ bằng 0, đó chính là critical point

<br>

<a id="node-jg0nthc"></a>

###### Hanging weight — verifying the minimum
<sub>Vật treo — xác định điểm cực tiểu</sub>

<p align="center"><kbd><img src="assets/n78znkgwel.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là theo quy trình ta sẽ check critical points và sau đó là
> check các end point để xem thử critical point là maximum hay
> minimum
>
>
>
> Trong bài toán này ta có thể kết luận luôn critical point là minimum.
>
>
>
> Đương nhiên ta có thể dùng second derivative test nhưng ở đây
> làm cách đó sẽ rất phức tạp

<br>

<a id="node-7gst0w9"></a>

###### Hanging weight — implicit differentiation of constraint
<sub>Vật treo — đạo hàm ẩn phương trình ràng buộc</sub>

<p align="center"><kbd><img src="assets/z9uozqgwjwn.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ implicit differentiation, lấy đạo hàm hai vế theo x
>
>
>
> Áp dụng chain rule, không khó để ra kết quả này
> với vế phải là dL/dx = 0 do L là constant

<br>

<a id="node-a7pvodl"></a>

###### Hanging weight — applying critical condition y' = 0
<sub>Vật treo — áp dụng điều kiện tới hạn y' = 0</sub>

<p align="center"><kbd><img src="assets/nukiwvyamrf.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, ta sẽ dùng thực tế là ta đang solve equation y'
> = 0, với constrain trên, do đó ta có thể lắp y' = 0 vào

<br>

<a id="node-jbhqpcc"></a>

###### Hanging weight — equal angles condition
<sub>Vật treo — điều kiện các góc bằng nhau</sub>

<p align="center"><kbd><img src="assets/sz35h4l3vgs.png" width="80%"></kbd></p>

> [!NOTE]
> Và thật ra equation trên chính là sin(alpha) - sin(beta) = 0, và
> kết quả là alpha = beta
>
>
>
> Và gs cho rằng chỉ cần thêm một chút toán nữa là ta có thể
> tính ra y, nhưng kết quả tới đây là được rồi

<br>

<a id="node-7ens644"></a>

###### Hanging weight — connection to law of reflection
<sub>Vật treo — liên hệ với định luật phản xạ</sub>

<p align="center"><kbd><img src="assets/pd4pa6no9jo.png" width="80%"></kbd></p>

<br>

<a id="node-fy1rxa9"></a>

###### Newton's method — motivation and root finding
<sub>Phương pháp Newton — động lực và bài toán tìm nghiệm</sub>

<p align="center"><kbd><img src="assets/zh9996mh8h8.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta qua Newton's method. Ví dụ ta muốn tính x sao
> cho x^2 = 5.
>
>
>
> ta có thể set f(x) = x^2 - 5 và chuyển bài toán thành giải
> phương trình f(x) = 0
>
>
>
> (thật ra chỉ là chuyển vế đổi dấu để có phương trình tương
> đương x^2 = 5 <=> x^2 - 5 = 0)

<br>

<a id="node-4uryaza"></a>

###### Newton's method — geometric idea using tangent lines
<sub>Phương pháp Newton — ý tưởng hình học qua tiếp tuyến</sub>

<p align="center"><kbd><img src="assets/q03bt33f4z8.png" width="80%"></kbd></p>

> [!NOTE]
> Gs sketch đồ thị của hàm y = x^2 - 5 là parabola này, đương nhiên nó
> cắt trục y (x=0) tại -5
>
>
>
> Và tìm solution của y = 0 đương nhiên là tìm x của điểm mà parabola
> cắt trục x (vì khi đó y = 0)
>
>
>
> Vậy thì phương pháp Newton sẽ là: ta sẽ bắt đầu với một initial guess
> (dự đoán ban đầu) về vị trí (x) của giao điểm. Ví dụ tại x0 = 2.
>
>
>
> Từ đó ta mới thiết lập phương trình của tiếp tuyến (tangent line) tại (x0,
> y(x0) = y0). Tiếp tuyến này sẽ cắt trục x, và ta sẽ tìm x của điểm đó để
> có new guess x1
>
>
>
> Quá trình sẽ lặp lại để các guess ngày càng tiến về giao điểm của
> parabola và trục x

<br>

<a id="node-86cgcjh"></a>

###### Newton's method — tangent line equation and x-intercept
<sub>Phương pháp Newton — phương trình tiếp tuyến và giao điểm trục x</sub>

<p align="center"><kbd><img src="assets/vsfm7e6p5hl.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì phương trình tiếp tuyến đi qua x0, y0 sẽ có dạng thế này y-y0 =
> m(x-x0) với m như đã biết sẽ là đạo hàm của hàm y tại x0: y'(x0).
>
>
>
> Vậy thì để tìm new guess - giao điểm của tangent line với trục x, ta sẽ
> cho y = 0, khi đó x sẽ là new guess, tức x1
>
>
>
> 0 - y0 = m(x1 - x0)

<br>

<a id="node-muqy4zt"></a>

###### Newton's method — derivation of the single-step formula
<sub>Phương pháp Newton — dẫn xuất công thức một bước lặp</sub>

<p align="center"><kbd><img src="assets/4fvoyol1av7.png" width="80%"></kbd></p>

> [!NOTE]
> Để rồi ta solve ra x1 = x0 - y0 / m. Và y0 như đã biết là f(x0)
> còn m là độ dốc (slope) của hàm f tại x0: f'(x0)
>
>
>
> Vậy **x1 = x0 - f(x0)/f'(x0)
>
>
>
> Gs cho rằng đây là công thức giúp ta tính mọi căn (root)**

<br>

<a id="node-13qilww"></a>

###### Newton's method — general iteration formula
<sub>Phương pháp Newton — công thức lặp tổng quát</sub>

<p align="center"><kbd><img src="assets/0rvpuekpqlw.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây là công thức của
> Newton's Method
>
>
>
> x_n+1 = x_n - f(x_n) / f'(x_n)

<br>

<a id="node-ldnsgy1"></a>

###### Approximating √5 — formula setup for f(x) = x² - 5
<sub>Xấp xỉ √5 — thiết lập công thức cho f(x) = x² - 5</sub>

<p align="center"><kbd><img src="assets/24h7lvkhsrti.png" width="80%"></kbd></p>

> [!NOTE]
> Áp dụng vào, ở đây f'(x) dễ thấy là 2x, từ
> đó ta tính ra x1 = x0/2 + 5/2x0

<br>

<a id="node-uchhecu"></a>

###### Approximating √5 — calculating first iterations
<sub>Xấp xỉ √5 — tính toán các bước lặp đầu tiên</sub>

<p align="center"><kbd><img src="assets/r1sccv1w8tc.png" width="80%"></kbd></p>

> [!NOTE]
> Thế x0 = 2 (initial guess) ta có x1 = 9/4. Tiếp tục áp dụng
> x_n+1 = x_n + f(x_n) / f'(x_n) vẫn sẽ là x2 = 1/2*x1 + (5/2x1)
> = 161/72

<br>

<a id="node-r5rp9oq"></a>

###### Approximating √5 — rapid convergence
<sub>Xấp xỉ √5 — sự hội tụ nhanh chóng</sub>

<p align="center"><kbd><img src="assets/kckjf0hxi3c.png" width="80%"></kbd></p>

> [!NOTE]
> Và sau vài iteration ta đã thấy sai khác giữa
> sqrt (5) và x_n đã rất nhỏ

<br>

