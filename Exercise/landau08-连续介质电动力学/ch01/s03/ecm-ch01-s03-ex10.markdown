## 题面

> [中文第 8 卷 · §3 · 第 10 题 · 原书 PDF 第 40 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex) / [英文第 8 卷 · §3 · 第 10 题 · 原书 PDF 第 31 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s03-problems.tex)

求空心导体球冠的电容。球冠为孤立的薄球面导体，母球半径为 $R$，球冠以极轴为基准的半张角为 $\theta$。图 6 中，主截面与圆形边缘交于 $O$、$B$，弦长 $l=OB=2R\sin\theta$。采用高斯静电单位制，以无穷远为电容的电势参考点。

## 解答

### 解题思路

以边缘上的 $O$ 为中心反演，球冠会变成半平面，而原问题的无穷远会变成反演后的点电荷位置。原问题的总电荷和球冠电势分别对应点电荷附近电势的常数项和奇异项，求出它们的比值即可得到电容。

### 球冠的反演

记球心为 $A$。将 $O$ 取为原点，令 $x$ 轴沿 $OB$，$z$ 轴垂直于球冠的边缘平面并指向冠顶一侧。球心相对于 $O$ 的位置为

$$
\mathbf A=(R\sin\theta,0,-R\cos\theta).
$$

球冠满足 $|\mathbf r|^2=2\mathbf A\cdot\mathbf r$ 及 $z\ge0$。取反演变换

$$
\mathbf r=\frac{l^2}{r'^2}\mathbf r',\qquad r=\frac{l^2}{r'}.
$$

代入球面方程，得到平面 $2\mathbf A\cdot\mathbf r'=l^2$。其中 $z'\ge0$ 的一半就是图 6 的虚线半平面，其边缘为 $x'=l$、$z'=0$。从边缘指向半平面内部的截面方向是 $(\cos\theta,\sin\theta)$，而从边缘指向 $O$ 的方向是 $(-1,0)$。两方向夹角为 $\gamma=\pi-\theta$，$O$ 到边缘的距离为 $l$。

记球冠总电荷为 $e$，球冠相对无穷远的电势为 $\phi_0$。暂把球冠电势取为零，则原问题在远处有 $\phi=-\phi_0+e/r+O(r^{-2})$。三维拉普拉斯方程的开尔文变换给出

$$
\phi'(\mathbf r')=\frac{l}{r'}\phi(\mathbf r)
=-\frac{l\phi_0}{r'}+\frac{e}{l}+O(r').
$$

所以半平面问题的点电荷为 $e'=-l\phi_0$，其余电荷在该点产生的电势为 $e/l$。

### 接地半平面在点电荷处产生的电势

在反演后的空间内，以半平面的直边为轴取柱坐标 $(s,\alpha,\zeta)$，令半平面两侧分别对应 $\alpha=0$ 和 $\alpha=2\pi$。源点坐标为 $(l,\gamma,0)$。对于角差 $\beta$，定义

$$
D^2=s^2+l^2-2sl\cos\beta+\zeta^2,\qquad
B=2\sqrt{sl}\cos\frac{\beta}{2},\qquad
U(\beta)=\frac{1}{D}\left(\frac12+\frac{1}{\pi}\arctan\frac{B}{D}\right).
$$

这里反正切取主值。$U$ 对 $\beta$ 为偶函数，周期为 $4\pi$。它在 $\beta=0$ 的源点处具有 $1/D$ 奇异性，在 $\beta=2\pi$ 的对应点则因 $B<0$ 而消去该奇异性。还可直接检验它在源点和轴以外满足拉普拉斯方程。具体地，$\nabla^2 B=0$、$|\nabla B|^2=l/s$、$\nabla D\cdot\nabla B=B(1-l/s)/(2D)$，代入链式求导即得 $\nabla^2(D^{-1}\arctan(B/D))=0$。因此

$$
\phi'=e'\bigl(U(\alpha-\gamma)-U(\alpha+\gamma)\bigr)
$$

在物理区域只有指定的点电荷奇异性，在半平面两侧均为零，并在远处衰减。这些边界条件确定了所需的电势。

趋近源点时，第一项中 $D=r'$、$B\to 2l$，故

$$
U(\alpha-\gamma)=\frac1{r'}-\frac1{2\pi l}+o(1).
$$

第二项在源点的角差为 $2\gamma$，此时 $D=2l\sin\gamma$、$B=2l\cos\gamma$。利用 $\arctan(\cot\gamma)=\pi/2-\gamma$，得到

$$
U(2\gamma)=\frac{\pi-\gamma}{2\pi l\sin\gamma}
=\frac{\theta}{2\pi l\sin\theta}.
$$

与反演所得电势的常数项比较，有

$$
\frac{e}{l}=-\frac{e'}{2\pi l}
\left(1+\frac{\theta}{\sin\theta}\right).
$$

代入 $e'=-l\phi_0$，得

$$
\boxed{\displaystyle
C=\frac{e}{\phi_0}
=\frac{l}{2\pi}\left(1+\frac{\theta}{\sin\theta}\right)
=\frac{R}{\pi}(\sin\theta+\theta).
}
$$

当 $\theta\to\pi$ 时，球冠趋于完整球面，$C\to R$。当 $\theta\ll1$ 时，以边缘半径 $l/2$ 表示，电容趋于 $l/\pi$，即薄圆盘的电容。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the origin O at a point on the rim of the cap (Fig. 6), and carry out the inversion transformation $r = l^{2} r'$ , where l is the diameter of the cap. The cap then becomes the half-plane shown by the dashed line in Fig. 6, which is perpendicular to the radius AO of the cap and passes through the point B on its rim.

<!-- Source PDF p. 32 -->

<!-- Source figure: PDF p. 32, v08_0001_0160, block 394, bbox [311, 62, 688, 231] -->
FIG. 6

The angle $\gamma = \pi -\theta$ , where $2\theta$ is the angle subtended by the diameter of the cap at the centre of the sphere. If the charge on the cap is $e$ and its potential is taken as zero, then as $r\to \infty$ the potential $\phi \rightarrow -\phi_0 + e / r.$ Accordingly, in the transformed problem, as $r^{\prime}\rightarrow 0$ the potential is $\phi^{\prime}\rightarrow l\phi /r^{\prime}\cong -l\phi_{0} / r^{\prime} + e / l,$ where the first term corresponds to a charge $e^{\prime} = -l\phi_{0}$ at the origin.

According to formula (3.22) we have

$$
\phi^ {\prime} = \frac {e ^ {\prime}}{r ^ {\prime}} - \frac {e ^ {\prime}}{2 \pi l} \left(1 + \frac {\theta}{\sin \theta}\right)
$$

(the potential near a charge $e'$ at a distance l from the edge of a conducting half-plane at zero potential) Comparing the two expressions, we have for the required capacitance $C = e/\phi_{0}$

$$
C = \frac {l}{2 \pi} \left(1 + \frac {\theta}{\sin \theta}\right) = \frac {R}{\pi} (\sin \theta + \theta),
$$

where R is the radius of the cap

---
