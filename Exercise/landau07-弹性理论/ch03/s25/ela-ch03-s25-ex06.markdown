## 题面

> [中文第 7 卷 · §25 · 第 6 题 · 原书 PDF 第 131 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex) / [英文第 7 卷 · §25 · 第 6 题 · 原书 PDF 第 127 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s25-problems.tex)

确定长度为 $l$ 的均匀细杆的横向振动固有频率和振型。杆的一端固支，另一端自由。

## 解答

### 解题思路

固支端使位移和转角为零，自由端使弯矩和剪力为零。先把通解写成自动满足固支条件的两项，再用自由端的二阶和三阶导数条件求出特征方程。

### 固支端与自由端的边界条件

取 $z=0$ 为固支端，$z=l$ 为自由端。设沿 $x$ 方向的横向位移为 $X(z,t)=X_0(z)\cos(\omega t+\alpha)$。记 $E$ 为杨氏模量，$I_y$ 为截面对中性 $y$ 轴的面积二次矩，$\rho$ 为质量密度，$S$ 为截面积。均匀细杆的小振幅弯曲方程给出

$$
X_0^{(4)}=\kappa^4 X_0,\qquad
\kappa^4=\frac{\rho S}{EI_y}\omega^2 .
$$

固支端要求 $X_0(0)=X_0'(0)=0$。自由端的弯矩与剪力分别与 $EI_yX_0''$ 和 $EI_yX_0'''$ 成正比，故 $X_0''(l)=X_0'''(l)=0$。

### 特征方程、振型与频率

对 $\kappa>0$，将四个基本解线性组合，利用固支端条件得到

$$
X_0(z)=A(\cos\kappa z-\cosh\kappa z)
+B(\sin\kappa z-\sinh\kappa z).
$$

令 $q=\kappa l$，定义 $H=\cos q+\cosh q$、$J=\sin q+\sinh q$、$K=\sin q-\sinh q$。在自由端取二阶和三阶导数，并分别除去 $\kappa^2$ 和 $\kappa^3$，得到

$$
-HA-JB=0,\qquad KA-HB=0.
$$

系数行列式为 $H^2+JK=2(1+\cos q\cosh q)$，所以非零振幅要求

$$
\boxed{\cos q\cosh q=-1}.
$$

在任一正根处，取 $(A,B)$ 与 $(H,K)$ 成正比，便满足剪力条件；弯矩条件由特征方程保证。相应振型为

$$
X_0(z)=C\bigl[
H(\cos\kappa z-\cosh\kappa z)
+K(\sin\kappa z-\sinh\kappa z)
\bigr],\qquad \kappa=\frac{q}{l}.
$$

零频率时 $X_0^{(4)}=0$，自由端的两个条件使三次项和二次项消失，固支端再消去一次项和常数项。因此固有频率由特征方程依次排列的正根 $q_n$ 给出

$$
\omega_n=\frac{q_n^2}{l^2}\sqrt{\frac{EI_y}{\rho S}}.
$$

最小正根为 $q_1\approx1.8751$，故 $\omega_{\min}\approx(3.52/l^2)\sqrt{EI_y/(\rho S)}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have for the displacement

$$
\begin{array}{r l} X _ {0} = & A \{(\cos \kappa l + \cosh \kappa l) (\cos \kappa z - \cosh \kappa z) \\ & + (\sin \kappa l - \sinh \kappa l) (\sin \kappa z - \sinh \kappa z) \} \end{array}
$$

(the clamped end being at $z = 0$ and the free end at $z = l$ ), and for the characteristic frequencies the equation $\cos \kappa l \cosh \kappa l + 1 = 0$ . The smallest frequency is

$$
\omega_ {\mathrm{min}} = \frac {3 \cdot 5 2}{l ^ {2}} \sqrt {\frac {E I _ {y}}{\rho S}}.
$$

---
