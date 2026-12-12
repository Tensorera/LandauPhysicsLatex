## 题面

> [中文第 8 卷 · §111 · 第 1 题 · 原书 PDF 第 498 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch13-ex-s111-problems.tex) / [英文第 8 卷 · §111 · 第 1 题 · 原书 PDF 第 405 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch13-ex-s111-problems.tex)

一个电场为 $E=f_i(t-x/c)$ 的平面波从真空垂直入射到介质表面，求反射波。取界面为 $x=0$，真空在 $x<0$，介质在 $x>0$。介质采用本节的非磁性、局域非线性模型，内部只有向深处传播的透射波。

（L. J. F. 布洛耶，1963）

## 解答

### 解题思路

在真空中，正向波和反向波的磁场与电场有不同的符号关系。先由介质中的向右传播条件求出透射电、磁场的关系，再用界面上两种切向场的连续性消去透射场。

### 求透射波的电、磁场关系

采用高斯单位制，取 $E$、$H$ 分别为 $y$、$z$ 方向的有符号场分量。介质中设 $D=D(E)$、$B=H$，并记

$$
\varepsilon(E)=\frac{\mathrm dD}{\mathrm dE}>0.
$$

这里的 $\varepsilon(E)$ 是决定波速的微分介电系数。若将本构关系写成 $D=\varepsilon_{\rm s}(E)E$，则 $\varepsilon(E)=\varepsilon_{\rm s}(E)+E\,\mathrm d\varepsilon_{\rm s}/\mathrm dE$。

一维麦克斯韦方程为

$$
\partial_x E=-\frac{1}{c}\partial_t H,\qquad
\partial_x H=-\frac{\varepsilon(E)}{c}\partial_t E.
$$

对由零场状态出发、沿 $+x$ 传播的平面简单波，设 $H=H(E)$。第一式给出 $\partial_x E=-H'(E)\partial_t E/c$。将它代入第二式的左端 $\partial_x H=H'(E)\partial_x E$，得到

$$
H'(E)^2=\varepsilon(E).
$$

取正根时，$\partial_t E+[c/\sqrt{\varepsilon(E)}]\partial_x E=0$，波沿 $+x$ 传播。结合 $H(0)=0$，得到

$$
H=F(E),\qquad F(E)=\int_0^E\sqrt{\varepsilon(u)}\,\mathrm du.
$$

### 用界面连续性确定反射波

真空中总场为

$$
\begin{aligned}
E&=f_i(t-x/c)+f_r(t+x/c),\\
H&=f_i(t-x/c)-f_r(t+x/c).
\end{aligned}
$$

界面上没有外加面电流，切向 $E,H$ 连续。设介质一侧的界面电场为 $E_t(t)$，则

$$
E_t(t)=f_i(t)+f_r(t),
\qquad
F(E_t(t))=f_i(t)-f_r(t).
$$

因此反射波为 $E_r(x,t)=f_r(t+x/c)$，其中 $f_r$ 由下式逐时刻确定

$$
\boxed{
f_i(t)-f_r(t)=
\int_0^{\,f_i(t)+f_r(t)}\sqrt{\varepsilon(u)}\,\mathrm du .
}
$$

等价地，可先解 $E_t+F(E_t)=2f_i(t)$，再取 $f_r(t)=E_t(t)-f_i(t)$。在本构关系有效的场强范围内，左端对 $E_t$ 的导数是 $1+\sqrt{\varepsilon(E_t)}>0$，所以界面解至多有一个。英文材料的电场连续条件左端应为透射波在界面处的场，而隐式方程最终确定的是 $f_r$。

在线性极限 $\varepsilon(E)=\varepsilon$ 为常数时，

$$
f_r(t)=\frac{1-\sqrt{\varepsilon}}{1+\sqrt{\varepsilon}}\,f_i(t),
$$

这给出从真空垂直入射时的电场反射系数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The field in the vacuum (the half-space x < 0) consists of the incident wave and the reflected wave (suffix r);

$$
\begin{array}{r} E = f _ {i} (t - x / c) + f _ {r} (t + x / c), \\ H = f _ {i} (t - x / c) - f _ {r} (t + x / c); \end{array}
$$

in the vacuum, the field equations are linear and the two solutions may be added. In the medium (x > 0) there is only the transmitted wave, in which

$$
E = f _ {t} [ t - (x / c) \sqrt {\varepsilon (E)} ], H = \int_ {0} ^ {E} \sqrt {\varepsilon} \mathrm{d} E.
$$

The continuity condition on the electric field at $x = 0$ gives $f_{i}(t) = f_{i}(t) + f_{r}(t)$ . The continuity of $H$ at $x = 0$ then gives

$$
f _ {i} (t) - f _ {r} (t) = \int_ {0} ^ {f _ {i} (t) + f _ {r} (t)} \sqrt {\varepsilon (E)} \mathrm{d} E,
$$

and this implicitly determines the function $f_{r}$ .

---
