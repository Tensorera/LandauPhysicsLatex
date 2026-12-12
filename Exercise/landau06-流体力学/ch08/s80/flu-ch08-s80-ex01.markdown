## 题面

> [中文第 6 卷 · §80 · 第 1 题 · 原书 PDF 第 365 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s80-problems.tex) / [英文第 6 卷 · §80 · 第 1 题 · 原书 PDF 第 319 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s80-problems.tex)

两块平行平板位于 $y=0$ 和 $y=h$，板间沿 $x$ 方向有一列驻声波。取坐标原点在速度波腹处，可将边界层外的一阶纵向速度写成 $v_x^{(1)}=v_0\cos kx\cos\omega t$，其中 $k=\omega/c=2\pi/\lambda$，$c$ 为声速，$\lambda$ 为波长。板间距 $h$ 充当特征长度，满足 $\delta\ll h\ll\lambda$，其中 $\delta=\sqrt{2\nu/\omega}$ 为黏性声学边界层厚度，$\nu$ 为运动黏度。求板间的定常声流。（瑞利，1883 年。）

## 解答

### 解题思路

先求每块平板的黏性边界层在外缘驱动的平均切向速度，再把它作为板间主体流动的边界条件。由于板间距远小于波长，主体流的流函数主要由横跨间隙的四阶导数控制。

### 求黏性边界层外缘的平均速度

用 $U(x)=v_0\cos kx$ 表示驻波纵向速度的振幅。按黏性声学边界层近似，将黏度取为平衡值，忽略热边界层对壁面驱动的修正。先考虑下壁，以 $\operatorname{Re}(\widehat f e^{-\mathrm i\omega t})$ 表示一阶振荡量。令

$$
a=\frac{1-\mathrm i}{\delta},
\qquad E=e^{-ay}.
$$

一阶切向速度 $\widehat u$ 与外部速度 $U$ 的差满足 $-\mathrm i\omega(\widehat u-U)=\nu\partial_y^2(\widehat u-U)$。由壁面无滑移和远离壁面后的匹配条件得 $\widehat u=U(1-E)$。在薄边界层内，一阶密度扰动近似与外部声场相同，所以线性连续性方程给出 $\partial_x\widehat u+\partial_y\widehat w=U_x$，其中 $\widehat w$ 为法向速度振幅，$U_x=dU/dx$。用壁面不穿透条件积分，得到

$$
\widehat u=U(1-E),
\qquad
\widehat w=\frac{U_x}{a}(1-E).
$$

设 $u_2(y)$ 为此处的周期平均切向速度，暂略去其参数 $x$。将周期平均的切向动量方程写成动量通量形式，再减去边界层外的方程，可消去在薄层内近似一致的平均压强梯度。保留横向黏性项，有

$$
\nu\partial_y^2 u_2
=F(y),
\qquad
F(y)=\partial_x\left(\overline{u_1^2}-\frac{U^2}{2}\right)
+\partial_y\overline{u_1w_1}.
$$

这里 $u_1,w_1$ 是实际的一阶振荡速度。利用 $\overline{u_1^2}=|\widehat u|^2/2$ 和 $\overline{u_1w_1}=\operatorname{Re}(\widehat u\widehat w^*)/2$，以 $z=y/\delta$ 表示壁面距离，得到

$$
F(y)=\frac{UU_x}{2}
\left[-3e^{-z}\cos z+e^{-2z}+e^{-z}\sin z\right].
$$

以 $u_2(0)=0$ 和边界层尺度上的外缘零剪切为条件，积分两次得到外缘速度

$$
\begin{aligned}
u_{\mathrm e}
&=-\frac{1}{\nu}\int_0^\infty y F(y)\,dy\\
&=-\frac{UU_x\delta^2}{2\nu}
\left(0+\frac14+\frac12\right)
=-\frac{3UU_x}{4\omega}.
\end{aligned}
$$

括号内依次为 $-3\int_0^\infty z e^{-z}\cos z\,dz$、$\int_0^\infty z e^{-2z}\,dz$ 和 $\int_0^\infty z e^{-z}\sin z\,dz$。代入 $U=v_0\cos kx$ 和 $\omega=ck$，下壁与上壁的切向外缘速度均为

$$
u_{\mathrm e}(x)=\frac{3v_0^2}{8c}\sin 2kx.
$$

这是主体声流向两壁外推时的速度边界条件。实际固壁上的平均切向速度为零，两者由各自的黏性边界层连接。主体声流的法向边界速度在 $\delta/h$ 的主阶近似下取零。

### 求板间主体流的流函数

驻波的压强和纵向速度相差四分之一周期，主体区的平均声学质量通量在主阶为零，因而二阶定常速度可视为不可压缩。正文所用的小振幅近似还要求 $v_0/c\ll \delta/h$，使声流自身的惯性相对于横向黏性可忽略。主体区一阶无旋声场产生的平均力可并入压强梯度，故对定常斯托克斯方程取旋度，得到

$$
v_x^{(2)}=\partial_y\psi,\qquad
v_y^{(2)}=-\partial_x\psi,\qquad
\Delta^2\psi=0.
$$

由边界驱动的空间形式，令 $\psi=(v_0^2/c)\sin 2kx\,\zeta(y)$，则 $(\partial_y^2-4k^2)^2\zeta=0$。在 $kh\ll1$ 的主阶近似下，方程化为 $d^4\zeta/dy^4=0$。相对于中面，$v_x^{(2)}$ 为偶函数，$v_y^{(2)}$ 为奇函数。令 $b=h/2$、$Y=y-b$，便可取

