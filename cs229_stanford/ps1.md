# Ps1

📊 **Progress:** `1` Notes | `3` Screenshots | `1` AI Reviews

---
<a id="node-g24r6xu"></a>

<br>

<a id="node-0pvbfce"></a>

## Linear Classifiers Logistic Regression and GDA

<p align="center"><kbd><img src="assets/f41ab2xntgg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zk9on9gu6a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iw77tlfuss.png" width="80%"></kbd></p>

> [!NOTE]
> J(𝛉):
>
>
>
> Logistic regression:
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
> P(Y1=y1,Y2=y2,...Yn=yn|𝐱1,𝐱2,..., 𝛉) = Πi P(Yi=yi|𝐱i, 𝛉)
>
>
>
> = Πi P(Yi=yi|𝐱i, 𝛉) = Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)
>
>
>
> L(𝛉|𝒟) = Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)
>
>
>
> log L(𝛉|𝒟) = l(𝛉) = log \[Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)\]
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
> Negative log likelihood: - Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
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
> J(𝛉) = c 𝐲ᵀlog\[σ(𝐗𝛉)\] + c(𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> ∇J(𝛉) = c ∇\[𝐲ᵀlog\[σ(𝐗𝛉)\]\] + c ∇\[(𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> ∇\[g(𝛉)\], g(𝛉) = 𝐲ᵀlog\[σ(𝐗𝛉)\]
>
>
>
> đặt, 𝐯 = 𝐗𝛉, 𝐡 = σ(𝐗𝛉) = σ(𝐯), 𝐮 = log\[σ(𝐗𝛉)\] = log 𝐡, g = 𝐲ᵀ𝐮
>
>
>
> dg = g(𝐮 + d𝐮) - g(𝐮) = 𝐲ᵀd𝐮
>
>
>
> d𝐮 = log (𝐡 + d𝐡) - log 𝐡 = \[dh1/h1, dh2/h2,...\]ᵀ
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
> dhi?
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
> dvi?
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
> ---
>
>
>
> Xét ∇\[q\], q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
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
> q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\] = (𝟏-𝐲)ᵀ𝐤
>
>
>
> dq = (𝟏-𝐲)ᵀ(𝐤 + d𝐤) - (𝟏-𝐲)ᵀ𝐤 = (𝟏-𝐲)ᵀ𝐤 + (𝟏-𝐲)ᵀd𝐤 - (𝟏-𝐲)ᵀ𝐤
>
>
>
> = (𝟏-𝐲)ᵀd𝐤
>
>
>
> d𝐤?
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
> ⇒ dq =  (𝟏-𝐲)ᵀd𝐤 = (1-y1) × dr1/r1 + (1-y2) × dr2/r2 + ...
>
>
>
> = Σi (1-yi) dri/ri = Σi \[(1-yi)/ri\] dri
>
>
>
>  dri?
>
>
>
> ri = 1 - hi ⇒ dri = - dhi
>
>
>
> dhi?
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
>  dvi?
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
> dq = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉
>
>
>
> ---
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

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=G3GpchlN0EI)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã tự dẫn xuất chi tiết từ hàm mất mát qua đạo hàm bậc 1, ma trận Hessian và chứng minh đầy đủ tính bán xác định dương (PSD).
>
> **✓ Strengths**
> - Sử dụng vi phân ma trận (differential calculus) rất mạch lạc để tìm gradient và Hessian.
> - Ráp hằng số c = -1/n chuẩn xác khi chuyển đổi dấu sang Hessian dương.
> - Chứng minh tính bán xác định dương zᵀHz ≥ 0 chặt chẽ qua phân tích đại số zᵀx_i x_iᵀz = (x_iᵀz)² ≥ 0 và tính chất hàm sigmoid.
>
> **💡 Deeper notes**
> - Về mặt ký hiệu ma trận toàn phần, Hessian có thể được biểu diễn gọn gàng dưới dạng H = (1/n) Xᵀ D X, trong đó D là ma trận đường chéo với các phần tử D_ii = σ(θᵀx_i)(1 - σ(θᵀx_i)).
> - Nếu ma trận dữ liệu X có đủ hạng (full column rank), Hessian sẽ là xác định dương chặt (positive definite, H ≻ 0), hàm mất mát khi đó lồi nghiêm ngặt (strictly convex) và nghiệm cực tiểu toàn cục là duy nhất.

<br>

