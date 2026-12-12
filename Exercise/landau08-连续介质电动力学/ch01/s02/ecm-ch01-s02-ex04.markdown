## 题面

> [中文第 8 卷 · §2 · 第 4 题 · 原书 PDF 第 26 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex) / [英文第 8 卷 · §2 · 第 4 题 · 原书 PDF 第 22 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex)

一根圆截面的细导线弯成圆环。环的中心线半径为 $b$，导线截面半径为 $a$，且 $b\gg a$。求圆环的电容 $C$。采用高斯单位制。

## 解答

### 解题思路

可用沿环中心线均匀分布的线电荷求细环电势。表面上一点附近的线元要保留截面半径 $a$，远处的线元则要保留圆环的曲率。用同一个中间尺度衔接两段积分，即可确定对数里的常数。

### 用中心线电荷求表面电势

设总电荷为 $e$，中心线上的线电荷密度为 $\lambda=e/(2\pi b)$。取导线表面上一点 $P$，以其所在截面的中心为中心线角坐标 $\alpha$ 的起点。若 $P$ 到圆环轴的距离为 $b+\rho$，其中 $|\rho|\le a$，则 $P$ 到角位置 $\alpha$ 的线元的距离为

$$
d(\alpha)=\sqrt{a^2+4b(b+\rho)\sin^2(\alpha/2)}.
$$

因为 $|\rho|/b\le a/b$，把 $b+\rho$ 换成 $b$ 只引起量级为 $a/b$ 的相对误差，且对每个表面点都成立。因此线电荷给出的表面电势 $\lambda\oint dl/d$ 在所求精度下与选点无关。进一步，实际导体与中心线电荷在金属外都满足拉普拉斯方程。把实际导体电势取为 $1$ 所得的外部解，分别乘上线电荷表面电势的最小值和最大值，便可由最大值原理夹住线电荷的外部电势。比较无穷远处的 $1/r$ 项可知，实际导体带总电荷 $e$ 时的电势也落在这两个值之间。

### 计算近段与远段

选取长度 $\Delta$，使 $a\ll\Delta\ll b$。近段以截面中心为起点计弧长 $l$，可将圆弧视作直线，故其积分为

$$
I_{\rm 近}
\simeq
\int_{-\Delta}^{\Delta}\frac{dl}{\sqrt{l^2+a^2}}
=
2\ln\frac{\Delta+\sqrt{\Delta^2+a^2}}{a}
\simeq 2\ln\frac{2\Delta}{a}.
$$

远段可略去 $a$，取 $d=2b\sin(\alpha/2)$。令 $2b\sin(\alpha_0/2)=\Delta$，于是 $\alpha_0\simeq\Delta/b$。计入起点两侧的线元，有

$$
I_{\rm 远}
\simeq
2\int_{\alpha_0}^{\pi}\frac{b\,d\alpha}{2b\sin(\alpha/2)}
=
-2\ln\tan\frac{\alpha_0}{4}
\simeq 2\ln\frac{4b}{\Delta}.
$$

两部分相加，$\Delta$ 消去。例如取 $\Delta=\sqrt{ab}$，两段近似在 $a/b\to0$ 时给出的积分误差都趋于零。因此

$$
\varphi=\frac{e}{\pi b}\bigl[\ln(8b/a)+o(1)\bigr],
\qquad
\boxed{C\simeq\frac{\pi b}{\ln(8b/a)}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Since the wire is thin, the field at the surface of the ring is almost the same as that of charges distributed along the axis of the wire (for a right cylinder, it would be exactly the same). Hence the potential of the ring is

$$
\phi_ {a} = \frac {e}{2 \pi b} \oint \frac {\mathrm{d} l}{r},
$$

where $r$ is the distance from a point on the surface of the ring to an element $dl$ of the axis of the wire, the integration being over all such elements. We divide the integral into two parts corresponding to $r < \Delta$ and $r > \Delta$ , $\Delta$ being a distance such that $a \ll \Delta \ll b$ . Then for $r < \Delta$ the segment of the ring concerned may be regarded as straight, and therefore

$$
\oint_ {\Delta > r} \frac {\mathrm{d} l}{r} = \int_ {- \Delta} ^ {\Delta} \frac {\mathrm{d} l}{\sqrt {(l ^ {2} + a ^ {2})}} \cong 2 \log (2 \Delta / a).
$$

In the range $r > \Delta$ the thickness of the wire may be neglected, i.e. $r$ may be taken as the distance between two points on its axis. Then

$$
\oint_ {r > \Delta} \frac {\mathrm{d} l}{r} = 2 \int_ {\phi_ {0}} ^ {\pi} \frac {b \mathrm{d} \phi}{2 b \sin \frac {1}{2} \phi} = - 2 \log \tan \frac {1}{4} \phi_ {0},
$$

where $\phi$ is the angle subtended at the centre of the ring by the chord $r$ , and the lower limit of integration is such that $2b\sin \frac{1}{2}\phi_0 = \Delta$ , whence $\phi_0 \cong \Delta / b$ . When the two parts of the integral are added, $\Delta$ cancels, and the capacitance of the ring is

$$
C = \frac {e}{\phi_ {a}} = \frac {\pi b}{\log (8 b / a)}.
$$

---