$$
\zeta(y)=AY+BY^3.
$$

下壁的法向与切向边界条件分别给出 $\zeta(0)=0$、$\zeta'(0)=3/8$。代入 $Y=-b$，得 $A=-Bb^2$、$A+3Bb^2=3/8$，所以 $A=-3/16$、$B=3/(16b^2)$。由中面对称性，上壁的两个条件也同时满足。流函数为

$$
\psi=\frac{3v_0^2}{16c}\sin 2kx
\left(-Y+\frac{Y^3}{b^2}\right).
$$

### 速度分布和涡流结构

对流函数求导，得到两侧黏性边界层之外的主阶速度分布

$$
\boxed{
\begin{aligned}
v_x^{(2)}&=-\frac{3v_0^2}{16c}\sin 2kx
\left(1-\frac{3Y^2}{b^2}\right),\\
v_y^{(2)}&=\frac{3v_0^2 k}{8c}\cos 2kx
\left(Y-\frac{Y^3}{b^2}\right).
\end{aligned}
}
$$

横向速度的特征量级比纵向速度小 $kh$。中文材料中单列的 $v_y^{(2)}=-3v_0^2ky\cos 2kx/(4c)$ 可由上式在下壁附近展开得到，适用于 $\delta\ll y\ll h$ 的匹配区域，因为此时 $Y-Y^3/b^2=-2y+O(y^2/h)$。

在 $\sin 2kx\ne0$ 的截面上，$v_x^{(2)}$ 在 $Y=\pm b/\sqrt3$ 处反向，距各自最近的平板为 $(1-1/\sqrt3)h/2$。平板和中面都是流线，$\sin 2kx=0$ 的各竖直截面也是流线。它们围出的流动单元在中面两侧各成一列涡，相邻涡的旋转方向相反，沿 $x$ 方向的重复周期为 $\lambda/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the velocity $v^{(2)}$ of the required steady flow is much less than that of sound, the flow may be regarded as incompressible. Moreover, since $v_0$ is assumed infinitesimal in the sound wave (and therefore so is $v^{(2)} \sim v_0^2 / c$ ), the quadratic terms in the equation of motion may be neglected. Then equation (15.12) for the stream function reduces to

$$
\triangle^ {2} \psi^ {(2)} = \left(\frac {\partial^ {2}}{\partial x ^ {2}} + \frac {\partial^ {2}}{\partial y ^ {2}}\right) ^ {2} \psi^ {(2)} = 0
$$

<!-- Source PDF p. 320 -->

(this arises from the viscosity term, but the viscosity itself does not appear in it). We shall seek $\psi^{(2)}$ in the form (80.7). According to the condition $h \ll \lambda$ , the derivatives with respect to $y$ are much larger than those with respect to $x$ ; neglecting the latter, we obtain for $\zeta^{(2)}(y)$ the equation

$$
\zeta^ {(2) m n} = 0\tag{1}
$$

From the obvious symmetry of the problem, the flow is symmetrical about the plane $y = \frac{1}{2} h$ . Hence

$$
v _ {x} ^ {(2)} (x, y) = v _ {x} ^ {(2)} (x, h - y), \quad v _ {y} ^ {(2)} (x, y) = - v _ {y} ^ {(2)} (x, h - y),
$$

and therefore

$$
\zeta^ {(2)} (y) = - \zeta^ {(2)} (h - y).
$$

A solution of equation (1) having this property is

$$
\zeta^ {(2)} (y) = A (y - \frac {1}{2} h) + B (y - \frac {1}{2} h) ^ {3}.
$$

The constants $A$ and $B$ are determined by the boundary conditions $\zeta^{(2)}(0) = 0$ , $\zeta^{(2)'}(0) = 3/8$ . This gives for the stream function

$$
\psi^ {(2)} = \frac {3 v _ {0} {} ^ {2}}{1 6 c} \sin 2 k x [ - (y - \frac {1}{2} h) + (y - \frac {1}{2} h) ^ {3} / (\frac {1}{2} h) ^ {2} ],
$$

and thence the velocity distributions

$$
v _ {x} ^ {(2)} = - \frac {3 v _ {0} {} ^ {2}}{1 6 c} \sin 2 k x [ 1 - 3 (y - \frac {1}{2} h) ^ {2} / (\frac {1}{2} h) ^ {2} ],
$$

$$
v _ {y} ^ {(2)} = \frac {3 v _ {0} {} ^ {2} k}{8 c} \cos 2 k x [ y - \frac {1}{2} h - (y - \frac {1}{2} h) ^ {3} / (\frac {1}{2} h) ^ {2} ].
$$

The velocity $v^{(2)}_{x}$ changes sign at a distance $\frac{1}{2}h(1-1/\sqrt{3})=0\cdot423\cdot\frac{1}{2}h$ from the wall.

The flow described by these expressions consists of two series of vortices lying symmetrically about the median plane $y = \frac{1}{2} h$ and periodic in the $x$ -direction, with period $\frac{1}{2}\lambda$ .

<!-- Source footnote, PDF p. 319 -->
$\ddagger$ That is, the ratio $v_{0}/c$ is assumed much smaller than any of the other small parameters of the problem; in particular, $v_{0}/c \ll \delta/h$ .

---
