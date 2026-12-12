## 题面

> [英文第 2 卷 · §102 · 第 2 题 · 原书 PDF 第 326 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s102-problems.tex)

给定任意未扰动度规 $g^{(0)}_{ik}$，求度规发生微小扰动时里奇张量 $R_{ik}$ 的一阶修正。

## 解答

### 解题思路

里奇张量由联络及其导数组成。先把两个度规的联络之差写成度规扰动的背景协变导数，再对它求导并缩并。若要得到混合分量，还需计入用于升指标的逆度规本身的变化。

### 联络和曲率的一阶变化

写成 $g_{ik}=g^{(0)}_{ik}+h_{ik}$，只保留 $h_{ik}$ 的一阶项。以下所有指标升降和协变导数 $\nabla$ 均使用背景度规，记 $h=g^{(0)ik}h_{ik}$。由逆矩阵关系，

$$
g^{ik}=g^{(0)ik}-h^{ik}+O(h^2).
$$

联络之差 $\delta\Gamma^i{}_{kl}$ 是张量。把新度规的相容条件展开到一阶，有

$$
\nabla_l h_{ik}
=g^{(0)}_{pk}\delta\Gamma^p{}_{li}
+g^{(0)}_{ip}\delta\Gamma^p{}_{lk}.
$$

交换三个下标，并利用 $\delta\Gamma^i{}_{kl}=\delta\Gamma^i{}_{lk}$，解得

$$
\delta\Gamma^i{}_{kl}
=\frac12\left(\nabla_l h^i{}_k+\nabla_k h^i{}_l-\nabla^i h_{kl}\right).
$$

采用 $R^i{}_{klm}=\partial_l\Gamma^i{}_{km}-\partial_m\Gamma^i{}_{kl}+\Gamma^i{}_{pl}\Gamma^p{}_{km}-\Gamma^i{}_{pm}\Gamma^p{}_{kl}$ 的曲率号约定。展开曲率时，联络乘积的一阶变化与 $\partial\delta\Gamma$ 合并为背景协变导数，故

$$
\begin{aligned}
\delta R^i{}_{klm}
&=\nabla_l\delta\Gamma^i{}_{km}-\nabla_m\delta\Gamma^i{}_{kl}\\
&=\frac12\big(
\nabla_l\nabla_m h^i{}_k+\nabla_l\nabla_k h^i{}_m-\nabla_l\nabla^i h_{km}\\
&\hspace{3.6em}
-\nabla_m\nabla_l h^i{}_k-\nabla_m\nabla_k h^i{}_l+\nabla_m\nabla^i h_{kl}
\big).
\end{aligned}
$$

### 协变分量及混合分量

里奇张量的缩并是 $R_{ik}=R^l{}_{ilk}$，此处直接缩并一个上指标和一个下指标。代入

$$
\delta\Gamma^l{}_{il}
=\frac12\left(\nabla_l h^l{}_i+\nabla_i h-\nabla^l h_{il}\right)
=\frac12\nabla_i h,
$$

即得

$$
\boxed{\displaystyle
\delta R_{ik}
=\frac12\left(
\nabla_l\nabla_k h^l{}_i+\nabla_l\nabla_i h^l{}_k
-\nabla_l\nabla^l h_{ik}-\nabla_k\nabla_i h
\right).}
$$

前两项的外层导数都是 $\nabla_l$，内层导数分别为 $\nabla_k$ 和 $\nabla_i$。这个次序对任意背景成立。若交换作用在 $h^l{}_i$ 或 $h^l{}_k$ 上的两个协变导数，就会产生背景曲率项。最后一项作用在标量 $h$ 上，两个导数可以交换。

混合分量从 $R_i{}^k=g^{kl}R_{il}$ 展开得到

$$
\boxed{\displaystyle
\delta R_i{}^k=g^{(0)kl}\delta R_{il}-h^{kl}R^{(0)}_{il}.}
$$

第二项来自逆度规的变化，在里奇平坦背景下消失。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The corrections to the Christoffel symbols are expressed in terms of $\delta g_{ik} = h_{ik}$ as

$$
\delta \Gamma_ {k l} ^ {i} = \frac {1}{2} (h _ {k: l} ^ {i} + h _ {l: k} ^ {i} - h _ {k l} ^ {i}; ^ {t}),
$$

which can be verified by direct calculation (all operations of raising and lowering indices, and of covariant differentiation, are done with the metric $g_{ik}^{(0)}$ ). For the corrections to the curvature tensor we find

$$
\delta R _ {k l m} ^ {i} = \frac {1}{2} (h _ {k; m; l} ^ {i} + h _ {m; k; l} ^ {i} - h _ {k m; l} ^ {i}; _ {l} - h _ {k; l; m} ^ {i} - h _ {l; k; m} ^ {i} + h _ {k l; m}).
$$

The corrections to the Ricci tensor are:

$$
\delta R _ {i k} = \delta R _ {i l k} ^ {l} = \frac {1}{2} (h _ {i: k; l} ^ {l} + h _ {k: l; l} ^ {l} - h _ {i k: l} ^ {l}; _ {l} - h _ {; i: k}).\tag{1}
$$

From the relation

$$
R _ {i} ^ {(0) k} + \delta R _ {i} ^ {k} = (R _ {i l} ^ {(0)} + \delta R _ {l l}) (g ^ {(0) k l} - h ^ {k l}),
$$

we have for the corrections to the mixed components $R_{i}^{k}$ :

$$
\delta R _ {i} ^ {k} = g ^ {(0) k l} \delta R _ {i l} - h ^ {k l} R _ {i l} ^ {(0)}.\tag{2}
$$

[Source: The Classical Theory of Fields, §102, Problem 2, English PDF p. 326.]

---
