# Ps1

📊 **Progress:** `1` Notes | `2` Screenshots

---
<a id="node-g24r6xu"></a>

<br>

<a id="node-0pvbfce"></a>

## Linear Classifiers Logistic Regression and GDA

<p align="center"><kbd><img src="assets/f41ab2xntgg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zk9on9gu6a.png" width="80%"></kbd></p>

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
> J(𝛉) =  -(1/n) Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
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
> ∇\[𝐲ᵀlog\[σ(𝐗𝛉)\]\]

<br>

