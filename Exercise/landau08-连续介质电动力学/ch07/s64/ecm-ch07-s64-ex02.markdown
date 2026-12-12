## 题面

> [中文第 8 卷 · §64 · 第 2 题 · 原书 PDF 第 296 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s64-problems.tex) / [英文第 8 卷 · §64 · 第 2 题 · 原书 PDF 第 237 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s64-problems.tex)

一个细导电圆环起初绕垂直于环面的轴以恒定角速度 $\Omega$ 转动，随后停止。求从开始制动到感应电流完全衰减期间，通过圆环导线任一截面的总电荷。采用高斯单位制。

## 解答

### 解题思路

沿环一周对角加速度对应的等效电场积分，可把制动转化为等效磁通的变化。圆环初末的感应电流均为零，因此可用闭合线性电路的关系 $Q=(\Phi_1-\Phi_2)/(cR)$。

### 等效磁通与转移电荷

设圆环半径为 $b$，沿初始角速度方向选取环面正法向。以 $\Omega(t)$ 表示角速度在该方向上的分量，并沿右手规则确定电流正向。电子的质量为 $m$，电荷为 $-e$，其中 $e>0$。角加速度的惯性力除以电子电荷，给出等效电场 $(m/e)\dot{\boldsymbol\Omega}\times\boldsymbol r$。利用 $\nabla\times(\dot{\boldsymbol\Omega}\times\boldsymbol r)=2\dot{\boldsymbol\Omega}$，沿环积分得

$$
\mathcal E_{\rm eff}
=\frac{2m}{e}\pi b^2\dot\Omega
=-\frac{1}{c}\frac{\mathrm d\Phi_{\rm eff}}{\mathrm dt},
\qquad
\Phi_{\rm eff}=-\frac{2mc}{e}\pi b^2\Omega(t).
$$

设 $R$ 为圆环的直流电阻。把初始角速度 $\Omega$ 和最终角速度 $0$ 代入，得到相对于所选正向的净电荷

$$
Q=\frac{\Phi_{\rm eff,i}-\Phi_{\rm eff,f}}{cR}
=-\frac{2m\pi b^2}{eR}\Omega.
$$

若导线截面积为 $S$、电导率为 $\sigma$，则 $R=2\pi b/(\sigma S)$，导线体积为 $V=2\pi bS$。因此流过截面的净电荷量为

$$
\boxed{|Q|=\frac{2m\pi b^2}{eR}\Omega
=\frac{m\sigma V}{2\pi e}\Omega}.
$$

制动时 $\dot\Omega<0$，惯性力使电子沿初始转动方向运动，约定的正电流方向与之相反。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the formula obtained in §63, Problem 3, $\Phi$ must be taken as the flux of the field $\mathfrak{H}$ (64.8). The

<!-- Source PDF p. 238 -->

total charge transferred when the angular velocity changes from $\Omega$ to zero is

$$
\int_ {- \infty} ^ {\infty} J \mathrm{d} t = \frac {2 m c}{e R c} \Omega \pi b ^ {2} = \frac {m \sigma V}{2 \pi e} \Omega .
$$

where b is the radius of the ring and V its volume.

---
