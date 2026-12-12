## 题面

> [中文第 7 卷 · §9 · 第 1 题 · 原书 PDF 第 48 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s09-problems.tex) / [英文第 7 卷 · §9 · 第 1 题 · 原书 PDF 第 46 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s09-problems.tex)

试确定两个弹性球相互碰撞时保持接触的时间。

## 解答

### 解题思路

对两球的正碰，用球心连线方向上的靠近量 $h$ 描述相对运动。赫兹接触力给出随 $h$ 增长的弹性势能，利用能量守恒求出 $\dot h$ 后，就能对压缩阶段积分，再计入回弹阶段。

### 求最大靠近量

设两球的质量为 $m_1,m_2$，半径为 $R,R'$，初次接触时球心的相对速率为 $v$。令

$$
\mu=\frac{m_1m_2}{m_1+m_2},\qquad
R_*=\frac{RR'}{R+R'},\qquad
D=\frac{3}{4}\left(\frac{1-\sigma^2}{E}+\frac{1-\sigma'^2}{E'}\right),
$$

其中 $E,E'$ 和 $\sigma,\sigma'$ 分别为两球的杨氏模量和泊松比。靠近量 $h$ 等于 $R+R'$ 减去瞬时球心距。按准静态赫兹接触定律，排斥力的大小为 $F(h)=\sqrt{R_*}\,h^{3/2}/D$，所以储存的弹性势能为

$$
U(h)=\int_0^h F(s)\,\mathrm ds
=\frac{2\sqrt{R_*}}{5D}h^{5/2}.
$$

在质心系中应用能量守恒，并记 $k=4\sqrt{R_*}/(5D)$，得

$$
\frac{\mu}{2}\dot h^{\,2}+U(h)=\frac{\mu}{2}v^2,
\qquad
\dot h^{\,2}=v^2-\frac{k}{\mu}h^{5/2}.
$$

压缩结束时，靠近量达到最大值 $h_0$，此时 $\dot h=0$。因而

$$
h_0=\left(\frac{\mu}{k}\right)^{2/5}v^{4/5}.
$$

### 对压缩和回弹时间积分

在最大压缩量两侧的运动由同一个保守力决定。压缩时 $h$ 从 $0$ 增到 $h_0$，回弹时从 $h_0$ 减到 $0$，两段耗时相同。因此，令 $x=h/h_0$，有

$$
\tau=2\int_0^{h_0}\frac{\mathrm dh}{\sqrt{v^2-(k/\mu)h^{5/2}}}
=\frac{2h_0}{v}\int_0^1\frac{\mathrm dx}{\sqrt{1-x^{5/2}}}.
$$

中英文材料在使用积分变量 $x$ 的这一行把指数写成了 $2/5$。由 $x=h/h_0$ 可知，此处应为 $5/2$。指数 $2/5$ 出现在下一次换元中。具体地，令 $y=x^{5/2}$，则

$$
\int_0^1\frac{\mathrm dx}{\sqrt{1-x^{5/2}}}
=\frac{2}{5}\int_0^1 y^{2/5-1}(1-y)^{-1/2}\,\mathrm dy
=\frac{2\sqrt{\pi}\,\Gamma(2/5)}{5\Gamma(9/10)}.
$$

所以接触时间为

$$
\boxed{
\tau=\frac{4\sqrt{\pi}\,\Gamma(2/5)}{5\Gamma(9/10)}
      \left(\frac{\mu^2}{k^2v}\right)^{1/5}
\approx 2.94\left(\frac{\mu^2}{k^2v}\right)^{1/5},
\qquad
k=\frac{4}{5D}\sqrt{\frac{RR'}{R+R'}}.
}
$$

括号内量的量纲为时间的五次方。此式采用正碰模型。斜碰若有显著的切向相对运动，球心连线会转动，相对动能还含有切向部分。准静态接触要求碰撞速率远小于材料中的声速，以便忽略球内弹性振动，同时要求接触区远小于球半径，应力和应变处于材料的弹性范围内。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In a system of co-ordinates in which the centre of mass of the two spheres is at rest, the energy before the collision is equal to the kinetic energy of the relative motion $\frac{1}{2}\mu v^{2}$ , where v is the relative velocity of the colliding spheres and $\mu = m_{1}m_{2}/(m_{1} + m_{2})$ their reduced mass. During the collision, the total energy is the sum of the kinetic energy, which may be written $\frac{1}{2}\mu\dot{h}^{2}$ , and the potential energy (9.15). By the law of conservation of energy we have

$$
\mu \left(\frac {d h}{d t}\right) ^ {2} + k h ^ {5 / 2} = \mu v ^ {2}, \quad k = \frac {4}{5 D} \sqrt {\frac {R R ^ {\prime}}{R + R ^ {\prime}}}.
$$

The maximum approach $h_{0}$ of the spheres corresponds to the time when their relative velocity h = 0, and is $h_{0} = (\mu/k)^{2/5}v^{4/5}$ .

The time $\tau$ during which the collision takes place (i.e. h varies from 0 to $h_{0}$ and back) is

$$
\tau = 2 \int_ {0} ^ {h _ {*}} \frac {\mathrm{d} h}{\sqrt {(v ^ {2} - k h ^ {5 / 2} / \mu)}} = 2 \left(\frac {\mu^ {2}}{k ^ {2} v}\right) ^ {1 / 5} \int_ {0} ^ {1} \frac {\mathrm{d} x}{\sqrt {(1 - x ^ {2 / 5})}},
$$

or

$$
\tau = \frac {4 \sqrt {\pi} \Gamma (2 / 5)}{5 \Gamma (9 / 1 0)} \left(\frac {\mu^ {2}}{k ^ {2} v}\right) ^ {1 / 5} = 2 \cdot 9 4 \left(\frac {\mu^ {2}}{k ^ {2} v}\right) ^ {1 / 5}.
$$

By using the statical formulae obtained in the text to solve this problem, we have neglected elastic oscillations of the spheres resulting from the collision. If this is legitimate, the velocity v must be small compared with the velocity of sound. In practice, however, the validity of the theory is limited by the still more stringent requirement that the resulting deformations should not exceed the elastic limit of the substance.

---
