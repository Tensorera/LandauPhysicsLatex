## 题面

> [中文第 3 卷 · §84 · 第 1 题 · 原书 PDF 第 315 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch11-ex-s84-problems.tex) / [英文第 3 卷 · §84 · 第 1 题 · 原书 PDF 第 341 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch11-ex-s84-problems.tex)

求洪特情形 $b$ 中 $^{3}\Sigma$ 谱项的多重分裂（H. A. Kramers，1929）。

## 解答

### 解题思路

情形 $b$ 中，先固定不含自旋的角动量 $K$，再在该转动态内求自旋–自旋相互作用的矩阵元。把转动平均后的算符写成 $\hat{\mathbf S}\cdot\hat{\mathbf K}$ 的多项式，就可以用总角动量 $J$ 直接求三个分量的能量差。

### 在固定转动态内平均自旋–自旋相互作用

以下角动量算符均以 $\hbar$ 为单位。设 $\mathbf n$ 为沿分子轴的单位矢量，$r_0$ 为平衡核距，$\alpha_{\mathrm e}=\alpha(r_0)$。所求分裂来自
$$
\hat V_{\mathrm{ss}}=\alpha_{\mathrm e}(\mathbf n\cdot\hat{\mathbf S})^2,
\qquad
S=1,\qquad
\hat{\mathbf J}=\hat{\mathbf K}+\hat{\mathbf S}.
$$
在这一阶，转动态的投影只作用于 $\mathbf n$。对 $\Sigma$ 谱项，固定 $K$ 的转动波函数为球谐函数 $Y_{KM_K}$。由旋转对称性，$K\ge 1$ 时对称张量 $n_i n_k$ 在该空间内的投影可写成
$$
\overline{n_i n_k}
=a_K\delta_{ik}
+b_K(\hat K_i\hat K_k+\hat K_k\hat K_i).
$$
由 $\mathbf n^2=1$ 得 $3a_K+2b_K K(K+1)=1$。再取伸展态 $Y_{KK}$。由于 $|Y_{KK}|^2\propto\sin^{2K}\theta$，令 $u=\cos\theta$，可求得
$$
\langle n_z^2\rangle_{KK}
=\frac{\int_{-1}^{1}u^2(1-u^2)^K\,\mathrm du}
{\int_{-1}^{1}(1-u^2)^K\,\mathrm du}
=\frac{1}{2K+3}
=a_K+2b_KK^2.
$$
积分之比可由 $\int_{-1}^{1}\frac{\mathrm d}{\mathrm du}[u(1-u^2)^{K+1}]\,\mathrm du=0$ 得出。联立两式即有
$$
b_K=-\frac{1}{(2K-1)(2K+3)}.
$$
$a_K\delta_{ik}$ 与 $\hat S_i\hat S_k$ 缩并后给出 $a_K S(S+1)$，它对同一 $K$ 的各个 $J$ 分量给出共同位移。

### 求三个分量的间距

