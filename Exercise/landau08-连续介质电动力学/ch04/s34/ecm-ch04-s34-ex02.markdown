## 题面

> [中文第 8 卷 · §34 · 第 2 题 · 原书 PDF 第 176 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 2 题 · 原书 PDF 第 138 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

求由圆截面细导线弯成的圆环的自感。导线横截面半径为 $a$，圆环轴线的半径为 $b$，且 $a\ll b$。导线材料的磁导率为 $\mu_i$，周围介质的磁导率为 $\mu_e=1$，采用高斯单位制。沿用第 1 题的细线近似与截面内均匀电流分布。

## 解答

### 解题思路

前题把外部自感写成对回路上点对的积分，距离下限是 $a/2$。在圆环上，弦长和两个切向线元的夹角都只由两点的中心角决定，因此固定其中一点即可算出内层积分。

### 计算外部自感

前题的外部自感为

$$
L_e\simeq\iint_{R>a/2}\frac{\mathrm d\boldsymbol l\cdot\mathrm d\boldsymbol l'}{R}.
$$

令 $\varphi$ 为两点间的较小中心角，范围为 $0\leq\varphi\leq\pi$。圆环几何给出

$$
R=2b\sin\frac{\varphi}{2},
\qquad
\mathrm d\boldsymbol l\cdot\mathrm d\boldsymbol l'
=\mathrm dl\,\mathrm dl'\cos\varphi.
$$

固定第一个点后，第二个点可沿顺时针或逆时针走到给定的角距，每侧都有 $\mathrm dl'=b\,\mathrm d\varphi$。对第一个点的积分给出周长 $2\pi b$，于是

$$
L_e\simeq 4\pi b\int_{\varphi_0}^{\pi}
\frac{\cos\varphi}{2\sin(\varphi/2)}\,\mathrm d\varphi,
\qquad
2b\sin\frac{\varphi_0}{2}=\frac a2.
$$

令 $u=\varphi/2$，则 $\cos\varphi=1-2\sin^2u$，上式积分化为

$$
\int_{\varphi_0/2}^{\pi/2}(\csc u-2\sin u)\,\mathrm du
=\left[\ln\tan\frac u2+2\cos u\right]_{\varphi_0/2}^{\pi/2}.
$$

因此

$$
L_e\simeq4\pi b
\left[-\ln\tan\frac{\varphi_0}{4}-2\cos\frac{\varphi_0}{2}\right].
$$

由截断条件，$\varphi_0=2\arcsin(a/4b)\simeq a/(2b)$。保留细线近似中的对数项和常数项，有

$$
L_e\simeq4\pi b\left(\ln\frac{8b}{a}-2\right).
$$

### 加上内部自感

圆环全长为 $2\pi b$，所以第 1 题所得的内部自感为 $L_i=\pi b\mu_i$。两项相加得到

$$
L\simeq4\pi b\left(\ln\frac{8b}{a}-2+\frac{\mu_i}{4}\right).
$$

特别地，当 $\mu_i=1$ 时，

$$
L\simeq4\pi b\left(\ln\frac{8b}{a}-\frac74\right).
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The integrand in (2), Problem 1, depends only on the central angle $\phi$ subtended by the chord $R$ and $R = 2b\sin \frac{1}{2}\phi$ , while $\mathrm{d}\mathbf{l} \cdot \mathrm{d}\mathbf{l}' = \mathrm{d}l\mathrm{d}l' \cos \phi$ . Hence

$$
L _ {e} = 2 \int_ {\phi_ {0}} ^ {n} \frac {\cos \phi \cdot 2 \pi b \cdot b \mathrm{d} \phi}{2 b \sin \frac {1}{2} \phi} = 4 \pi b [ - \log \tan \frac {1}{4} \phi_ {0} - 2 \cos \frac {1}{2} \phi_ {0} ].
$$

The lower limit of integration is determined from $2b\sin \frac{1}{2}\phi_0 = \frac{1}{2} a$ , whence $\phi_0 \cong a / 2b$ . Substituting this value and adding $L_i = \pi b\mu_i$ , we have to the required accuracy

$$
{\cal L} = 4 \pi b [ \log (8 b / a) - 2 + \frac {1}{4} \mu_ {i} ].
$$

In particular, for $\mu_{i} = 1$ we obtain

$$
L = 4 \pi b [ \log (8 b / a) - (7 / 4) ].
$$

<!-- Source footnote, PDF p. 137 -->
$\dagger$ In Problems 1–6 we assume $\mu_{e}=1$ .

---
