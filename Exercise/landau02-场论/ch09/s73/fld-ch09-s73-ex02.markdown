## 题面

> [中文第 2 卷 · §73 · 第 2 题 · 原书 PDF 第 234 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s73-problems.tex) / [英文第 2 卷 · §73 · 第 2 题 · 原书 PDF 第 208 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s73-problems.tex)

求运动电荷在某一给定发射时刻的辐射强度为零的方向。该时刻粒子的速度为 $\mathbf v$，加速度为 $\mathbf w$。图15对应速度、加速度与观察方向的几何关系。

![原书图 15](<../../../../ConvertedLatex(CN)/02The Classical Theory of Fields/images/p0235-1295.jpg>)

## 解答

### 解题思路

辐射强度是辐射场振幅的平方，因此只需求远区电场的分子何时为零。展开其中的三重叉积，可将条件化为一条直线与单位球面的两个交点。

### 求出两个零辐射方向

设 $\boldsymbol\beta=\mathbf v/c$，$\mathbf n$ 为辐射方向的单位矢量。运动电荷的远区辐射场的方向因子为

$$
\mathbf n\times[(\mathbf n-\boldsymbol\beta)\times\mathbf w]
=(\mathbf n-\boldsymbol\beta)(\mathbf n\cdot\mathbf w)
-\mathbf w(1-\mathbf n\cdot\boldsymbol\beta).
$$

因 $v<c$，有 $1-\mathbf n\cdot\boldsymbol\beta>0$。若 $\mathbf w\ne0$，上式为零时必有 $\mathbf n\cdot\mathbf w\ne0$，从而 $\mathbf n-\boldsymbol\beta$ 平行于 $\mathbf w$。反过来，若 $\mathbf n-\boldsymbol\beta=\ell\mathbf w$，与 $\mathbf n$ 点乘就得到 $1-\mathbf n\cdot\boldsymbol\beta=\ell\,\mathbf n\cdot\mathbf w$，足以使辐射场为零。

令 $\hat{\mathbf w}=\mathbf w/|\mathbf w|$，$\boldsymbol\beta_\perp=\boldsymbol\beta-(\boldsymbol\beta\cdot\hat{\mathbf w})\hat{\mathbf w}$。所求方向为

$$
\boxed{\displaystyle
\mathbf n_\pm=\boldsymbol\beta_\perp
\pm\sqrt{1-|\boldsymbol\beta_\perp|^2}\,\hat{\mathbf w}.}
$$

当 $\mathbf v$ 与 $\mathbf w$ 不共线时，两方向都在它们张成的平面内，且沿垂直于 $\mathbf w$ 的同一侧偏移。若 $\chi$ 是 $\mathbf n$ 与 $\mathbf w$ 的夹角，$\alpha$ 是 $\mathbf v$ 与 $\mathbf w$ 的夹角，则 $\sin\chi=(v/c)\sin\alpha$，两个解分别在 $\mathbf w$ 的前、后半球。速度与加速度共线时，零辐射方向为 $\pm\hat{\mathbf w}$。若 $\mathbf w=0$，该时刻所有方向的辐射均为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: From the geometrical construction (Fig. 15) we find that the required directions n lie in the plane passing through v and w, and form an angle $\chi$ with the direction of w where

Fig. 15. [English PDF p. 208]

$$
\sin \chi = \frac {v}{c} \sin \alpha ,
$$

and $\alpha$ is the angle between v and w.

[Source: The Classical Theory of Fields, §73, Problem 2, English PDF p. 208.]

---
