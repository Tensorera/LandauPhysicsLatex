## 题面

> [中文第 6 卷 · §70 · 第 1 题 · 原书 PDF 第 321 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s70-problems.tex) / [英文第 6 卷 · §70 · 第 1 题 · 原书 PDF 第 283 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s70-problems.tex)

初始时刻，半径为 $a$ 的球形区域内，气体的密度增量为常量 $\rho'=\Delta>0$，球外的密度增量为零。整个空间内的初始流速为零。求此后的气体运动。

## 解答

### 解题思路

初始密度给出速度势的初始时间导数，而零初速允许把初始速度势取为零。球对称波动方程对 $r\varphi$ 化为一维波动方程，球心处的正则性把沿两个方向传播的波联系起来。

### 由初始条件确定速度势

设 $\rho$ 为平衡密度，$c$ 为声速，取流速 $\boldsymbol v=\nabla\varphi$。在线性声学近似下，压强扰动满足 $p'=c^2\rho'=-\rho\,\partial_t\varphi$，所以

$$
\varphi(r,0)=0,\qquad
\partial_t\varphi(r,0)=F(r)=
\begin{cases}
-c^2\Delta/\rho,&0\le r<a,\\
0,&r>a.
\end{cases}
$$

球对称波动方程为 $\partial_t^2(r\varphi)=c^2\partial_r^2(r\varphi)$。由于 $r\varphi$ 在 $r=0$ 处必须为零，一维波的两个传播项可用同一个函数表示为

$$
\varphi(r,t)=\frac{f(ct-r)-f(ct+r)}{r},\qquad r>0.
$$

将两个初始条件代入，得到 $f(-r)=f(r)$ 和 $c[f'(-r)-f'(r)]=rF(r)$。因 $f$ 为偶函数，$f'$ 为奇函数，故

$$
f'(r)=-\frac{rF(r)}{2c}.
$$

令 $f$ 在 $|\xi|>a$ 时取零，并在 $|\xi|=a$ 处连续，积分即得

$$
f(\xi)=
\begin{cases}
\dfrac{c\Delta}{4\rho}(\xi^2-a^2),&|\xi|<a,\\[4pt]
0,&|\xi|\ge a.
\end{cases}
$$

### 密度、流速与球壳波形

在波阵面以外，对速度势求导便得到任意 $r>0$ 处的密度和径向流速

$$
\begin{aligned}
\rho'(r,t)
&=-\frac{\rho}{cr}\bigl[f'(ct-r)-f'(ct+r)\bigr],\\
v_r(r,t)
&=-\frac{f'(ct-r)+f'(ct+r)}{r}
-\frac{f(ct-r)-f(ct+r)}{r^2}.
\end{aligned}
$$

流动没有切向分量。这组公式也适用于初始压缩区内。例如，若 $r+ct<a$，则两个自变量都在二次函数段内，代入得 $\rho'=\Delta$、$v_r=0$。球心在 $ct\ne a$ 时可取 $r\to0$ 的极限，此时 $\varphi(0,t)=-2f'(ct)$，$v_r(0,t)=0$。在 $ct=a$ 时，理想化的初始密度跃变聚焦于球心，普通点值公式在该事件处失效。

对固定的球外点 $r>a$，有 $ct+r>a$，因此只有 $f(ct-r)$ 一项参与传播。此处

$$
\rho'(r,t)=
\begin{cases}
0,&t<(r-a)/c,\\[2pt]
\dfrac{\Delta(r-ct)}{2r},&(r-a)/c<t<(r+a)/c,\\[4pt]
0,&t>(r+a)/c.
\end{cases}
$$

波通过这个点历时 $2a/c$。当 $t>a/c$ 时，整个扰动位于 $ct-a<r<ct+a$ 的球壳内，外半部 $r>ct$ 为压缩区，内半部 $r<ct$ 为稀疏区。上式中的线性变化是指固定 $r$ 时的 $\rho'$ 随时间线性变化，或固定 $t$ 时的 $r\rho'$ 随半径线性变化。固定时刻的密度径向剖面还含有球面扩散因子 $1/r$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The initial conditions on the potential $\phi(r, t)$ are $\phi(r, 0) = 0$ , $\phi(r, 0) = F(r)$ , where $F(r) = 0$ for $r > a$ and $F(r) = -c^2\Delta/\rho$ for $r < a$ . We seek $\phi$ in the form (70.4). From the initial conditions we obtain $f(-r) - f(r) = 0$ , $f'(-r) - f'(r) = rF(r)/c$ . Hence $f'(r) = -f'(-r) = -rF(r)/2c$ . Finally, substituting the value of $F(r)$ , we find the derivative $f'(\xi)$ and the function $f(\xi)$ itself:

$$
\text { for   } | \xi | > a, f ^ {\prime} (\xi) = 0, f (\xi) = 0;
$$

$$
\text { for   } | \xi | <   a, f ^ {\prime} (\xi) = c \xi \Delta / 2 \rho , f (\xi) = c (\xi^ {2} - a ^ {2}) \Delta / 4 \rho ,
$$

which give the solution of the problem. If we consider a point with $r > a$ , i.e. outside the region of the initial compression, we have for the density

$$
\begin{array}{l l} \text {for} t <   (r - a) / c, & \rho^ {\prime} = 0; \\ \text {for} (r - a) / c <   t <   (r + a) / c, & \rho^ {\prime} = \frac {1}{2} (r - c t) \Delta / r; \\ \text {for} t > (r + a) / c, & \rho^ {\prime} = 0. \end{array}
$$

The wave passes the point considered during a time interval $2a/c$ ; in other words, the wave has the form of a spherical shell with thickness $2a$ , which at time $t$ lies between the spheres with radii $ct - a$ and $ct + a$ . Within this shell the density varies linearly; in the outer part $(r > ct)$ , the gas is compressed $(\rho' > 0)$ , while in the inner part $(r < ct)$ it is rarefied $(\rho' < 0)$ .

---
