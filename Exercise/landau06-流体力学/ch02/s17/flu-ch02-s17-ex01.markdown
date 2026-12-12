## 题面

> [中文第 6 卷 · §17 · 第 1 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex) / [英文第 6 卷 · §17 · 第 1 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex)

求环形截面直管中的流动。环形截面由两个同轴圆限定，内、外半径分别为 $R_1$ 和 $R_2$，其中 $0<R_1<R_2$。在静止管壁和定常压差驱动下，求充分发展流动的速度分布和流量。

## 解答

### 解题思路

在充分发展的轴对称流动中，轴向速度只依赖半径 $r$。将轴向压强梯度代入动量方程并积分两次，再用内、外两壁的无滑移条件确定积分常数。

### 轴向速度分布

设管长为 $l$，入口到出口的压降为 $\Delta p>0$，动力黏度为 $\eta$。令 $x$ 轴沿管道指向出口，轴向速度为 $v(r)$。由于速度只有轴向分量且与 $x$ 无关，对流加速度为零。轴向动量方程为

$$
\eta\frac{1}{r}\frac{d}{dr}\left(r\frac{dv}{dr}\right)
=\frac{dp}{dx}=-\frac{\Delta p}{l}.
$$

乘以 $r$ 后积分两次，并用外壁条件 $v(R_2)=0$，可写成

$$
v(r)=\frac{\Delta p}{4\eta l}(R_2^2-r^2)+C\ln\frac{r}{R_2}.
$$

令 $D=R_2^2-R_1^2$、$L=\ln(R_2/R_1)$。在内壁 $r=R_1$ 处，$v=0$ 给出 $CL=\Delta p\,D/(4\eta l)$，所以

$$
\boxed{
v(r)=\frac{\Delta p}{4\eta l}
\left[R_2^2-r^2+\frac{D}{L}\ln\frac{r}{R_2}\right],
\qquad R_1\le r\le R_2.
}
$$

### 体积流量与质量流量

截面上的环形面积元为 $2\pi r\,dr$。所需的两个积分为

$$
\begin{aligned}
\int_{R_1}^{R_2}r(R_2^2-r^2)\,dr&=\frac{D^2}{4},\\
\int_{R_1}^{R_2}r\ln\frac{r}{R_2}\,dr
&=\left[\frac{r^2}{2}\ln\frac{r}{R_2}-\frac{r^2}{4}\right]_{R_1}^{R_2}
=\frac{R_1^2L}{2}-\frac{D}{4}.
\end{aligned}
$$

将它们代入 $Q_V=2\pi\int_{R_1}^{R_2}v(r)r\,dr$ 并合并各项，得到体积流量

$$
\boxed{
Q_V=\frac{\pi\Delta p}{8\eta l}
\left[R_2^4-R_1^4-\frac{(R_2^2-R_1^2)^2}{\ln(R_2/R_1)}\right].
}
$$

若液体的密度为 $\rho$，则质量流量为 $Q_m=\rho Q_V$。用运动黏度 $\nu=\eta/\rho$ 表示时，$Q_m$ 的公式就是把上式分母中的 $\eta$ 换为 $\nu$。题后给出的含 $\nu$ 的流量式按量纲对应质量流量。令 $R_1\to0$，带对数分母的一项趋于零，$Q_V$ 回到半径为 $R_2$ 的圆管结果 $\pi\Delta p R_2^4/(8\eta l)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Determining the constants $a$ and $b$ in the general solution (17.8) from the conditions that $v = 0$ for $r = R_{1}$ and $r = R_{2}$ , we find

$$
v = \frac {\Delta p}{4 \eta l} \left[ R _ {2} ^ {2} - r ^ {2} + \frac {R _ {2} ^ {2} - R _ {1} ^ {2}}{\log (R _ {2} / R _ {1})} \log \frac {r}{R _ {2}} \right].
$$

The discharge is

$$
Q = \frac {\pi \Delta p}{8 v l} \left[ R _ {2} ^ {4} - R _ {1} ^ {4} - \frac {(R _ {2} ^ {2} - R _ {1} ^ {2}) ^ {2}}{\log (R _ {2} / R _ {1})} \right].
$$

---
