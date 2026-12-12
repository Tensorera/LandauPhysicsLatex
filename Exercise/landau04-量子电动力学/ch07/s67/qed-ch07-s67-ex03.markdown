## 题面

> [中文第 4 卷 · §67 · 第 3 题 · 原书 PDF 第 280 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s67-problems.tex) / [英文第 4 卷 · §67 · 第 3 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s67-problems.tex)

沿用前两题的曼德尔斯塔姆变量 $s,t,u$，求 $m_1=m_3=m$、$m_2=0$、$m_4=\mu$ 且 $m>2\mu$ 时的各道物理区域。例如反应 $p+\gamma\to p+\pi^0$。物理区域见图 12。

## 解答

### 解题思路

在 $s$ 道固定 $s$ 后，用正向和反向散射给出 $t$ 的两个端点，从而得到边界的二次方程。交换等质量的外线可得到 $u$ 道，而 $t$ 道的入射对由两个质量为 $m$ 的粒子组成，需要另求其阈值和角度区间。

### $s$ 道的边界与位置

取 $c=1$，用全流入四动量定义 $s=(q_1+q_2)^2$、$t=(q_1+q_3)^2$、$u=(q_1+q_4)^2$。令

$$
h=2m^2+\mu^2,\qquad
ah=m^2\mu^4,\qquad bh=m^4(2m^2-\mu^2),
\qquad b-a=m^2(m^2-\mu^2).
$$

$s+t+u=h$。在 $s$ 道，入射粒子质量为 $m,0$，出射粒子质量为 $m,\mu$，故 $s\ge(m+\mu)^2$。设 $\theta$ 为粒子 1 和 3 的物理动量夹角，并记 $\lambda(x,y,z)=(x-y-z)^2-4yz$，则两体质心系公式给出

$$
\begin{aligned}
t&=2m^2-\frac{(s+m^2)(s+m^2-\mu^2)}{2s}
+\frac{(s-m^2)\sqrt{\lambda(s,m^2,\mu^2)}}{2s}\cos\theta\\
&=-\frac{B(s)}2+D_s\cos\theta,\qquad
B(s)=s-h+\frac{b-a}{s},\qquad
D_s=\frac{(s-m^2)\sqrt{\lambda(s,m^2,\mu^2)}}{2s}.
\end{aligned}
$$

两个端点的乘积为 $B(s)^2/4-D_s^2=ah/s$。因此边界为

$$
t^2+\left(s-h+\frac{b-a}{s}\right)t+\frac{ah}{s}=0.
$$

乘以 $s$ 并代入 $u=h-s-t$，得到图 12 的边界方程

$$
stu=a(s+u)+bt.
$$

$s$ 道由 $s\ge(m+\mu)^2$ 和 $t_-(s)\le t\le t_+(s)$ 给出，其中 $t_\pm=-B(s)/2\pm D_s$。由于 $t$ 是两个质量同为 $m$ 的未来指向四动量之差的平方，两根均非正，且根的乘积 $ah/s>0$ 使它们严格为负。在阈值 $s=(m+\mu)^2$，出射质心动量为零，根合并为

$$
t_-=t_+=-\frac{m\mu^2}{m+\mu}.
$$

当 $s\to\infty$，两根之和为 $h-s-(b-a)/s$，乘积趋于零，故 $t_+\to0$、$t_-=h-s+O(1/s)$。因此下支的 $u=h-s-t_-$ 趋于零，$u=0$ 是它的渐近线。令 $u=0$ 直接代入边界方程，得交点

$$
t=-\frac{ah}{b-a}=\frac{\mu^4}{\mu^2-m^2},
\qquad s=h-t.
$$

交点位于上支。事实上，令 $x=m^2/\mu^2>4$，交点的 $t$ 为 $-\mu^2/(x-1)$，同一 $s$ 下另一根为 $-\mu^2(x-1)^2/(2x-1)$。由 $(x-1)^3>2x-1$，交点的 $t$ 是较大的根。

### $u$ 道、$t$ 道和衰变阈值

交换等质量外线 1 与 3，会交换 $s$ 与 $u$ 并保持 $t$。所以 $u$ 道为

$$
u\ge(m+\mu)^2,\qquad t_-(u)\le t\le t_+(u),
\qquad s=h-u-t,
$$

其中 $t_\pm(u)$ 就是上面根式中的 $s$ 换为 $u$ 后所得的端点。

$t$ 道为 $1+3\to2+4$，初态和末态的能量阈值分别为 $2m$ 和 $\mu$，故 $t\ge4m^2$。在质心系，初态和末态的动量大小分别为 $\sqrt{t-4m^2}/2$ 和 $(t-\mu^2)/(2\sqrt t)$。于是 $s$ 的角度区间为

$$
\begin{aligned}
t&\ge 4m^2,\qquad s_-(t)\le s\le s_+(t),\qquad u=h-t-s,\\
s_\pm(t)&=\frac{h-t}{2}\pm\frac{t-\mu^2}{2}\sqrt{1-\frac{4m^2}{t}}.
\end{aligned}
$$

两个端点的乘积为 $b-a+ah/t>0$，和为 $h-t<0$，所以整个 $t$ 道中 $s,u<0$。区间在 $t=4m^2$ 缩为一点，随 $t$ 增大张开，关于 $s=u$ 对称。任一个质量为 $m$ 的粒子若衰变，末态至少需要质量 $m+\mu$，而其余粒子也达不到衰变成另外三个粒子的阈值。因此这里没有三体衰变道。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The boundary equation (67.10) becomes

$$
\begin{array}{c} s t u = a (s + u) + b t, \\ a h = m ^ {2} \mu^ {4}, \qquad b h = m ^ {4} (2 m ^ {2} - \mu^ {2}), \qquad h = 2 m ^ {2} + \mu^ {2}. \end{array}
$$

Elimination of $u$ gives

$$
t ^ {2} + \left(\frac {b - a}{s} + s - h\right) t + \frac {a h}{s} = 0.
$$

For a given value of $s$ , this is a quadratic in $t$ . If $s > (m + \mu)^2$ (the region of the $s$ channel), there are two negative values of $t$ for each value of $s$ . If $s = (m + \mu)^2$ , these two roots of the quadratic coincide at $t = -m\mu^2 / (m + \mu)$ . The boundary of the $s$ channel region is then as shown in Fig. 12. The lower branch of the boundary tends asymptotically to the axis $u = 0$ , and the upper branch crosses this axis at the point $t = \mu^4 / (\mu^2 - m^2)$ .

The $u$ channel region is symmetrical with the $s$ channel region; the $t$ channel region is situated as shown in Fig. 12.

![FIG. 12.](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/images/p0279-2178.jpg)

---