记 $\hat X=\hat{\mathbf S}\cdot\hat{\mathbf K}$。自旋算符与转动角动量算符彼此对易，但同一种角动量的不同分量一般不对易。对重复的笛卡儿指标求和，有
$$
\hat S_i\hat S_k\hat K_i\hat K_k=\hat X^2,
$$
以及
$$
\begin{aligned}
\hat S_i\hat S_k\hat K_k\hat K_i
&=\hat X^2-i\epsilon_{ik\ell}\hat S_i\hat S_k\hat K_\ell\\
&=\hat X^2-\frac{i}{2}\epsilon_{ik\ell}
[\hat S_i,\hat S_k]\hat K_\ell\\
&=\hat X^2+\hat X.
\end{aligned}
$$
最后一步用了 $[\hat S_i,\hat S_k]=i\epsilon_{ikm}\hat S_m$ 和 $\sum_{i,k}\epsilon_{ik\ell}\epsilon_{ikm}=2\delta_{\ell m}$。因此，造成分裂的能量为
$$
-\frac{\alpha_{\mathrm e}(2X_J^2+X_J)}{(2K-1)(2K+3)},
\qquad
X_J=\frac{J(J+1)-K(K+1)-2}{2}.
$$
对 $J=K+1,K,K-1$，$X_J$ 分别为 $K,-1,-(K+1)$。以固定 $K$ 下的 $J=K$ 分量为参照，代入得到
$$
\boxed{
E_{J=K+1}-E_{J=K}=-\alpha_{\mathrm e}\frac{K+1}{2K+3},
\qquad
E_{J=K-1}-E_{J=K}=-\alpha_{\mathrm e}\frac{K}{2K-1}
}
\qquad(K\ge 1).
$$
当 $K=0$ 时，角动量相加只允许 $J=1$，所以没有三个分量之间的分裂。此时转动平均为 $\overline{n_i n_k}=\delta_{ik}/3$，该分量的自旋–自旋能量位移为 $2\alpha_{\mathrm e}/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required splitting is determined by the operator (84.7), which must be averaged with respect to the rotation of the molecule. We write it in the form $\alpha_{\sigma}n_{t|k}\hat{S}_{t}\hat{S}_{k}$ , where $\alpha_{\sigma} = \alpha(r_0)$ . Since the vector $\hat{S}$ is conserved, only the products $n_{t|k}$ need be averaged. According to the formula derived in §29, Problem, we have

$$
\overline {{{n _ {i} n _ {k}}}} = - \frac {\hat {K} _ {i} \hat {K} _ {k} + \hat {K} _ {k} \hat {K} _ {i}}{(2 K - 1) (2 K + 3)} + \dots ;
$$

here we have not written out the terms proportional to $\delta_{tk}$ whose contribution to the energy is independent of J and therefore does not cause any splitting of the type under consideration. Thus the splitting is given by the operator

$$
- \frac {\alpha_ {e}}{(2 K - 1) (2 K + 3)} \hat {S} _ {i} \hat {S} _ {k} (\hat {K} _ {i} \hat {K} _ {k} + \hat {K} _ {k} \hat {K} _ {i})
$$

Since $\hat{\mathbf{S}}$ commutes with $\hat{\mathbf{K}}$ .

$$
\hat {S} _ {i} \hat {S} _ {k} \hat {K} _ {i} \hat {K} _ {k} = \hat {S} _ {i} \hat {K} _ {i} S _ {k} \hat {K} _ {k} = (S. K) ^ {2},
$$

where the eigenvalue S. K is given by (84.4). We also have

$$
\begin{array}{r l} \hat {S} _ {i} \hat {S} _ {k} \hat {K} _ {k} \hat {K} _ {i} & = \hat {S} _ {i} \hat {S} _ {k} \hat {K} _ {i} \hat {K} _ {k} + i \hat {S} _ {i} \hat {S} _ {k} e _ {i k l} \hat {K} _ {l} \\ & = (\mathbf {S . K}) ^ {2} - \frac {1}{2} (\hat {S} _ {i} \hat {S} _ {k} - \hat {S} _ {k} \hat {S} _ {i}) i e _ {i k l} \hat {K} _ {l} \\ & = (\mathbf {S . K}) ^ {2} + \frac {1}{2} e _ {i k l} e _ {i k m} \hat {S} _ {m} \hat {K} _ {l} \\ & = (\mathbf {S . K}) ^ {2} + \mathbf {S . K}. \end{array}
$$

The values $J = K, K \pm 1$ correspond to the three components $E_K$ of $t^1 e$ triplet $^3\Sigma (S = 1)$ . For the intervals between these components we find

$$
E _ {K + 1} - E _ {K} = - x _ {t} \frac {K + 1}{2 K + 3}, \quad E _ {K - 1} - E _ {K} = - x _ {t} \frac {K}{2 K - 1}.
$$

[Source: Quantum Mechanics, §84, Problem 1, English PDF pp. 341–342.]

---
