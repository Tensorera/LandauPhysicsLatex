## 题面

> [中文第 2 卷 · §12 · 第 1 题 · 原书 PDF 第 53 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s12-problems.tex) / [英文第 2 卷 · §12 · 第 1 题 · 原书 PDF 第 47 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s12-problems.tex)

求相对论速度空间的线元。速度空间的每一点代表一个速度 $\boldsymbol v$，相邻两点 $\boldsymbol v$ 与 $\boldsymbol v+\mathrm{d}\boldsymbol v$ 之间的无穷小距离由它们的相对速率给出。取 $c=1$，因此 $v=|\boldsymbol v|<1$。

## 解答

### 解题思路

在相对速率公式中代入两个相邻速度，保留相对速率平方的二阶项。再把速度变化拆成大小变化与方向变化，并用快度代替速率作径向坐标。

### 从相对速率得到线元

两个速度 $\boldsymbol v,\boldsymbol v'$ 之间的相对速率为 $v_{\mathrm{rel}}$。由相对速率公式（12.6），

$$
v_{\mathrm{rel}}^2=
\frac{|\boldsymbol v'-\boldsymbol v|^2
-|\boldsymbol v\times\boldsymbol v'|^2}
{(1-\boldsymbol v\cdot\boldsymbol v')^2}.
$$

代入 $\boldsymbol v'=\boldsymbol v+\mathrm{d}\boldsymbol v$ 后，分子已是二阶量，因为 $\boldsymbol v\times\boldsymbol v'=\boldsymbol v\times\mathrm{d}\boldsymbol v$。分母取零阶值即可，故线元平方为

$$
\mathrm{d}l_v^2=
\frac{|\mathrm{d}\boldsymbol v|^2
-|\boldsymbol v\times\mathrm{d}\boldsymbol v|^2}
{(1-v^2)^2}.
$$

写 $\boldsymbol v=v\boldsymbol n$，其中 $\boldsymbol n$ 是由极角 $\theta$ 和方位角 $\varphi$ 确定的单位矢量。由 $\boldsymbol n\cdot\mathrm{d}\boldsymbol n=0$，

$$
\begin{aligned}
|\mathrm{d}\boldsymbol v|^2&=\mathrm{d}v^2+v^2\mathrm{d}\Omega^2,\\
|\boldsymbol v\times\mathrm{d}\boldsymbol v|^2&=v^4\mathrm{d}\Omega^2,\\
\mathrm{d}\Omega^2&=\mathrm{d}\theta^2+\sin^2\theta\,\mathrm{d}\varphi^2.
\end{aligned}
$$

所以在速度的球坐标中，

$$
\boxed{\mathrm{d}l_v^2=
\frac{\mathrm{d}v^2}{(1-v^2)^2}
+\frac{v^2}{1-v^2}
\left(\mathrm{d}\theta^2+\sin^2\theta\,\mathrm{d}\varphi^2\right).}
$$

### 快度坐标下的几何形式

令 $v=\tanh\chi$，则 $\mathrm{d}v=(1-v^2)\mathrm{d}\chi$，且 $v^2/(1-v^2)=\sinh^2\chi$。于是

$$
\boxed{\mathrm{d}l_v^2=\mathrm{d}\chi^2+
\sinh^2\chi\left(\mathrm{d}\theta^2+\sin^2\theta\,\mathrm{d}\varphi^2\right).}
$$

这也是未来指向的单位四维速度双曲面 $u^i u_i=1$ 上的正定线元。将 $u^i=(\cosh\chi,\sinh\chi\,\boldsymbol n)$ 代入 $-\mathrm{d}u^i\mathrm{d}u_i$，即可得到同一式子。因此这里的速度空间是曲率为 $-1$ 的三维罗巴切夫斯基空间。当 $v\ll1$ 时，$\chi\simeq v$、$\sinh\chi\simeq v$，线元趋于通常的欧氏速度空间线元。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The required line element $dl_{v}$ is the relative velocity of two points with velocities v and $v+dv$ . We therefore find from (12.6).

$$
d l _ {v} ^ {2} = \frac {(d \mathbf {v}) ^ {2} - (\mathbf {v} \times d \mathbf {v}) ^ {2}}{(1 - v ^ {2}) ^ {2}} = \frac {d v ^ {2}}{(1 - v ^ {2}) ^ {2}} + \frac {v ^ {2}}{1 - v ^ {2}} (d \theta^ {2} + \sin^ {2} \theta \cdot d \phi^ {2}),
$$

where $\theta$ , $\phi$ are the polar angle and azimuth of the direction of v. If in place of v we introduce the new variable $\chi$ through the equation $v = \tanh \chi$ , the line element is expressed as:

$$
d l _ {v} ^ {2} = d \chi^ {2} + \sinh^ {2} \chi (d \theta^ {2} + \sin^ {2} \theta \cdot d \phi^ {2}).
$$

From the geometrical point of view this is the line element in three-dimensional Lobachevskii space—the space of constant negative curvature (see (107.8)).

[Source: The Classical Theory of Fields, §12, Problem 1, English PDF p. 47.]

---
