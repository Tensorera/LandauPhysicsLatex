## 题面

> [中文第 7 卷 · §25 · 第 1 题 · 原书 PDF 第 129 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 1 题 · 原书 PDF 第 126 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定长度为 $l$ 的均匀细杆的纵向固有振动频率。杆的一端固支，另一端自由。

## 解答

### 解题思路

固支端的轴向位移为零，自由端的轴向应力为零。先选满足固支端条件的正弦驻波，再用自由端的零应力条件确定波数。

### 纵向驻波与固有频率

取杆轴为 $z$ 轴，固支端在 $z=0$，自由端在 $z=l$。设 $u(z,t)$ 为轴向位移，$E$ 为杨氏模量，$\rho$ 为质量密度。细杆的一维纵向方程和边界条件为

$$
\rho u_{tt}=E u_{zz},\qquad
u(0,t)=0,\qquad E u_z(l,t)=0 .
$$

这里方程中的 $u_{zz}$ 表示二阶导数，自由端应力 $E u_z$ 则与一阶导数成正比。取 $u(z,t)=U(z)\cos(\omega t+\alpha)$，有

$$
U''+k^2U=0,\qquad k=\omega\sqrt{\frac{\rho}{E}}.
$$

对正频率模态，$U(0)=0$ 给出 $U(z)=A\sin(kz)$，于是 $U'(l)=Ak\cos(kl)=0$。非零振幅要求 $kl=(2n+1)\pi/2$，故

$$
\boxed{\omega_n=\sqrt{\frac{E}{\rho}}\,\frac{(2n+1)\pi}{2l}},
\qquad n=0,1,2,\ldots .
$$

$\sqrt{E/\rho}$ 是纵波速度，乘以波数后才得到角频率。英文材料中根号的范围有歧义，波动方程确定根号仅包含 $E/\rho$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. At the fixed end $(z = 0)$ we must have $u_{z} = 0$ , and at the free end $(z = l)$ $\sigma_{zz} = Eu_{zz} = 0$ , i.e. $\partial u_z / \partial z = 0$ . We seek a solution of equation (25.1) in the form

$$
u _ {z} = A \cos (\omega t + \alpha) \sin k z,
$$

where $k = \omega \sqrt{(\rho / E)}$ . From the condition at $z = l$ we have $\cos kl = 0$ , whence the characteristic frequencies are

$$
\omega = \sqrt {(E / \rho) (2 n + 1) \pi / 2 l},
$$

n being any integer.

---
