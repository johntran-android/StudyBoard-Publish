# Ps1

📊 **Progress:** `1` Notes | `4` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**2 note · 1 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [Linear Classifiers Logistic Regression and GDA](#node-0pvbfce) | [▶ Video 1](https://youtu.be/G3GpchlN0EI)<br><sub>Làm sao chứng minh hàm loss của Logistic Regression là hàm lồi?</sub> |
| 2 | [Logistic Regression via Newton's Method](#node-q2j3572) |  |

---

<a id="node-g24r6xu"></a>

<br>

<a id="node-0pvbfce"></a>

## Linear Classifiers Logistic Regression and GDA

> ▶ **Video 1/1** bắt đầu ở note này (note 1/2) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/f41ab2xntgg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zk9on9gu6a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iw77tlfuss.png" width="80%"></kbd></p>

> [!NOTE]
> Xây dựng lại hàm J(𝛉):
>
> Trước tiên, ôn lại logistic regression model:
>
>
>
> 𝐱1, 𝐱2,...𝐱n là vector đã biết
>
>
>
> y1,y2,....yn là observed values của Y1,Y2,...độc lập, \~ Bern(σ(𝛉ᵀ𝐱i))
>
>
>
> ---
>
>
>
> Joint pmf của Y1, Y2,....:
>
>
>
> P(Y1=y1,Y2=y2,...Yn=yn|𝐱1,𝐱2,..., 𝛉) = Πi P(Yi=yi|𝐱i, 𝛉)
>
>
>
> = Πi P(Yi=yi|𝐱i, 𝛉) = Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)
>
>
>
> Lắp data vào thì có hàm chỉ còn theo 𝛉, chính là likelihood function:
>
>
>
> L(𝛉|𝒟) = Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)
>
>
>
> ---
>
>
>
> Maximize likelihood tương đương maximize log likelihood:
>
>
>
> l(𝛉) = log L(𝛉|𝒟) = l(𝛉) = log \[Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)\]
>
>
>
> = Σi log \[\[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)\]
>
>
>
> = Σi {log \[σ(𝛉ᵀ𝐱i)^yi\] + log \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)}
>
>
>
> = Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> ---
>
>
>
> Maximize log likelihood lại tương đương minimize negative log likelihood:
>
>
>
> Negative log likelihood: - Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> (Đây cũng là binary cross entropy loss function)
>
>
>
> Nhân với 1/n ta có hàm J:
>
>
>
> J(𝛉) = -(1/n) Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> ---
>
>
>
> Kế hoạch: Hessian của J, tức ∇²J(𝛉) chính là matrix đạo hàm cấp hai của J(𝛉), và cũng là matrix đạo hàm cấp 1 (gọi là Jacobian) của hàm ∇J(𝛉). Nên ta sẽ đi tìm gradient ∇J(𝛉), rồi tìm Jacobian của nó, thì chính là Hessian của J.
>
>
>
> Trong note này, mình sẽ thử làm theo lối sau: vector hóa (vectorization) hàm J, rồi dùng cách làm vi phân để tìm ∇J và ∇²J.
>
>
>
> ---
>
>
>
>
>
> Vectorization J(𝛉): (thể hiện nó vector matrix)
>
>
>
> J(𝛉) = c Σi {yi log \[σ(𝛉ᵀ𝐱i)\]} + c Σi {(1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> Xét Σi {yi log \[σ(𝛉ᵀ𝐱i)\]} = 𝐲ᵀ log\[σ(𝐗𝛉)\]
>
>
>
> Xét Σi {(1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]} = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Vậy J(𝛉) = c 𝐲ᵀlog\[σ(𝐗𝛉)\] + c(𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> (ở đâu ra cái này mình có giải thích chi tiết trong video)
>
>
>
> ---
>
>
>
> Tiếp, theo cách làm vi phân để tìm ∇J. Nguyên tắc là thế này: với f(𝐱) là hàm vector → scalar, thì 𝐱 là vector, nên d𝐱 cũng là vector, và f là scalar nên df cũng là scalar. Và nguyên tắc của đạo hàm là df = linear operator act on d𝐱, thì trong trường hợp này, linear operator act on vector d𝐱 để ra được scalar df thì chỉ có thể là tích vô hướng của d𝐱 với vector nào đó, và vector đó chính là gradient. Nên chỉ cần đưa df về dạng vector nào đó tích vô hướng với d𝐱 thì vector đó chính là gradient.
>
>
>
> Và một ý quan trọng: trong quá trình đó, ta có thể bỏ các term bậc cao, ví dụ d𝐱ᵀ𝛉d𝐱. Đây cũng là lí do mà khi bên dưới ở chỗ d𝐮 = log (𝐡 + d𝐡) - log 𝐡 ≈ \[dh1/h1, dh2/h2,...\]ᵀ, mình dùng log(1 + ε) ≈ ε
>
>
>
> ---
>
>
>
> Đặt c = -1/n
>
>
>
> J(𝛉) = c \[𝐲ᵀlog\[σ(𝐗𝛉)\] + (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Đặt g(𝛉) = 𝐲ᵀlog\[σ(𝐗𝛉)\], q(𝛉) = \[(𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Ta đi tìm đạo hàm theo 𝛉 của từng hàm.
>
>
>
> (đây là điểm trong video mình đã kết luận rằng không cần thiết, cứ làm luôn một lần cũng được, khỏi phải tách)
>
>
>
> ---
>
> ∇\[g(𝛉)\]:
>
>
>
> như đã nói, ta cũng cố đưa về kết quả dg = \[vector nào đó\]ᵀ d𝛉, trong video, lúc đầu cố làm với 𝛉 ngay (nhưng bế tắc, sau đó nghĩ đến việc đặt biết trung gian, là bước đi hợp lí hơn)
>
>
>
> Đặt, 𝐯 = 𝐗𝛉, 𝐡 = σ(𝐗𝛉) = σ(𝐯), 𝐮 = log\[σ(𝐗𝛉)\] = log 𝐡, g = 𝐲ᵀ𝐮
>
>
>
> dg = g(𝐮 + d𝐮) - g(𝐮) = 𝐲ᵀd𝐮
>
>
>
> d𝐮 = log (𝐡 + d𝐡) - log 𝐡 ≈ \[dh1/h1, dh2/h2,...\]ᵀ
>
>
>
> ⇒ dg = y1 × dh1/h1 + y2 × dh2/h2 + ....
>
>
>
> = (y1/h1) dh1 + (y2/h2) dh2 + ...
>
>
>
> = Σi (yi/hi) dhi
>
>
>
> Việc tiếp theo là tìm dhi?
>
>
>
> hi = σ(vi) ⇒ dhi = σ'(vi) dvi
>
>
>
> ..= Σi (yi/hi) σ'(vi) dvi
>
>
>
> Việc tiếp theo là tìm dvi?
>
>
>
> vi = 𝛉ᵀ𝐱i ⇒ dvi = (𝛉+d𝛉)ᵀ𝐱i - 𝛉ᵀ𝐱i = 𝛉ᵀ𝐱i + d𝛉ᵀ𝐱i - 𝛉ᵀ𝐱i = d𝛉ᵀ𝐱i = 𝐱iᵀd𝛉
>
>
>
> ..= Σi (yi/hi) σ'(vi) 𝐱iᵀd𝛉
>
>
>
> Tới đây ta đã có: dg = Σi (yi/hi) σ'(vi) 𝐱iᵀd𝛉
>
>
>
> = Σi (yi/σ(𝛉ᵀ𝐱i)) σ(𝛉ᵀ𝐱i)(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉
>
>
>
> = Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉
>
>
>
> = y1(1- σ(𝛉ᵀ𝐱1)) 𝐱1ᵀd𝛉 + y2(1- σ(𝛉ᵀ𝐱2)) 𝐱2ᵀd𝛉 + ...
>
>
>
> = \[y1(1- σ(𝛉ᵀ𝐱1)) 𝐱1 + y2(1- σ(𝛉ᵀ𝐱2)) 𝐱2 + ...\]ᵀ d𝛉
>
>
>
> (Khúc này cố gắng thử xem có thể thu gọn cái này thành dạng matrix x vector gì đó ko, tức là bỏ cái sum đi, nhưng mà ko được, nên tạm dừng ở đây, để đi tính ∇q(𝛉).
>
>
>
> Tuy vậy cũng đã làm xong: vì dg = Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉, đưa d𝛉 ra làm thừa số chung, ta có:
>
>
>
> = \[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀ\]d𝛉
>
>
>
> = \[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱i\]ᵀd𝛉 (dưa dấu transpose ra, ý là kiểu như: (aᵀ + bᵀ) = (a + b)ᵀ
>
>
>
> Tới đây ta đã có dạng dg = \[vector nào đó\]ᵀd𝛉 nên vector đó, Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱i, chính là gradient.
>
>
>
> ∇g(𝛉) = \[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱i\]
>
>
>
> ---
>
>
>
> Xét ∇q(𝛉) với q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Có kinh nghiệm rồi, làm tương tự thôi, đặt biến trung gian:
>
>
>
> 𝐯 = 𝐗𝛉
>
>
>
> 𝐡 = σ(𝐗𝛉) = σ(𝐯)
>
>
>
> 𝐫 = 𝟏-σ(𝐗𝛉) = 𝟏 - 𝐡
>
>
>
> 𝐤 = log\[𝟏-σ(𝐗𝛉)\] = log 𝐫
>
>
>
> ⇒ q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\] = (𝟏-𝐲)ᵀ𝐤
>
>
>
> ⇒ dq = (𝟏-𝐲)ᵀ(𝐤 + d𝐤) - (𝟏-𝐲)ᵀ𝐤 = (𝟏-𝐲)ᵀ𝐤 + (𝟏-𝐲)ᵀd𝐤 - (𝟏-𝐲)ᵀ𝐤
>
>
>
> = (𝟏-𝐲)ᵀd𝐤
>
>
>
> ---
>
>
>
> Tìm d𝐤?
>
>
>
> 𝐤 = log 𝐫 ⇒ d𝐤 = log (𝐫 + d𝐫) - log 𝐫
>
>
>
> = (dr1/r1, dr2/r2,....)ᵀ
>
>
>
> ⇒ dq = (𝟏-𝐲)ᵀd𝐤 = (1-y1) × dr1/r1 + (1-y2) × dr2/r2 + ...
>
>
>
> = Σi (1-yi) dri/ri = Σi \[(1-yi)/ri\] dri
>
>
>
> ---
>
>
>
> Đến đây cần tìm dri?
>
>
>
> ri = 1 - hi ⇒ dri = - dhi
>
>
>
> Đến đây cần tìm dhi?
>
>
>
> hi = σ(vi) ⇒ dhi = σ'(vi) dvi = σ(vi)\[1-σ(vi)\] dvi
>
>
>
>  .. dq = -Σi \[(1-yi)/ri\] σ(vi)\[1-σ(vi)\] dvi
>
>
>
>  Đến đây cần tìm dvi?
>
>
>
> vi(𝛉) = 𝛉ᵀ𝐱i ⇒ dvi = vi(𝛉+d𝛉) - vi(𝛉) = (𝛉+d𝛉)ᵀ𝐱i - 𝛉ᵀ𝐱i
>
>
>
> = 𝛉ᵀ𝐱i + d𝛉ᵀ𝐱i - 𝛉ᵀ𝐱i = d𝛉ᵀ𝐱i = 𝐱iᵀd𝛉
>
>
>
> .. ⇒ dq = -Σi \[(1-yi)/ri\] σ(vi)\[1-σ(vi)\] 𝐱iᵀd𝛉
>
>
>
> = -Σi \[(1-yi)/(1 - σ(vi))\] σ(vi)\[1-σ(vi)\] 𝐱iᵀd𝛉
>
>
>
> = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉
>
>
>
> Vậy, ta có:
>
>
>
> dq = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉 = \[-Σi (1-yi) σ(vi) 𝐱iᵀ\]d𝛉 = \[-Σi (1-yi) σ(vi) 𝐱i\]ᵀd𝛉
>
>
>
> ⇒ ∇q(𝛉) = -Σi (1-yi) σ(vi) 𝐱i
>
>
>
> ---
>
>
>
>  Quay lại hàm J, ở đây có thể dùng ∇J = c ∇g + c ∇q luôn, nhưng khúc này mình lại xài dg, dq, để có dJ, thật ra hơi thừa chỗ này.
>
>
>
> J(𝛉) = c \[𝐲ᵀlog\[σ(𝐗𝛉)\] + (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
>  g = 𝐲ᵀlog\[σ(𝐗𝛉)\]; q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> dg = Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉
>
>
>
> dq = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉
>
>
>
> dJ = c(dg + dq) = c(Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉 -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉)
>
>
>
> = c\[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀ - Σi (1-yi) σ(vi) 𝐱iᵀ\]d𝛉
>
>
>
> dJ = c \[𝐗ᵀ(𝐲 - 𝐡)\]ᵀd𝛉
>
>
>
> ⇒ ∇J(𝛉) = c𝐗ᵀ(𝐲 - σ(𝐗𝛉))
>
>
>
> ---
>
>
>
> Đi tìm Jacobian của hàm vector - vector ∇J(𝛉), nó cũng chỉ là 1 hàm số thôi
>
>
>
> Đặt 𝐯 = 𝐗𝛉
>
>
>
> 𝐡 = σ(𝐗𝛉) = σ(𝐯)
>
>
>
> ∇J = c𝐗ᵀ(𝐲 - 𝐡)
>
>
>
> d∇J = ∇J(𝐡 + d𝐡) - ∇J(𝐡)
>
>
>
> = c𝐗ᵀ(𝐲 - (𝐡 + d𝐡)) - c𝐗ᵀ(𝐲 - 𝐡)
>
>
>
> = -c𝐗ᵀd𝐡
>
>
>
> d𝐡?
>
>
>
> 𝐡 = σ(𝐯) ⇒ d𝐡 = \[σ'(v1)dv1, σ'(v2)dv2,....\]ᵀ
>
>
>
> ⇒ d∇J = -c𝐗ᵀd𝐡
>
>
>
> = -c\[σ'(v1) dv1 𝐱1 + σ'(v2) dv2 𝐱2 + ... \]
>
>
>
> = -c Σi σ'(vi) dvi 𝐱i
>
>
>
> dvi?
>
>
>
> vi = 𝛉ᵀ𝐱i ⇒ dvi = (𝛉+d𝛉)ᵀ𝐱i - 𝛉ᵀ𝐱i = d𝛉ᵀ𝐱i = 𝐱iᵀd𝛉
>
>
>
> ⇒ d∇J = -c Σi σ'(vi) 𝐱iᵀd𝛉 𝐱i
>
>
>
> = -c Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱iᵀd𝛉 𝐱i
>
>
>
> = -c Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀd𝛉
>
>
>
> ⇒ Hessian = -c Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀ
>
>
>
> = (1/n) Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀ
>
>
>
> ---
>
>
>
> Chứng minh Hessian positive semi definite:
>
>
>
> zᵀAz ≥ 0 với mọi z ⇒ A p.s.d
>
>
>
> Xét 𝐳ᵀ\[(1/n) Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀ\]𝐳
>
>
>
> = 𝐳ᵀ\[(1/n) Σi αi 𝐱i𝐱iᵀ\]𝐳 (với αi = σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\])
>
>
>
> = (1/n)𝐳ᵀ\[ Σi αi 𝐱i𝐱iᵀ𝐳\]
>
>
>
> = (1/n) Σi αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với mọi 𝐳?
>
>
>
> αi = σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] ≥ 0 do 0 &lt; σ(𝛉ᵀ𝐱i) &lt; 1
>
>
>
> Xét 𝐳ᵀ𝐱i𝐱iᵀ𝐳 = (𝐳ᵀ𝐱i) (𝐱iᵀ𝐳) = (𝐱iᵀ𝐳)² ≥ 0
>
>
>
> ⇒ αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với i
>
>
>
> ⇒ Σi αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với mọi 𝐳
>
>
>
> ⇒ (1/n) Σi αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với mọi 𝐳
>
>
>
> ⇒ 𝐳ᵀ ∇²J(𝛉) 𝐳 ≥ 0 với mọi 𝐳 ⇒ ∇²J(𝛉) positive semi definite

📹 [Xem video trên YouTube](https://youtu.be/G3GpchlN0EI)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự xây dựng lại toàn bộ từ hàm log-likelihood đến gradient, Hessian bằng phương pháp vi phân (differential) và chứng minh hoàn chỉnh tính bán xác định dương.
>
> **✓ Strengths**
> - Diễn giải mạch lạc nguồn gốc của hàm mất mát logistic regression từ nguyên lý Maximum Likelihood Estimation (MLE).
> - Sử dụng phương pháp vi phân cấp một và cấp hai (differential approach) rất thông minh và biến đổi chính xác đại số ma trận/vector.
> - Chứng minh chặt chẽ Hessian là ma trận bán xác định dương (PSD) thông qua dạng toàn phương z^T H z >= 0.
>
> **💡 Deeper notes**
> - Hessian có thể được thu gọn ở dạng ma trận thuần túy: H = (1/n) X^T D X, với D là ma trận đường chéo có D_ii = σ(θ^T x_i)(1 - σ(θ^T x_i)). Khi đó z^T H z = (1/n) (Xz)^T D (Xz) >= 0 ngay lập tức vì D có các phần tử trên đường chéo luôn dương.
> - Ở bước vi phân vi = x_i^T θ, quy ước x_i là vector cột thì dòng thứ i của ma trận X là x_i^T (tức X ∈ R^{n × d}).

<br>

<a id="node-q2j3572"></a>

### Logistic Regression via Newton's Method

<p align="center"><kbd><img src="assets/s4c07jdxrcq.png" width="80%"></kbd></p>

<br>

