## 题面

> [中文第 2 卷 · §63 · 第 1 题 · 原书 PDF 第 196 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s63-problems.tex) / [英文第 2 卷 · §63 · 第 1 题 · 原书 PDF 第 175 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s63-problems.tex)

在高斯单位制中，通过对推迟势公式（62.9）—（62.10）积分，推导沿给定轨道运动的点电荷的李纳–维谢尔势。

## 解答

### 解题思路

先用一个时间 $\delta$ 函数把源时刻独立出来，再用点电荷的空间 $\delta$ 函数完成空间积分。剩下的时间积分要求解推迟时刻，并对光传播条件求导，这个导数给出势的额外分母。

### 写出点电荷的推迟积分

设电荷为 $e$，轨道为 $\boldsymbol r_0(\tau)$，速度为 $\boldsymbol v(\tau)=\mathrm{d}\boldsymbol r_0/\mathrm{d}\tau$。在固定源时刻 $\tau$，电荷与电流密度为

$$
\rho(\boldsymbol r',\tau)
=e\,\delta^{(3)}\bigl(\boldsymbol r'-\boldsymbol r_0(\tau)\bigr),
\qquad
\boldsymbol j(\boldsymbol r',\tau)=\rho(\boldsymbol r',\tau)\boldsymbol v(\tau).
$$

令 $s=|\boldsymbol r-\boldsymbol r'|$。把高斯单位制下的标势和矢势合写为

$$
\begin{pmatrix}\varphi(\boldsymbol r,t)\\ \boldsymbol A(\boldsymbol r,t)\end{pmatrix}
=\int\mathrm{d}^3r'\int\mathrm{d}\tau\,
\frac{1}{s}
\begin{pmatrix}
\rho(\boldsymbol r',\tau)\\
\boldsymbol j(\boldsymbol r',\tau)/c
\end{pmatrix}
\delta\left(\tau-t+\frac{s}{c}\right).
$$

在 $\boldsymbol r'$ 固定时，时间 $\delta$ 函数把源取在 $\tau=t-s/c$，所以积分中的密度以 $\tau$ 为时间自变量。现在先利用空间 $\delta$ 函数令 $\boldsymbol r'=\boldsymbol r_0(\tau)$，并定义

$$
\boldsymbol R(\tau)=\boldsymbol r-\boldsymbol r_0(\tau),
\quad R(\tau)=|\boldsymbol R(\tau)|,
\quad \boldsymbol n(\tau)=\frac{\boldsymbol R(\tau)}{R(\tau)},
\quad F(\tau)=\tau-t+\frac{R(\tau)}{c}.
$$

两种势于是化为

$$
\begin{pmatrix}\varphi\\ \boldsymbol A\end{pmatrix}
=e\int \frac{\mathrm{d}\tau}{R(\tau)}
\begin{pmatrix}1\\ \boldsymbol v(\tau)/c\end{pmatrix}
\delta(F(\tau)).
$$

### 时间积分与推迟时刻

推迟时刻 $t_{\rm r}$ 满足

$$
t-t_{\rm r}=\frac{R(t_{\rm r})}{c}.
$$

在观察点位于世界线之外且推迟根存在时，由 $\mathrm{d}\boldsymbol R/\mathrm{d}\tau=-\boldsymbol v$ 可得

$$
\frac{\mathrm{d}R}{\mathrm{d}\tau}=-\boldsymbol n\cdot\boldsymbol v,
\qquad
F'(\tau)=1-\frac{\boldsymbol n(\tau)\cdot\boldsymbol v(\tau)}{c}.
$$

对亚光速电荷，光信号到达时刻 $\tau+R(\tau)/c$ 随发射时刻严格递增，故推迟根唯一，且 $F'(t_{\rm r})>0$。一般的单根换元公式为 $\delta(F(\tau))=\delta(\tau-t_{\rm r})/|F'(t_{\rm r})|$。本题中导数为正，因此应用公式后有

$$
\varphi(\boldsymbol r,t)=
\left.\frac{e}{R(1-\boldsymbol n\cdot\boldsymbol v/c)}\right|_{t_{\rm r}},
\qquad
\boldsymbol A(\boldsymbol r,t)=
\left.\frac{e\,\boldsymbol v/c}{R(1-\boldsymbol n\cdot\boldsymbol v/c)}\right|_{t_{\rm r}}.
$$

所有源量均在同一个推迟时刻取值。电荷静止时，结果化为 $\varphi=e/R$ 和 $\boldsymbol A=\boldsymbol 0$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We write formula (62.8) in the form:

$$
\phi (\mathbf {r}, t) = \int \int \frac {\varrho (\mathbf {r} ^ {\prime} , t)}{| \mathbf {r} - \mathbf {r} ^ {\prime} |} \delta \left(\tau - t + \frac {1}{c} | \mathbf {r} - \mathbf {r} ^ {\prime} |\right) d \tau d V ^ {\prime}
$$

(and similarly for $\mathbf{A}(\mathbf{r},t)$ ), introducing the additional delta function and thus eliminating the implicit arguments in the function $\varrho$ . For a point charge, moving in a trajectory $\mathbf{r} = \mathbf{r}_0(t)$ , we have:

$$
\varrho (\mathbf {r} ^ {\prime}, \tau) = e \delta [ \mathbf {r} ^ {\prime} - \mathbf {r} _ {0} (\tau) ].
$$

Substituting this expression and integrating over $dV'$ , we get:

$$
\phi (\mathbf {r}, t) = e \int \frac {d \tau}{| \mathbf {r} - \mathbf {r} _ {0} (\tau) |} \delta \left[ \tau - t + \frac {1}{c} | \mathbf {r} - \mathbf {r} _ {0} (\tau) | \right].
$$

The $\tau$ integration is done using the formula

$$
\delta [ F (\tau) ] = \frac {\delta (\tau - t ^ {\prime})}{F ^ {\prime} (t ^ {\prime})}
$$

[where $t'$ is the root of $F(t') = 0$ ], and gives formula (63.5).

[Source: The Classical Theory of Fields, §63, Problem 1, English PDF p. 175.]

---
